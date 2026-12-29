# Changelog

All notable changes to King App Backup are recorded here.
Only the latest released version is kept in this file; the full history lives in the app's
Changelog dialog (About → Changelog).

## [2.2.1] — 28 December 2026

**versionCode 9 · versionName 2.2.1**

### Changed
- **One dialog for every pop-up** (`KingDialog`): Exit, Update, Theme, Credits and Changelog all
  use a pitch-black (theme background) fill with a 1 dp outline in the text colour — white on
  Pitch Black and Dark, black on Light.
- **Exit pop-up wording:** "Exit App?" / "Are you sure you want to close the application?" with
  **No, Stay** and **Yes, Exit**. Pressing back while it is showing closes the app; tapping
  outside it does nothing.
- **Update pop-up** reads "Update Available" / "A new version is on Google Play." (Update / Later).
- **No broken text:** titles, buttons, short messages, empty-state titles and Settings row titles
  are single-line and shrink to fit (`FitText`) instead of wrapping on narrow screens or large
  font sizes. Long explanatory paragraphs (FAQ, changelog notes, Settings descriptions) still wrap,
  by necessity.

### Also in this build (from 2.2.0 and 2.1.2)
- Double-back exit, lower icon-cache memory, readable crash traces, updated privacy policy.
