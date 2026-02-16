# Design Rate Limiter as a Service

## 1) Problem Statement
Design a centralized, multi-tenant rate limiter service used by many APIs to enforce quotas and burst limits with low-latency decisions, high availability, and flexible policies.

## 2) Scope and Assumptions

### In Scope
- Per-key rate limiting decisions (`allow/deny`).
- Multiple algorithms (token bucket, fixed/sliding window).
- Hierarchical policy keys (tenant, user, endpoint, IP).
- Policy management APIs and propagation.
- Metrics, auditing, and emergency overrides.

### Out of Scope
- Full WAF/bot management platform.
- End-user billing and invoicing pipelines.
- Advanced ML anomaly detection internals.

### Assumptions
- Decision path must be sub-10ms for most requests.
- Services can use SDK/sidecar for local fast path.
- Some endpoints must fail-closed; others fail-open.

## 3) Functional Requirements
- Client checks `isAllowed(key, policyContext)` before request processing.
- Service supports per-second/per-minute/per-day limits.
- Supports burst capacity and sustained rate control.
- Policies can be updated with near-real-time propagation.
- Provides headers/counters (`remaining`, `resetAt`).
- Supports manual override for incident response.

## 4) Non-Functional Requirements
- Availability: 99.99% decision service.
- Latency: p95 < 5ms in local path, p95 < 15ms remote path.
- Scalability: millions of keys, millions of checks/sec.
- Correctness: bounded over-allow under partition conditions.
- Isolation: one noisy tenant should not impact others.

## 5) Capacity Estimation (Interview Math)
Assume:
- 10k client services
- 2M checks/sec average, 10M checks/sec peak
- 200M active keys/day

State estimate:
- Counter state per active key ~80B -> 16GB active memory footprint (plus overhead)
- Replication and metadata multiply footprint 2x–3x

Policy updates:
- 1M policy changes/day including temporary overrides
- Propagation target < 5s for 95% updates

## 6) API Design

### Decision APIs
- `POST /v1/ratelimit/check`
  - Request: `{ key, tenantId, routeId, algorithmHint?, now }`
  - Response: `{ allowed, remaining, resetAt, policyVersion }`
- `POST /v1/ratelimit/check-batch`

### Policy APIs
- `POST /v1/policies`
- `PATCH /v1/policies/{policyId}`
- `GET /v1/policies/{policyId}`
- `POST /v1/policies/{policyId}/override`

### Internal Events
- `policy-updated`
- `policy-invalidated`
- `limit-breached`
- `ratelimit-anomaly-detected`

## 7) Data Model

