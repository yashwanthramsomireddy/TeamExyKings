# Changelog

All notable changes to King Random are recorded here.

> The in-app changelog (About → Changelog) keeps every version ever released.
> This file is trimmed to the latest version only.

## [1.2.4] — 28 December 2026

versionCode 7.

### Changed
- **All popups** (Changelog, Credits, Update available, Exit) share one look: pitch-black
  background, 1 dp white outline, white text — in every theme, including Light.
- **Exit popup** now reads "Exit App?" / "Are you sure you want to close the application?" with
  **No, Stay** and **Yes, Exit** side by side. Pressing back while it is showing still closes the
  app.
- New `FitText` component: popup titles, popup/action button labels and the exit message stay on
  one line and shrink (down to 10 sp) if the screen is narrow or the system font is large.
