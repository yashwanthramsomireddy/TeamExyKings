# RecruitLens — Changelog
TeamExyKings

---

## v2.12 (Play R8 and memory checks; app version 3.1.4, versionCode 38)
- **R8 optimization:** `plugins/withR8Shrink.js` now also switches the generated `android/app/build.gradle` from `proguard-android.txt` to `proguard-android-optimize.txt` (minify and resource shrinking were already on). Keep rules added for our own small native modules (`play-update-check`, text reader, PDF page renderer).
- **Photos:** the camera and gallery pickers no longer re-encode the picture (`quality: 1`, a plain file copy). Before, every photo was fully decoded into memory and compressed again before reading.
- **Scanned PDFs:** each rendered page picture is deleted right after it has been read.
- **Pictures on screen:** the large template sample and the app logo (login, start, splash animation) are decoded at their display size (`resizeMethod="resize"`).
- **Checked, no change needed:** app icon, adaptive icon, splash and the attached logo images contain no government seals or emblems.
- **Build memory:** `plugins/withR8Shrink.js` also sets `org.gradle.jvmargs` to a 3 GB heap and 1 GB metaspace. The first 3.1.4 build stopped in `lintVitalAnalyzeRelease` with a Metaspace error (the Expo default is 512 MB).
- No feature, database or Edge Function change.
