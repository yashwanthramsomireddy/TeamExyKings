# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [2.0] - 2026-12-12

### Changed
- Extensions screen: note under the BTM button telling users to choose BTM's Restore HTML backup button on its first screen to load their bookmarks (BTM's Import button is for desktop). New FAQ entry.
- Version is now 2.0 (versionCode 33). Includes everything from 1.0.19 to 1.0.30: links open other apps, pop-up windows, streamed downloads, full screen, working file uploads (picked files are copied to the app cache), the built-in text / HTML viewer and editor, ✕ clear-address button, double-tap select-all, no accidental pull-to-refresh, and build fixes.

## [1.0.30] - 2026-12-12

### Fixed
- Text/HTML viewer showed "No file" for some files (e.g. a just-saved copy). The file address now travels inside the navigation route instead of shared state that could be cleared too early. Read errors now say why; `KingText` log lines added.

## [1.0.29] - 2026-12-12

### Added
- Built-in text / HTML viewer and editor: Android offers King Browser for .txt, .html, .json, .xml, .csv, .md and code files. Line numbers, edit, undo/redo, find, text size, Save a copy to Downloads (original never changed), and Open as web page for HTML. 2 MB limit.
- FAQ, website and store listing updated.

## [1.0.28] - 2026-12-12

### Fixed
- Release build failed lint (`InvalidFragmentVersionForActivityResult`): added `androidx.fragment:fragment-ktx:1.8.5` (it was previously pulled in by the removed Drive libraries).

## [1.0.27] - 2026-12-12

_(1.0.27 never built; its changes ship in 1.0.28.)_

### Fixed
- Page reloading on a small swipe down: removed Material's pull-to-refresh container (it reacted to light nested-scroll pulls from the page). Pull-to-reload now only fires from the custom gesture: page at the very top and a longer, mostly vertical pull.
- Build error in `SettingsViewModel` (leftover fragment from the Drive removal).

### Changed
- File picker: detailed `KingPicker` log lines at every step to find why pages get a cancel after a file is chosen.

### Known
- File uploads to pages (e.g. BTM's Import HTML) are still being diagnosed. Test page result: the page gets `cancel` with no file; pasted bookmark text parses fine.
