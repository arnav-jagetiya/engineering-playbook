# 01 — Engineering Philosophy

> **Motto:** Design intentionally. Build confidently. Improve continuously.

---

## 1. Purpose and Scope

This module defines the foundational engineering principles, decision-making standards, architectural lens, and AI-assisted accountability rules of the Arnav Engineering Playbook.

It applies to every project governed by this handbook regardless of language, framework, runtime, or project tier. Where later modules define domain-specific standards, those standards exist to operationalize the principles established here.

---

## 2. Core Principles

All engineering work under this playbook is governed by twelve foundational principles:

1. **Simplicity before unnecessary complexity.** Choose the simplest design that satisfies verified requirements and known invariants. Complexity must earn its maintenance cost.
2. **Maintainability over cleverness.** Prefer explicit, readable code and obvious control flow over terse or clever abstractions that obscure intent.
3. **Design before implementation.** Clarify the problem, constraints, boundaries, and acceptance criteria before writing production code.
4. **Security by default.** Treat authentication, authorization, validation, least privilege, and secret hygiene as baseline requirements rather than post-hoc hardening.
5. **Evidence-based engineering decisions.** Base architecture, performance, and release claims on inspected code, measurements, and reproducible checks—never on assumptions or summaries.
6. **Measure before you optimize.** Profile and establish a baseline before introducing caching, denormalization, micro-optimizations, or distributed components.
7. **Optimize for learning and delivery.** Structure work in coherent, verifiable increments that ship reliable value while building durable engineering understanding.
8. **Document important decisions and their rationale.** Record consequential choices, alternatives considered, and expected trade-offs so future maintainers understand *why*, not only *what*.
9. **Test actual behavior.** Verify real invariants, failure paths, boundaries, and authoritative final state rather than testing mocks or implementation trivia.
10. **Maintain reproducible builds and deployments.** Dependencies, environments, configuration contracts, and build outputs must be deterministic and verifiable.
11. **Keep ownership and responsibility boundaries clear.** Every module, boundary, data store, and operational surface must have unambiguous ownership and dependency direction.
12. **Understand, review, and verify AI-generated code.** AI tools accelerate execution, but the human engineer remains accountable for correctness, security, licensing, and maintainability.

---

## 3. Three-Level Architecture Convention

Every non-trivial system or subsystem MUST be reasoned about across three distinct architectural levels so responsibilities do not collapse into ad-hoc file layouts:

| Level | Focus | Key Questions |
|---|---|---|
| **Conceptual** | Responsibilities, purpose, and interactions | What problem does each capability solve, what invariants does it own, and how do capabilities interact? |
| **Logical** | Modules, packages, layers, and boundaries | How are responsibilities partitioned into cohesive modules, contracts, DTOs, and dependency directions? |
| **Physical** | Repository, runtime, deployment, and build | Where do files live, how are artifacts built and packaged, and how do processes/services run in each environment? |

Keeping these three levels separate prevents physical packaging choices (such as splitting services prematurely or organizing strictly by file type) from distorting logical domain boundaries.

---

## 4. Normative vs. Contextual Guidance

Throughout this playbook, guidance is divided into two explicit categories:

- **Normative Requirements (`MUST` / `MUST NOT`):** Non-negotiable standards required to protect correctness, security, data integrity, honesty of verification, and maintainability. Time pressure cannot justify weakening essential controls.
- **Contextual Recommendations (`SHOULD` / `MAY` / Starting Targets):** Practical heuristics, numeric targets (such as planning percentages, motion durations, or latency starting points), and illustrative patterns. These MUST be calibrated to the project's actual tier, risk profile, and measured constraints.

---

## 5. Decision-Making and Trade-Offs

Engineering quality comes from intentional trade-offs rather than chasing absolute ideals.

### Decision Criteria

When evaluating a design, dependency, or architectural change, weigh:

1. **Invariant protection:** Which boundary enforces correctness even under invalid input, retries, or concurrent requests?
2. **Reversibility:** How expensive is it to change this decision later? High-cost or irreversible choices require deeper upfront design and an ADR.
3. **Operational burden:** What does this choice add to debugging, monitoring, backups, CI, and onboarding?
4. **Tier alignment:** Does the solution match the project's actual risk tier (see [02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md))?

