# Changelog

All notable changes to King GPS Camera.
This file carries the latest released version only; the full history lives in
the app's own Changelog screen under About.

## [1.0.0] — 2026-11-19

First release. Version code 1.

### Added
- Location stamp burned into every photo at the moment of capture: place
  headline, country flag, full street address, coordinates, altitude, accuracy,
  bearing, date, time and time zone.
- Four stamp templates — Classic, Detailed, Compact and Minimal — each
  positionable in any of the four corners.
- Independent on/off switch for every stamp field, plus a custom note line for
  a site name, job number or inspector's initials. The "King GPS Camera" credit
  mark is on by default and sits in its own strip at the foot of the stamp.
- Coordinate formats: decimal degrees and degrees/minutes/seconds.
- Units: metric and imperial. Five date layouts and a 12/24-hour clock.
- Adjustable stamp text size and backdrop opacity.
- Decorative location badge tile beside the text on the wide templates.
- Live viewfinder overlay drawn by the same renderer that writes the saved
  file, so the preview is the result rather than an approximation.
- GPS coordinates, altitude, bearing, speed and timestamps written into the
  photo's EXIF metadata.
- Photos saved straight into the device gallery under
  `Pictures/King GPS Camera`, with an in-app grid to browse, open, share and
  delete them.
- Frame shape selector — Full, 16:9, 4:3 and 1:1 — on the viewfinder and in
  Settings. Full is the default: the preview fills the screen edge to edge with
  the controls floating over it, and the saved photo is cropped to exactly that
  shape. The sensor shoots 4:3, so 4:3 keeps the most detail and Full the least.
- Camera controls: flash off/auto/on, front and rear lens, pinch-free zoom
  stops, tap-to-focus and rule-of-thirds grid lines.
- Optional mirroring for front-camera shots and an adjustable JPEG quality.
- Settings export and restore as a local JSON file.
- First-run permission screen that explains what each permission is for, and a
  working camera-only mode when location is declined.
- FAQ with search, and an About screen with changelog, credits and contact.
- Update notice via the Google Play In-App Update library: a one-time prompt on
  the home screen and a highlighted card at the bottom of About. Both buttons
  mark that version as seen, so the prompt never repeats for the same release;
  a later release prompts once more. The app never downloads or installs
  anything itself — Update simply opens the Play Store listing.
- "More apps by us" button in About, opening the TeamExyKings developer page on
  Google Play.
- Support / Contact now opens a prefilled mail: a dated subject line and a body
  carrying the app version, device make and model, Android version and a
  timestamp, so a report arrives with the context needed to act on it.
- Exit confirmation when pressing back on the viewfinder, so a stray back press
  no longer drops out of the app mid-shoot. Back from any other screen returns
  to the camera as usual.
- Pitch-black AMOLED theme with a white accent throughout. Popups are black
  with a 1px white hairline border.

### Notes
- Google Play services location is used where available; the app falls back to
  Android's own `LocationManager` on devices without it.
- Reverse geocoding is the only network call the app itself makes. Turning off
  both the place headline and the full address stops it entirely.
- The update check is handled by Google Play services, not by the app. It only
  works when the app was installed from Google Play; a build installed any
  other way shows nothing rather than guessing.
