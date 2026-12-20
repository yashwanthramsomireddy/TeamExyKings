# Changelog — King PDF Reader

All notable changes to this app are recorded here. Versions follow
[Semantic Versioning](https://semver.org/).

## [2.5.12] — 2026-12-18

versionCode 21

### Added
- Text selection handles: drag the start or end handle to adjust the selected range

### Fixed
- Pages stuck on a loading spinner after zooming, and pages refreshing non-stop: renders are now
  capped by memory size (10–24 MB per page) and step down in size instead of failing; a failed
  render no longer evicts neighbouring pages
- Recent files that were moved or deleted no longer show the reading-progress bar
