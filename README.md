# Safar Dilli

Offline-ready PWA for Delhi Metro routes, fare estimates, platforms, and an interactive SVG map.

## Data Sources & Authenticity
- **Timetable & Segment Distances (`SEG`, `FL`):** Based on OTD Delhi (`India_GTFS`, 2025-era snapshot). Verify live peak/off-peak frequencies at the station.
- **Lines & Stations (`L`, `HI`):** Community/Wikipedia-derived lists; cross-check new Phase-IV openings and extensions with DMRC (`delhimetrorail.com`).
- **Fares (`fares`):** Distance-slab estimates with Sunday/holiday adjustments. Airport Express, Aqua Line, and Rapid Metro require separate tickets.
- **Official Links:** DMRC Smart Card (`dmrcsmartcard.com`), DMRC WhatsApp ticketing (`+91 96508 55800`), and CISF prohibited items PDF.

## Upgrades in This Build
- Header logo (Option 4: Route Pin & Train) plus regenerated `icon-192.png` and `icon-512.png`.
- Auto-fitting 2-line route title (`fitRouteTitle`) to prevent awkward wrapping on long station names.
- Pink Line loop bug fix, station search auto-focus & aliases (`NDLS`, `CP`, `IGI`, `HUDA`, etc.), interactive map mouse-wheel zoom, and distance/CO₂ metrics.
- Service worker cache bumped to `safar-v2` with automatic cleanup of older caches.
