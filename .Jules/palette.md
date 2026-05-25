## 2025-05-14 - Accessible Custom Interactive Elements
**Learning:** Custom interactive elements like drag-and-drop divs or avatar images often lack native accessibility features (role, tabindex, keyboard support) and visual feedback (focus indicators), making them unusable for keyboard and screen reader users.
**Action:** Always add role="button", tabindex="0", and Enter/Space key listeners to custom interactive elements. Implement a 3px solid primary-color outline with a 2px offset for :focus-visible and .active states to ensure consistent visual feedback across the application.
