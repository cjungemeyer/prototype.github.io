# Profile Management & Parrot Shooter

This project consists of two main parts: a profile image management system and a fun mini-game.

## Features

### 1. Profile Image Manager
Available as both a standalone HTML page (`index.html`) and a React component (`profile-image-manager.tsx`).

- **Image Upload:** Upload images via button or drag-and-drop.
- **Format Validation:** Supports JPEG and PNG.
- **Size Limit:** Prevents uploading files larger than 5MB.
- **Image Preview:** Instant preview of the selected image.
- **Filters:** Apply various filters (Grayscale, Sepia, Invert) to your profile picture (available in `index.html`).
- **Avatar Selection:** Choose from a set of predefined avatars.
- **Modern UI:** The React implementation uses Tailwind CSS and Shadcn/UI for a clean, responsive design.

### 2. Papagei Shooter (Parrot vs. Tank)
Available in `papagei-shooter.html`.

A simple canvas-based arcade game.
- **Controls:**
  - `Arrow Left` / `Arrow Right`: Move the tank.
  - `Space`: Fire bullets.
- **Objective:** Hit as many parrots as possible within 60 seconds.

## Technologies Used
- **Core:** HTML5, CSS3, JavaScript (ES6+).
- **Frameworks:** React (for the component implementation).
- **Styling:** Tailwind CSS, Lucide-React icons.
- **UI Components:** Shadcn/UI.

## Getting Started
- **HTML Version:** Simply open `index.html` in any modern web browser.
- **Game:** Open `papagei-shooter.html` directly or click the link in `index.html`.
- **React Component:** The `ProfileImageManager` component can be integrated into a React project. Note that it depends on Shadcn/UI components and Lucide-React.

---
*Disclaimer: This project is a prototype. Features like server-side persistence and advanced image cropping are currently placeholders.*
