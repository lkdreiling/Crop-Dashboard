# Crop Dashboard — TODO / Backlog

Running list of fixes, features, and edits we're working through. Check items off as they ship; add new ones anytime (the owner can edit this directly, or hand items to Claude to add).

**Numbering:** item numbers are permanent IDs, assigned once at creation and never reused or renumbered. When something is completed, its line moves down to the ✅ Completed section at the bottom but keeps its original number. New items always get the next unused number (highest number anywhere on this page, +1) — not a recount of the open list.

---

- [ ] 1. 📚 Check methods against the owner's books
  - **Goal:** Cite Kirkham (3rd ed.) by page for field capacity, wilting point, ET and water-and-yield, and add any other books or papers the owner supplies.
- [ ] 2. 🌱 Soybean staging by photoperiod
  - **Goal:** Replace rough GDD-only soybean stages with a photothermal model (e.g. SoySim, Setiyono et al. 2007).
  - **Crucial Question:** How much better is it than GDD plus the in-field check?
- [ ] 3. 🌾 Validate winter wheat spring targets
  - **Goal:** Compare the Jan 1 GDD targets with Kansas/Nebraska/Oklahoma staging data and adjust.
  - **Progress (v0.2.3):** Re-set to the Kansas Mesonet 35%/57% rule; still needs checking against field-observed dates outside central Kansas.
- [ ] 4. 🗺️ Soil lookup from location
  - **Goal:** Suggest the soil texture from USDA SSURGO for the field's location instead of asking.
- [ ] 5. 💾 Backup and restore
  - **Goal:** Export and import fields and irrigation logs as a file, like the Irrigation Dashboard's JSON ledgers.
- [ ] 8. 🌻 Even more crops
  - **Goal:** Sunflower, dry beans, canola, oats, silage corn as needed.
- [ ] 9. 🔎 Firm up estimated stages
  - **Goal:** Replace the interpolated stage targets listed in SOURCES.md (cotton cutout, rice, peanut, barley) with published tables. Sorghum done in v0.2.3 (Texas B-6137).
- [ ] 11. 🍄 Weather-driven disease risk
  - **Goal:** Pull hourly humidity and dew point and add risk ratings (e.g. late blight severity values, head scab risk, Cercospora DIV) on top of the stage-based pest windows.
- [ ] 12. 🗺️ Finer pest regions
  - **Goal:** Split big states (Texas, California, Nebraska east and west) and use county or climate zone instead of state for regional pests.
- [ ] 7. 🌬️ FAO-56 Kc climate adjustment
  - **Goal:** Adjust mid- and late-season Kc for wind and minimum humidity.

---

## ✅ Completed

- [x] 6. 🌽 More crops: cotton, grain sorghum, alfalfa, rice, barley, peanut, potato, sugar beet (v0.2.0).
- [x] 13. 🧾 Application records page (CSV export, print, REI and PHI reminders) and regional pest lists by state from extension guides (v0.3.0).
- [x] 10. 🎚️ Date slider drives every section, stays on screen, and spans the whole season across New Year (v0.2.0).
