## 2026-06-14 - Custom Interactive Elements Accessibility
**Learning:** Custom interactive elements (e.g., div, img) used as buttons must explicitly handle keyboard navigation (tabindex, role="button") and provide Enter/Space key listeners. Specifically, the Space key must call event.preventDefault() to avoid unwanted page scrolling.
**Action:** Use a utility function like handleKeyboardInteraction to standardize Enter/Space handling and ensure ARIA states (like aria-pressed for filters) are updated in synchronization with UI changes.
