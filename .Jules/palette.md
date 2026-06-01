## 2025-01-24 - Accessibility and Re-upload UX in Vanilla JS

**Learning:** Interactive elements implemented as divs or images (like drag-drop areas and avatar options) must have explicit role="button", tabindex="0", and keyboard event listeners to be accessible. Additionally, a hidden file input's value must be reset to an empty string to allow users to re-upload the same file after removal.

**Action:** Always wrap custom interaction logic in a handler that checks for Enter/Space keys and ensure file inputs are cleared before programmatically triggering a click.
