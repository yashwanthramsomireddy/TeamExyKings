# King Reel

Free, ad-free reel editor for Android, built for riding content. Build a timeline of
collages and clips, give it one consistent look, add music, export an MP4.

A TeamExyKings app by Yashwanth Ram Somireddy. **Private repository - not open source.**

---

## Status

**Version 2.5.2 - the reel release.**

1.x was a photo collage app. 2.0 keeps all of that and adds the timeline, video import,
music and MP4 export. A single-collage project still exports as a JPEG or PNG exactly as
before.

---

## What's in 2.5.2

| Area | What it does |
| --- | --- |
| Timeline | Up to 20 scenes, each a collage or a clip. Reorder, duplicate, delete from the scene strip. |
| Photo scenes | 1-6 photos, 21 layouts, per-cell zoom and pan, swap, spacing, corners, borders, four backgrounds. Per-scene duration and a Ken Burns move. |
| Video scenes | 4K H.264/HEVC import, trim, 0.25x-4x speed, mute or volume, audio extraction. |
| Reframe | Keyframed crop from landscape to vertical, so the crop can follow the action. |
| Video in collage | One cell can hold a clip, exported as its first frame. |
| Transitions | Cut, fade (through black), slide, zoom, with an adjustable length. |
| Looks | Cinematic, Moody, Matte, Golden Hour, Mono, Vivid with a strength slider - on photos **and** video. |
| Manual tools | Brightness, contrast, saturation, warmth, tint, sharpen, vignette, grain, fade. |
| Effects | Cinematic bars, code-generated light leaks, speed streaks, glow, text overlays, caption bar - over video too. |
| Music | Local MP3/M4A/AAC/WAV/OGG/FLAC, waveform trim, volume, fade in/out, loop-to-fit. |
| Canvas | 9:16, 4:5, 1:1, 3:4, 16:9, 4:3 or custom, with a device capability check. |
| Export | MP4 (H.264, 24/30/60 fps) to `Movies/King Reel`; JPEG or PNG to `Pictures/King Reel`. |
| Privacy | Location EXIF stripped on image export, on by default. |

---

## Build

```
Kotlin        2.0.21
AGP           8.9.1
Gradle        8.11.1
Media3        1.5.1
compileSdk    36
targetSdk     36
minSdk        29
JVM target    17
```

```bash
./gradlew :app:assembleDebug        # debug APK, installs as ...kingreel.debug
./gradlew :app:bundleRelease        # Play AAB (R8 + resource shrinking, not debuggable)
```

### Debug vs release

| | `debug` | `release` |
| --- | --- | --- |
| applicationId | `com.teamexykings.kingreel.debug` | `com.teamexykings.kingreel` |
| Debuggable | yes | **no** (stated explicitly, not just defaulted) |
| R8 / resource shrinking | off | on |
| `Log.v/d/i` | kept | stripped by `-assumenosideeffects` |
| Signing | debug keystore | `KINGREEL_*` upload key |

The debug variant has its own application ID, so it installs beside the real app and can
never reach the production Play listing by mistake. Play also rejects a debuggable upload,
so this is belt and braces.

`local.properties` is not in the repo. Android Studio writes it on first open, or set
`ANDROID_HOME` / `sdk.dir` yourself.

`gradle/wrapper/gradle-wrapper.properties` pins Gradle 8.11.1, but the wrapper **jar and
scripts are not in the zip** (binaries are left out). Opening the project in Android Studio
regenerates them, or run `gradle wrapper` once with a local Gradle install.

### Release signing

Four values drive it, read from environment variables first, then from Gradle properties:

```
KINGREEL_STORE_FILE=C:/Users/Yash/Downloads/King-Reel/docs/keystroke/king-reel-upload.jks
KINGREEL_STORE_PASSWORD=
KINGREEL_KEY_ALIAS=
KINGREEL_KEY_PASSWORD=
```

