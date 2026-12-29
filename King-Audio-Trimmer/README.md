# King Audio Trimmer

Free, offline audio trimmer, cutter and merger for Android by TeamExyKings (Yashwanth Ram Somireddy).

- Package: `com.teamexykings.kingaudiotrimmer`
- Version: 1.6.3 (versionCode 11)
- Min SDK 29 · Target SDK 36 · AGP 8.9.1 · Gradle 8.11.1 · Kotlin 2.0.21

## Features
- Waveform editor: drag handles, pinch/button zoom, tap cursor with "Start here / End here", exact time entry, ±0.1 s nudges, loop, edge previews
- Keep selection **or** remove selection (joined with a click guard), quick 15/30/60 s select, trim silence
- Undo / redo for every edit
- Effects: fade in/out, volume ±24 dB, normalize, speed 0.5–2×, reverse
- Merge tracks: reorder, per-track trim, gap or crossfade, mixed formats
- Ringtone maker, notification and alarm destinations (opens Sound settings; no special permission)
- Video → audio (pick a video, edit its sound)
- Output: Original (lossless cut for MP3, M4A/AAC, Opus), **MP3**, M4A, AAC (.aac), Opus (OGG), FLAC, WAV; bitrate, sample rate, mono/stereo; title/artist/album tags; share after saving
- Exit confirmation on Back at Home (Back again exits); About: Changelog, Credits, Rate us, More apps (Play developer page); update notice when a newer version is on Google Play (also a one-time Home pop-up per update)
- Pitch Black / White / System themes, 5 fonts, 8 accents (Black hidden on dark themes, White hidden on the light theme)

## Stack
Kotlin, Jetpack Compose + Material 3, MVVM with manual ViewModel factories (no Hilt), DataStore, Navigation Compose, SplashScreen API. Audio uses Android's MediaExtractor / MediaCodec / MediaMuxer / MediaStore, plus one bundled native library for MP3 output: **LAME 3.99.5** (encoder only, LGPL), built from `app/src/main/cpp` as its own shared library `libmp3lame.so` with a thin JNI wrapper `libkingmp3.so`. The other extra dependency is Google's Play In-App Updates library (`com.google.android.play:app-update`), used only to detect that an update exists; the app still has no INTERNET permission. On builds not installed from Google Play (debug, sideload) it reports nothing.

## Build
1. Open the folder in Android Studio and let Gradle sync. The first sync/build downloads the **NDK** and **CMake** (SDK Manager › SDK Tools › "NDK (Side by side)" and "CMake" 3.22.1) and compiles LAME, so it takes longer than before. Tip on Windows: keep the project path short.
2. Run the `debug` configuration on your phone (installs as `...kingaudiotrimmer.debug`).
3. For a signed release bundle, add these to your **user-level** `gradle.properties` (`%USERPROFILE%\.gradle\gradle.properties`):

```
KINGAUDIOTRIMMER_UPLOAD_STORE_FILE=C:\\path\\to\\keystore.jks
KINGAUDIOTRIMMER_UPLOAD_STORE_PASSWORD=...
KINGAUDIOTRIMMER_UPLOAD_KEY_ALIAS=...
KINGAUDIOTRIMMER_UPLOAD_KEY_PASSWORD=...
```
Then Build › Generate Signed App Bundle, or `gradlew bundleRelease`.

## Project layout
```
app/src/main/cpp/                 CMakeLists.txt, kingmp3.c (JNI), lame/ (LAME 3.99.5 encoder sources + licence)
app/src/main/java/com/teamexykings/kingaudiotrimmer/
  MainActivity.kt            splash, theme host, "Open with"/Share intents
  navigation/                routes + NavHost
  update/                    UpdateStatus (Play update check) + openPlayStore
  ui/theme/                  Pitch Black / White / System, fonts, 8 accents
  ui/components/             PillButton, SectionCard, AppTopBar, Controls, AppDialog / BorderedDialog / ExitConfirmDialog (pitch-black pop-ups, white outline), FitText (one-line labels)
  ui/export/                 ExportRunner (progress/cancel) + shared result dialogs
  ui/screens/                home, editor (+WaveformView), merge, settings, about, faq
  data/settings|recent|backup  DataStore repos, Backup/Restore (JSON)
  audio/                     PcmDecoder, WaveformExtractor (progressive + cached),
                             AudioTrimEngine (pipeline), LosslessCutter, FormatPlanner,
                             CodecEncoderSink (AAC/ADTS/Opus/FLAC), Mp3EncoderSink + Mp3Native (LAME),
                             WavWriter, PcmTools
                             (scratch file, channel mixer, resampler), MediaStoreSaver
index.html, privacy-policy.html,
  terms-of-service.html        website pages (project root) → teamexykings.in/King-Audio-Trimmer/
docs/store-assets/            icon-512.png, feature-graphic-1024x500.png (Google Play)
v1.6.3.md                    release notes for the current version (latest only)
```

## How export works
`FormatPlanner` decides, and the editor shows the same sentence above the Save button.

| Situation | Path |
|---|---|
| Original format, nothing changed, source is MP3 / AAC / Opus | Lossless copy of compressed frames |
| Anything else | Decode → scratch PCM file on disk → join / reverse → resample + speed → gain + fades → encoder |

Android has no MP3 encoder, so MP3 is encoded by the bundled LAME library (constant bitrate, joint stereo, sample rate snapped to a valid MP3 rate; LAME lowers the bitrate itself when a low sample rate requires it). If a lossless cut copies no frames (some video containers), the engine falls back to decode + re-encode automatically. FLAC and Opus encoders depend on the phone; unavailable formats are hidden (`EncoderSupport`).

## Native build notes
- Both libraries are linked with 16 KB page alignment (`-Wl,-z,max-page-size=16384`, `ANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES`), ABIs: arm64-v8a, armeabi-v7a, x86_64. Release builds ship native debug symbols (`SYMBOL_TABLE`).
- LAME is kept as a separate shared library so it can be replaced independently, as the LGPL expects. Its licence text is in `app/src/main/cpp/lame/COPYING`; credit is shown in About › Credits.

## Waveform speed
One decoding pass, bulk PCM copy, 50 peaks per second, progressive updates, result cached in the app cache (`waveforms/`). The editor opens immediately.

## Backup JSON
Settings (theme, font, accent, default fade) and the recent-files list only. The dismissed-update marker is not backed up. No audio.

## Testing the update notice
Upload a higher versionCode to an internal-testing track, install the older build from that track, then open the app. Play must have processed the new version first.

## Rules
Free forever · no ads · no subscription · no login · no analytics · no tracking · offline · private repo.