### Research Before Reinventing

Before designing a complex UI pattern, subsystem, or workflow from scratch:

- **Research before reinventing.** Survey proven patterns, design systems, and open-source implementations proportionately to risk.
- **Evaluate before adopting.** Check compatibility, security, licensing, accessibility, and maintenance health.
- **Verify before relying.** Confirm that any adopted resource actually builds, runs, and meets requirements inside the target system.

---

## 6. AI-Assisted Engineering and Accountability

AI coding agents and assistants are force multipliers when operated within strict engineering governance.

### Role Separation

- **Human Owner:** Owns product direction, requirements, tier selection, consequential trade-off decisions, final diff review, and release authorization.
- **Architecture & Planning Partner (e.g., ChatGPT):** Assists with problem framing, architectural options, risk identification, and independent design review.
- **Primary Implementation Executor (e.g., Antigravity):** Executes approved scopes, edits code/documentation coherently, runs verification commands, and inspects full diffs before handoff.
- **Additional Reviewer:** Provides independent assessment on high-risk changes (architecture, security, concurrency, data integrity, or complex integrations).

### Standards for AI Delegation and Review

- **Normative:** Substantial implementation prompts MUST specify context, scope, architectural boundaries, constraints, acceptance criteria, required tests, security expectations, destructive-action restrictions, and handoff format (see [Antigravity Implementation Prompt](../templates/antigravity-implementation-prompt.md)).
- **Normative:** Parallelize only independent work with disjoint ownership. Never parallelize conflicting edits over shared state.
- **Normative:** Do not trust agent summaries alone. Inspect the actual diff and actual command output before accepting work.
- **Normative:** Report honestly what was completed, what could not be completed, what alternatives were used, and what remains unverified.
- **Recommended:** Follow the default four-step review cycle for consequential changes:
  1. Primary implementation and self-review.
  2. Independent review where justified by risk.
  3. Consolidated remediation.
  4. Integrated verification.

Alternative tooling (such as VS Code, GitHub workflows, official CLIs, browser tools, or design inspection tools) MAY be used whenever it improves verification or execution quality.

---

## 7. Common Mistakes and Anti-Patterns

- **Cargo-culting complexity:** Adopting microservices, event buses, or heavy abstractions for a single-developer Tier 1 or Tier 2 project without measured need.
- **AI diff blindness:** Approving or merging AI-generated edits based on plausible-sounding summaries without reading the actual diff.
- **Unverified claims:** Treating "should work", static compilation, or local lint as proof of end-to-end runtime correctness.
- **Conflating tools with engineering:** Letting a framework, ORM, or AI tool dictate domain boundaries instead of designing intentionally.
- **Excessive micro-handoffs and polling:** Fragmenting cohesive work into tiny unreviewed hops or burning cycles polling long-running tasks instead of structuring clean batch execution.

---

## 8. Verification and Acceptance Criteria

An engineering decision or change satisfies this module when:

1. Its conceptual, logical, and physical boundaries are clear and documented appropriately for its tier.
2. Any mandatory controls (security, validation, data integrity, honesty of reporting) remain intact regardless of schedule pressure.
3. Trade-offs and consequential choices are backed by inspected code, measurements, or recorded ADRs.
4. AI-assisted contributions have been reviewed via actual diffs and verified against real behavior.

---

## 9. Cross-References

- [02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md) — Tiers, planning requirements, and the four-stage execution model.
- [03 — Learning Objectives](./03-learning-objectives.md) — Competency growth and comprehension of engineering decisions.
- [07 — Architecture Decision Records](./07-architecture-decision-records.md) — Recording consequential architectural rationale.
- [09 — Documentation Standards](./09-documentation-standards.md) — Evidence, provenance, and handoff reporting.
- [23 — Testing Strategy](./23-testing-strategy.md) — Verifying actual behavior and authoritative final state.
- [Antigravity Implementation Prompt](../templates/antigravity-implementation-prompt.md)
- [Independent Review & Handoff Prompt](../templates/independent-review-and-handoff-prompt.md)
