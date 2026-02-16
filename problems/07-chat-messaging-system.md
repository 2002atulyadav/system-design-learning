# Design Chat/Messaging System

## 1) Problem Statement
Design a real-time chat system (1:1 and group) with reliable delivery, read receipts, offline sync, media support, and searchable history at large scale.

## 2) Scope and Assumptions

### In Scope
- One-to-one and group messaging.
- Real-time send/receive over persistent connection.
- Delivery/read receipts.
- Offline message sync and pagination.
- Push notifications for offline users.
- Basic message search and moderation hooks.

### Out of Scope
- Full voice/video calling stack.
- End-to-end encrypted key management details.
- Rich community moderation workflow UI.

### Assumptions
- Mobile-first clients with intermittent connectivity.
- Message ordering required per conversation.
- Read traffic and fan-out dominate at scale.
- Some groups can be very large (10k+ members).

## 3) Functional Requirements
- User can send message to user/group.
- Recipient receives message in near real-time.
- System tracks message states: sent, delivered, read.
- Offline recipients receive push and sync missed messages later.
- User can fetch conversation history with cursor pagination.
- User can edit/delete (policy-based) and search messages.

## 4) Non-Functional Requirements
- Availability: 99.99% message send/receive path.
- Latency:
  - Send-to-deliver p95 < 200ms (online recipient, same region)
  - History fetch p95 < 300ms
- Durability: accepted messages are never lost.
- Ordering: preserve order per conversation.
- Scalability: millions of concurrent websocket connections.

## 5) Capacity Estimation (Interview Math)
Assume:
- 80M DAU
- 8B messages/day
- Peak send: 250k msg/sec
- Concurrent sockets: 15M

Payload assumptions:
- Avg message body/metadata 500B
- Raw/day ~4TB
- With indexes, replication, receipts/events: 12TB+/day

Fan-out:
- 1:1 avg fan-out 1
- Group fan-out varies widely; very large rooms require optimized fan-out strategy.

## 6) API Design

### Realtime APIs (WebSocket/gRPC)
- `SEND_MESSAGE {conversationId, clientMsgId, senderId, body, attachments}`
- `ACK_DELIVERED {messageId, userId, ts}`
- `ACK_READ {messageId, userId, ts}`
- `TYPING {conversationId, userId, state}`

### REST APIs
- `GET /v1/conversations?cursor=`
- `GET /v1/conversations/{id}/messages?cursor=&limit=`
- `POST /v1/conversations/{id}/messages`
- `PATCH /v1/messages/{messageId}` (edit/delete where allowed)
- `GET /v1/search/messages?q=&conversationId=`

### Internal Events
- `message-accepted`
- `message-fanned-out`
- `message-delivered`
- `message-read`
- `message-edited`
- `message-deleted`

## 7) Data Model

