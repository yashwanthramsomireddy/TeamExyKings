# King App Backup

Back up the apps installed on your Android phone as APK files, into a folder you choose.
Free forever, fully offline, no ads, no subscription, no sign-in.

Part of the King Ecosystem by **TeamExyKings**.

---

## Features

- **Installed tab** — every app on the device with icon, version, size and last-updated date.
- **Archived tab** — everything already saved in your backup folder, with the same detail.
- **Multi-select backup** — tick as many apps as you like, tap BACKUP, watch live progress.
- **One tappable file per app** — every backup is a single `.apk`. Split archiving is available
  as an opt-in setting, which produces `.apks` files that cannot be installed by tapping.
- **Share** — send an APK to another device or app through the system share sheet.
- **Open backup folder** — jumps your files app to the backup folder, which is how you put an
  app back: tap the APK and Android's own installer handles it.
- **Search and sort** — by name, size or date, on both tabs.
- **Pitch black AMOLED theme** by default, plus Dark and Light.
- **Update notice** — a one-time popup on Home and a card on About when a newer version is on
  Google Play, via the Play in-app update library (no network call of the app's own).
- **Exit confirmation** — back clears a search or selection first, then asks before closing; pressing back again on the exit box closes the app. Every pop-up shares one pitch-black, outlined look with single-line text.
- **No `INTERNET` permission.** Nothing is collected, nothing is sent.

## The one real limit

Without root access, Android does not allow one app to read another app's data. King App Backup
copies the **installer package (APK) only** — app data, logins, settings and game saves are not
included, so a restored app starts out empty. That is an Android restriction, not a missing feature.

---

## Tech stack

| Area | Choice |
|---|---|
| Language | Kotlin 2.1.0 |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM with manual ViewModel factories (no DI framework) |
| Navigation | Navigation Compose |
| Preferences | AndroidX DataStore |
| Storage | Storage Access Framework (`DocumentsContract`) |
| Package query | `PackageManager` |
| Update check | `com.google.android.play:app-update-ktx` |
| Splash | AndroidX SplashScreen API |
| Build | AGP 8.9.1, Gradle 8.11.1, JDK 17 |
| SDK | compileSdk 36, targetSdk 36, minSdk 26 |

---

## Project layout

```
.
├─ app/
│  ├─ build.gradle.kts
│  ├─ proguard-rules.pro
│  └─ src/main/
│     ├─ AndroidManifest.xml
│     ├─ java/com/teamexykings/kingappbackup/
│     │  ├─ AppLinks.kt            links, support email, in-app release history
│     │  ├─ KingApp.kt             Application + dependency container
│     │  ├─ MainActivity.kt        splash, theme, SAF folder picker
│     │  ├─ data/
│     │  │  ├─ AppsRepository.kt   reads installed packages
│     │  │  ├─ BackupRepository.kt SAF backup, archive listing, index file
│     │  │  ├─ SettingsStore.kt    DataStore-backed settings
│     │  │  └─ model/Models.kt
│     │  ├─ update/UpdateChecker.kt Play in-app update query
│     │  ├─ ui/
│     │  │  ├─ AppNav.kt
│     │  │  ├─ about/AboutScreen.kt
│     │  │  ├─ components/Common.kt
│     │  │  ├─ faq/FaqScreen.kt
│     │  │  ├─ home/HomeScreen.kt + HomeViewModel.kt
│     │  │  ├─ settings/SettingsScreen.kt
│     │  │  └─ theme/Theme.kt
│     │  └─ util/                  Format, IconLoader, ShareHelper
│     └─ res/
├─ docs/store-assets/              icon-512.png, feature-graphic-1024x500.png
├─ index.html
├─ privacy-policy.html
├─ terms-of-service.html
├─ CHANGELOG.md
├─ RELEASE_NOTES_1.0.0.md
└─ LICENSE
```

---

## Building

1. Open the project folder in Android Studio and let Gradle sync.
2. Run the `app` configuration on a device or emulator (API 26+).

> The Gradle wrapper **jar** (`gradle/wrapper/gradle-wrapper.jar`, `gradlew`, `gradlew.bat`) is not
> included — Android Studio regenerates it on first sync, or you can copy it in from any of your
> other King projects. `gradle/wrapper/gradle-wrapper.properties` is present and pins Gradle 8.11.1.

### Release signing

Signing properties are read from your **user-level** `gradle.properties`
(`C:\Users\<you>\.gradle\gradle.properties`), so no secret ever lands in the project:

```properties
KINGAPPBACKUP_UPLOAD_STORE_FILE=C:/path/to/king-app-backup-upload.jks
KINGAPPBACKUP_UPLOAD_STORE_PASSWORD=********
KINGAPPBACKUP_UPLOAD_KEY_ALIAS=upload
KINGAPPBACKUP_UPLOAD_KEY_PASSWORD=********
```

If those properties are absent the release build simply stays unsigned, so a debug build still works
on a clean machine.

Build the bundle with:

```
gradlew bundleRelease
```

---

## Google Play notes

One permission needs the sensitive-permission declaration in Play Console, under the
**"Backup and restore"** permitted use:

| Permission | Why it is needed |
|---|---|
| `QUERY_ALL_PACKAGES` | Listing the apps you can back up is the app's core function. |

### Do not add an installer back

v1.x held `REQUEST_INSTALL_PACKAGES` and used a `PackageInstaller` session to reinstall archived
APKs. Google Play Protect flagged the app as harmful on a real device because of it. Google's
hostile-downloader criteria cover code that "contains code that could download and install apps",
and a backup tool that enumerates every package, reads APKs out of `/data/app` and installs them
is the exact behavioural fingerprint of a malware dropper.

v2.0.0 removed the installer, the permission and the uninstall action. Restoring is the user's own
job through their files app. **Do not reintroduce any of it** — the app gets flagged again.

No other permissions are requested — no storage, no location, and the app declares no `INTERNET`
permission. After adding the Play update library, confirm that in Android Studio's **Merged
Manifest** tab before each upload.

---

## Web pages

`index.html`, `privacy-policy.html` and `terms-of-service.html` are deployed to
`teamexykings.in/King-App-Backup/`. The Play listing's privacy policy URL points at
`https://teamexykings.in/King-App-Backup/privacy-policy.html`.

---

## License

Proprietary. All rights reserved — see `LICENSE`.

© 2026 TeamExyKings · Built by Yashwanth Ram Somireddy
