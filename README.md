# Daily English Trainer — PWA

This is a tiny, installable Progressive Web App for your 20‑minute English routine.

## Files
- `english-trainer.html` — the entire app (client-side only).
- `manifest.json` — PWA manifest.
- `sw.js` — service worker for offline cache.
- `icon-192.png`, `icon-512.png` — app icons.

## Quick Deploy (GitHub Pages)
1. Create a new GitHub repo.
2. Upload all files in this folder to the repo root.
3. In **Settings → Pages**, set **Branch: `main` / root** and save.
4. Open the published URL (it will be `https://<username>.github.io/<repo>/english-trainer.html`).

## Install on Phone
- **iPhone (Safari)**: Share → *Add to Home Screen*.
- **Android (Chrome)**: ⋮ menu → *Install app* or *Add to Home screen*.

## Notes
- Microphone recording requires HTTPS (GitHub Pages is HTTPS).
- Data is stored locally in your browser (`localStorage`). Use **Export/Import** to move data between devices.
