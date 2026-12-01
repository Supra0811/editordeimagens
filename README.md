# DocAnnotate v3.0 — PDF & Image Editor

A fast, privacy-focused, client-side web application for viewing, annotating, filling out, and signing PDF documents and images directly in the browser.

## Overview

DocAnnotate provides a complete vector-based annotation workflow without requiring server-side processing or file uploads. All rendering, editing, and document generation happen locally on the user's machine.

## Key Features

* **Multi-Format Support:** Open multi-page **PDF** documents, standard image formats (**PNG, JPG, WEBP**), or create blank **A4** sheets from scratch.
* **Annotation & Drawing Tools:**
  * **Freehand Pen:** Smooth vector strokes with pressure sensitivity support for stylus and touch devices.
  * **Highlighter:** Semi-transparent highlighting with multiply blend mode.
  * **Geometric Shapes:** Directional arrows, rectangles, and circles/ellipses.
  * **Selectable Text:** Add custom text with an optional **opaque white background** (useful for filling forms or redacting sections) and export as native selectable PDF text.
  * **Reusable Signature:** Draw, store locally in the browser, and stamp signatures onto any page.
  * **Image Insertion:** Overlay stamps, logos, or images onto pages (supports direct clipboard pasting via `Ctrl+V`).
  * **Vector Eraser:** Remove individual objects with a single click or drag.
* **Object Manipulation & Selection:**
  * Single and group selection via drag marquee.
  * Proportional corner-handle resizing, moving, duplicating (`Ctrl+D`), copy/paste (`Ctrl+C` / `Ctrl+V`), and layer ordering (bring to front / send to back).
* **Page Management:** Thumbnail sidebar to navigate, rotate pages by 90°, delete pages, or insert new blank A4 pages.
* **Direct Disk Saving & Auto-Save:**
  * Integrates with the **File System Access API** to save changes directly back to the original file on disk (`Ctrl+S`).
  * Automatic local session recovery via `IndexedDB` to prevent data loss on accidental tab closure or refresh.
* **Complete Privacy:** Zero external server dependencies for file processing; documents never leave the user's browser.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `V` | Select Tool |
| `P` | Freehand Pen |
| `H` | Highlighter |
| `A` | Arrow |
| `R` | Rectangle |
| `O` | Circle / Ellipse |
| `T` | Add Text |
| `S` | Signature |
| `I` | Insert Image |
| `E` | Eraser |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo |
| `Ctrl + S` | Save changes |
| `Ctrl + D` | Duplicate selection |
| `Ctrl + C` / `Ctrl + V` | Copy / Paste selection |
| `Delete` / `Backspace` | Delete selected object(s) |

## Tech Stack

* **HTML5 & Vanilla JavaScript (ES6+):** Lightweight, single-file architecture (`index.html`) with zero build steps required.
* **Tailwind CSS (CDN):** Clean, responsive user interface.
* **HTML5 Canvas API:** Custom vector rendering engine with high-DPI / Retina display support.
* **PDF.js (`v3.11.174`):** Client-side PDF parsing and rendering.
* **pdf-lib (`v1.17.1`):** PDF creation, modification, and native text embedding.
* **IndexedDB & LocalStorage:** Local session auto-save and signature persistence.

## Getting Started

### Running Locally

Because the application is entirely client-side, you can run it by opening `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari) or serving it via a local development server such as VS Code Live Server.

### Deploying to Firebase Hosting

This repository includes `firebase.json` and `404.html` pre-configured for deployment:

```bash
# Install the Firebase CLI if not already installed
npm install -g firebase-tools

# Authenticate with your Google account
firebase login

# Deploy to Firebase Hosting
firebase deploy
```

## Project Structure

```text
editordeimagens/
├── index.html        # Complete application (UI, styles, and vector annotation engine)
├── 404.html          # Custom 404 error page for hosting
├── firebase.json     # Firebase Hosting deployment configuration
├── skills-lock.json  # Environment configuration file
└── README.md         # Project documentation
```

## Author

Developed by **João Pedro Fonseca Faria**.
