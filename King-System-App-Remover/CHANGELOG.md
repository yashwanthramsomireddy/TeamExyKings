# Changelog — King System App Remover

All notable changes to this project are documented here.
The full history, newest first, is also available in the app under About → Changelog.

## [1.6.1] — 28 December 2026

**versionCode 8 · versionName 1.6.1**

### Changed
- **Popups:** every popup now uses `KingDialog` — explicit pitch-black fill (`#000000`) with a 1px
  white outline. The uninstall confirmation and the reset-counter popup (previously Material
  `AlertDialog`s) were moved onto it. Sort and app-detail bottom sheets got the same black fill and
  white outline.
- **Exit popup** text is now "Exit App?" / "Are you sure you want to close the application?" with
  **No, Stay** and **Yes, Exit**. Double Back still closes the app.
- **No wrapped text in popups:** new `FitText` composable keeps popup titles, messages, credits and
  button labels on one line, shrinking the font slightly (down to 9sp) on narrow screens or large
  system font sizes instead of wrapping.
- Popup messages shortened so they fit on one line.
