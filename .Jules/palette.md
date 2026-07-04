## 2025-05-15 - [Reusable Keyboard Interaction Pattern]
**Learning:** Custom interactive elements (divs, imgs) require explicit keyboard handling for Enter and Space to be truly accessible, and Space must prevent default scroll behavior.
**Action:** Use a centralized `handleKeyboardInteraction` helper and `triggerUpload` pattern for consistent behavior across multiple entry points.
