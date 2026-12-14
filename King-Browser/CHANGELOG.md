# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [2.1.16] - 2026-12-14

### Added
- **Touch cursor** (Settings > Touch cursor, off by default): a coloured circle follows your finger on web pages. Style: dot with ring, ring only or dot only. Animation: pulse while touching, ripple when you lift, both or none. Size 24 to 96 dp, ten preset colours plus a custom colour (hex), and a live preview. It only draws over the page; it never takes touches. While it is on it replaces the small link-tap ring.
- Extensions info screen warns if the extension's internal address (moz-extension://...) changed since the last app start. An extension's saved data (for example BTM's bookmarks) lives under that address, so a change would make it look empty. A `KingExt` log line is written too.
