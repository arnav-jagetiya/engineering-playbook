# 20 — Validation Strategy

---

## 1. Purpose and Scope

This module defines how input, schema, and domain validation are layered across client interfaces, API boundaries, asynchronous consumers, and persistence layers to guarantee correctness without sacrificing usability.

---

## 2. Core Principles

1. **Client validation is UX; server/boundary validation is authority.** Browser checks help users fix typos quickly; backend checks enforce security and invariants against *any* caller.
2. **Validate early at untrusted boundaries.** Reject malformed shapes before allocating expensive work, starting database transactions, or invoking downstream services.
3. **Separate syntactic shape checks from domain-state rules.** Schema validators check types and bounds; domain services check uniqueness, balances, permissions, and state transitions.
4. **Fail clearly and consistently.** Validation errors MUST explain *what* failed and *where* without leaking internal implementation details.

---

## 3. Validation Layers

| Layer | Responsibility | Examples |
|---|---|---|
| **1. Client / UI Feedback** | Immediate, accessible user guidance before submission | Required indicators, length hints, email/date format feedback, `aria-invalid` / `aria-describedby` |
| **2. Transport / Boundary Schema** | Strict structural validation of untrusted payloads (HTTP body, query params, headers, webhooks, env vars, local storage) | Type checking, string min/max length, numeric ranges, allowlisted enums, unknown-field rejection/stripping |
| **3. Application / Domain Rules** | Contextual business invariants requiring authoritative state | Valid state transitions (`DRAFT → PUBLISHED`), sufficient inventory/balance, active tenant membership, cross-field rules |
| **4. Database / Persistence Constraints** | Final non-bypassable integrity guarantee under concurrency | `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, `CHECK` constraints, transactional locks |

---

## 4. Normative Boundary Rules

1. **MUST validate all untrusted boundaries:** Never trust HTTP requests, URL query/path params, webhooks, uploaded files, environment configuration, or third-party API responses without validation.
2. **MUST reject or strip unknown fields explicitly:** Prefer strict schemas that reject unexpected properties (or strip strictly at the DTO boundary) to eliminate mass-assignment vectors.
3. **MUST constrain sizes, lengths, and collection counts:** Every string, array, JSON payload, and file upload MUST have explicit upper bounds before deep parsing.
4. **MUST validate file uploads safely:** Enforce max file size, verify actual content/MIME signatures rather than trusting filename extensions alone, randomize/sanitize storage keys to prevent path traversal, and isolate untrusted uploads.
5. **MUST validate startup configuration:** Validate required environment variables and fail fast at boot with clear non-secret error messages if critical config is missing or malformed.

---

## 5. Error Reporting and Normalization

- **Collect actionable field errors:** Where safe, return all syntactic validation errors in a single structured response (`details: [{ field, reason }]`) rather than forcing users to fix one field per round trip.
- **Avoid leaking sensitive internals:** Do not echo raw secrets, SQL fragments, or internal schema names inside validation error messages ([21 — Exception Handling](./21-exception-handling.md)).
- **Normalize intentionally:** Trim accidental outer whitespace or normalize case (e.g., email lookup normalization) explicitly and consistently—never silently coerce arbitrary invalid strings into truthy/numeric values.

---

## 6. Common Mistakes and Anti-Patterns

- **Frontend-only validation:** Relying on HTML `required` or client form schemas while the backend accepts negative quantities, empty strings, or 10 MB descriptions.
- **Unbounded arrays and strings:** Validating item types inside an array without limiting array length (`items.max(100)`), enabling denial-of-service payloads.
- **Checking uniqueness only in application code:** Running `existsByEmail()` before `insert()` without a database `UNIQUE` constraint, breaking under concurrent requests.
- **Inconsistent validation across entry points:** Enforcing rules in HTTP controllers while background jobs, CLI scripts, or import pipelines bypass domain validation.

---

## 7. Verification and Acceptance Criteria

Validation strategy satisfies this module when:

1. Every external boundary (API, config, uploads, third-party responses) enforces explicit schema, type, and upper-bound checks.
2. Domain invariants and database constraints remain enforced even when client checks are bypassed completely.
3. Validation failures produce structured, user-safe, accessible error feedback on both API and UI surfaces.
4. Tests cover boundary extremes (empty, max-length, negative/zero, invalid enum, extra fields, malformed uploads, and invalid state transitions).

---

## 8. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — Accessible form validation and boundary type safety.
- [06 — Backend Architecture](./06-backend-architecture.md) — Database constraints and authoritative invariants.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Accessible error announcements and field associations.
- [18 — API Design Standards](./18-api-design-standards.md) — Error envelope format.
- [19 — DTO Conventions](./19-dto-conventions.md) — Strict input allowlisting.
- [22 — Security Guidelines](./22-security-guidelines.md) — Injection defense and upload hardening.
