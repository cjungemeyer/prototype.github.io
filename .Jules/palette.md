## 2025-05-14 - Interactive Click Areas in Static HTML
**Learning:** Elements that visually suggest interaction (like "Drag & Drop or Click") must be accessible via keyboard (tabindex/role) and have actual click listeners. Users expect consistency between visual cues and actual interactive behavior.
**Action:** Centralize selection logic (e.g., using a hidden file input) to handle multiple entry points (buttons, drag-drop areas) consistently, ensuring both click and keyboard (Enter/Space) event listeners are implemented.
