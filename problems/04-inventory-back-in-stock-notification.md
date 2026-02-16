# Design Inventory Back-in-Stock Notification System

## 1) Problem Statement
Design a quick-commerce back-in-stock notification system (like Zepto/Blinkit) where users subscribe to unavailable products and receive timely, non-spammy alerts when inventory becomes purchasable in their location.

## 2) Scope and Assumptions

### In Scope
- User subscribes to out-of-stock item for a specific delivery location.
- System consumes inventory availability updates from catalog/warehouse.
- Matching engine identifies eligible subscribers.
- Notification fan-out via push/SMS/email with user preferences.
- Dedupe, cooldown, and retry handling.
- Unsubscribe and notification history.

### Out of Scope
- Forecasting exact restock times.
- Pricing/promotion optimization models.
- Full recommendation engine for alternatives.

### Assumptions
- Inventory is location-aware (city/store/warehouse serviceability).
- Restock may be short-lived; low-latency notifications matter.
- High SKU count and highly skewed popular-product watchlists.
- Some locations have intermittent stock flaps (in/out frequently).

## 3) Functional Requirements
- User can subscribe/unsubscribe for back-in-stock alerts.
- Subscription can be scoped by `sku + location + channel preference`.
- System sends alert when SKU becomes purchasable (not just physically stocked).
- System avoids duplicate alerts in same stock window.
- System respects quiet hours, frequency caps, and channel opt-in.
- User can view notification status (sent, delivered, opened, clicked).
- Admin can define cooldown and throttling policies.

## 4) Non-Functional Requirements
- Availability:
  - Subscribe/unsubscribe API: 99.95%
  - Notification pipeline: 99.9%
- Latency:
  - Stock update to first notification p95 < 10s
  - Subscribe API p95 < 200ms
- Correctness:
  - No notification for unavailable/non-serviceable stock.
  - Dedup prevents repetitive spam in same restock window.
- Scalability:
  - Handle millions of active subscriptions and peak event spikes.
- Cost control:
  - Prioritize push over SMS where possible; rate limit expensive channels.

## 5) Capacity Estimation (Interview Math)
Assume:
- 20M MAU, 4M DAU
- Active subscriptions: 50M
- Daily new subscriptions: 5M
- Inventory events/day: 200M (all SKUs + locations)
- Peak inventory update burst: 80k events/sec

Notification assumptions:
- 5% of events trigger eligible stock windows -> 10M candidate triggers/day
- Avg 12 subscribers per trigger -> 120M notification attempts/day
- Channel split: 75% push, 20% email, 5% SMS

Storage rough order:
- Subscription record ~150B -> 50M => ~7.5GB raw (excluding indexes/replicas)
- Notification history 120M/day * ~200B => ~24GB/day raw (+ indexing overhead)

## 6) API Design

### User APIs
- `POST /v1/stock-alerts/subscribe`
  - Request: `{ userId, skuId, locationId, channels[], idempotencyKey }`
  - Response: `{ subscriptionId, status }`
- `POST /v1/stock-alerts/unsubscribe`
  - Request: `{ userId, subscriptionId }`
- `GET /v1/users/{userId}/stock-alerts`
- `PATCH /v1/users/{userId}/stock-alert-preferences`

### Internal Inventory APIs / Events
- `POST /v1/internal/inventory-events`
  - Request: `{ skuId, locationId, availableQty, reservedQty, sellableQty, eventTime }`
- Event topic: `inventory-updated`
- Event topic: `stock-window-opened`
- Event topic: `stock-window-closed`
- Event topic: `stock-alert-dispatched`

## 7) Data Model

