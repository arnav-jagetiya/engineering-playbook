# External Resource Discovery & Evaluation Register

> Companion register for [04 — Repository Standard](../modules/04-repository-standard.md), [02 — Project Lifecycle Standard](../modules/02-project-lifecycle-standard.md), and [12 — UI Design System](../modules/12-ui-design-system.md).

---

## 1. Purpose & Governance Rules

> **Research before reinventing. Evaluate before adopting. Verify before relying.**

This register separates four distinct lifecycle states so teams never confuse finding or installing a resource with verifying it in production:

1. **Research Findings:** What problem needed solving, which design references / libraries / open-source repos / MCP tools / plugins were surveyed, and why one option was chosen or rejected.
2. **Acquisition Details:** Official source URL, exact version or commit hash, license & commercial-use compatibility, acquisition method, and any local modifications.
3. **Integration Status:** Whether the resource is merely *evaluated*, *acquired/installed*, *authenticated* (for plugins/MCPs), or *actively integrated* into the application.
4. **Verification Evidence:** Actual build, test, accessibility, responsiveness, performance, and security checks run against the integrated resource inside the live project.

---

## 2. Research & Evaluation Log

Record design inspirations, component libraries, open-source reference repositories, and developer plugins/MCP tools evaluated during `PLAN`:

| Entry ID | Category | Resource & Source URL | Decision (`Adopt` / `Adapt` / `Reference Only` / `Reject`) | Evaluation Criteria (Compat, A11y, Perf, Security, Maint, License) | Decision Rationale |
|---|---|---|---|---|---|
| `RES-001` | `<Design / UI Kit / OSS / Icon / Font / Plugin / MCP>` | `<Name + official URL>` | `<Decision>` | `<Concise evidence-based assessment>` | `<Why chosen or rejected>` |

---

## 3. Acquisition & Provenance Inventory (Adopted / Adapted Resources Only)

Track every adopted or selectively adapted external library, font, icon pack, template, or code reference:

| Entry ID | Exact Version / Commit SHA | License & Attribution Required? | Acquisition Method (`npm` / `pip` / `git clone` / `official download` / `CLI`) | Local Modifications | Auth / Commercial-Use Verified? |
|---|---|---|---|---|---|
| `RES-001` | `<vX.Y.Z or full SHA>` | `<MIT / Apache-2.0 / OFL / etc. + attribution note>` | `<Official channel used>` | `<None or exact files adapted>` | `<Yes / N/A>` |

---

## 4. Integration & Verification Tracker

**Rules:**
- *Finding ≠ Integration. Cloning ≠ Integration. Installing ≠ Integration.*
- *For plugins/MCPs/CLIs: Installed ≠ Authenticated ≠ Functionally Verified.*

| Entry ID | Installed? | Authenticated? (if tool/MCP) | Integrated Into App? | Live Verification Evidence (Build, Tests, A11y, Perf, Security) | Known Limitations / Remaining Checks |
|---|---|---|---|---|---|
| `RES-001` | `<Yes/No>` | `<Yes/No/N/A>` | `<Yes/No>` | `<Exact commands & observed outcomes>` | `<Unverified surfaces or constraints>` |
