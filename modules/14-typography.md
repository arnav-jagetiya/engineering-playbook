# 14 — Typography

---

## 1. Purpose and Scope

This module establishes standards for typographic hierarchy, readability, modular type scales, responsive sizing, font licensing/provenance, and font-loading performance.

---

## 2. Core Principles

1. **Typography carries most of the interface.** Clear hierarchy, spacing, and alignment often solve usability issues faster than extra borders, cards, or color fills.
2. **Readability outranks novelty.** Display character belongs in deliberate headings or brand accents—never at the expense of body copy legibility or dense UI scanning.
3. **Structure scales systematically.** Define a limited, intentional scale of sizes, weights, and line heights rather than inventing arbitrary font sizes per view.
4. **Verify font licensing and delivery.** Fonts are external assets subject to copyright, commercial-use terms, and rendering performance impacts.

---

## 3. Hierarchy, Type Scale, and Readability

### Recommended Scale Roles

Define semantic typography roles covering:
- **Display / Hero:** High-impact landing or primary page anchors (used sparingly).
- **Headings (`H1`–`H4`):** Clear size and weight progression reflecting genuine document/screen outline.
- **Body (`default`, `small`):** Primary readable prose and descriptions.
- **UI Label / Caption:** Compact form labels, table headers, badges, and metadata.
- **Monospace / Code:** Logs, IDs, commit hashes, API snippets, and configuration values.

### Readability Guidelines

- **Line Height:** Pair tight line height (`~1.1–1.25`) with large headings and comfortable line height (`~1.45–1.65`) with body text.
- **Measure (Line Length):** Keep long-form prose constrained (`~55–75` characters per line) rather than stretching body paragraphs edge-to-edge on ultrawide displays.
- **Tabular Numerals:** Use tabular figures (`font-variant-numeric: tabular-nums`) in tables, metrics, timers, prices, and financial/inventory columns so numbers align vertically and do not jitter during live updates.
- **Minimum Comfortable Body Size:** Keep default body text legible (typically `16px` / `1rem` baseline for prose, avoiding sub-`12px` text for primary content).

---

## 4. Responsive Typography

- Scale headings smoothly across viewport widths (e.g., fluid scaling or breakpoint steps) while keeping body text steady and comfortable across mobile and desktop.
- Test headings and button labels under realistic dynamic content, localized strings, and browser zoom up to 200% without clipping or overlap ([17 — Accessibility Standards](./17-accessibility-standards.md)).

---

## 5. Font Acquisition, Licensing, and Performance

- **Normative:** Acquire fonts only from verified, permitted sources (such as self-hosted open-license packages or authorized CDN/vendor distributions), verify commercial-use rights, and record font source/license in [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md).
- **Recommended Performance Practices:**
  - Limit active font families (commonly 1–2 families plus monospace when needed) and subset unused character ranges/weights.
  - Configure font fallback metrics and swap behavior (`font-display: swap` or equivalent) to avoid invisible text flashes (FOIT) and minimize Cumulative Layout Shift (CLS).

---

## 6. Common Mistakes and Anti-Patterns

- **Typography sprawl:** Mixing 12 distinct font sizes and 5 font weights across similar cards with no semantic role system.
- **Full-width prose:** Letting documentation or descriptions span 140+ characters across wide screens.
- **Proportional digits in numeric tables:** Causing columns of metrics or currency values to misalign raggedly.
- **Unlicensed or unvetted font files:** Dropping commercial or proprietary font binaries into a public repository without permission.
- **Blocking render with unoptimized font weights:** Loading 8 weights per family when the UI uses Regular, Medium, and Semibold.

---

## 7. Verification and Acceptance Criteria

Typography meets this standard when:

1. Every screen uses consistent semantic type roles with clear visual hierarchy.
2. Numeric tables and dashboards use tabular alignment where values are compared vertically.
3. Layouts remain legible without overlap or horizontal overflow at 200% text zoom and across mobile/desktop viewports.
4. Any external font family has documented license compatibility and optimized loading fallbacks.

---

## 8. Cross-References

- [04 — Repository Standard](./04-repository-standard.md) — External asset acquisition and license tracking.
- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — CLS and payload budgets.
- [12 — UI Design System](./12-ui-design-system.md) — Design tokens and layout rhythm.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Zoom, heading semantics, and legibility.
