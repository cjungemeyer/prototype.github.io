## 2024-05-24 - [Keyboard Accessibility for Interactive Elements]
**Learning:** For non-standard interactive elements like drag-and-drop areas or avatar images, adding `tabindex="0"` and `role="button"` is essential for keyboard accessibility. However, it must be accompanied by explicit `keydown` listeners for 'Enter' and 'Space' to meet user expectations.
**Action:** Always pair focusable attributes with keyboard event handlers and visual focus indicators (`:focus-visible`).
