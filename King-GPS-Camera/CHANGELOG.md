# Changelog

All notable changes to King GPS Camera.
This file carries the latest released version only; the full history lives in
the app's own Changelog screen under About.

## [1.0.1] — 2026-12-24

Version code 2. Housekeeping release: no feature changes, no change to the
photos the app produces.

### Added
- Press back twice on the viewfinder to leave: the first press raises the
  confirmation, the second closes the app. Tapping outside the dialog still
  just dismisses it.

### Changed
- Capture now rotates, mirrors and crops the frame in a single pass rather
  than three. Only the source and the finished frame are alive at once, which
  cuts peak bitmap memory during a shot by about 20% — roughly 18 MB on a
  12 MP sensor and 76 MB on a 50 MP one. Output is byte-for-byte identical to
  1.0.0, verified across every rotation, mirror and frame shape.
- Decoding now checks free system memory first and scales very large photos
  down only where the device could not otherwise hold them. On an ordinary
  phone nothing is scaled and full resolution is kept, as before. This replaces
  relying on catching an out-of-memory error after the fact.
- Gallery thumbnails are capped at 12% of available memory and the cache is
  released as soon as the app leaves the screen.
- Release build keeps tightened: the blanket `-keep` rules for CameraX and
  Play services location are gone. Both ship their own consumer rules, and the
  blanket versions switched off R8 optimisation for everything they matched.
  Serialization keeps are now scoped to the two classes that need them.

### Unchanged
- Every feature, setting, stamp layout and saved-photo format.
