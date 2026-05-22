## 2024-05-22 - Keyboard Accessibility for Custom Interactive Elements
**Learning:** Custom interactive elements (like the drag-and-drop area and avatar images) lacked keyboard support and visible focus states, making them inaccessible to non-mouse users.
**Action:** Use `tabindex="0"`, `role="button"`, and a standardized keyboard handler for Enter/Space keys. Implement `:focus-visible` to provide clear visual feedback without cluttering the UI for mouse users.