Put them in `C:/Users/Yash/.gradle/gradle.properties` - outside this project, so the
passwords never land in the repo or in a source zip. A missing value leaves the release
unsigned with a warning rather than failing the build. `docs/keystroke/` is gitignored and
never included in a source zip.

### Dependencies

Jetpack Compose (BOM 2024.12.01) with Material 3, Navigation Compose, Lifecycle,
AndroidX DataStore, AndroidX ExifInterface, kotlinx.serialization, Core SplashScreen, and
AndroidX Media3 1.5.1 (Transformer, Effect, ExoPlayer, Common). All Apache 2.0. No
analytics, advertising or crash-reporting SDK. No font files and no audio are bundled.

---

## Permissions

Two, both **install-time only**. Neither produces a runtime prompt.

```
FOREGROUND_SERVICE
FOREGROUND_SERVICE_MEDIA_PROCESSING
```

They exist so a video export survives leaving the editor or locking the screen.
`mediaProcessing` is the foreground service type Android 14 added for exactly this -
time-consuming work on media assets, such as transcoding. Below API 34 there is no typed
permission, so `ExportService` calls the untyped `startForeground()` there; that is why
`FOREGROUND_SERVICE_DATA_SYNC` is **not** declared. One fewer permission is also one fewer
Play Console declaration to justify.

* Photos, clips and audio come from the system pickers - no media permission.
* Exports are written through MediaStore - no storage permission on API 29+.
* There is deliberately **no `INTERNET` permission**, so the app cannot make a network call.
* `POST_NOTIFICATIONS` is deliberately **not** requested. If notifications are off, the
  encode still runs and the in-app progress bar still works; only the notification is hidden.

---

## Architecture

```
com.teamexykings.kingreel
├─ KingReelApp.kt            Application; releases bitmaps on TRIM_MEMORY_UI_HIDDEN
├─ MainActivity.kt           SplashScreen API, edge-to-edge, theme host
├─ about/ChangelogHistory.kt Full, never-trimmed in-app release history
├─ data/
│  ├─ SettingsRepository.kt  DataStore-backed settings
│  └─ ProjectRepository.kt   Drafts as JSON + thumbnails; 1.x migration; media pruning
├─ export/
│  ├─ Exporter.kt            Sizing, memory cap, MediaStore image + video entries, EXIF
│  ├─ ReelExporter.kt        Media3 Composition builder and Transformer run
│  ├─ VideoEffects.kt        Look as RgbMatrix, Ken Burns, reframe, fade, overlays
│  ├─ MusicAudioProcessor.kt Volume and time-based fades over 16-bit PCM
│  └─ ExportService.kt       Foreground service + ExportBus progress
├─ model/
│  ├─ Models.kt              Scene, CollageSpec, VideoClip, MusicTrack, Looks, presets
│  └─ Layouts.kt             Every collage layout as a normalised polygon set
├─ render/
│  ├─ ImageStore.kt          Photo import, downsampled decode, EXIF rotation, LRU cache
│  ├─ MediaStoreImport.kt    VideoStore, AudioStore and the waveform reader
│  ├─ LookEngine.kt          ColorMatrix builder, Sharpener, grain source
│  └─ CollageRenderer.kt     The single renderer used by preview, image export AND video
└─ ui/                       Compose screens; MVVM with manual ViewModel factories
```

### The two rules that matter

**1. `CollageRenderer` is the only thing that draws a collage.** The editor preview calls it
through `drawIntoCanvas`; the image exporter calls it against an offscreen bitmap; the video
exporter calls it to render each photo scene to a still and to build the overlay layer for
video scenes. Geometry is normalised, so the preview is the export. Add an effect there and
every path gets it.

**2. A Look is defined once.** `LookEngine.buildMatrix()` produces an Android `ColorMatrix`
for the Canvas path. `LookRgbMatrix` converts that same matrix to the 4x4 column-major form
Media3 wants. Video frames are opaque, so the 0..255 offsets fold into the alpha column
without loss. A clip and a photo in one reel therefore grade identically, and there is no
second set of numbers to keep in sync.

### Memory

