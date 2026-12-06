# King Player

A free, offline music and video player for Android, built by **Yashwanth Ram Somireddy** under the **TeamExyKings** brand.

Free forever · No ads · No subscription · No login · No tracking

- **Package:** `com.teamexykings.kingplayer`
- **Repo:** `king-player` (private)
- **Current version:** 3.0.4 (versionCode 42)

---

## What it does

### Music tab
- Scans every local audio file (MP3, FLAC, AAC/M4A, WAV, OGG/Opus …) through Android's MediaStore
- Now Playing with album art, title, artist, seek bar and prev / next / play-pause / shuffle / repeat
- **Sixteen things can fill the middle of Now Playing** — the sleeve, a segmented analyser with peak caps, a scope trace, a bloom of petals, VU needles, the decoded waveform filling in behind the playhead, turning tape reels, a spiral, a phosphor XY trace, a radial ring and a dot matrix. When a visual has the centre the sleeve moves to a small square above it, or behind it dimmed, or out of the way entirely
- **Four-corner animated visualizer** — rainbow lightning arcs at each corner that sweep clockwise and pulse while a track plays, drawn on a Compose `Canvas`
- Equalizer with Normal, Rock, Pop, Jazz, Classical, Vocal and Bass Boost presets, free-form band control and a spatial widening effect. It knows which output is attached: on the phone's own speaker only Normal, Rock and Vocal are offered and the faders lock, with a note explaining why; headphones, Bluetooth, USB and a car connection get everything
- **Folders tab** — music browsed by the directories the files sit in, with play and shuffle per folder
- **Artists tab**, with a page per artist. Grouped out of the already-scanned tracks on the folded artist name, not MediaStore's artist id — that id keys on the raw tag, so one differently-cased or space-padded spelling was enough to list the same artist twice
- **Most played**, counted on the device: a track counts once about thirty seconds of it has gone by, measured from the player's position so speed and pauses are handled correctly. Nothing leaves the phone — there is no internet permission to send it with
- **Sort on every list**, each remembering its own order, plus an **A–Z rail** that appears only on lists actually sorted by name. Playlists get an order type of their own whose default is *As arranged*: sorting a playlist is a view over it and never rewrites the running order
- **Resume points** for every track over a minute and every video, cleared automatically once the position leaves the range worth remembering
- **A–B repeat**, enforced inside the playback service so a loop keeps running with the screen off
- **Lyrics** from a sidecar `.lrc`/`.txt` file or the track's own ID3 tag, parsed directly (v2.2–v2.4, `USLT` and `SYLT`) rather than guessed at through `METADATA_KEY_WRITER`. Line-by-line sync, word-by-word sweep on enhanced LRC, nothing fetched from the network
- **Queue** you can reorder, remove from and jump around
- **Recent** tab, list or grid for albums, and any music sub-tab can be hidden down to the one you keep
- **Edit details** — corrects how a track is filed in MediaStore, without rewriting the file
- **Fade between tracks** and **volume levelling** for a mixed library
- **Android Auto** — the app runs as a `MediaLibraryService` and exposes Tracks, Albums, Playlists, Favourites and Folders as a browsable tree the head unit draws itself
- Track menu with **Set as** ringtone, alarm or notification, from the whole track or a section chosen on a range slider (written as a trimmed copy; the original is never touched), with a **preview on the stream the slot will really use** — an alarm auditions at alarm volume, which is the question actually being asked
- **Skip silence**, through the service's own audio pipeline
- Playlists: create, rename, add and remove tracks, stored on-device
- Keeps playing with the screen locked — foreground service + `MediaSession`, with lock-screen play/pause/next/prev
- Keeps playing in the background, with a notification that persists until playback is stopped

### Video tab
- Scans every local video file (MP4, MKV, AVI, MOV, WebM, 3GP …)
- Full-screen player with gesture controls:
  - left half, swipe up/down → **brightness**
  - right half, swipe up/down → **volume**
  - swipe sideways → **seek**, double-tap left/right → ±10 s
