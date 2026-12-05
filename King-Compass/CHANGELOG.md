# Changelog

All notable changes to King Compass are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> The repo changelog keeps only the current release. The full history every
> version has shipped lives in the app, under About → Changelog.

---

## [1.1.1] — 2026-12-03

versionCode 3

### Changed

- **Support / Contact email is now pre-filled.** Tapping it opens a message
  already carrying the subject `King Compass Support/Request - dd/MM/yyyy,
  h:mm:ss am/pm`, a description placeholder, and the app version, versionCode,
  device manufacturer and model, Android release and API level, and a
  timestamp. The subject and body go in the `mailto:` URI as well as in the
  intent extras, because Gmail opens blank when given the extras alone.
- App name and version now come from a single `AppInfo` object backed by
  `BuildConfig`, instead of a PackageManager lookup and hardcoded strings.

### Fixed

- **Native debug symbols** are now shipped inside the release bundle
  (`ndk { debugSymbolLevel = "FULL" }`), clearing Play Console's "you've not
  uploaded debug symbols" warning. The native code comes from AndroidX
  (graphics-path, DataStore), not from King Compass.
- **Outdated `androidx.fragment` 1.1.0** pulled in transitively by the Play
  in-app update library, which Play Console flagged as an outdated SDK. A
  dependency constraint raises it to 1.8.5. Nothing in King Compass uses
  Fragment directly.

### Build

- `compileSdk` and `targetSdk` raised to 36.
- `buildConfig` build feature enabled.