Image and video editing is where these apps die, so:

* Photos are **downsampled while decoding**, and each one only as large as **its own cell**
  needs, with 15% headroom for zoom. A six-cell collage never holds six full-size photos.
* Export size is capped against `ActivityManager.largeMemoryClass`; a custom canvas is
  rejected before it can OOM.
* Decoded bitmaps live in an LRU cache that drops references without recycling, because an
  evicted bitmap may still sit in an undrawn display list.
* Video frames for the preview come from `MediaMetadataRetriever`, bucketed to 120 ms and
  cached, so scrubbing does not decode on every pixel of drag.
* `TRIM_MEMORY_UI_HIDDEN` clears every cache.
* Sharpening is a per-pixel convolution, so it is computed off the main thread and cached;
  the renderer only reads the cache.

### Drafts keep their own media

The system pickers grant only temporary access, so photos, clips and audio are copied into
app-private storage on import. Deleting a draft prunes any file no other draft refers to,
and Settings shows the total with a one-tap clear.

---

## Known limits and pending features

Nothing below is broken; these are the things not built yet, with the reason.

| Pending | Why it is not in yet |
| --- | --- |
| Playback preview of the whole reel | Media3's `CompositionPlayer` is still experimental. The preview shows the current scene; video scenes scrub frame by frame. Export to watch it end to end. |
| True cross dissolve between scenes | Needs two clips decoding and blending at once. FADE goes through black instead. |
| Moving video inside a collage cell | A cell can hold a clip, but it is rendered as the clip's first frame. Compositing live video into one cell needs Media3's multi-input `VideoCompositorSettings`, whose signature differs between 1.5 and 1.6; it was pulled rather than guessed at a third time. Add the clip as its own scene to get movement. |
| Glow on video scenes | Glow is a bright-pass bloom built from an offscreen render of a still. Photo scenes only. |
| Bundled royalty-free music pack | The picker, pack structure and `docs/music-licenses.md` are ready. No CC0 tracks have been sourced yet - most "free music" licences forbid redistributing the file, which bundling in an APK is. |
| Bundled OFL fonts for text overlays | Text uses the fonts already on the device, so nothing is licensed or shipped. Drop-in fonts can be added later. |
| 10-bit, HDR and log footage | SDR only in 2.0.x. HDR clips will need tone-mapping to SDR before they grade correctly. |
| Beat-aware cuts | Optional extra from the original plan, not needed to post a reel. |
| Subject cut-out (ML Kit) for background blur or colour pop | Same: optional, and it would be the only ML dependency in the app. |
| Preview sharpness past ~4x cell zoom | The preview decodes at cell size plus headroom and softens until the decode catches up. Exports are unaffected. |

## Repo layout

```
settings.gradle.kts, build.gradle.kts, gradle.properties
gradle/libs.versions.toml, gradle/wrapper/
app/
index.html, privacy-policy.html, terms-of-service.html,
child-data-notice.html, cookies-notice.html
docs/play-assets/      512 icon + 1024x500 feature graphic
docs/store-assets/     Play listing copy, screenshot and feature-graphic plans
docs/music-licenses.md
README.md, CHANGELOG.md, RELEASE_NOTES_2.5.2.md
```

---

## Release checklist

1. Bump `versionCode` and `versionName` in `app/build.gradle.kts`.
2. Add the version to `about/ChangelogHistory.kt` (never trim this file).
3. Rewrite `CHANGELOG.md` with the new version only.
4. Add `RELEASE_NOTES_<version>.md` and delete the previous one.
5. Update the web pages, the in-app FAQ and `docs/store-assets/PLAY_LISTING.md` if features changed.
6. `./gradlew :app:bundleRelease`, confirm no "release signing is not configured" warning, check R8 did not strip a serializer, install and smoke test on the S22 Ultra.

---

## Contact

Support address is listed in the app under **About > Support / Contact**.

King Reel is not affiliated with any phone, camera, motorcycle or social media company.
Any such names on this page or in the app describe compatibility only.
