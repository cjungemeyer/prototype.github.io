## 2025-05-15 - Enhancing Keyboard Accessibility for Custom UI Components
**Learning:** In projects using vanilla HTML/JS without a UI library (like the `index.html` here), interactive elements like drag-and-drop areas or image-based selectors often lack native keyboard support. Centralizing file selection via a hidden input and explicitly adding `tabindex`, `role="button"`, and `keydown` listeners is essential for accessibility.
**Action:** Always check non-semantic interactive elements for `tabindex` and `role`, and ensure they respond to Enter/Space keys via a shared interaction pattern.
