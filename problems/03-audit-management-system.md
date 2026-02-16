# Design Audit Management System

## 1) Problem Statement
Design an enterprise audit management platform that ingests high-volume audit events from multiple systems, preserves tamper-evident immutable logs, enables fast compliance search/reporting, and enforces retention/legal hold policies.

## 2) Scope and Assumptions

### In Scope
- Ingest audit events via APIs and stream collectors.
- Schema validation and enrichment (tenant, actor, source, trace IDs).
- Immutable append-only storage with integrity guarantees.
- Searchable hot store for compliance investigations.
- Retention, archival, legal hold, and export workflows.
- RBAC-based access and full audit-of-audit actions.

### Out of Scope
- SIEM detection rule engine internals.
- End-user app analytics dashboards.
- Full incident response orchestration tooling.

### Assumptions
- Multi-tenant SaaS with enterprise isolation requirements.
- 5–10 year retention for many event classes.
- Some tenants require region-local data residency.
- Write-heavy ingestion, read-bursty investigation patterns.

## 3) Functional Requirements
- Producer systems can submit audit events reliably.
- Each event gets immutable ID, timestamp, tenant, and integrity metadata.
- Compliance users can query by actor, entity, action, time range, IP, result.
- System can produce signed compliance exports.
- Retention policy runs automatically by event class/tenant policy.
- Legal hold prevents deletion for scoped records.
- Every read/export/policy change is itself audited.

## 4) Non-Functional Requirements
- Availability:
  - Ingestion path: 99.9%
  - Query/reporting: 99.95%
- Latency:
  - Ingestion ACK p95 < 300ms
  - Hot-query p95 < 2s for bounded range
- Durability: no acknowledged event loss.
- Integrity: tamper evidence and chain-of-custody proofs.
- Compliance: tenant isolation, retention control, auditable access.
- Scalability: sustained high throughput (100k+ events/sec peak global).

## 5) Capacity Estimation (Interview Math)
Assume:
- 2,000 enterprise tenants
- Average 5M events/day/tenant for large customers, long-tail much lower
- Aggregate average: 2B events/day
- Peak ingest: 150k events/sec

Event size assumptions:
- Raw event payload: 1KB
- Enriched + metadata + index overhead: 2.5–3KB/event
- Storage/day: ~5–6TB/day
- 1 year raw+indexed hot/warm: multi-PB range (requires tiering/archival)

Query load:
- 5k QPS average, 20k QPS burst during incidents/audits
- Export jobs are heavy; should run async with quotas.

## 6) API Design

### Public/Producer APIs
- `POST /v1/audit/events`
  - Request: `{ tenantId, source, schemaVersion, events[] }`
  - Response: `{ acceptedCount, rejectedCount, requestId }`
- `POST /v1/audit/events/stream` (optional chunked ingestion)
- `GET /v1/audit/events/{eventId}`

### Compliance Query APIs
- `POST /v1/audit/search`
  - Filters: actor, action, resource, result, IP, time range, correlationId
- `POST /v1/audit/export`
  - Request: query + format (`csv|json|parquet`) + signature options
- `GET /v1/audit/export/{jobId}`

### Policy/Admin APIs
- `POST /v1/audit/policies`
- `POST /v1/audit/legal-holds`
- `DELETE /v1/audit/legal-holds/{holdId}`

### Internal Events
- `audit-event-ingested`
- `audit-event-validation-failed`
- `audit-archive-moved`
- `audit-retention-deleted`
- `audit-export-generated`
- `audit-accessed`

## 7) Data Model

### Core Entities
- `AuditEvent(event_id, tenant_id, source, actor_id, action, resource_type, resource_id, outcome, event_time, ingest_time, payload_ref, hash, prev_hash, signature_ref)`
- `AuditIndex(tenant_id, event_time_bucket, actor_id, action, resource_id, outcome, event_id)`
- `RetentionPolicy(policy_id, tenant_id, event_class, retention_days, archive_tier, legal_hold_override)`
- `LegalHold(hold_id, tenant_id, scope_filter, reason, created_by, created_at, status)`
- `ExportJob(job_id, tenant_id, query_hash, status, file_ref, checksum, signed_by, created_at)`
- `AccessAudit(access_id, tenant_id, user_id, action, target, reason, created_at)`
- `OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, status)`

