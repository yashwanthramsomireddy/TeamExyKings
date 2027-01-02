# King Testers

A local-use helper APK for the TeamExyKings closed-testing group. **Not for the Play Store.**
It lists the apps under test, opens them in one tap, keeps each tester's daily checklist and
makes feedback easy to send back.

The tester does the testing. King Testers never automates anything inside another app — no
simulated taps, no timers that launch apps, no auto-advance.

- **Package:** `com.teamexykings.kingtesters.personal`
- **Version:** 1.7.0 (versionCode 9)
- **Distribution:** signed APK, sideloaded. Private repo.
- **Contact:** Yashwanthramsomireddy@gmail.com

---

## Stack

Native Kotlin + Jetpack Compose + Material 3, MVVM with manual factories, DataStore
(Preferences), Navigation Compose, SplashScreen API, kotlinx.serialization.

| Setting | Value |
|---|---|
| minSdk | 29 |
| compileSdk / targetSdk | 36 |
| AGP | 8.9.1 |
| Gradle | 8.11.1 |
| JVM target | 17 |

Pitch-black AMOLED theme with a white accent, same as King Calc. Free, no ads, no login.
`INTERNET` is used for one thing only: downloading the app list (see below). Nothing is uploaded.

---

## What it does

**Home**
Apps grouped into **Live on Google Play** and **Closed testing** phases, each section showing how
many of its apps are finished today. Every row has the launcher icon, the name, the installed
version and an **Open** button beside the name. When the installed build is older than the one
released, a red-glow **Update** button sits next to Open. Not-installed apps show **Get**, which
opens the closed-testing opt-in link if one is set, else the store page. The header card shows
today's overall progress, how many updates are waiting, and a **Next app** button.

**Per-app page**
**Next app** and **Hide** at the top, then the app header with Open (and Update when there is
one), the test checklist for that app, progress for the app and the day, **Send feedback**,
**Report a bug** with a short note, and the Play feedback/testing page.

**Checklists**
Reset daily at midnight so each day is a clean run. Fourteen days of tick history is kept
internally; the test log keeps the full picture.

**Daily reminder**
Off by default. The tester turns it on in Settings and picks a time; they get one
notification a day — "Today's apps to test" — with how many apps are still pending.
Uses an inexact alarm, so no exact-alarm permission is needed, and it re-arms after reboot.

**Tap inside apps** (optional, off by default)
During an auto-open round, once an app is launched the app can tap that app's visible controls
at random, so a round exercises screens rather than only cold-starting each app. How long is
random per app and derived from that app's own gap to the next open — 20–50 s inside a one
minute gap, 116–290 s inside a five minute one — always ending 10 s before the next launch. Needs the **King Testers auto-tap** accessibility service switched on by hand — that is the
only Android API able to click inside another app. It only taps while a round is running, only
inside the app the round just launched, and only for apps whose config entry sets
`"autoTap": true`. Text fields are never touched. See *Tapping, and why it is fenced in* below.

**Start automatically** (optional, off by default)
Settings holds a switch and a time. A round then begins at that time every day with nobody
pressing Start, tapping included if that is on. Exact alarm, re-armed after a reboot or an app
update, and tomorrow's run is booked on every firing — including the ones it skips because a
round is already going, since Android has no exact repeating alarm that survives doze.

**Test log**
Local history of opens, ticks, completions, bug notes and store visits. Exportable as plain
text (share sheet) or as a `.txt` file to send back.

**Feedback mails**
Pre-filled with the tested app's name, version, package, the device details and the tester's
name, in the standard TeamExyKings support format. Subject and body are set in the `mailto:`
URI as well as the extras, so Gmail does not open an empty draft.

---

## The app list — changing it without a new APK

The list is read from, in order:

1. **Remote** — `https://teamexykings.in/King-Testers/apps_config.json`, downloaded on app open
   (throttled to once an hour) and cached. Set in `AppsConfigLoader.REMOTE_URL`. If the custom
   domain fails, it retries the same file straight from the repo at
   `https://raw.githubusercontent.com/yashwanthramsomireddy/TeamExyKings/main/King-Testers/apps_config.json`.
   The `yashwanthramsomireddy.github.io` address is deliberately **not** the fallback: with the
   custom domain configured, Pages 301s it to `http://teamexykings.in`, so it dies with the
   domain, and the redirect drops to cleartext which the app refuses anyway.
2. **Cached** — the last good download, used offline.
3. **Bundled** — `app/src/main/assets/apps_config.json`, shipped in the APK.

