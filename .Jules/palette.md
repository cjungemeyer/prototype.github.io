## 2025-05-14 - Accessibility for Custom Interactive Elements
**Learning:** Custom interactive elements like drag-and-drop areas or image-based selection options are often inaccessible to keyboard and screen reader users if they lack proper focus management and semantic roles.
**Action:** Always add `tabindex="0"`, `role="button"`, and descriptive `aria-label` to custom interactive elements. Implement a centralized keyboard handler for Enter and Space keys (ensuring `preventDefault()` for Space to avoid scrolling) to match native button behavior.
