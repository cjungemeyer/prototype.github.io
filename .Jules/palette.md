## 2026-05-29 - [Keyboard Accessibility for Custom UI]
**Learning:** Custom interactive elements (images as buttons, div-based drop zones) are invisible to keyboard users unless they have `tabindex="0"` and `role="button"`. Furthermore, they require explicit `keydown` listeners for `Enter` and `Space` as they don't inherit default button behavior.
**Action:** Always add `tabindex="0"`, `role="button"`, and a shared keyboard interaction handler to any non-semantic interactive element.
