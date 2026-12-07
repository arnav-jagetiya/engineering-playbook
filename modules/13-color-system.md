# 13 — Color System

---

## 1. Purpose and Scope

This module defines standards for semantic color architecture, light and dark theme support, contrast compliance, and color consistency across user-facing products.

---

## 2. Core Principles

1. **Assign color by semantic role, not raw hex values.** Components should reference intent (`text-primary`, `bg-surface`, `status-danger`) rather than literal colors (`#ef4444`).
2. **Restraint creates hierarchy.** A small, disciplined palette with clear surface elevation makes primary actions and status signals unmistakable.
3. **Never rely on color alone.** Status, validation errors, chart series, and active states MUST pair color with text, icons, patterns, or structural cues ([17 — Accessibility Standards](./17-accessibility-standards.md)).
4. **Contrast is a correctness requirement.** Unreadable low-contrast text or invisible focus outlines are functional defects.

---

## 3. Semantic Color Architecture

Define a minimal, complete set of semantic token groups:

| Role Group | Purpose | Typical Tokens |
|---|---|---|
| **Surfaces & Elevation** | Page canvas, cards, raised overlays, inset wells | `surface-canvas`, `surface-card`, `surface-elevated`, `surface-muted` |
| **Text & Foreground** | Primary copy, secondary labels, muted hints, inverse text on brand fills | `text-primary`, `text-secondary`, `text-muted`, `text-on-accent` |
| **Borders & Dividers** | Subtle hairlines, interactive input borders, focus rings | `border-subtle`, `border-default`, `border-strong`, `ring-focus` |
| **Brand / Accent** | Primary CTAs, active navigation, key interactive highlights | `accent-primary`, `accent-hover`, `accent-subtle` |
| **Semantic Status** | Success, warning, danger/destructive, informational states | `status-success`, `status-warning`, `status-danger`, `status-info` (with foreground/surface pairs) |
| **Data Visualization** | Distinguishable chart/series colors tested for color-vision deficiency | `chart-1` ... `chart-N` |

---

## 4. Theme Support (Light / Dark Modes)

Where both light and dark themes are supported:

- **Recommended:** Remap **semantic tokens** per theme (`[data-theme="dark"]` or equivalent) rather than scattering conditional dark-mode overrides across individual components.
- **Normative:** Verify contrast ratios independently in **every supported theme**—a subtle muted gray or brand accent that passes on white may fail on dark slate, and vice versa.
- **Recommended:** Respect user system preference (`prefers-color-scheme`) as initial default while allowing explicit user override when theme switching is offered.
- **Normative:** Keep elevation clear in dark themes via subtle surface luminance steps and crisp borders rather than relying solely on dark drop shadows that vanish against dark backgrounds.

---

## 5. Contrast and Readability Requirements

- **Normative:** Meet WCAG AA minimum contrast ratios as baseline across all supported themes:
  - Normal body/UI text: **≥ 4.5:1**
  - Large text (≥ 18pt regular or ≥ 14pt bold) and essential UI component boundaries / focus indicators / meaningful icons: **≥ 3:1**
- **Recommended:** Target higher contrast (`≥ 7:1` where practical) for dense long-form reading or critical operational dashboards.
- Check disabled states deliberately: disabled controls may have lower contrast when intentionally inactive, provided active controls and placeholder/label text remain legible.

---

## 6. Common Mistakes and Anti-Patterns

- **Hardcoded hex proliferation:** Sprinkling raw color values across components, making dark mode or rebranding brittle.
- **Color-only status badges:** Using red/green dots without text labels or icons, failing color-blind and screen-reader users.
- **Low-contrast "minimalist" gray text:** Using light gray labels or placeholder-only hints that fail 4.5:1 contrast.
- **Unpaired status backgrounds:** Changing a background tint without verifying paired foreground text contrast.

---

## 7. Verification and Acceptance Criteria

Color implementation satisfies this module when:

1. Components consume semantic color tokens rather than ad-hoc raw colors.
2. Text, controls, icons, and focus indicators pass minimum contrast ratios in every supported theme.
3. Errors, statuses, and chart series remain distinguishable without relying solely on color perception.

---

## 8. Cross-References

- [12 — UI Design System](./12-ui-design-system.md) — Token layers and visual identity.
- [15 — Icons](./15-icons.md) — Icon contrast and semantic color pairing.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Contrast, focus visibility, and non-color indicators.
