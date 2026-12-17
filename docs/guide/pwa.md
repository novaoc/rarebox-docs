# PWA & Offline

Rarebox is a Progressive Web App (PWA) — it can be installed on your device, runs as a standalone app without browser chrome, and lets you use saved shelves once the app shell has been cached.

## Android

Chrome shows a native install prompt via the `beforeinstallprompt` event. You'll see a banner or an install button in the app UI. Tap it and the app installs to your home screen.

If the prompt doesn't appear, you can install manually: Chrome menu (⋮) → "Add to Home Screen" or "Install app."

## iOS

iOS doesn't support programmatic install prompts, so Rarebox shows a step-by-step guide modal:

1. Open [rarebox.io](https://rarebox.io) in **Safari** (not Chrome — iOS Chrome can't install PWAs)
2. Tap the **Share** button (square with arrow)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add**

## After Installation

- The app runs in standalone mode — no URL bar, no browser tabs
- The install prompt hides automatically once installed (detected via `display-mode: standalone` media query)
- If you dismiss the install prompt, Rarebox remembers your choice in localStorage and won't ask again

## Updates

PWA updates happen automatically in the background. When Rarebox deploys a new version, your installed app will pick it up on the next launch — no manual update needed.

## Offline Support

After the service worker has cached the app shell, you can open Rarebox and use
your saved shelves offline. Shelves, decks, wantlists, saved shops, and other
local records don’t require an account. Cached catalog results and images
can still be available. Artwork that hasn’t loaded may appear as a named
card sleeve instead of a broken image.

### What needs a connection

- Refreshing prices or fetching history that isn’t already on the device.
- Searching or browsing catalog data you haven’t downloaded.
- Loading uncached images and the scanner’s resources when they aren’t already available.
- Fetching new tournament deck snapshots, opening TinyURL booth links, or using a remote booth display over the relay.

Back up your data before clearing browser storage. The app cache and the
collection are separate: reinstalling the app shell is not a way to recover
deleted shelves. See [Backup & Transfer](/guide/backup-and-transfer).

### Implementation notes

The service worker is generated at build time (`scripts/sw-template.js` + a Vite plugin) with the precache manifest injected. Navigations are **network-first** with the cached shell as fallback — so fresh deploys always win when you're online, and updates roll out on the next launch. Hashed assets are cache-first (immutable). Price and search API calls are never intercepted — live data is never served stale. Cross-origin card images are re-requested with CORS where the CDN allows it and skipped otherwise, because opaque responses carry a ~7 MB storage-quota penalty each in Chromium.
