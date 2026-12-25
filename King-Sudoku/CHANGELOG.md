# Changelog

All notable changes to King Sudoku are documented here. This file is kept
trimmed to the latest version only — the full, never-trimmed release history
is shown in-app via About > Changelog.

## [1.5.3] - 2026-12-25

### Added
- Pressing Back while the "Exit App?" box is showing closes the app
  (tapping outside the box no longer dismisses it)

### Changed
- Release build explicitly `isDebuggable = false` (debug build stays a
  separate `.debug` app id); no logging calls in the app
- index.html and in-app FAQ updated (grid themes, sounds, exit behaviour)
- Version 1.5.3 (versionCode 5)
