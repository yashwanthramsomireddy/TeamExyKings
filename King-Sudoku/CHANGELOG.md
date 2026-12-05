# Changelog

All notable changes to King Sudoku are documented here. This file is kept
trimmed to the latest version only — the full, never-trimmed release history
is shown in-app via About > Changelog.

## [1.5.1] - 2026-12-03

### Added
- Grid Theme picker in Settings (Gold, Neon Cyan, Emerald, Magenta, Violet,
  Classic) with a live mini-preview of each. The board is now drawn with bold
  3x3 box lines, thin cell lines and tinted alternating boxes, with themed
  selected / same-number / row-column highlights and themed digits for your
  own entries. The choice is saved and included in Backup/Restore
- Support / Contact email: subject `King Sudoku Support/Request - dd/MM/yyyy,
  h:mm:ss am/pm`, greeting "Hi Yashwanth", and a device-details block (app
  name, versionName and versionCode read at runtime, device, Android/API,
  sent time). Subject and body are in the `mailto:` link as well as the
  extras so Gmail fills them in

### Fixed
- Tapping Google Play Games sign-in closed the app: `games_ids.xml` still holds
  placeholder IDs, and the Play Games SDK fails hard with a bogus project ID.
  The SDK is now skipped (with a short message) until a real project ID is set
- Play Console warning "androidx.fragment:fragment 1.1.0 is outdated": pulled in
  by the Play Games SDK; an explicit `fragment-ktx:1.8.9` now overrides it
- Grid lines: the old per-cell borders drew thick lines on all four sides of
  boundary cells; lines are now drawn once across the whole board

### Changed
- Version 1.5.1 (versionCode 3)

### Known Issues
- Play Games project ID, leaderboard and achievement IDs in
  `res/values/games_ids.xml` are still placeholders until set from Play Console
- Font choices beyond System Default / Monospace fall back to the platform's
  default sans-serif until Inter/Nunito/Poppins `.ttf` files are added under
  `res/font/`
