# Changelog

All notable changes to King Reel. This file carries the latest version only; the full,
never-trimmed history lives in the app under **About > Changelog**
(`app/src/main/java/com/teamexykings/kingreel/about/ChangelogHistory.kt`).

## [2.0.2] - 2026-12-25

**versionCode 5 · versionName 2.0.2 · release hardening**

No user-facing feature changes. This build makes the production configuration explicit
rather than implicit.

### Changed
- `release` build type now states `isDebuggable = false`, `isJniDebuggable = false` and `isPseudoLocalesEnabled = false`. These were already the defaults for a release build; writing them out means nobody has to take that on trust when reading the file.
- `debug` build type now states `isDebuggable = true` alongside its existing `.debug` applicationId suffix, so the two build types read as an obvious pair.
- `proguard-rules.pro` strips `Log.v`, `Log.d`, `Log.i` and `Log.isLoggable` from release builds with `-assumenosideeffects`. R8 removes the calls **and** the string concatenation that fed them, so library debug logging never reaches a user's logcat and never ships in the binary. `Log.w` and `Log.e` are kept, because those are what make a bug report useful.

### Notes
- The app writes no logs of its own; this rule is aimed at the chatter from Media3 and AndroidX.
- The debug variant installs as `com.teamexykings.kingreel.debug`, a different application ID and therefore a different Play listing. It cannot be uploaded to the production listing by accident.
- Line numbers are still kept (`-keepattributes SourceFile,LineNumberTable`) so Play Console crash reports stay readable.
