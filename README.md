# Flash Card Wall Studio

> **AI-Generated Notice:** This project and its source files are **AI-generated** (no manual coding or line-by-line review by the uploader).
>
> **Legal Disclaimer:** Provided **"as is"** without warranty of any kind, express or implied. Use at your own risk. The uploader, maintainers, and AI are not liable for any misuse, bugs, service-worker caching issues, or data loss (including `localStorage` data).

---

## Repository
- **GitHub:** `https://github.com/Dev-afk235/Flash-Card-`

## Features
- **Cards & Notes:** Create, edit, and delete flashcards with optional study notes (stored locally in `localStorage`; no share feature).
- **Shuffle Quiz:** Fisher-Yates shuffle revision mode with score tracking and re-queueing for cards marked **Review again**.
- **Ambient Music:** WebAudio study melody with **Play / Pause** (endless loop until paused or closed; no timer readout).
- **Offline PWA:** Service worker caching (`sw.js`) with a one-time glassy install dialog.
- **UI:** Tinted blue glassy squircle styling.

## Root Files
- `index.html` — Main app UI and client-side logic
- `manifest.webmanifest` — PWA metadata and `512x512` `icon.png` reference
- `sw.js` — Offline cache service worker
- `icon.png` — Square `512x512` app icon
