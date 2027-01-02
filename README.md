# Safar Dilli — Auto-Updating Delhi Metro PWA

Fast, offline-first Delhi Metro route finder with automatic background data sync via `metro-data.json` and GitHub Actions.

## Upgrades Included
- **Auto Data Sync (`metro-data.json`):** App loads cached data instantly for zero-lag offline use, then silently fetches the latest `metro-data.json` (`cache: "no-store"`) and updates fares/lines/notes without touching `index.html`.
- **Interactive Data Badge:** Tap the `Data: ... ✓` pill in the home header to force a live refresh anytime.
- **GitHub Actions Auto-Update (`.github/workflows/auto-update-data.yml`):** Weekly scheduled workflow ready to plug into your DMRC/GTFS parser.
- **Service Worker `safar-v3`:** Network-first caching specifically for `metro-data.json` plus automatic old-cache cleanup.
- **UI Polish:** Option 4 (Route Pin & Train) inline SVG logo, matching `icon-192.png` / `icon-512.png`, 2-line auto-fitting route header (`fitRouteTitle`), station aliases (`NDLS`, `CP`, `IGI`, `HUDA`), and CO₂/distance stats.

## Repo Layout (keep files at root)
- `index.html`
- `metro-data.json`
- `sw.js`
- `manifest.webmanifest`
- `icon-192.png`
- `icon-512.png`
- `.github/workflows/auto-update-data.yml`
