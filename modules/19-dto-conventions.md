# 19 — DTO Conventions

---

## 1. Purpose and Scope

This module defines standards for Data Transfer Objects (DTOs) and explicit boundary contracts between external callers, application services, background events, and internal persistence/domain models.

---

## 2. Core Principles

1. **Never bind raw persistence entities directly to external I/O.** Database schemas and domain objects evolve for storage and invariant reasons; external contracts exist for callers.
2. **Least data exposure by default.** Responses MUST expose only the fields required by the contract—never internal metadata, secrets, hashes, or unintended PII.
3. **Strict input allowlisting.** Requests MUST accept only explicitly modeled fields so callers cannot inject protected attributes (mass assignment / over-posting).
4. **Explicit mapping over reflection magic.** Boundary transformations should remain readable, type-checked, and easy to verify in tests.

---

## 3. DTO Boundary Taxonomy

Separate contracts by direction and purpose:

| DTO Category | Purpose | Key Rules |
|---|---|---|
| **Request / Command DTO** | Inbound API payloads, CLI inputs, form submissions | Strict field allowlist; validated before reaching domain logic; no internal IDs/ownership overrides unless authorized |
| **Response / Read DTO** | Outbound API shapes, list projections, summary views | Minimal required projection; consistent serialization; strips secrets, soft-delete internals, and unrelated tenant metadata |
| **Event / Job Payload DTO** | Async queue messages, webhooks, outbox records | Versioned schema, explicit idempotency/event ID, avoids embedding mutable stale state when an ID + version suffices |
| **Internal Domain / Persistence Model** | Entities, value objects, aggregates, DB rows | Owns invariants and persistence mapping; isolated from transport serialization annotations where practical |

---

## 4. Mapping, Serialization, and Naming Discipline

### Normative Requirements

1. **MUST prevent mass-assignment / over-posting:** Never pass raw unvalidated request maps directly into ORM `create(req.body)` or `update(req.body)` calls. Map only explicit fields from validated Request DTOs.
2. **MUST strip sensitive fields from Response DTOs:** Password hashes, secret tokens, internal audit flags, and cross-tenant identifiers MUST never exist on outbound response objects.
3. **MUST keep field conventions consistent across a contract:** Pick one casing convention per API surface (commonly `camelCase` in JSON or `snake_case` consistently across all endpoints and error fields) and use matching domain terminology ([11 — Coding Standards & Naming Conventions](./11-coding-standards-and-naming-conventions.md)).

### Recommended Serialization Practices

- **Timestamps:** Serialize timestamps in unambiguous ISO-8601 UTC format (e.g., `2026-07-06T12:00:00Z`).
- **Monetary / Exact Decimal Quantities:** Represent currency or high-precision quantities using integer minor units (e.g., `amountCents`) or decimal strings rather than binary floating-point numbers.
- **Explicit Nullability & Enum Values:** Define clearly whether optional fields may be omitted, `null`, or defaulted, and represent enums as stable explicit strings rather than fragile positional integers.

---

## 5. Typed Frontend & Contract Alignment

When sharing contracts between backend and frontend:
- Generate or validate frontend DTO types from the authoritative API contract (OpenAPI, schema definitions, or shared contract package) rather than hand-typing loose `any` interfaces that drift silently.
- Transform raw Response DTOs into UI-specific view models at the API client or feature boundary when formatting dates, labels, or derived status ([05 — Frontend Architecture](./05-frontend-architecture.md)).

---

## 6. Common Mistakes and Anti-Patterns

- **Returning ORM entities directly:** Accidentally serializing `passwordHash`, `internalNotes`, or triggering lazy-loaded N+1 relationship serialization during JSON encoding.
- **One monolithic DTO for everything:** Reusing the exact same object for Create, Update, List Summary, Detail View, and Admin Audit, forcing awkward optional fields everywhere.
- **Blind `...spread` mapping:** Spreading raw request JSON into database models, enabling privilege escalation (e.g., injecting `"role": "ADMIN"` or `"organizationId": "..."`).
- **Silent drift:** Changing a backend DTO field name while frontend TypeScript mocks keep passing with stale fields.

---

## 7. Verification and Acceptance Criteria

DTO discipline is satisfied when:

1. Inbound and outbound API boundaries use dedicated DTOs separate from database/persistence entities.
2. Mass-assignment attempts (extra unknown or privileged fields in requests) are rejected or ignored safely before domain execution.
3. Response payloads are verified not to leak sensitive or internal-only columns.
4. Contract tests verify serialization formats (dates, enums, pagination metadata, error envelopes).

---

## 8. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — Typed API clients and boundary validation.
- [06 — Backend Architecture](./06-backend-architecture.md) — Domain isolation and N+1 avoidance.
- [18 — API Design Standards](./18-api-design-standards.md) — Contract versioning and error envelopes.
- [20 — Validation Strategy](./20-validation-strategy.md) — Validating DTO schemas and business rules.
- [22 — Security Guidelines](./22-security-guidelines.md) — Preventing over-posting and data leakage.
