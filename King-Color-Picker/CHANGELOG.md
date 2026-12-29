# Changelog

All notable changes to King Color Picker are documented here.

## [1.3.7] — 2026-12-28

### Changed
- All popups (Exit App, Update available, Credits, file preview / Rename color) now share one look: pitch-black background with a 1px white outline.
- Popup and button text is kept on a single line on every screen size — it shrinks slightly instead of breaking into two lines. The Exit App popup now reads: "Exit App?" / "Are you sure you want to close the application?" / "No, Stay" "Yes, Exit".
- Double back confirmed: pressing back again while the Exit App popup is open closes the app.
- Update popup text shortened to "A new version is ready on Google Play."

## [1.3.6] — 2026-12-25

### Added
- Pressing back a second time while the "Exit App?" prompt is showing now closes the app. Tapping outside the prompt no longer dismisses it.
- FAQ: new entries for Contact Support and for closing the app.

### Changed
- Release build explicitly set to non-debuggable (`isDebuggable = false`); the `.debug` build variant remains local-only and is never what Play receives.
- Privacy Policy updated to describe the Contact Support email (pre-filled by the app, sent only if you press send in your own email app).

## [1.3.5] — 2026-12-24

### Improved
- Lower memory use on the camera screen: each live color reading now frees its camera frame immediately after reading the centre pixel, and sampling only runs while the screen is visible (it stops when the app is in the background). No change to how the picker looks or works.

## [1.3.4] — 2026-12-03

### Added
- New **Contact Support** button on the About screen. It opens your mail app with a pre-filled email to the developer: subject "King Color Picker Support/Request" plus date and time, and a body with a space for your description followed by basic device details (app version, device make/model, Android version, send time). No data is sent automatically — you review the email and press send yourself.

## [1.3.3] — 2026-11-27

### Fixed
- Hold / Copy / Save buttons on the camera screen wrapped their labels onto two lines ("Sav / e") on narrower or higher-density screens (Galaxy S9, S22, S26). Reduced the buttons' inner padding and forced single-line labels so all three fit side by side on any width.

## [1.3.2] — 2026-11-27

### Fixed
- Pre-emptively fixed the same outdated `androidx.fragment:fragment:1.1.0` transitive dependency reported by Play Console for King Info — this app pulls it in from the same `app-update-ktx` library, so it would have surfaced the same warning here too. Added a direct dependency on a current fragment version.

## [1.3.1] — 2026-11-26

### Changed
- Exit App confirmation dialog is now pitch black with a 1px white outline, matching the rest of the app's black/white look, instead of the plain system dialog style.

## [1.3.0] — 2026-11-19

### Fixed
- About/FAQ screen-opening animation felt sluggish (~1.2s delay) — `androidx.navigation:navigation-compose:2.8.0` introduced default animated enter/exit transitions for `composable()` destinations (older versions switched instantly). Added explicit short fade transitions (120ms) at the `NavHost` level so navigation feels snappy again.
- Back press on the camera (home) screen closed the app instantly with no confirmation. Added an "Exit App?" confirmation dialog, themed to the app's black/white look, with "No, Stay" and "Yes, Exit".

### Added
- In-app Changelog screen, linked from About, listing version history newest-first (this screen).
- Credits popup is now a custom dialog with a 1px border (white in the black theme) instead of the plain system dialog.
- "Rate Us" button in About, directly above Share — opens the app's own Google Play listing.
- "Explore More Apps" button in About, directly after Share — opens the TeamExyKings developer profile on Google Play.
- Update-available notice: About now shows a highlighted "An update is available" card with an "Update on Google Play" button whenever Google Play reports a newer version. The home screen also shows a one-time popup (Update / Later) the first time a given version is detected — dismissing either way marks that version as seen so it won't show again until a still-newer version appears. Uses Google Play's In-App Updates library (`com.google.android.play:app-update-ktx`); no internet permission needed, and it only works for a Play-installed build (a sideloaded build shows nothing).
- Privacy policy and FAQ updated to describe the update check.

## [1.2.1] — 2026-11-11

