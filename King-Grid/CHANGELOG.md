# Changelog

All notable changes to King Grid are recorded here.
This project uses [Semantic Versioning](https://semver.org/).

## [1.1.1] — 2026-12-03

versionCode 3 · versionName 1.1.1

### Changed
- **Support / Contact email rewritten.** The mail now opens with a standard TeamExyKings
  subject and body:

  ```
  Subject: King Grid Support/Request - 03/12/2026, 10:12:48 pm

  Hi Yashwanth,

  I require support/feature request:
  Description:

  Device details:
  App: King Grid 1.1.1 (3)
  Device: samsung SM-S908E
  Android: 16 (API 36)
  Sent: 2026-12-03 22:12
  ```

  App name and version are read from `BuildConfig`, so they can never drift from the build.

### Fixed
- **Gmail opened an empty draft.** The subject and body were only set as intent extras, which
  Gmail ignores. They are now also encoded into the `mailto:` URI with `Uri.encode`, and still
  passed as extras for mail apps that read those instead.

### Notes
- Added a Gradle constraint raising `androidx.fragment:fragment` to 1.9.1. King Grid does not
  use Fragment directly — an old version arrives transitively and Google Play reported it as an
  outdated SDK. A constraint raises the resolved version without adding Fragment to the app.
- No change to features, permissions, data handling or the Data Safety answers.
