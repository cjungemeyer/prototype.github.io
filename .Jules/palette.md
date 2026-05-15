## 2024-05-15 - Accessibility and Interaction Consistency
**Learning:** Custom interactive elements (like div-based drag areas or image-based selection) require explicit `tabindex`, `role="button"`, and both `click` and `keydown` listeners to be truly accessible. Using `:focus-visible` ensures that these improvements don't clutter the UI for mouse users.
**Action:** Always verify that "clickable" text in the UI is actually clickable and keyboard-accessible. Use hidden file inputs to centralize upload logic for multiple entry points.
