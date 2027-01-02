# Changelog

## [1.14.1] — 2 Jan 2027

versionCode 22 · versionName 1.14.1

### Fixed
- **1.14.0 did not compile.** The auto-open UI lives in `AutoOpenCard`, a private composable
  that took only `sections`. The scheduled-start block was inserted there, but `autoStart` and
  `onAutoStartChange` were added to `SettingsScreen` instead — sixteen unresolved references.
  `AutoOpenCard` now takes both and `SettingsScreen` passes them down.

---

## [1.14.0] — 2 Jan 2027

versionCode 21 · versionName 1.14.0

### Added
- **Start automatically.** Settings → Auto-open round → a switch and a time. From then on a
  round starts at that time every day with nobody pressing Start, and taps inside apps too if
  that is switched on.

Four details that decide whether a thing like this actually works:

| Detail | Why |
|---|---|
| **Exact alarm**, not inexact like the daily reminder | "Start at 9 pm" drifting twenty minutes means the round is still running when it should be done. Falls back to inexact if the exact-alarm permission is off rather than not firing |
| **Tomorrow is booked on every firing**, skipped ones included | Android has no exact repeating alarm that survives doze, so a missed re-booking would end the schedule silently |
| **Re-armed on boot and on app update** | Alarms do not survive either. `BootReceiver` now handles the scheduled round as well as the reminder |
| **Skipped if a round is already running** | Or if nothing is installed to open |

### Implementation
- `autoopen/AutoStartScheduler.kt` — books the alarm, works out the next occurrence.
- `AutoOpenReceiver` handles `ACTION_AUTO_START`. The app list lives in DataStore, so this
  reads asynchronously under `goAsync()` with a 10 s timeout — a stalled read can never hold
  the broadcast open.
- `autoStartEnabled` / `autoStartHour` / `autoStartMinute` through `TesterPreferences`,
  `TesterRepository` and `TestersViewModel`. Default 9:00 pm, off.

---

## [1.13.1] — 1 Jan 2027

versionCode 20 · versionName 1.13.1 · `apps_config.json` configVersion 6, 31 apps

> **Config update 2 Jan 2027 — configVersion 6.** The six new apps are all in **Phase 8**
> together rather than split across 8 and 9. No code change; the app stays at 1.13.1.

### Added to the config
Six new apps as two phases:

| Phase | App | Package |
|---|---|---|
| 8 | Grocery List: Monthly Kirana | `com.teamexykings.grocery` |
| 8 | Milk Diary: Maid & Paper Log | `com.teamexykings.milkdiary` |
| 8 | What to Cook Today: Menu Pick | `com.teamexykings.whattocook` |
| 8 | Akshara: Kids Learning Games | `com.teamexykings.akshara` |
| 8 | Baby Vaccine & Growth Tracker | `com.teamexykings.babylog` |
| 8 | Kolam Maker: Rangoli Designer | `com.teamexykings.kolam` |

`playLink` and `optInLink` are empty on all six — none is on Play yet, so they read *Not
installed* until sideloaded.

### Changed
- **Every app is tappable.** The eight previously held back — Recruit Lens, King Log,
  Dream Loop, King Six, King App Backup, King System App Remover, Milk Diary and Baby Vaccine
  & Growth Tracker — are now `"autoTap": true`. Closed-testing purchases are test
  transactions, not real money, which was the reason behind half the exclusions.
- **Corrected two stale claims.** The Settings note and the FAQ both still said apps holding
  real data or paid items "stay switched off in the config", which stopped being true the
  moment the flags flipped. Both now say every app is tappable and point at the per-app
  `autoTap` flag as the way to exclude one.

## [1.13.0] — 31 Dec 2026

versionCode 19 · versionName 1.13.0

### Changed
- **The accessibility service is no longer required.** Making it a condition of using the app
  forced a choice between King Testers and GPay, because banking apps refuse to run while any
  accessibility service is enabled. It is now the **last** item in the startup checklist, under
  an **Optional** heading, and never holds the dialog open. Left off, a round opens every app
  exactly as the older builds did — only tapping inside apps is lost.
- **Modify system settings is optional too.** It only powers Keep screen on; it was never
  needed to open apps.
- Four required permissions remain, all of which the round itself cannot work without:

  | Required | Without it |
  |---|---|
  | Notifications | No progress, no Pause / Resume / Stop |
  | Appear on top | Android blocks the launch; nothing opens at all |
  | Battery — Unrestricted | Alarms get deferred and a long round stalls |
  | Alarms & reminders | Gaps drift instead of staying exact |

