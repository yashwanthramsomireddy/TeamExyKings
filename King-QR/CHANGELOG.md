# Changelog

All notable changes to King QR are recorded here.
This file keeps only the latest released version; the full history lives in the app's own Changelog popup (About → Changelog).

## [1.2.1] — 28 December 2026

**versionCode 7 · versionName 1.2.1**

### Changed
- **Popups restyled.** Every popup (Exit App, Update available, Clear history, Credits, Changelog) and both bottom sheets (scan result, batch list) now have a pitch-black background, a 1dp white outline and white text, in every theme.
- **Exit popup text:** "Exit App?" / "Are you sure you want to close the application?" with "No, Stay" and "Yes, Exit". Pressing back a second time while it is open still closes the app; tapping outside does nothing.
- **No broken lines.** New `FitText` keeps popup titles, messages and all button labels on a single line, shrinking the text slightly on narrow screens or large system fonts. Long reading text (changelog notes, FAQ answers) still wraps normally.
- Clear-history confirmation now uses the same popup style (it was a stock dialog).
