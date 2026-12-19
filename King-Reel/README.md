# King Reel

Free, ad-free photo collage and effects for Android, built for riding content.
Pick 1 to 6 photos, build a collage, drop a Look on it, add effects and text, export and share.

A TeamExyKings app by Yashwanth Ram Somireddy. **Private repository - not open source.**

---

## Status

**Version 1.0.0 - Phase 1 (photos).**

Phase 1 covers the complete photo path: collage, Looks, effects, text, canvas sizes and
image export. Photo-to-video export and music are Phase 1.5; action-camera video import is
Phase 2; the full reel timeline is Phase 3.

---

## What's in 1.0.0

| Area | What it does |
| --- | --- |
| Photos | 1-6 photos from the Android system photo picker. No permission requested. JPEG, PNG, WebP, HEIC. |
| Layouts | 21 layouts across the photo counts: grids, hero arrangements, filmstrips, diagonal splits. |
| Cells | Tap to select, pinch to zoom, drag to pan, tap-to-swap. Spacing, corner radius, border width and colour. |
| Background | Black, solid colour, vertical gradient, or a blurred copy of the first photo. |
| Looks | Cinematic, Moody, Matte, Golden Hour, Mono, Vivid - each with a strength slider. |
| Manual tools | Brightness, contrast, saturation, warmth, tint, sharpen, vignette, grain, fade. |
| Scope | One Look for the whole collage, or a separate Look per photo. |
| Effects | Cinematic bars, code-generated light leaks (6 styles, angle + strength), speed streaks, glow. |
| Text | Multiple overlays: device fonts, size, colour, letter spacing, rotation, caps, shadow. Plus a caption bar. |
| Canvas | 9:16, 4:5, 1:1, 3:4, 16:9, 4:3, or custom (240-8192 px per side) with a device capability check. |
| Export | JPEG or PNG, up to 3840 px long edge, to `Pictures/King Reel` via MediaStore, with a share sheet. |
| Privacy | Location EXIF stripped on export, on by default. |
| Drafts | Saved locally with auto-save and thumbnails. |
| Theming | Pitch Black (default), Dark, White, System, plus an accent colour picker. |

---

## Build

```
Kotlin        2.0.21
AGP           8.9.1
Gradle        8.11.1
compileSdk    36
targetSdk     36
minSdk        29
JVM target    17
```

```bash
./gradlew :app:assembleDebug        # debug APK
./gradlew :app:bundleRelease        # Play AAB (R8 + resource shrinking on)
```

### Release signing

Four values drive it, read from environment variables first, then from Gradle properties:

```
KINGREEL_STORE_FILE=C:/Users/Yash/Downloads/King-Reel/docs/keystroke/king-reel-upload.jks
KINGREEL_STORE_PASSWORD=
KINGREEL_KEY_ALIAS=
KINGREEL_KEY_PASSWORD=
```

Set them as Windows user environment variables, or put them in
`C:/Users/Yash/.gradle/gradle.properties` - outside this project, so the passwords never
land in the repo or in a source zip.

If any value is missing, or the `.jks` is not at that path, Gradle logs a warning and builds
the release **unsigned** rather than failing, so the project still opens on a machine without
the key. `docs/keystroke/` is gitignored and is never included in a source zip.

Back the `.jks` up off this PC. Losing the upload key means going through Google support to
reset it.

`local.properties` is not in the repo. Android Studio writes it on first open, or set
`ANDROID_HOME` / `sdk.dir` yourself.

`gradle/wrapper/gradle-wrapper.properties` pins Gradle 8.11.1, but the wrapper **jar and
scripts are not in the zip** (binaries are left out). Opening the project in Android Studio
regenerates them, or run `gradle wrapper` once with a local Gradle install.

### Dependencies

Jetpack Compose (BOM 2024.12.01) with Material 3, Navigation Compose, Lifecycle,
AndroidX DataStore, AndroidX ExifInterface, kotlinx.serialization, Core SplashScreen.
All Apache 2.0. No analytics, advertising or crash-reporting SDK. No font files are bundled;
text overlays use the fonts already on the device.

---

## Permissions

**None.** The manifest declares no permissions at all.

* Photos come from `ActivityResultContracts.PickMultipleVisualMedia`, which grants access only to the photos the user picks.
* Exports are written through MediaStore, which needs no permission on API 29+.
* There is deliberately **no `INTERNET` permission**, so the app cannot make a network call.

