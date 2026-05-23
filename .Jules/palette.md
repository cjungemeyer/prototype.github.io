## 2025-05-23 - Keyboard Accessibility for Custom Interactive Elements
**Learning:** Elements like drag-and-drop areas or image-based selectors need explicit `role="button"`, `tabindex="0"`, and keydown listeners for Enter/Space to be accessible. Specifically, the Space key must have `event.preventDefault()` to prevent page scrolling.
**Action:** Always implement `handleKeyboardInteraction` utility when adding interactivity to non-button elements.
