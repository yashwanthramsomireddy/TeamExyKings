# Changelog — King Color

All notable changes to this extension. This file keeps only the current release;
earlier entries are trimmed out at each version.

## [1.0.1] — 2026-12-25

First public release. 1.0.0 was an internal build only; its UI was split between the popup
and a full-tab manager page, and that page is gone.

### Everything is in the popup now
- **Removed `palettes.html`, `palettes.css` and `palettes.js`.** History, Palettes and
  Contrast no longer open a browser tab — they are views inside the popup, reached from the
  three buttons at the bottom of the main view.
- Popup is now a six-view shell: **main · history · palettes · contrast · settings · about**,
  with a back arrow in the header and `Esc` to return.
- Settings and About stay where they were, on the gear and ⓘ icons.

### Changed
- **Removed the "Copy as" row from the main view.** The copy icon on each HEX / RGB / HSL
  row already does the job. The preferred format still lives in Settings, where it controls
  copy-on-pick and swatch taps.
- **Recent now shows 10 picks** (was 12), in a single 5 × 2 grid under the last pick.
- **History shows every stored pick**, not a capped preview — up to the full 100.
- History tiles carry their own select and delete buttons, always visible rather than
  hover-only, so they work on touch.

### Fixed
- **Scrollbars are black.** `color-scheme: dark` plus explicit track, thumb and corner
  colours on the popup, and the same treatment on the three web pages. No white gutter
  anywhere.

### Features (full list for this first release)
- **Eyedropper** — full-viewport overlay with an 8× magnifier loupe, pixel grid and centre
  reticle. Click to pick, `Esc` or right-click to cancel, arrow keys to nudge one pixel
  (`Shift` + arrow for ten), `Enter` to pick from the keyboard.
- Screenshot-based sampling (`tabs.captureVisibleTab`, PNG) so the same code path works on
  Chrome and Firefox, which has no `EyeDropper` API.
- Device-pixel-ratio and page-zoom correct sampling; scrolling during a pick moves the page
  and re-captures after 420 ms with the overlay hidden for the shot.
- **Readouts** — HEX, RGB and HSL together with the nearest CSS colour name.
- **Copy** — one click per format, preferred format remembered, optional copy-on-pick.
- **History** — last 100 picks, newest first, de-duplicated. Multi-select, bulk delete,
  bulk add to a palette, copy all.
- **Palettes** — create, rename, delete; add colours from history or by hex; remove
  individual colours.
- **Export** — CSS custom properties, JSON, or a PNG swatch sheet.
- **Import** — paste any text and every `#rrggbb` / `#rgb` found becomes a palette.
- **Contrast checker** — WCAG 2.2 ratio with AA/AAA verdicts for normal text, large text
  and UI components, a swap button, and a live preview.
- **Settings** — preferred format, copy on pick, loupe zoom (4–16×), pixel grid, keyboard
  shortcut, erase all data.
- **About** — developer (Yashwanth Ram Somireddy), TeamExyKings brand, version, contact,
  the four permissions, and links to the privacy policy and terms (both shipped in the
  package, so they open offline).
- Keyboard shortcut `Alt+Shift+C` to start picking (desktop).
- Pitch-black TeamExyKings theme throughout; 44 px minimum targets and a
  `min(100vw, 360px)` popup.

### Notes
- Desktop only. Firefox for Android (and King Browser through GeckoView) is **not**
  supported in 1.0.1 because `tabs.captureVisibleTab` is not dependable there. The Firefox
  Add-ons listing must not be marked Android-compatible for this version.
- Permissions: `activeTab`, `scripting`, `storage`, `clipboardWrite`. No host permissions.
- No network code of any kind. Nothing leaves the browser.
- Shipped as two standalone packages built from the same code. `manifest.json` is the only
  file that differs between them.