- Subtitles: the tracks inside the file, plus `.srt`, `.ass`, `.ssa` and `.vtt` loaded from storage, all from one menu on the CC button
- Pinch to zoom, then drag to move around the magnified picture
- Folder view, and stack / grid / list layouts
- Overflow menu: playback speed, repeat, audio track, file details, share, open with, delete
- Aspect ratio toggle: Fit / Fill / Zoom
- Picture-in-Picture, entered automatically when you leave the app (Android 12+) or from the player button. There is deliberately **no always-on-top overlay**: PiP covers the same ground without `SYSTEM_ALERT_WINDOW`
- **Background audio** (opt-in) — a video's sound carries on after you leave the player. Off by default, so backing out of a film stops it
- Audio keeps running when the screen locks, same foreground service as music

### Classic skin player and widget
- **Classic player**: main transport, equalizer and playlist panels with bevelled chrome and an inset LCD, in the spirit of the old skinnable desktop players
- Four skins — Pitch Black, Classic Blue, Green Machine, Graphite — covering both the classic player and the home-screen widget
- Equalizer faders drive the device's own bands, one fader per band, rather than faking a fixed ten
- **Home-screen widget** with album art, progress and transport, following the same skin

### Everywhere
- Pitch-black AMOLED theme, same design language as King Calc
- **Accent colours** — eight presets, a custom hue, or one taken from the cover of whatever is playing. The background stays pitch black in every case: an accent is a highlight on the black, not a tint over it. Anything too dark to read on black is lifted, hue intact
- **Launcher shortcuts** (shuffle, resume, favourites, videos) and a **Quick Settings tile** for play/pause
- Opening an audio or video file **with** King Player, from a file manager or a share sheet, plays it — matched against the library where possible so it arrives with its artist, artwork and folder queue
- Exit confirmation on back, and an update check through Google Play
- Sleep timer
- About / FAQ / Changelog / Settings in the standard King pill-button layout

---

## Tech

| Area | Choice |
| --- | --- |
| Language | Kotlin 2.0.21 |
| UI | Jetpack Compose + Material 3 |
| Playback | AndroidX Media3 1.5.1 (ExoPlayer), `MediaSessionService` |
| Library scan | Android MediaStore |
| Audio effects | `android.media.audiofx.Equalizer`, `BassBoost`, `Visualizer` |
| Storage | DataStore Preferences + kotlinx.serialization |
| Navigation | Navigation Compose |
| Images | Coil |
| Architecture | MVVM, manual `ViewModelProvider.Factory` (no DI framework) |
| Updates | Google Play In-App Updates (detection only; no INTERNET permission) |
| Widget | AppWidgetProvider + RemoteViews, one generated layout per skin |
| Min / Target SDK | 29 / 36 |
| AGP / Gradle | 8.9.1 / 8.11.1 |

Music and video deliberately share **one** `ExoPlayer` instance inside `PlaybackService`. That is what lets a video's audio survive a screen lock, lets PiP hand the same player a new surface without re-buffering, and keeps one consistent notification for both tabs.

---

## Building

1. Open the project root in Android Studio (Ladybug or newer) and let it sync.
2. `./gradlew assembleDebug` or Run ▶.

### Gradle wrapper jar

This zip ships `gradle/wrapper/gradle-wrapper.properties` but **not** the binary `gradle-wrapper.jar`. Either:

- copy `gradle/wrapper/gradle-wrapper.jar` from any of your other King projects, or
- let Android Studio regenerate it on first sync, or
- run `gradle wrapper --gradle-version 8.11.1` once with a local Gradle install.

### Release signing

Signing values are read from your **user-level** `~/.gradle/gradle.properties`, never from this repo:

```properties
KINGPLAYER_UPLOAD_STORE_FILE=/path/to/kingplayer-upload.jks
KINGPLAYER_UPLOAD_STORE_PASSWORD=...
KINGPLAYER_UPLOAD_KEY_ALIAS=kingplayer
KINGPLAYER_UPLOAD_KEY_PASSWORD=...
```

If those properties are absent the release build still compiles — it just comes out unsigned. Build the Play bundle with:

```
./gradlew bundleRelease
```

---

## Optional: FFmpeg decoder extension

**Read this before expecting AC3 / DTS / E-AC3 to play.**

`androidx.media3:media3-decoder-ffmpeg` is **not published to Maven Central**. Google ships the FFmpeg extension as source inside the Media3 repository, and it has to be compiled locally with the NDK to produce an `.aar`. There is no one-line dependency that bundles it.

King Player is wired for this either way:

