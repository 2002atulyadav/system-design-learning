# Design URL Shortener

## 1) Problem Statement
Design a Bitly-like URL shortener that creates short links, redirects at very low latency, supports custom aliases and expiration, and captures click analytics at internet scale.

## 2) Scope and Assumptions

### In Scope
- Create short URL for long URL.
- Resolve short URL to destination via redirect.
- Optional custom alias support.
- Link expiration and disable/delete controls.
- Basic analytics: clicks by time, country, referrer, device.

### Out of Scope
- Full ad-tech attribution platform.
- Deep anti-phishing ML model internals.
- Enterprise billing and seat management.

### Assumptions
- Read-heavy workload (redirects >> creates).
- Global users; edge latency matters.
- Some links become extremely hot (viral spikes).

## 3) Functional Requirements
- User can create a short link from valid long URL.
- User can choose custom alias (if available).
- Accessing short link issues HTTP redirect to long URL.
- User can set expiry date and deactivate links.
- System tracks click analytics asynchronously.
- Admin can block malicious links.

## 4) Non-Functional Requirements
- Availability:
  - Redirect path 99.99%
  - Create API 99.9%
- Latency:
  - Redirect p95 < 50ms (cache hit), p95 < 150ms (cache miss)
  - Create p95 < 250ms
- Scalability: billions of links, millions of redirects/min.
- Durability: link mappings should not be lost.
- Security: abuse prevention, safe redirect handling.

## 5) Capacity Estimation (Interview Math)
Assume:
- 100M DAU
- New links/day: 200M
- Redirects/day: 20B
- Peak redirect QPS: 500k/s

Storage estimate:
- Mapping record ~250B average (id, URL, metadata)
- 200M/day => ~50GB/day raw
- With indexes + replication: ~200GB/day
- 1 year: ~70TB+ (order-of-magnitude)

Analytics events:
- 20B click events/day (must be asynchronous and sampled/aggregated for cost)

## 6) API Design

### Public APIs
- `POST /v1/links`
  - Request: `{ longUrl, customAlias?, expiresAt?, idempotencyKey }`
  - Response: `{ shortCode, shortUrl, status }`
- `GET /{shortCode}` -> HTTP 301/302 redirect
- `GET /v1/links/{shortCode}`
- `PATCH /v1/links/{shortCode}` (activate/deactivate/expiry)
- `DELETE /v1/links/{shortCode}`
- `GET /v1/links/{shortCode}/analytics?from=&to=`

### Internal Events
- `link-created`
- `link-updated`
- `link-deactivated`
- `redirect-clicked`
- `link-flagged-abusive`

## 7) Data Model

