# 06 — Backend Architecture

---

## 1. Purpose and Scope

This module defines technology-agnostic backend architecture standards covering modular boundaries, domain modelling, persistence, transactions, concurrency, query performance, asynchronous work, and observability. It does not mandate a specific language, web framework, database engine, or ORM.

---

## 2. Three-Level Architectural View

- **Conceptual:** Business capabilities, authoritative invariants, ownership of state, and domain events/workflows.
- **Logical:** Transport/API layer → application/use-case layer → domain model & invariants → persistence/integration adapters, with dependencies pointing inward toward domain rules.
- **Physical:** Process/deployment topology (modular monolith first unless scaling/isolation justifies extraction), database instances, caches, background workers, and reverse-proxy ingress.

---

## 3. Modularity and Domain Boundaries

### Start With a Modular Monolith

- **Recommended:** Default to a **modular monolith** with strict internal module boundaries before introducing distributed microservices. Distributed boundaries add network failure modes, eventual consistency, deployment coupling, and observability overhead that rarely pay off at low/medium scale.
- **Normative:** Separate **shared infrastructure** (auth plumbing, logging, database pooling, outbox/jobs, rate limiting) from **feature-specific domain logic and external integrations** so one integration change does not ripple across unrelated domains.
- **Normative:** Enforce **clear dependency direction**: transport handlers translate DTOs and invoke use cases; domain logic MUST NOT depend directly on HTTP frameworks, UI formatting, or raw request objects.
- **Recommended:** Apply SOLID principles and classical design patterns only where they clarify boundaries or isolate genuine variation—never to inflate indirection.

---

## 4. Data Integrity, Transactions, and Concurrency

### Protect Invariants at the Authoritative Boundary

Client validation improves UX, but **the authoritative backend and database boundary MUST enforce every business invariant**—including under malformed payloads, parallel requests, retries, and partial failures.

### Normative Persistence & Concurrency Standards

1. **Database Constraints:** Encode uniqueness, foreign-key integrity, check constraints, and non-null guarantees directly in the database schema rather than relying exclusively on application-level pre-checks (which race under concurrency).
2. **Schema & Migrations:** Manage all schema changes via versioned, repeatable migrations reviewed alongside code changes. Prefer backward-compatible expand-and-contract migrations in live environments.
3. **Atomic Transactions:** Wrap multi-step state mutations that must succeed or fail together in a single database transaction. Keep transactions short—never hold database transactions open across external HTTP calls, email sending, or slow file I/O.
4. **Concurrency Control:** Where concurrent updates can race (inventory decrements, balance updates, state transitions, quota checks), choose the appropriate mechanism:
   - **Conditional updates** (e.g., `UPDATE ... WHERE id = ? AND stock >= ?` or `WHERE status = 'PENDING'`)
   - **Optimistic concurrency** (version/ETag column checks)
   - **Pessimistic row locking** (short-lived `SELECT ... FOR UPDATE` where contention requires serialization)
5. **Auditability & Append-Only Ledgers:** For domains requiring financial, inventory, or compliance auditability (such as stock movements or ledger balances), prefer **append-only ledger records** paired with transactional integrity rather than overwriting historical state silently.
6. **Idempotency:** Mutating endpoints susceptible to client retries, webhooks, or duplicate submissions MUST support idempotency keys or natural unique constraints so duplicate requests do not duplicate side effects.
7. **Tenant / Organization-Aware Access:** In multi-tenant or organization-scoped systems, every data access query and mutation MUST scope by verified organization/tenant identity at the query/repository boundary—never relying on client-supplied tenant IDs without authorization ([22 — Security Guidelines](./22-security-guidelines.md)).

---

## 5. Query Performance and Resource Protection

### Required Guardrails

