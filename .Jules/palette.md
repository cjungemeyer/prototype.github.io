## 2025-05-14 - Accessible Custom Interactive Elements
**Learning:** Custom interactive elements (like drag-and-drop areas or image-based buttons) require explicit keyboard support (tabindex, role, keydown listeners) and clear focus indicators (:focus-visible) to be accessible. A persistent hidden file input reset is also necessary for reliable "change" event firing when re-uploading the same file.
**Action:** Always implement a centralized `triggerUpload` and `handleKeyboardInteraction` helper for custom interactive elements, and ensure `input.value = ''` after file selection.
