# King Grid

Split any photo into a perfect grid.

King Grid cuts one photo into equal tiles — 3×3, 2×2, 2×3 and more — and saves every tile to the
gallery, numbered in the order it should be posted. Built for Instagram multi-posts and profile
grids. Free forever, no ads, no subscription, no login, fully offline.

**Package:** `com.teamexykings.kinggrid`
**Current version:** 1.1.3 (versionCode 5)
**Brand:** TeamExyKings

---

## Features

- **Ten layouts** — 1×2, 2×1, 1×3, 3×1, 2×2, 2×3, 3×2, 3×3, 4×3, 4×4.
- **Live numbered preview** — the grid and the posting number are drawn over the photo.
- **Carousel or feed-grid numbering** — reading order for multi-image posts, reversed order so a
  profile grid assembles correctly as you post.
- **Square tiles** — centre-crops the photo so every tile is a perfect square, or off to use the
  whole photo.
- **Full-resolution tiles** — cut straight from the original file with `BitmapRegionDecoder`, so a
  48 MP photo never has to be held in memory in one piece.
- **EXIF-aware** — photos shot in portrait are turned upright automatically, per tile.
- **Named splits** — you name each split and the tiles become `name_1`, `name_2` … in a folder of
  the same name, under `Downloads/King-Grid` (or `Pictures/King-Grid`, set in Settings). Reusing a
  name creates `name_2` rather than overwriting.
- **Saved in order** — each tile carries its own DATE_TAKEN and DATE_MODIFIED, one second apart and
  ascending with the tile number, so sorting by date or by name both give posting order. Splits of
  ten tiles or more pad the number to two digits.
- **Share all tiles** at once, or open the set in the gallery.
- **Update notices** — About shows whether a newer version is live, and Home announces each new
  version once. Uses Google's Play In-App Updates library; King Grid makes no network calls itself.
- **Exit confirmation** — a back press on Home asks before closing; a second back press exits, and an outside tap does nothing. Can be turned off in Settings.
- **No runtime permissions on Android 10+** — the system photo picker and MediaStore do the work.

## Tech stack

| Layer | Choice |
|---|---|
| Language | Kotlin 2.1.0 |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM with manual ViewModel factories |
| Navigation | Navigation Compose |
| Persistence | DataStore (Preferences) |
| Imaging | `BitmapRegionDecoder`, AndroidX `ExifInterface` |
| Splash | AndroidX Core SplashScreen API |
| Updates | Google Play In-App Updates (`com.google.android.play:app-update`) |
| Build | AGP 8.9.1 · Gradle 8.11.1 · JDK 17 |
| SDK | compileSdk 36 · targetSdk 36 · minSdk 24 |

## Project layout

```
settings.gradle.kts
build.gradle.kts
gradle.properties
gradle/libs.versions.toml
gradle/wrapper/gradle-wrapper.properties
app/
  build.gradle.kts
  proguard-rules.pro
  src/main/AndroidManifest.xml
  src/main/java/com/teamexykings/kinggrid/
    MainActivity.kt
    core/       ImageSplitter.kt · MediaSaver.kt · TileNaming.kt · UpdateChecker.kt · AppLinks.kt
    data/       GridPreset.kt · SettingsRepository.kt · ChangelogData.kt
    vm/         EditorViewModel.kt · SettingsViewModel.kt · UpdateViewModel.kt
    ui/         KingGridApp.kt
      components/ Common.kt · GridPreview.kt · Dialogs.kt
      screens/    HomeScreen.kt · EditorScreen.kt · SettingsScreen.kt · AboutScreen.kt ·
                  FaqScreen.kt · ChangelogScreen.kt
      theme/      Color.kt · Theme.kt · Type.kt
  src/main/res/  drawable · mipmap-* · values · xml
index.html
privacy-policy.html
terms-of-service.html
README.md
CHANGELOG.md
RELEASE_NOTES_1.1.3.md
STORE_LISTING.md
LICENSE
docs/store-assets/  play_icon_512.png · play_feature_graphic_1024x500.png
```

## Building

1. Open the project folder in Android Studio (Ladybug or newer) and let Gradle sync.
2. If the Gradle wrapper JAR is missing, Android Studio regenerates it on first sync, or run
   `gradle wrapper --gradle-version 8.11.1` once with a local Gradle install.
3. Run the `app` configuration on a device or emulator (Android 7.0 / API 24 or newer).

### Release signing

Signing reads from your **user-level** `gradle.properties`
(`~/.gradle/gradle.properties`), so no keystore details live in the project:

```properties
KINGGRID_UPLOAD_STORE_FILE=C:/keys/kinggrid-upload.jks
KINGGRID_UPLOAD_STORE_PASSWORD=********
KINGGRID_UPLOAD_KEY_ALIAS=kinggrid
KINGGRID_UPLOAD_KEY_PASSWORD=********
```

Then build the bundle:

```
gradlew bundleRelease
```

The signing config is applied only when `KINGGRID_UPLOAD_STORE_FILE` is present, so debug builds and
clean checkouts still build without it.

## Web pages

`index.html`, `privacy-policy.html` and `terms-of-service.html` are published at
`https://teamexykings.in/King-Grid/`. The app's About screen links to the site root for
"Visit website" and to those two pages for the policy links.

## Play Console assets

`docs/store-assets/` holds the two images the Play Console listing needs:

- `play_icon_512.png` — 512 × 512 app icon, no transparency.
- `play_feature_graphic_1024x500.png` — 1024 × 500 feature graphic.

Screenshots still need to be captured from a device.

---

© 2026 Yashwanth Ram Somireddy · TeamExyKings. All rights reserved.

## Releasing a new version

1. Bump `versionCode` and `versionName` in `app/build.gradle.kts`.
2. Add the release at the **top** of `CHANGELOG` in
   `app/src/main/java/com/teamexykings/kinggrid/data/ChangelogData.kt` — that list is what the
   in-app Changelog screen shows, and the installed version is marked automatically.
3. Update `CHANGELOG.md` and add `RELEASE_NOTES_<version>.md`.
4. Once the new build is live on a Play track, installs from Play show the update card in About and
   a one-time popup on Home.
