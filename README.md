# 🌾 Crop Dashboard v0.3.2

Crop Dashboard (formerly the Crop & Water Field Book) is a farmer-friendly web app. It shows where a crop is in its growth (from growing degree days and variety maturity) and how much water is left in the root zone (from soil texture and local weather). It also gives dated windows for the jobs that matter: stand counts, herbicide, side-dress nitrogen, scouting, fungicide, irrigation and harvest.

## 🚀 Quick Start (Web App)

Open **https://lkdreiling.github.io/Crop-Dashboard/** in any browser.

1. **Add a field:** tap **New field**, then pick a crop (corn, soybean, winter wheat, spring wheat, barley, cotton, grain sorghum, alfalfa, rice, peanut, potato or sugar beet), maturity, planting date, ZIP code or address, and soil texture.
2. **Read the page:** the current stage, the soil-water tank, the jobs due in the next 10 days, the season calendar, the water balance chart and the 7-day weather table.
3. **Slide through the season:** the date slider stays at the top of the screen and drives every section. It runs from planting to harvest, across New Year for fall-planted wheat. Past dates use recorded weather, the next 16 days the forecast, and later dates normal weather.
4. **Tune it:** log irrigation as you apply it, and enter a stage you saw in the field so the dates match your variety and ground.
5. **Keep application records:** tap **Records** at the top to log a spray, fertilizer or other application (date, field, product, EPA number, rate, area, REI, PHI, applicator, weather, notes). Totals are worked out for you, the field page reminds you when people can go back in and the earliest harvest date, and **Download CSV** or **Print** gives you a copy for your files.

Your fields are stored only in the browser on that device. Nothing is sent to a server except weather and location lookups.

### 📱 Install as an app

* **iPhone (Safari):** Share, then **Add to Home Screen**.
* **Android (Chrome):** ⋮ menu, then **Add to Home screen** (or **Install app**).
* **Windows taskbar (Edge):** … menu, then **Apps**, then **Install this site as an app**. Right-click the icon in the taskbar and choose **Pin to taskbar**. In Chrome: ⋮ menu, then **Cast, save, and share**, then **Install page as app**.

Once installed, the app opens in its own window, works offline for viewing, and refreshes the weather when online.

## 🛠️ How it Works

* **Weather Engine:** daily high and low temperature, rain and FAO-56 reference ET from Open-Meteo (ERA5 history, 16-day forecast, and a 10-year normal for projections). No API key is needed.
* **Crop Stage:** growing degree days from planting (86/50 °F for corn and soybean, base 32 °F capped at 86 °F for wheat), matched to university growth-stage tables. Corn is scaled by hybrid relative maturity and planting delay.
* **Soil Water Checkbook:** FAO-56 root-zone depletion each day: rain (less curve-number runoff) plus irrigation, minus crop water use (ET0 × Kc × stress factor). Water above field capacity drains away and is not banked.
* **Job Windows:** each one is tied to crop stage and cites its peer-reviewed or extension source in the app. See `SOURCES.md`.
* **Regional Pests:** the state comes from the field's location (or the State menu) and picks an extension region (Corn Belt, Central Plains, Southeast and so on). The red pest row shows only the pests that region's land-grant guides call out, with a link to show the rest.

## 📂 Project Structure

* `index.html`: the whole app (layout, crop and soil tables, weather, calculations).
* `manifest.webmanifest`, `sw.js`, `icon-*.png`: what makes it installable and usable offline.
* `run_field_book.bat`: opens the app from a downloaded copy of this folder on Windows.
* `Misc/field-book.ico`: Windows icon.
* `SOURCES.md`: references and methods. `TODO.md`: backlog. `CLAUDE.md`: working notes for Claude.

## 🌐 Hosting

GitHub Pages serves the `main` branch root. Pushing to `main` updates the live app within a minute or two.

## 💻 Alternative Local Use (Optional)

Download this repository as a ZIP, extract it, and double-click `run_field_book.bat` (or `index.html`). Live weather works when opened from a file, but the install-as-app option needs the hosted address.
