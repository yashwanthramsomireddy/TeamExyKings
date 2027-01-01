# Changelog

## 1.0.1 (versionCode 2) - 1 January 2027

- App renamed to **Vaccine-Track** (launcher label, splash, About, share text, web pages).
- **Card photos:** keep up to 10 pictures per baby of the paper vaccination card, a prescription
  or a clinic slip. Reached from the Vaccines tab.
  - Added through Android's photo picker, so no storage permission is needed and the app never
    sees the rest of the gallery.
  - Resized to 1600px JPEG on import and stored in the app's private files directory, not in the
    gallery.
  - Optional caption per photo, tap to view full size, delete from the viewer.
  - Included in the JSON backup as base64 so photos move to a new phone with everything else.
  - Room database migrated 1 -> 2 for the new `card_images` table; existing records are kept.
- **Pop-ups:** every dialog now uses a shared shell with the theme background (pitch black by
  default) and a 1dp white outline, instead of the default Material grey panel. This covers the
  exit, what's new, mark-given, add-measurement, delete, baby add/edit, changelog, credits, card
  photo and date picker dialogs.
- **Double back to exit:** back on the Home tab opens the exit confirmation, and a second back
  press closes the app.
- Upload signing configuration wired into `app/build.gradle.kts`, read from the
  `VACCINE-TRACK_UPLOAD_*` properties in `gradle.properties`.
- Backup files are now named `vaccine-track-backup-<timestamp>.json`.
- Two new FAQ entries (card photos, how to close the app); web pages and Play description updated
  to match.
