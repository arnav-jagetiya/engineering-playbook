# Engineering Lessons & Anti-Patterns Register

> Companion register for [03 — Learning Objectives](../modules/03-learning-objectives.md), [06 — Backend Architecture](../modules/06-backend-architecture.md), [09 — Documentation Standards](../modules/09-documentation-standards.md), and [23 — Testing Strategy](../modules/23-testing-strategy.md).

---

## 1. Classification Standard

Every entry in this register MUST be classified strictly into one of three categories so historical facts never blur into speculation:

1. **Documented Historical Incident / Verified Evidence:** Directly observed commits, test runs, incidents, or failure diagnostics with exact identifiers and qualifications.
2. **Inferred Risk:** Structural failure mode identified through architectural analysis or cross-project pattern recognition, not yet observed as a specific incident in the current repo.
3. **Actionable Engineering Recommendation:** Concrete rule or verification check adopted to prevent recurrence.

---

## 2. Verified Historical Case Records

### 2.1 LITHPAR M9 Release Hardening (Verified Historical Record)

> **Important:** The figures below are historical project records from LITHPAR M9, preserved accurately for provenance and verification-reporting discipline. They are **not** tests executed during this Engineering Playbook repository implementation.

- **Published Commit:** `f04e0b3b5d8e8146b05ac47314e784daf542adbd`
- **Commit Message:** `feat: complete LITHPAR M9 release hardening`
- **Change Summary:** 31 files changed, 1,447 insertions, 219 deletions.
- **Publication Verification:** `HEAD`, `origin/main`, and `git ls-remote origin refs/heads/main` were verified to match.
- **Working Tree:** Clean.
- **Preserved Backup Branch:** `backup-pre-email-rewrite`
- **Backup Commit:** `5d6e699dafe87b49f4add5c72dbc29922f9523d`

**Historical Verification Evidence Recorded at LITHPAR M9:**
- Backend: 568 tests passed.
- Frontend: 84 tests passed after remediation.
- Frontend lint: 0 warnings and 0 errors.
- Frontend build: passed.
- E2E typecheck: passed.
- Playwright: 10/10 passed.
- Actionlint: passed.
- Nginx configuration: passed.
- Sanitized failure-artifact probe: sensitive-text removal verified.
- Nginx spoofed-forwarded-header test: 20 backend HTTP `401` responses and 6 Nginx HTTP `429` responses.

**Mandatory Qualifications Preserved:**
- Backend suite was **not** rerun after the later frontend-only remediation.
- Historical GitHub Actions startup failures occurred before jobs executed.
- Local syntax validation (`actionlint`) did **not** establish successful remote workflow execution.
- Synthetic disaster-recovery tests did **not** prove production-scale recovery.
- The 20 backend `401` responses in the spoofed-forwarded-header probe MUST NOT be described as successful application requests (they verified unauthorized request rejection alongside 6 rate-limit `429` blocks).

---

### 2.2 STOCKGUARD Architectural & Integrity Principles (Applicable Lessons)

