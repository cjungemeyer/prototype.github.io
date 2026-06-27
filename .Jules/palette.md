## 2025-05-14 - Standardizing keyboard interaction for custom elements
**Learning:** Custom interactive elements (divs, images) require explicit handling for Enter and Space keys to match native button behavior. Without preventing default behavior for the Space key, the page will scroll when the user tries to activate the element.
**Action:** Use a helper function `handleKeyboardInteraction` that checks for 'Enter' or ' ' keys, calls `preventDefault()` (crucial for Space), and then executes the desired callback. Combine this with `tabindex="0"` and `role="button"` for full accessibility.
