# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.11.1] — 2026-12-12

**versionCode 65 · versionName 3.11.1**

### Added

- **Undo for tag writes.** Settings → Tag history keeps every tag write for
  24 hours and puts any of them back with one tap. A folder or album edited
  in bulk comes back as one batch, so undoing it undoes all of it rather
  than one track at a time. The capacity is 400 entries, then oldest out.

  What is stored is the **old tag, not the old file**. A tag write leaves
  the audio bytes untouched, so putting the old tag back restores the file
  exactly — a few kilobytes a track instead of a few megabytes. Undoing a
  ten-track bulk edit would otherwise have cost about 70 MB of scratch
  space. A trailing ID3v1 tag, if the file had one, is saved and restored
  alongside, because putting one back that was never there is as wrong as
  dropping one that was.

- **A volume slider in Now Playing.** A fifth chip under the album art,
  next to the visual chips, slides a volume row out above the transport. It
  drives `STREAM_MUSIC` through `AudioManager`, which is the same volume the
  side buttons move, and listens for `VOLUME_CHANGED_ACTION` so the slider
  follows the hardware keys instead of disagreeing with them. Nothing is
  attenuated in software, so there is no loss of bit depth.

- **An equalizer preset for each output.** Turn on "A preset for each
  output" and the preset is remembered separately for the phone speaker,
  wired headphones, Bluetooth, USB and car, then applied as the route
  changes. A car stereo and a pair of earbuds want opposite curves and
  setting it twice a day gets old. An output with nothing remembered falls
  back to the preset on screen rather than silently flattening to Normal.
  "Forget the remembered presets" clears them.

- **ReplayGain.** Where a file carries a loudness figure in its ID3 tags —
  written by Mp3tag, foobar2000, Picard or similar — King Player can use it
  so a quiet album and a loud one play at the same level. Off, per track or
  per album, with a pre-amp from −12 to +12 dB defaulting to +6.

  Per album deliberately keeps an album's own quiet and loud moments
  intact, which is the whole reason the album figure exists. Untagged files
  are left exactly as they are: the alternative is decoding the entire
  library to measure it, which is not a thing a phone should do in the
  background. The result is clamped so no track is pushed past full scale
  whatever the pre-amp says, since the only thing above full scale is
  clipping, and never below 0.05 so a broken tag cannot mute a track.

### Changed

- `Id3Reader` now parses **TXXX** frames, both Latin-1 and UTF-16, and
  matches the ReplayGain descriptions case-insensitively because taggers
  disagree on case. Unrelated TXXX frames (MusicBrainz ids and the like)
  are kept and ignored rather than mistaken for gain.
- `SwitchRow` moved from `VisualizerSettingsScreen.kt` into
  `ui/components/Common.kt` and made public, so the equalizer can use it.
- Seven FAQ answers added: undo, why the history empties, the volume
  slider, per-output presets, what ReplayGain is, how it differs from
  "Even out volume", and why everything sounds quieter with it on.
- Website, privacy policy, terms and the Play description updated for the
  four features.

### Fixed

- **3.11.0 did not compile.** `rememberSaveable` was used for the new volume
  toggle in `NowPlayingScreen.kt` without its import, which gave the state
  an error type and cascaded into nineteen reported errors, most of them in
  an unrelated call further down the same `Column`. It now uses `remember`,
  which is already imported in that file and is the right choice anyway: the
  volume row should start closed each time Now Playing is opened, not
  survive process death.

### Verification

- **745 unit tests pass**, 79 of them new. Seventy cover the undo window,
  batching and the 400-entry cap, gain parsing and clamping, album versus
  track behaviour, and the per-route preset encoding including routes and
  presets that no longer exist. The other nine read hand-built TXXX frames
  with the shipping reader — the one path the round-trip tests cannot
  reach, since the writer does not write TXXX, and the one that decides
  whether ReplayGain works on a real file at all. Writing them caught a
  stale copy of the reader in the harness, which is its own argument for
  the tests.
- All 22 static checks clean. Semantic compile: 38 files, 0 problems.
- **A new check, `importsym`, closes the gap that let 3.11.0 ship.** It
  takes every symbol the project imports anywhere and flags any file that
  uses it without importing it. `rememberSaveable` was already imported
  correctly in four other files, so the project itself held the answer —
  there was nothing to configure, and the existing `lowimp` check could not
  see it because that one works from a learned symbol map and a symbol used
  for the first time in a file has no entry to check against. The new check
  needs no baseline and nothing to maintain. Regression-tested three ways:
  it reports the real bug, it reports two deliberately stripped imports, and
  it is silent on the clean tree.
- The honest limit, stated because it is the reason this keeps happening:
  Compose screens cannot be compiled in this environment, so no amount of
  pattern matching is a substitute for the Gradle build. There is no network
  route to the AndroidX artifacts here.
