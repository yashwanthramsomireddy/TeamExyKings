# Changelog

All notable changes to King Grid are recorded here.
This project uses [Semantic Versioning](https://semver.org/).

## [1.1.3] — 2026-12-28

versionCode 5 · versionName 1.1.3

### Changed
- **Exit dialog wording** is now the standard TeamExyKings text:
  *Exit App?* / *Are you sure you want to close the application?* / **No, Stay** · **Yes, Exit**
- **Every popup is now the same width on every device** — `usePlatformDefaultWidth = false`
  with `fillMaxWidth(0.92f)` and a 420 dp cap, applied to the exit dialog, the update dialog,
  the Credits popup and the Name-these-tiles dialog. The platform default is narrow on small
  phones and left long labels cramped.
- **Button labels can no longer wrap.** `PillButton` text is now `maxLines = 1` with
  `softWrap = false`, at 15 sp with tighter icon spacing, so "No, Stay" and "Yes, Exit" stay
  on one line side by side even on a 320 dp screen.

### Confirmed, unchanged
- All four popups already draw on pitch black (`#000000`) with a 1 dp white outline. Verified
  rather than re-applied.
- Double back still closes the app: the exit dialog routes its own back press to exit, and
  tapping outside does nothing.
- King Grid already checks for a newer version on launch, and announces each one once.

### Notes
- No change to splitting, saving, permissions, data handling or the Data Safety answers.
