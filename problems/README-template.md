# System Design Problem Template

## 1) Problem Statement
- One-line statement of the system to design.
- Clarify business objective.

## 2) Scope and Assumptions
### In Scope
- Core user journeys.
- Core APIs and data flows.

### Out of Scope
- Explicitly list excluded features.

### Assumptions
- Traffic assumptions.
- Region/tenant assumptions.

## 3) Functional Requirements
- FR1
- FR2
- FR3

## 4) Non-Functional Requirements
- Availability target (e.g., 99.9%+)
- Latency target (p95/p99)
- Durability and consistency needs
- Security and compliance needs
- Cost constraints

## 5) Capacity and Estimation (Back-of-the-envelope)
- DAU/MAU or request rate
- Read/write QPS
- Storage growth per day/month
- Peak traffic multiplier

## 6) API Design
### Public APIs
- `POST /...`
- `GET /...`
- `PATCH /...`

### Internal APIs / Events
- Topic names and event contracts

## 7) Data Model
- Entities and keys
- Indexes and partitioning
- Retention and archival policy

## 8) High-Level Design (HLD)
- Clients
- Edge/API gateway
- Core services
- Data stores
- Async messaging
- Cache and search

### Draw.io Diagram
- Add one `.drawio` architecture diagram file per problem.
- Include the diagram file path in this section.
- Keep the diagram at component level first, then add sequence diagram if needed.

## 9) Design Decisions
- Decision 1: what was chosen and why
- Decision 2: what was chosen and why
- Decision 3: what was chosen and why
- Explicitly note alternatives considered.

## 10) Deep Dive Components
- Component A: internals and trade-offs
- Component B: internals and trade-offs
- Component C: internals and trade-offs

## 11) Reliability, Failure Handling, and Recovery
- Failure scenarios
- Retry/idempotency strategy
- DLQ/replay strategy
- Degradation strategy

## 12) Security, Privacy, and Compliance
- Authn/authz model
- Encryption and key management
- Auditability and governance

## 13) Observability and SLOs
- SLIs/SLOs
- Dashboards
- Alerting and runbooks

## 14) Trade-offs and Alternatives
- Option A vs B
- Cost-performance trade-offs

## 15) Interview Follow-up Questions (with answers)
- 15–25 likely follow-ups and concise answers.

## 16) 10-Minute vs 45-Minute Interview Answer Plan
### 10-Minute Plan
- Bullet sequence to answer quickly.

### 45-Minute Plan
- Deep-dive sequence and time split.

## 17) What to Say if You’re Running Out of Time
- Concise wrap-up summary.

## 18) Revision Checklist
- Requirements covered
- Data model covered
- Scaling and failure covered
- Follow-ups practiced
