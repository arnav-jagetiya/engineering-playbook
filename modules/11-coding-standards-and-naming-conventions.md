# 11 — Coding Standards & Naming Conventions

---

## 1. Purpose and Scope

This module defines technology-agnostic coding discipline, structural clarity, naming conventions, modularity rules, and maintenance hygiene so codebases stay readable, predictable, and safe to evolve regardless of programming language.

---

## 2. Core Principles

1. **Optimize for the reader, not the writer.** Code is read far more often than it is written; favor clarity over brevity tricks.
2. **Make invalid states and intentions hard to miss.** Descriptive names, explicit types/contracts, and narrow functions expose bugs early.
3. **One authoritative implementation per rule.** Eliminate duplicate business logic while avoiding premature abstraction for incidental similarity.
4. **Keep changes local and respectful.** Preserve unrelated existing comments, docstrings, and working behaviors unless the task requires updating them.

---

## 3. Naming Conventions

### General Naming Rules

- **Normative:** Names MUST accurately communicate domain role, unit, or effect—never use misleading names (`getUser` that mutates state, `temp`, `data2`, `handleStuff`).
- **Normative:** Use domain vocabulary consistently across modules, database columns, DTOs, UI labels, and tests (e.g., do not alternate randomly between `organization`, `tenant`, `workspace`, and `company` for the same concept).
- **Recommended:** Adapt casing to the host language's idiomatic convention while keeping semantic rules universal:
  - **Repositories, Directories & Docs:** `kebab-case` (e.g., `engineering-playbook`, `04-repository-standard.md`) unless ecosystem standards require otherwise.
  - **Booleans & Predicates:** Prefix with `is`, `has`, `can`, `should`, or positive condition names; avoid double negatives (`isNotDisabled`).
  - **Functions & Methods:** Verb-noun phrases describing behavior (`calculateLedgerBalance`, `validateCreateOrderInput`).
  - **Constants & Config Keys:** Explicit domain-scoped names including units where relevant (`REQUEST_TIMEOUT_MS`, `MAX_PAGE_SIZE`).

### Rebranding & Rename Inventories

When renaming a product, domain concept, API field, or package identifier:
- **Normative:** Build a complete inventory of every affected surface (source code, tests, DTOs, migrations, environment variables, CI workflows, Docker/proxy configs, docs, and URLs) and preserve backward-compatibility aliases or migration notes where external callers depend on old names.

---

## 4. Modularity, Structure, and Control Flow

### Recommended Code Craft Rules

- **Small, Single-Purpose Units:** Keep functions and classes focused on one coherent responsibility with shallow nesting. Use early returns / guard clauses to eliminate deep `if/else` pyramids.
- **Extract Shared Helpers Over Copy-Paste:** When two code blocks implement the same business rule or validation flow, extract one parameterized helper rather than maintaining diverging copies.
- **Uniform Variant Handling:** Prefer lookup tables, maps, or polymorphic dispatch over sprawling `if / else if / switch` chains handling identical patterns for different enum values or formats.
- **Reuse Existing Primitives:** Check the codebase's existing helpers, error types, validators, and UI primitives before introducing parallel implementations.
- **Comments & Docstrings:**
  - Document public contracts and non-obvious invariants concisely.
  - Comments should explain **why** (constraints, ordering subtleties, concurrency assumptions, spec edge cases), not narrate **what** the next line obviously does.
  - **Normative:** Preserve unrelated existing comments and docstrings when editing surrounding code.

---

## 5. Type Safety and Static Hygiene

- Treat compiler warnings, static analyzer findings, and linter errors as real defects to resolve cleanly rather than suppressing them globally.
- In statically or gradually typed languages (such as TypeScript, Java, Go, Python type hints):
  - Avoid escape hatches (`any`, unchecked casts, raw `Object`/`dict` bags across internal domain boundaries).
  - Validate untrusted data at module/network boundaries before converting into typed internal structures ([19 — DTO Conventions](./19-dto-conventions.md), [20 — Validation Strategy](./20-validation-strategy.md)).

---

## 6. Common Mistakes and Anti-Patterns

- **Premature abstraction:** Building generic multi-layered factories or base classes for a single concrete use case.
- **Copy-paste drift:** Fixing a bug in one duplicated block while leaving an identical copy broken elsewhere.
- **Mystery-meat naming & boolean traps:** Functions like `process(data, true, false)` where callers must open the implementation to understand behavior.
- **Partial renames:** Renaming a symbol or service in source files while leaving broken strings in tests, environment templates, or CI scripts.
- **Dead code accumulation:** Leaving commented-out blocks, unused imports, or orphaned feature flags after refactoring.

---

## 7. Verification and Acceptance Criteria

Code meets this standard when:

1. Identifiers match consistent domain terminology and idiomatic casing.
2. Functions are cohesive with shallow nesting, no duplicated business rules, and clean boundary types.
3. Static checks (lint, typecheck, compiler warnings) pass without unjustified suppressions.
4. Any rename or refactor has been verified across all dependent references via search and full diff inspection.

---

## 8. Cross-References

- [04 — Repository Standard](./04-repository-standard.md) — File/folder organization and rebranding inventories.
- [05 — Frontend Architecture](./05-frontend-architecture.md) — TypeScript boundary discipline and component composition.
- [06 — Backend Architecture](./06-backend-architecture.md) — Domain modeling and dependency direction.
- [19 — DTO Conventions](./19-dto-conventions.md) — Typed external/internal boundaries.
- [20 — Validation Strategy](./20-validation-strategy.md) — Boundary validation.
