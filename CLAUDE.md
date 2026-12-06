# CLAUDE Working Notes

## Project Goal
A crop tracker for farmers that shows growth stage from GDD and variety, a daily soil water balance from soil texture and local weather, and dated windows for farm jobs. Grounded in peer-reviewed research and books the owner supplies (core: Kirkham, *Principles of Soil and Plant Water Relations*, 3rd ed., 2023). The owner does not code; Claude owns the design and build.

## Current Workspace
- Whole app: `index.html` (one file: HTML, CSS and JavaScript, no build step, no libraries).
- Install/offline: `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-180.png`.
- Windows launcher for a local copy: `run_field_book.bat`.

## Current State
- Hosted on **GitHub Pages** from `main` (root). Free Pages needs the repo to be public.
- No server, no accounts, no database. Fields, irrigation logs and field checks live in the browser's `localStorage` (`cwfb-v1`); weather is cached per field (`cwfb-wx-<id>`) and refreshed once a day.
- Two sample fields (corn, soybean) use synthetic weather and are labelled as samples.
- The same page is also published as a claude.ai artifact for preview; artifact pages block outside fetches, so live weather only works on the hosted address or a local file.

## Architecture
1. **Data:** Open-Meteo forecast API (`past_days` up to 92, 16-day forecast) + archive API (season history and a 10-year normal). ZIP via zippopotam.us; addresses via Nominatim, falling back to Open-Meteo geocoding; `lat, lon` text works offline.
2. **Model (`run()` in `index.html`):** daily GDD → stage thresholds (scaled by maturity, planting delay and the user's field check) → FAO-56 single-Kc water balance with growing roots, Ks stress, p adjustment and SCS curve-number runoff.
3. **Projection:** past days use recorded weather, the next 16 days the forecast, later days the 10-year daily normal. Dates from normals show with `~` and striped bars.

## Method Notes (see SOURCES.md for full references)
- Corn: Ohio State AGF-0101 stage table (black layer 2,650 GDD for ~108 RM), ±25 GDD per RM day, minus 6.8 GDD per day planted after May 1 (Nielsen et al., 2002, max 45 days).
- Soybean: GDD thresholds are rough because flowering is photoperiod-driven; reproductive stages scale 7% per maturity group from MG 2.5.
- Spring wheat: NDSU (180 GDD emergence, ~140 per leaf, ~2,400 to maturity).
- Winter wheat: fall stages from planting (Virginia Coop. Ext. 424-004); spring stages from Jan 1 GDD. The Jan 1 targets are Claude's estimates from leaf intervals and Great Plains timing, the least certain numbers in the app.
- Soils: FAO-56 Table 19 midpoints; clay loam from Saxton & Rawls (2006).

## Versioning
- Same scheme as Irrigation-Dashboard: `vMAJOR.MIDDLE.MINOR`. Version string lives in two places, bump together: `README.md` title and the footer line in `index.html` ("Crop &amp; Water Field Book vX.Y.Z").
- When `index.html` changes in a way that matters offline, also bump the cache name `fieldbook-vN` in `sw.js` so installed apps pick it up.
- Current: **v0.1.0**.

## Git / Push Workflow
- The owner pushes with **GitHub Desktop** (no separate Git on PATH), same as Irrigation-Dashboard.
- `main` is the deploy branch: pushing to `main` updates the live app. Work on version branches (`v0.1`, `v0.2`, ...) and confirm with the owner before pushing to `main`.

## Runtime Notes
- Keep it simple for non-technical users: plain words, imperial units, every number explained.
- Values from APIs are inserted as text (escaped), never as HTML.
- Product labels always win over app herbicide/fungicide windows; the app says so.
