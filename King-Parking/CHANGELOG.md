# Changelog

All notable changes to King Parking are recorded here.

## [1.1.3] — 25 December 2026

**versionCode 5**

### Added
- Exit shortcut: with the "Exit King Parking?" dialog open, pressing back a second time closes the app. Tapping outside the dialog no longer dismisses it; Stay still keeps the app open.

### Changed
- The release build explicitly sets `isDebuggable = false` (it was already non-debuggable by default). Debug builds still install separately as `com.teamexykings.kingparking.debug`.
- FAQ: new entries "How do I close the app?" and "How do I contact support or ask for a feature?".
- Web: privacy policy has a new "Contacting support" section (last updated 25 December 2026); the landing page Support section mentions the in-app Support / Contact email.

### Notes
- No new permissions, no new dependencies, still no INTERNET permission.
