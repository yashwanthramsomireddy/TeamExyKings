# King Timer

**Timers, stopwatch and alarms in your browser toolbar.**
A TeamExyKings extension by Yashwanth Ram Somireddy.
Free, no ads, no login, no telemetry, no remote code.

| | |
|---|---|
| Version | 1.0.0 |
| Manifest | V3, single codebase |
| Targets | Chrome desktop, Firefox desktop, Firefox for Android (also used inside King Browser) |
| Firefox add-on id | `kingtimer@teamexykings.in` |
| Firefox minimums | 140 desktop, 142 Android |
| Contact | Yashwanthramsomireddy@gmail.com |
| Source | Private repository. This extension is **not** open source. |
| Licence | Proprietary, All Rights Reserved — see `LICENSE` |

---

## Features

**Timers**
- Up to five named timers running at the same time. The sixth is
  refused rather than queued: the preset chips, Start and Pomodoro buttons
  disable themselves at the cap and the popup says why. Paused and finished
  timers do not count towards it.
- One-tap presets: 1, 5, 10, 25 minutes, plus any custom minutes and seconds.
- Pause, resume, reset, +1 minute, repeat, remove.
- Progress bar and live countdown while the popup is open.
- Toolbar badge shows the time left on the soonest timer (desktop only).

**Stopwatch**
- Start, stop, resume, reset.
- Laps to hundredths of a second, with split and total per lap.
- "Copy laps" puts the whole table on the clipboard, tab separated.

**Alarms**
- Ring at a clock time: once, every day, or Monday to Friday.
- Turn individual alarms on and off without deleting them.

**Pomodoro**
- One button starts a 25 minute focus timer. When it finishes, the finished
  card offers the 5 minute break. That is the whole Pomodoro feature; there are
  no cycle counts or long-break rules by design.

**When something finishes**
- System notification plus a looping tone until you dismiss it.
- Four bundled tones (Chime, Bell, Digital, Soft), volume control, and a
  "stop ringing after" setting (default 2 minutes, or never).
- Chrome notification buttons: Dismiss and +5 min.

**Settings and About, both inside the popup**
- No separate options tab. The gear and the info button in the title bar open
  panels in the same popup.
- About shows the developer, the TeamExyKings brand, the version and which
  build is running (Chrome desktop, Firefox desktop, or Firefox for Android /
  King Browser, detected at runtime).

---

## Theme

Pitch black (`#000000`) and white, built for OLED screens.

`css/popup.css` is monochrome on purpose — `tools/verify.py` fails the build if
any colour with a channel spread above 8 appears in it. The single colour in
the interface is `--accent`, which `js/theme.js` sets on `<html>` from the
user's setting, and every tint is derived from it with `color-mix()`:

| Accent | |
|---|---|
| White | default, fully monochrome interface |
| Rose, Amber, Emerald, Sky, Violet | optional |

The accent drives the active tab, primary buttons, progress bars, focus rings
and the "finished" toolbar badge. Changing it applies instantly, before the
write to storage comes back.

**Scrolling.** The body is a flex column that never scrolls; `<main>` is the
only scroll container, so the title bar, banners and tabs stay put. Scrollbars
are styled thin and dark on both engines (`scrollbar-color` for Gecko,
`::-webkit-scrollbar` for Blink), and `color-scheme: dark` keeps the native
form controls dark. Desktop popups cap at 600px; on touch devices the popup
takes the full `100dvh`.

---

## How it keeps time

This is the part worth knowing before changing any of it.

- **Nothing counts down in the background.** A timer is stored as an *end
  timestamp* in `storage.local`. There is no `setInterval` anywhere outside an
  open popup, and the popup's interval only redraws, it never decides anything.
- **The browser does the waking.** Each running timer and enabled alarm has one
  `alarms` entry. A 1 minute periodic alarm refreshes the badge.
- **`reconcile()` is the single source of truth.** It compares stored end times
  with the wall clock, marks what is due, and reports what finished more than a
  few seconds ago as *missed*. It is idempotent, so the background page and the
  popup can both call it without double-ringing.
- **The background page is treated as disposable.** It holds no authoritative
  state and re-reads storage on every wake. On Android it may not be running at
  all, which is exactly the case `reconcile()` exists for.
- The popup also fires a timer the moment it hits zero while open, because
  Chrome does not guarantee sub-minute alarm precision.
- **The five-timer cap is enforced inside `mutate()`**, not before it. Every
  path that can start a countdown — create, resume, and adding time to a
  finished timer — checks the running count in the same serialised
  read-modify-write that would store it, so two fast taps cannot both pass the
  check. Those calls return `LIMIT_ERROR` instead of a timer; the popup shows
  the note and the background raises a notification when a snooze is refused.

---

## Android behaviour (Firefox for Android and King Browser)

King Timer is best-effort on Android. This is stated in the store listing and in
the extension's own Settings panel, not just here.

| Feature | Android |
|---|---|
| Timers, stopwatch, alarms | Full |
| Ringing on time | **Only while the browser is running.** If the browser was closed or killed by the system, the timer does not sound. |
| Missed timers | Shown in the popup as *"Timer X finished at HH:MM"* the next time you open it |
| System notifications | Used when available; otherwise the popup shows an in-page banner with the tone instead |
| Toolbar badge countdown | Not available (Firefox for Android has no action badge) — the setting is hidden |
| Keyboard shortcuts | Not used anywhere in this extension |
| Right-click / context menu | Not used anywhere in this extension |

