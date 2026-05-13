## 2025-05-15 - [A11y/UX] Enhanced Keyboard Accessibility and Visual Feedback for Profile Manager
**Learning:** For custom interactive elements like drag-and-drop areas or image presets, adding `role="button"` and `tabindex="0"` is only half the battle; they must also implement `keydown` listeners for Enter/Space and have distinct `:focus-visible` styles to be truly accessible.
**Action:** Always pair `role="button"` with a keyboard event handler and ensure a centralized interaction helper (e.g., `triggerUpload`) to maintain DRY logic across multiple entry points.