### Storage Strategy
- Ingestion log store: append-only immutable table/object batches.
- Hot query store: indexed columnar/search store for bounded window.
- Archive tier: object storage with WORM lock and lifecycle policies.

### Partitioning
- Primary partition by `(tenant_id, event_time_bucket)`.
- Secondary partition by source/event_class for large tenants.
- Keep policy and legal-hold metadata strongly consistent in relational store.

## 8) High-Level Design (HLD)
1. Producer systems send events to Ingestion Gateway.
2. Validation/Enrichment pipeline checks schema, enriches metadata, computes hash chain.
3. Write path stores immutable event records and outbox entry in single transaction boundary.
4. Outbox publishes to Kafka.
5. Consumers update hot query index, archive tier, analytics, and access audit trail.
6. Compliance Query Service reads from hot index + selective archive retrieval.
7. Policy Engine executes retention/deletion while respecting legal holds.
8. Export Service builds signed evidence bundles asynchronously.

### Draw.io Diagram
- Diagram file: `problems/diagrams/03-audit-management-system.drawio`

## 9) Design Decisions

1. **Append-only immutable event model**  
	Prevents destructive updates and simplifies evidentiary trust.

2. **Hash chaining per tenant stream**  
	Provides tamper evidence: each event links cryptographically to prior event segment.

3. **Hot + cold storage split**  
	Hot indexed store for fast investigations; WORM archive for long-term cost-effective retention.

4. **Policy engine as first-class service**  
	Retention/legal-hold logic is centralized and auditable.

5. **Async export pipeline**  
	Heavy report generation won’t degrade ingestion/query latency.

## 10) Deep Dive Components

### A) Ingestion and Integrity Pipeline
1. Receive batch with tenant-scoped auth.
2. Validate schema version and mandatory fields.
3. Enrich with standardized metadata (ingest timestamp, region, trace ID).
4. Compute deterministic canonical payload hash.
5. Attach chain hash (`prev_hash -> hash`) and optional signature reference.
6. Persist immutable event + outbox transactionally.

### B) Query and Investigation Service
- Query planner routes to hot store for recent data.
- For old time ranges, uses archive index + selective restore/read-through.
- Supports composable predicates and pagination cursors.
- Applies strict RBAC + attribute-based policy checks before result exposure.

### C) Retention and Legal Hold Engine
- Daily policy executor finds deletion-eligible partitions.
- Legal hold matcher excludes records under hold scope.
- Produces signed deletion manifests for auditability.
- Emits `audit-retention-deleted` and access logs for every operation.

### D) Export and Evidence Packaging
- Async job writes result set to immutable artifact.
- Generates checksum + optional digital signature.
- Stores metadata for chain-of-custody verification.

## 11) Reliability, Failure Handling, and Recovery

### Failure scenarios
- Ingestion write succeeded, Kafka publish failed:
  - Outbox reprocessor republishes safely.
- Schema registry outage:
  - Fallback to cached schema versions; reject unknown schema with retry guidance.
- Hot index lagging behind ingestion:
  - Query API shows freshness watermark and optionally reads from base store for exactness.
- Archive retrieval timeout:
  - Partial response with async continuation token.

### Retry and idempotency
- Producer idempotency key per batch (`tenant + source + requestId`).
- Deduplicate event IDs on ingest.
- Exponential backoff and DLQ for malformed/poison records.

### DR strategy
- Multi-AZ write path with quorum for acknowledged writes.
- PITR for metadata stores.
- Cross-region replicated archives with immutability lock retained.

## 12) Security, Privacy, and Compliance
- mTLS + signed tokens for producer authentication.
- Tenant-isolated encryption keys (KMS/HSM backed).
- Field-level masking/tokenization for sensitive payload data.
- RBAC + ABAC for compliance investigators.
- Full audit logs for query, export, policy changes, and hold actions.
- Region pinning for residency-bound tenants.

## 13) Observability and SLOs

### SLIs
- Ingestion success/validation failure ratio
- Event lag to hot index freshness
- Query latency by filter complexity
- Export completion time
- Retention job correctness (eligible vs deleted counts)

### Alerts
- Hash chain discontinuity detected
- Retention executor deleting held records (critical)
- Export signing failure
- Ingestion backlog growth and partition hotspots

### Dashboards
- Tenant ingest throughput and failure reasons
- Freshness watermark by region
- Query p95/p99 by time-window size
- Policy action audit trail health

## 14) Trade-offs and Alternatives

