# Changelog

All notable changes to King App Backup are recorded here.
Only the latest released version is kept in this file; the full history lives in the app's
Changelog dialog (About → Changelog).

## [2.1.1] — 3 December 2026

**versionCode 6 · versionName 2.1.1**

### Changed
- **Support / Contact email** now opens with the subject and body pre-filled:
  subject `King App Backup Support/Request - dd/MM/yyyy, h:mm:ss am/pm`, and a body with a
  description prompt plus device details (app name, version and code, device, Android version
  and API level, sent time). The subject and body are placed in the `mailto:` link itself as well
  as in the intent extras, so Gmail no longer opens an empty message. A toast appears if no mail
  app is installed.

### Fixed
- Play Console warning that `androidx.fragment:fragment:1.1.0` is outdated: a current
  `androidx.fragment` (1.8.8) is now declared directly so the old transitive version is no longer
  used.
