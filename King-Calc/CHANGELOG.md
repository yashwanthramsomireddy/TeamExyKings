# Changelog

All notable changes to King Calc are documented here. Older released versions are trimmed from this file over time — only the latest released version and any work in progress are kept.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/).

## [6.6.0] (versionCode 78)

### Changed
- Release build now uses R8's `proguard-android-optimize.txt` base rules (was the plain, non-optimizing `proguard-android.txt`), for real code shrinking/optimization ahead of Google Play's Feb 2027 app-size requirement. Code minify and resource shrinking were already both on.

### Added
- The native loading screen's calculator icon now animates in — the four glyph buttons (+, −, ×, =) fade and scale in with a staggered little bounce, settling with a subtle pulse, instead of appearing all at once as a static image.

### Fixed
- The King Calc logo on the website (`index.html`) was a generic magnifying-glass-style icon left over from an earlier placeholder — replaced it with the real app icon glyph (the four calculator buttons) so the site matches the actual app.
- The loading screen briefly showed the real app content behind/through the splash as it faded out. The splash now always stays up for at least a second and only hands off to the app after it has fully finished hiding, so there's no overlap.
- Removed the "TeamExyKings" wordmark from the loading screen — it rendered as oddly stretched-out letter-spacing at the bottom of the screen rather than the small mark it was meant to be. The loading screen is just the animated icon now.
