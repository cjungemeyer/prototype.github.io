# Palette's Journal - Critical UX & Accessibility Learnings

## 2024-06-18 - Standardizing Keyboard Interaction for Custom UI Elements
**Learning:** In vanilla JS projects without a component library, custom interactive elements (like <div> drag-drop areas or <img> avatars) often lack basic accessibility. Standardizing a `handleKeyboardInteraction` helper to manage Enter/Space keys ensures consistency and prevents bugs like unexpected scrolling on Space.
**Action:** Always implement a centralized keyboard handler for custom `role="button"` elements that includes `event.preventDefault()` for the Space key.

## 2024-06-18 - Centralizing File Upload Logic
**Learning:** When multiple UI entry points (buttons, drag-drop areas, clickable text) trigger the same file upload action, using a single hidden `<input type="file">` and a `triggerUpload` helper is more maintainable and reliable than creating dynamic inputs on every click.
**Action:** Implement a persistent hidden file input and reset its `value` after each upload to allow re-selection of the same file.
