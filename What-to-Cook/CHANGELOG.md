# Changelog

All notable changes to What to Cook.

## [1.1.0] — 1 January 2027

**versionCode 2**

### Added
- Dish library grows from 174 to **494 dishes**, covering South Indian, North Indian,
  East Indian, West Indian, Indo-Chinese and Western cooking.
- New **cuisine** tag on every dish, with cuisine filter chips on Pick for me, on the
  Family vote setup screen and on the dish list, and a cuisine selector in the dish editor.
- Press **back twice** from the home screen to leave: the first press opens the exit popup,
  the second closes the app.

### Changed
- App name shortened to **What to Cook**.
- Every popup now renders on the app's own background — pitch black by default — inside a
  light outline, instead of Material's grey dialog surface. Exit, What's new, Credits,
  Auto-fill, Restore, Delete, Clear and the meal picker all share one dialog style.
- Bottom sheets (add/edit dish, planner dish picker) use the app background to match.
- Cuisine now shows in the dish meta line on the pick result and in the dish list.

### Fixed
- Release build failed to compile: a missing `getValue` import in `MainActivity` broke the
  `by` delegates for the settings and loaded state.
- Release build failed to compile: `Json.encodeToString` / `decodeFromString` in
  `BackupManager` could not infer the serializer; both now pass `BackupFile.serializer()`
  explicitly.

### Internal
- Room schema moves to version 2, adding the `cuisine` column to `dishes` with a proper
  migration, so an installed debug build upgrades instead of being wiped.
- Release signing now reads the `WHAT-TO-COOK_UPLOAD_*` properties from `gradle.properties`,
  and falls back to unsigned when they are absent.
