## 2025-05-14 - Keyboard Accessibility for Custom Elements

**Learning:** Non-semantic elements like `div` (drag-drop areas) or `img` (avatars) used as buttons must be made keyboard-accessible by adding `tabindex="0"`, `role="button"`, and a `keydown` listener. Specifically, the listener should handle both 'Enter' and 'Space', and must call `event.preventDefault()` for 'Space' to avoid unexpected page scrolling.

**Action:** Implement a reusable `handleKeyboardInteraction(event, callback)` utility to standardize this behavior across the app's vanilla JS components.
>>>>>>> REPLACE
## 2025-05-14 - Global Focus Visibility

**Learning:** To provide a consistent and accessible experience for keyboard users without affecting mouse users, use the `:focus-visible` pseudo-class. A standard 3px primary-color outline with an offset ensures visibility even on colorful or complex backgrounds.

**Action:** Apply `*:focus-visible { outline: 3px solid var(--primary-color); outline-offset: 2px; }` as a global style.
