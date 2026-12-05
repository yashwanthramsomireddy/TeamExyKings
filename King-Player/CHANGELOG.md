# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.0.0] — 2026-12-05

**versionCode 38 · versionName 3.0.0**

The five queued builds, 3.0 through 3.4, shipped together. The always-on-top
video overlay was dropped: PiP covers it, so `SYSTEM_ALERT_WINDOW` is not
requested and the permission list is unchanged.

### Added — library

- **Artists tab**, with a page per artist: their tracks, play and shuffle.
  Grouped out of the already-scanned tracks rather than queried separately,
  and grouped on the folded artist name rather than MediaStore's artist id —
  that id keys on the raw tag, so one differently-cased or space-padded
  spelling was enough to list the same artist twice.
- **Sort on every list**, each one remembering its own order: Tracks,
  Favourites, each folder, each album, each artist and each playlist. Three
  new orders for tracks — by artist, by album, by play count.
- **Playlists get an order of their own**, `PlaylistOrder`, which includes
  *As arranged* and defaults to it. Choosing a sort is a way of looking at a
  playlist, not an edit to it: the stored running order is never rewritten.
- **A–Z fast scroll**, a letter rail down the right of long lists. Shown only
  on lists actually sorted by name — a rail down a date-sorted list jumps to a
  letter and lands among rows beginning with anything.
- **Most played**, counted on the device. A track counts once it has played
  about thirty seconds, or half its length if it is under a minute.
- **Go to artist** in the track menu, beside the existing Go to album.

### Added — playback

- **Resume points for everything.** Every track over a minute and every video
  is picked up where it was left, not just the last video watched. The point
  clears itself once the position leaves the range worth remembering.
- **A–B repeat.** One button: press for A, press for B, press to stop.
  Enforced inside the playback service rather than the UI, so it keeps looping
  with the screen off — which is the whole use of it.
- **Background video audio** (off by default). A video's sound stops when you
  leave the player unless this is on. Previously it kept playing, because the
  player lives in the service and nothing told it to stop.
- **Skip silence**, through the service's audio pipeline.

### Added — elsewhere

- **Launcher shortcuts**: shuffle everything, resume, favourites, videos.
- **Quick Settings tile** for play/pause, reading the same state as the
  widget and the notification.
- **Ringtone preview**, played on the stream the slot will really use — so an
  alarm previews at alarm volume, which is the question actually being asked.
- **Accent colours**: eight presets, a custom hue, or one taken from the cover
  of whatever is playing. The background stays pitch black in every case.

### Fixed

- **Opening a file with King Player did nothing.** The `VIEW` filter has been
  in the manifest since the first build and the intent was passed all the way
  into the composition — and then dropped. Files now play, matched against the
  library where possible so they arrive with their artist, artwork and folder
  queue, and played straight from the URI when they are not in it.
- **A shortcut or file opened while the app was already running was ignored.**
  `onNewIntent` called `setIntent` and stopped; the composition had captured
  the launch intent once and never looked again.
- **The track list scanned itself once per row.** Every row called
  `indexOfFirst` over the whole list to find its own index — quadratic in the
  number of tracks. Now `itemsIndexed`.

### Internal

- `PlayStatsRepository`, a fourth DataStore for counts and resume points, and
  part of the backup file. An older backup simply has no entry for it.
- `PlayStatsCodec`, `PlayCountGate`, `AbMarkers` and `FastScroll` are
  Android-free and unit-tested: 110 assertions covering ids past 2^53, seeks,
  loops, marks placed out of order, accented and non-Latin titles.
- `memcheck.py` keyed objects by name alone, so two files with a private
  `object Keys` overwrote each other and every reference in the loser was
  reported as undeclared. Now keyed by name and file.
