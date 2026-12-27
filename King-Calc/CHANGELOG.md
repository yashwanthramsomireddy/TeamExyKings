# Changelog

All notable changes to King Calc are documented here. Older released versions are trimmed from this file over time — only the latest released version and any work in progress are kept.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/).

## [6.6.5] (versionCode 85)

### Fixed
- Fixed a visible size "bump" of the logo during the startup splash: the handoff overlay was drawing the icon at 120dp while the native splash drew it at 288dp, so it snapped to a smaller size for a moment. Both now match.
