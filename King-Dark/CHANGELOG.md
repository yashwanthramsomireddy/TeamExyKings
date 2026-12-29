# Changelog

All notable changes to King Dark. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] - 2026-12-29

Dark by default, and it stays that way. (Supersedes 1.1.0 and 1.1.1, neither of
which was published to a store — everything below is new since 1.0.0.)

### Housekeeping

- Store name shortened to **King Dark - Dark Mode for Site**, used on both
  stores and in both manifests.
- Added `LICENSE` — All Rights Reserved. King Dark is proprietary and closed
  source; the file spells out what use is permitted and what is not.
- Privacy policy URL corrected to
  `https://teamexykings.in/King-Dark/privacy-policy.html` in the store copy.

### Popup layout

- The **Blacklist / Whitelist** chips moved from Home into **Settings**, next to
  the site list they govern. A mode switch is a setting, and splitting it from
  its own list made neither place make sense.
- The site list now shows a count under the chips — "3 excluded · 1 always
  dark".
- Home is now only about the site you are on and how it looks.

### Changed

- **King Dark is now on for every site out of the box.** Turn it on once from
  the "Turn on everywhere" button in the pop-up and every page you open is
  pitch black, including sites you have never visited. There is no per-site
  setup any more.
- **Blacklist by default**, with whitelist as the alternative. A chip in the
  pop-up switches between them: *Blacklist* darkens everything and the list
  holds what to leave alone; *Whitelist* darkens nothing except what is in the
  list.
- **Nothing expires.** The old 120-minute temporary toggle is gone. Tapping the
  switch now writes a permanent rule for that site, saved until you change it
  or reset.
- Default keyboard shortcut is now **Alt+Shift+K**. `Ctrl+Shift+D` is taken by
  Chrome itself (bookmark all tabs) and can never reach an extension.
- The per-site chips now read **Automatic / Always dark / Excluded**.
- The hardcoded "already dark" list (YouTube, GitHub, Reddit, X) was removed in
  favour of the runtime check, which follows whichever theme *you* have set on
  that site rather than assuming.

### Added

- **Video players are left completely alone.** The whole player box is handed
  back to the site, not just the `<video>` tag, so controls, captions,
  thumbnails and end screens look exactly as the site drew them while the page
  around them stays pitch black. YouTube, Vimeo, Twitch, Netflix, Prime Video,
  Hotstar, JioCinema, SonyLIV, Zee5, Disney+, Hulu, Dailymotion and Spotify are
  tuned individually; every other site is handled by a general rule that finds
  the player box around any `<video>`.
- **Other extensions' panels are left alone.** Pop-ups and overlays that other
  extensions inject into the page keep their own colours — matched by the
  `data-no-dark-mode` marker, by King Ecosystem naming, and by the
  maximum-z-index overlay pattern most extensions use.
- **A keyboard shortcut you choose yourself.** Click the shortcut box in
  Settings and press any combination. It is handled inside the page, so it
  works identically in Chrome, Firefox desktop, Firefox for Android and King
  Browser — not only where the `commands` API exists.
- **Master on/off switch** in Settings.
- A "Turn on everywhere" banner in the pop-up while access to all sites has not
  been granted.
- Each site now explains *why* it is dark or not: your choice, the list mode,
  the schedule, or already-dark detection.
- "When to darken" moved into one setting: all the time, only while the system
  theme is dark, or only between two times of day — re-checked every minute so
  a time range takes effect on an open page.

### Fixed

- **Dark mode no longer stops working after the browser is closed and
  reopened.** The old toggle wrote a temporary entry that expired and relied on
  a registration that was never refreshed; registrations are now re-synced on
  install, on browser startup and every time the pop-up opens, and rules never
  expire.
- Settings saved under 1.0.0 are migrated on upgrade — `always`/`never` site
  rules are read and rewritten as `include`/`exclude`, so nothing you had
  excluded silently goes dark.
- `[hidden]` was being overridden by the pop-up's own layout rules, so no panel
  actually switched.
