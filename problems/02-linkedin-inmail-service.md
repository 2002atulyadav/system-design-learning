# Design LinkedIn InMail Service

## 1) Problem Statement
Design a LinkedIn-like InMail system where eligible senders can message users outside their network, consume credits, pass abuse checks, and deliver messages reliably with low latency and high trust.

## 2) Scope and Assumptions

### In Scope
- Send InMail to non-connections.
- Credit/quota validation and deduction.
- Inbox thread creation and message storage.
- Delivery states: sent, delivered, read, replied.
- Recipient notifications (push/email/in-app).
- Abuse/rate controls and basic moderation hooks.

### Out of Scope
- Ads/promoted messaging products.
- Full recommendation/ranking model internals.
- Legal workflow automation and manual review tooling UI.

### Assumptions
- Global product with multi-region read traffic.
- Write ownership by recipient shard/home region.
- Premium plans define monthly InMail credits.
- High-profile accounts experience much higher inbound fan-in.

## 3) Functional Requirements
- Sender can compose and send InMail to eligible recipients.
- System checks sender eligibility, credit balance, and anti-abuse policy.
- System atomically consumes credit on successful send acceptance.
- Recipient gets InMail in inbox and optional push/email alerts.
- Sender sees delivery/read/reply status.
- Recipient can reply, archive, report spam, or block sender.
- Admin/policy systems can suspend abusive senders.

## 4) Non-Functional Requirements
- Availability: 99.95% read APIs, 99.9% send path.
- Latency:
  - Send API p95 < 350ms (excluding external notification delays)
  - Inbox fetch p95 < 250ms
  - Read status update p95 < 200ms
- Durability: once accepted, message should not be lost.
- Consistency:
  - Strong consistency for credit deduction and send acceptance
  - Eventual consistency acceptable for secondary search indexing/analytics
- Abuse resilience: throttling and reputation controls under attack traffic.

## 5) Capacity Estimation (Interview Math)
Assume:
- 50M DAU, 5M premium senders
- Daily InMail sends: 15M average
- Peak send rate: 20k/sec
- Inbox reads/search: 100k/sec peak

Storage assumptions:
- Average message payload (text + metadata): 2KB
- 15M/day -> ~30GB/day raw payload
- With indexes, replicas, metadata, overhead: ~120–180GB/day
- 1 year hot + warm data: 45–65TB (order-of-magnitude)

Status events (delivered/read/reply):
- If average 2 status transitions/message -> 30M events/day
- Event bus should support burst spikes during business hours.

## 6) API Design

### Public APIs

### Send and manage
- `POST /v1/inmail/send`
  - Request: `{ senderId, recipientId, subject, body, idempotencyKey }`
  - Response: `{ messageId, threadId, status }`
- `GET /v1/inmail/threads/{threadId}`
- `GET /v1/users/{userId}/inmail?folder=inbox|sent&cursor=`
- `POST /v1/inmail/{messageId}/read`
- `POST /v1/inmail/{messageId}/reply`
- `POST /v1/inmail/{messageId}/report-spam`
- `POST /v1/inmail/{messageId}/block-sender`

### Credit and eligibility
- `GET /v1/inmail/eligibility?senderId=&recipientId=`
- `GET /v1/inmail/credits/{senderId}`

### Internal Events
- `inmail-send-requested`
- `inmail-send-accepted`
- `inmail-send-rejected`
- `inmail-delivered`
- `inmail-read`
- `inmail-replied`
- `inmail-reported-spam`

## 7) Data Model

