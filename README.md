# infinite scroll mediawall

An infinite canvas photodump — drag to explore, scroll to pan. Anyone can add their own photos and text locally, change the colours, and download a personal copy of the whole wall.

**Live site →** [m4h33n7.github.io/Infinite-scroll-mediawall](https://m4h33n7.github.io/Infinite-scroll-mediawall/)

---

## What it does

| Feature | Details |
|---|---|
| **Infinite canvas** | Drag, scroll, or use a trackpad to pan around |
| **Add photos** | Pick any image from your device — it stays local, nothing is uploaded |
| **Add text** | Write cards with an optional sub-caption |
| **Colour pickers** | Change the background and text colour live |
| **↓ save page** | Download a self-contained HTML file with everything baked in |
| **↗ share** | Opens the native share sheet on mobile; copies the link on desktop |
| **Install as app** | Tap "Add to Home Screen" on iPhone/Android for an app-like icon |

No backend. No sign-in. No data ever leaves your device.

---

## Sharing with friends

The live GitHub Pages URL works on any phone browser — just send:

```
https://m4h33n7.github.io/Infinite-scroll-mediawall/
```

Tap **↗ share** on the site to copy the link or use your phone's native share sheet.

To share a *personalised* version (with your own photos added), hit **↓ save** to download the HTML, then send that file directly.

---

## Add to Home Screen (mobile)

**iPhone / Safari:**
1. Open the site in Safari
2. Tap the Share button (box with arrow)
3. Tap "Add to Home Screen"

**Android / Chrome:**
1. Open the site in Chrome
2. Tap the three-dot menu
3. Tap "Add to Home screen" or "Install app"

---

## Customising the defaults

The placeholder content visible on first load lives in the `DEFAULTS` array near the top of `index.html`. Replace the `ph('#colour')` SVG placeholders with your own base64-encoded images or swap in real photo URLs.

---

## Tech

- Vanilla HTML / CSS / JS — no build step, no framework
- GitHub Pages — hosting
- Web Share API — native mobile sharing
- FileReader API — local image encoding (no upload)
- Web App Manifest — "Add to Home Screen" support
