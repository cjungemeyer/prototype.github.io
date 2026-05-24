## 2025-05-15 - Accessible Custom Interactive Elements

**Learning:** Custom interactive elements (like `div` or `img`) need explicit `tabindex="0"`, `role="button"`, and ARIA labels to be accessible. Keyboard support for `Enter` and `Space` must be manually implemented, and `Space` should prevent default scroll behavior.

**Action:**
- Add `tabindex="0"` and `role="button"` to non-semantic buttons.
- Implement a `handleKeyboardInteraction` utility to standardize keyboard triggers.
- Use `:focus-visible` with a 3px solid primary-color outline and 2px offset for all interactive elements to ensure clear keyboard navigation without affecting mouse users.