**To change what testers see:** edit `docs/apps_config.json`, commit it to the `King-Testers`
folder of the public TeamExyKings website repo. Testers pick it up on next open, or immediately
with **Settings → Check for app list update**. No rebuild, no re-sending the APK.

Folder names on GitHub Pages are case-sensitive, so it must be `King-Testers/`, matching
`REMOTE_URL` exactly. Each request carries a `?t=<timestamp>` and no-cache headers, because
GitHub Pages serves behind a CDN and would otherwise hand back a copy up to ten minutes old.
Pages itself still takes a minute or two to publish a commit.

Keep `app/src/main/assets/apps_config.json` in step with it so a fresh install starts sensible.

One entry:

```json
{
  "name": "King Something",
  "package": "com.teamexykings.kingsomething",
  "category": "closed",
  "phase": 3,
  "playLink": "https://play.google.com/store/apps/details?id=com.teamexykings.kingsomething",
  "optInLink": "https://play.google.com/apps/testing/com.teamexykings.kingsomething",
  "latestVersionCode": 0,
  "latestVersionName": "",
  "enabled": true,
  "checklist": [
    "Open the app and reach the main screen",
    "Try the main feature end to end",
    "Note any bug, crash or slow screen"
  ]
}
```

- `category` — `"live"` puts it in the Live on Google Play block, anything else in a phase.
- `phase` — `0` for live apps, `1..n` for closed testing. Apps with `phase: 0` that are not
  live land in an "Other apps" block.
- `latestVersionCode` — **the update check.** `0` means don't check. Set it to the versionCode
  you released and every tester on an older build sees the red Update button. There is no public
  Play API for "latest version of package X", so this number is the source of truth.
- `latestVersionName` — shown on the badge as "Update to 6.6.0". Optional.
- `playLink` and `optInLink` are optional. Empty `playLink` falls back to
  `market://details?id=<package>`.
- `enabled: false` hides an app without deleting its entry.
- This file is the only source of apps. Testers cannot add their own — a tester can hide an app
  from their own list, and undo that from Settings, and nothing else.

### Current phases

| Block | Apps |
|---|---|
| Live on Google Play | King Calc, Recruit Lens, King Estate |
| Phase 1 | King Music & Video Player, King Log, Dream Loop |
| Phase 2 | King Craft, King PDF Reader, King Audio Trimmer |
| Phase 3 | King Six, King Info, King Browser |
| Phase 4 | King QR, King Color Picker, King GPS Camera |
| Phase 5 | King Sudoku, King Kids Drawing, King Random |
| Phase 6 | King Compass, King Travel, King Parking |
| Phase 7 | King App Backup, King System App Remover, King Grid, King Reel |

Apps visibility uses a `<queries>` declaration for the launcher MAIN intent, so installed apps
are visible and launchable **without** `QUERY_ALL_PACKAGES`.

---

## Package names in this build

The starter list uses these. Three were worth a second look:

| App | Package | Note |
|---|---|---|
| King Calc - Calculator | `in.teamexykings.kingcalc` | **`in.` prefix**, not `com.` — as created in Play Console |
| King Color Picker | `com.teamexykings.kingcolorpicker` | not `.kingcolor`, which was only an early working alias |
| King App Backup | `com.teamexykings.kingappbackup` | confirmed from its Play closed-testing link |

Every other entry is `com.teamexykings.*`: `recruitlens`, `dreamloop`, `kinglog`, `kingsix`,
`kingestate`, `kinginfo`, `kingcraft`, `kingbrowser`, `kingaudiotrimmer`, `kingkidsdrawing`,
`kingsudoku`, `kingqr`, `kingrandom`, `kingcompass`, `kinggrid`, `kingtravelcheck`,
`kingparking`, `kingsystemappremover`, `kinggpscamera`, `kingpdfreader`, `kingplayer`.

Deliberately left out: **AppLocker / Device Care Plus** (personal use only) and
**King Calc Watch** (Wear OS — no phone launcher intent, so it cannot be launched from here).

**Links, as of 18 Dec 2026.** Live on Play (store `playLink`): King Calc, Recruit Lens,
King Estate. In closed testing (`optInLink` → `play.google.com/apps/testing/<package>`): the
other 21. King Estate carries both — a store link and its testing link, since the closed track
is still open.

Where `playLink` is empty the Store page button falls back to `market://details?id=<package>`,
which is the right behaviour for an app that is only in closed testing. On an app's page, the
**Play feedback / testing page** button opens the closed-testing page when there is one — that
is where testers leave Play feedback — and the store listing otherwise.

