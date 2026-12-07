# 15 — Icons

---

## 1. Purpose and Scope

This module defines standards for semantic iconography, visual consistency, accessible icon usage, and licensing/provenance for icon assets across interfaces and documentation.

---

## 2. Core Principles

1. **Icons clarify; they do not decorate blindly.** Every icon MUST earn its place by accelerating recognition, anchoring navigation, or reinforcing status.
2. **One cohesive visual grammar.** Stroke weight, corner rounding, grid padding, and fill style MUST stay consistent across an entire product surface.
3. **Icons are not universal language.** Pair unfamiliar or critical action icons with visible labels or clear tooltips/accessible names.
4. **Verify licensing and bundle hygiene.** Ship only needed icons from licensed, maintained sources.

---

## 3. Consistency and Sizing Standards

- **Consistent Library & Style:** Adopt a primary icon family (for example, Lucide or another cohesive open-license SVG set) rather than mixing thick filled icons from one source with thin 1px outline icons from another.
- **Standardized Size Scale:** Align icon sizes to predictable UI roles (e.g., `16px` inline/input controls, `20px` standard buttons/navigation, `24px` section/header actions, `32px+` empty-state illustrations).
- **Stroke & Optical Alignment:** Keep stroke width uniform across standard UI sizes (`1.5px` or `2px` consistently) and align icons optically with adjacent baseline text.
- **Semantic Color Pairing:** Drive icon colors through semantic foreground tokens (`text-muted`, `status-danger`, `accent-primary`) rather than hardcoded fills.

---

## 4. Accessibility Requirements

### Normative Rules

1. **Decorative Icons:** When an icon sits beside visible descriptive text (e.g., a trash icon next to the label `"Delete"`), mark the icon hidden from assistive technology (`aria-hidden="true"`, empty `alt`) so screen readers do not announce redundant noise.
2. **Standalone / Icon-Only Controls:** Any interactive control rendered with only an icon (close button, edit action, menu trigger) **MUST** provide a clear accessible name (`aria-label`, visually hidden text, or native button text) AND maintain adequate touch/click target sizing.
3. **Informative Status Icons:** When an icon conveys meaning not repeated in text, supply an accessible label and ensure `≥ 3:1` graphical contrast ([13 — Color System](./13-color-system.md), [17 — Accessibility Standards](./17-accessibility-standards.md)).

---

## 5. Acquisition, Licensing, and Performance

- **Licensing & Attribution:** Verify the icon set's license (MIT, Apache-2.0, ISC, CC-BY, or proprietary terms) and preserve attribution notices where required. Record provenance in [External Resource Discovery & Evaluation Register](../assets/external-resource-discovery-and-evaluation-register.md).
- **Tree-Shaking & Asset Optimization:** Import individual vector icons or sprite subsets rather than bundling an entire multi-thousand-icon font or unoptimized SVG pack into the initial client payload.
- **Custom SVGs:** Optimize custom SVGs (clean `viewBox`, stripped editor metadata, `currentColor` inheritance) before committing them under `assets/`.

---

## 6. Common Mistakes and Anti-Patterns

- **Mixed icon dialects:** Combining three different icon packs with mismatched stroke weights and optical sizes on the same toolbar.
- **Mystery-meat icon-only buttons:** Dense icon bars with no labels, tooltips, or `aria-label` attributes.
- **Screen-reader noise:** Leaving `aria-hidden` off decorative icons next to text, causing `"plus icon Add item"` announcements.
- **Unvetted SVG downloads:** Grabbing random web SVGs without checking commercial license or removing inline `<script>` / bloat attributes.

---

## 7. Verification and Acceptance Criteria

Iconography satisfies this module when:

1. UI icons follow one cohesive style, stroke weight, and standardized size scale.
2. All icon-only interactive controls expose clear accessible names and ≥ 3:1 contrast; decorative icons are hidden from assistive technology.
3. Icon libraries and custom icons have verified licensing and are tree-shaken/optimized cleanly.

---

## 8. Cross-References

- [04 — Repository Standard](./04-repository-standard.md) — Asset provenance and license compliance.
- [12 — UI Design System](./12-ui-design-system.md) — Visual consistency and component composition.
- [13 — Color System](./13-color-system.md) — Contrast and semantic status pairing.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Accessible names and target sizing.
