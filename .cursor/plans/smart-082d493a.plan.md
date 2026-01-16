<!-- 082d493a-82ca-4c77-b090-3212482a2821 bc11e2b3-5dab-462a-b19c-0d3453cc268f -->
# Smart Talk Widget — 10/10 Placement & Transitions Plan (Behavior-Preserving)

### Scope

- Improve transitions, micro-interactions, performance, and accessibility across `js/main.js`, `js/components/TalkWidget.vue`, `js/components/AiChat.vue`, and `js/components/NotificationCenter.vue`.

### Constraints (per user)

- Do not change current widget status/behavior (open/close/minimize, tabs, defaults).
- Do not change placement or movement behavior (dragging, panel/toggle positioning, dynamic placement logic).

### Success Criteria (10/10)

- Fluid (60fps) visual transitions, polished micro-interactions, full reduced-motion support, zero layout jank, with all status/placement behaviors unchanged.

### Implementation Outline

1) Easing & Timing Tokens

- Add shared easing/timing constants for open/close/hover/tab animations, defined as CSS variables/tokens. Replace hardcoded `cubic-bezier` values with named tokens (visual-only change).
- Files: `js/main.js` (inline style transitions only), `TalkWidget.vue` (scoped CSS + JS transitions), `NotificationCenter.vue`.

2) Intelligent Placement Engine (Removed by constraint)

- No changes to placement or drag movement. Keep existing `placePanelRelativeToToggle`, clamp logic, persistence, and toggle behavior intact.

3) Transition Orchestration (Behavior-preserving)

- Open/Close: refine easing/opacity only; no timing or flow changes that alter perceived behavior.
- Minimize/Expand: refine scale+opacity easing; maintain current timing and focus behavior.
- Tab Switch: add content fade+scale micro-transitions inside panel only (no panel movement).
- Meeting Overlay: backdrop dim and frame slide/fade; no changes to when/how overlay opens.
- Files: `js/main.js`, `TalkWidget.vue`, `NotificationCenter.vue`.

4) Micro-Interactions

- Buttons: hover/press elevation, focus-visible rings.
- Inputs: subtle focus ring and send-button press feedback.
- Chat messages: optional small fade/translate for new items (no reflow).
- Toasts: hover lift and reply confirmation pulse (already present, just polish).
- Files: `TalkWidget.vue`, `AiChat.vue`, `NotificationCenter.vue`.

5) Performance & GPU (Non-movement)

- Use `will-change: transform, opacity` on animated elements.
- Keep animations transform/opacity-only to avoid layout thrash.
- Debounce non-placement resize work; do not touch placement code.
- Files: component styles.

6) Accessibility & Motion Preferences

- Honor `prefers-reduced-motion` by swapping to instant/fade transitions.
- Ensure keyboard focus styles are visible; trap focus in meeting overlay only (no behavior change to opening/closing).
- Announce state changes via `aria-live` (e.g., errors, loading) where already present.
- Files: `TalkWidget.vue`, `AiChat.vue`, `NotificationCenter.vue`.

7) QA Checklist & Benchmarks

- Verify zero regressions in open/close/minimize, drag behavior, and placement.
- Test narrow/wide viewports, RTL, high-contrast themes, Talk iframes.
- Validate <16ms frame budget; confirm no layout thrash.

### Essential Implementation Notes

- Do not modify movement or placement functions, constants, or event handlers.
- Visual-only refinements: transforms/opacity, easing tokens, CSS variables.
- Respect `prefers-reduced-motion` globally; no added motion when reduced.

### To-dos (behavior-preserving)

- [ ] Add shared easing/timing tokens and CSS vars
- [ ] Refactor open/close transitions to use tokens (visual-only)
- [ ] Improve minimize/expand transition easing (no behavior change)
- [ ] Add orchestrated tab switch fade+scale within panel
- [ ] Animate meeting overlay: backdrop dim, frame slide/fade
- [ ] Add hover/press/focus-visible button micro-interactions
- [ ] Enhance input focus/press animations and feedback
- [ ] Stagger/fade chat message entrance (no layout shift)
- [ ] Polish toast transitions and reply confirmation pulse
- [ ] Add will-change and GPU transforms to animated nodes
- [ ] Global reduced-motion handling across components
- [ ] Ensure focus handling and aria-live updates (no flow changes)
- [ ] Run QA: verify no status/movement regressions; benchmark

### To-dos

- [ ] Add shared easing/timing tokens and CSS vars
- [ ] Refactor open/close transitions to spring tokens
- [ ] Improve minimize/expand transitions with focus management
- [ ] Add orchestrated tab switch fade+scale with stagger
- [ ] Animate meeting overlay: backdrop dim, frame slide-in
- [ ] Implement intelligent placement avoiding sidebar/topbar
- [ ] Persist and re-clamp draggable toggle position
- [ ] Add hover/press/focus-visible button micro-interactions
- [ ] Enhance input focus/press animations and feedback
- [ ] Stagger chat message entrance for Talk and AI
- [ ] Polish toast transitions and reply confirmation pulse
- [ ] Add will-change and GPU transforms to animated nodes
- [ ] Use requestAnimationFrame for placement updates
- [ ] Global reduced-motion handling across components
- [ ] Ensure focus handling and aria-live updates
- [ ] Run QA on devices; benchmark and fix jank