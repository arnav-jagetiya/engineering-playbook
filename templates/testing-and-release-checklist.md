# Testing & Release Checklist

> Companion checklist for [23 — Testing Strategy](../modules/23-testing-strategy.md), [22 — Security Guidelines](../modules/22-security-guidelines.md), [02 — Project Lifecycle Standard](../modules/02-project-lifecycle-standard.md), and [09 — Documentation Standards](../modules/09-documentation-standards.md).

---

## 1. Release Metadata

- **Project / Release Version:** `<name vX.Y.Z>`
- **Project Tier:** `<Tier 1 | Tier 2 | Tier 3>`
- **Target Environment:** `<Local | Portfolio | Controlled Beta | Public Production>`
- **Git Branch & Commit SHA:** `<branch @ commit>`

---

## 2. Tier-Calibrated Verification Gates

### Tier 1 Baseline (Required for All Tiers)

- [ ] Static hygiene: lint, formatting, and typecheck/compiler warnings clean.
- [ ] Production build succeeds cleanly (`<command>`).
- [ ] Essential unit tests pass after final code edits.
- [ ] Focused integration checks verify real boundary behavior.
- [ ] No committed secrets, `.env` leaks, or orphaned temporary files.

### Tier 2 Additions (Required for Tier 2 & Tier 3)

- [ ] Real-boundary integration tests cover database constraints, migrations, and auth boundaries.
- [ ] Critical end-to-end (E2E) user journeys pass (including error and empty states).
- [ ] API contract, bounded pagination, and deterministic ordering verified.
- [ ] Frontend accessibility checks (automated audit + keyboard walkthrough + focus restoration + `prefers-reduced-motion`) pass.
- [ ] External resources verified inside the live integrated build (not merely installed).

### Tier 3 Additions (Required for Tier 3)

- [ ] Concurrency tests verify **authoritative final persisted state** under parallel writes/retries.
- [ ] Failure-path & resilience tests verify timeouts, retries, idempotency, and safe `4xx`/`5xx` error mapping.
- [ ] Security probes verify tenant isolation, rate limiting (topology-appropriate), CORS/CSRF/CSP headers, and untrusted forwarded-header rejection.
- [ ] Performance measurements record environment, workload, tool, sample size, percentiles (`p95`/`p99`), and limitations.
- [ ] Sanitized logs and CI failure artifacts verified free of credentials/tokens/PII.
- [ ] Backup & restore procedure tested with integrity check, documented RTO/RPO, volume context, and limitations.

---

## 3. Release & Diff Readiness

- [ ] Full `git diff` inspected line-by-line (no accidental deletions, empty files, partial edits, or scope creep).
- [ ] Cross-layer currency confirmed (any suite not re-run after later edits is explicitly qualified).
- [ ] `README.md`, `CHANGELOG.md`, `VERSION`, ADRs, and companion registers reflect actual shipped state.
- [ ] Unused experiments and debug code removed.
- [ ] Publication verification plan ready (`HEAD`, `origin/<branch>`, and `git ls-remote` matching check after authorized push).

---

## 4. Verification Evidence Summary Table

| Check / Suite | Exact Command | Environment | Scope & Currency | Result | Failures / Skipped / Unverified Qualifications |
|---|---|---|---|---|---|
| `<Lint>` | `<cmd>` | `<OS/Node/etc>` | `<current after final edit?>` | `<Pass/Fail>` | `<notes>` |
| `<Unit / Integration>` | `<cmd>` | `<env>` | `<scope>` | `<counts>` | `<notes>` |
| `<E2E / A11y / Security>` | `<cmd>` | `<env>` | `<scope>` | `<counts>` | `<notes>` |

**Important Reporting Rules:**
- Local workflow syntax checks (e.g., `actionlint`) do NOT establish successful remote CI job execution.
- Security rejection probes (`401` / `429`) MUST be recorded as verified defense blocks, never as successful application requests.
- Synthetic DR drills do NOT establish production-scale recovery without matching data volume and constraints.
