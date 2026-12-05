# Changelog — King PDF Reader

All notable changes to this app are recorded here. Versions follow
[Semantic Versioning](https://semver.org/).

## Build 6 — 2026-12-03

### Fixed
- Page 1 no longer starts hidden behind the top toolbar
- Two-finger zoom and drag is smoother: the page follows your fingers, then re-sharpens
  when you let go; one-finger drag while zoomed now flings
- Replaced an outdated `androidx.fragment` (1.1.0) pulled in by a library

## [1.0.0] — 2026-11-26

versionCode 1 · First release

### Added

**Reader**
- Continuous vertical scrolling through the whole document, built on Android's own
  `PdfRenderer`
- Pinch zoom and double-tap zoom between 100% and 500%
- Pages re-rendered at each zoom step instead of being scaled up, so text stays sharp
- Night mode that inverts the page for dark-room reading
- Fit-width and fit-page layouts, with an optional gap between pages
- Tap the middle of the page to hide and show the toolbars
- Optional tap-the-edges scrolling: lower third forward, upper third back
- Editable page box in the bottom bar: type a number, press Go, jump there
- Seek slider that scrolls the document live while dragging, and can be hidden in Settings
- Share the open PDF from the reader's top bar
- Search inside a document, with results streaming in page by page (Android 15+)
- Read the current page aloud through the device's own text-to-speech voice (Android 15+)
- Clear messages for password-protected, missing, unreadable and permission-lapsed files

**Bookmarks and recent files**
- Bookmarks per document, with rename, jump and delete from a bottom sheet
- Recent files list with saved reading position, progress bar and last-opened time
- Pin a file to keep it at the top and out of "Clear recent files"
- Search recent files by name
- Opens PDFs handed over from file managers, mail clients and other apps

**Settings**
- Night mode, resume at last page, keep screen on, tap-to-scroll
- Page layout (fit width / fit page), page gaps and page slider
- Render quality: Balanced, Sharp, Sharpest
- Clear recent files, clear all bookmarks
- Back up and restore settings, recent files and bookmarks as a JSON file

**App**
- Pitch-black AMOLED theme (`#000000`) with a white accent, locked by design
- About screen with website, privacy policy, terms of use, changelog, credits, FAQ,
  support, rate and share
- FAQ with six categories and full-text search
- Home screen split in two: the opening action sits above, Recent files fill the lower half
- About (i), FAQ (?) and Settings icons in the home screen's top-right corner
- Splash screen via the AndroidX SplashScreen API
- Update notice when a newer build is published on Google Play: a card at the bottom of
  About and a one-time popup on Home, each shown once per released version
- "More apps by TeamExyKings" opens the Play developer page
- Confirmation dialog before the app closes on a back press
- Every popup shares one style: pitch-black panel with a 1px contrasting border

### Notes
- No `INTERNET` permission is declared. The update check asks the installed Play Store
  app over on-device messaging, so the app itself makes no network request
- Update checks only answer on a build installed by Google Play, closed testing included;
  a sideloaded build quietly shows nothing
- No ads, analytics, crash reporting or accounts
- Encrypted, password-protected PDFs cannot be opened; Android's PDF engine does not
  support them
- Search and read aloud need the PDF text layer, which Android only exposes from
  version 15; both controls are hidden on earlier releases rather than shown inert
- Adaptive launcher icon redrawn inside the 66dp safe zone so no mask clips it
