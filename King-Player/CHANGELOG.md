# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.0.1] — 2026-12-05

**versionCode 39 · versionName 3.0.1**

A crash fix. One root cause, two places it fired from.

### Fixed

- **The app died when music came back after another app's audio stopped.**
  Play a track, watch something in WhatsApp, and the crash arrived when the
  other sound ended — `ForegroundServiceStartNotAllowedException`, thrown from
  inside Media3's notification code.

  From Android 12 the system refuses to promote a background service to the
  foreground, and Media3 makes exactly that promotion the instant
  `playWhenReady` turns true. The watcher that brings music back after an
  interruption called `play()` from a background callback, which is not an
  exemption. Media3 throws from its own handler, with nothing of ours in the
  call path, so the process went with it.

  The resume now waits for a moment when it is legal — the app on screen, or
  the service still holding its promotion — and happens as soon as one is
  true, which in practice is when the app is next opened.

- **The Quick Settings tile had the same fault**, and would have crashed the
  same way the first time it was used to resume from the shade. A tile press
  is not an exemption either. It now pauses in place, and opens the app to
  resume, reusing the launcher shortcut's RESUME action.

- **An A–B loop left set on a paused track** ticked ten times a second for as
  long as the service lived, seeking a stopped player back and forth over a
  window nobody was listening to. The loop now runs only while playing.

### Added

- `ForegroundStartRules`, Android-free and unit-tested, holding the one rule
  both bugs broke: when starting playback is legal, and what the tile should
  do when it is not. Twelve assertions, including an exhaustive check that the
  tile can never act in place on a player that is not playing.
- `PlaybackService.onUpdateNotification` is overridden as a belt: a refused
  promotion posts the notification without it rather than ending the app. It
  does not cover every route — Media3 re-checks the need for a foreground
  start when a late artwork bitmap arrives, inside its own callback — which is
  why the real fix is upstream of it.
