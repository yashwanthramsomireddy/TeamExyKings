# Changelog

All notable changes to KingLog. Versions follow `MAJOR.MINOR.PATCH`; the Android `versionCode` goes up by one for every build you ship.
Only the latest version is kept here. Earlier versions are in git history, and the in-app list of every version is `core/Changelog.kt` (About ▸ Changelog). Install notes and pre-release reminders for this build are in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## [2.8.0] (versionCode 20): 2026-12-25

### Added
- **Budgets** (Finance ▸ Calculator ▸ Budgets): six optional monthly limits (rent, food, utilities, transport, entertainment, misc) stored in the encrypted Finance profile (`FinanceProfile.budget*`, also in `FinanceJson` and so in every backup; old files read as "no limits"). Pure `domain/FinanceBudget.kt`: a bar is OK below 80%, near from 80% to 100%, over above the limit. The Calculator shows live bars and a warning line from the numbers being typed; Home shows a note for this month (`HomeNudge`) when a limit is near or passed. Limits are saved with the month's Save button.
- **Settings ▸ Helpers ▸ Fill in each new month** (`Prefs.autoMonth`, default off): when Home opens and the current month has no record, `FinancePlanner.autoFill` makes a planned copy of the latest real month before it. Never touches an existing month.
- **Password last changed**: Passwords entries keep a hidden date `_pwAt` inside the encrypted fields (`vault/PasswordAge.kt`, stamped in `VaultRepository.saveItem` when the password is new or its text changes; kept in Vault JSON exports and imports). Entries without it use the row's last-saved time. The list shows the age on old passwords, the detail sheet shows it always, and Home shows a note when any password is 180 days or older (`Prefs.pwReminder`, Settings ▸ Helpers). `VaultItem` now carries `updatedAt`.
- **Search** (Home header, new `ui/search/SearchScreen.kt`, route `search`; ranking in pure `core/GlobalSearch.kt`): Vault entries (non-secret fields only), vehicles (name, make, model, year, plate) and Finance months. A hidden part is left out.
- **Home order**: Settings ▸ Parts of King Log ▸ Move up / Move down (`Prefs.homeOrder`, pure `core/HomeOrder.kt`). Vault and Fuel Log that follow each other still share one row.
- **Home-screen widget** `widget/QuickWidget.kt` (+ `res/layout/widget_quick.xml`, `res/xml/quick_widget_info.xml`, manifest receiver): two buttons that fire the same intent actions as the icon shortcuts. Shows no data.
- The settings file (`kinglog_settings.json`) also carries `homeOrder`, `fillInNewMonth` and `oldPasswordReminder` (`SettingsFile.ints` added); *Reset settings to default* resets them.

### Changed
- **Keep screen on** is a normal setting now: Settings ▸ **Screen** (was Testing). `Config.SHOW_KEEP_SCREEN_ON_OPTION` is removed. Still session-only.
- Version 2.8.0 / versionCode 20 (2.7.0 / 19 was never needed as a separate release).

### Removed (files to delete)
- None.

### Tests
- 308 unit tests pass (279 before): new `FinanceBudgetTest` (7), `HomeOrderTest` (5), `PasswordAgeTest` (9), `GlobalSearchTest` (5), plus the settings-file test for list values.

## Roadmap (not built; decide when you want them)
- [ ] Vault ▸ Notes tab (a Notes tab only; or with import from .txt / .sdocx files and a review screen; or either plus a per-vehicle service checklist).
- [ ] Live fuel price in the Fuel Log (each person's own API key, or a daily file from your site).
- [ ] Optional password-protected Excel export for the EMI plan.
- [ ] Optional auto-wipe after many failed unlocks.
- [ ] Optional 2-step sign-in add-on.
- [ ] Encrypt the Fuel database too (SQLCipher) if it ever holds more than vehicle data.
- [ ] Excel / CSV export of Finance months (the Vault stays encrypted-backup only, by design).
