# 02 — Project Lifecycle Standard

---

## 1. Purpose and Scope

This module defines how projects are classified by risk, planned before implementation, and executed through structured delivery gates. It preserves the authoritative lifecycle discipline of the Engineering Playbook and pairs it with a practical three-tier risk model and four-stage execution loop.

---

## 2. Project Planning Requirements

Before writing production code on any meaningful initiative, define a planning baseline proportional to complexity and risk (using [Project Initialization & Requirements Template](../templates/project-initialization-and-requirements-template.md)):

- **Problem and intended users:** Who experiences the problem, what workflow is affected, and what outcome defines success.
- **Functional requirements:** Concrete capabilities, user flows, and system behaviors required in scope.
- **Non-functional requirements:** Security, reliability, accessibility, performance, scalability, observability, and maintainability expectations.
- **Scope and explicit exclusions:** What is intentionally deferred or out of scope to prevent uncontrolled expansion.
- **Assumptions and constraints:** Budget, hosting limits, compliance rules, team bandwidth, and external dependencies.
- **Acceptance criteria:** Observable, testable conditions that prove each requirement is met.
- **Architecture and technology decisions:** Conceptual/logical/physical outline and key trade-offs.
- **Risks and mitigations:** Known technical, operational, security, and dependency risks with concrete mitigations.
- **Milestones and verification gates:** Ordered delivery increments and what must pass at each gate.
- **Definition of completion:** Required tests, documentation, security checks, and release readiness criteria.

---

## 3. Three Project Tiers

Select a project tier according to **actual operational, security, and data-integrity risk**—never for prestige, résumé signaling, or visual complexity. Time pressure MUST NOT weaken the essential controls of the selected tier.

| Dimension | Tier 1 — Lightweight | Tier 2 — Portfolio-Grade | Tier 3 — Enterprise-Grade |
|---|---|---|---|
| **Typical Systems** | Utilities, CLI tools, prototypes, low-risk apps | Serious full-stack projects, public portfolio apps | Multi-tenant, business-critical, security-sensitive, or operationally significant systems |
| **Planning & Design** | Clear scope, exclusions, acceptance criteria, focused architecture | Full requirements, architecture, DB/API design, consequential ADRs | Threat modelling, tenant isolation design, data-integrity & concurrency specs, full ADRs |
| **Security & Integrity** | Basic security hygiene, secret protection, safe input handling | AuthN/AuthZ where relevant, boundary validation, safe error handling | Strict tenant isolation, atomic invariants, concurrency control, secrets/proxy hardening |
| **Verification** | Essential unit tests, focused integration checks, lint, build | Unit + integration tests, critical E2E, contract & security checks, CI where appropriate | Concurrency, resilience, failure-path, security, accessibility, and operational verification |
| **Documentation & Ops** | Concise README, honest limitations, clean Git history | Complete setup/architecture docs, deployment readiness | Runbooks, observability, backup/restore verification, release gates, operational ownership |

---

## 4. Authoritative Lifecycle and Four-Stage Execution Model

The playbook's detailed project lifecycle (discovery → planning → architecture & design → incremental implementation → verification → release & maintenance) remains authoritative. Within each project milestone or feature batch, execute work through four disciplined stages:

### Stage 1: PLAN

- Clarify requirements, scope, exclusions, and acceptance criteria.
- Establish architectural boundaries, data invariants, and risk mitigations.
- Conduct proportionate external research (product UX, design systems, libraries, open-source references, and tooling).
- Define deliberate visual/product direction for user-facing work.
- Evaluate tools, MCP integrations, and reusable resources before building custom equivalents.
- Define milestones and concrete verification gates.

### Stage 2: BUILD

- Implement in coherent, reviewable batches aligned with logical module boundaries.
- Acquire approved external resources through official channels with verified licensing and provenance.
- Enforce architectural boundaries (DTOs, validation, transactions, dependency direction).
- Run targeted development checks continuously while building.
- Add dependencies and abstractions only when justified by real requirements.

