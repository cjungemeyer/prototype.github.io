# Palette's Journal - Critical UX & Accessibility Learnings

## 2025-05-14 - Standardizing Custom Interactive Elements
**Learning:** In this repository, several elements (drag-drop areas, image avatars) promise interaction but lack native keyboard support. Standardizing these with a `handleKeyboardInteraction` helper ensures consistency. Note that native `<button>` elements should NOT use this helper as they already handle Enter/Space.
**Action:** Use `tabindex="0"`, `role="button"`, and a keydown listener with `preventDefault` for Space on all custom interactives.
