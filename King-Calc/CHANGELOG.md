# Changelog

All notable changes to King Calc are documented here. Older released versions are trimmed from this file over time — only the latest released version and any work in progress are kept.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/).

## [6.4.9] (versionCode 72)

### Fixed
- "Update available" popup: the "Update" button's text could be invisible (white-on-white) with a White accent color, the same bug as the Exit App popup fixed in 6.4.6. Audited every other accent-colored button in the app for this same pattern — this was the only one left; all others already use the correct auto-contrast text color.
