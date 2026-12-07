# Architecture & ADR Template

> Companion template for [07 — Architecture Decision Records](../modules/07-architecture-decision-records.md), [05 — Frontend Architecture](../modules/05-frontend-architecture.md), and [06 — Backend Architecture](../modules/06-backend-architecture.md).

---

## Part 1 — System Architecture Overview (Three-Level Model)

### 1.1 Conceptual Architecture

- **Core Capabilities:** `<List primary domain responsibilities and invariant owners>`
- **Primary Workflows:** `<Describe key synchronous and asynchronous interactions>`
- **Authoritative Boundaries:** `<Where validation, authorization, tenant isolation, and invariants are enforced>`

### 1.2 Logical Architecture

- **Frontend Boundaries (if applicable):** `<Feature modules, shared UI primitives, centralized API client, server vs. UI state split>`
- **Backend Boundaries (if applicable):** `<Transport/DTO layer → Application/Use-case layer → Domain invariants → Persistence/Integration adapters>`
- **Shared Infrastructure vs. Feature Integrations:** `<How cross-cutting plumbing stays separated from feature-specific third-party adapters>`
- **Data & Contract Summary:** `<Key entities, append-only ledgers if any, bounded pagination/ordering, idempotency keys>`

### 1.3 Physical Architecture

- **Repository Layout:** `<Alignment with the 4 domains: Governance, Core Source, Assets/Templates, Verification/Ops>`
- **Runtime Topology:** `<Modular monolith / workers / reverse proxy / DB / multi-replica coordination notes>`
- **Deployment & Environment Differences:** `<Local dev vs. demo/portfolio vs. beta/production>`

---

## Part 2 — Architecture Decision Record (`ADR-XXXX`)

- **ADR ID:** `ADR-XXXX`
- **Title:** `<Short imperative decision title>`
- **Date:** `<YYYY-MM-DD>`
- **Status:** `<Proposed | Accepted | Rejected | Deprecated | Superseded by ADR-YYYY>`
- **Project Tier:** `<Tier 1 | Tier 2 | Tier 3>`
- **Decision Owner(s):** `<Name(s)>`
- **Reviewers:** `<Name(s)>`

### 1. Context

`<Describe the problem, functional/non-functional drivers, constraints, and current system context.>`

### 2. Decision

`<State clearly what is being adopted or changed across conceptual, logical, and physical boundaries.>`

### 3. Alternatives Considered

| Option | Summary | Pros | Cons / Why Not Chosen |
|---|---|---|---|
| **Option A (Chosen)** | `<Description>` | `<Strengths>` | `<Trade-offs accepted>` |
| **Option B** | `<Simpler baseline or alternative>` | `<Strengths>` | `<Reason rejected>` |
| **Option C** | `<Additional alternative>` | `<Strengths>` | `<Reason rejected>` |

### 4. Consequences & Trade-Offs

- **Positive Outcomes:** `<What improves>`
- **Negative Trade-Offs / Costs:** `<Complexity, lock-in, operational overhead, limitations accepted>`
- **Security, Integrity & Scale Impact:** `<How invariants, tenant isolation, concurrency, or multi-replica behavior are affected>`

### 5. Evidence & Provenance

- `<Benchmarks, query plans, prototype checks, or External Resource Register references supporting this choice>`

### 6. Revisit Triggers

- `<Concrete threshold or change (e.g., replica count > 1, dataset size, regulatory requirement) that requires superseding this ADR>`
