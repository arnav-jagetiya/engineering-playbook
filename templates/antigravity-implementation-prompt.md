# Antigravity Implementation Prompt

> Companion template for [01 — Engineering Philosophy](../modules/01-engineering-philosophy.md) and [02 — Project Lifecycle Standard](../modules/02-project-lifecycle-standard.md).

Use this template when delegating a substantive implementation batch to Antigravity (or another implementation agent) so scope, architectural boundaries, constraints, and verification expectations are unambiguous.

---

## Prompt Template

```markdown
# TASK: <Concise imperative task title>

## 1. Context & Repository State
- **Repository Path:** `<absolute path>`
- **Branch:** `<expected branch>`
- **Project Tier:** `<Tier 1 | Tier 2 | Tier 3>`
- **Target Environment:** `<Local | Portfolio | Beta | Production>`
- **Playbook / Spec References:** `<Links or IDs of approved requirements, ADRs, or modules>`

## 2. Objective & Exact Scope
Implement ONLY the following approved scope:
- `<Deliverable 1>`
- `<Deliverable 2>`

### Explicit Exclusions (Do Not Expand Beyond Scope)
- `<What must NOT be modified or added>`

## 3. Architecture & Engineering Constraints
- **Three-Level Boundaries:** `<Conceptual / Logical / Physical constraints>`
- **Invariants & Data Integrity:** `<Database constraints, atomic transactions, conditional updates/locks, idempotency, tenant scoping>`
- **API / DTO / Validation:** `<Contract shape, strict DTO allowlisting, bounded pagination, deterministic ordering, safe error responses>`
- **Frontend / UI / Motion / A11y (if applicable):** `<Feature boundaries, server vs. UI state, loading/empty/error/disabled states, WCAG AA, keyboard/focus, reduced motion>`
- **External Resources:** `<Use only approved dependencies/assets; record source, version/commit, license, acquisition method, and verify live integration>`

## 4. Non-Negotiable Safety & Git Restrictions
- Inspect existing files and `git status` before editing; preserve all existing user changes.
- Do NOT run destructive Git commands (`git reset`, `git clean`, forced checkout, force push).
- Do NOT commit, push, tag, or publish unless explicitly instructed.
- Do NOT bypass paywalls, auth gates, licensing, or access controls.
- Do NOT fabricate test results, benchmarks, or historical claims.

## 5. Acceptance Criteria
1. `<Observable acceptance criterion 1>`
2. `<Observable acceptance criterion 2>`
3. `<All required checks executed after final edits>`

## 6. Required Verification & Handoff Output
Run appropriate checks (lint, typecheck, unit/integration/E2E/security/a11y as scoped) and inspect the full `git diff` before finishing.
Report honestly:
1. Exact repository path, branch, and HEAD commit.
2. Summary of files created, modified, and deleted.
3. Exact commands executed, environment, scope, pass/fail counts, skipped checks, and unverified areas.
4. Full diff inspection findings and any known limitations or open decisions.
```