### Core Entities
- `Policy(policy_id, tenant_id, scope, algorithm, limit, window_ms, burst, mode, version, updated_at)`
- `KeyCounter(partition_key, key, token_count, last_refill_at, window_start, version)`
- `Override(override_id, tenant_id, scope, action, expires_at, reason)`
- `DecisionAudit(decision_id, key, policy_id, allowed, remaining, ts, node_id)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Store choices
- In-memory distributed store (e.g., Redis-like) for hot counters.
- Relational/config store for policies and overrides.
- Kafka for policy invalidation and analytics stream.

### Partitioning
- Consistent hash by `(tenant_id + key)`.
- Hot-key mitigation via virtual shards and localized queueing.

## 8) High-Level Design (HLD)
1. Client SDK/sidecar performs local cache check for policy and optional token shadow state.
2. On cache miss or strict mode, request goes to Decision Engine.
3. Decision Engine reads policy and updates counters atomically in distributed counter store.
4. Returns allow/deny + metadata headers.
5. Policy Service publishes updates/invalidation events.
6. Telemetry pipeline aggregates deny rates, latency, and anomalies.

### Draw.io Diagram
- Diagram file: `problems/diagrams/06-rate-limiter-as-a-service.drawio`

## 9) Design Decisions

1. **Token bucket default algorithm**  
   Handles burst traffic while enforcing average throughput.

2. **Local SDK cache + centralized authority**  
   Reduces latency while retaining centralized policy control.

3. **Atomic counter operations in distributed store**  
   Ensures correctness under concurrency.

4. **Policy versioning with invalidation events**  
   Guarantees controlled rollout and fast consistency convergence.

5. **Per-endpoint fail mode (`open`/`closed`)**  
   Supports business-critical availability/security trade-offs.

## 10) Deep Dive Components

### A) Decision Engine
Flow:
1. Resolve applicable policy hierarchy (tenant -> route -> user/IP).
2. Evaluate override and emergency rules.
3. Apply algorithm (token bucket/sliding window).
4. Atomically update counter and return decision metadata.

### B) Policy Propagation
- Policy updates written to config store with version bump.
- Invalidation events fan-out via pub/sub.
- SDK/sidecar refreshes cached policy by version.
- Staleness budget enforced (e.g., max 5s drift).

### C) Counter Store Semantics
- Use Lua/CAS atomic ops for update + read remaining.
- TTL-based cleanup for inactive keys.
- Hot key protection with per-key queueing/backoff.

### D) Multi-Algorithm Support
- Token bucket: default for API traffic.
- Sliding window: better fairness for strict enforcement.
- Fixed window: simple and cheap for coarse limits.

## 11) Reliability, Failure Handling, and Recovery

### Failure scenarios
- Counter store node failure:
  - Replica failover and rehash keys.
- Policy service outage:
  - Continue with cached policies until staleness threshold.
- Network partition:
  - Endpoint-specific fail-open/fail-closed behavior.
- SDK stale cache:
  - Version mismatch detection and forced refresh.

### Retry and idempotency
- Decision checks are stateless idempotent calls.
- Policy updates use optimistic version checks.
- DLQ for failed policy propagation events.

### DR strategy
- Multi-AZ deployment for decision and counter clusters.
- Policy store backups + PITR.
- Warm standby region with policy replication.

## 12) Security, Privacy, and Compliance
- mTLS between clients and rate limiter service.
- Signed service identities and tenant-scoped authz.
- Audit log for policy changes and overrides.
- PII-safe keying (hash user identifiers where required).
- Abuse-resistant admin controls (MFA for critical overrides).

## 13) Observability and SLOs

### SLIs
- Decision latency p95/p99
- Allow/deny ratio by endpoint
- Policy staleness age
- Counter store error rate
- Fail-open invocation count

### Alerts
- Latency spike on decision path
- Unexpected deny surge for critical APIs
- Policy propagation lag > threshold
- Counter hotspot detection

### Dashboards
- Top throttled tenants/endpoints
- Per-algorithm effectiveness and fairness
- Decision QPS by region
- Mode usage: fail-open vs fail-closed

## 14) Trade-offs and Alternatives

### Centralized only vs SDK-assisted
- Centralized-only simplifies correctness but adds latency and dependency.
- SDK-assisted reduces latency and blast radius but adds staleness risk.
- Decision: hybrid model.

### Strong global consistency vs eventual local consistency
- Strong consistency is costly and slower globally.
- Eventual with bounded staleness scales better.
- Decision: bounded staleness with strict mode option.

### Fail-open vs fail-closed
- Fail-open preserves availability but may allow abuse.
- Fail-closed protects resources but risks user-facing outages.
- Decision: per-endpoint configurable mode.

### Sliding window vs token bucket
- Sliding window more accurate fairness, heavier compute.
- Token bucket simpler and burst-friendly.
- Decision: token bucket default + sliding window optional.

## 15) Follow-up Interview Questions with Strong Answers

1. **Why token bucket over fixed window?**  
   Better burst handling and smoother traffic shaping.

2. **How do you avoid race conditions in counters?**  
   Atomic operations (Lua/CAS) in counter store.

3. **How do you handle hot keys?**  
   Virtual shards, per-key queueing, and adaptive throttling.

4. **Can limits be hierarchical?**  
   Yes, evaluate global tenant then endpoint/user/IP scopes.

5. **What if policy update lags?**  
   Use version checks and max-staleness fallback to strict mode.

6. **How do you expose rate-limit metadata to clients?**  
   Standard headers for remaining tokens and reset time.

7. **How to support burst promotions safely?**  
   Temporary override policies with expiry and audit.

8. **How do you test correctness?**  
   Property tests for algorithm invariants + concurrent load tests.

9. **What if counter store is down?**  
   Use endpoint fail mode and local emergency limits.

10. **How do you prevent tenant noisy-neighbor issues?**  
    Per-tenant partitions and quotas on decision infrastructure.

11. **Can you do weighted limits?**  
    Yes, consume variable token cost per request class.

12. **How do you support region-specific limits?**  
    Region dimension in policy scope and local counters.

13. **How do you audit policy tampering?**  
    Immutable policy-change logs with actor and reason.

14. **How to minimize false throttling?**  
    Better key choice, burst tuning, and endpoint-specific limits.

15. **How do you roll out new algorithms?**  
    Shadow mode evaluation before enforce mode.

16. **Do you count rejected upstream requests?**  
    Depends on policy; often yes to resist brute-force abuse.

17. **How do you sync clocks for window logic?**  
    Use monotonic server timestamps on decision nodes.

18. **How do you handle client retries?**  
    Optional request-id dedupe for expensive write endpoints.

19. **Can one service call batch checks?**  
    Yes, batch API reduces overhead for multi-resource requests.

20. **What key cardinality issues matter?**  
    Very high cardinality can bloat memory; use TTL and key compaction.

21. **How to estimate infra cost?**  
    Model by decision QPS, key cardinality, replication factor, and cache hit.

22. **How do you monitor fairness?**  
    Track denied percentiles across cohorts to catch bias/skew.

## 16) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan
1. Clarify use case and SLOs.
2. Present hybrid HLD (SDK + central engine).
3. Explain token bucket + atomic counters.
4. Cover policy propagation and fail modes.
5. Summarize trade-offs.

### 45-Minute Plan
- 5 min: requirements and constraints
- 8 min: API + data model
- 10 min: decision engine internals
- 7 min: policy propagation + consistency
- 5 min: reliability/security
- 5 min: observability and tuning
- 5 min: trade-offs/follow-ups

## 17) What to Say if You’re Running Out of Time
"I designed rate limiting as a hybrid system: low-latency local checks with centralized policy authority and atomic distributed counters. Token bucket provides burst-friendly control, while per-endpoint fail modes handle partition scenarios safely. I can next deep-dive into hot-key mitigation or policy consistency semantics."

## 18) Revision Checklist
- Can explain token bucket internals and alternatives.
- Can justify hybrid SDK + central model.
- Can discuss fail-open/fail-closed trade-offs.
- Can explain policy versioning and staleness bounds.
- Can answer at least 15 follow-up questions confidently.
