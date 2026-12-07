# 12 — UI Design System

---

## 1. Purpose and Scope

This module defines standards for product visual identity, design tokens, information architecture, layout systems, reusable UI components, and external UI/design research. It applies to user-facing applications without tying projects to a specific CSS methodology or component library.

---

## 2. Core Principles

1. **Deliberate product identity over visual noise.** Premium design means coherent, purposeful, distinctive, and polished experiences—never gratuitous gradients, 3D effects, or visual clutter.
2. **Tokens before ad-hoc styling.** Express spacing, radii, elevation, typography, color, and motion through semantic design tokens so themes and surfaces remain consistent.
3. **Inspiration is not copying.** External design research informs layout, hierarchy, and interaction patterns; every product MUST adapt those patterns into its own coherent identity.
4. **Compose predictable, state-complete primitives.** Every reusable component MUST account for real content lengths, responsive breakpoints, keyboard access, and non-happy-path UI states.

---

## 3. Product Identity & External Design Research

### Visual Direction Baseline

Every significant user-facing project SHOULD establish a clear design direction during `PLAN` covering:
- **Intended users and domain tone:** Operational dashboard, developer tool, consumer marketplace, or editorial reading surface.
- **Information architecture & navigation:** Primary workflows, route hierarchy, and progressive disclosure of secondary controls.
- **Layout, spacing, and grids:** Consistent spacing scale, container widths, breakpoint rules, and alignment discipline.

### External Design & Component Discovery

Before inventing complex layouts or bespoke UI widgets from scratch:

- **Design Inspiration Research (when proportionate to scope):** Study real production products and design showcases (such as Awwwards, Dribbble, Behance, Mobbin, Godly, Refero, SaaSFrame, Page Flows, Land-book, official design-system documentation, and open-source showcases—without limiting research to this list). Analyze navigation, typography, color contrast, spacing rhythm, dashboards, tables, forms, charts, responsive behavior, interactions, and state feedback.
- **Component & Primitive Discovery:** Evaluate existing headless primitives, component kits, icon sets, and visualization libraries (for example: shadcn/ui, Radix UI, Base UI, React Aria, Mantine, Material UI, Ant Design, HeroUI, Park UI, Aceternity UI, Magic UI, Motion Primitives, React Bits, Origin UI, Tremor, Storybook, Lucide—all illustrative examples, not mandatory dependencies).
- **Evaluation Criteria:** Assess accessibility, responsiveness, customizability, bundle/runtime performance, active maintenance, security, license compatibility, and real product value before adoption. Record choices in [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md).

---

## 4. Design Tokens and Reusable Patterns

### Token Architecture

Structure design tokens in two layers:
1. **Primitive tokens:** Raw palette values, spacing steps, font sizes, border radii, and z-index tiers.
2. **Semantic tokens:** Intent-mapped tokens consumed by components (`surface-primary`, `surface-elevated`, `text-muted`, `border-subtle`, `space-section`, `radius-control`).

### Core Component Surfaces

Design reusable components consistently across:
- **Forms & Inputs:** Clear labels, helper text, inline validation, predictable focus rings, and disabled/pending clarity.
- **Tables & Lists:** Explicit column alignment, numeric alignment, bounded pagination/filtering, responsive overflow or card fallback, and empty/loading states.
- **Dialogs, Drawers & Menus:** Clear title, non-ambiguous primary vs. destructive actions, focus containment, and safe dismissal ([17 — Accessibility Standards](./17-accessibility-standards.md)).
- **Dashboards & Data Visualization:** Purposeful metric hierarchy, readable axes/legends, non-color-only encoding, responsive container sizing, and honest empty/insufficient-data states.
- **Feedback & System States:** Consistent design for loading, empty, error, success, disabled, and offline states ([05 — Frontend Architecture](./05-frontend-architecture.md)).

---

## 5. Common Mistakes and Anti-Patterns

- **Design-by-template:** Shipping generic copy-pasted showcase layouts or landing templates mismatched to the product's actual domain and user workflows.
- **Magic numbers everywhere:** Hardcoding arbitrary pixel margins, font sizes, and shadows per screen instead of using shared tokens.
- **Data-dense components tested only with ideal mock strings:** Tables and cards that break when names wrap, numbers grow long, or lists return zero items.
- **Decorative complexity:** Adding glassmorphism, heavy blurs, or animations that reduce legibility and hurt contrast or frame rate.

---

## 6. Verification and Acceptance Criteria

A UI design system satisfies this module when:

1. Visual direction, navigation structure, and token scales are defined before broad UI implementation.
2. Core primitives (forms, tables, dialogs, feedback states, charts where used) follow shared tokens and handle empty/loading/error/responsive states cleanly.
3. Adopted external UI libraries or inspirations have verified licensing, accessibility, and integration status rather than raw template cloning.

---

## 7. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — State ownership and component composition.
- [13 — Color System](./13-color-system.md) — Semantic color palettes, themes, and contrast.
- [14 — Typography](./14-typography.md) — Hierarchy, scales, and font loading.
- [15 — Icons](./15-icons.md) — Iconography and licensing.
- [16 — Animations](./16-animations.md) — Motion ranges, reduced motion, and 3D/WebGL guardrails.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Keyboard, focus, and semantic requirements.
- [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md)