### Core Entities
- `Conversation(conversation_id, type, created_by, created_at, state, metadata)`
- `ConversationMember(conversation_id, user_id, role, joined_at, last_read_msg_id)`
- `Message(message_id, conversation_id, sender_id, client_msg_id, body_ref, ts, status, seq_no)`
- `MessageReceipt(message_id, user_id, delivered_at, read_at)`
- `ConversationCursor(user_id, conversation_id, last_seen_seq_no, updated_at)`
- `Presence(user_id, status, last_seen_at, device_count)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Indexing
- Message ordering index: `(conversation_id, seq_no ASC)`
- User inbox index: `(user_id, updated_at DESC)`
- Search index on normalized message text + conversation filter

### Store choices
- Durable message store (log-structured DB/relational+partitioning).
- Redis/memory grid for presence and transient session routing.
- Kafka for fan-out and async consumers (notifications, analytics).
- Search engine for message search.

## 8) High-Level Design (HLD)
1. Client connects to Realtime Gateway (WebSocket).
2. Message Service authenticates and accepts send request with client dedupe key.
3. Message persisted with conversation sequence number.
4. Fan-out service routes to online recipient sessions via gateway routing table.
5. Offline recipients get push via Notification Service.
6. Receipt service updates delivered/read states.
7. Sync API reads missed messages from last cursor.
8. Search pipeline indexes message text asynchronously.

### Draw.io Diagram
- Diagram file: `problems/diagrams/07-chat-messaging-system.drawio`

## 9) Design Decisions

1. **Persist-before-fan-out**  
   Ensures durability and replayability before delivery attempts.

2. **Per-conversation sequence numbers**  
   Guarantees deterministic ordering inside each conversation.

3. **Realtime gateway separated from message persistence**  
   Scales connection handling independently from storage layer.

4. **Client message dedupe (`clientMsgId`)**  
   Prevents duplicates under retry/network issues.

5. **Async indexing and push notifications**  
   Keeps critical send path lean and low-latency.

## 10) Deep Dive Components

### A) Send Path
1. Client sends message with `clientMsgId`.
2. Service validates membership/permissions.
3. Atomically writes message and allocates `seq_no`.
4. Writes outbox event and returns ACK.
5. Fan-out workers deliver to active sessions.

### B) Ordering and Exactly-Once UX
- Server guarantees at-least-once delivery.
- Client dedupes using `messageId/clientMsgId`.
- Ordering guaranteed by `seq_no` per conversation.
- Out-of-order arrivals buffered and reassembled client-side by sequence.

### C) Presence and Session Routing
- Presence service tracks online devices and gateway mapping.
- Realtime gateway subscribes to route updates.
- Fan-out targets specific sessions/devices.

### D) Group Messaging Fan-out
- Small groups: direct fan-out.
- Large groups: batched fan-out queues and pull-based sync optimizations.
- Optional lazy fan-out for very large broadcast-style groups.

## 11) Reliability, Failure Handling, and Recovery

### Failure scenarios
- Gateway node crash:
  - Clients reconnect and sync missed messages from cursor.
- Fan-out worker outage:
  - Retry from persisted outbox/events.
- Duplicate send from retry:
  - Deduplicate by `(conversation_id, sender_id, clientMsgId)`.
- Search pipeline lag:
  - Message delivery unaffected; search freshness watermark shown.

### Retry and idempotency
- Idempotent send keyed by `clientMsgId`.
- Receipt updates idempotent by `(messageId, userId, type)`.
- DLQ for malformed message events.

### DR strategy
- Multi-AZ persistence and gateways.
- Periodic backups + PITR for metadata.
- Cross-region disaster failover for messaging core.

## 12) Security, Privacy, and Compliance
- JWT auth and conversation-level authz checks.
- Encryption in transit and at rest.
- Optional content moderation hooks before fan-out for policy-sensitive contexts.
- Audit log for admin moderation actions.
- Privacy controls for retention/deletion requests.

## 13) Observability and SLOs

### SLIs
- Send-to-deliver latency
- Message acceptance success rate
- Gateway connection success and reconnect rate
- Fan-out queue lag
- Receipt update lag

### Alerts
- Gateway disconnect spike
- Fan-out backlog growth
- Message acceptance failure spike
- Cross-region latency anomalies

### Dashboards
- Real-time message throughput by region
- Online users and concurrent sockets
- Delivery/read funnel by conversation type
- Search indexing freshness

## 14) Trade-offs and Alternatives

### WebSocket vs polling
- WebSocket gives low latency and efficiency.
- Polling simpler but high overhead/latency.
- Decision: WebSocket primary with fallback long-poll.

### Full fan-out vs lazy fan-out for groups
- Full fan-out gives fast read but high write amplification.
- Lazy fan-out reduces write cost for huge groups.
- Decision: hybrid by group size thresholds.

### Strong ordering globally vs per conversation
- Global ordering is expensive/unnecessary.
- Per-conversation ordering matches product need.
- Decision: sequence per conversation.

### Synchronous search indexing vs async indexing
- Sync indexing adds send latency.
- Async indexing scales better.
- Decision: async indexing with freshness SLA.

## 15) Follow-up Interview Questions with Strong Answers

1. **How do you guarantee order?**  
   Assign monotonic `seq_no` per conversation.

2. **How do you prevent duplicate messages?**  
   Idempotency via `clientMsgId` and unique constraints.

3. **What if recipient is offline?**  
   Persist message, send push, and sync on reconnect.

4. **How do read receipts scale in large groups?**  
   Aggregate receipts or sampled visibility; avoid per-user heavy writes in huge rooms.

5. **How do you handle very large groups?**  
   Hybrid fan-out (direct + lazy fan-out) based on group size.

6. **What if gateway disconnects mid-send?**  
   Send ACK only after persistence; client retries safely.

7. **How to support message edits/deletes?**  
   Versioned message updates and tombstone events.

8. **How do you secure message access?**  
   Conversation membership checks on every fetch/send.

9. **How do you manage socket scale?**  
   Stateless gateways + session routing store + horizontal autoscaling.

10. **How do you support multi-device users?**  
    Fan-out to all active sessions with per-device receipt tracking.

11. **How do you test ordering correctness?**  
    Concurrency tests with sequence invariants.

12. **How do you handle abusive content?**  
    Moderation pipeline and policy actions (mute/block/report).

13. **Why not store only in Kafka?**  
    Kafka is great for stream transport, not sufficient alone for query UX/state.

14. **How to support typing indicators?**  
    Ephemeral presence channel, no durable persistence needed.

15. **How do you reduce push spam?**  
    Notification policy with suppression windows and unread batching.

16. **What consistency is needed for unread counts?**  
    Eventual consistency acceptable with periodic reconciliation.

17. **How do you shard conversations?**  
    Hash by conversation ID, rebalance hot partitions.

18. **How to migrate schema without downtime?**  
    Backward-compatible writes/readers and dual-read rollout.

19. **How do you recover from fan-out lag?**  
    Backpressure controls and priority queues by conversation type.

20. **How do you measure quality?**  
    Deliver latency, message loss rate, reconnect rate, receipt lag.

21. **Can this support E2EE?**  
    Yes with client-side encryption and metadata-only server visibility.

22. **How do you handle legal hold/compliance export?**  
    Policy-governed export pipeline with strict access audit trail.

## 16) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan
1. Clarify real-time, ordering, and offline-sync requirements.
2. Present HLD (gateway, message store, fan-out, receipts).
3. Explain persist-before-fan-out and sequence ordering.
4. Cover offline sync and push notifications.
5. Summarize reliability and trade-offs.

### 45-Minute Plan
- 5 min: requirements and assumptions
- 8 min: API + data model
- 10 min: send path and ordering
- 7 min: fan-out and large group strategy
- 5 min: reliability/security
- 5 min: observability and tuning
- 5 min: trade-offs/follow-ups

## 17) What to Say if You’re Running Out of Time
"I designed chat around three guarantees: durable persistence before delivery, per-conversation ordering, and reliable offline recovery through cursor-based sync. Realtime gateways handle low-latency transport, while asynchronous fan-out, notifications, and indexing keep the core send path fast and scalable."

## 18) Revision Checklist
- Can explain persist-before-fan-out and ordering guarantees.
- Can discuss hybrid fan-out for large groups.
- Can justify websocket-first architecture.
- Can explain dedupe and offline sync strategy.
- Can answer at least 15 follow-up questions confidently.
