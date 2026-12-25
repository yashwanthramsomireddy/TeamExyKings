# Changelog — King PDF Reader

All notable changes to this app are recorded here. Versions follow
[Semantic Versioning](https://semver.org/).

## [2.5.15] — 2026-12-25

versionCode 24

### Changed
- Release build explicitly not debuggable; Log.v/d/i/w calls are stripped by R8 in release
- Settings: "Always on (testing)" renamed to "Always on" (still session-only)
