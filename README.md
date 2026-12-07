# Engineering Playbook

> A technology-agnostic engineering handbook for designing, building, and maintaining high-quality software systems.
>
> **Motto:** Design intentionally. Build confidently. Improve continuously.

---

## Overview

The Engineering Playbook defines a reusable set of engineering principles, architectural standards, development workflows, and quality practices that can be applied across projects regardless of language, framework, or technology stack.

Rather than documenting how to use a specific technology, this playbook defines **how engineering decisions should be made**.

---

## Objectives

- Establish consistent engineering practices.
- Design intentionally before implementing.
- Build maintainable and scalable software.
- Improve engineering quality through reusable standards.
- Separate engineering principles from technology-specific implementation.

---

## Core Framework

- **Three Architectural Levels:** Conceptual (responsibilities & interactions), Logical (modules, layers & boundaries), and Physical (repository, runtime & deployment).
- **Three Project Tiers:** Tier 1 (Lightweight), Tier 2 (Portfolio-Grade), and Tier 3 (Enterprise-Grade), selected by actual risk.
- **Four-Stage Execution Model:** `PLAN → BUILD → VERIFY → RELEASE & LEARN`.
- **External Resource Discipline:** Research before reinventing. Evaluate before adopting. Verify before relying.

---

## Structure & Navigation

The playbook contains **23 modules** organized across engineering philosophy, lifecycle, architecture, design, API/backend boundaries, security, and verification:

| # | Module | Focus |
|---|---|---|
| 01 | [Engineering Philosophy](./modules/01-engineering-philosophy.md) | Principles, three-level architecture, trade-offs, evidence, and AI accountability |
| 02 | [Project Lifecycle Standard](./modules/02-project-lifecycle-standard.md) | Planning baseline, three tiers, four-stage execution model, and research depth |
| 03 | [Learning Objectives](./modules/03-learning-objectives.md) | Competency progression, decision comprehension, and capturing lessons |
| 04 | [Repository Standard](./modules/04-repository-standard.md) | Four repository domains, hygiene, external resource acquisition, and integration |
| 05 | [Frontend Architecture](./modules/05-frontend-architecture.md) | Feature structure, server vs. UI state, API clients, UI states, and TypeScript safety |
| 06 | [Backend Architecture](./modules/06-backend-architecture.md) | Modular monoliths, domain boundaries, transactions, concurrency, and query hygiene |
| 07 | [Architecture Decision Records](./modules/07-architecture-decision-records.md) | ADR lifecycle, required sections, alternatives, consequences, and revisit triggers |
| 08 | [Scalability Guidelines](./modules/08-scalability-guidelines.md) | Contextual performance budgets, measurement reporting, bottlenecks, and multi-replica limits |
| 09 | [Documentation Standards](./modules/09-documentation-standards.md) | READMEs, changelogs, diagrams, handoffs, verification honesty, and provenance |
| 10 | [Git Standards](./modules/10-git-standards.md) | Branching, commits, staging, full diff review, history backups, and push verification |
| 11 | [Coding Standards & Naming Conventions](./modules/11-coding-standards-and-naming-conventions.md) | Readability, consistent naming, modularity, type hygiene, and rename inventories |
| 12 | [UI Design System](./modules/12-ui-design-system.md) | Product identity, design tokens, external design research, and reusable UI patterns |
| 13 | [Color System](./modules/13-color-system.md) | Semantic color roles, light/dark themes, contrast, and non-color indicators |
| 14 | [Typography](./modules/14-typography.md) | Type hierarchy, scale, tabular numerals, responsive sizing, and font licensing |
| 15 | [Icons](./modules/15-icons.md) | Semantic iconography, visual consistency, accessibility, and icon licensing |
| 16 | [Animations](./modules/16-animations.md) | Microinteractions, contextual timing ranges, reduced motion, and 3D/WebGL guardrails |
| 17 | [Accessibility Standards](./modules/17-accessibility-standards.md) | Semantics, keyboard navigation, modal/menu focus lifecycle, and a11y testing |
| 18 | [API Design Standards](./modules/18-api-design-standards.md) | Contracts, versioning, bounded pagination, deterministic ordering, and idempotency |
| 19 | [DTO Conventions](./modules/19-dto-conventions.md) | External vs. internal boundaries, input allowlisting, and safe serialization |
| 20 | [Validation Strategy](./modules/20-validation-strategy.md) | Layered validation, authoritative boundaries, upload checks, and error reporting |
| 21 | [Exception Handling](./modules/21-exception-handling.md) | Error taxonomy, boundary translation, safe responses, sanitized logs, and correlation |
| 22 | [Security Guidelines](./modules/22-security-guidelines.md) | AuthN/AuthZ, tenant isolation, trusted proxies, secrets, rate limits, and DR realism |
| 23 | [Testing Strategy](./modules/23-testing-strategy.md) | Tiered test depth, concurrency state checks, and mandatory verification reporting |

---

## Companion Templates & Registers

Reusable templates, agent prompts, checklists, and registers:

- **Templates (`templates/`):**
  - [Project Initialization & Requirements Template](./templates/project-initialization-and-requirements-template.md)
  - [Architecture & ADR Template](./templates/architecture-and-adr-template.md)
  - [Antigravity Implementation Prompt](./templates/antigravity-implementation-prompt.md)
  - [Independent Review & Handoff Prompt](./templates/independent-review-and-handoff-prompt.md)
  - [Testing & Release Checklist](./templates/testing-and-release-checklist.md)
- **Registers (`assets/`):**
  - [External Resource Discovery & Evaluation Register](./assets/external-resource-discovery-and-evaluation-register.md)
  - [Engineering Lessons & Anti-Patterns Register](./assets/engineering-lessons-and-anti-patterns-register.md)

---

## Version

Current Version: **v1.1.0** (see [CHANGELOG.md](./CHANGELOG.md) and [VERSION](./VERSION))

---

## License

MIT License — see [LICENSE](./LICENSE).
