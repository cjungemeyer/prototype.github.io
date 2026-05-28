## 2024-05-23 - Accessibility for Custom Interactive Elements
**Learning:** Custom interactive elements like drag-and-drop areas and image avatars need explicit keyboard support (`tabindex`, `role`, and keydown listeners for Enter/Space) to be accessible. Simply adding a click listener is not enough for keyboard-only users.
**Action:** Always add `tabindex="0"`, `role="button"`, and a keyboard interaction handler (preventing default for Space to avoid scrolling) when making a non-button element interactive.
