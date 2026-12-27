# Changelog

All notable changes to King Reel. This file carries the latest version only; the full,
never-trimmed history lives in the app under **About > Changelog**
(`app/src/main/java/com/teamexykings/kingreel/about/ChangelogHistory.kt`).

## [2.1.0] - 2026-12-28

**versionCode 9 · versionName 2.1.0**

### Added
- **Whole-reel preview.** `CompositionPlayer` plays the composition the exporter builds, at 720p, with play/pause and scrubbing. Written with layered fallback - music dropped on first failure, draft export offered on second - because the API is experimental and nothing else in the app may depend on it.
- **Apply this Look to all scenes** in the Looks tab: preset, strength and manual sliders copied to every clip and collage in one undoable step.
- `ReelExporter.prepare(includeMusic =)`, so the preview can rebuild without the music sequence. Export behaviour is unchanged.
- `exportDraft()` - a 720p render through the normal export path, offered when preview cannot run.
- **‹ ›** chips in the scene strip to move the selected scene.

### Changed
- Editor tabs grouped into five (Scene / Photos or Clip / Style / Add / Canvas) with a chip row inside groups holding more than one panel. No panel was removed or renamed.
- Scene strip chips show a cached thumbnail - a clip's first kept frame or a collage's first photo - behind the scene number and duration.
- Export sheet states resolution, pixel size and estimated file size per choice.
