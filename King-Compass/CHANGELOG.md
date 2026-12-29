# Changelog

All notable changes to King Compass are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> The repo changelog keeps only the current release. The full history every
> version has shipped lives in the app, under About → Changelog.

---

## [1.1.4] — 2026-12-28

versionCode 6

### Changed

- **Every popup now uses the same panel.** The Reset settings prompt in
  Settings was still a stock Material `AlertDialog` on a grey background with
  no outline — it is now a `KingConfirmDialog` like the rest. All four popups
  (Exit, Update available, Reset settings, and the Changelog and Credits
  sheets) are pitch black `#000000` with a 1 px white stroke.
- **Exit prompt wording** is now "Exit App?" / "Are you sure you want to close
  the application?" with "No, Stay" and "Yes, Exit".
- **No text wraps to a second line.** Every button label across the app, and
  every popup title, is pinned to a single line, so narrow screens cannot
  break a label mid-phrase. Only the body sentence of a popup wraps, which is
  what it is meant to do.

### Unchanged but confirmed

- Double back press still closes the app: back on Compass opens the prompt,
  back again exits.
