# Independent Review & Handoff Prompt

> Companion template for [01 — Engineering Philosophy](../modules/01-engineering-philosophy.md), [09 — Documentation Standards](../modules/09-documentation-standards.md), and [10 — Git Standards](../modules/10-git-standards.md).

Use this template for independent technical review of consequential changes (architecture, security, concurrency, data integrity, or complex integrations) and structured handoffs back to the Human Owner.

---

## Part 1 — Independent Reviewer Prompt

```markdown
# INDEPENDENT REVIEW: <Milestone / PR / Change Title>

## 1. Review Context
- **Repository & Branch:** `<path / branch / commit range>`
- **Project Tier:** `<Tier 1 | Tier 2 | Tier 3>`
- **Changed Scope:** `<Summary of intended change and linked requirements/ADRs>`
- **Author / Primary Executor Claims:** `<Paste verification commands and claims to audit against actual files>`

## 2. Review Focus Areas (Inspect Actual Code & Diff, Not Summaries)
1. **Correctness & Invariants:** Are invariants enforced at authoritative backend/DB boundaries? Are transactions short and atomic? Are concurrency/idempotency edge cases handled?
2. **Security & Isolation:** Are authN, authZ, tenant isolation, input allowlisting, trusted proxies, CORS/CSRF/CSP, secret hygiene, and error sanitization intact?
3. **API, Pagination & Performance:** Are list queries bounded and deterministically ordered? Any N+1 queries, unindexed hot paths, or pool saturation risks?
4. **Frontend, UX & Accessibility (if applicable):** Are server vs. UI states separated, stale requests canceled, empty/error/auth-expiry states handled, and modal/menu keyboard & reduced-motion behaviors verified?
5. **External Resources & Provenance:** Are adopted libraries/assets licensed, minimal, and actually verified in the live build?
6. **Verification Honesty:** Did tests verify authoritative final state rather than mocks ("test theater")? Are skipped checks and unverified areas explicitly disclosed?

## 3. Required Review Output
- Classify every finding strictly as:
  - **Critical / Blocker** (must fix before approval)
  - **Major** (significant design, security, or reliability gap)
  - **Minor** (cleanliness, maintainability, or documentation improvement)
  - **Observation / Limitation** (unverified surface or accepted trade-off)
- Cite exact file paths, line ranges, and failure scenarios for every finding.
- Do NOT modify files unless explicitly instructed to remediate.
```

---

## Part 2 — Final Implementation Handoff Structure

Every final handoff MUST include:

1. **Identity & Git State:** Repository path, branch, base/HEAD commit SHA, and working-tree status (`git status`).
2. **File Inventory:** Exact list of created, modified, and deleted files.
3. **Behavioral Summary:** Concise summary of implemented changes and updated documentation (`README.md`, `CHANGELOG.md`, `VERSION`, ADRs, registers).
4. **Verification Evidence:** Exact commands run *after final edits*, environment, scope, results, failures, skipped checks, blockers, and unverified areas.
5. **Full Diff Review Findings:** Confirmation of no accidental deletions, empty unintended files, broken links, leaked secrets, or out-of-scope edits.
6. **Limitations & Next Action:** Honest remaining gaps, proposed commit message (when requested), and explicit pause for human approval.
