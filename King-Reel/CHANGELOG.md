# Changelog

All notable changes to King Reel. This file carries the latest version only; the full,
never-trimmed history lives in the app under **About > Changelog**
(`app/src/main/java/com/teamexykings/kingreel/about/ChangelogHistory.kt`).

## [2.7.0] - 2027-01-02

**versionCode 20 · versionName 2.7.0**

### Fixed
- **A white rectangle was drawn across the panel header.** Both `ModalBottomSheet` calls carried `Modifier.border(...)`; Material3 applies that modifier to a node that is not the visible rounded surface, so the outline landed as a full-width rectangle through the sheet's title. Removed from both; the outline is a hairline inside the content instead.
- **Settings did nothing visible on a clip scene.** `drawCovering` clears `colorFilter`, so the preview drew the clip's frame raw — no Look, no Adjust, no warp — while photo scenes went through `CollageRenderer.render()` and showed everything. New `drawVideoFrame()` applies the Look and Match-clips offsets as a colour filter and runs the scene's warp through the same mesh the photo path uses.
- **A clip scene with no frame was a silent black rectangle.** It now reads "Loading frame" or "No frame from this clip yet", so a slow load is distinguishable from a clip that cannot be read.

### Added
- Five warps — VHS, Pixelate, Kaleidoscope, Night bloom, Lens fringe — as further branches in the existing fragment shader, each with a Canvas twin.
- Ten Looks — Tarmac, Sunstrike, Night Ride, Teal & Orange, Chrome, Dust, Neon, Monsoon, High Key, Noir. Sixteen in total.
