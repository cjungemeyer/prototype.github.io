## 2025-06-15 - [Accessibility for Custom Interactive Elements]
**Learning:** Custom elements like div-based drag-and-drop areas and image-based avatar selections are often ignored by keyboard and screen reader users if they lack proper semantics and focus management. Standardizing these with `role="button"`, `tabindex="0"`, and centralized keyboard event handling is critical for an inclusive experience.
**Action:** Always wrap custom interaction logic in a reusable keyboard handler (supporting Enter/Space) and ensure visible focus states are provided via `:focus-visible`.
