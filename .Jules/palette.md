## 2025-05-14 - Keyboard Accessibility for Custom Elements
**Learning:** Custom interactive elements (divs, images) require `tabindex="0"`, `role="button"`, and explicit keydown listeners for Enter and Space to be accessible. Space key interaction must include `event.preventDefault()` to prevent the page from scrolling.
**Action:** Use a utility like `handleKeyboardInteraction` to standardize these behaviors across custom components.

## 2025-05-14 - Visual Focus Management
**Learning:** Using `*:focus-visible` provides a clear, accessible focus indicator only for keyboard users, avoiding visual "clutter" for mouse users while maintaining high accessibility standards.
**Action:** Implement a global `:focus-visible` rule with high contrast (e.g., 3px solid primary-color) and an offset.

## 2025-05-14 - File Input Lifecycle
**Learning:** To allow a user to re-upload the same file after removing it, the file input's `value` must be programmatically reset to an empty string.
**Action:** Always reset the file input value in the "Remove" or "Delete" handler.
