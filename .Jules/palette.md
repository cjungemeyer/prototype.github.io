## 2024-06-13 - Unified Accessibility Pattern for Custom Controls

**Learning:** In vanilla JS prototypes, custom interactive elements (like drag-drop areas or image-based avatars) often lack basic accessibility. Implementing a centralized `handleKeyboardInteraction` helper for Enter/Space and a `triggerUpload` function for hidden file inputs provides a reusable, accessible pattern that stays under the 50-line budget.

**Action:** Always include `tabindex="0"`, `role="button"`, and a keyboard listener that prevents default scroll on 'Space' when turning non-semantic elements into interactive controls.
