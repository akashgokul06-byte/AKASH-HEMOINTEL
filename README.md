# Akash HemoIntel — PWA shell

This repository is only the installable web-app shell. The existing Google Apps Script remains the application frontend/backend and spreadsheet data source.

## Deploy
1. Create a new public GitHub repository named `AKASH-HEMOINtel` (or `AKASH-HEMOINTEL`).
2. Upload all files and folders in this ZIP to the repository root.
3. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Wait for the Pages URL to become available.

## Important
- The shell embeds the existing Apps Script deployment URL in `index.html`.
- Do not change or redeploy the Apps Script project for this shell.
- The service worker caches only the static shell and icons. It does not cache or intercept Apps Script requests or form submissions.
- The embedded Apps Script app must permit framing. Your supplied `Code.gs` includes `setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)`.
- If Google sign-in or embedded app loading behaves differently on your phone, open the original Apps Script URL using the fallback link.
- This package has not yet been verified on a live GitHub Pages deployment or installed on an Android device.