---

## One build

`gradlew assembleRelease`, or double-click `build.bat`, produces a single APK:
`dist\King-Testers-Personal-v<version>.apk`.

The shared (tester) flavour was removed in 1.7.0. Auto-open, its receiver and its permissions
live in the main source set now, so this APK always has them.

**The applicationId is `com.teamexykings.kingtesters.personal`, on purpose.** This build
contains the auto-open round, so it must not be able to update a tester's install by accident:
a different package means sending it to someone installs a visibly separate app rather than
replacing theirs.

**Testers are frozen on the APK they already have** (`com.teamexykings.kingtesters` 1.1.0).
They keep receiving app-list changes, because those come from `apps_config.json` over the
network — but not a new APK, since this project no longer builds one. Add a flavour back if
that is ever needed.

**Auto-open:** Start round / Stop sit at the top of the home screen, with the fuller card in
Settings. The round follows the home screen's order — Live, then Phase 1, Phase 2 and so on —
shuffling only within a phase, spacing apps 1–5 minutes apart and opening each once per loop,
one alarm at a time. `autoOpenOrder()` in `autoopen/AutoOpenModels.kt` builds the order for one
loop; Settings sets how many loops (1–5, default 2) the round repeats it.

While a round runs the notification carries **Pause / Resume / Stop**, and the screen timeout is
held at 30 minutes (WRITE_SETTINGS) so the display does not sleep mid-test; both are restored
when the round ends.

It needs **Display over other apps** granted, or Android 10+ blocks the launch and nothing
opens — the app nags for it on every launch until it is on. It also wants battery optimisation
off, and auto-start allowed on ColorOS. On Android 13+ a sideloaded app may need
*Settings → Apps → King Testers Personal → ⋮ → Allow restricted settings* before the overlay
toggle will turn on at all.

---

## Startup permission checklist

The first screen is a checklist rather than a single prompt. Each row has a tick, a one-line
reason and a **Turn on** button going straight to the page that grants it, and every row is
re-read on resume. Only the first four hold the dialog open; it closes on **Start using the
app**, not on its own.

| Row | Checked with | Required |
|---|---|---|
| Notifications | `NotificationManagerCompat.areNotificationsEnabled()` | yes |
| Appear on top | `Settings.canDrawOverlays()` | yes |
| Battery — Unrestricted | `PowerManager.isIgnoringBatteryOptimizations()` | yes |
| Alarms & reminders | `AlarmManager.canScheduleExactAlarms()` | yes |
| Modify system settings | `Settings.System.canWrite()` | no — Keep screen on only |
| Accessibility — auto-tap | `Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES` | no — tapping only |

Accessibility is deliberately last and never required. An enabled accessibility service makes
GPay and other banking apps refuse to run, so requiring it would force a choice between them
and this app. Without it a round opens every app exactly as before.

**Allow restricted settings** is deliberately not a row. Android 13+ blocks a sideloaded app
from being granted *Appear on top* and *Accessibility* until it is tapped, but exposes no way to
read whether it has been — a tick for it could never turn green. It sits under the list as a
hint with a button to App info.

Granting the accessibility service from this list starts no tapping on its own: **Tap inside
apps** is a separate switch in Settings, and while it is off the service is inert.

### Banking apps, and the kill switch

GPay and other banking apps refuse to run while any accessibility service is enabled. The Home
card carries an **Auto-tap service** switch for this: off is one tap and immediate
(`disableSelf()`), and banking apps work again straight away.

On is not one tap, and cannot be. Android never lets an app enable its own accessibility
service — the switch opens Settings → Accessibility instead. While the service is off because
the user turned it off there, the startup checklist shows the accessibility row as optional
rather than blocking, so turning it off for a payment does not lock them out of the app. That
flag clears as soon as the service is seen enabled again.

---

## Tapping, and why it is fenced in

Random tapping is not a test. There are no assertions, no record of what was hit and no way to
reproduce a crash it causes — and inside the wrong app it deletes things. If what you want is a
reproducible crash hunt, Android already ships a better tool:

```
adb shell monkey -p com.teamexykings.kingqr --throttle 300 --pct-syskeys 0 -s 42 -v 500
```

`-s 42` is the seed, so a crash reproduces by re-running the same command. Firebase Test Lab's
Robo test is better still: it crawls intelligently on real devices and returns a crawl graph,
screenshots and crash reports.

Tapping here exists for one thing — making an auto-open round exercise screens instead of only
cold-starting — and every one of these has to be true before a tap happens:

1. **Tap inside apps** is switched on in Settings. Off by default.
2. The **King Testers auto-tap** accessibility service is enabled in Settings → Accessibility.
3. A round is running. Tapping never happens outside one, and stops on pause and stop.
4. The app in front is the one the round just launched. Anything else and it waits.
5. That app's config entry sets `"autoTap": true`.

It never touches text or password fields, so nothing is typed, and it skips controls labelled
*delete, clear, buy, pay, sign out* and similar. **That is a guard, not a guarantee** — an
icon-only button carries no label to read.

All 31 apps currently ship with `"autoTap": true`. The per-app flag is still the way to exclude
one: set it to `false`, upload the config and press **Check for app list update** — no rebuild.
Worth remembering that King System App Remover can uninstall apps and King Log holds vault
entries, so those are the two where a stray tap costs the most.

Run a tapping round on a spare device or a test account, not on the phone holding live King Log
data.

### When it taps nothing

Settings → Auto-open round reports which gate shut: the service state, how many installed apps
are tappable, and `Last open: <app> — not tapped, <reason>`. **Test tapping now** checks the
whole chain in one press.

The usual cause is an `apps_config.json` in the repo that predates `autoTap`. Remote config
overrides the copy bundled in the APK and a missing flag reads as off, so every app is skipped
while everything else looks fine.

Note for anything added to the alarm path later: the receiver often runs in a process started
just for it, where `AutoOpen` is a fresh object and `load()` has never run. Anything the alarm
path reads must come from `SharedPreferences`, not from the in-memory `StateFlow`s — that was
the 1.9.1 bug, twice.

---

## Building

`gradlew`, `gradlew.bat` and `gradle/wrapper/gradle-wrapper.jar` are not in this zip — they are
binaries. Android Studio does **not** create them: it reads `gradle-wrapper.properties` and
downloads Gradle itself, which is why IDE builds work while `gradlew.bat` is missing from the
command line.

`build.bat` handles this. On its first run it finds the Gradle that Android Studio already
downloaded (under `%USERPROFILE%\.gradle\wrapper\dists\`), runs `gradle wrapper` to create the
three files, then builds. After that the project behaves like any other on the command line.
You can also copy those three files from one of your other King projects.

**Keystore stays outside the repo.** Put these in `C:\Users\Yash\.gradle\gradle.properties`:

```properties
KT_STORE_FILE=C:/Users/Yash/keystores/king-testers.jks
KT_STORE_PASSWORD=********
KT_KEY_ALIAS=king-testers
KT_KEY_PASSWORD=********
```

To create one:

```
keytool -genkeypair -v -keystore king-testers.jks -keyalg RSA -keysize 2048 ^
  -validity 10000 -alias king-testers
```

Then:

Then **double-click `build.bat`**. It builds both release APKs and copies them into `dist\` with
readable names. Update the `VERSION=` line in it when versionName changes.

Equivalent by hand:

```
gradlew assembleRelease
```

The signed APK lands in `app/build/outputs/apk/release/`, and `build.bat` copies it to `dist\`
with the version in its name. In Android Studio, *Build → Generate Signed Bundle / APK → APK*
does the same thing.

Without the `KT_` properties the release build is unsigned — debug builds always work, and
install alongside the release build (`.debug` suffix).

Send testers the release APK. They need "Install unknown apps" allowed for whichever app they
download it with.

---

## Project layout

```
app/src/main/assets/apps_config.json     the app list — edit this to add apps
app/src/main/java/.../data/model         serializable models
app/src/main/java/.../data/config        config loader: remote, cached, bundled
app/src/main/java/.../data/prefs         DataStore keys
app/src/main/java/.../data/repo          TesterRepository — config, ticks, install state, sections
app/src/main/java/.../autoopen           round scheduling, models + autoOpenOrder
app/src/main/java/.../autotap            KingAutoTapService — the optional in-app tapper
app/src/main/java/.../notify             daily reminder alarm + receivers
app/src/main/java/.../ui/home            app list, grouped into Live and phases
app/src/main/java/.../ui/autoopen        home Start/Stop card
app/src/main/java/.../ui/permissions     startup permission checklist
app/src/main/java/.../ui/detail          per-app checklist + feedback
app/src/main/java/.../ui/log             test log + export
app/src/main/java/.../ui/settings        name, reminder, app list, hidden apps, auto-open
app/src/main/java/.../ui/about           About + FAQ + changelog
app/src/main/java/.../util               package, permission, feedback and export helpers
```

---

© TeamExyKings. All rights reserved. Built by Yashwanth Ram Somireddy.
