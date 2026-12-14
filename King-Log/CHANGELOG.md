# Changelog

All notable changes to KingLog. Versions follow `MAJOR.MINOR.PATCH`; the Android `versionCode` goes up by one for every build you ship.
Only the latest version is kept here. Earlier versions are in git history, and the in-app list of every version is `core/Changelog.kt` (About ▸ Changelog). Install notes and pre-release reminders for this build are in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## [2.7.0] (versionCode 19): 2026-12-13

### Added
- **Backup of the app settings**: every backup now also writes `kinglog_settings.json` (pure `backup/SettingsFile.kt`; values from `Prefs.exportSettings()`): theme, accent, custom background, finance mode, layout, Home in black and white, parts shown on Home and saved to Drive, screenshot blocking, backup reminder, vehicle/card reminder choices, own station / fuel type names and stars. No data, no lock, no keys, no account, notifications on/off left out. Plain JSON on purpose (no secrets). `BackupPart.SETTINGS`; the manifest has `counts.settings`; `BackupSet.isEmpty` ignores the manifest and settings file, so settings alone never create a backup. Restore lists **App settings** as a part (`RestoreService.applySettings` → `Prefs.importSettings`, unknown or wrong-typed values skipped). Older backups simply have no settings file.
- **What goes to Drive** (Settings ▸ Backup & restore ▸ Google Drive): a switch for Finance (with the EMI plan), Vault and Fuel Log, at least one always on (`Prefs.driveParts`, `HomeParts` bits, `BackupTargets.driveParts`). Used by the weekly/monthly Drive job and by Back up now; the phone and the chosen folder always get all parts. The Drive folder then holds only the chosen files plus settings and manifest. A readable Vault or Finance JSON was **not** added: those stay encrypted `.klb` files.
- **First start asks which parts you will use** (Home dialog, only when there is no data yet; `Prefs.partsAsked`, cleared by *Reset everything*).
- **Settings ▸ Parts of King Log**: a switch each for Finance, Vault and Fuel Log; up to two can be hidden, the last shown one can't (its switch is greyed). State is one number in the preferences (`home_parts`, bits in pure `core/HomeParts.kt`), default all three, reset by *Reset settings to default*, never empty (a damaged value shows everything). Home hides the card and the quick button of a hidden part (the Finance "planned month" nudge too); Vault and Fuel Log fill the row when only one is shown; the icon shortcuts of a hidden part leave you on Home. Hiding changes only what is shown: data, backups, restore and reminders are untouched. `ToggleRow` got an `enabled` parameter.
- **Add vehicle ▸ Make, Model, Year** are drop-downs (new `ui/fuel/ListDropdown.kt`, list data in pure `core/VehicleCatalog.kt`). Make lists the bike or car brands for the chosen Type (changing Type clears a listed make that does not fit); Model lists that make's models and is disabled until a make is chosen (changing the make clears the model); Year lists next year down to 1990. Every list has *Clear* and, for make and model, *Other…* to type a name; text saved earlier is shown as it is. No database change.
- **Add fill-up ▸ Station** is a drop-down (new `ui/fuel/PickField.kt`): the main fuel brands in India, the person's own names (with *Add your own*, a pump icon, a cross to remove) and a star on every row. Starred names are listed first, then own names, then the built-in ones. *Clear* empties the field. Free text saved earlier is still shown.
- **Add fill-up ▸ Fuel type** (new, above Notes): Normal, E20, XP95, XP99, XP100, Power 95/99/100, Speed 97, V-Power, Diesel, Premium Diesel, CNG, plus own names and stars, the same way. It is stored in the existing fuel brand field of the fill-up (no database change, exports and backups unchanged); the *Fuel brand* box under *More details* is gone, and that section now reads *octane, missed fill*.
- The lists, ordering and rules are pure `core/FuelPicks.kt`; `data/PickLists.kt` keeps the own names and stars in the preferences (`pick_station_*`, `pick_fueltype_*`). They stay on the phone, are not part of backups and are not reset by *Reset settings to default*.
- **Settings ▸ Testing ▸ Keep screen on** (shown while `Config.SHOW_KEEP_SCREEN_ON_OPTION` is true): sets `FLAG_KEEP_SCREEN_ON` on the window. The state is `core/SessionFlags.kt`, in memory only, so it is off after every fresh start; the flag is cleared when the activity stops or the screen leaves the composition, and set again on start while the switch is on.
- About ▸ Changelog 2.7.0 entry; FAQ *How do the Station and Fuel type lists work…* (99 answers); `privacy-policy.html` ("Last updated 13 December 2026") describes the settings file and lists the own names and stars under Preferences.

### Removed (files to delete)
- None. If you have not deleted them yet (2.4.0): `ui/settings/CreditsScreen.kt`, `AppsMarquee.kt`, `CreditsDialog.kt`, `TeamApps.kt`.

### Tests
- 262 unit tests pass (250 before): new `FuelPicksTest` (12: built-in names, cleaning, adding, duplicates, ordering with stars, saving and loading, badge letters, the keep-screen switch starts off). `tools/runtests.sh` now also puts the coroutines jar on the classpath. The new screens were not run (no Android SDK here).

## Roadmap (not built; decide when you want them)
- [ ] Vault ▸ Notes tab (a Notes tab only; or with import from .txt / .sdocx files and a review screen; or either plus a per-vehicle service checklist).
- [ ] Live fuel price in the Fuel Log (each person's own API key, or a daily file from your site).
- [ ] Optional password-protected Excel export for the EMI plan.
- [ ] Optional auto-wipe after many failed unlocks.
- [ ] Optional 2-step sign-in add-on.
- [ ] Encrypt the Fuel database too (SQLCipher) if it ever holds more than vehicle data.
- [ ] Excel / CSV export of Finance months (the Vault stays encrypted-backup only, by design).
