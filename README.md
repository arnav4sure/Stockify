# Family Wealth Hub — Phone Deploy Guide (₹0 Cost)

Everything is ready to publish as a fullscreen installable phone app (PWA). No laptop or build tools needed.

## Files Included
- `index.html` — Complete app (Portfolio, Thesis Notes, SIP/Lump Sum Lab, 52W Radar, Live BSE Charts)
- `manifest.json` — PWA app config (name, dark theme, standalone mode, icons, shortcuts)
- `sw.js` — Service Worker for fast loads and offline support
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — Custom app icons

## Deploy from Android Chrome in ~3 Minutes (Free)

### Option A: GitHub Pages (Permanent URL)
1. Extract this `.zip` using **Files by Google** so you have all 8 files in one folder.
2. Open **github.com** in Chrome → Sign in / create a free account.
3. Tap **+** → **New repository** → name it `family-wealth-hub` → set to **Public** → **Create repository**.
4. Tap **uploading an existing file** → select **all files inside the folder** (not the `.zip` itself!) → tap **Commit changes**.
5. Open repository **Settings** → **Pages** → under **Branch**, pick **main** and **/(root)** → tap **Save**.
6. Wait ~60 seconds. Your free HTTPS app link appears at the top:
   `https://<your-username>.github.io/family-wealth-hub/`

### Option B: Netlify Drop (Fastest Test Link)
1. Open **app.netlify.com/drop** in Chrome and drag/upload the extracted folder (or sign in to keep the link permanently).

## Install Like a Real App on Family Phones
- **Android (Chrome):** Open your live link → tap **Install** banner (or `⋮` → **Install app** / **Add to Home screen**).
- **iPhone (Safari):** Open the link → tap **Share** → **Add to Home Screen**.

## Personalize Before Showing Them
- Tap the **Gear icon** → rename **Desk Name** (e.g. your family name).
- Tap **Eye icon** to blur/unblur ₹ amounts during demos.
- Use **Export CSV** for Excel / Google Sheets or **Download Full Backup (.json)** anytime.
