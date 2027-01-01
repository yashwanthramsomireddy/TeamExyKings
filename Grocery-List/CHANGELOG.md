# Changelog

All notable changes to Grocery List.
Only the latest released version is kept here; the full history lives in the app under
About > Changelog.

## [1.0.1] — 2027-01-01

**versionCode 2 · versionName 1.0.1**

### Changed
- Every popup is now pitch black with a thin white outline on all dark themes, and the inverse
  (white with a black outline) on light themes so text stays readable. This covers Add item,
  New item, Edit item, Start new month, Share, Import backup, Changelog, Credits, month detail,
  delete month, compare and the exit confirmation.
- Back now exits with two presses: the first Back on the home screen opens the "Exit App?" popup,
  and a second Back closes the app. "No, Stay" and "Yes, Exit" still work as before, and the popup
  says "Press Back again to exit."
- App name simplified to **Grocery List** everywhere — launcher label, About screen, support email
  subject, backup file header, web pages and the Play listing.
- Release signing now reads the `GROCERY-LIST_UPLOAD_*` properties and falls back to debug signing
  if any of the four is blank or the keystore is missing, so the project always assembles.

### Fixed
- Build failure: removed two imports of `androidx.compose.foundation.lazy.item`, which is a member
  of `LazyListScope` and not a top-level function.
- Build failure: `ChipRow` had `modifier` as its last parameter, so trailing-lambda call sites bound
  the lambda to `modifier` instead of `onSelect`. `onSelect` is now last.
- Removed the deprecated `android.defaults.buildfeatures.buildconfig=true` flag from
  `gradle.properties`; `buildConfig = true` is already set in `app/build.gradle.kts`.
