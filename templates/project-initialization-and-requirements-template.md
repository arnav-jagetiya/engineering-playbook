# Project Initialization & Requirements Template

> Companion template for [02 — Project Lifecycle Standard](../modules/02-project-lifecycle-standard.md) and [01 — Engineering Philosophy](../modules/01-engineering-philosophy.md).

---

## 1. Project Identity & Tier Classification

- **Project Name:** `<name>`
- **Repository / Owner:** `<url-or-owner>`
- **Target Version / Milestone:** `<v0.1.0 / M1>`
- **Environment Target:** `<Local Dev | Demonstration | Portfolio | Controlled Beta | Public Production>`
- **Selected Project Tier:** `<Tier 1 — Lightweight | Tier 2 — Portfolio-Grade | Tier 3 — Enterprise-Grade>`
- **Risk Justification:** `<Explain why this tier matches actual security, data-integrity, multi-tenancy, and operational risk.>`

---

## 2. Problem Statement & Intended Users

- **Problem:** `<What concrete problem exists today?>`
- **Intended Users / Personas:** `<Who uses or operates the system?>`
- **Desired Outcome:** `<What measurable or observable outcome defines success?>`

---

## 3. Scope & Explicit Exclusions

### In Scope

- `<Deliverable / capability 1>`
- `<Deliverable / capability 2>`

### Out of Scope (Explicit Exclusions)

- `<Deferred capability or non-goal 1>`
- `<Deferred capability or non-goal 2>`

---

## 4. Functional Requirements & Acceptance Criteria

| ID | Requirement | Priority | Acceptance Criteria (Observable & Testable) |
|---|---|---|---|
| FR-1 | `<User or system capability>` | `<Must / Should>` | `<Exact verifiable condition>` |
| FR-2 | `<User or system capability>` | `<Must / Should>` | `<Exact verifiable condition>` |

---

## 5. Non-Functional Requirements

- **Security & Isolation:** `<AuthN/AuthZ, tenant isolation, secret handling, proxy/rate limits>`
- **Data Integrity & Concurrency:** `<Authoritative invariants, transactions, idempotency, locking>`
- **Accessibility:** `<WCAG AA contrast, keyboard walkthrough, reduced motion>`
- **Performance (Contextual Targets):** `<LCP/INP/CLS or API latency starting targets + measurement context>`
- **Reliability & Recovery:** `<Error handling, backups/restore scope, RTO/RPO if applicable>`
- **Observability & Maintainability:** `<Structured logging, correlation IDs, repository standards>`

---

## 6. Assumptions, Constraints & Visual Direction

- **Assumptions:** `<Explicit assumptions that would change design if false>`
- **Constraints:** `<Hosting limits, budget, timeline, compliance, runtime constraints>`
- **Product Identity & Visual Direction (if user-facing):** `<Tone, layout hierarchy, theme mode, typography/color direction, external design research notes>`
- **External Research Depth:** `<Calibrated to work type: Major product | New feature | Routine fix | Isolated change>`

---

## 7. Architecture Outline (Three-Level View)

- **Conceptual:** `<Core domain capabilities, invariants, and interactions>`
- **Logical:** `<Modules, layers, DTO boundaries, dependency direction>`
- **Physical:** `<Repository layout, runtime topology, database/workers, deployment target>`
- **Planned ADRs:** `<List consequential decisions requiring ADRs>`

---

## 8. Risks & Mitigations

| Risk | Likelihood / Impact | Mitigation |
|---|---|---|
| `<Technical, security, concurrency, or dependency risk>` | `<Low/Med/High>` | `<Concrete architectural or verification mitigation>` |

---

## 9. Milestones & Verification Gates

| Milestone | Scope | Four-Stage Exit Criteria (`PLAN → BUILD → VERIFY → RELEASE & LEARN`) |
|---|---|---|
| `M1` | `<Initial foundation>` | `<Required tests, lint/build, diff review, docs>` |
| `M2` | `<Core workflows>` | `<Required integration/E2E/security checks, handoff>` |

---

## 10. Definition of Completion

- [ ] All in-scope functional and non-functional acceptance criteria verified with evidence.
- [ ] All tier-required tests pass after final code edits; skipped/unverified areas are documented honestly.
- [ ] Security, DTO, validation, and error-handling boundaries reviewed.
- [ ] External resources logged with provenance, license, and verified integration status.
- [ ] `README.md`, `CHANGELOG.md`, `VERSION`, ADRs, and lessons register updated to match actual state.
