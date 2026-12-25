# King Break — Eye, Water & Posture Reminders

Gentle break reminders for people who sit at a screen all day. Three
independent timers — 20‑20‑20 eye rest, water and posture — with active hours,
snooze, idle auto‑pause and a local streak counter.

Free. No ads, no login, no accounts, no telemetry, no remote code, no network
access of any kind. Everything lives in your browser's local extension
storage.

**TeamExyKings** · Built by **Yashwanth Ram Somireddy** ·
[teamexykings.in](https://teamexykings.in) · Yashwanthramsomireddy@gmail.com

> King Break is a closed‑source product. The repository is private; this
> README ships with the source package for reference only.

---

## Version

**1.0.2** — see `CHANGELOG.md` and `RELEASE_NOTES_1.0.2.md`.

## Targets

| Target | Supported in v1 | Notes |
| --- | --- | --- |
| Chrome desktop | Yes | MV3 service worker, notification buttons, offscreen chime |
| Firefox desktop | Yes | MV3 event page, notifications without buttons |
| Firefox for Android | **No, not in v1** | See "Why Android is not in v1" below |
| King Browser (GeckoView) | **No, not in v1** | Same reason — it runs the Firefox Add‑ons build |

Chrome for Android has no extension support at all, so the Chrome package is
desktop‑only by definition.

The Firefox Add-ons listing for King Break must **not** be marked
Android‑compatible. The manifest deliberately omits
`browser_specific_settings.gecko_android` so AMO will not advertise it on
Android.

### Why Android is not in v1

King Break is only useful if a reminder arrives at the minute it is due. On
Android the browser process is suspended aggressively by the system, alarms are
coalesced or dropped while the browser is in the background, and a reminder
that arrives forty minutes late is worse than no reminder at all. Rather than
ship something that quietly fails, v1 is desktop‑only. The Android rules from
the brand brief (touch targets, responsive layouts, feature detection, no
`commands`, no `chrome_url_overrides`, no reliance on a live background page)
are still followed throughout the code, so an Android build is a scheduling
problem to solve later, not a rewrite.

---

## Features

**Three independent reminders**, each with its own on/off switch and interval:

- **Eye rest** — the 20‑20‑20 rule. Every 20 minutes (default), look at
  something about 20 feet / 6 metres away for 20 seconds. Opening the popup
  during an eye break shows a 20‑second ring countdown that marks itself done
  when it finishes.
- **Water** — every 45 minutes by default.
- **Posture / stretch** — every 30 minutes by default.

**Everything in one popup.** Home, Settings and About are three views inside
the browser action popup — there is no separate options tab. The header
carries a gear (Settings), an info icon (About) and a back arrow.

- **Home** — the next reminder with a live countdown, the eye‑break ring,
  Done / 5m / 15m / 1h, all three reminders at a glance, today's count and
  streak, and Pause until tomorrow.
- **Settings** — per‑reminder switches and intervals with a "Show it now"
  preview, active hours and days, idle pause, chime, badge, and a reset.
- **About** — version, the developer (Yashwanth Ram Somireddy), the
  TeamExyKings brand, contact and website, a one‑line privacy summary and
  links to the About, Privacy and Terms pages.

**Scheduling**

- Active hours (default 9:30 am – 6:30 pm) and active weekdays (default
  Mon–Sat). Overnight windows are supported: set "To" earlier than "From".
- Snooze 5 / 15 / 60 minutes from the notification or the popup.
- "Pause until tomorrow" — silences everything until the window next opens.
- Auto‑pause while you are away (idle or locked screen), with a configurable
  threshold. Coming back starts a fresh full interval instead of firing for
  the time you were gone.
- Reliable across restarts: every reminder's next fire time is stored as an
  absolute timestamp, alarms are rebuilt from those timestamps whenever the
  background wakes, and a one‑minute tick alarm repairs anything that drifted.
  A reminder missed because the browser was closed starts a fresh interval
  rather than firing retroactively.

**Notifications**

- Chrome: **Done** and **Snooze 5 min** buttons directly on the notification.
- Firefox: notifications have no buttons on that platform, so the notification
  says so and clicking it opens King Break with Done and Snooze.
- Optional soft two‑note chime, synthesised with the Web Audio API — no audio
  files ship with the extension.

**At a glance**

- Badge countdown on the toolbar icon: time to the next reminder, seconds
  remaining during an eye break, `zz` while paused.
- Daily breaks‑taken counter and a day streak, both stored locally.

---

## Permissions, and why each one is needed

| Permission | Why |
| --- | --- |
| `alarms` | The only way to schedule anything in MV3 once the background goes to sleep. Every reminder is an alarm. |
| `notifications` | To show the reminder itself. |
| `storage` | To keep your settings, next fire times and break counts in `storage.local`. |
| `idle` | To pause reminders while you are away from the computer and resume when you come back. |
| `offscreen` | **Chrome build only.** A Chrome MV3 service worker has no DOM and therefore cannot play audio; the optional chime is generated in a tiny offscreen document. Not present in the Firefox manifest, which does not need it. |

There are **no host permissions**. King Break never reads, injects into or
touches any web page, and has no content scripts.

---

## Layout

```
manifest.json               Chrome MV3 manifest
manifest.firefox.json       Firefox MV3 manifest (gecko id, no offscreen)
build.sh                    Builds both standalone zips into dist/
index.html                  Product page
privacy-policy.html         Privacy policy (required by both stores)
terms-of-service.html       Terms of service
README.md  CHANGELOG.md  RELEASE_NOTES_1.0.2.md  TESTING.md  LICENSE
icons/                      icon-16/32/48/128.png  (shipped in the extension)
docs/store_description.txt  all store listing copy, both stores
docs/app_icons/             amo_listing_icon_32x32/64x64, icon16/48/128/512
docs/store_promo_assets/    Marquee, PromoTile, SocialKit banner + poster
src/lib/                    api.js constants.js storage.js schedule.js stats.js
src/background/             background.js  (service worker / event page)
src/popup/                  popup.html .css .js   (Home + Settings + About)
src/offscreen/              offscreen.html .js    (Chrome chime only)
```

One codebase, two manifests. `src/lib/api.js` exposes
`const api = globalThis.browser ?? globalThis.chrome` plus a `supports` object
that feature‑detects every non‑universal API (notification buttons, badge
text, `action.openPopup`, idle, offscreen, local audio). Nothing in the code
branches on a browser name.

`commands` and `chrome_url_overrides` are not used anywhere, and there is no
`options_ui` — Settings lives in the popup.

---

## The two packages, and exactly what differs

`./build.sh` produces two **full standalone source zips** in `dist/`, both in
flat layout (contents at the root, no wrapper folder):

- `King-Break-Chrome-1.0.2.zip`
- `King-Break-Firefox-1.0.2.zip`

The code is identical in both. The differences are:

1. **`manifest.json`** — the only file whose contents differ, and the only
   one that matters.

   | | Chrome | Firefox |
   | --- | --- | --- |
   | background | `"service_worker": "src/background/background.js"` | `"scripts": ["src/background/background.js"]` |
   | permissions | `alarms, notifications, storage, idle, offscreen` | `alarms, notifications, storage, idle` |
   | add‑on id | — | `browser_specific_settings.gecko.id = kingbreak@teamexykings.in` |
   | data collection | — | `gecko.data_collection_permissions.required = ["none"]` |
   | minimum version | `minimum_chrome_version: "116"` | `gecko.strict_min_version: "140.0"` |
   | Android | n/a (Chrome has no Android extensions) | `gecko_android` deliberately absent |

2. **`src/offscreen/offscreen.html` and `src/offscreen/offscreen.js`** —
   present in the Chrome zip only. They exist solely because a Chrome service
   worker has no DOM and cannot play audio. Firefox plays the optional chime
   directly from its event page, so the folder is dropped from that package.

3. **`manifest.firefox.json`** — carried in the Chrome zip (it is the source
   of truth for the Firefox build) and absent from the Firefox zip, where it
   has already become `manifest.json`.

Nothing else differs — same `src/lib`, same background, same popup, same
icons, same docs.

`./build.sh --slim` builds the same two packages without `docs/`, the markdown
files and `build.sh`, if you would rather upload a minimal package.

## Loading it unpacked

- **Chrome** — `chrome://extensions` → Developer mode → Load unpacked → pick
  the project folder (or the unzipped Chrome package).
- **Firefox** — unzip the Firefox package, then
  `about:debugging#/runtime/this-firefox` → Load Temporary Add‑on → pick its
  `manifest.json`.

See `TESTING.md` for the full test pass.

---

## Known platform differences

| | Chrome desktop | Firefox desktop |
| --- | --- | --- |
| Notification buttons | Yes (Done / Snooze 5 min) | No — click the notification instead |
| Notification stays until dismissed | Yes (`requireInteraction`) | Auto‑dismisses on the OS timeout |
| Chime | Offscreen document | Played directly from the event page |
| `action.openPopup()` | Works, falls back to a tab | Works, falls back to a tab |
| Badge countdown | Yes | Yes |

---

© TeamExyKings. All rights reserved.