- `PlaybackService` uses `DefaultRenderersFactory` with `EXTENSION_RENDERER_MODE_PREFER`, which looks the FFmpeg renderer up reflectively and **silently falls back** to the platform + ExoPlayer decoders when it is absent.
- `app/build.gradle.kts` scans `<project root>/libs/` for an `.aar` whose name contains `ffmpeg`. If it finds one it is added to the build and `BuildConfig.HAS_FFMPEG_EXTENSION` becomes `true`, which also flips the Credits, FAQ and Settings text.

To build the AAR:

```bash
# 1. Tools
#    - Android NDK r27 or similar, plus the usual cmake/make toolchain
git clone https://github.com/androidx/media.git
cd media/libraries/decoder_ffmpeg/src/main/jni

# 2. FFmpeg source (6.0 is the version Media3 currently targets)
git clone https://git.ffmpeg.org/ffmpeg.git ffmpeg -b release/6.0

# 3. Build the native libs for the codecs you want
FFMPEG_MODULE_PATH="$(pwd)/.." \
NDK_PATH="$ANDROID_NDK_HOME" \
HOST_PLATFORM="linux-x86_64" \
ANDROID_ABI=21 \
ENABLED_DECODERS="vorbis opus flac alac pcm_mulaw pcm_alaw mp3 amrnb amrwb aac ac3 eac3 dca mlp truehd" \
./build_ffmpeg.sh

# 4. Assemble the AAR from the media repo root
cd ../../../../..
./gradlew :lib-decoder-ffmpeg:assembleRelease
```

Then drop the resulting `lib-decoder-ffmpeg-release.aar` into `king-player/libs/` and rebuild. Nothing else needs changing.

**In practice you may not need it.** MP4/MKV/AVI/MOV containers and H.264, H.265/HEVC, VP9 and AV1 video already play on stock ExoPlayer using the device's hardware decoders. The FFmpeg extension mainly adds *audio* codecs — AC3, E-AC3, DTS, TrueHD, ALAC — that some phones do not decode natively. `libs/` is gitignored, so the AAR stays out of the repo.

---

## How the visuals read the music

King Player analyses its own output. A `TeeAudioProcessor` sits in the player's audio chain, so `SpectrumTap` sees the decoded PCM on its way to the speaker and `SpectrumAnalyzer` runs the FFT itself.

This replaced `android.media.audiofx.Visualizer`, which had three problems that could not be worked around from outside it:

- it required `RECORD_AUDIO`, even to read the app's own session,
- it was capped at roughly twenty frames a second,
- **it returned zeros whenever the app was in the background**, silently — no exception, no log. The visuals kept animating against a flat signal, and only a full restart brought them back.

Reading our own buffers has none of those. **King Player no longer declares any microphone permission at all.**

`SpectrumAnalyzer` deliberately contains no Android types, so it can be compiled and tested on its own — see the tests described in `RELEASE_NOTES`.

---

## The update check

About ends with an "An update is available" card, and Home shows a one-time popup, when
Google Play has a newer build. Both buttons — Update and Later — record that version code
as seen, so the prompt appears **once per released version**; a later release brings it
back once more.

It uses Google's Play In-App Updates library (`com.google.android.play:app-update-ktx`)
purely for *detection*. The query goes over on-device IPC to the Play Store app, so
King Player still declares no `INTERNET` permission and still makes no network calls of
its own. Downloading is deliberately left to the Play Store — the button just deep-links
to the listing.

Two things worth knowing before you test it:

- **It only works when the app was installed from Google Play**, closed testing included.
  A debug or sideloaded build gets nothing back, `UpdateState` stays `Unknown`, and
  neither the card nor the popup appears. That is by design, not a failure.
- Adding the library means a **Gradle sync** on your side. Worth confirming in the merged
  manifest (Build → Analyze APK, or the Merged Manifest tab) that no `INTERNET` permission
  arrived with it; the artifact does not declare one, but it is a one-minute check before
  a Play upload.

To drop the feature entirely: remove the dependency from `app/build.gradle.kts`, delete
`data/UpdateRepository.kt`, and remove the update card in `AboutScreen.kt` and the popup
in `HomeScreen.kt`. Nothing else depends on it.

---

## Skins and the widget

`PlayerSkin` in `data/model/SkinModels.kt` is the single source of truth — a flat palette
per skin (chrome, bevel highlight and shadow, LCD fill, readout colours, accent, button
colours). The classic player draws its panels from those values, so skins need no bitmap
assets and stay resolution-independent.