### Core Entities
- `Link(short_code, long_url, owner_id, created_at, expires_at, status, checksum, metadata)`
- `AliasReservation(alias, owner_id, reserved_at, expires_at)`
- `LinkClick(event_id, short_code, ts, ip_hash, ua_hash, referrer, country, device)`
- `LinkPolicy(short_code, risk_level, block_reason, reviewed_by, updated_at)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Indexing
- PK: `short_code`
- Alias uniqueness index on `alias`
- Owner list index: `(owner_id, created_at DESC)`

### Store choices
- Key-value or relational store for mapping (`short_code -> long_url`).
- Redis/CDN edge cache for redirect hot path.
- Kafka + analytics warehouse for click aggregation.

## 8) High-Level Design (HLD)
1. Create API validates URL and optional alias.
2. ID Generator issues unique short code (base62).
3. Mapping stored in primary DB and cached.
4. Redirect requests hit edge/cache first, fallback DB on miss.
5. Redirect emits click event asynchronously to Kafka.
6. Analytics pipeline aggregates clicks and updates reporting store.
7. Abuse service can mark links blocked and invalidate cache.

### Draw.io Diagram
- Diagram file: `problems/diagrams/05-url-shortener.drawio`

## 9) Design Decisions

1. **Base62 short codes**  
   Compact, URL-safe, human-shareable IDs.

2. **Cache-first redirect path**  
   Redirect is the dominant traffic path; caching minimizes latency and DB load.

3. **Async analytics ingestion**  
   Redirect latency stays low while click data is processed downstream.

4. **Idempotent create API**  
   Handles client retries without duplicate link creation.

5. **Abuse check in create + runtime blocklist checks**  
   Balances safety and latency while enabling post-creation remediation.

## 10) Deep Dive Components

### A) Short Code Generation
Options:
- Global counter + base62 encoding
- Snowflake-style ID + base62
- Random code with collision check

Chosen baseline: snowflake-like unique ID + base62.
- Avoids central bottleneck.
- Time-sortable and horizontally scalable.

### B) Redirect Serving Path
1. Receive `GET /{shortCode}`.
2. Check edge/Redis cache.
3. On miss, read DB mapping and populate cache.
4. Validate status/expiry/abuse policy.
5. Return 301/302 and asynchronously emit click event.

### C) Analytics Pipeline
- Click events -> Kafka -> stream processor.
- Aggregate by minute/hour/day and dimensions.
- Write summarized metrics to analytics store.
- Optional sampling for ultra-high-volume links.

### D) Abuse and Safety Controls
- URL reputation checks at creation.
- Domain allow/deny lists.
- Runtime safe-browsing checks for flagged campaigns.
- Admin takedown flows with rapid cache invalidation.

## 11) Reliability, Failure Handling, and Recovery

### Failure scenarios
- Cache outage:
  - Redirect falls back to DB with rate protection.
- DB partial outage:
  - Serve cached links; graceful degradation for cold links.
- Kafka analytics outage:
  - Redirect unaffected; buffer/retry events.
- Duplicate create due to retry:
  - Idempotency key and unique constraints.

### Retry and idempotency
- `idempotencyKey` for create operations.
- Exponential backoff for downstream event publishing.
- DLQ for malformed click events.

### DR strategy
- Multi-AZ primary DB + read replicas.
- Periodic snapshots and PITR.
- Multi-region cache with fallback to home region DB.

## 12) Security, Privacy, and Compliance
- Validate and normalize destination URLs.
- Protect against open redirect abuse patterns.
- Hash or tokenize IP/UA for analytics privacy.
- Rate-limit create API per user/IP.
- Audit logs for admin block/unblock actions.

## 13) Observability and SLOs

### SLIs
- Redirect success rate
- Redirect latency p95/p99
- Cache hit ratio
- Create API success/latency
- Click event ingestion lag

### Alerts
- Cache hit ratio drop
- Redirect error spike for hot links
- Analytics consumer lag beyond threshold
- Sudden abuse pattern spikes

### Dashboards
- Redirect QPS by region
- Top hot links and miss ratio
- Create -> click conversion trends
- Abuse blocks over time

## 14) Trade-offs and Alternatives

### 301 vs 302 redirect
- 301 improves browser/cache performance but harder for dynamic destination changes.
- 302 offers flexibility but slightly less cache efficiency.
- Decision: default 302 for editable links, 301 for immutable links.

### Random vs sequential codes
- Random improves unpredictability but collision checks required.
- Sequential easier and compact but can leak growth patterns.
- Decision: generated unique IDs with optional obfuscation.

### Strong consistency vs eventual for updates
- Strong consistency simplifies correctness for immediate edits.
- Eventual can serve stale redirects briefly.
- Decision: strong write to source DB + cache invalidation.

### Full click logs vs aggregated only
- Full logs give deep analytics but huge storage cost.
- Aggregated reduces cost but less forensic detail.
- Decision: configurable retention with aggregation tiers.

## 15) Follow-up Interview Questions with Strong Answers

1. **How do you avoid collisions in short codes?**  
   Use globally unique ID generation and uniqueness constraint in DB.

2. **How do you handle hot links?**  
   Edge caching, pre-warming, and region-local replicas.

3. **Why async analytics?**  
   Keeps redirect latency low and isolates heavy write volume.

4. **Can users edit destination URL?**  
   Yes, with versioned metadata and immediate cache invalidation.

5. **How to block malicious links quickly?**  
   Set blocked status in DB and push cache purge event.

6. **How do you support custom aliases?**  
   Reserve alias with uniqueness lock and ownership checks.

7. **How to make links unguessable?**  
   Add randomness/obfuscation in code generation.

8. **How to handle expired links?**  
   Redirect service checks expiry and returns configured fallback page.

9. **Can this support QR campaigns?**  
   Yes, attach campaign metadata and track per-link analytics.

10. **How do you protect create API from abuse?**  
    Rate limits, CAPTCHA/challenge, and domain risk scoring.

11. **What about vanity URL squatting?**  
    Alias policy, reservation expiry, and trademark/admin controls.

12. **How do you scale DB reads?**  
    Maximize cache hit and use replicas for misses.

13. **How do you test redirect correctness?**  
    Contract tests for status/expiry/blocked states + load tests.

14. **How do you ensure idempotent create?**  
    Store request fingerprint keyed by idempotency token.

15. **How do you manage click fraud?**  
    Bot filtering, anomaly detection, and invalid-click labeling.

16. **What consistency is needed for analytics UI?**  
    Eventual consistency is acceptable.

17. **How do you shard link storage?**  
    Hash partition by short code prefix.

18. **How do you support data residency?**  
    Region-specific storage with geo routing.

19. **How do you reduce cold miss latency?**  
    Tiered caches and async prefetch for trending links.

20. **What if DB goes fully down?**  
    Serve cached set + degraded mode for uncached links.

21. **How do you purge deleted links globally?**  
    Broadcast invalidation via pub/sub to edge caches.

22. **How do you estimate cost?**  
    Model by redirect QPS, cache hit ratio, analytics retention tier.

## 16) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan
1. Clarify read-heavy nature and latency target.
2. Present HLD (create, redirect, analytics split).
3. Explain code generation and cache-first redirect.
4. Cover abuse controls and failure handling.
5. Summarize trade-offs.

### 45-Minute Plan
- 5 min: requirements and assumptions
- 8 min: API + schema
- 10 min: redirect hot path and caching
- 7 min: code generation and consistency
- 5 min: analytics pipeline
- 5 min: reliability/security
- 5 min: trade-offs and follow-ups

## 17) What to Say if You’re Running Out of Time
"I optimized URL shortener design around a cache-first redirect path, globally unique short-code generation, and asynchronous analytics ingestion. This keeps user latency low while preserving durability and observability. I can next deep-dive into hot-link mitigation, abuse controls, or multi-region consistency."

## 18) Revision Checklist
- Can explain short-code generation choices and collision handling.
- Can defend cache-first redirect architecture.
- Can explain async analytics and retention tiers.
- Can describe abuse protection and takedown flow.
- Can answer at least 15 follow-up questions confidently.
