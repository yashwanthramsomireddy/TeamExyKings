# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.13.0] — 2026-12-18

**versionCode 73 · versionName 3.13.0**

### Added

- **Swipe across the album art to change track.** Right to left for the next
  one, left to right for the previous.

  On the sleeve rather than the whole screen, for two reasons: the screen
  already carries a vertical drag to leave Now Playing, and a horizontal
  detector spanning everything would sit over the progress bar and the lyrics
  panel. The decision is made on release, like the pull-down above it — a
  track that changes under a finger still mid-swipe reads as a misfire. The
  threshold is deliberately generous, because the sleeve is also where a tap
  switches the visual and a short drag meant as a tap should not skip.

- **An EQ button in the shortcut row**, beside Volume — what a thumb reaches
  for in the same moment, since both are "this does not sound right"
  adjustments. It never lights up, because it opens a screen rather than
  toggling something.

- **Shortcut backgrounds are now a choice, and off by default.** The row used
  to draw a filled box behind every active chip, five of them directly under
  the album art and competing with it. Settings → Now Playing → Shortcut
  background offers Rounded, Circle, Box, Squircle, Diamond, Hexagon and Star.

  The polygon and star geometry lives in the model rather than the composable
  so it can be tested — a star drawn with the wrong angular offset lands on
  its side, and no compiler catches that. 26 tests cover the point counts,
  the bounds, the alternating radii and the rejected inputs.

- **A setting to keep the accent colour off the shortcut row.** Off by
  default. With it on, the active shortcut is picked out in white instead.

- **A line above the row** saying that holding a shortcut opens its settings.
  That has been true for several versions and nothing on screen said so —
  only the content description, which a sighted user never hears. It retires
  itself the first time you hold one.

- **A WAVE button on the classic deck**, beside EQ. The bottom wave had no
  control in that style at all: the only switch lives in the modern player's
  shortcut row, so anyone on the classic deck had to change style, turn it
  off and change back.

- **Video: a setting to make a sideways swipe change video.** Off by default,
  and it has to be a choice rather than an addition — see below.

### Fixed

- **The wave bar ignored the classic skin.** It is drawn above every screen,
  so it knew nothing about which player was showing: with the usual "Album
  Art (Auto)" theme, a Phosphor-green deck sat under a bar coloured from the
  sleeve. While the classic player is in front the skin's own accent wins.

### Notes

- **The video swipe had to be a choice, not an addition.** A sideways drag in
  the video player already scrubs the timeline. Adding swipe-to-change-video
  on top would have taken away a feature that is already advertised in
  Settings, so it is a toggle: off means scrub as before, on means change
  video. Double-tap still skips ten seconds either way.

### Verification

- All seven static checks clean, Kotlin parse clean, XML valid.
- 26 new unit tests on the shape geometry.
- Scope of `route` at the wave-bar call site checked by hand, since a parse
  check cannot see scope and the compiler is not available here.