- **Bounded Pagination & Deterministic Ordering:** List endpoints MUST enforce bounded page sizes and explicit, deterministic tie-breaker ordering (e.g., `(created_at DESC, id DESC)`) so pagination never skips, duplicates, or exhausts memory ([18 — API Design Standards](./18-api-design-standards.md)).
- **N+1 Query Prevention:** Inspect ORM/query behavior to prevent per-row lazy queries inside loops. Use explicit joins, batched `IN` loading, or dedicated read projections.
- **Indexes & Query Plans:** Add indexes matching actual filter, join, and sort predicates; inspect query execution plans (`EXPLAIN`) for critical or high-volume queries rather than guessing.
- **Connection-Pool & Lock Discipline:** Size connection pools deliberately, set query/statement timeouts, avoid long-held locks, and watch for pool saturation under slow queries or fan-out concurrency.

---

## 6. Retries, Timeouts, Caching, and Background Processing

- **Outbound Timeouts:** Every external HTTP call, database operation, and cache request MUST define bounded connect and read timeouts. Infinite waits turn downstream slowness into total thread/pool exhaustion.
- **Bounded Retries:** Retry only safe/idempotent operations on transient failures using exponential backoff with jitter and an explicit retry cap. Never blindly retry non-idempotent writes.
- **Caching:** Introduce caching only after measuring a genuine read bottleneck or downstream cost, and define explicit TTLs, invalidation strategy, and cache-miss stampede behavior.
- **Background Processing:** Offload slow, retryable, or non-blocking side effects (emails, report exports, webhooks, media processing) to durable queues/workers—using transactional outbox patterns when database state and job enqueueing must stay consistent.

---

## 7. Logging and Observability

- Emit **structured logs** containing timestamp, severity, correlation/request ID, route/operation, outcome, and latency.
- **Normative:** Sanitize logs—never log passwords, tokens, session cookies, full PII payloads, or raw authorization headers ([21 — Exception Handling](./21-exception-handling.md), [22 — Security Guidelines](./22-security-guidelines.md)).
- Expose health/readiness checks that distinguish process liveness from critical dependency readiness (e.g., database connectivity).

---

## 8. Common Mistakes and Anti-Patterns

- **Check-then-act race conditions:** Querying `if balance >= amount` in application code and updating in a separate statement without locking or a conditional constraint.
- **Transactions wrapping external API calls:** Holding DB row locks while waiting on a 10-second third-party webhook.
- **Unbounded `SELECT *` list endpoints:** Returning entire tables without limit/offset/cursor bounds or deterministic ordering.
- **Premature microservices:** Splitting a single-team application into 6 networked services before domain boundaries or load require it.
- **Silent tenant leaks:** Querying `WHERE id = :id` without also constraining `AND organization_id = :verified_org_id`.

---

## 9. Verification and Acceptance Criteria

A backend design satisfies this module when:

1. Domain boundaries, dependency direction, and invariant ownership are explicit and modular.
2. Schema constraints, migrations, indexes, and transactional boundaries protect critical invariants.
3. Concurrency and idempotency mechanisms are verified by tests that assert **authoritative final database state** ([23 — Testing Strategy](./23-testing-strategy.md)).
4. All list queries are bounded and deterministically ordered, and N+1 regressions are checked on hot paths.
5. External calls have bounded timeouts, and logs carry correlation IDs without sensitive data.

---

## 10. Cross-References

- [07 — Architecture Decision Records](./07-architecture-decision-records.md) — Documenting major backend and persistence trade-offs.
- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — Latency budgets, load behavior, and bottleneck diagnosis.
- [18 — API Design Standards](./18-api-design-standards.md)–[21 — Exception Handling](./21-exception-handling.md) — External contracts, DTOs, validation, and error handling.
- [22 — Security Guidelines](./22-security-guidelines.md) — Tenant isolation, auth, trusted proxies, and secrets.
- [Engineering Lessons & Anti-Patterns Register](../assets/engineering-lessons-and-anti-patterns-register.md) — STOCKGUARD and query/concurrency lessons.
