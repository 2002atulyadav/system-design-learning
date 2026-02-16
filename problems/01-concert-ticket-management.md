# Design Concert Ticket Management System

## 1) Problem Statement
Design a system like BookMyShow/Ticketmaster for high-demand concerts where users can browse events, view seat maps, hold seats, pay, and receive tickets — while preventing overselling under extreme traffic spikes.

## 2) Scope and Assumptions

### In Scope
- Event and seat inventory management
- Real-time seat availability
- Seat hold (temporary lock) and reservation expiry
- Checkout + payment integration
- Ticket issuance and booking history
- Cancellation and refund initiation

### Out of Scope
- Venue onboarding workflows
- Dynamic pricing engine internals
- Fraud ML models
- Marketing campaign and recommendation systems

### Assumptions
- Country-level launch with one region first, then multi-region read scale
- Peak load is concentrated around ticket-drop windows
- Strong consistency required for seat booking correctness

## 3) Functional Requirements
- Users can browse events by city/date/artist.
- Users can view seat categories and seat map availability.
- Users can hold one or more seats for a short TTL (e.g., 5–10 min).
- Users can complete payment for held seats.
- System confirms booking and generates ticket IDs/QR.
- Users can view bookings and request cancellation (based on policy).
- Admin can create events, sections, pricing tiers, and inventory.

## 4) Non-Functional Requirements
- Correctness: no double booking for same seat.
- Availability: 99.95% for browse/search, 99.9% for booking path.
- Latency targets:
  - Browse/search p95 < 250ms
  - Seat map fetch p95 < 400ms
  - Hold seat p95 < 300ms
  - Payment-to-confirmation p95 < 2.5s
- Durability: confirmed bookings must never be lost.
- Auditability: every seat state transition traceable.
- Scalability: handle 50–100x traffic spikes during launch windows.

## 5) Capacity Estimation (Example Interview Math)
Assume:
- 10M MAU, 1M DAU
- Average day: 2k RPS read, 200 RPS write
- Peak ticket drop: 80k RPS read, 8k RPS write

Seat state operations during peak:
- Hold attempts: 5k/s
- Hold success: 1.5k/s
- Payment attempts: 1k/s
- Booking confirmation: 700/s

Storage rough order:
- Events: 100k/year
- Seats (across events): 2B seat records/year (if each event has seat instances)
- Booking and payment logs: append-heavy, 1–5 TB/year depending on payload/retention

Interview note: explicitly call out that exact numbers are assumptions and architecture should scale horizontally.

## 6) API Design

### Public APIs

### Browse and discovery
- `GET /v1/events?city=&date=&artist=&page=`
- `GET /v1/events/{eventId}`
- `GET /v1/events/{eventId}/seat-map`

### Seat hold and checkout
- `POST /v1/holds`
  - Request: `{ userId, eventId, seatIds[], clientRequestId }`
  - Response: `{ holdId, expiresAt, status }`
- `GET /v1/holds/{holdId}`
- `POST /v1/checkout`
  - Request: `{ holdId, paymentMethodId, idempotencyKey }`
  - Response: `{ orderId, status }`

### Bookings
- `GET /v1/bookings/{bookingId}`
- `GET /v1/users/{userId}/bookings`
- `POST /v1/bookings/{bookingId}/cancel`

### Admin
- `POST /v1/admin/events`
- `POST /v1/admin/events/{eventId}/inventory`
- `PATCH /v1/admin/events/{eventId}/pricing`

### Internal Events (Kafka/PubSub)
- `seat-hold-created`
- `seat-hold-expired`
- `payment-succeeded`
- `payment-failed`
- `booking-confirmed`
- `booking-cancelled`

## 7) Data Model

### Core Entities
- `Event(event_id, venue_id, artist_id, start_time, status, city, metadata)`
- `EventSeat(event_id, seat_id, section, row, number, price_tier, state, version, hold_id, updated_at)`
  - `state`: `AVAILABLE | HELD | BOOKED | BLOCKED`
