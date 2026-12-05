# Changelog

All notable changes to KingLog. Versions follow `MAJOR.MINOR.PATCH`; the Android `versionCode` goes up by one for every build you ship.
Only the latest version is kept here. Earlier versions are in git history, and the in-app list of every version is `core/Changelog.kt` (About ▸ Changelog). Install notes and pre-release reminders for this build are in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## [2.5.0] (versionCode 17): 2026-12-03

### Added
- **The Fuel Log remembers its two filters.** *Type* (All / Bikes / Cars) and *Vehicle* are saved in `Prefs` (`fuel_filter_type`, `fuel_filter_vehicle`; `Prefs.fuelType`, `fuelVehicle`, `setFuelFilter`) every time the person picks one, and read again when the Fuel Log opens, also after the app was closed. Records and Stats share the choice, as before.
  - A saved choice is checked against today's vehicles by the new pure `FuelFilter.resolve`: a vehicle that was deleted, a vehicle that is not of the chosen type, or a type nobody owns any more shows as *All*. Nothing is written back by that check, so a slow first load of the vehicle list cannot wipe the saved choice.
  - Choosing a different Type still sets Vehicle to All. *Reset settings to default* (and *Reset everything*) set both back to All. Like the other settings, the filters are not part of backups.
- **Stats ▸ Export PDF.** A button under the All / 3M / 6M / 12M chips builds an A4 PDF of what the Stats tab shows for the current Type, Vehicle and period: title with the three filters and the date, total spent (with the this-month line), six tiles, Bikes vs Cars, monthly spend (stacked by vehicle, twelve months to a row), mileage and cost-per-km trends, and *Where the money went* (donut, bars and a table with a total row). White pages, dark text, page numbers; no list of fill-ups (the Excel export has those).
  - New pure `domain/FuelReport.kt` (the numbers, from the same `FuelCalc` calls as the Stats tab) and `domain/FuelPdfLayout.kt` (what goes where on each page, with a text-width function passed in). New `backup/FuelPdf.kt` replays the result on Android's `PdfDocument`: no library, no permission, no internet, no Gradle sync. `Exporter.fuelStatsPdf` names the file `KingLog_Fuel_Stats_<date>.pdf`.
  - Same flow as the other exports: Save-as screen, then the *File saved* box, which now has **Open** (an `ACTION_VIEW` of the cached copy through the existing FileProvider, with a read grant) next to **Share** and **Done**; Open is shown for PDFs only. A phone without a PDF app gets a message pointing to Share.
  - `FuelStats.kt` now uses `FuelReport.monthCompareText` for the this-month line, so the screen and the PDF always say the same thing.
- About ▸ Changelog has a 2.5.0 entry on top. FAQ: new *Can I save my Fuel stats as a PDF?*, and the answers about the filters, the Stats and Reset were extended (95 answers, regenerated `FaqData.kt` / `faq.html`). `privacy-policy.html` ("Last updated 3 December 2026"; `LegalData.kt` regenerated) lists the remembered filter under Preferences and mentions the PDF under Exports. `index.html` and the store text say 2.5.0.

### Removed (files to delete)
- None new. If you have not deleted them yet (2.4.0): `ui/settings/CreditsScreen.kt`, `ui/settings/AppsMarquee.kt`, `ui/settings/CreditsDialog.kt`, `ui/settings/TeamApps.kt`.

### Tests
- 250 unit tests pass (216 before): `FuelFilterTest` +7 (the saved-choice rules), new `FuelReportTest` (12: numbers match `FuelCalc`, months and stacking, bikes vs cars, range, empty range, trends with gaps, wording) and `FuelPdfLayoutTest` (15: every page element inside the page, section order, footers, long names, 60 months over several pages, empty range, axis ticks). The Android drawing code (`FuelPdf.kt`) and the new button and dialog code were not run (no Android SDK here); the pages were also rendered to images with Roboto metrics to check the look.

## Roadmap (not built; decide when you want them)
- [ ] Vault ▸ Notes tab (a Notes tab only; or with import from .txt / .sdocx files and a review screen; or either plus a per-vehicle service checklist).
- [ ] Live fuel price in the Fuel Log (each person's own API key, or a daily file from your site).
- [ ] Optional password-protected Excel export for the EMI plan.
- [ ] Optional auto-wipe after many failed unlocks.
- [ ] Optional 2-step sign-in add-on.
- [ ] Encrypt the Fuel database too (SQLCipher) if it ever holds more than vehicle data.
- [ ] Excel / CSV export of Finance months (the Vault stays encrypted-backup only, by design).
