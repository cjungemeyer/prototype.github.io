## 2025-05-15 - Improving Accessibility and Interaction in Profile Picture Management
**Learning:** Custom interactive elements (like drag-and-drop areas or image-based avatar selections) are often overlooked in standard accessibility implementations. Users expect these to be keyboard-accessible and provide proper ARIA feedback.
**Action:** Use `tabindex="0"`, `role="button"`, and explicit keydown listeners for Enter/Space on custom interactive components. Ensure state-changing buttons (like filters) use `aria-pressed` to communicate their status to screen readers.
