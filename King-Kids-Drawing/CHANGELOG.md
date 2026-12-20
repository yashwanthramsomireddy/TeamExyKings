# Changelog

All notable changes to King Kids Drawing are documented here.

## [1.1.2] - 2026-12-12

### Added
- Settings > Display: new "Always on / Keep screen on" switch. Session-only: it is not saved,
  starts Off on every fresh start, and the keep-awake flag is cleared whenever the app stops
  or is destroyed. Shows a short battery caution. Also added to the FAQ.

### Changed (since 1.1.0, if not already applied from 1.1.1)
- Support / Contact opens the mail app with subject
  `King Kids Drawing Support/Request - dd/MM/yyyy, h:mm:ss am/pm` and a prefilled body (app
  name, version, device, Android version, sent time); subject/body are in the `mailto:` link
  so Gmail fills them in
- Added a current `androidx.fragment:fragment-ktx` (1.8.5) to replace the outdated
  `androidx.fragment:fragment:1.1.0` flagged by Google Play Console
