# Changelog

All notable changes to King Reel. This file carries the latest version only; the full,
never-trimmed history lives in the app under **About > Changelog**
(`app/src/main/java/com/teamexykings/kingreel/about/ChangelogHistory.kt`).

## [1.0.0] - 2026-12-18

**versionCode 1 · versionName 1.0.0 · first release (Phase 1: photos)**

### Added

**Collage**
- Pick 1 to 6 photos through the Android system photo picker. No storage permission is requested.
- 21 layouts across the photo counts: grids, hero arrangements, filmstrips and diagonal splits.
- Tap a cell to select it, pinch to zoom and drag to pan the photo inside it; reset zoom per cell.
- Swap two cells from the Photos tab.
- Cell spacing, corner radius, border width and border colour.
- Backgrounds: black, solid colour, vertical gradient, or a blurred copy of the first photo.

**Looks and tools**
- Six Looks with an adjustable strength slider: Cinematic, Moody, Matte, Golden Hour, Mono, Vivid.
- Manual tools: brightness, contrast, saturation, warmth, tint, sharpen, vignette, film grain, fade.
- One Look for the whole collage, or a separate Look per photo.

**Effects and text**
- Cinematic bars with an adjustable height.
- Light leaks generated in code in six styles, with strength and angle. No image packs.
- Speed streaks with strength and angle.
- Glow (bright-pass bloom).
- Text overlays: device fonts, size, colour, position, letter spacing, rotation, caps, bold, shadow.
- Caption along the bottom, with an optional bar behind it.

**Canvas and export**
- Canvas presets 9:16, 4:5, 1:1, 3:4, 16:9 and 4:3, plus a custom size from 240 to 8192 px per side.
- A device capability check rejects a canvas the phone cannot render, before it can fail.
- Export JPEG (quality 60-100) or PNG, up to 3840 px on the long edge.
- Saved to `Pictures/King Reel` through MediaStore, with the estimated size shown before export.
- Share sheet and Open straight from the export sheet.
- Location EXIF is stripped on export, on by default. Turning it off copies the capture date and GPS from the first source photo instead.

**App**
- Pitch Black (default), Dark, White and System themes with an accent colour picker.
- Drafts saved locally with auto-save and thumbnails; delete one or all.
- Storage usage shown in Settings with a one-tap clear for drafts and cached photos.
- About, FAQ (searchable), Credits grouped by tech stack, and a full in-app changelog.
- One-time "what's new" popup on Home after an update, and an Exit App? confirmation on Back.
- SplashScreen API, edge-to-edge layout, Material 3.

### Notes
- Fully offline: the app declares no permissions at all, including no `INTERNET` permission. No ads, no sign-in, no analytics.
- R8 code shrinking and resource shrinking are enabled for release builds.
- Photo-to-video export and music are not in this release; add a song inside Instagram when you post.
