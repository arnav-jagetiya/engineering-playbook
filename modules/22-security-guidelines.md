# 22 — Security Guidelines

---

## 1. Purpose and Scope

This module defines baseline and advanced security, isolation, reliability, and disaster-recovery standards. Security controls scale with project tier, but foundational hygiene applies to every project from day one—time pressure MUST NOT justify bypassing essential controls.

---

## 2. Core Principles

1. **Security by default.** Deny by default, grant least privilege, and validate every trust boundary.
2. **Defense in depth.** Combine edge/proxy controls, application authentication/authorization, DTO allowlisting, and database constraints rather than relying on a single gate.
3. **Distinguish environment risk profiles honestly.** Controls appropriate for local development, demonstration, portfolio deployment, controlled beta, and public production differ—never claim production readiness using dev shortcuts.
4. **Existence is not recoverability.** A security header, rate limiter, or backup file proves nothing until tested under realistic conditions and constraints.

---

## 3. Authentication, Sessions, and Tenant Isolation

### Normative Requirements

1. **Authentication & Sessions:**
   - Store passwords only using strong adaptive hashing (e.g., Argon2id or bcrypt/scrypt with safe cost parameters)—never plain text or fast digests.
   - Protect session identifiers and tokens: use `HttpOnly`, `Secure`, and appropriate `SameSite` flags for browser session cookies; enforce expiration, idle/absolute lifetimes, and explicit logout/revocation paths.
   - Protect login, registration, and password-reset endpoints against credential stuffing and enumeration.
2. **Authorization & Tenant Isolation:**
   - Enforce authorization on **every** protected endpoint, background trigger, and data query—never rely on hiding UI buttons.
   - Enforce **object-level and tenant/organization-level isolation** at the authoritative backend/query boundary using the verified authenticated context, never trusting a caller-supplied `userId` or `organizationId` without checking membership/permissions.
   - Prefer returning `404` or `403` consistently without leaking cross-tenant resource existence.

---

## 4. Web, API, and Proxy Defenses

### Normative Requirements

1. **Injection & XSS Defenses:** Use parameterized queries / prepared statements (never string-concatenated SQL), escape/encode untrusted output properly, avoid unsafe raw HTML injection, and enforce strict Content Security Policy (CSP) on web surfaces.
2. **CSRF & CORS:** Protect cookie-authenticated state-changing endpoints against CSRF (`SameSite`, CSRF tokens, origin verification). Configure CORS with explicit allowlisted origins—never combine wildcard `*` with credentialed requests.
3. **Security Headers:** Configure baseline protective headers (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `X-Frame-Options` or CSP `frame-ancestors`, and `Strict-Transport-Security` in HTTPS production environments).
4. **Rate Limiting & Request-Size Limits:** Enforce request body size limits and rate limits on auth, expensive queries, uploads, and public endpoints.
   - *Topology rule:* A process-local rate limiter may suit a single-instance deployment, whereas **multiple replicas require shared or edge-level coordination** so limits cannot be bypassed across instances ([08 — Scalability Guidelines](./08-scalability-guidelines.md)).
5. **Trusted Proxy Configuration:**
   - **Forwarded headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `Forwarded`, `X-Real-IP`) MUST NOT be trusted by default.**
   - Only honor forwarded client-IP or protocol headers from explicitly configured trusted reverse proxies/load balancers; otherwise attackers can spoof headers to bypass IP rate limits, audit logs, or HTTPS checks.

---

## 5. Secrets, Supply Chain, and Safe Diagnostics

- **Secrets Management:** Never hardcode credentials, tokens, or signing keys in source code, Git history, frontend bundles, or test outputs. Inject secrets via secure runtime environment/secret managers, separate dev/staging/prod credentials, and rotate immediately if exposed.
- **Dependency & Container Security:** Pin dependency lockfiles and base container images intentionally, run containers as non-root users with minimal OS packages, audit dependencies for critical CVEs, and track provenance/licenses of external components ([04 — Repository Standard](./04-repository-standard.md)).
- **Safe Errors & Sanitized Logs:** Redact secrets, tokens, cookies, and sensitive PII from application logs, error payloads, and CI failure artifacts ([21 — Exception Handling](./21-exception-handling.md)).

---

## 6. Backups, Disaster Recovery, and Environment Tiers

### Backup & Recovery Realism

- **Normative:** **A backup's existence does NOT prove recoverability.**
- Any system claiming backup/disaster-recovery capability MUST document and verify:
  1. **Restoration procedure** (actually restoring into a clean environment, not merely confirming a `.sql` or snapshot file was written).
  2. **Data integrity checks** post-restore.
  3. **Target RTO** (Recovery Time Objective) and **RPO** (Recovery Point Objective).
  4. **Data volume realism and limitations** (explicitly distinguish synthetic small-dataset restore drills from production-scale recovery).

### Environment Calibration

Classify every deployment explicitly as one of:
- **Local Development:** Local mocks/seed data; dev conveniences clearly isolated from production builds.
- **Demonstration / Portfolio Deployment:** Publicly reachable; MUST still enforce secret hygiene, safe defaults, rate/size limits, non-debug errors, and valid auth if login exists.
- **Controlled Beta:** Real users with bounded blast radius; requires backups, monitoring, sanitized logs, and explicit incident response contact.
- **Public Production:** Full Tier 2/3 security controls, verified proxy trust boundaries, shared rate limiting if multi-replica, automated vulnerability checks, and tested restore procedures.

---

## 7. Common Mistakes and Anti-Patterns

- **Trusting `X-Forwarded-For` blindly:** Allowing any internet client to spoof `X-Forwarded-For: 127.0.0.1` and evade rate limiting or trigger wrong-IP lockouts.
- **Broken Object-Level Authorization (IDOR):** Checking `isAuthenticated` while forgetting to verify the record belongs to the caller's user/organization.
- **Unproven backups:** Configuring nightly dumps that silently write 0-byte or corrupt archives, or never testing an actual restore.
- **Leaking secrets in client bundles or CI logs:** Exposing private keys in frontend env prefixes or dumping raw request headers on test failure.
- **Permissive CORS + credentials:** Reflecting arbitrary `Origin` headers with `Access-Control-Allow-Credentials: true`.

---

## 8. Verification and Acceptance Criteria

Security and reliability readiness is met when:

1. AuthN, AuthZ, and tenant/object isolation are enforced at authoritative backend boundaries and covered by negative tests.
2. Input validation, injection defenses, CORS, CSRF, CSP/security headers, request-size limits, and rate limits match deployment topology.
3. Trusted proxy settings reject spoofed forwarded headers from untrusted sources.
4. Zero secrets exist in repository files, frontend bundles, error responses, or failure artifacts.
5. Backup/recovery claims specify restore verification, integrity, RTO/RPO, volume context, and honest limitations.

---

## 9. Cross-References

- [04 — Repository Standard](./04-repository-standard.md) — Secret-free repositories and supply-chain provenance.
- [06 — Backend Architecture](./06-backend-architecture.md) — Tenant-scoped persistence and invariant protection.
- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — Single-instance vs. multi-replica rate limiting.
- [19 — DTO Conventions](./19-dto-conventions.md) & [20 — Validation Strategy](./20-validation-strategy.md) — Allowlisting and boundary validation.
- [21 — Exception Handling](./21-exception-handling.md) — Safe errors and sanitized logs.
- [23 — Testing Strategy](./23-testing-strategy.md) — Security, concurrency, and failure-path verification.
