# 05 — Frontend Architecture

---

## 1. Purpose and Scope

This module defines the technology-agnostic architectural standards for building maintainable, accessible, resilient, and performant user interfaces. It governs how frontend codebases organize features, manage state, integrate APIs, handle failure states, and protect security boundaries without prescribing a specific UI framework.

---

## 2. Three-Level Architectural View

- **Conceptual:** User journeys, screen responsibilities, interactive flows, and state transitions (loading, empty, error, success, disabled, offline).
- **Logical:** Feature modules, shared UI primitives, centralized API client, typed contract boundaries, state ownership, and route/navigation structure.
- **Physical:** Client bundle splitting, lazy-loaded routes/heavy modules, static assets, environment injection, and browser runtime boundaries.

---

## 3. Feature-Oriented Structure and Composition

### Recommended Organization

Organize application code by **domain/feature** rather than grouping the entire codebase solely into global `components/`, `hooks/`, and `utils/` buckets:

- **Feature Modules:** Co-locate feature-specific views, feature components, feature state/queries, validation schemas, and feature tests behind an explicit public boundary.
- **Shared UI Primitives:** Place reusable, domain-agnostic components (buttons, dialogs, inputs, tables, layout primitives) in a shared design-system layer ([12 — UI Design System](./12-ui-design-system.md)).
- **Centralized Infrastructure:** Keep the HTTP/API client, auth session coordinator, telemetry, and error-normalization utilities in one shared layer.
- **Composition over Prop Drilling:** Prefer explicit component composition, slots/children, and narrow props over deep boolean flag matrices or multi-hop prop forwarding.

### Component Library & Ecosystem Discovery

Before building complex interactive widgets (accessible comboboxes, modals, data tables, date pickers, charts) from scratch, survey proven primitive/UI libraries (such as headless accessible primitives, token-driven component kits, or chart libraries) and evaluate accessibility, keyboard semantics, bundle weight, maintenance, and license compatibility before integrating (see [04 — Repository Standard](./04-repository-standard.md)).

---

## 4. State Ownership and Data Fetching

### Normative Requirements

1. **MUST separate server state from transient UI state:** Cached remote data (queries, pagination cursors, mutation lifecycle) MUST NOT be duplicated into manual global client stores without a clear synchronization reason. Keep local UI state (modal open/closed, active tab, draft form inputs, sort toggle) close to the owning component or feature.
2. **MUST centralize API communication:** Route remote calls through a single typed API client layer rather than scattering raw fetch calls, base URLs, auth headers, and error parsing across UI components.
3. **MUST handle request cancellation and stale responses:** Abort superseded requests (e.g., rapid search typing, route changes, unmounted views) or ignore out-of-order responses so slower older responses cannot overwrite newer UI state.
4. **MUST handle authentication expiry gracefully:** Centralize 401/session-expiry handling (token refresh if supported, safe state cleanup, and redirect or re-auth prompt with return path) without trapping the user in silent failure loops.
5. **MUST NOT expose secrets in frontend bundles:** Anything shipped to the browser is public. API keys with privileged scopes, signing secrets, internal credentials, and private endpoints MUST remain on the server.

### Typed Contracts & Type Safety

When using TypeScript or another typed frontend language:

- **Normative:** Validate external inputs (API payloads, URL params, `localStorage`, `postMessage`, third-party widgets) at the boundary rather than blindly trusting runtime shapes.
- **Recommended:** Discourage unnecessary `any`, blind `as` type assertions, and unvalidated external data casts. Derive UI view models cleanly from DTO boundaries ([19 — DTO Conventions](./19-dto-conventions.md)).

---

## 5. UI State Matrix, Forms, and Interaction Reliability

Every data-driven view and interactive action SHOULD explicitly design for all relevant states rather than only the happy path:

| State | Required UX Behavior |
|---|---|
| **Loading** | Non-jarring skeleton/spinner that preserves layout stability (avoid CLS) |
| **Empty** | Clear explanation of why nothing is shown plus a constructive next action |
| **Error** | User-safe message, recovery/retry action, and preserved user input where possible |
| **Success** | Clear confirmation without stealing focus unpredictably or hiding next steps |
| **Disabled / Pending** | Prevent duplicate submissions during in-flight mutations; communicate why disabled |
| **Offline / Degraded** | Detect network failure cleanly and avoid silent data loss on draft forms |

### Forms, Modals, and Menus

- **Accessible Forms & Validation:** Associate labels, descriptions, and field-level error messages programmatically (`aria-describedby`, `aria-invalid`); show clear summaries for submission failures; keep submit disabled/idempotent only with accessible status feedback ([17 — Accessibility Standards](./17-accessibility-standards.md), [20 — Validation Strategy](./20-validation-strategy.md)).
- **Modal Lifecycle & Focus:** Trap/contain focus cleanly while open, restore focus to the triggering element on close, support `Escape` dismissal when safe, and prevent background scroll/interaction leakage.
- **Menu Semantics:** Use genuine semantic menu/listbox/navigation patterns with arrow-key/Escape keyboard handling—never unsemantic clickable `<div>` stacks.

---

## 6. Responsive Layout and Performance Discipline

- **Mobile-First / Constraint-Aware Layouts:** Test layouts across narrow mobile viewports, tablets, and wide desktops without horizontal overflow or clipped actions.
- **Code Splitting & Heavy Dependencies:** Lazy-load secondary routes, heavy editors, charts, and optional 3D/WebGL canvases so initial route payloads stay lean.
- **Render Discipline:** Avoid unnecessary re-renders in large lists/tables (virtualization or bounded pagination), avoid layout thrashing, and clean up timers, subscriptions, observers, and GPU/WebGL resources on unmount.
- Contextual frontend performance starting targets (LCP, INP, CLS, initial JS/CSS budgets) are defined in [08 — Scalability Guidelines](./08-scalability-guidelines.md).

---

## 7. Common Mistakes and Anti-Patterns

- **Race-condition state corruption:** Typing "abc" in a search box and letting the slow response for "a" overwrite the faster response for "abc".
- **Mirroring server records in global client state:** Manually copying fetched arrays into global stores and fighting stale cache bugs everywhere.
- **Raw `fetch` + `any` sprawl:** Duplicating headers, error handling, and unvalidated JSON casts across dozens of components.
- **Secret leakage via public env vars:** Placing private backend keys in client-exposed build variables (e.g., `VITE_*`, `NEXT_PUBLIC_*`).
- **Happy-path-only components:** Omitting empty, loading, error, disabled, or auth-expired states until QA or users encounter broken blank screens.

---

## 8. Verification and Acceptance Criteria

Frontend architecture satisfies this standard when:

1. Features are cleanly bounded with a centralized, typed API client and explicit server vs. UI state separation.
2. External API responses and URL/storage inputs are validated at boundaries without unsafe type bypasses.
3. Every primary view handles loading, empty, error, success, disabled, and auth-expiry states cleanly.
4. Request cancellation/stale-response protection is verified for concurrent or rapid queries.
5. Client build output contains zero private secrets and passes component, integration, accessibility, and critical E2E checks ([23 — Testing Strategy](./23-testing-strategy.md)).

---

## 9. Cross-References

- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — Frontend performance budgets and measurement.
- [12 — UI Design System](./12-ui-design-system.md)–[17 — Accessibility Standards](./17-accessibility-standards.md) — Visual system, motion, and accessibility rules.
- [18 — API Design Standards](./18-api-design-standards.md) & [19 — DTO Conventions](./19-dto-conventions.md) — Contract boundaries.
- [20 — Validation Strategy](./20-validation-strategy.md) — Client vs. authoritative server validation.
- [23 — Testing Strategy](./23-testing-strategy.md) — Component, integration, and E2E testing.
