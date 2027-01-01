# Vaccine-Track

A free, offline Android app for parents to keep a baby's vaccination schedule and growth log on
the phone. Built with Kotlin and Jetpack Compose under the TeamExyKings brand.

- **Package:** `com.teamexykings.babylog`
- **Version:** 1.0.1 (versionCode 2)
- **Local folder:** `C:\Users\Yash\Downloads\Vaccine-Track`
- **Min SDK:** 29 - **Target SDK:** 36
- **Stack:** Kotlin, Jetpack Compose, Material 3, MVVM with manual factories, Room, DataStore,
  Navigation Compose, WorkManager, Biometric, kotlinx.serialization, Google Play In-App Updates

Record keeper only. Not a medical device, no diagnosis, no advice.

## Features

- Multiple baby profiles (name or nickname, date of birth)
- Vaccination schedule loaded from `app/src/main/assets/vaccine_schedule.json`, with the source,
  publisher and data version shown in the app
- Default source: National Immunization Schedule, Universal Immunization Programme, Ministry of
  Health and Family Welfare, Government of India
- Optional second source of vaccines commonly advised by paediatricians (off by default, timing only)
- Due dates computed from the date of birth, with a grace window and overdue highlighting
- Mark a dose given with the date, and optionally a clinic and a batch number
- Optional reminders via WorkManager (inexact, no exact alarms)
- Growth log for weight, height/length and head circumference with simple Compose-drawn line charts
- No percentile or standard growth curves in v1
- Card photos: up to 10 pictures per baby of the paper vaccination card, added through Android's
  photo picker, resized to 1600px JPEG and kept in the app's private files directory
- Export the vaccination card as a PDF or a PNG image through the system file picker
- Backup and restore everything as a single JSON file, card photos included as base64
- Optional app lock using fingerprint, face unlock or screen lock
- Pitch black (default), Dark, White, System and Custom themes with an accent colour picker
- About screen with Changelog, Credits, Support/Contact, Rate us, Share and More TeamExyKings apps
- Update check on launch, update card in About and a one-time what's-new popup on Home
- Exit confirmation on Back from Home; a second Back press closes the app
- Every dialog uses one shell: theme background (pitch black by default) with a 1dp outline in the
  contrasting colour, so pop-ups are black with a white outline on the black themes

## Project layout

```
settings.gradle.kts
build.gradle.kts
gradle.properties
gradle/wrapper/gradle-wrapper.properties
app/build.gradle.kts
app/proguard-rules.pro
app/src/main/AndroidManifest.xml
app/src/main/assets/vaccine_schedule.json
app/src/main/java/com/teamexykings/babylog/
    MainActivity.kt
    data/db/            Room entities, DAOs, database
    data/prefs/         DataStore settings
    data/schedule/      schedule models + asset loader
    data/backup/        JSON export / import
    data/images/        card photo import, downsampling and private storage
    data/pdf/           vaccination card PDF and PNG export
    domain/             due-date and status calculation
    ui/theme/           colours, typography, theme
    ui/components/      shared composables, dialog shell, growth chart, date picker
    ui/screens/         Home, Vaccines, Growth, Card photos, Settings, About, FAQ, Baby dialog
    ui/nav/             scaffold, tabs and navigation
    update/             Play in-app update check
    util/               dates, links, support email, changelog history
    vm/                 MainViewModel + manual factory
app/src/main/res/       strings, colours, themes, icons
index.html
privacy-policy.html
terms-of-service.html
child-data-notice.html
cookies-notice.html
docs/store-assets/      Play listing images
docs/keystore/          upload.jks goes here (not in this zip)
docs/PLAY_STORE_NOTES.md
README.md
CHANGELOG.md
RELEASE_NOTES_1.0.1.md
STORE_LISTING.md
```

## Building

1. Open the folder in Android Studio (AGP 8.9.1, Gradle 8.11.1, JDK 17).
2. Let Android Studio generate the Gradle wrapper JAR if it prompts - `gradle-wrapper.jar` is not
   included in this zip, only `gradle-wrapper.properties`.
3. Create `local.properties` with your `sdk.dir` (not included in the zip).
4. Run on a device with Android 10 or newer.

Release builds have R8 on with `isMinifyEnabled` and `isShrinkResources` and use
`proguard-android-optimize.txt` plus the rules in `app/proguard-rules.pro`.

## Upload signing

`gradle.properties` carries four properties read by `app/build.gradle.kts`:

```
VACCINE-TRACK_UPLOAD_STORE_FILE=C:/Users/Yash/Downloads/Vaccine-Track/docs/keystore/upload.jks
VACCINE-TRACK_UPLOAD_STORE_PASSWORD=
VACCINE-TRACK_UPLOAD_KEY_ALIAS=
VACCINE-TRACK_UPLOAD_KEY_PASSWORD=
```

The names contain a hyphen, so the build script reads them with `findProperty("...")` - the
`project.NAME` shorthand does not work for hyphenated property names. If any of the four is blank
the `upload` signing config is not created at all and the release build stays unsigned, so debug
builds keep working on a fresh clone. Put the keystore at `docs/keystore/upload.jks`.

## The schedule data file

`vaccine_schedule.json` holds a `schedule_version`, an `updated_on` date, a list of `sources` with
publisher and reference URL, and a list of `vaccines`. Each vaccine entry carries its due age as a
unit and value (`days`, `weeks`, `months`, `years`), an optional window end and max age, and the
dose, route and site exactly as published.

To update the schedule later, edit this file and bump `schedule_version` - no code change is needed
unless the shape of the file changes.

## Internet and permissions

The app declares no `INTERNET` permission of its own and all features work offline. The Google Play
In-App Updates library merges `INTERNET` into the final merged manifest; the privacy policy states
this plainly. Runtime permissions: `POST_NOTIFICATIONS` (only for reminders) and `USE_BIOMETRIC`
(only for the app lock).

## Licence and brand

Private repository. Not open source. All names, artwork and copy are original to TeamExyKings.
Contact: Yashwanthramsomireddy@gmail.com
