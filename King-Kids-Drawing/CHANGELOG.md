# Changelog

All notable changes to King Kids Drawing are documented here.

## [1.1.5] - 2026-12-28

### Changed
- New shared popup (`KingDialog`) used by every popup in the app (Exit App?, Update available,
  Rename, Delete, Clear, Save before leaving, Custom colour): pitch-black background (white on
  the White theme) with a 1dp outline in the opposite colour; Credits and Changelog popups
  use the same background
- Popup titles, messages and buttons are single-line and shrink to fit the width, so text
  never breaks onto two lines on small screens or with large system fonts; the same applies
  to the About/Settings pill buttons and the canvas tool labels
- Exit App? popup text: "Are you sure you want to close the application?" with No, Stay and
  Yes, Exit; pressing back again on the popup closes the app (tapping outside does nothing)