### Changed
- About screen: Privacy Policy and Terms of Use now point to the website's new per-app folder path (`teamexykings.in/King-Color-Picker/...`); Visit Website now opens the site's home page.
- Project structure: `index.html`, `privacy-policy.html` and `terms-of-service.html` moved from `web/kingcolorpicker/` to the project root, to match the local folder layout.

## [1.2.0] — 2026-11-09

### Changed
- Removed the 20-save cap on Recent Colors — you can now save as many colors as you want; the oldest entries are no longer dropped automatically. FAQ, empty-state text, and the website updated to match.
- About screen's pulsing icon glow now traces the icon box's own rounded-square shape instead of a circular halo — it previously showed as a glow peeking out specifically at the 4 rounded corners, since a circular halo doesn't match a rounded-square box evenly.
- About screen now shows "Private by design: No ads, no tracking, works offline" below the version number.

### Verified (no change needed)
- Website/privacy/terms URLs already point to the correct `teamexykings.in/kingcolorpicker/` path — nothing was redirecting to an old path.

## [1.1.2] — 2026-11-08

### Fixed
- Release build failure: `Unresolved reference: stickyHeader` in `FaqScreen.kt`. `stickyHeader` is a member function of `LazyListScope`, not a top-level import — an incorrect `import androidx.compose.foundation.lazy.stickyHeader` line was removed; it's called directly inside the `LazyColumn` block, no import needed.

## [1.1.1] — 2026-11-07

### Fixed
- About screen: content wasn't scrollable, so on shorter screens the lower buttons (Credits, Share, etc.) could be pushed off-screen with no way to reach them. The screen now scrolls.
- About screen buttons: long labels (e.g. "Share King Color Picker") were wrapping to a second line. They now stay on one line and shrink/ellipsize gracefully instead.

## [1.1.0] — 2026-11-05

### Added
- Live stability percentage shown next to the HEX code while scanning — a rolling-variance read on how steady the last few camera samples have been (shown as "Reading…" until enough samples are collected, then as "NN% stable"). Not a measure of color accuracy against any reference — camera-based color picking has no ground truth to compare against — and the FAQ now explains this plainly.
- FAQ is now split into clearly labeled categories with a search bar at the top.
- About → Credits now groups every tool by category (Language, UI Framework, Camera, Architecture & Libraries) instead of one flat list.
- About screen's app icon now has a soft pulsing glow behind it.

### Changed
- Website updated to describe the new stability readout.

## [1.0.1] — 2026-11-01

### Fixed
- Release build failure: wrong `LocalClipboardManager` import (`androidx.compose.foundation` instead of `androidx.compose.ui.platform`) in `CameraScreen.kt` and `PaletteScreen.kt`.
- Release build failure: `Color(0xFF000000 or (r shl 16) or ...)` caused an Int/Long overload-resolution mismatch against the Compose `Color(Long)` constructor. Replaced with the explicit `Color(red = r, green = g, blue = b)` constructor in both files — no bit-masking, no ambiguity.

### Changed
- compileSdk/targetSdk raised to 36 (was 35) to match the Play Console upload requirement.

## [1.0.0] — 2026-11-01

### Added
- Initial build: live camera color picker with a center-crosshair sampling loop showing HEX, RGB, and HSL simultaneously.
- **Hold** button to freeze the current reading; **Copy** to clipboard.
- **Save** action and a **Recent Colors** screen (rename, delete), capped at the 20 most recent saves.
- **Export palette** — shares all saved colors as one organized `.txt` file via a real file attachment (FileProvider + `ACTION_SEND`).
- Pure AMOLED black theme with a white accent (fixed, no theme picker).
- About screen matching the King Ecosystem layout (Visit Website, Privacy Policy, Terms of Use, FAQ, Credits, Share) — no Donate button.
- FAQ covering privacy, camera permission, picking accuracy/limitations, saving & history behavior, export, and general app info.
- Unique launcher icon and Play Store assets: a white eyedropper glyph with a single rainbow-gradient color drop.
- Web pages (index, privacy policy, terms of service) for `teamexykings.in/kingcolorpicker/`.