The home-screen widget cannot share that code: RemoteViews can host neither Compose nor a
runtime-swapped ProgressBar drawable. Each skin therefore gets its own generated layout
and drawable set:

```bash
python docs/widget-skins/generate.py    # run from the project root
```

That writes `widget_<skin>.xml` plus `widget_panel_/art_/progress_<skin>.xml` into
`app/src/main/res/`. **If you change a skin's colours in `SkinModels.kt`, mirror them in
the `SKINS` dict at the top of that script and re-run it**, or the widget and the player
will drift apart.

Widget transport buttons talk to the running service through `PlayerBus.transport`. When
the process has been fully stopped there is nothing to drive, so a button press opens the
app instead of silently doing nothing.

---

## Project layout

```
king-player/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── res/
│       └── java/com/teamexykings/kingplayer/
│           ├── KingPlayerApp.kt          manual DI container
│           ├── MainActivity.kt           splash, PiP, keep-screen-on
│           ├── core/Format.kt
│           ├── data/
│           │   ├── MediaStoreRepository.kt
│           │   ├── PlaylistRepository.kt
│           │   ├── SettingsRepository.kt
│           │   ├── PlayStatsRepository.kt  counts + resume points (4th store)
│           │   ├── RingtonePreview.kt       auditions on the real stream
│           │   └── model/MediaModels.kt, AccentColour.kt
│           ├── playback/
│           │   ├── PlaybackService.kt    MediaSessionService + ExoPlayer
│           │   ├── PlayerConnection.kt   MediaController -> Compose state
│           │   ├── PlayerBus.kt          in-process bridge to the real player
│           │   ├── MediaItemFactory.kt
│           │   ├── EqualizerController.kt
│           │   ├── SpectrumAnalyzer.kt   FFT, Android-free and unit-tested
│           │   ├── SpectrumTap.kt        TeeAudioProcessor sink
│           │   ├── PlayCountGate.kt      when a play counts, Android-free
│           │   ├── AbRepeat.kt           A-B marks + the service-side loop
│           │   └── KingPlayerTileService.kt  Quick Settings tile
│           └── ui/
│               ├── KingPlayerRoot.kt     nav graph + permission gate
│               ├── KingPlayerViewModel.kt
│               ├── AppIntents.kt         shortcuts and "open with"
│               ├── theme/Theme.kt        colour scheme, Accent.kt
│               ├── components/           CornerVisualizer, FastScroll, SortMenu
│               ├── home/HomeScreen.kt    drawer, tabs, top-bar icons
│               ├── music/                library, Now Playing, EQ, playlists,
│               │                         ArtistsTab, MostPlayedTab
│               ├── video/                library, full-screen player
│               ├── skin/                 classic player + skin widgets
│               └── about/                About, FAQ, Changelog, Settings, Visualizer
├── gradle/libs.versions.toml
├── docs/play-assets/                    Play icon + feature graphic, and generate.py
├── docs/widget-skins/generate.py        regenerates the per-skin widget layouts
├── index.html · privacy-policy.html · terms-of-service.html
├── CHANGELOG.md · RELEASE_NOTES_3.0.0.md · STORE_LISTING.md · LICENSE
```

The app mark lives in `app/src/main/res/drawable/ic_launcher_foreground.xml`. It is laid
out in the 108×108 adaptive-icon viewport and every point stays inside the 33-unit safe
circle around (54, 54) so it survives round and squircle launcher masks — keep new
elements inside that circle if you edit it, and mirror any change into
`docs/play-assets/generate.py`.

Web pages are served from `teamexykings.in/King-Player/`.

---

## Privacy

King Player has no accounts, no analytics, no crash reporting and no advertising SDKs. Everything it reads — your audio and video files, playlists, play counts and settings — stays on the device.

Play counts and resume points are worth calling out, because on most apps a "most played" list means a server somewhere knows what you listen to. Here it is a string in a local DataStore that nothing reads but the app, and it can be cleared from Settings. There is no `INTERNET` permission, so there is no mechanism by which it could leave the phone even if the code tried.

It makes no network calls of its own and declares no `INTERNET` permission. The single outward-facing question is the update check, which asks the Play Store app already on the device whether a newer version exists; the Play Store makes any connection, nothing about the user is sent, and only the offered version code is stored so the same update is not announced twice. `privacy-policy.html` says the same thing in the words users will read.
