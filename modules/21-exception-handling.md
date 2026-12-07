# 21 — Exception Handling

---

## 1. Purpose and Scope

This module defines standards for error taxonomy, exception propagation across architectural boundaries, safe user-facing error responses, sanitized diagnostic logging, and request correlation.

---

## 2. Core Principles

1. **Fail explicitly, never silently.** Swallowing exceptions or returning fake defaults masks data corruption and makes outages impossible to diagnose.
2. **Separate caller-recoverable failures from internal faults.** Expected business/validation rejections belong in explicit `4xx` / domain error categories; unexpected bugs and infrastructure failures belong in `5xx` fault paths.
3. **Protect internal details from external callers.** Stack traces, SQL statements, filesystem paths, dependency versions, and secret fragments MUST never appear in external responses.
4. **Trace every failure with correlation.** Every request or background job failure SHOULD carry a unique correlation ID linking the caller's error response to sanitized server logs.

---

## 3. Error Taxonomy

Classify exceptions consistently at the application and transport boundary:

| Category | Typical Causes | External HTTP Mapping | Logging Level |
|---|---|---|---|
| **Validation Failure** | Malformed JSON, missing fields, out-of-range values | `400` / `422` | Debug / Info |
| **Authentication Failure** | Missing, expired, or invalid credentials/token | `401` | Info / Warn (watch spikes) |
| **Authorization Failure** | Valid identity lacking permission or tenant scope | `403` (or `404` to hide existence) | Warn |
| **Not Found** | Non-existent resource or out-of-tenant ID | `404` | Debug / Info |
| **Conflict / Concurrency** | Duplicate unique key, stale version/ETag, invalid state transition | `409` | Info / Warn |
| **Rate Limit Exceeded** | Request quota exceeded | `429` (with `Retry-After` where helpful) | Warn |
| **Upstream / Dependency Fault** | Timeout, connection failure, downstream 5xx | `502` / `503` / `504` | Error (with dependency context) |
| **Unexpected Internal Error** | Unhandled exception, assertion bug, invariant violation | `500` | Error (full sanitized server trace) |

---

## 4. Propagation and Boundary Translation

### Normative Rules

1. **MUST translate low-level exceptions at boundaries:** Persistence drivers, HTTP clients, and file parsers throw low-level exceptions (`SQLException`, network timeouts, parse errors). Catch and translate them into domain/application errors at the adapter boundary—never let raw database errors leak to HTTP handlers or UI state.
2. **MUST preserve cause chains internally:** When wrapping exceptions, preserve the original cause for server-side diagnostics rather than throwing a new error that erases the root cause.
3. **MUST centralize top-level exception mapping:** Use a single global exception handler/middleware to map typed domain errors and unhandled faults into the standard error envelope ([18 — API Design Standards](./18-api-design-standards.md)).
4. **MUST NOT use exceptions for normal control flow:** Expected misses (e.g., cache miss, optional lookup) should use explicit return values/types rather than throwing and catching exceptions in tight loops.

---

## 5. Safe Responses, Sanitized Logs, and Correlation

- **Correlation IDs:** Accept or generate a request/correlation ID at ingress, attach it to structured log entries and async jobs, and include `correlationId` in external error envelopes so users/support can reference exact incidents safely.
- **Log & Artifact Sanitization (Normative):** Redact authorization headers, cookies, passwords, API keys, session tokens, private keys, and sensitive PII before writing application logs or saving CI/test failure artifacts ([22 — Security Guidelines](./22-security-guidelines.md)).
- **Rejections Are Not Application Successes:** When testing or monitoring security defenses (such as `401 Unauthorized` or `429 Too Many Requests`), classify those responses accurately as expected rejections—never report them as successful application operations ([09 — Documentation Standards](./09-documentation-standards.md)).

---

## 6. Common Mistakes and Anti-Patterns

- **Empty `catch` blocks:** Swallowing errors or logging `console.log(err)` and continuing as if a write succeeded.
- **Stack-trace leaks in production:** Leaving framework debug mode enabled or returning `err.message` containing SQL/file paths directly to clients.
- **Catch-all `500` masking:** Mapping validation errors, unique constraint conflicts, or missing records to `500 Internal Server Error`.
- **Logging raw request bodies or headers:** Writing `Authorization`, `Cookie`, or password fields into centralized log sinks or CI failure artifacts.

---

## 7. Verification and Acceptance Criteria

Exception handling satisfies this module when:

1. A centralized boundary mapper converts domain and unexpected errors into a consistent, safe error envelope with correlation IDs.
2. Production/non-debug error responses expose zero stack traces, SQL snippets, or internal host/file paths.
3. Logs and failure artifacts redact sensitive headers, credentials, and tokens.
4. Failure-path tests verify both `4xx` domain rejections and `5xx` dependency/timeout handling ([23 — Testing Strategy](./23-testing-strategy.md)).

---

## 8. Cross-References

- [06 — Backend Architecture](./06-backend-architecture.md) — Observability, timeouts, and retries.
- [09 — Documentation Standards](./09-documentation-standards.md) — Artifact sanitization and honest reporting.
- [18 — API Design Standards](./18-api-design-standards.md) — Standard API error envelope.
- [22 — Security Guidelines](./22-security-guidelines.md) — Safe errors and log sanitization.
- [23 — Testing Strategy](./23-testing-strategy.md) — Failure-path verification.
