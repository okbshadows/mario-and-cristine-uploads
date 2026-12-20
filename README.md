# Mario & Cristine — guest photo uploads

Live at **https://uploads.marioandcristinewedding.online** (the address on the printed QR table cards).

Guests type their name, tap **Upload photos & videos**, and pick from their photo album. Each finished photo floats up as a little polaroid,
and the page shows one of five looks at random (Lavender Garden, Ivory Minimal, Plum Night, Golden Hour, Picnic Gingham; add ?style=1–5 to see a specific one).

Files go straight into the couple's Google Drive folder (one sub-folder per guest name), through a small Google Apps Script
("Mario & Cristine - Photo Uploads", owned by the folder's account) that opens a Google Drive resumable upload for each file.

- `index.html` — the whole upload page
- `hero-water.jpg`, `hero-picnic.jpg` — photos used by two of the looks
- `Code.gs` — a copy of the Apps Script that saves the files to Drive
- `CNAME` — the custom address for GitHub Pages
