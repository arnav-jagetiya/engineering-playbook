# 18 — API Design Standards

---

## 1. Purpose and Scope

This module defines technology-agnostic standards for external and internal API contracts, resource semantics, bounded pagination, deterministic ordering, versioning, idempotency, rate/size protection, and consistent error envelopes.

---

## 2. Core Principles

1. **Contracts are explicit promises.** Callers depend on field names, status codes, ordering, pagination cursors, and error shapes; treat breaking changes seriously.
2. **Design around domain capabilities, not database tables.** Expose clear use-case resources rather than leaking raw internal schemas ([19 — DTO Conventions](./19-dto-conventions.md)).
3. **Bound every unbounded surface.** Every list endpoint, batch endpoint, upload, and query parameter MUST enforce safe upper limits.
4. **Make retries safe where mutations matter.** Network failures happen; idempotency prevents duplicate side effects.

---

## 3. Contract Structure, Versioning, and Evolution

### Endpoint & Method Semantics

- Use predictable resource naming (`kebab-case` or consistent plural resource paths) and accurate transport semantics (e.g., safe/idempotent reads for `GET`, creation/non-idempotent actions for `POST`, full replacement for `PUT`, partial updates for `PATCH`, removal for `DELETE`).
- Return accurate status codes: `200`/`201`/`204` for success, `400`/`422` for malformed/invalid input, `401` for unauthenticated, `403` for unauthorized, `404` for missing/hidden resource, `409` for state/version conflicts, `429` for rate limits, and `5xx` for unexpected server errors.
- Avoid exposing internal stack details or database errors in error payloads ([21 — Exception Handling](./21-exception-handling.md)).

### Versioning & Backward-Compatible Evolution

- **Normative:** Choose and document an explicit versioning strategy (e.g., URI prefix `/v1/...` or header/media-type negotiation) before external or multi-client release.
- **Recommended:** Prefer additive, backward-compatible changes within a version (adding optional response fields, adding optional request parameters with safe defaults) over frequent version forks.
- **Normative:** Removing fields, renaming fields, tightening validation on existing fields, or changing error/status semantics for existing clients constitutes a breaking change requiring a new version or documented deprecation window.

---

## 4. Bounded Pagination and Deterministic Ordering

### Normative Requirements

1. **MUST enforce bounded pagination:** Every collection endpoint returning variable-length data MUST apply a default page limit and enforce a strict server-side maximum cap (e.g., default `20`, max `100`—calibrated to payload weight) so a caller passing `?limit=1000000` cannot exhaust memory or database I/O.
2. **MUST enforce deterministic ordering:** Every paginated query MUST include an unambiguous, deterministic tie-breaker sort key (such as `(created_at DESC, id DESC)`) so items never duplicate or disappear across page boundaries when multiple records share the same timestamp.
3. **MUST allowlist sort and filter fields:** Never pass raw user-supplied column names directly into `ORDER BY` or `WHERE` clauses. Validate sort fields and directions against an explicit allowlist.

### Cursor vs. Offset Guidance

- **Offset/page pagination** suits small-to-medium datasets or admin tables needing arbitrary page jumps, provided max limits are enforced.
- **Cursor/keyset pagination** is strongly recommended for large, rapidly changing, or feed-style datasets because it prevents drift and avoids deep-offset scan degradation.

---

## 5. Idempotency and Concurrency Semantics

- **Mutating Retries & Webhooks:** Endpoints that create payments, orders, ledger entries, or process webhooks MUST support an explicit `Idempotency-Key` (or natural unique business key) paired with atomic server-side storage so duplicate retries return the original outcome rather than executing twice.
- **Optimistic Concurrency:** Where concurrent clients may overwrite each other's updates, expose version/ETag checks (`If-Match` / `version` field) and return `409 Conflict` on stale writes rather than silently clobbering newer state.

---

## 6. Consistent Error Envelope

Standardize API error responses across every endpoint so clients can parse failures predictably ([21 — Exception Handling](./21-exception-handling.md)):

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable safe summary.",
    "correlationId": "req_01J...",
    "details": [
      { "field": "quantity", "reason": "must be greater than zero" }
    ]
  }
}
```

---

## 7. Common Mistakes and Anti-Patterns

- **Unbounded list endpoints:** Returning all rows in a table without maximum page caps.
- **Non-deterministic pagination:** Sorting solely by `created_at` or `status`, causing rows with identical timestamps to shift across pages.
- **Unsafe dynamic sorting:** Interpolating `?sortBy=` directly into SQL/ORM queries.
- **Breaking contracts silently:** Renaming JSON fields or changing status codes without versioning or client migration.
- **Retrying non-idempotent POSTs blindly:** Causing double orders or double charges under flaky mobile networks.

---

## 8. Verification and Acceptance Criteria

API contracts satisfy this module when:

1. Request/response schemas, status codes, error envelopes, and versioning rules are documented and contract-tested ([23 — Testing Strategy](./23-testing-strategy.md)).
2. All list endpoints enforce bounded page caps, allowlisted sort/filter fields, and deterministic tie-breaker ordering.
3. Idempotent/concurrent write endpoints are tested against duplicate retries and concurrent updates.
4. Contextual latency expectations align with [08 — Scalability Guidelines](./08-scalability-guidelines.md).

---

## 9. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — Centralized typed API client consumption.
- [06 — Backend Architecture](./06-backend-architecture.md) — Transactions, concurrency control, and query plans.
- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — Contextual API latency starting targets.
- [19 — DTO Conventions](./19-dto-conventions.md) — Request/response boundary models.
- [20 — Validation Strategy](./20-validation-strategy.md) — Input and domain validation.
- [21 — Exception Handling](./21-exception-handling.md) — Safe error mapping and correlation IDs.
