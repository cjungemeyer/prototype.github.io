## 2025-05-15 - Interactive Drag-and-Drop Area
**Learning:** Elements that visually or textually promise interaction (e.g., "click to select") must be backed by actual event listeners and accessible roles. Passive drop zones are often confusing if they don't respond to clicks.
**Action:** Always ensure drag-and-drop areas are keyboard-accessible (tabindex, role="button") and respond to clicks/Enter/Space to trigger the file selection dialog.

## 2025-05-15 - Global Focus Indicators
**Learning:** Using `*:focus-visible` with a primary-color outline and offset provides a consistent, high-contrast focus indicator that respects user preference for keyboard-only visual feedback.
**Action:** Implement a global `:focus-visible` rule using existing CSS variables to ensure accessibility without manual work for each new component.
