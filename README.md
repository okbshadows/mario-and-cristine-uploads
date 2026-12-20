# Mario & Cristine — guest photo uploads

Live now at **https://okbshadows.github.io/mario-and-cristine-uploads/**
Final address (on the printed QR cards): **https://uploads.marioandcristinewedding.online** — goes live once the GoDaddy record
`CNAME  uploads  ->  okbshadows.github.io` is added and the custom domain is set again in Settings → Pages.

Guests scan the QR code on their table card, type their name, tap **Upload photos & videos**, and pick from their photo album.
Files go straight into the couple's Google Drive folder (one sub-folder per guest name), through a small Google Apps Script
("Mario & Cristine - Photo Uploads", owned by the folder's account) that opens a Google Drive resumable upload for each file.

- `index.html` — the whole upload page (fonts and pictures packed inside)
- `Code.gs` — a copy of the Apps Script that saves the files to Drive