Applicable principles distilled from STOCKGUARD (treated as **reusable architectural recommendations**, without making STOCKGUARD's specific stack choices universal mandates):

- Default to **modular monoliths** before unnecessary distributed complexity.
- Maintain **clear domain boundaries** and **organization-aware data access** at the authoritative query boundary.
- Use **append-only ledgers** where financial, inventory, or operational auditability requires immutable history.
- Enforce **database constraints**, **atomic transactions**, **conditional updates**, and **concurrency control** rather than check-then-act application logic.
- Enforce **idempotency** wherever duplicate submissions or retries are harmful.
- Write **concurrency tests that verify authoritative final state**, not merely concurrent request dispatch.
- Separate **shared infrastructure** from **feature-specific integrations**.

---

## 3. Documented Lessons & Anti-Patterns

| ID | Category | Lesson / Anti-Pattern | Actionable Recommendation | Authoritative Module |
|---|---|---|---|---|
| `LES-01` | Historical Lesson | **Unbounded pagination & non-deterministic ordering** | Enforce server max page caps, allowlisted sort fields, and deterministic tie-breaker keys (`created_at, id`). | [18 — API Design Standards](../modules/18-api-design-standards.md) |
| `LES-02` | Historical Lesson | **N+1 query degradation** | Audit query counts and `EXPLAIN` plans on list/detail endpoints; batch or join projections explicitly. | [06 — Backend Architecture](../modules/06-backend-architecture.md) |
| `LES-03` | Historical Lesson | **Modal lifecycle & focus leakage** | Trap focus inside open modals, support `Escape`, and restore focus to the trigger on close. | [17 — Accessibility Standards](../modules/17-accessibility-standards.md) |
| `LES-04` | Historical Lesson | **Broken menu semantics & keyboard handling** | Use semantic menu/listbox patterns with arrow keys, `Enter`/`Space`, and `Escape`—never clickable `<div>` stacks. | [17 — Accessibility Standards](../modules/17-accessibility-standards.md) |
| `LES-05` | Historical Lesson | **Sensitive data in CI failure artifacts** | Explicitly redact secrets, tokens, cookies, and auth headers in failure bundles and verify sanitization. | [21 — Exception Handling](../modules/21-exception-handling.md) |
| `LES-06` | Historical Lesson | **Workflow syntax validation vs. remote CI execution** | Treat `actionlint` as YAML/schema validation only; verify actual remote GitHub Actions runner startup separately. | [23 — Testing Strategy](../modules/23-testing-strategy.md) |
| `LES-07` | Historical Lesson | **Environment-related Maven file-lock failures** | Account for Windows/antivirus/concurrent-process file locks on build artifacts; verify cleanly in isolated runs rather than assuming code breakage. | [23 — Testing Strategy](../modules/23-testing-strategy.md) |
| `LES-08` | Historical Lesson | **Trusted proxy & forwarded-header spoofing** | Never trust `X-Forwarded-For` / `X-Forwarded-Proto` by default; restrict trust to explicit proxy CIDRs/hops. | [22 — Security Guidelines](../modules/22-security-guidelines.md) |
| `LES-09` | Historical Lesson | **Backup & recovery evidence limitations** | Verify actual restore + integrity + RTO/RPO, and state synthetic vs. production volume limits honestly. | [22 — Security Guidelines](../modules/22-security-guidelines.md) |
| `LES-10` | Historical Lesson | **Incomplete rebranding compatibility** | Build a full inventory of code, configs, CI, env keys, URLs, and tests before renaming/rebranding. | [04 — Repository Standard](../modules/04-repository-standard.md) |
| `LES-11` | Historical Lesson | **Partial agent edits** | Audit complete files and cross-references after agent edits rather than assuming multi-file tasks finished uniformly. | [10 — Git Standards](../modules/10-git-standards.md) |
| `LES-12` | Historical Lesson | **Trusting summaries instead of inspecting diffs** | Read the full `git diff` and raw tool outputs before accepting any batch. | [10 — Git Standards](../modules/10-git-standards.md) |
| `LES-13` | Historical Lesson | **Excessive status polling** | Rely on event/completion notifications or bounded checks instead of tight polling loops. | [01 — Engineering Philosophy](../modules/01-engineering-philosophy.md) |
| `LES-14` | Historical Lesson | **Excessive micro-handoffs** | Execute coherent, reviewable batches rather than fragmenting tightly coupled work across noisy tiny handoffs. | [01 — Engineering Philosophy](../modules/01-engineering-philosophy.md) |
| `LES-15` | Historical Lesson | **Conflating local, remote, and production verification** | Label local checks, remote CI runs, staging tests, and production observations explicitly in every report. | [09 — Documentation Standards](../modules/09-documentation-standards.md) |

---

## 4. Inferred Risks (Classified Separately)

The items below are **inferred engineering risks** rather than single specific incident citations:

| Risk ID | Inferred Risk | Mechanism of Failure | Preventive Control |
|---|---|---|---|
| `RSK-01` | **Premature abstraction** | Creating generic multi-layered factories/interfaces for one concrete case slows iteration and obscures flow. | Require at least two verified varying use cases or a hard boundary before abstracting. |
| `RSK-02` | **Review-loop inflation** | Running endless ceremonial review cycles on low-risk changes wastes time without improving safety. | Calibrate independent review strictly to Tier 2/3 risk (security, concurrency, data integrity). |
| `RSK-03` | **AI diff blindness** | Skimming AI summaries misses subtle dropped assertions, silent fallbacks, or deleted edge-case guards. | Mandate line-by-line `git diff` inspection prior to approval. |
| `RSK-04` | **Test theater** | Mocking core persistence/validation layers makes suites pass while real invariants fail in runtime. | Test authoritative boundaries (DB constraints, real HTTP validation, final persisted state). |
| `RSK-05` | **Scale theater** | Over-engineering distributed queues/clusters for small workloads creates operational failure modes without demand. | Measure bottlenecks first; default to modular monoliths. |
| `RSK-06` | **Design-by-template** | Copying generic showcase UI templates leaves product identity incoherent and workflows awkward. | Research broadly, extract useful patterns, and design around real user tasks. |
| `RSK-07` | **Motion for motion's sake** | Gratuitous transitions, parallax, or heavy WebGL degrade INP/FPS and frustrate daily users. | Use purposeful subtle motion, respect `prefers-reduced-motion`, and clean up GPU resources. |
| `RSK-08` | **Release-by-local-confidence** | Assuming "works on my machine" predicts remote CI, reverse proxies, multi-replica limits, or production behavior. | Verify environment parity, topology-aware limits, and remote publication state explicitly. |
| `RSK-09` | **Unnecessary dependency accumulation** | Installing heavy third-party packages for trivial tasks expands CVE surface and bundle size. | Evaluate cost/license/maintenance in the External Resource Register before adding dependencies. |
| `RSK-10` | **Research without a decision outcome** | Open-ended browsing of showcases/repos stalls delivery without producing concrete choices. | Time-box research by work type and record explicit `Adopt / Adapt / Reject` outcomes. |

---

## 5. Project-Specific New Entries

Append new project lessons below using the format above, keeping **Historical Incidents**, **Inferred Risks**, and **Recommendations** strictly separated.

| ID | Category (`Historical` / `Inferred Risk` / `Recommendation`) | Date & Commit / Ref | Summary & Qualifications | Preventive Control |
|---|---|---|---|---|
| `<ID>` | `<Category>` | `<Date / Commit>` | `<Exact facts + qualifications>` | `<Actionable rule>` |
