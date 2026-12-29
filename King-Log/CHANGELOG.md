# Changelog

All notable changes to KingLog. Versions follow `MAJOR.MINOR.PATCH`; the Android `versionCode` goes up by one for every build you ship.
Only the latest version is kept here. Earlier versions are in git history, and the in-app list of every version is `core/Changelog.kt` (About ▸ Changelog). Install notes and pre-release reminders for this build are in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## [2.8.1] (versionCode 22): 2026-12-28

### Changed
- **One look for every pop-up** (new `ui/components/KLPopups.kt`): pitch black fill (`dialogBgColor()`; the theme surface on the White theme), 1 dp white outline (black on White), 24 dp corners. `AlertDialog` and `DatePickerDialog` there have the same call shape as Material's, and every screen now imports them instead; drop-down menus use `KLDropdownMenu`; the two bottom sheets use `SheetShape` + `sheetEdgeModifier()`. `KLDialog` got an `edge` parameter (side margin).
- **No broken text in pop-ups:** titles use `DialogTitle` (one line, 20 sp shrinking to 12 sp); the notice pop-ups (Exit, Update) use `FitText` for title, message and both buttons (shrink instead of wrapping). Long explanations inside forms still wrap at spaces, and scroll if tall.
- **Exit pop-up text:** title *Exit App?*, message *Are you sure you want to close the application?*, buttons *No, Stay* / *Yes, Exit*. `ExitDialog(onStay, onExit)` no longer takes the app name. Back pressed again while it shows closes the app (unchanged from 2.7.0).
- *Update available* message shortened to *A newer version is on Google Play.*
- Version 2.8.1 / versionCode 22 (2.8.0 went out as code 21; the in-app history now says 21).

### Removed (files to delete)
- None.

## Roadmap (not built; decide when you want them)
- [ ] Vault ▸ Notes tab (a Notes tab only; or with import from .txt / .sdocx files and a review screen; or either plus a per-vehicle service checklist).
- [ ] Live fuel price in the Fuel Log (each person's own API key, or a daily file from your site).
- [ ] Optional password-protected Excel export for the EMI plan.
- [ ] Optional auto-wipe after many failed unlocks.
- [ ] Optional 2-step sign-in add-on.
- [ ] Encrypt the Fuel database too (SQLCipher) if it ever holds more than vehicle data.
- [ ] Excel / CSV export of Finance months (the Vault stays encrypted-backup only, by design).
