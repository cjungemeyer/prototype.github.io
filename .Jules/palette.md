## 2025-06-07 - Accessibility for Custom Interactive Elements
**Learning:** In this vanilla JS project, several elements (drag-drop area, avatar images) were visually interactive but lacked keyboard support and ARIA roles. Adding `tabindex="0"` and `role="button"` is necessary but insufficient; they also require `keydown` listeners for Enter and Space.
**Action:** Always pair `tabindex="0"` and `role="button"` with a centralized `handleKeyboardInteraction` helper that prevents default behavior (especially for Space) and triggers the action.

## 2025-06-07 - Global Focus Indicators
**Learning:** To provide accessible focus rings without affecting mouse users, the `:focus-visible` pseudo-class should be used.
**Action:** Implement a global `*:focus-visible` rule with a clear outline (e.g., `3px solid var(--primary-color)`) and `outline-offset`.
