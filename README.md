# OW Companion — Deployment Guide

You have 5 files. Together they make a fully installable web app.

## What's in the folder

| File | What it does |
|------|-------------|
| `index.html` | The entire app — heroes, analyzer, maps, everything |
| `manifest.json` | Tells phones/browsers this is an installable app |
| `sw.js` | Service worker — makes the app work offline |
| `icon-192.png` | App icon (phone home screen, small) |
| `icon-512.png` | App icon (splash screen, large) |

---

## Option A: Deploy to Netlify (easiest, 2 minutes)

Netlify is free and requires zero setup.

1. Go to **https://app.netlify.com/drop**
2. **Drag your entire folder** onto the page
3. Done. You get a URL like `https://random-name-123.netlify.app`
4. (Optional) Click "Site settings" > "Change site name" to pick something like `ow-companion`
5. Share the URL with your friends

**To update later:** Just drag the folder again. It overwrites the old version.

---

## Option B: Deploy to GitHub Pages (free, more control)

This is worth learning — every project you build will use this flow.

### First time setup (one time only)

1. Go to **https://github.com** and sign up (free)
2. Click the **+** in the top right > **New repository**
3. Name it `ow-companion`
4. Make it **Public**
5. Check **"Add a README file"**
6. Click **Create repository**

### Upload your files

1. On your new repo page, click **"Add file"** > **"Upload files"**
2. Drag all 5 files from your folder into the upload area
3. Click **"Commit changes"**

### Turn on GitHub Pages

1. Go to your repo's **Settings** tab
2. Scroll down to **Pages** in the left sidebar
3. Under "Source" select **main** branch, folder **/ (root)**
4. Click **Save**
5. Wait 1-2 minutes. Your site is live at:
   `https://YOUR-USERNAME.github.io/ow-companion`

**To update later:** Upload new files the same way. Changes go live in ~1 minute.

---

## How friends install it on their phone

Once it's hosted at a URL:

### iPhone (Safari)
1. Open the URL in Safari
2. Tap the **Share button** (square with arrow)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add** — it appears as an app icon

### Android (Chrome)
1. Open the URL in Chrome
2. Tap the **three dots menu** (top right)
3. Tap **"Add to Home Screen"** or **"Install app"**
4. Tap **Install** — it appears as an app icon

The app now opens fullscreen (no browser bar), works offline, and feels like a native app.

---

## Updating the app

When a new Overwatch patch drops:
1. Edit `index.html` in a text editor (or ask Claude to update it)
2. Re-upload to Netlify (drag) or GitHub (upload)
3. Everyone with the URL automatically gets the update next time they open it

The service worker caches the old version for offline use. Users may need to close and reopen the app to get the latest version.
