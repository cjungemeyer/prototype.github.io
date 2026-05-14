## 2025-01-24 - [Accessible File Upload Pattern]
**Learning:** For custom drag-and-drop areas that also support clicking to upload, use a single hidden file input and a centralized `triggerUpload` function. This ensures consistency between different UI entry points and simplifies the DOM management.
**Action:** When implementing file uploads, add `role="button"`, `tabindex="0"`, and `aria-label` to the container, and listen for both `click` and `keydown` (Enter/Space) to trigger the hidden input.
