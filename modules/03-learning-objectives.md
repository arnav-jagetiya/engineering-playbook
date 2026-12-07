# 03 — Learning Objectives

---

## 1. Purpose and Scope

This module defines the competency expectations, deliberate learning goals, and decision-comprehension standards for engineers using the Arnav Engineering Playbook.

Software delivery is only half of the lifecycle; the other half is building durable engineering judgment. Every project—especially those built with AI assistance—MUST leave the engineer able to explain, defend, debug, and evolve the system without relying on guesswork.

---

## 2. Core Principles

1. **Comprehension is non-negotiable.** An engineer MUST NOT ship code, configurations, or architectural patterns they cannot explain at the conceptual, logical, and physical levels.
2. **Learn principles, not just syntax.** Tools and frameworks change rapidly; domain boundaries, invariants, security threats, and failure modes transfer across stacks.
3. **Calibrate depth to risk.** Learning objectives scale from clean fundamentals in Tier 1 to system integrity, concurrency, and operational resilience in Tier 3.
4. **Close the feedback loop.** Real incidents, debugging sessions, and review findings MUST feed back into documented lessons so mistakes are not repeated.

---

## 3. Competency Framework Across the Playbook

Engineers applying this playbook SHOULD build demonstrable fluency across six core competency areas:

| Competency Area | Key Questions the Engineer Must Be Able to Answer | Authoritative Modules |
|---|---|---|
| **Architectural Reasoning** | Why are modules partitioned this way? Which boundary owns each invariant? What would break if dependency direction reversed? | [01](./01-engineering-philosophy.md), [05](./05-frontend-architecture.md), [06](./06-backend-architecture.md), [07](./07-architecture-decision-records.md) |
| **Lifecycle & Scope Discipline** | Why is this project Tier 1, 2, or 3? Which risks shaped the milestones, and what was deliberately excluded? | [02](./02-project-lifecycle-standard.md), [04](./04-repository-standard.md) |
| **Product, UX & Accessibility** | How does visual hierarchy serve the user? Why do contrast, focus order, semantic landmarks, and reduced motion behave as designed? | [12](./12-ui-design-system.md)–[17](./17-accessibility-standards.md) |
| **Contracts, Data & Security** | How are external payloads separated from internal models? Where are validation, auth, tenant isolation, and transactions enforced? | [18](./18-api-design-standards.md)–[22](./22-security-guidelines.md) |
| **Performance & Scalability** | Where is the measured bottleneck? What happens under N+1 queries, pool saturation, or multi-replica scaling? | [06](./06-backend-architecture.md), [08](./08-scalability-guidelines.md) |
| **Verification & Operations** | What do our tests actually prove vs. leave unverified? How do we diagnose a failure without leaking secrets? | [09](./09-documentation-standards.md), [10](./10-git-standards.md), [21](./21-exception-handling.md), [23](./23-testing-strategy.md) |

---

## 4. Tier-Aligned Learning Progression

- **Tier 1 Mastery (Foundations):**
  - Formulate clear problem statements, exclusions, and testable acceptance criteria.
  - Structure clean repositories, readable code, deterministic commits, and accurate READMEs.
  - Distinguish essential behavior verification from compilation/lint checks.
- **Tier 2 Mastery (Full-Stack Systems):**
  - Design explicit API contracts, DTO boundaries, validation layers, and relational schemas/migrations.
  - Write ADRs comparing concrete alternatives and trade-offs.
  - Conduct purposeful external design and open-source research without copy-pasting unvetted code.
  - Design accessible UIs with clear state handling (loading, empty, error, stale responses, auth expiry).
- **Tier 3 Mastery (Production Integrity & Operations):**
  - Model security threats, trusted proxy boundaries, and strict multi-tenant isolation.
  - Implement and test concurrency control, idempotency, bounded pagination, and atomic transactions.
  - Distinguish lab benchmarks from field data, synthetic DR drills from production recovery, and CI syntax checks from live execution.

---

## 5. Learning With AI-Assisted Engineering

AI tools can produce working code faster than an engineer can internalize it. To prevent comprehension debt:

1. **Mandatory review comprehension:** Before approving an AI-generated diff, trace data flow across boundaries, verify edge cases, and identify every new dependency or permission change.
2. **Question the non-obvious:** Whenever an agent introduces a lock, caching layer, regex, SQL query, or security header, verify *why* it is needed and *how* it behaves under failure.
3. **Never outsource ownership:** You can delegate drafting and verification execution, but you cannot delegate architectural understanding or release accountability.

---

## 6. Turning Experience Into Reusable Knowledge

During the `RELEASE & LEARN` stage ([02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md)):

1. Separate **documented historical incidents** (what actually happened, backed by commits/logs) from **inferred risks** (potential failure modes identified by analysis) and **actionable recommendations**.
2. Record durable takeaways in the [Engineering Lessons & Anti-Patterns Register](../assets/engineering-lessons-and-anti-patterns-register.md).
3. Update project checklists or ADRs when a lesson reveals a recurring blind spot.

---

## 7. Common Mistakes and Anti-Patterns

- **Prompt-and-pray development:** Accepting generated modules without understanding state ownership, error handling, or database queries.
- **Framework-locked knowledge:** Learning only framework APIs while remaining unable to explain HTTP semantics, transaction isolation, or accessibility fundamentals.
- **Ignoring failure post-mortems:** Fixing an issue (such as a CI artifact leak or focus trap bug) without capturing the underlying engineering rule.

---

## 8. Verification and Acceptance Criteria

Learning objectives are being met when:

1. The project owner can walk through the conceptual, logical, and physical design and explain every major trade-off.
2. Consequential decisions are captured in ADRs rather than remaining implicit in code.
3. Post-milestone lessons are recorded accurately with clear provenance in the lessons register.

---

## 9. Cross-References

- [01 — Engineering Philosophy](./01-engineering-philosophy.md) — Principles and AI accountability.
- [02 — Project Lifecycle Standard](./02-project-lifecycle-standard.md) — `RELEASE & LEARN` stage and tier expectations.
- [07 — Architecture Decision Records](./07-architecture-decision-records.md) — Capturing decision rationale.
- [09 — Documentation Standards](./09-documentation-standards.md) — Separating verified facts from inferences.
- [Engineering Lessons & Anti-Patterns Register](../assets/engineering-lessons-and-anti-patterns-register.md)
