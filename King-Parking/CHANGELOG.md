# Changelog

All notable changes to King Parking are recorded here.

## [1.1.1] — 3 December 2026

**versionCode 3**

### Changed
- **Support / Contact** now opens your mail app with the message already written:
  - Subject: `King Parking Support/Request - dd/MM/yyyy, h:mm:ss am/pm`
  - Body: a greeting, a "Description:" line to fill in, and device details (app name, version and build, device, Android version and API level, time sent).
  - The subject and body are placed in the mail link itself, so Gmail fills them in too.
  - If no mail app is installed, you get a message and the support address is copied.

### Fixed
- Updated the AndroidX Fragment library (it was 1.1.0, flagged as outdated by Google Play) to 1.8.5.

### Notes
- Nothing is sent by the app. The email is only drafted for you to review and send yourself, and King Parking still ships **without the INTERNET permission**.