- **The pop-up now waits for a tap.** It used to vanish the instant the last required item was
  granted, which whipped the optional rows away before they could be used. It stays until
  **Start using the app** is pressed; that button is disabled while anything required is still
  missing, and the dialog does not reappear once dismissed unless something required is off at
  the next launch.

### Added
- FAQ entry: *Do I have to turn the accessibility service on?*

---

## [1.12.0] — 28 Dec 2026

versionCode 18 · versionName 1.12.0

### Added
- **Auto-tap service switch on the Home card.** GPay and other banking apps refuse to run
  while any accessibility service is enabled — their security check, not a fault in either
  app — so the kill switch had to be reachable without digging through Settings.
  Off is one tap and takes effect immediately, via `AccessibilityService.disableSelf()`.
- FAQ entry: *GPay or my banking app stopped working*.

### Asymmetry worth knowing
Off is instant; **on is not possible from inside the app**. Android does not let a service
enable its own accessibility service, by design — the switch opens Settings → Accessibility
instead, and the startup pop-up offers the same button. There is no way around this and no app
can do it.

### Changed
- **The startup checklist no longer traps you.** With all six items blocking, turning the
  service off for GPay meant the next launch demanded it straight back — stuck between the two.
  When the service was switched off deliberately from the Home card, the accessibility row is
  now shown as optional: greyed tick, still has its **Turn on** button, but does not hold the
  dialog open. The flag clears the moment the service is seen enabled again, so a service that
  is off for any other reason still blocks as before.

---

## [1.11.0] — 28 Dec 2026

versionCode 17 · versionName 1.11.0

### Fixed
- **Double back did not close the app.** `AlertDialog` consumes the back press itself, so the
  second press hit the dialog's own dismiss and set `showExit = false`. The `BackHandler`
  behind it never saw it, because the dialog window is in front. `KingDialog` now takes an
  `onBack` lambda; when given, it stops consuming back and hands the press over, so the exit
  dialog routes it to `onExit`.

### Changed
- **One dialog shell for the whole app**, `ui/components/KingDialog.kt`: pitch-black ground
  (`#000000`), 1 dp white outline, body that scrolls, card capped at 85% of screen height.
  All seven `AlertDialog`s were converted to it — exit, clear test log, report a bug, hide app,
  privacy, changelog, credits.
- **Button labels never wrap.** Drawn on one line with `softWrap = false`, and the two-across
  layout is used only when both labels are 12 characters or fewer; anything longer stacks full
  width. "No, Stay" breaking into "No," / "Stay" is the case this prevents.
- Exit pop-up text is now **Exit App? / Are you sure you want to close the application? /
  No, Stay · Yes, Exit**.
- The startup permission checklist moved from `Surface1` + grey outline to the same pitch black
  + white outline.
- The reminder **time picker** is the Android platform dialog, not Compose, so it cannot use
  `KingDialog`. Given a matching XML theme instead — `Theme.KingTesters.TimePicker` with a
  pitch-black rounded background and white stroke — rather than left as the system grey card.

### Added
- `res/drawable/dialog_pitch_black.xml`, and `text_primary` / `text_secondary` in `colors.xml`
  for the XML-themed dialogs, which cannot read the Compose palette.

### Note on body text
Body sentences still wrap — a sentence has to. The no-wrap rule covers titles and button
labels, which are the ones that break badly mid-phrase.

---

## [1.10.1] — 28 Dec 2026

versionCode 16 · versionName 1.10.1

### Fixed
- **1.10.0 did not compile.** The `tapSeconds` property was never added to `AutoOpenStep`: the
  edit that was supposed to add it matched on text that did not exist in the file, so it did
  nothing, and the five call sites referred to a field that was not there. Added.

---

## [1.10.0] — 28 Dec 2026

versionCode 15 · versionName 1.10.0

### Changed
- **Tap length is random per app, derived from that app's own gap.** It was a fixed value set
  with a slider, which fitted no gap well: 45 s inside a 5 min gap left the app idle for more
  than four minutes, and the same 45 s inside a 1 min gap ran right up to the next launch.
  Each step's window is now worked out when the round is planned, from its own distance to the
  next open — random between 40% and 100% of what the gap allows, always ending 10 s before
  the next app is due.

  | Gap | Tap window |
  |---|---|
  | 60 s | 20–50 s |
  | 90 s | 32–80 s |
  | 150 s | 56–140 s |
  | 300 s | 116–290 s |

- Ceiling raised from 120 s to 290 s, since the gap is now the real limit.

### Removed
- The **Tap for** slider, and the stored seconds behind it (`autoTapSeconds`,
  `setAutoTapSeconds`, `KEY_AUTO_TAP_SECONDS`, `DEFAULT_SECONDS`). Nothing left to choose.
