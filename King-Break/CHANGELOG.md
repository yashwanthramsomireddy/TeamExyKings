# Changelog — King Break

All notable changes to this project are documented here.

## [1.0.3] — 2026-12-29

First public release. Chrome desktop and Firefox desktop.
1.0.2 was the first build published to the Chrome Web Store (29 Dec 2026);
1.0.0 and 1.0.1 were internal builds only. 1.0.3 renames the extension so
the Chrome and Firefox listings carry one identical name.

### Added

- Three independent reminders, each with its own on/off switch and interval:
  eye rest (20‑20‑20, 20 min default with a 20 s countdown), water (45 min
  default) and posture/stretch (30 min default).
- Eye‑break ring countdown in the popup, which marks the break done when it
  reaches zero.
- Active hours (default 9:30 am – 6:30 pm) and active weekdays (default
  Mon–Sat), including support for overnight windows.
- Snooze for 5, 15 or 60 minutes, from the notification on Chrome or from the
  popup on any platform.
- "Pause until tomorrow", and a one‑tap resume.
- Auto‑pause while idle or while the screen is locked, with a configurable
  threshold of 1–15 minutes. Returning to the keyboard starts a fresh
  interval.
- Notifications with **Done** and **Snooze 5 min** buttons on Chrome. On
  Firefox, where notification buttons are not available, clicking the
  notification opens King Break with the same two actions.
- Optional soft two‑note chime, synthesised with the Web Audio API. No audio
  files are bundled.
- Badge countdown on the toolbar icon: time to the next reminder, seconds
  remaining during an eye break, `zz` while paused.
- Daily breaks‑taken counter, day streak and best streak, all stored locally.
- Home, Settings and About as three views inside the popup — no separate
  options tab. A gear and an info icon in the popup header switch between
  them.
- About panel showing the version, the developer (Yashwanth Ram Somireddy),
  the TeamExyKings brand, contact and website, and links to the About,
  Privacy and Terms pages.
- Per‑reminder "Show it now" preview in Settings, and a reset that clears
  settings and counters.
- Restart‑safe scheduling: absolute next‑fire timestamps in `storage.local`,
  alarms rebuilt on every background wake‑up, and a one‑minute tick alarm that
  repairs a lost alarm. A reminder missed while the browser was closed starts
  a fresh interval instead of firing late.
- Pitch‑black TeamExyKings theme throughout, with 44 px touch targets and
  responsive layouts.

### Changed

- Renamed from "King Break — Eye, Water & Posture Reminders" to
  **"King Break - Eye, Water & Posture"** (33 characters) in both manifests,
  so the Chrome Web Store and Firefox Add-ons listings carry exactly the same
  name. The Chrome Web Store takes its listing title from `manifest.name`, so
  this needs a version upload to take effect there. `short_name` stays
  "King Break".

### Fixed before release

- Popup width: the fallback `@media (max-width: 379px) { width: 100vw }`
  was a feedback loop in a browser action popup — Chrome lays the popup out
  narrow first, the query matched, the vw width kept it narrow, and the
  query stayed true, so the popup locked itself well under its intended
  size. Replaced with a fixed `width: 420px; min-width: 420px`, which is
  also wider than before.
- Popup header: the brand title had `white-space: nowrap` with no
  truncation, so on a narrow popup "King Break" ran straight over the gear
  and info buttons and squeezed the info icon. The title now truncates with
  an ellipsis and the icon buttons hold their full 44 px.
- Action buttons: "Take it now" wrapped onto three lines. Button labels are
  now `nowrap` and the row shares width instead of stacking words.
- About rows: the developer name and contact email no longer wrap across
  two and three lines.

- Popup views: `.view { display: flex }` was overriding the `hidden`
  attribute, so Home, Settings and About all rendered at once, the back arrow
  never hid itself and the gear and info icons appeared to do nothing. A
  global `[hidden] { display: none !important }` now wins over every
  container that sets its own `display`.
- Popup width pinned to 380 px so the browser action no longer renders
  cramped, with the brand title on one line. Narrow phone screens still
  shrink to the viewport.
- Scrollbars themed black (track, thumb and corner) via `color-scheme: dark`
  plus explicit `scrollbar-color` and `::-webkit-scrollbar` rules, replacing
  the default white bar.
- Day chips now flex to fit one row instead of wrapping "Sat" onto its own
  line.
- Default settings are written to `storage.local` on install instead of being
  reconstructed from defaults on every read.

### Notes

- Desktop only. The Firefox Add‑ons listing is not marked Android‑compatible,
  so King Break does not appear on Firefox for Android or inside King Browser
  in this version.
- No host permissions, no content scripts, no network access.
