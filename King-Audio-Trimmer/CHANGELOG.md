# Changelog

## 1.6.0 (versionCode 8) — 4 Dec 2026

- New: save as MP3 (96–320 kbps) in the editor, video to audio, Merge and ringtone/notification/alarm saves, using a bundled LAME encoder (LGPL)
- Fixed: video to audio with an .mp4 failed with "The selected range contains no audio" when the start was 0 s (lossless cut no longer seeks when it is already at the first sample; if a cut still copies nothing, the app re-encodes automatically)
- Updated androidx.fragment to 1.8.9 (Google Play flagged 1.1.0 as outdated)
- Native libraries are 16 KB page aligned and release builds include native debug symbols
- FAQ and Credits updated for MP3 / LAME
