# 09 — Documentation Standards

---

## 1. Purpose and Scope

This module defines standards for READMEs, technical specifications, architecture diagrams, handoff reports, verification evidence, and external resource provenance. Documentation exists to reduce ambiguity, preserve rationale, and state honestly what is verified versus what remains unknown.

---

## 2. Core Principles

1. **Documentation is part of the deliverable.** A feature or standard is incomplete if setup steps, contracts, limitations, or handoff facts contradict reality.
2. **State facts with evidence; mark inferences explicitly.** Never blend verified command outputs, commit hashes, or historical incidents with assumptions or untested extrapolations.
3. **Document close to the source.** Keep module docs, ADRs, schemas, and READMEs synchronized in the same change batch as the implementation.
4. **Be concise and navigable.** Favor scannable structure, tables, and explicit cross-references over walls of redundant prose.

---

## 3. Repository & Technical Documentation Standards

### Root `README.md`

Every project README SHOULD cover:
- Concise identity and purpose (what the project does and who it is for).
- Clear navigation/index to major modules, docs, and companion templates.
- Exact prerequisites, local setup, configuration contract (`.env.example`), and run/test commands.
- Current version/status and license.
- Honest scope boundaries and known limitations.

### `CHANGELOG.md` and `VERSION`

- Follow Semantic Versioning (`MAJOR.MINOR.PATCH`).
- Record only **actually implemented and verified changes** in `CHANGELOG.md`—never list planned or unimplemented work under a released version header.
- Keep `VERSION`, `README.md`, and `CHANGELOG.md` synchronized at release boundaries.

### Architecture & Flow Diagrams

- Use clear diagrams (such as Mermaid flowcharts, sequence diagrams, or ERDs) when visualizing multi-boundary workflows, auth handshakes, state machines, or data schemas.
- Keep diagrams aligned with actual module boundaries and avoid undocumented magic arrows.

---

## 4. Verification Evidence, Handoffs, and Historical Provenance

### Normative Evidence Rules

1. **MUST report exact verification scope:** Every test, check, or release handoff report MUST list the exact commands run, environment, commit/version, scope, results, failures, skipped checks, blockers, and unverified areas ([23 — Testing Strategy](./23-testing-strategy.md)).
2. **MUST distinguish verification contexts:**
   - **Local vs. Remote vs. Production:** Local workflow syntax validation (e.g., `actionlint`) does NOT prove remote CI runner startup or execution. Local tests do NOT prove production scale.
   - **Rejection vs. Success:** Security/rate-limit probe responses (such as backend `401` or proxy `429` blocks) verify defense behavior—never describe error rejections as successful application requests.
   - **Synthetic vs. Production Recovery:** Synthetic disaster-recovery exercises do NOT prove production-scale RTO/RPO recovery without matching volume and constraints.
3. **MUST distinguish historical incidents, inferred risks, and recommendations:** When documenting lessons learned (see [Engineering Lessons & Anti-Patterns Register](../assets/engineering-lessons-and-anti-patterns-register.md)), cite exact historical facts (commits, counts, failures, and qualifications) separately from forward-looking inferences.
4. **MUST sanitize failure artifacts:** Diagnostic bundles, CI logs, and failure artifacts attached to issues or handoffs MUST strip secrets, tokens, cookies, and sensitive payloads.

### External Resource Provenance

When external design references, libraries, icons, fonts, templates, or open-source snippets are adopted ([04 — Repository Standard](./04-repository-standard.md)), record:
- **Source & Author/Upstream URL**
- **Exact Version or Commit Hash**
- **License & Commercial-Use Terms**
- **Acquisition Method** (package manager, CLI, clone, official download)
- **Local Modifications** and **Integration Verification Status**

Track these in [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md).

---

## 5. Handoff Reports

Every substantial engineering or AI-assisted handoff MUST summarize:
- Files created, modified, or deleted (exact paths).
- Summary of behavioral and structural changes.
- Exact verification commands run and their observed outputs (plus what was *not* run or failed).
- Known limitations, blockers, and required human decisions.
- Next recommended step (e.g., review, remediation, or approval).

Use [Independent Review & Handoff Prompt](../templates/independent-review-and-handoff-prompt.md) for structured review handoffs.

---

## 6. Common Mistakes and Anti-Patterns

- **Aspirational documentation:** Documenting planned features in `README.md` or `CHANGELOG.md` as if they already exist.
- **Overclaiming check results:** Reporting "CI is green" based solely on local lint/syntax checks, or treating HTTP 401 rejections as passing functional requests.
- **Missing provenance:** Pasting external code, icons, or templates without recording source, license, or modifications.
- **Stale cross-references:** Renaming or moving files without updating navigation links.

---

## 7. Verification and Acceptance Criteria

Documentation meets this standard when:

1. All internal links and module cross-references resolve accurately.
2. `README.md`, `CHANGELOG.md`, and `VERSION` reflect actual repository state.
3. Handoffs and registers separate verified facts, qualifications, inferred risks, and recommendations cleanly.
4. Adopted external resources have documented provenance and licensing.

---

## 8. Cross-References

- [04 — Repository Standard](./04-repository-standard.md) — Placement of docs and provenance hygiene.
- [07 — Architecture Decision Records](./07-architecture-decision-records.md) — Recording architectural rationale.
- [10 — Git Standards](./10-git-standards.md) — Inspecting diffs and verifying published commits.
- [23 — Testing Strategy](./23-testing-strategy.md) — Verification report requirements.
- [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md)
- [Engineering Lessons & Anti-Patterns Register](../assets/engineering-lessons-and-anti-patterns-register.md)
