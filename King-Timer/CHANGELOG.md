# Changelog - King Timer

All notable changes to this extension. This file keeps the latest released
version only.

## [1.0.0] - 2026-12-24

First release.

### Added
- **Timers** — up to five named timers at once, presets for 1, 5, 10 and 25
  minutes plus custom minutes and seconds, with pause, resume, reset,
  +1 minute, repeat and remove. At five running timers the start controls
  disable themselves and the popup explains why; paused and finished timers
  do not count towards the limit.
- **Stopwatch** — start, stop, resume and reset, laps to hundredths of a
  second, and "Copy laps" for the whole split/total table.
- **Alarms** — ring at a clock time, once, daily or weekdays, each one
  switchable without deleting it.
- **Pomodoro 25 / 5** — one button starts the focus timer and offers the break
  when it finishes.
- **Ringing** — system notification plus a looping tone until dismissed, four
  bundled tones (Chime, Bell, Digital, Soft), volume control and a configurable
  "stop ringing after" time. Chrome notifications carry Dismiss and +5 min
  buttons.
- **Pitch-black black-and-white theme**, with an accent colour picker in
  Settings — White by default, plus Rose, Amber, Emerald, Sky and Violet. The accent drives the active tab, primary buttons, progress bars,
  focus rings and the finished badge; everything else stays monochrome.
- **About panel** inside the popup (info button in the title bar), showing the
  developer Yashwanth Ram Somireddy, the TeamExyKings brand, the version and
  which build is running.
- **Settings panel** inside the popup — no separate options tab.
- **Toolbar badge** — time left on the soonest timer, and `!` when one has
  finished (desktop only).
- **Missed list** — timers and alarms that came due while the browser was not
  running are reported in the popup with the time they finished.
- Built for Chrome desktop, Firefox desktop and Firefox for Android /
  King Browser from one codebase, shipped as two standalone packages that
  differ only in `manifest.json` and the two Chrome-only offscreen files.
