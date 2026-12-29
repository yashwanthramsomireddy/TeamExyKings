# Changelog — King PDF Reader

All notable changes to this app are recorded here. Versions follow
[Semantic Versioning](https://semver.org/).

## [2.5.16] — 2026-12-28

versionCode 25

### Changed
- Every popup (AppDialog) is pitch black with a 1.5 dp white outline
- Exit popup text: "Exit App?" / "Are you sure you want to close the application?" / "No, Stay" / "Yes, Exit"
- Popup titles and the exit question are single-line and shrink to fit narrow screens; buttons never wrap
- Back on the exit popup closes the app; a tap outside it no longer dismisses it