### Core Entities
- `Subscription(sub_id, user_id, sku_id, location_id, channels, status, created_at, last_notified_at, cooldown_until)`
- `UserPreference(user_id, quiet_hours, channel_opt_in, max_alerts_per_day)`
- `InventoryState(sku_id, location_id, sellable_qty, updated_at, stock_window_id, version)`
- `StockWindow(stock_window_id, sku_id, location_id, opened_at, closed_at, state)`
- `DispatchLog(dispatch_id, sub_id, stock_window_id, channel, status, provider_ref, created_at)`
- `DeliveryEvent(dispatch_id, channel, event_type, event_time, metadata)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Indexing
- Subscription lookup index: `(sku_id, location_id, status)`
- User view index: `(user_id, status, created_at DESC)`
- Dedupe index: `(sub_id, stock_window_id, channel)` unique

### Store choices
- Relational DB for subscription consistency and dedupe constraints.
- Redis for hot subscription caches/counters and throttling.
- Kafka/PubSub for inventory and notification event pipelines.
- Optional columnar/log store for delivery analytics.

## 8) High-Level Design (HLD)
1. User creates subscription via API Gateway -> Subscription Service.
2. Inventory systems publish updates to Inventory Ingestion.
3. Inventory Processor computes `sellable` transitions and emits stock-window events.
4. Matching Engine finds active subscribers for `(sku, location)`.
5. Preference/Policy filter removes ineligible recipients (quiet hours, cap, cooldown).
6. Notification Orchestrator dispatches per channel with retry and fallback.
7. Delivery Tracker records provider callbacks and updates status.
8. Analytics pipeline tracks open/click/convert and tuning metrics.

### Draw.io Diagram
- Diagram file: `problems/diagrams/04-inventory-back-in-stock-notification.drawio`

## 9) Design Decisions

1. **Stock-window abstraction (`opened`/`closed`)**  
   Notifications trigger once per window, preventing repeated spam during quantity jitter.

2. **`SellableQty` over raw stock quantity**  
   Uses true purchasable inventory (after reservations/holds), improving notification correctness.

3. **Event-driven matching pipeline**  
   Decouples inventory updates from notification dispatch for scale and resilience.

4. **Dedupe constraint per subscription + stock window + channel**  
   Guarantees idempotent notification attempts.

5. **Policy-first dispatch**  
   Preference/cooldown/cap checks before provider call lower cost and user fatigue.

## 10) Deep Dive Components

### A) Stock Window Detector
- Consumes `inventory-updated` stream.
- Computes `sellable_qty` transitions:
  - `0 -> >0`: open window
  - `>0 -> 0`: close window
- Maintains versioned `InventoryState` to reject stale updates.
- Emits `stock-window-opened/closed` events.

### B) Subscriber Matching Engine
- On `stock-window-opened`, fetches subscriptions by `(sku, location)`.
- Applies filters: active status, user preference, cooldown, daily cap.
- Batches dispatch tasks to downstream queue for controlled fan-out.

### C) Notification Orchestrator
- Channel strategy:
  - Prefer push
  - Fallback to email/SMS per user policy and urgency
- Uses provider adapters with per-channel retry semantics.
- Stores dispatch status and emits lifecycle events for analytics.

### D) Dedupe and Anti-Spam Layer
- Unique key `(sub_id, stock_window_id, channel)` prevents duplicate send.
- Cooldown window (e.g., 6–24h) per subscription.
- Global and per-user frequency caps protect trust and cost.

## 11) Reliability, Failure Handling, and Recovery

### Failure scenarios
- Inventory event duplicated/out-of-order:
  - Version checks and idempotent transition logic.
- Notification provider outage:
  - Retry with exponential backoff + alternate channel fallback.
- Matching engine restart during fan-out:
  - Work queue checkpointing; idempotent dispatch keys avoid duplicates.
- DB write success but event publish failure:
  - Outbox processor retries publish.

### Retry and idempotency
- Subscription APIs require idempotency key.
- Dispatch attempts are idempotent via dedupe keys.
- DLQ for permanently failing provider payloads.

### DR and resilience
- Multi-AZ database and queue clusters.
- Replay from inventory event log to reconstruct stock windows.
- Backpressure controls under surge events.

## 12) Security, Privacy, and Compliance
- OAuth/JWT for user APIs, mTLS for internal services.
- PII minimization in event payloads; encrypt user contact fields.
- Consent and opt-in tracking for email/SMS channels.
- Audit trail for preference changes and notification dispatch.
- Region-aware data handling where required.

## 13) Observability and SLOs

### SLIs
- Stock-open to first-dispatch latency
- Dispatch success rate by channel/provider
- Duplicate notification rate
- False-positive notification rate (not purchasable on click)
- Unsubscribe-after-notification rate (fatigue signal)

### Alerts
- Provider error spikes
- Dispatch queue lag beyond threshold
- Stock-window detector lag
- Abnormal duplicate dispatch attempts

### Dashboards
- Trigger funnel: inventory update -> window opened -> matched -> sent -> clicked -> converted
- SKU/location heatmap of notification effectiveness
- Channel cost vs conversion efficiency

## 14) Trade-offs and Alternatives

### Immediate dispatch vs batched dispatch
- Immediate gives fastest user experience.
- Batched smooths spikes and reduces provider throttling risk.
- Decision: near-real-time micro-batching (e.g., 1–3s window).

### Push-only vs multi-channel
- Push is cheaper/faster but may miss unreachable users.
- Multi-channel improves reach but increases cost/spam risk.
- Decision: preference-based tiered channel fallback.

### Strict location granularity vs broader region
- Strict granularity improves relevance.
- Broader region may over-notify users for non-serviceable stock.
- Decision: strict serviceable location keying.

### Event-time vs processing-time triggers
- Event-time is semantically accurate but harder with delayed events.
- Processing-time is simpler but less accurate.
- Decision: event-time with bounded lateness handling.

## 15) Follow-up Interview Questions with Strong Answers

1. **How do you avoid sending duplicate alerts?**  
   Use unique dedupe key `(sub_id, stock_window_id, channel)` and idempotent dispatch workflow.

2. **Why use stock windows?**  
   They collapse noisy quantity flaps into one alert opportunity and reduce spam.

3. **What if stock appears for 10 seconds only?**  
   Low-latency dispatch path + push-first strategy; still bounded by user/device reachability.

4. **How do you prevent false alerts?**  
   Trigger on `sellable_qty` not raw inventory; verify serviceability before send.

5. **How do you handle inventory update reordering?**  
   Maintain version/timestamp checks and ignore stale updates.

6. **How do you cap notification fatigue?**  
   Per-user daily caps, cooldown windows, and quiet-hour policies.

7. **Can users subscribe to many stores?**  
   Yes, model subscriptions per `(sku, location)` and cap max active subscriptions if needed.

8. **How do you prioritize channels?**  
   Push first for speed/cost, then email/SMS fallback by user preference and urgency.

9. **What if notification provider is down?**  
   Retry with backoff, failover provider, and optionally fallback channel.

10. **How do you measure success?**  
    Click-through rate, conversion-to-order rate, latency-to-dispatch, and unsubscribe spikes.

11. **How do you support unsubscribe instantly?**  
    Status update in primary store + cache invalidation before dispatch read.

12. **How to prevent abuse (bots mass-subscribing)?**  
    Per-user/device limits, captcha/challenge, and anomaly detection.

13. **Can this work with store-level inventory?**  
    Yes; key by fulfillment node or serviceable cluster.

14. **How do you test this design?**  
    Load test burst events, property tests for dedupe, chaos tests on providers.

15. **How do you control SMS cost?**  
    Use policy engine to limit SMS to high-intent users or premium categories.

16. **What consistency is required for subscription list UI?**  
    Read-your-write is ideal; eventual consistency acceptable for analytics.

17. **How do you handle multilingual notifications?**  
    Template service with locale fallback and SKU name localization.

18. **How do you backfill missed events?**  
    Replay from inventory log with idempotent stock-window generation.

19. **How to avoid notifying already ordered users?**  
    Optional suppression check for recent successful purchase of same SKU/location.

20. **How do you throttle hotspot SKUs?**  
    Priority queues and token buckets per SKU/location.

21. **Should we notify all subscribers at once?**  
    Usually in prioritized batches to avoid oversubscription and provider spikes.

22. **How do you support A/B experiments?**  
    Variant assignment in orchestrator; log experiment IDs in dispatch events.

## 16) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan
1. Clarify trigger semantics: purchasable stock in user location.
2. Present HLD and stock-window concept.
3. Explain matching + dedupe + preference checks.
4. Cover retry/fallback and anti-spam controls.
5. Summarize key trade-offs.

### 45-Minute Plan
- 5 min: requirements and constraints
- 8 min: APIs + data model
- 10 min: stock-window detector and matching flow
- 7 min: dispatch, dedupe, and throttling
- 5 min: reliability/observability
- 5 min: trade-offs
- 5 min: follow-up scenarios

## 17) What to Say if You’re Running Out of Time
"I designed the system around relevance, speed, and trust: alerts are triggered by sellable inventory transitions, deduped per stock window, and filtered by user preferences before dispatch. The architecture is event-driven for scale, with idempotent dispatch and provider fallback for reliability. If needed, I can deep-dive into dedupe invariants or hotspot SKU handling."

## 18) Revision Checklist
- Can explain stock-window abstraction and why it matters.
- Can defend dedupe key design and cooldown policies.
- Can describe out-of-order inventory event handling.
- Can discuss channel strategy and cost controls.
- Can answer at least 15 follow-up questions confidently.
