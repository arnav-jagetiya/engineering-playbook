# 04 — Repository Standard

---

## 1. Purpose and Scope

This module defines how software repositories are structured, how files and documentation are placed across functional domains, how external resources are acquired and tracked, and how repository hygiene is maintained across the lifecycle.

---

## 2. The Four Repository Domains

Every repository SHOULD organize its contents clearly across four logical domains, adapted to the conventions of the project's stack:

| Domain | Responsibility | Typical Contents |
|---|---|---|
| **1. Governance & Metadata** | Project identity, legal terms, versioning, contributor rules, and environment contracts | `README.md`, `CHANGELOG.md`, `VERSION`, `LICENSE`, `.gitignore`, `.editorconfig`, `.env.example`, dependency manifests |
| **2. Core Source** | Authoritative application code, domain logic, or primary handbook modules | `src/` (or `app/`, `modules/`), logically partitioned into clear feature/domain boundaries |
| **3. Supporting Assets & Templates** | Reusable blueprints, prompts, checklists, diagrams, tokens, and media | `templates/`, `assets/`, `docs/`, `adr/` |
| **4. Verification & Operations** | Automated tests, CI/CD workflows, container/deploy configs, and operational scripts | `tests/` (or colocated tests), `.github/workflows/`, `infra/`, `scripts/` |

Keep these domains distinct so operational scaffolding, temporary experiments, or third-party copies never pollute core source directories.

---

## 3. Documentation Placement Standard

Place documentation where engineers naturally look for it and where changes stay coupled to the code they describe:

- **Repository Root:** `README.md` (overview, quickstart, architecture summary, navigation), `CHANGELOG.md` (notable shipped changes), `VERSION` (single source of truth when used), `LICENSE`.
- **Architecture & Decisions (`docs/` or `docs/adr/`):** System overview, three-level architecture notes, threat models, and immutable Architecture Decision Records.
- **Companion Templates & Registers (`templates/`, `assets/`):** Copyable templates, implementation/review prompts, verification checklists, and evaluation/lessons registers.
- **Module/Package READMEs:** Brief local context when a subsystem has non-obvious invariants or setup steps.

---

## 4. Repository Hygiene Rules

### Normative Requirements

1. **MUST NOT commit secrets or credentials:** Never commit `.env` files with live secrets, API keys, private keys, tokens, or sanitized-pending dump files. Provide `.env.example` with non-secret placeholder values only.
2. **MUST NOT commit unnecessary binaries or build artifacts:** Exclude build outputs (`dist/`, `build/`, `target/`), caches, dependency directories (`node_modules/`, `.venv/`), and OS junk (`.DS_Store`, `Thumbs.db`) via `.gitignore`.
3. **MUST remove unused experiments before release:** Temporary scripts, scratch files, and superseded prototypes MUST be removed during `RELEASE & LEARN` rather than left orphaned in the tree.
4. **MUST preserve existing user work:** Never overwrite, delete, or discard untracked or modified user work without explicit authorization.
5. **MUST inventory affected references during rebranding or restructuring:** When renaming a project, package, directory, or domain term, perform a complete repository-wide reference inventory (configs, CI, scripts, docs, URLs, tests) rather than partial edits.

---

## 5. External Resource Discovery, Acquisition, and Integration

External libraries, UI component kits, templates, icons, fonts, MCP servers, and open-source reference repositories are governed by one rule:

> **Research before reinventing. Evaluate before adopting. Verify before relying.**

Treat **research**, **acquisition**, and **integration** as three separate, auditable activities tracked in [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md).

### 5.1 Discovery & Evaluation

- Before building complex UI primitives, charts, data tables, editors, auth flows, or CI tooling from scratch, survey established options (e.g., component primitives, open-source repositories, official SDKs, plugins/MCP tools).
- Evaluate every candidate on: compatibility, accessibility, responsiveness, customizability, performance, maintenance activity, security posture, license terms, and net value over custom code.
- Inspect original open-source repositories (releases, open issues, dependencies, architecture, license) before deciding between direct reuse, selective adaptation, reference-only study, or independent implementation.

### 5.2 Acquisition Rules

- **Normative:** Acquire external resources ONLY through technically and legally permitted official channels (package managers, official registries, official CLIs, `git clone`, official release archives/ZIPs, official docs, or explicitly permitted fonts/icons/templates).
- **Normative:** Never bypass paywalls, authentication gates, licensing terms, or access controls.
- **Normative:** Verify license compatibility and commercial-use permissions before adoption.
- **Normative:** Record each significant external resource's **source URL, version or commit hash, license, acquisition method, and local modifications**.
- **Normative:** Do not blindly vendor or copy entire third-party repositories into your repo. Avoid unnecessary binaries or generated artifacts.

### 5.3 Tooling, Plugins, and MCP Integrations

When adopting developer plugins, CLIs, or MCP servers:

- Verify **installation**, **authentication**, and **functional verification** as three separate checks.
- *Installed does not mean authenticated. Authenticated does not mean functionally verified.*
- Use only authorized tools and least-privilege permissions required for the task.

### 5.4 Integration Verification

Finding, cloning, or installing a resource is **not** integration. Integration is verified only when the resource builds cleanly, functions correctly inside the actual application, passes accessibility/responsiveness/performance/security checks, and introduces no licensing or maintenance conflicts.

---

## 6. Common Mistakes and Anti-Patterns

- **Unnecessary dependency accumulation:** Pulling in heavy packages for trivial helpers, increasing supply-chain surface and bundle size.
- **Shadow vendoring:** Copying files from an open-source repo without attribution, license preservation, or tracking upstream provenance.
- **Partial rebranding:** Updating `README.md` while leaving old project names inside Dockerfiles, CI workflows, environment variables, or test fixtures.
- **Polluted working trees:** Leaving generated logs, screenshots, or scratch artifacts tracked in Git.

---

## 7. Verification and Acceptance Criteria

A repository meets this standard when:

1. Files are cleanly separated across the four repository domains with no tracked build outputs or secrets.
2. Root documentation (`README.md`, `CHANGELOG.md`, `VERSION`, `LICENSE`) matches actual repository contents.
3. Significant external resources have recorded source, version/commit, license, acquisition method, and verified integration status.
4. No orphaned experiments or broken internal paths remain after cleanup.

---

## 8. Cross-References

- [02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md) — Research-depth calibration and lifecycle gates.
- [09 — Documentation Standards](./09-documentation-standards.md) — Provenance, attribution, and documentation links.
- [10 — Git Standards](./10-git-standards.md) — Commits, branching, staging, and diff review.
- [15 — Icons](./15-icons.md) — Licensing and provenance for icon/media assets.
- [22 — Security Guidelines](./22-security-guidelines.md) — Supply-chain security and secret management.
- [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md)
