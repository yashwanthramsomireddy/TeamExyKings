# Changelog — King System App Remover

All notable changes to this project are documented here.
The full history, newest first, is also available in the app under About → Changelog.

## [1.5.1] — 3 December 2026

**versionCode 5 · versionName 1.5.1**

### Changed
- Added an explicit `androidx.fragment:fragment:1.8.9` dependency. Google Play flagged the
  transitive `fragment:1.1.0` (pulled in by another library) as outdated; Gradle now resolves to
  the newer version.
- No UI or behaviour changes.