- The **Tap inside apps** switch stays: it is the only way to stop tapping without turning off
  the accessibility service, and the per-app `autoTap` flag in the config is still what decides
  which apps are eligible.

### Changed (storage)
- Round plans gained a sixth field for the per-step window. Plans written by 1.9.x still load,
  and fall back to a window derived from the default gap.

---

## [1.9.2] — 28 Dec 2026

versionCode 14 · versionName 1.9.2

### Fixed
- **Tapping worked in one or two apps and nothing else.** `onAccessibilityEvent` called
  `scheduleTap()` on every `TYPE_WINDOW_STATE_CHANGED` from the target app, and `scheduleTap()`
  cancels the pending tap before posting a new one. Any app emitting those events more often
  than the 1.8 s tap delay — a splash screen, a transition, an animated or navigating UI —
  pushed its own tap into the future indefinitely and was never tapped. Only apps that went
  quiet got through, which is why a music player worked once playback started and the rest did
  not. The handler now does nothing; the loop never needed prodding, since `tapOnce()` always
  reschedules itself.
- **Controls that take a click without the `isClickable` flag were skipped.** Collection now
  also accepts a node whose action list contains `ACTION_CLICK`.
- **Visibility filtering was unconditional.** Some toolkits report an on-screen control as not
  visible to the user. Visibility is now preferred but dropped if insisting on it would leave
  nothing to tap.

### Changed
- **The tap count only counts taps that landed.** `performAction` returns false when a control
  will not take a programmatic click; those were being counted. A number going up while nothing
  happened on screen was worse than no number.

### Added
- Settings shows `Last result: <app> — 14 taps of 22 controls`, or `no tappable controls found
  on screen`, or `22 controls found, none accepted a tap`. Those are three different faults and
  were previously indistinguishable.

---

## [1.9.1] — 27 Dec 2026

versionCode 13 · versionName 1.9.1

### Fixed
- **Tapping did nothing during a round.** Three faults, all in 1.8.0:
  1. **The gate read stale memory.** `_autoTap` is an in-memory `StateFlow` populated only by
     `AutoOpen.load()`, which is called from the Settings and Home composables — never from the
     alarm receiver. During a round the app is in the background and Android starts a fresh
     process per alarm, where the flow is back to its `false` default, so the gate shut and the
     tap was skipped. The gate now reads `SharedPreferences` directly
     (`autoTapEnabled()` / `autoTapSecondsFor()`), which is process-independent.
  2. **`isReady()` required the service to be bound already.** In a fresh process the
     accessibility service may not have bound when the alarm fires, so that step was skipped
     too. `beginSession()` now arms the session regardless and `onServiceConnected()` picks it
     up; the only cost is a slightly shorter first session. Replaced by `isBound()`, used for
     display rather than gating.
  3. **No feedback at all**, so a shut gate was indistinguishable from a broken one.
- **`holdScreenAwake()` had the same stale-memory fault.** Resume arrives from the notification
  action, which can also be a fresh process. Now reads the pref.

### Added
- Every gate records *why* it closed. Settings shows `Last open: <app> — not tapped, <reason>`,
  the service state (off / on, not running yet / running), how many installed apps are tappable,
  and the running tap count. The round notification carries the tap count and the same note.
- **Test tapping now** in Settings — opens the first tappable app and taps it immediately, so
  the chain can be verified in one press instead of waiting out a round.
- Settings calls out the likely cause when nothing is tappable: an `apps_config.json` in the
  repo that predates `autoTap`, where every app reads as off.

### Changed
- Trimmed the tap blocklist from 37 entries to 32, grouped by what they would cost. Dropped
  *allow, deny, permission, share, send, submit, report, premium*: the first three belong to
  system dialogs, which are a different package, so a session stops rather than tapping them —
  listing them only cost coverage inside the app itself. Removed a duplicate *uninstall*.

---

## [1.9.0] — 27 Dec 2026

versionCode 12 · versionName 1.9.0

### Changed
- **Start round opens the first app immediately.** It used to add a random 1–5 minute gap
  before the *first* app too, so pressing Start appeared to do nothing for minutes. The first
  open is now 1.5 s away; every app after it keeps the random 1–5 minute spacing, still phase
  by phase.
- **The startup prompt is now a permission checklist.** Six rows, each with a green tick or a
  red ring and its own **Turn on** button that goes straight to the page granting it:

  | Row | Checked with | Why the round needs it |
  |---|---|---|
  | Notifications | `areNotificationsEnabled()` | Progress, and Pause / Resume / Stop |
  | Appear on top | `Settings.canDrawOverlays()` | Android 10+ blocks background launches without it |
  | Accessibility — auto-tap | `ENABLED_ACCESSIBILITY_SERVICES` | The only API that can tap inside another app |
  | Battery — Unrestricted | `isIgnoringBatteryOptimizations()` | Otherwise alarms get deferred part way through a long round |
  | Alarms & reminders | `canScheduleExactAlarms()` | Keeps each gap exact |
  | Modify system settings | `Settings.System.canWrite()` | Holds the screen on during a round |

  It stays up until all six are on — no dismiss, no back, no tap-outside — and re-reads every
  row on resume, so ticks fill in as you return from each page and it closes itself on the last
  one. The header counts how many are done.