### Stage 3: VERIFY

- Execute automated test suites, linters, typechecks, and production builds.
- Inspect the full actual diff rather than relying on summaries.
- Verify security, accessibility, responsiveness, performance measurements, and data integrity.
- Test integrated external resources inside the real application context.
- Record concrete verification evidence alongside failures, skipped checks, blockers, and unverified areas.

### Stage 4: RELEASE & LEARN

- Update READMEs, changelogs, version metadata, ADRs, and handoff documentation to reflect actual shipped behavior.
- Deploy or publish only through verified, repeatable procedures appropriate to the target environment.
- Remove dead code, unused experiments, and temporary debug scaffolding.
- Capture concrete lessons learned and inferred risks in the lessons register.
- Distill reusable patterns and templates back into the organization's knowledge base.

### Contextual Effort-Allocation Heuristics

The percentages below are **planning heuristics, not mandatory quotas**:

| Tier | Plan | Build | Verify | Release & Learn |
|---|---:|---:|---:|---:|
| **Tier 1** | 10–15% | 55–65% | 15–20% | 5–10% |
| **Tier 2** | 15–20% | 45–55% | 20–25% | 10–15% |
| **Tier 3** | 20–25% | 35–45% | 25–30% | 10–15% |

---

## 5. Research-Depth Calibration

Calibrate external research so it improves concrete decisions without becoming an execution bottleneck:

| Work Type | Expected Research Depth |
|---|---|
| **Major product initiative** | Meaningful product, design, architecture, and ecosystem resource research |
| **New feature or substantial UI** | Targeted pattern, component, and library research |
| **Routine bug fix** | Focused root-cause investigation inside existing codebase/dependencies |
| **Small isolated change** | No external research unless genuine technical uncertainty requires it |

Treat **research**, **acquisition**, and **integration** as separate gates: discovering or installing a resource never satisfies the verification gate (see [04 — Repository Standard](./04-repository-standard.md) and [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md)).

---

## 6. Common Mistakes and Anti-Patterns

- **Tier inflation or under-tiering:** Treating a multi-tenant financial or auth-heavy app as Tier 1, or forcing Tier 3 bureaucracy onto a 200-line local utility.
- **Skipping PLAN under time pressure:** Writing code before defining invariants and acceptance criteria, creating expensive rework during VERIFY.
- **Verification theater:** Reporting "build passed" as proof that requirements, security, or concurrency guarantees hold.
- **Orphaned RELEASE & LEARN:** Shipping features while leaving documentation stale, temporary files in the repo, and hard-won lessons unrecorded.

---

## 7. Verification and Acceptance Criteria

A project lifecycle baseline is complete when:

1. The project tier is explicitly selected and justified by actual risk.
2. Planning artifacts cover requirements, exclusions, acceptance criteria, risks, and milestones.
3. Each batch progresses through `PLAN → BUILD → VERIFY → RELEASE & LEARN` with recorded evidence before release approval.
4. Any external resource adopted during the lifecycle is tracked separately across research, acquisition, and live integration verification.

---

## 8. Cross-References

- [01 — Engineering Philosophy](./01-engineering-philosophy.md) — Core principles and role accountability.
- [03 — Learning Objectives](./03-learning-objectives.md) — Capturing engineering learning across lifecycle stages.
- [07 — Architecture Decision Records](./07-architecture-decision-records.md) — Governing Tier 2/3 architectural decisions.
- [09 — Documentation Standards](./09-documentation-standards.md) — Handoffs, verification evidence, and provenance.
- [23 — Testing Strategy](./23-testing-strategy.md) — Tier-calibrated verification depth.
- [Project Initialization & Requirements Template](../templates/project-initialization-and-requirements-template.md)
- [Testing & Release Checklist](../templates/testing-and-release-checklist.md)
