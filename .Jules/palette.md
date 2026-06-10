## 2025-05-14 - Accessibility and Keyboard Navigation Patterns
**Learning:** Custom interactive elements like the drag-and-drop area and image-based avatar selections are often overlooked in standard accessibility sweeps, leading to broken keyboard navigation and missing ARIA states.
**Action:** Always verify that non-semantic interactive elements have `tabindex="0"`, `role="button"`, and appropriate event listeners for both `Enter` and `Space` keys. Ensure screen readers receive state updates via `aria-pressed` for toggle/filter buttons.
