## 2025-05-14 - Keyboard accessibility for custom interactive elements
**Learning:** Custom interactive elements like drag-and-drop areas and image avatars often lack keyboard support and focus indicators, making them inaccessible to keyboard users.
**Action:** Always add `role="button"`, `tabindex="0"`, and a standardized `handleKeyboardInteraction` function (handling Enter/Space) along with `:focus-visible` styles to these elements.

## 2025-05-14 - Robust file re-upload
**Learning:** In vanilla JS, a file input's `change` event won't fire if the same file is selected twice in a row.
**Action:** Reset the file input's `value` to an empty string after every successful file selection to allow re-uploading the same file.
