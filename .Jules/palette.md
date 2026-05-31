## 2025-05-14 - Keyboard Accessibility for Custom Interactive Elements
**Learning:** The prototype uses many non-semantic elements (divs, images) as buttons without keyboard support or ARIA roles.
**Action:** Always add `role="button"`, `tabindex="0"`, and event listeners for 'Enter' and 'Space' keys to custom interactive elements. Implement `:focus-visible` styles to ensure clear visual feedback during keyboard navigation.
