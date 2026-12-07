# 16 — Animations

---

## 1. Purpose and Scope

This module defines principles and technical guardrails for UI motion, microinteractions, interactive state feedback, transitions, accessibility (`prefers-reduced-motion`), performance, and optional 3D/WebGL experiences.

---

## 2. Core Principles

1. **Motion serves orientation and feedback, never ego.** Use animation to confirm user actions, clarify spatial continuity, and communicate state changes—never to delay workflows or show off.
2. **Respect user motion preferences unconditionally.** Users sensitive to motion MUST be able to disable non-essential movement cleanly.
3. **Animate cheap compositor properties.** Prefer transforms and opacity over layout-triggering properties (`width`, `height`, `top`, `left`).
4. **Fast feels responsive.** UI transitions should feel snappy and interruptible, never trapping the user behind slow theatrical choreography.

---

## 3. Interaction Scope and Contextual Timing Ranges

Cover these motion surfaces deliberately:
- **Microinteractions & State Feedback:** Hover, focus, pressed/active, disabled transitions, toggle switches, inline status confirmations.
- **Overlay & Surface Transitions:** Dropdowns, popovers, tooltips, modals, drawers, and accordion panels.
- **Navigation & Scroll Reveals:** Page transitions and purposeful progressive reveals (avoiding repetitive scroll-jacking).

### Contextual Starting Duration Ranges

The ranges below are **contextual starting points, not universal requirements**. Tune them to distance traveled, viewport scale, and product tone:

| Interaction Type | Suggested Starting Range |
|---|---:|
| **Immediate feedback** | 0–80 ms |
| **Small microinteraction** | 100–160 ms |
| **Hover / focus** | 100–180 ms |
| **Dropdown / popover** | 120–200 ms |
| **Modal / drawer** | 180–280 ms |
| **Page transition** | 200–400 ms |
| **Large transition** | 350–700 ms |
| **Scroll reveal** | 250–600 ms |

### Recommended Easing Discipline

- Use **ease-out** curves for elements entering or responding to user actions (fast start, crisp settle).
- Use **ease-in** (often slightly shorter) for elements exiting the viewport.
- Use **ease-in-out** for state morphs or on-screen repositioning.
- Ensure animations are **interruptible** so rapid user clicks or escapes never queue stale transitions.

---

## 4. Accessibility & Reduced Motion

### Normative Requirements

1. **MUST honor `prefers-reduced-motion: reduce`:** Suppress or replace spatial translation, zoom, parallax, looping decorative motion, and large choreography with instantaneous state changes or subtle opacity crossfades.
2. **MUST NOT block interaction or focus:** Never prevent clicks, form submission, or keyboard navigation until an entrance/exit animation finishes unless strictly coordinating safe DOM unmount without delaying focus handoff.
3. **MUST avoid flashing hazards:** Never include rapid high-contrast flashing animations that could trigger photosensitive reactions.

---

## 5. Performance and Optional 3D / WebGL Guidelines

- **GPU-Friendly CSS/WAAPI:** Animate `transform` and `opacity` rather than triggering layout reflows or expensive full-page `box-shadow` / `filter: blur()` repaints during continuous frames; aim for smooth **60 FPS** ([08 — Scalability Guidelines](./08-scalability-guidelines.md)).
- **3D / WebGL Experiences (When Justified):**
  - **Lazy-load** heavy 3D/WebGL dependencies and assets so core routes stay within initial bundle budgets.
  - **Clean up GPU resources** (geometries, textures, materials, animation loops, `WebGLRenderer`/contexts) on component unmount.
  - **Visibility-aware rendering:** Pause or throttle render loops when off-screen or when the browser tab is hidden (`visibilitychange` / IntersectionObserver).
  - **Adaptive quality:** Scale pixel ratio, shadow resolution, or particle counts based on device capability.
  - **Reduced-motion & non-WebGL fallbacks:** Provide static imagery, simplified CSS representation, or clean fallback messaging when reduced motion is requested or WebGL is unavailable/context-lost.

---

## 6. Common Mistakes and Anti-Patterns

- **Motion for motion's sake:** Adding bouncing cards, parallax everywhere, and 700ms delays on everyday CRUD buttons and dialogs.
- **Uninterruptible choreography:** Locking user input or stalling modal close behind long exit animations.
- **Ignoring `prefers-reduced-motion`:** Shipping aggressive scroll animations or spinning 3D scenes with zero reduced-motion override.
- **WebGL memory leaks:** Navigating between views repeatedly while leaking orphaned GPU contexts and `requestAnimationFrame` loops.

---

## 7. Verification and Acceptance Criteria

Motion implementation meets this standard when:

1. Interactive states (hover, focus, pressed, disabled) and overlays transition cleanly without blocking rapid user input.
2. Enabling `prefers-reduced-motion: reduce` removes non-essential motion cleanly across all views.
3. Animations avoid visible frame drops or layout shifts (`CLS`).
4. Any 3D/WebGL surface is lazy-loaded, pauses when hidden, cleans up GPU resources on unmount, and provides reduced-motion and non-WebGL fallbacks.

---

## 8. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — Unmount cleanup and modal lifecycle.
- [08 — Scalability Guidelines](./08-scalability-guidelines.md) — 60 FPS and initial JS payload budgets.
- [12 — UI Design System](./12-ui-design-system.md) — Purposeful visual identity vs. gratuitous complexity.
- [17 — Accessibility Standards](./17-accessibility-standards.md) — Reduced motion, focus stability, and keyboard responsiveness.
