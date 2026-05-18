## 2025-05-14 - Accessible Custom Interactive Areas
**Learning:** Custom interactive areas (like drag-and-drop divs) need specific ARIA roles, tabindex, and keyboard listeners (Enter/Space) to be truly accessible. The Space key also requires preventDefault to avoid scrolling.
**Action:** Use role="button", tabindex="0", and a keydown listener that handles both Enter and Space (with preventDefault for Space) for any non-semantic interactive element.
