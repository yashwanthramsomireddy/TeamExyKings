# Changelog

All notable changes to King Random are recorded here.

> The in-app changelog (About → Changelog) keeps every version ever released.
> This file is trimmed to the latest version only.

## [1.2.1] — 3 December 2026

versionCode 4.

### Changed
- **Support / Contact email** — now opens a ready-to-send draft to the developer:
  - Subject: `King Random Support/Request - dd/MM/yyyy, h:mm:ss am/pm`
  - Body: greeting, "I require support/feature request:", an empty `Description:` for the user,
    then device details — app name, version and versionCode, device (manufacturer in lowercase
    plus model), Android release and API level, and the sent time.
  - Subject and body are placed in the `mailto:` link itself (`Uri.encode`) as well as in the
    intent extras, so Gmail no longer opens with an empty subject and body.
  - If no mail app is installed a "No mail app found on this device" message is shown.
- `compileSdk` / `targetSdk` 36.
- Added an explicit `androidx.fragment:fragment-ktx` 1.8.6 dependency to replace the outdated
  `fragment` 1.1.0 that Play Console flagged.
