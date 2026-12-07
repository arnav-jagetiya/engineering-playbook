# 23 — Testing Strategy

---

## 1. Purpose and Scope

This module defines the verification architecture, risk-calibrated testing layers, concurrency verification requirements, and mandatory verification reporting standards across the Engineering Playbook.

---

## 2. Core Principles

1. **Test actual behavior and invariants, not implementation trivia.** A test suite that passes by mocking away the database, validator, and concurrency rules it claims to protect provides false confidence ("test theater").
2. **Match verification depth to actual risk.** Higher tiers require stronger integration, security, concurrency, and operational proof.
3. **Never infer runtime success from static checks.** Compilation, typechecking, and workflow YAML lint prove syntax/types—not live runtime or remote CI behavior.
4. **Report evidence with radical honesty.** Every verification report MUST state what ran, what passed, what failed, what was skipped, and what remains unverified.

---

## 3. Testing Dimensions

A comprehensive testing strategy selects from ten complementary test types based on system surface and tier:

| Test Type | What It Verifies |
|---|---|
| **Unit** | Pure domain rules, calculations, state transitions, edge cases, and mapping logic in isolation |
| **Component** | UI primitives/features, form validation feedback, loading/empty/error states, and accessible DOM semantics |
| **Integration** | Real persistence boundaries, SQL constraints, migrations, transactions, auth middleware, and service wiring |
| **Contract** | Request/response DTO schemas, error envelopes, pagination/ordering guarantees, and frontend/backend alignment |
| **End-to-End (E2E)** | Critical user journeys across real browser + backend + database boundaries |
| **Accessibility** | Automated DOM audits plus keyboard navigation, focus containment/restoration, and contrast checks ([17 — Accessibility Standards](./17-accessibility-standards.md)) |
| **Performance** | Latency percentiles, bundle sizes, N+1 regressions, and load behavior under explicit workload conditions ([08 — Scalability Guidelines](./08-scalability-guidelines.md)) |
| **Security** | AuthN/AuthZ boundaries, IDOR/tenant isolation, injection/XSS/CSRF blocks, spoofed forwarded headers, rate limits, and sanitized error/log artifacts ([22 — Security Guidelines](./22-security-guidelines.md)) |
| **Regression** | Explicit tests locking down every resolved defect so resolved bugs cannot silently return |
| **Concurrency & Failure-Path** | Parallel writes, idempotent retries, lock/optimistic conflicts, downstream timeouts, and graceful degradation |

---

## 4. Risk-Based Verification Depth by Tier

| Tier | Mandatory Baseline Verification |
|---|---|
| **Tier 1 — Lightweight** | Essential unit tests, focused integration checks, lint, typecheck/build |
| **Tier 2 — Portfolio-Grade** | Unit + real-boundary integration tests, critical E2E journeys, contract tests, baseline security & accessibility checks, CI automation where appropriate |
| **Tier 3 — Enterprise-Grade** | All Tier 2 checks plus concurrency, resilience/failure-path, tenant-isolation & proxy-security probes, performance/load validation, and operational recovery verification |

Time pressure MUST NOT be used to drop tier-required verification silently. If a check cannot be executed, it MUST be reported explicitly as skipped/unverified.

---

## 5. Critical Verification Rules

### Concurrency Verification Standard

- **Normative:** Concurrency tests **MUST verify the authoritative final state** (e.g., exact final database balance, stock count, ledger row count, single created resource) after parallel requests settle—never merely asserting that `N` concurrent HTTP requests were dispatched or returned non-500 codes.

### Security & Probe Interpretation

- **Normative:** Interpret security probes accurately. For example, if a spoofed-header or unauthorized-access probe produces HTTP `401` rejections or HTTP `429` rate-limit blocks, document those as **verified rejections/blocks**—never describe them as successful application requests.

### Cross-Layer Currency After Late Edits

- **Normative:** Track which test suites ran *after* the final edit to each layer. If frontend code was remediated after backend tests ran and the backend suite was not re-executed afterward, explicitly note that backend tests predate the final frontend edit.

---

## 6. Mandatory Verification Report Format

Every milestone or release verification report (see [Testing & Release Checklist](../templates/testing-and-release-checklist.md)) **MUST** include:

1. **Commit / Version & Environment:** Exact commit hash or working-tree state, OS/runtime, local vs. staging vs. CI.
2. **Exact Commands Run:** Reproducible commands executed (not vague summaries like "ran tests").
3. **Scope Covered:** Which modules, suites, or user flows each command exercised.
4. **Observed Results:** Exact pass/fail counts, warnings/errors, and build outputs.
5. **Failures & Remediation:** Any failures encountered and whether re-tested after fixing.
6. **Skipped Checks & Blockers:** Checks omitted due to environment, credentials, or scope—with reasons.
7. **Unverified Areas & Qualifications:** Explicit boundaries of what the tests did *not* establish (e.g., local workflow lint vs. remote CI startup, synthetic DR drill vs. production-scale recovery).

---

## 7. Common Mistakes and Anti-Patterns

- **Test theater:** Mocking the database repository in an "integration test" and claiming schema constraints or transactions are verified.
- **Release-by-local-confidence:** Treating passing local unit tests or `actionlint` syntax checks as proof that remote CI runners and production deployments work.
- **Stale test claims:** Editing files after tests ran and reporting earlier test counts as current without re-running or qualifying the scope.
- **Happy-path-only coverage:** Ignoring `401`/`403`/`409`/`429`, timeouts, duplicate retries, empty states, and concurrent races.

---

## 8. Verification and Acceptance Criteria

Testing strategy is satisfied when:

1. Test depth matches the project's risk tier (`Tier 1`, `Tier 2`, or `Tier 3`).
2. Authoritative boundaries (validation, tenant isolation, transactions, concurrency, error sanitization) are verified against real runtime behavior.
3. Every verification summary follows the 7-part evidence format with honest scope, qualifications, and unverified areas.

---

## 9. Cross-References

- [02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md) — Tier depth and `VERIFY` stage gates.
- [06 — Backend Architecture](./06-backend-architecture.md) — Invariants, transactions, and concurrency control.
- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — Performance measurement reporting.
- [09 — Documentation Standards](./09-documentation-standards.md) — Evidence honesty and handoffs.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Accessibility testing layers.
- [22 — Security Guidelines](./22-security-guidelines.md) — Security and backup/recovery verification.
- [Testing & Release Checklist](../templates/testing-and-release-checklist.md)
- [Engineering Lessons & Anti-Patterns Register](../assets/engineering-lessons-and-anti-patterns-register.md)
