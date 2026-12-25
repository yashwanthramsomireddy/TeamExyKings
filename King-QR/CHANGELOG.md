# Changelog

All notable changes to King QR are recorded here.
This file keeps only the latest released version; the full history lives in the app's own Changelog popup (About → Changelog).

## [1.2.0] — 25 December 2026

**versionCode 6 · versionName 1.2.0**

### Added
- **Tap to focus.** Tap anywhere on the camera view to focus and meter on that spot; a brief ring shows where.
- **Edit & regenerate from History.** Open an entry and tap *Edit & regenerate*: Generate opens with the details filled in (Wi-Fi, UPI, contact, link or text). The original entry is untouched.
- **Colours and logo for generated codes.** Choose a code colour and background from dark-on-light presets, and optionally add a centre logo from the gallery (read through Android's photo picker, downsampled to 256 px, never stored). With a logo the code uses error-correction level H (capacity 1,273 characters).
- **Batch scan mode** (off by default; enable in Settings → Scanning). The camera keeps running and collects each distinct code in a list instead of opening a result. A Batch chip on the camera opens the list with Copy all, Share all and Clear. Codes are still saved to History if history is on. The list holds up to 500 codes and lasts until cleared or the app closes.

### Changed
- Play Store icon (`docs/store-assets/play-icon-512.png`) is now a full-bleed opaque square, as Google Play prefers.
- In-app FAQ, Changelog, README, store listing and website updated for the above.