---

## Architecture

```
com.teamexykings.kingreel
├─ KingReelApp.kt            Application; releases bitmaps on TRIM_MEMORY_UI_HIDDEN
├─ MainActivity.kt           SplashScreen API, edge-to-edge, theme host
├─ about/
│  └─ ChangelogHistory.kt    Full, never-trimmed in-app release history
├─ data/
│  ├─ SettingsRepository.kt  DataStore-backed settings
│  └─ ProjectRepository.kt   Drafts as JSON + thumbnails in private storage
├─ export/
│  └─ Exporter.kt            Target sizing, memory cap, MediaStore write, EXIF, share
├─ model/
│  ├─ Models.kt              Project state, Looks, effects, canvas presets, fonts
│  └─ Layouts.kt             Every collage layout as a normalised polygon set
├─ render/
│  ├─ ImageStore.kt          Import, downsampled decode, EXIF rotation, LRU cache
│  ├─ LookEngine.kt          ColorMatrix builder, Sharpener, grain source
│  └─ CollageRenderer.kt     The single renderer used by preview AND export
└─ ui/                       Compose screens; MVVM with manual ViewModel factories
```

### The one rule that matters

**`CollageRenderer` is the only thing that draws a collage.** The editor preview calls it
through `drawIntoCanvas` at screen size; the exporter calls it against an offscreen bitmap at
export size. Geometry is normalised, so the preview is the export. If you add an effect, add
it there and both paths get it.

### Memory

Image editing is where these apps die, so:

* Photos are **downsampled while decoding** (`inSampleSize` then an exact scale), so a 200 MP file never has to fit in memory whole.
* Each photo is decoded only as large as **its own cell** needs, with 15% headroom for zoom. A six-cell collage never holds six full-size photos.
* Export size is capped against `ActivityManager.largeMemoryClass`; a custom canvas is rejected before it can OOM, and `Exporter.maxLongEdge()` drives what the export sheet offers.
* Decoded bitmaps live in an LRU cache that drops references without recycling, because an evicted bitmap may still sit in an undrawn display list.
* `TRIM_MEMORY_UI_HIDDEN` clears the caches.
* Sharpening is a per-pixel convolution, so it is **computed off the main thread and cached**; the renderer only reads the cache and falls back to the unsharpened bitmap until the result is ready.

### Drafts keep their own photo copies

The system photo picker grants only temporary access, so a saved draft would lose its photos
after the process dies. On import, each photo is copied into `filesDir/media/`. That costs
disk, so Settings shows the usage and offers a one-tap clear, and deleting a draft prunes any
photo file no other draft refers to.

---

## Known characteristics

* **Vignette, grain and fade** are applied to the finished frame, so they follow the collage-level Look even in per-photo mode. Colour, tone and sharpening are per photo.
* **Preview zoom** decodes at the preview's cell size plus headroom; past roughly 4x the preview softens before the decode catches up. The export always decodes at full export resolution, so the exported file is sharp.
* **Glow** is a bright-pass bloom built from a small offscreen render, not an edge detector.
* **Light leaks** are drawn procedurally with gradients and a screen blend. No image assets, nothing licensed.

---

## Repo layout

```
settings.gradle.kts, build.gradle.kts, gradle.properties
gradle/libs.versions.toml, gradle/wrapper/
app/
index.html, privacy-policy.html, terms-of-service.html,
child-data-notice.html, cookies-notice.html
docs/store-assets/
docs/music-licenses.md
README.md, CHANGELOG.md, RELEASE_NOTES_1.0.0.md
```

Web pages live at the project root and are kept in step with the app on every build.

---

## Release checklist

1. Bump `versionCode` and `versionName` in `app/build.gradle.kts`.
2. Add the version to `about/ChangelogHistory.kt` (never trim this file).
3. Rewrite `CHANGELOG.md` with the new version only.
4. Add `RELEASE_NOTES_<version>.md` and remove the previous one.
5. Update the web pages and `docs/store-assets/PLAY_LISTING.md` if features changed.
6. `./gradlew :app:bundleRelease`, confirm the build log shows **no** "release signing is not configured" warning, check R8 did not strip a serializer, install and smoke test on the S22 Ultra.

---

## Contact

Support address is listed in the app under **About > Support / Contact**.

King Reel is not affiliated with any phone, camera, motorcycle or social media company.
Any such names on this page or in the app describe compatibility only.
