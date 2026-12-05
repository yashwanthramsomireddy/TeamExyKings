# Changelog

All notable changes to King Kids Drawing are documented here.

## [1.1.1] - 2026-12-03

### Changed
- Support / Contact (About) now opens your mail app with the subject
  `King Kids Drawing Support/Request - dd/MM/yyyy, h:mm:ss am/pm` and a prefilled body with
  the app name, version (versionName and versionCode), device, Android version and sent time
- The subject and body are put in the `mailto:` link itself (plus the intent extras), so Gmail
  fills them in correctly
- Shows a "No mail app found on this device" message if no mail app is installed

### Fixed
- Added a current `androidx.fragment:fragment-ktx` (1.8.5) dependency to replace the outdated
  `androidx.fragment:fragment:1.1.0` that the Play In-App Updates library pulled in, which
  Google Play Console flagged as an outdated SDK
