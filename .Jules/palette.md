## 2026-06-09 - Standardizing Keyboard Accessibility and Focus Indicators

**Learning:** Interactive custom elements (like div-based buttons or images) frequently lack keyboard support and visible focus states, making them inaccessible. A global `:focus-visible` rule combined with a standardized keyboard handler for Enter/Space provides a consistent, high-quality UX for keyboard users without cluttering the UI for mouse users.

**Action:**
1. Add `*:focus-visible { outline: 3px solid var(--primary-color); outline-offset: 2px; }` to global styles.
2. Ensure custom interactive elements have `tabindex="0"`, `role="button"`, and an `aria-label`.
3. Use a helper function like `handleKeyboardInteraction(event, callback)` to handle Enter and Space keys (preventing default scroll for Space).