### Strict immutability vs correction workflows
- Immutability improves trust but complicates corrections.
- Approach: append correction/supersede events, never mutate originals.

### Full indexing vs selective indexing
- Full indexing gives faster arbitrary search, but high ingest cost.
- Selective indexed fields + archive scan fallback controls cost.

### Real-time query consistency vs ingest performance
- Synchronous indexing improves freshness but hurts write throughput.
- Async indexing scales better with bounded freshness SLO.

### Per-event signature vs segment signature
- Per-event signatures are strongest but expensive.
- Segment signatures (batch merkle/chain) reduce cost with strong enough assurances.

## 15) Follow-up Interview Questions with Strong Answers

1. **How do you prove events were not altered?**  
	Use canonical hashing + hash chaining + signed manifests.

2. **How do you handle late-arriving events?**  
	Store with original event_time and ingest_time; query supports both dimensions.

3. **Can producers overwrite event records?**  
	No; only append allowed. Corrections are separate events.

4. **How do you enforce tenant isolation?**  
	Partition keys, auth scopes, and encryption key segregation per tenant.

5. **What if legal hold conflicts with retention policy?**  
	Legal hold always takes precedence and blocks deletion.

6. **How do you keep query fast at PB scale?**  
	Time+tenant partitioning, selective indexing, hot/cold tiering.

7. **How do you prevent replay duplicates from producers?**  
	Idempotency key + unique event IDs with dedup checks.

8. **How are exports trusted in court/audit?**  
	Signed artifacts with checksum and chain-of-custody metadata.

9. **What happens if hashing service fails?**  
	Ingestion can buffer/retry; no event acknowledged without integrity metadata.

10. **How to support schema evolution?**  
	 Versioned schemas and backward-compatible readers; reject incompatible writes.

11. **Do you delete from archive immediately?**  
	 No; lifecycle orchestrated with deletion manifests and hold checks.

12. **Can investigators query across tenants?**  
	 Only for privileged platform roles with explicit audited access scopes.

13. **How do you detect tampering in storage layer?**  
	 Periodic chain verification jobs and signature validation.

14. **Why async export jobs?**  
	 Export can be huge; async avoids blocking API and protects core SLOs.

15. **How do you cap noisy tenant impact?**  
	 Per-tenant quotas, admission control, and isolated partitions.

16. **What consistency is needed for dashboards?**  
	 Eventual consistency is acceptable; investigations need exact query semantics.

17. **How do you secure sensitive payload fields?**  
	 Encrypt and mask fields, role-gated reveal paths.

18. **How to recover from wrong retention config push?**  
	 Versioned policies + dry-run mode + delayed execution window + rollback.

19. **How do you test legal hold correctness?**  
	 Property tests for non-deletability under matching hold scopes.

20. **How to optimize storage costs?**  
	 Compression, cold tiering, selective indexing, and payload/reference split.

21. **How to integrate SIEM tools?**  
	 Stream connectors and export APIs with signed checkpoints.

22. **What SLO matters most?**  
	 Ingestion durability and integrity correctness are highest priority.

## 16) 10-Minute vs 45-Minute Interview Answer Plan

### 10-Minute Plan
1. Clarify compliance goals and integrity requirements.
2. Present immutable append-only model + hash chain.
3. Show HLD with ingest, hot query, archive, policy engine.
4. Explain retention/legal hold precedence.
5. Cover one failure scenario and tamper-evidence strategy.
6. Summarize trade-offs.

### 45-Minute Plan
- 5 min: requirements + constraints
- 8 min: data model + integrity design
- 8 min: ingestion and idempotency path
- 7 min: query/hot-cold architecture
- 7 min: retention/legal hold and compliance operations
- 5 min: reliability/observability
- 5 min: trade-offs and follow-ups

## 17) What to Say if You’re Running Out of Time
"I optimized for evidentiary trust first: immutable append-only events, cryptographic tamper evidence, and auditable policy operations. I then scaled the system using tenant+time partitioning with hot/cold storage tiers. Retention and legal hold are explicit control planes so compliance rules are enforceable and verifiable."

## 18) Revision Checklist
- Can explain hash-chain tamper evidence clearly.
- Can justify hot/cold storage split and indexing strategy.
- Can explain retention vs legal hold precedence confidently.
- Can discuss idempotent ingestion and replay safety.
- Can answer at least 15 follow-up questions without notes.
