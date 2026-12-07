# 07 — Architecture Decision Records

---

## 1. Purpose and Scope

This module defines when and how Architecture Decision Records (ADRs) are created, reviewed, updated, and superseded. ADRs preserve engineering rationale so teams understand *why* a consequential decision was made, *what alternatives were rejected*, and *what conditions would justify revisiting it*.

---

## 2. Core Principles

1. **Capture decisions close to the moment they are made.** Reconstructing rationale months later loses critical constraints and rejected options.
2. **Record trade-offs honestly.** Every architectural decision has downsides; an ADR without negative consequences is marketing, not engineering.
3. **Immutable history via supersession.** Once accepted, never silently rewrite an ADR to pretend the past was different—create a new ADR that supersedes the old one.
4. **Match ceremony to risk.** ADRs are mandatory for consequential decisions, not for trivial formatting or local helper refactors.

---

## 3. When an ADR Is Required

| Project Tier | ADR Expectation |
|---|---|
| **Tier 1** | Optional unless a choice creates lasting lock-in or non-obvious operational constraints |
| **Tier 2** | Required for consequential architectural, database, authentication, API versioning, or build-vs-buy decisions |
| **Tier 3** | Required for all significant system boundaries, tenant-isolation models, concurrency/ledger designs, security architecture, and infrastructure topology |

Typical triggers across tiers:
- Choosing modular monolith vs. multi-service extraction, or adding background workers/queues.
- Selecting primary persistence, schema/ledger patterns, or multi-tenant isolation strategy.
- Adopting a major external framework, UI system, auth provider, or third-party platform.
- Defining cross-cutting API versioning, pagination, or error-contract conventions.
- Accepting significant technical debt or operational limitations deliberately.

---

## 4. ADR Lifecycle and Statuses

| Status | Meaning |
|---|---|
| **Proposed** | Drafted for review and alternative comparison; not yet approved for implementation |
| **Accepted** | Approved by the decision owner(s) and actively governing the system |
| **Rejected** | Evaluated and declined; preserved so teams do not repeatedly re-propose the same option |
| **Deprecated** | No longer recommended for new work due to shifted context, without a direct single replacement |
| **Superseded** | Replaced by a newer accepted ADR (`Superseded by ADR-XXXX`), with bidirectional links |

---

## 5. Required ADR Content

Use [Architecture & ADR Template](../templates/architecture-and-adr-template.md). Every ADR MUST include:

1. **Metadata:** Unique sequential ID (`ADR-0001`), concise title, date, status, author(s)/reviewer(s), and project tier.
2. **Context:** The problem statement, functional/non-functional drivers, constraints, and existing system state.
3. **Decision:** Clear, unambiguous statement of what was chosen (conceptual, logical, and physical impact where relevant).
4. **Alternatives Considered:** At least two realistic alternatives (including "do nothing" or simpler baseline when relevant) and concrete reasons each was not chosen.
5. **Consequences and Trade-Offs:** Positive outcomes, negative trade-offs, operational/security costs, and migration or reversibility implications.
6. **Evidence and Provenance:** Benchmarks, prototype findings, or external resource evaluations that informed the decision.
7. **Revisit Triggers:** Concrete conditions (scale threshold, cost, team size, security change) that should trigger re-evaluation.

---

## 6. Common Mistakes and Anti-Patterns

- **Post-hoc rubber-stamp ADRs:** Writing an ADR after coding finishes that lists no real alternatives and omits downsides.
- **Silently editing accepted ADRs:** Changing history instead of issuing a superseding ADR when architecture evolves.
- **ADR bloat:** Writing formal ADRs for trivial library utilities or reversible local refactors.
- **Missing revisit criteria:** Making a tactical Tier 1/2 shortcut without recording what scale or risk signal requires upgrading it later.

---

## 7. Verification and Acceptance Criteria

ADR governance is satisfied when:

1. Every consequential architectural decision in Tier 2/3 projects has a corresponding accepted ADR stored under version control (e.g., `docs/adr/`).
2. Each ADR documents context, explicit alternatives, honest negative consequences, and evidence.
3. Superseded decisions link forward to their replacement and backward to the original record.

---

## 8. Cross-References

- [01 — Engineering Philosophy](./01-engineering-philosophy.md) — Documenting decisions and trade-offs.
- [02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md) — Tier-based ADR expectations.
- [04 — Repository Standard](./04-repository-standard.md) — Where ADRs live in the repository.
- [09 — Documentation Standards](./09-documentation-standards.md) — Evidence and provenance standards.
- [Architecture & ADR Template](../templates/architecture-and-adr-template.md)
