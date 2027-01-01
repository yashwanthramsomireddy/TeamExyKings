# Grocery List

A free, offline monthly grocery list for Indian kitchens. Build one list a month, tick items off as
you buy them, note what they cost, and start the next month from the same list instead of writing it
out again.

A TeamExyKings app by Yashwanth Ram Somireddy.

| | |
|---|---|
| Package | `com.teamexykings.grocery` |
| Version | 1.0.1 (versionCode 2) |
| Play title | Grocery List |
| Min SDK | 29 (Android 10) |
| Target / compile SDK | 36 |
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Data | Room (lists) + DataStore (settings) |
| Accent | Kirana green `#2EC27E` on pitch black |

---

## Features

- **Item library** — 98 common kirana items across 9 categories (grains, dal, oil, masala,
  vegetables, dairy, cleaning, personal care, other), each with optional Tamil, Telugu and Hindi
  names. Add your own items with your own names, default quantity, unit, shop and frequency.
- **Monthly list** — quantity and unit (kg, g, L, ml, pcs, packet), optional price, tick off when
  bought. Sort by category or by shop (kirana shop, vegetable vendor, supermarket).
- **Start new month** — copies the latest list with ticks cleared. Options: carry prices over,
  scale weekly (x4) and fortnightly (x2) quantities for a full month, or copy monthly items only.
- **Per-item frequency** — monthly, fortnightly or weekly.
- **History** — every past month with its total spent, plus a side-by-side compare of any two
  months showing price changes, additions and drops.
- **Share** — plain text built for WhatsApp, grouped the way you are sorting, with optional prices
  and total.
- **Export / import** — one JSON file through the Android file picker, to move phones. Import can
  merge or replace.
- **Themes** — Pitch Black (default), Dark, White, System, Custom background, with an accent picker.

## Free forever

No ads, no sign-in, no in-app purchases, no analytics or advertising SDKs. No personal data is
collected. All data stays on the device.

## Internet permission

The app declares no permissions of its own. The Google Play in-app update library merges
`INTERNET` and `ACCESS_NETWORK_STATE` into the final manifest so Play can report a newer version.
The app's own code never opens a network connection. This is stated accurately in
`privacy-policy.html` and in the in-app FAQ.

---

## Project layout

```
.
├── index.html                    web pages for teamexykings.in/Grocery-List/
├── privacy-policy.html
├── terms-of-service.html
├── child-data-notice.html
├── cookies-notice.html
├── README.md
├── CHANGELOG.md                  latest version only
├── RELEASE_NOTES_1.0.1.md        Play "What's new"
├── STORE_LISTING.md              Play title, short + full description
├── LICENSE
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/gradle-wrapper.properties
├── docs/
│   └── store-assets/             Play listing graphics
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── res/
        └── java/com/teamexykings/grocery/
            ├── GroceryApp.kt          singletons, first-run seed
            ├── MainActivity.kt        splash, theme, update check
            ├── data/
            │   ├── db/                Room entities, DAOs, database
            │   ├── model/             Category, MeasureUnit, Shop, Frequency, …
            │   ├── repo/              GroceryRepository
            │   ├── seed/              starter item library
            │   ├── settings/          DataStore
            │   └── backup/            JSON export / import
            ├── ui/
            │   ├── theme/             colours, typography, theme resolver
            │   ├── common/            pill buttons, dialogs, app icon badge
            │   ├── home/              list screen + dialogs + ListViewModel
            │   ├── library/           item library
            │   ├── history/           months, totals, compare
            │   ├── settings/          preferences, export / import
            │   ├── about/             About screen + ChangelogHistory
            │   ├── faq/               FAQ with search
            │   └── nav/               AppNav
            └── util/                  Format, ShareText, SupportEmail, UpdateChecker
```

## Building

1. Open the folder in Android Studio. The Gradle wrapper JAR and `gradlew` scripts are not in the
   zip — Android Studio regenerates them on first open, or run `gradle wrapper` once if you have
   Gradle installed. `gradle/wrapper/gradle-wrapper.properties` already pins Gradle 8.11.1.
2. `local.properties` is not in the zip either; Android Studio writes it with your SDK path.
3. Debug build installs alongside release (`applicationIdSuffix = ".debug"`).

### Release signing

Signing is read from your **user-level** `gradle.properties`
(`~/.gradle/gradle.properties` or `C:\Users\<you>\.gradle\gradle.properties`) — never from the repo:

```properties
GROCERY_UPLOAD_STORE_FILE=C:/keys/grocery-upload.jks
GROCERY_UPLOAD_STORE_PASSWORD=********
GROCERY_UPLOAD_KEY_ALIAS=grocery-upload
GROCERY_UPLOAD_KEY_PASSWORD=********
```

If those four properties are absent the release build falls back to the debug signing config so the
project still assembles. Then:

```
./gradlew bundleRelease     # app/build/outputs/bundle/release/app-release.aab
./gradlew assembleRelease   # app/build/outputs/apk/release/app-release.apk
```

R8 is on in release (`isMinifyEnabled`, `isShrinkResources`, `proguard-android-optimize.txt`).

## Keeping things in sync on every build

Bump together, every time:

1. `versionCode` and `versionName` in `app/build.gradle.kts`
2. `ChangelogHistory.entries` in `ui/about/ChangelogHistory.kt` — full history, never trimmed
3. `CHANGELOG.md` — latest version only
4. `RELEASE_NOTES_<version>.md` — replace the old one, keep only the latest in the zip
5. `STORE_LISTING.md` if the description changed
6. The web pages and the in-app FAQ if features changed

## Web pages

The five HTML files sit at the project root and are published to
`https://teamexykings.in/Grocery-List/`. "Visit website" in the app points at
`https://teamexykings.in/`.

## Store assets

`docs/store-assets/` holds the Play listing graphics: app icon (512x512), feature graphic
(1024x500) and phone screenshot frames. See `docs/store-assets/README.md` for the list and sizes.
