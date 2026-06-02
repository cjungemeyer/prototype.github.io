## 2025-06-02 - Keyboard Accessibility and Interaction Parity
**Learning:** In this repository, custom interactive elements (like the Drag-and-Drop area and Avatar options) were implemented as `<div>` or `<img>` without `tabindex`, `role`, or keyboard listeners. This created a significant accessibility barrier for keyboard and screen reader users. Additionally, UI text promised click-to-upload functionality that was not backed by an event listener.

**Action:** Standardize custom interactive elements by adding `tabindex="0"`, `role="button"`, and a unified `handleKeyboardInteraction` utility to handle Enter/Space keys (ensuring `preventDefault` for Space to avoid scrolling). Always back UI interaction promises with actual handlers.
