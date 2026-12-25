# Changelog

All notable changes to King Compass are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> The repo changelog keeps only the current release. The full history every
> version has shipped lives in the app, under About → Changelog.

---

## [1.1.3] — 2026-12-25

versionCode 5

### Added

- **Double back press exits.** Back on the Compass tab still opens the exit
  prompt; pressing back again while it is showing now closes the app. A
  deliberate double tap therefore leaves immediately, while a single stray
  press is still caught. Tapping outside or "No, stay" dismisses as before.
  The prompt's wording now says so.

### Changed

- FAQ entry on the exit prompt rewritten to describe the double-press.
- `index.html` gains a card covering the calibration shortcut, the in-app
  changelog and credits, and the exit confirmation.
- `isDebuggable = false` and `isJniDebuggable = false` stated explicitly on the
  release build type. Both were already the defaults — this just makes it
  visible that production builds are never debuggable.

### Unchanged

- `privacy-policy.html` and `terms-of-service.html` are untouched. Nothing in
  this release affects data handling or the terms, so their "Last updated"
  dates deliberately stay where they are.
