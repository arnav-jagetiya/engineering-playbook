# 17 — Accessibility Standards

---

## 1. Purpose and Scope

This module defines mandatory and recommended accessibility (a11y) standards for semantic structure, keyboard navigation, focus management, assistive technologies, visual contrast, and verification across all user-facing software.

---

## 2. Core Principles

1. **Accessibility is a baseline engineering requirement, not an optional polish pass.** Inaccessible workflows exclude real users and break keyboard/assistive interaction.
2. **Native semantics first.** Use genuine HTML landmarks, buttons, links, tables, and form controls before reaching for custom `ARIA` attributes.
3. **Every pointer workflow MUST work by keyboard alone.** Navigation, dialogs, menus, filters, forms, and charts MUST be operable without a mouse.
4. **Automated scanners catch only part of the problem.** Real verification combines automated checks with keyboard walkthroughs and screen-reader testing.

---

## 3. Semantics, Structure, and Assistive Technology

### Normative Requirements

1. **Landmarks & Heading Hierarchy:** Structure pages with semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`) and a logical heading hierarchy (`<h1>`–`<h6>`) without skipping levels arbitrarily for visual styling.
2. **Interactive Semantics:** Use `<button>` for actions and `<a href>` for navigation. Never build primary buttons or menu items out of bare `<div>` or `<span>` elements lacking roles, `tabindex`, and keyboard handlers.
3. **Form Labels & Error Association:** Every form input MUST have a programmatically associated `<label>` (not placeholder-only labeling). Validation errors MUST link to inputs (`aria-invalid`, `aria-describedby`) and announce clearly ([20 — Validation Strategy](./20-validation-strategy.md)).
4. **Live Status Announcements:** Async toast notifications, loading completion, and form submission summaries SHOULD use polite/assertive ARIA live regions (`role="status"`, `aria-live="polite"`) appropriately without spamming screen readers.
5. **Non-Text Alternatives:** Meaningful images require accurate `alt` text; decorative images/icons MUST be hidden (`alt=""`, `aria-hidden="true"`).

---

## 4. Keyboard Navigation, Focus, Modals, and Menus

### Normative Requirements

1. **Visible Focus Indicators:** Never remove `:focus` / `:focus-visible` outlines (`outline: none`) without replacing them with an equally clear high-contrast (`≥ 3:1`) focus indicator.
2. **Logical Tab Order:** Interactive elements MUST follow reading/visual order without positive `tabindex` hacks.
3. **Modal & Drawer Lifecycle:**
   - Move focus intentionally into the opened dialog (e.g., dialog container or primary heading/close/first input).
   - **Trap/contain focus** within the modal while open so Tab does not leak behind the backdrop.
   - Support **`Escape`** dismissal where safe.
   - **Restore focus** cleanly to the exact triggering element when the modal closes (and prevent stale focus loss if the trigger unmounted).
4. **Menu, Dropdown & Listbox Semantics:**
   - Implement genuine semantic patterns (`role="menu"`/`menuitem` for command menus, `listbox`/`option` or native `<select>` for selections, `<nav>` links for navigation) rather than mixing patterns incorrectly.
   - Support arrow-key navigation, `Home`/`End`, `Enter`/`Space` activation, and `Escape` dismissal with focus returning to the trigger.
5. **Target Sizing & Zoom:** Maintain comfortable interactive target sizes and verify full usability at 200% zoom without clipped text or overlapping controls.

---

## 5. Contrast, Color, and Motion

- Enforce WCAG AA contrast (`≥ 4.5:1` normal text, `≥ 3:1` large text and UI boundaries/focus rings) across all supported themes ([13 — Color System](./13-color-system.md)).
- Never convey meaning by color alone.
- Honor `prefers-reduced-motion: reduce` ([16 — Animations](./16-animations.md)).

---

## 6. Accessibility Testing Strategy

Verify accessibility in layers ([23 — Testing Strategy](./23-testing-strategy.md)):

1. **Static & Component Checks:** Lint rules, semantic DOM assertions, accessible role/label queries in component tests.
2. **Automated Browser Audits:** Run accessibility audits (e.g., axe-core in Playwright/CI) across key views and modal/error states.
3. **Manual Keyboard Walkthrough:** Complete primary create/read/update/delete, modal open/close, menu selection, and validation error flows using only `Tab`, `Shift+Tab`, `Enter`, `Space`, `Arrow` keys, and `Escape`.
4. **Screen-Reader & Zoom Smoke Check:** Verify critical flows on Tier 2/3 applications with a screen reader and 200% browser zoom.

---

## 7. Common Mistakes and Anti-Patterns

- **Clickable `<div>` soup:** Using `div onClick` for buttons, cards, and dropdown options with zero keyboard support.
- **Broken modal focus lifecycle:** Opening a modal while keyboard focus stays stranded behind the overlay, or failing to restore focus on close.
- **Misused ARIA roles:** Putting `role="menu"` on plain navigation link lists or using `aria-label` that contradicts visible button text.
- **Placeholder-only inputs:** Hiding field labels once the user begins typing.
- **Relying solely on automated a11y scores:** Claiming "100% accessible" when keyboard traps or confusing focus order exist.

---

## 8. Verification and Acceptance Criteria

Accessibility standards are satisfied when:

1. Automated accessibility checks pass across primary routes and interactive states without unresolved violations.
2. Full keyboard-only walkthroughs succeed for navigation, forms, validation errors, menus, and modal lifecycles (including focus restoration).
3. Contrast, semantic landmarks, accessible names, and `prefers-reduced-motion` hold across all supported themes and breakpoints.

---

## 9. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — Accessible form flows and modal state lifecycle.
- [13 — Color System](./13-color-system.md) — Contrast ratios and non-color cues.
- [14 — Typography](./14-typography.md) — Heading scale and zoom readability.
- [15 — Icons](./15-icons.md) — Decorative vs. labeled icons.
- [16 — Animations](./16-animations.md) — Reduced-motion compliance.
- [23 — Testing Strategy](./23-testing-strategy.md) — Automated and manual a11y verification.
