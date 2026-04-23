# RIFTAWAY — PWA Setup Guide

## Files in this package
```
riftaway-pwa/
├── index.html       ← main app
├── manifest.json    ← PWA metadata (name, icon, colors)
├── sw.js            ← service worker (offline + caching)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## Option A — GitHub Pages (free, recommended)
1. Create a free account at github.com
2. New repository → name it `riftaway` → set to Public
3. Upload all files (drag & drop in the browser, keeping the `icons/` folder)
4. Go to Settings → Pages → Source: main branch → Save
5. Your app lives at: `https://YOUR-USERNAME.github.io/riftaway`
6. Open that URL on your iPad in Safari
7. Tap Share → Add to Home Screen → Done
8. Launch from your home screen — full screen, no browser chrome

## Option B — Any static host
Upload all files to Netlify, Vercel, or any web server.
The app must be served over HTTPS for the service worker to activate.

## Option C — Local network (no internet needed at show)
Run a local server on a laptop on the same WiFi as your tablet:
```
cd riftaway-pwa
python3 -m http.server 8080
```
Then open `http://YOUR-LAPTOP-IP:8080` on the iPad.
Note: service worker won't activate over plain HTTP (but the app still works).

## Loading your audio
**All at once:** Tap "↑ LOAD ALL AUDIO" and select all 24 WAV files.
Name them `01_TwinMasks.wav`, `02_LiveLife.wav` etc. — they load in alphabetical order.

**One at a time:** Tap any block → ♪ Audio → choose file.

## Persistence
Audio and images are stored in IndexedDB on the device.
They survive app restarts, browser closes, and device reboots.
Only a manual "Clear All" or clearing Safari site data removes them.

## Performance tips
- Load in landscape mode for the 6×4 grid layout
- Enable airplane mode before going onstage (no notifications)
- Set auto-lock to Never in iPad Settings → Display & Brightness
- Tap a block to open its menu; use ▶ Play inside the menu to preview
