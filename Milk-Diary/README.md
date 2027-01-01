# Milk Diary: Maid & Paper Log

Log milk, the newspaper, the maid, the cook and the car wash — then get the month's bill
without reaching for a calculator.

A native Android app under the **TeamExyKings** brand. Free forever, no ads, no sign-in,
no in-app purchases, and everything stays on the device.

- **Package:** `com.teamexykings.milkdiary`
- **Version:** 1.0.0 (versionCode 1)
- **Min SDK:** 29 · **Target SDK:** 36
- **Repository:** private

---

## What it does

| Area | Detail |
| --- | --- |
| Services | Milk, Newspaper, Maid, Cook, Car wash, or a custom one you name. Each has its own rate, unit, usual daily quantity, weekly schedule and start date. |
| Slots | A service can be once a day, or morning and evening marked separately. |
| Calendar | A month grid per service. Tap a day to mark it Delivered, Absent or Extra, with a quantity. |
| Bulk marking | Pick a from/to date and mark the whole range at once, optionally skipping that service's weekly offs. |
| Rate history | Every rate carries an effective-from date. Days before it keep the old rate, so a rate rise never rewrites a past month. |
| Bills | Per-service and monthly totals, paid/unpaid status, month history, and a deduction view for leaves. |
| Leaves | Fixed-monthly services (maid, cook) take an allowed-leaves count; beyond it, one day's share can be deducted per extra leave, and extra days worked are added back. |
| Sharing | Plain-text bill for WhatsApp, CSV per month, and a full JSON export/import for moving phones. |
| Reminder | Optional daily "Mark today's entries" nudge, inexact, using WorkManager. |
| Theme | Pitch Black (default), Dark, White, System and Custom, with an accent picker. Accent is cool blue-white. |

---

## Stack

Kotlin · Jetpack Compose · Material 3 · MVVM with manual factories (no Hilt) ·
Room · DataStore · Navigation Compose · WorkManager · SplashScreen API ·
Google Play in-app update library.

AGP 8.9.1 · Gradle 8.11.1 · Kotlin 2.1.0 · Java 17.

Only permissively licensed dependencies (Apache 2.0). No bundled typeface — the platform
font is used throughout.

---

## Project layout (flat, no wrapper folder)

```
build.gradle.kts              settings.gradle.kts        gradle.properties
gradle/libs.versions.toml     gradle/wrapper/…
index.html                    privacy-policy.html        terms-of-service.html
child-data-notice.html        cookies-notice.html
README.md                     CHANGELOG.md               RELEASE_NOTES_1.0.0.md
docs/PLAY_STORE_LISTING.md
docs/store-assets/            ic_launcher_512.png, ic_launcher_1024.png,
                              feature_graphic_1024x500.png
app/build.gradle.kts          app/proguard-rules.pro
app/src/main/AndroidManifest.xml
app/src/main/res/…
app/src/main/java/com/teamexykings/milkdiary/
├── MainActivity.kt                 MilkDiaryApp.kt
├── data/       AppDatabase, Converters, SettingsStore, BillingCalculator, BackupManager,
│               entity/ (Enums, Entities), dao/ (MilkDao)
├── repo/       MilkRepository
├── ui/         AppViewModel, LedgerViewModel
│               theme/ (Theme, Type)      common/ (Components, Dialogs)
│               nav/ (MilkNavHost)        home/  calendar/  bills/  services/  settings/
│               info/ (About, FAQ, Changelog, Credits, ChangelogHistory)
├── update/     UpdateManager
├── work/       ReminderWorker + ReminderScheduler
└── util/       DateUtils, ExportUtils, SupportUtils
```

---

## Building

1. Open the folder in Android Studio and let it sync. The Gradle wrapper JAR is not in the
   zip — Android Studio regenerates it on first sync, or run `gradle wrapper` once.
2. `./gradlew assembleDebug` for a debug APK (app id gets a `.debug` suffix).
3. For a signed release, create `keystore.properties` at the project root:

```properties
storeFile=../docs/milkdiary-release.jks
storePassword=…
keyAlias=…
keyPassword=…
```

Then `./gradlew bundleRelease`. Without that file the release build still compiles, just
unsigned. `keystore.properties` and `*.jks` are gitignored here — keep the keystore in your
private repo's `docs/` folder as usual.

R8 is on in release with `isMinifyEnabled` and `isShrinkResources`, using
`proguard-android-optimize.txt` plus `app/proguard-rules.pro`.

---

## How the billing maths works

For a **per-unit** service (milk, newspaper, car wash):

```
amount = Σ over each day in the month of (quantity that day × rate in force that day)
```

A day counts if it has an entry marked Delivered or Extra. A scheduled day with **no**
entry counts at the usual quantity when "Count unmarked days as delivered" is on — never
for a future date, and never before the service's start date.

For a **fixed monthly** service (maid, cook):

```
perDay     = monthlyRate ÷ days in month
excess     = max(0, absentDays − allowedLeaves)
deduction  = deductForExcessLeave ? perDay × excess : 0
amount     = monthlyRate − deduction + (perDay × extraDays)
```

`rateOn(day)` takes the latest rate whose `effectiveFrom` is on or before that day, which
is what keeps old months stable when a rate changes.

---

## Privacy posture

The app declares **no `INTERNET` permission of its own** and makes no network calls.
The Play in-app update library merges `android.permission.INTERNET` into the installed
manifest; that check is performed by Play Services. This is stated accurately in
`privacy-policy.html` rather than claimed away.

`POST_NOTIFICATIONS` is requested at runtime only when the daily reminder is switched on.
No storage permission is used — export and import go through the system document picker.
No exact alarms. No analytics SDK, no advertising SDK, no personal data collected.

---

## Licence and credits

The repository is private and the app's source is not public. App icon, artwork, name and
layout are original work for TeamExyKings. Third-party components used are listed in the
app under **About → Credits**.

Built by **Yashwanth Ram Somireddy** · A **TeamExyKings** product ·
[teamexykings.in](https://teamexykings.in)
