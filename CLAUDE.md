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
- Three sample fields (corn, soybean, winter wheat across New Year) use synthetic weather and are labelled as samples.
- The same page is also published as a claude.ai artifact for preview; artifact pages block outside fetches, so live weather only works on the hosted address or a local file.

## Architecture
1. **Data:** Open-Meteo forecast API (`past_days` up to 92, 16-day forecast) + archive API (season history and a 10-year normal). ZIP via zippopotam.us; addresses via Nominatim, falling back to Open-Meteo geocoding; `lat, lon` text works offline.
2. **Model (`run()` in `index.html`):** daily GDD → stage thresholds (scaled by maturity, planting delay and the user's field check) → FAO-56 single-Kc water balance with growing roots, Ks stress, p adjustment and SCS curve-number runoff.
3. **Projection:** past days use recorded weather, the next 16 days the forecast, later days the 10-year daily normal. Dates from normals show with `~` and striped bars.

## Method Notes (see SOURCES.md for full references)
- Corn: Ohio State AGF-0101 stage table (black layer 2,650 GDD for ~108 RM), ±25 GDD per RM day, minus 6.8 GDD per day planted after May 1 (Nielsen et al., 2002, max 45 days).
- Soybean: GDD thresholds are rough because flowering is photoperiod-driven; reproductive stages scale 7% per maturity group from MG 2.5.
- Spring wheat: NDSU (180 GDD emergence, ~140 per leaf, ~2,400 to maturity).
- Winter wheat: fall stages from planting (Virginia Coop. Ext. 424-004); spring stages from Jan 1 GDD. Jointing/heading follow the Kansas Mesonet 35%/57% rule with maturity at 2,700 GDD (calibrated to central Kansas dates); still the least certain numbers in the app.
- Cotton: DD60 (no cap) from Oklahoma State (Kerby 1987, Oosterhuis 1990); cutout point estimated at ~1,425.
- Grain sorghum: USDA FAS / Vanderlip & Reeves 1972 °C thresholds converted to °F (base 50, cap 86); GS3/GS4/GS6 from Texas B-6137 (mean of short and long hybrids).
- Alfalfa: base 41; first cut 725 GDD (UMN), later cuts by the chosen day interval; Kc by days since cutting (FAO-56 cutting cycle). Fall-rest warning 6 weeks before median killing freeze.
- Rice: Arkansas DD50 (cap Tmax 94, Tmin 70); stage targets converted from FSA2124 day counts; flooded so the bucket is held full from tillering to drain.
- Peanut: base 56, cap 95, Virginia maturity 2,675 (NCSU); R-stage GDDs spread across that (estimates).
- Potato: AWDN table (base 45, cap 97) from emergence + ~350 GDD planting to emergence; harvest = vines yellowing + 21 days.
- Sugar beet: AWDN table (base 50, cap 86) + ~120 GDD planting to emergence.
- Barley: spring wheat (NDSU) values less 5%.
- Summer crops stop projecting at the median first 28 °F freeze.
- Soils: Saxton & Rawls (2006) Table 3 (2.5% OM), same values as Irrigation Dashboard and Turf Dashboard (v0.3.2; keep all three in step). "My own numbers" (`soil:'own'`, `f.tex={sa,cl,om,hg,src,note}`) uses the Saxton & Rawls equations via `soilOf()`; the form's Web Soil Survey button calls Soil Data Access (`wssLookup()`). The `soilOf`/`texClass`/`srWater` block is shared word-for-word with Turf and Irrigation Dashboard; hydrologic group by texture from TR-55 App. A.
- Pests and disease: every `pest` job shares one gantt row (numbered red bars plus a red note per item). Windows are stage-based only; no humidity or leaf-wetness risk model yet.
- Regional pests (v0.3.0): an optional 7th element on a `pest` act is a region list (`RG` keys like `cb,cp` and/or state codes like `MN`); empty means everywhere. `stateOf()` uses the State menu (`f.st`), then the geocoder's state (`f.ast`), then the place name, then the nearest state center. Hidden pests are counted under the row with a Show them link (`ST.allPests`). Sources for each regional item are in SOURCES.md.
- Application records (v0.3.0): `#records` page, stored in `ST.apps` inside `cwfb-v1` (each record keeps a copy of the field name so it survives field deletion). CSV export guards against spreadsheet formulas. REI/PHI notes show in the Jobs box. The region and records code is shared word-for-word with Turf Dashboard; change both together.

## Versioning
- Same scheme as Irrigation-Dashboard: `vMAJOR.MIDDLE.MINOR`. Version string lives in two places, bump together: `README.md` title and the footer line in `index.html` ("Crop Dashboard vX.Y.Z").
- When `index.html` changes in a way that matters offline, also bump the cache name `fieldbook-vN` in `sw.js` so installed apps pick it up.
- Current: **v0.3.2** live on `main`; **v0.3.3** ("How to use this app" training video at the bottom of the page, `video/crop-training.mp4`, `sw.js` skips `.mp4`; `[hidden]` CSS fix for the own-soil box) in development on branch `claude/project-thread-y6hxtf`. When the app changes, re-record the affected video chapters. App display name is "Crop Dashboard". Dec 2026: the owner renamed the repo from `field-book` to `Crop-Dashboard`, so the live address moved to https://lkdreiling.github.io/Crop-Dashboard/ (GitHub does not redirect Pages after a rename; installed copies of the old address must be reinstalled, but saved fields carry over because the site origin is unchanged).

## Git / Push Workflow
- The owner pushes with **GitHub Desktop** (no separate Git on PATH), same as Irrigation-Dashboard.
- `main` is the deploy branch: pushing to `main` updates the live app. Work on version branches (`v0.1`, `v0.2`, ...) and confirm with the owner before pushing to `main`.

## Runtime Notes
- Keep it simple for non-technical users: plain words, imperial units, every number explained.
- Values from APIs are inserted as text (escaped), never as HTML.
- Product labels always win over app herbicide/fungicide windows; the app says so.
