# Changelog

All notable changes to King App Backup are recorded here.
Only the latest released version is kept in this file; the full history lives in the app's
Changelog dialog (About → Changelog).

## [2.2.0] — 25 December 2026

**versionCode 8 · versionName 2.2.0**

### Added
- **Double back to exit:** on the "Exit app?" box, pressing back again closes the app. Tapping
  outside the box no longer dismisses it, so only a deliberate second back press (or Yes, exit)
  closes the app; No, stay keeps you in.
- FAQ entry "How do I close the app?".

### Changed
- Privacy policy (dated 25 December 2026): documents the Support / Contact email (device details
  go out only if you press send) and that `.apks` archives appear only when "Back up split APKs"
  is on.
- Website home page no longer says App Bundles are archived as `.apks` by default.
- Release build sets `isDebuggable = false` explicitly.

### Also in this build (from 2.1.2)
- Icon cache capped at about 6 MB and emptied when the UI is hidden; readable crash traces.
