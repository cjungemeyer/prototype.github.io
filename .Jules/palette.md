## 2025-05-08 - Making interactive areas truly interactive
**Learning:** Elements that visually suggest interactivity (like a drag-and-drop area with text "click to select") should always have the corresponding `cursor: pointer`, keyboard accessibility (`tabindex`, `keydown` listeners), and ARIA roles to meet user expectations and accessibility standards.
**Action:** When encountering drag-and-drop zones, always verify if they are also intended to be clickable and ensure they support both mouse and keyboard interactions.
