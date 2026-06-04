# Palette Journal - Profilbild-Management

## 2025-05-14 - Keyboard Accessibility and Focus States
**Learning:** Custom interactive elements like drag-and-drop areas and image avatars often lack keyboard accessibility (tabindex, role="button") and clear focus indicators, making them unusable for keyboard-only users.
**Action:** Always add `tabindex="0"`, `role="button"`, and `:focus-visible` styles to custom interactive elements. Implement Enter/Space key listeners to mirror click behavior.
