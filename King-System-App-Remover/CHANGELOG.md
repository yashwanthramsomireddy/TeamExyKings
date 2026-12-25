# Changelog — King System App Remover

All notable changes to this project are documented here.
The full history, newest first, is also available in the app under About → Changelog.

## [1.6.0] — 25 December 2026

**versionCode 7 · versionName 1.6.0**

### Added
- **Double-back to exit.** On the "Exit app?" popup, Back no longer just dismisses it: the first
  press shows "Press back again to exit", a second press within 2 seconds closes the app. **No, stay**
  and tapping outside still dismiss it.

### Changed
- Release build sets `isDebuggable = false` explicitly (minify, shrinkResources and
  `proguard-android-optimize.txt` already on). No debug logging exists in the app.
- FAQ: updated exit-prompt answer, support-email answer, and a "debug or test build?" entry.
- `index.html` (Safe exit card) and `privacy-policy.html` (support-email draft explained, date
  updated) brought up to date.
