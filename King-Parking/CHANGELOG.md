# Changelog

All notable changes to King Parking are recorded here.

## [1.1.4] — 28 December 2026

**versionCode 6**

### Changed
- Exit pop-up now reads "Exit App?" / "Are you sure you want to close the application?" with **No, Stay** and **Yes, Exit**. Pressing back a second time while it is open closes the app; tapping outside it does nothing.
- All pop-ups (exit, credits, update, delete, backup/restore and the rest) share one look: pure black surface with a 1px white outline on the Pitch Black and Dark Grey themes. On the Light theme they keep the light surface with a near-black outline.
- Pop-up titles, pill buttons and the exit message are single-line and shrink step by step (down to 10sp) to fit narrow screens and large system font sizes, so words no longer break across two lines.
- FAQ entry "How do I close the app?" updated to the new button names.

### Notes
- No new permissions or dependencies; still no INTERNET permission.
