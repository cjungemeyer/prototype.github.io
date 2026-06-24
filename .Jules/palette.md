## 2024-06-24 - Accessible Custom Interactive Elements
**Learning:** Custom interactive elements (like div-based drag-drop areas or image-based avatars) require explicit tabindex, ARIA roles, and keyboard listeners (Enter/Space) to be accessible. Space key interaction should prevent default page scrolling.
**Action:** Always implement `tabindex="0"`, `role="button"`, and a keyboard interaction helper that handles `preventDefault()` for the Space key.

## 2024-06-24 - Focus Visibility with :focus-visible
**Learning:** Using `:focus-visible` instead of `:focus` allows for clear keyboard navigation indicators (focus rings) without cluttering the UI for mouse users.
**Action:** Use `:focus-visible` with a high-contrast outline and offset for all focusable elements.