### Core Entities
- `UserProfile(user_id, account_tier, reputation_score, blocklist_version, region)`
- `InMailCreditLedger(entry_id, sender_id, month_bucket, delta, reason, request_id, created_at)`
- `InMailMessage(message_id, thread_id, sender_id, recipient_id, subject, body, status, created_at)`
- `InMailThread(thread_id, participant_a, participant_b, last_message_at, state)`
- `InMailStatus(message_id, delivered_at, read_at, replied_at)`
- `InMailPolicyDecision(request_id, sender_id, recipient_id, verdict, reason_code, score, created_at)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Indexing
- Inbox query index: `(recipient_id, last_message_at DESC)`
- Sent query index: `(sender_id, created_at DESC)`
- Thread index: `(thread_id, created_at ASC)`

### Storage choices
- OLTP DB for send path correctness.
- Redis for short-lived counters, rate-limits, and hot inbox cache.
- Kafka for status/notification/analytics fan-out.
- Search index for rich inbox filtering.

## 8) High-Level Design (HLD)
1. Client -> API Gateway -> AuthN/AuthZ.
2. InMail API calls Eligibility Service + Credit Service + Abuse Service.
3. On acceptance, Message Service persists message/thread in transactional DB.
4. Outbox publishes events to Kafka.
5. Notification Service consumes events and sends push/email/in-app updates.
6. Search/Index pipeline updates inbox search views asynchronously.
7. Analytics/Risk pipeline ingests behavioral events for policy tuning.

### Draw.io Diagram
- Diagram file: `problems/diagrams/02-linkedin-inmail-service.drawio`

## 9) Design Decisions

1. **Strongly consistent credit ledger**  
	Credit deduction is money-like entitlement; correctness is prioritized over minor latency overhead.

2. **Policy gate before persistence**  
	Reject abusive traffic early to reduce storage/notification waste and protect recipients.

3. **Outbox pattern for accepted sends**  
	Guarantees events (notify/index/analytics) are not lost when service crashes after DB commit.

4. **Per-recipient sharding**  
	Improves inbox read locality and scales high fan-in recipients more predictably.

5. **Idempotent send API**  
	Prevents duplicate sends due to client retries/timeouts.

## 10) Deep Dive Components

### A) Send Orchestrator
Flow:
1. Validate auth, sender entitlement, recipient eligibility.
2. Call abuse policy engine for verdict.
3. In one transaction:
	- Insert `InMailMessage`
	- Upsert thread metadata
	- Append `InMailCreditLedger` deduction
	- Insert outbox event
4. Return accepted response.

Why transaction is critical: no state where message exists but credit is not deducted (or vice versa).

### B) Credit and Quota Service
- Ledger-based design (append only) instead of mutable balance-only field.
- Effective balance = monthly grant + adjustments - deductions.
- Supports reversals/refunds if send is invalidated by policy post-facto.
- Cache derived balance with short TTL for faster pre-check, but final consume is transactional.

### C) Abuse and Trust Controls
- Rule-based + score-based checks:
  - Sender velocity limits
  - Recipient complaint history
  - Sender reputation decay/growth
  - Duplicate-content fingerprinting
- Actions:
  - allow
  - soft-limit (defer)
  - block and require verification/review

### D) Inbox Read Path
- Primary query from recipient shard index.
- Hydrate thread snippets from cache/DB.
- Lazy update read receipt for viewed messages.
- Search filters served from dedicated index to protect OLTP.

## 11) Reliability, Failure Handling, and Recovery

### Failure scenarios
- Message committed but notification not sent:
  - Outbox + Kafka consumer retry ensures eventual notification.
- Duplicate send retries from client:
  - Idempotency key returns same `messageId`.
- Credit service timeout mid-flow:
  - Fail send safely (no credit deduct, no message persist).
- Kafka lag spike:
  - Core send/read remains up; downstream notification/indexing catches up.

### Retry and idempotency
- Idempotency key scope: `(sender_id, recipient_id, idempotency_key)` with TTL.
- Exponential backoff + jitter for downstream calls.
- DLQ for poison events with replay tooling.

### Disaster recovery
- Multi-AZ transactional DB with PITR.
- Region failover for reads; controlled writes by shard ownership.
- Tested playbooks for replaying missed outbox events.

## 12) Security, Privacy, and Compliance
- OAuth/JWT at edge, mTLS for internal services.
- Message body encryption at rest; TLS in transit.
- Fine-grained authz for inbox/sent access.
- Abuse reports retained with audit metadata.
- Privacy controls for retention/deletion policies by jurisdiction.

## 13) Observability and SLOs

### SLIs
- Send acceptance success rate
- Send policy rejection rate by reason
- Credit deduction correctness mismatch count
- Notification delivery delay (p95/p99)
- Inbox API latency and error rate

### Alerts
- Sudden spike in duplicate sends
- Credit ledger mismatch > threshold
- Kafka consumer lag beyond SLO
- Abuse false-positive drift indicator

### Dashboards
- Funnel: send requested -> accepted -> delivered -> read -> reply
- Tier-wise credit consumption and rejection reasons
- Region/shard heatmap for inbox latency

## 14) Trade-offs and Alternatives

### Synchronous vs asynchronous policy checks
- Synchronous checks improve recipient safety but add send latency.
- Async-only checks reduce latency but allow bad traffic ingress.
- Decision: lightweight synchronous gate + deeper async risk analysis.

### Mutable balance vs ledger model
- Mutable balance is simpler and faster reads.
- Ledger gives auditability and safer rollback/reconciliation.
- Decision: ledger with cached balance view.

### Recipient-shard vs sender-shard storage
- Recipient-shard optimizes inbox reads (higher traffic path).
- Sender-shard can simplify sent-folder access.
- Decision: recipient-shard + secondary sent index.

### Immediate indexing vs eventual indexing
- Immediate gives fresh search but hurts write latency.
- Eventual indexing protects send latency and scales better.
- Decision: eventual indexing with strict freshness SLO (e.g., < 5s).

## 15) Follow-up Interview Questions with Strong Answers

1. **How do you prevent duplicate InMails on retry?**  
	Use idempotency key persisted with sender+recipient scope and return prior response.

2. **How do you avoid credit double-deduction?**  
	Deduct in same DB transaction as message insert; unique constraint on request ID.

3. **What if notification fails?**  
	Message is already durable; retry via Kafka consumer and DLQ.

4. **How do you handle abusive senders at scale?**  
	Multi-layer controls: per-minute limits, reputation scoring, complaint feedback loops.

5. **Can user send InMail if recipient blocked them?**  
	Eligibility check includes blocklist; reject before credit deduction.

6. **How do you support GDPR delete requests?**  
	Soft-delete in app views, encrypted payload key revocation, policy-driven purge workflows.

7. **How do you design high fan-in inboxes (celebrities)?**  
	Recipient-shard partitioning, hot partition autosplit, and inbox precompute caches.

8. **Why not store everything in Kafka only?**  
	Kafka is not a complete query-serving store for inbox UX; use OLTP + index.

9. **How are read receipts made reliable?**  
	Idempotent status updates with monotonic timestamps and deduplicated events.

10. **What if policy service is down?**  
	 Fail-safe mode: strict rate limits + cached allowlist rules, optionally degrade to deny for risky senders.

11. **How do you recover from credit mismatch bug?**  
	 Reconcile from immutable ledger, regenerate balances, issue corrective entries.

12. **How do you tune anti-spam false positives?**  
	 Track appeal outcomes and reply rates; adjust thresholds per cohort.

13. **Do you allow edits after sending?**  
	 Usually no for trust/audit reasons; allow follow-up correction message instead.

14. **How to support attachment scanning?**  
	 Async malware scan gate before recipient-visible delivery.

15. **How do you optimize send latency?**  
	 Keep critical path minimal: auth, eligibility, policy gate, transactional persist.

16. **Can this support enterprise bulk outreach?**  
	 Separate bulk workflow with stronger rate quotas and campaign compliance checks.

17. **How to measure system quality?**  
	 Reply rate, complaint rate, false-positive rate, send latency, and delivery lag.

18. **How do you avoid hotspot recipients crashing shards?**  
	 Virtual shard keys and adaptive partition migration.

19. **What consistency is needed for read counts?**  
	 Eventual consistency is acceptable; exactness not required in real time.

20. **How do you test this system?**  
	 Load tests on send/read, chaos on Kafka/notification failures, and property tests for ledger invariants.

21. **What if sender’s plan changes mid-month?**  
	 Ledger adjustment entry; no mutation of historical sends.

22. **How do you handle legal hold?**  
	 Mark data under hold to bypass normal retention purges.

## 16) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan
1. Clarify product rules (credits, eligibility, anti-abuse).
2. State core challenge: trust + correctness + scale.
3. Present HLD and transactional send path.
4. Explain credit ledger + idempotency.
5. Cover failure handling and async fan-out.
6. Summarize trade-offs.

### 45-Minute Plan
- 5 min: requirements and assumptions
- 8 min: API + data model
- 10 min: send orchestration and credit consistency
- 7 min: abuse controls and reliability
- 5 min: observability/SLO and abuse quality metrics
- 5 min: trade-offs/alternatives
- 5 min: follow-up scenarios

## 17) What to Say if You’re Running Out of Time
"I designed InMail around three priorities: correctness of credit consumption, recipient trust through anti-abuse gating, and scalable delivery through async fan-out. The critical send path is transactional and idempotent, while notifications/search/analytics are decoupled via events. I can next deep-dive into shard strategy, anti-spam tuning, or reconciliation design."

## 18) Revision Checklist
- Can explain transactional send + credit deduction clearly.
- Can justify ledger model over mutable balance.
- Can explain anti-abuse gates and fallback behavior.
- Can discuss shard strategy for high fan-in recipients.
- Can answer at least 15 follow-up questions without notes.