Nothing in the UI depends on hover, right-click or a keyboard shortcut. The
popup is `min(100vw, 360px)` wide with 44px minimum touch targets, so it works
on a phone screen as well as a desktop popup.

### King Browser

King Timer is **not** bundled inside King Browser. Users install it from the
Firefox Add-ons listing through King Browser's Extensions button, so it updates
from the store like any other add-on. (Bundling a copy caused a same-id conflict
and blocked store updates with BTM — the same mistake is not repeated here.)

---

## Permissions

| Permission | Why it is needed | Where |
|---|---|---|
| `alarms` | Wake the extension at the exact moment a timer or alarm is due, instead of running a loop | Both |
| `notifications` | Tell the user a timer finished | Both |
| `storage` | Keep timers, alarms and settings on the device | Both |
| `offscreen` | Play the tone — a Chrome service worker has no DOM and cannot play audio | Chrome only |

No host permissions. No `tabs`, `activeTab`, `scripting`, `contextMenus`,
`commands` or `idle`. The extension cannot read any web page, and makes no
network request of any kind. The Firefox manifest declares
`data_collection_permissions.required = ["none"]` for AMO.

`commands` and `chrome_url_overrides` are deliberately never used, as they are
unsupported on Firefox for Android.

---

## The two packages

Each release ships as two complete, standalone packages:

- `King-Timer-Chrome-v1.0.0.zip`
- `King-Timer-Firefox-v1.0.0.zip`

They are built from the same code and **differ in exactly three files**:

1. **`manifest.json`** — the only real difference.
   - Chrome: `background.service_worker`, the `offscreen` permission, and
     `minimum_chrome_version: 116`.
   - Firefox: `background.scripts`, the add-on id `kingtimer@teamexykings.in`,
     the data-collection declaration, and minimum versions 140 desktop /
     142 Android.
2. **`offscreen.html`** — Chrome only.
3. **`offscreen.js`** — Chrome only.

Everything else is byte-identical. `tools/build.sh` diffs the two trees after
building and warns if anything else has drifted apart.

---

## File layout

```
manifest.json              The package's manifest (Chrome or Firefox flavour)
background.js              Alarms, ringing, notifications, messages
offscreen.html/.js         Chrome package only: audio host for the service worker
popup.html                 Popup markup: timers, stopwatch, alarms, settings, about
css/popup.css              Pitch-black monochrome theme
js/api.js                  browser/chrome shim + feature detection
js/store.js                storage.local layer, keys and defaults
js/engine.js               Timers, alarms, reconcile(), badge  (shared)
js/theme.js                Accent list and the one CSS property that applies it
js/format.js               Time formatting
js/sounds.js               Tone catalogue + looping player
js/popup.js                Popup UI
icons/                     16, 32, 48, 128
sounds/                    chime, bell, digital, soft (WAV, generated)
index.html                 Product page
privacy-policy.html        Privacy policy
terms-of-service.html      Terms
README.md                  This file
LICENSE                    Proprietary, All Rights Reserved
CHANGELOG.md               Latest version only
RELEASE_NOTES_1.0.0.md     Release notes and submission checklist
docs/store_description.txt Store copy, single purpose, permission justifications
docs/TEST_STEPS.md         Manual test pass for Chrome, Firefox and Android
docs/app_icons/            amo_listing_icon_32x32/64x64, icon16/48/128/512
docs/store_promo_assets/   Marquee, PromoTile, SocialKit banner and poster
tools/make_icons.py        Regenerates icons and all store art
tools/make_sounds.py       Regenerates the four tones
tools/verify.py            Manifest, asset, import and theme checks
tools/smoke-test.mjs       Engine tests, run with run-smoke-test.sh
```

`js/api.js` exposes `const api = globalThis.browser ?? globalThis.chrome` and a
`CAN` object; every non-universal API goes through it and degrades quietly.

The working copy additionally holds `manifest.firefox.json` and
`tools/build.sh`, which produce the two packages above and are not shipped
inside them.

---

## Building and checking

```bash
python3 tools/verify.py        # manifests, assets, imports, theme rules
bash tools/run-smoke-test.sh   # engine logic, no browser needed
python3 tools/make_icons.py    # only if the icon art changes
python3 tools/make_sounds.py   # only if the tones change
bash tools/build.sh            # writes both packages into dist/
```

### Loading it unpacked

- **Chrome** — `chrome://extensions` → Developer mode → Load unpacked →
  `dist/chrome/`.
- **Firefox desktop** — `about:debugging#/runtime/this-firefox` → Load Temporary
  Add-on → `dist/firefox/manifest.json`.
- **Firefox for Android** — install the signed build from the Add-ons listing,
  or use a Nightly custom add-on collection for testing.

---

## Known limits

- Chrome does not guarantee alarm precision below one minute. The popup covers
  this while it is open; a 30 second timer with the popup closed may ring a few
  seconds late.
- The badge updates once a minute when the popup is closed, so it may read one
  minute behind at a glance.
- The stopwatch counts real elapsed time from stored timestamps, so closing the
  popup or restarting the browser does not lose or distort it.

---

&copy; TeamExyKings &middot; [teamexykings.in](https://teamexykings.in)