- Granting the accessibility service here does **not** start any tapping. The **Tap inside
  apps** switch is still a separate gate, and with it off the service sits inert.
- Added an **Allow restricted settings** hint with a button to App info, for the Android 13+
  block on granting a sideloaded app these permissions. It is a hint, not a row, because
  Android exposes no way to read whether it has been tapped.

### Added
- `util/AppPermissions.kt` — checks and intents for notifications, battery and exact alarms.
- `ui/permissions/StartupPermissionPrompt.kt` — the checklist.
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` in the manifest, so the battery row shows the one-tap
  dialog instead of the full optimisation list.

### Removed
- `OverlayPermissionPrompt` in `ui/autoopen/AutoOpenHome.kt`, replaced by the checklist, along
  with its 13 now-dead imports.

---

## [1.8.1] — 27 Dec 2026

versionCode 11 · versionName 1.8.1

### Fixed
- **Switches cut off on wide screens.** The label column beside each switch had no width
  weight, so it measured at its intrinsic width and pushed the switch off the edge. Affected
  **Keep screen on**, **Daily reminder** and **Tap inside apps**; all three label columns now
  take `weight(1f)`.

### Changed
- **Startup prompt covers the auto-tap accessibility service.** It previously asked only for
  *Display over other apps*. It now lists whatever is still missing with a button for each, so
  both can be granted in one trip. The accessibility service is required only while **Tap
  inside apps** is on — with tapping off the prompt never appears for it. When the prompt is up
  for the overlay anyway, the accessibility section shows as optional.

---

## [1.8.0] — 27 Dec 2026

versionCode 10 · versionName 1.8.0

### Added
- **Tap inside apps.** During an auto-open round, once an app has been launched the app can
  tap that app's visible controls at random, so a round exercises screens instead of only
  cold-starting each app. New `autotap/KingAutoTapService.kt`.
- Settings → Auto-open round gains a **Tap inside apps** switch, a **Tap for** slider
  (15–120 seconds per app, default 45) and a button to open accessibility settings. The home
  screen card shows whether tapping is active.
- `apps_config.json` gains a per-app **`autoTap`** flag. `configVersion` is now `3`.

### How it is held back
Random tapping is destructive, so every gate below has to be open before a single tap happens:

1. The **Tap inside apps** switch is on (off by default).
2. The **King Testers auto-tap** accessibility service is enabled by hand in
   Settings → Accessibility. There is no other API that can click inside another app.
3. An auto-open round is running — tapping never happens outside one.
4. The app in front is the one the round just launched. Anything else (launcher, Play Store,
   a permission dialog) and tapping pauses until the target is back.
5. That app's config entry sets `"autoTap": true`.

Within a session it also never touches text fields or password fields, so nothing is typed and
the keyboard never opens, and it skips any control whose text or content description contains
*delete, remove, uninstall, clear, reset, erase, wipe, format, buy, purchase, subscribe,
upgrade, pay, checkout, donate, premium, sign out, log out, revoke, unlink, disconnect,
factory, restore, export, import, share, send, submit, report, permission, allow, deny,
overwrite, discard, unsubscribe*.

### Config defaults
`autoTap` is **false** for the six apps where a stray tap costs real data or real money:

| App | Why it is off |
|---|---|
| King Log | Bank, card and password entries |
| Recruit Lens | Live candidate data and Play Billing |
| Dream Loop | Supabase-backed journal entries and Play Billing |
| King Six | Live Play Billing products |
| King App Backup | Writes and restores backups |
| King System App Remover | Uninstalls apps |

The other 19 are **true**. Any of them can be changed in `docs/apps_config.json` without a
rebuild — it is remote config like everything else in that file.

### Changed
- In-app FAQ corrected: the old "nothing is ever tapped for you" answer was no longer true of
  the auto-open round. Replaced with three honest entries covering what tapping does, what it
  skips and why it is opt-in per app.
- Stored round plans gained a fifth field. Plans written by 1.7.0 still load, with tapping off.

### Still open
- `latestVersionCode` is `0` for all 25 apps in the live config, so no Update button can
  appear. Set it per app in `docs/apps_config.json`; no rebuild needed.
- Auto-opens and auto-taps are not written to the test log.
