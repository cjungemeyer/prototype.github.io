## 2026-07-03 - [Keyboard Accessibility for Custom Interactive Elements]
**Learning:** Custom interactive elements like `div` drag-drop areas or `img` avatars require explicit `tabindex="0"`, `role="button"`, and keyboard listeners for Enter/Space to be accessible. Using `:focus-visible` ensures focus rings only appear for keyboard users, maintaining visual polish.
**Action:** Always add `tabindex="0"`, `role="button"`, and a standardized keyboard interaction helper (handling Enter/Space and preventing Space scroll) to non-semantic interactive components.
