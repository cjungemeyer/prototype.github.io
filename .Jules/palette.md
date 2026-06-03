## 2025-05-15 - Enhancing Keyboard Accessibility for Custom Interactive Elements
**Learning:** Elements like `div` or `img` used as interactive components lack native keyboard support and focus indicators.
**Action:** Always add `tabindex="0"`, `role="button"`, and explicit `keydown` listeners (handling Enter and Space) to ensure accessibility for keyboard users. Combine this with `:focus-visible` styles to provide clear visual feedback without affecting mouse users.