- `Hold(hold_id, user_id, event_id, expires_at, status, created_at)`
- `HoldSeat(hold_id, event_id, seat_id)`
- `Order(order_id, user_id, hold_id, amount, status, created_at)`
- `Payment(payment_id, order_id, gateway_ref, status, amount, created_at)`
- `Booking(booking_id, order_id, user_id, event_id, status, confirmed_at)`
- `BookingSeat(booking_id, event_id, seat_id, ticket_code)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Store Choices
- OLTP (PostgreSQL/MySQL) for booking correctness.
- Redis for seat-map hot cache + hold TTL index.
- Kafka for async workflows, notifications, analytics fan-out.
- Optional search index (Elasticsearch/OpenSearch) for event discovery.

### Partitioning Strategy
- `EventSeat` partition/shard by `event_id`.
- For very large events, sub-shard by section or seat hash.
- Keep booking writes for one event routed consistently to minimize cross-shard transactions.

## 8) High-Level Design (HLD)
1. Client -> API Gateway -> Auth
2. Browse path:
   - Event Service + Search Service + SeatMap Cache
3. Booking path:
   - Hold Service (strong consistency path)
   - Checkout Service
   - Payment Orchestrator
   - Booking Service
4. Async backbone:
   - Kafka topics for seat lifecycle, payment outcomes, notifications
5. Observability:
   - Metrics, logs, tracing, audit trail pipeline

### Draw.io Diagram
- Diagram file: `problems/diagrams/01-concert-ticket-management.drawio`

## 9) Design Decisions

1. **Transactional SQL as seat source-of-truth**  
   Chosen to guarantee correctness for seat state transitions and prevent oversell under concurrency.

2. **Hold-before-payment model with TTL**  
   Chosen to create user fairness and protect inventory while payment is in progress.

3. **Idempotent checkout and reconciliation worker**  
   Chosen to handle payment retries/webhook duplication without duplicate bookings.

4. **Waiting room for peak drops**  
   Chosen to protect DB and booking APIs during surge, improve fairness, and reduce cascading failures.

5. **Outbox + Kafka for async fan-out**  
   Chosen so core booking correctness stays synchronous, while notifications/analytics remain decoupled and scalable.

## 10) Critical Flows

### A) Seat Hold Flow (prevent oversell)
1. User picks seats and calls `POST /holds`.
2. Hold Service validates seat ownership constraints (same event, purchase limits).
3. Transaction attempts conditional update:
   - Update seat from `AVAILABLE -> HELD` only if current state is `AVAILABLE`.
   - Use row version (`optimistic locking`) or `SELECT ... FOR UPDATE`.
4. Create `Hold` + `HoldSeat` rows with expiry timestamp.
5. Publish `seat-hold-created` via outbox pattern.
6. Return `holdId` and expiry.

Why this works: atomic condition prevents two buyers from holding same seat.

### B) Hold Expiry Flow
1. Scheduler scans expiring holds (or Redis key expiry stream).
2. If hold status still active and no successful payment:
   - Release seats `HELD -> AVAILABLE`
   - Mark hold `EXPIRED`
3. Emit `seat-hold-expired` event.
4. Update cache and push UI refresh signal (websocket/polling hint).

### C) Checkout + Booking Confirmation Flow
1. Client calls `POST /checkout` with idempotency key.
2. Checkout Service verifies hold is active and unexpired.
3. Creates order in `PENDING_PAYMENT`.
4. Calls Payment Gateway (sync or async callback flow).
5. On payment success:
   - Atomic transaction: seats `HELD -> BOOKED`, booking rows inserted
   - Mark order/payment success
   - Emit `booking-confirmed`
6. Ticket service generates QR/tokenized ticket IDs.

Idempotency is mandatory for payment retries and callback duplication.

## 11) Concurrency and Consistency Strategy

### Seat-level correctness
- Single source of truth in transactional DB.
- Conditional writes ensure first-writer wins.
- Never rely only on cache for booking decisions.

### Consistency model
- Strong consistency for hold and booking transitions.
- Eventual consistency acceptable for analytics and recommendation downstream.

### Hot partition handling
- Popular events create write hotspots.
- Mitigations:
  - Event-level admission queue
  - Token bucket at API layer
  - Section-level seat allocation windows

## 12) Queueing/Waiting Room for Drops
During ticket launch spikes:
- Put users into waiting room with signed queue token.
- Admit controlled batches to booking APIs.
- Prevents DB overload and improves fairness.

Fairness options:
- FIFO per queue token issue time
- Weighted by region/device trust (careful with bias)
- Bot detection + challenge before queue entry

## 13) Reliability and Failure Handling

### Common failures and handling
- Payment success but booking write timeout:
  - Use payment reconciliation worker + idempotent finalize endpoint.
- Hold service crash after DB write, before event publish:
  - Outbox pattern replays unpublished events.
- Cache stale seat map:
  - Treat cache as view only; booking path always checks DB.
- Kafka outage:
  - Core booking path remains functional; async consumers catch up later.

### Retry policy
- External call retries with exponential backoff + jitter.
- Idempotency keys on client and server.
- DLQ for poison messages with replay tooling.

### Disaster recovery
- Multi-AZ primary DB with sync replica.
- PITR backups + tested restore runbook.
- Cross-region async replica for DR; RPO/RTO explicitly documented.

## 14) Security and Compliance
- OAuth/JWT for user auth, service-to-service mTLS.
- PCI boundaries: card data handled only by payment gateway/tokenization.
- PII encryption at rest and in transit.
- RBAC for admin operations.
- Immutable audit log for seat state changes and financial transitions.

## 15) Observability and SLOs

### SLIs
- Hold success rate
- Seat conflict rate (double-hold attempts)
- Checkout success rate
- Payment callback lag
- Booking finalization latency
- Queue wait time during drops

### Alerts
- Spike in hold->book conversion failures
- Payment success but booking pending > threshold
- Event-specific DB lock contention
- Cache/DB divergence indicator

### Dashboards
- Event-level funnel: view -> hold -> pay -> booked
- Top failing error codes by service
- P95/P99 by API and by event

## 16) Trade-offs and Alternatives

### SQL vs NoSQL for seat state
- SQL pros: strong transactions and constraints
- NoSQL pros: write scale
- Decision: SQL for correctness-critical seat transitions, then fan-out events for scale elsewhere.

### Single write region vs multi-active writes
- Single write region pros: avoids split-brain for seat ownership and simplifies correctness.
- Multi-active pros: lower write latency globally.
- Decision: single writer per event for correctness; scale globally through read replicas and queueing.

### Pessimistic lock vs optimistic compare-and-swap
- Pessimistic can reduce conflicts but increases lock waits under spikes.
- Optimistic scales better for short transactions; handle retry on conflict.

### Push vs polling for seat updates
- WebSockets reduce refresh lag but add infra complexity.
- Polling is simpler and acceptable initially (e.g., 3–5s refresh).

## 17) Follow-up Interview Questions with Strong Answers

1. **How do you guarantee no double booking?**  
   Use atomic conditional seat state transition in DB (`AVAILABLE -> HELD -> BOOKED`) with version checks/row locks.

2. **What if two users click pay at same millisecond?**  
   Only one can own valid active hold for those seats; second request fails hold validation.

3. **How long should hold TTL be?**  
   Usually 5–10 minutes; tune by payment drop-off and fairness goals.

4. **How do you handle payment success but app failure?**  
   Reconcile using gateway webhook + idempotent booking finalization worker.

5. **How do you prevent bots?**  
   Queue tokenization, CAPTCHA/challenge, device fingerprinting, and per-account/IP rate limits.

6. **Would you use Redis locks for seats?**  
   Not as source of truth; optional short-lived optimization, but final authority remains transactional DB.

7. **How do you scale seat map reads?**  
   Cache by event+section with short TTL and invalidate on seat state changes.

8. **How do refunds work?**  
   Booking status transitions with policy checks; payment refund workflow async with reconciliation.

9. **What metrics indicate booking pain?**  
   Rising hold conflicts, checkout timeout, payment callback lag, conversion drop.

10. **How do you design multi-region?**  
    Single write region per event to avoid split-brain seat state; read replicas globally.

11. **What about general admission (no seat numbers)?**  
    Use inventory counters with atomic decrement and over-sell guard threshold.

12. **How to support group booking atomicity?**  
    Hold all selected seats in one transaction; if partial conflict, fail fast and suggest alternatives.

13. **Can we allow waitlist?**  
    Yes, event-level waitlist; promote users when seats released/cancellation happens.

14. **How do you keep UX responsive during spikes?**  
    Waiting room + graceful degradation + clear queue ETA messaging.

15. **Where does event search live?**  
    Dedicated search index for browse; booking correctness remains in OLTP.

16. **How do you audit seat lifecycle?**  
    Append-only transition logs with actor, timestamp, previous/new state, request IDs.

17. **How would you test race conditions?**  
    Load test with concurrent hold/pay scenarios and chaos tests around payment callbacks.

18. **What’s your idempotency key scope?**  
    Per user + endpoint + short time window; store response hash for safe replays.

19. **How do you roll out pricing changes safely?**  
    Versioned pricing configs per event with effective timestamps; avoid mid-checkout surprises.

20. **How do you detect stale holds not released?**  
    Periodic sweeper job compares hold expiry and seat states; repairs inconsistencies.

21. **What if Kafka lags heavily?**  
    Keep core path synchronous in DB; non-critical async flows tolerate lag with replay.

22. **What if DB is saturated?**  
    Tighten admission control, reduce hold TTL, enable queue-only mode, prioritize checkout over browse writes.

## 18) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan (when interviewer is fast)
1. Clarify scope and constraints.
2. State key challenge: oversell prevention under spike.
3. Present core model: seat states + hold TTL + checkout idempotency.
4. Show HLD components and DB as source of truth.
5. Mention queue/waiting room for drops.
6. Cover 3 failure cases and mitigations.
7. End with trade-offs and scale path.

### 45-Minute Plan (full deep dive)
- 5 min: requirements and scale assumptions
- 8 min: API + data model
- 10 min: hold/checkout flows with concurrency control
- 7 min: reliability and failure recovery
- 5 min: observability/SLO
- 5 min: trade-offs/alternatives
- 5 min: follow-up scenario handling

## 19) What to Say if You’re Running Out of Time
"I optimized for correctness first: transactional seat state transitions prevent oversell, hold TTL ensures fairness, and idempotent checkout plus reconciliation handles payment uncertainty. Then I layered scale using cache, queueing during drops, and async fan-out for non-critical work. If needed, I can now deep dive into multi-region strategy or hot event mitigation."

## 20) Revision Checklist
- Can explain seat state machine clearly.
- Can defend DB choice for correctness path.
- Can explain idempotency and reconciliation.
- Can discuss queue/waiting room under spike traffic.
- Can answer at least 15 follow-up questions confidently.
