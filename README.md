# All Abuzz — Invoice & GST Manager (PWA + Google Sheet Sync)

Is zip mein saari updated aur tested files shamil hain:
- `index.html` — Updated Tax Invoice layout (`30190.jpg` ke same format mein) + Fast Incremental Newest-First Sync
- `Code.gs` — Google Apps Script Web App (`All Abuzz Master Sheet` Drive sync, newest top par, sirf new data add hota hai)
- `manifest.json` — PWA app manifest (GitHub Pages par upload karke mobile app install karne ke liye)
- `sw.js` — Offline Service Worker (Apps Script sync calls ko bypass karta hai)
- `icon-192.png` & `icon-512.png` — App icons

## 1. Google Drive / Apps Script Setup (`Code.gs`)
1. Apni Google Drive mein **"All Abuzz Master Sheet"** open karein (ya [script.google.com](https://script.google.com/) par **New Project** banayein).
2. `Code.gs` ka poora code paste karke **Save** karein.
3. Top-right **Deploy → New deployment** click karein.
4. Type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. **Deploy** karein aur `/exec` URL copy kar lein.
6. `index.html` app mein **Sync** button open karke:
   - **Web App `/exec` URL** paste karein
   - Sheet Name: `All Abuzz Master Sheet`
   - Folder ID (Optional): agar sheet kisi specific Drive folder mein rakhni ho
   - **Save** karein.
   - Ab jab aap **Push** karenge to **sirf nayi entries** Row 2 (sabse upar) insert hongi — poori sheet dobara rewrite nahi hogi!

## 2. GitHub Upload & Mobile App Install (PWA)
1. GitHub par ek naya public repository banayein (e.g. `all-abuzz-app`).
2. Ye saari files root folder mein upload karein:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Repository **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)` → **Save**
4. GitHub Pages link Chrome (Android) ya Safari (iPhone) mein kholein → **Add to Home Screen / Install App**.
