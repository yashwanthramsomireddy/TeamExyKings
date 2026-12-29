# Changelog — King Color

All notable changes to this extension. This file keeps only the current release;
earlier entries are trimmed out at each version.

## [1.0.4] — 2026-12-29

First public release. 1.0.0 to 1.0.3 were internal builds.

### Added
- **`LICENSE`** — proprietary, All Rights Reserved. Confirms the repo is private and that
  King Color is not open source, while granting store users the right to run the published
  extension. Covers the source, assets, icons, artwork, docs and the King Color /
  TeamExyKings names.

### Changed
- **Web page URLs corrected** to `https://teamexykings.in/King-Color/…` (capitalised, with
  the hyphen) everywhere: both manifests' `homepage_url`, the Open Graph URL on
  `index.html`, the listing links in `docs/store_description.txt`, the README and the
  submission checklist. The Firefox add-on ID stays `kingcolor@teamexykings.in` — that is
  an identifier, not a URL, and changing it would register a different add-on on AMO.

### Fixed
- **Chrome Web Store upload rejection.** `manifest.description` was 152 characters; the
  store caps it at 132. It is now 121 and matches the SHORT description in
  `docs/store_description.txt` word for word, in both manifests. `name` (34/45),
  `short_name` (10/12) and `version` were checked at the same time and are within limits.
- **The back arrow no longer shows on the main view.** `.icon-btn { display: inline-flex }`
  was overriding the `hidden` attribute, which the UA stylesheet only enforces with a
  low-priority `display: none`. A global `[hidden] { display: none !important }` fixes it
  and two others the same bug was causing: the **Recent block** and the **selection bar**
  were both on screen when they should have been hidden.
- **Scrollbars are black** in the popup and on the three web pages — `color-scheme: dark`
  plus explicit track, thumb and corner colours. No white gutter anywhere.

### Changed
- **No tab is blocked by the extension any more.** `startPick` used to screen the tab's URL
  against a scheme and host list and refuse before trying. That pre-screening wrongly ruled
  out tabs the browser would have allowed, and it is gone: every tab is attempted with
  `scripting.executeScript`, and only the browser's own refusal stops a pick.
  - **`file://` pages now work** once the user switches on *Allow access to file URLs* for
    King Color. The old build refused them outright.
  - When a pick is refused, the message says the browser blocked it — and for a `file://`
    tab, names the exact switch to turn on, per browser.
  - Browser-internal pages (`chrome://`, `about:`, the PDF viewer) and the extension stores
    are still refused, by the browser. No extension can run there.
- Everything lives in the popup: **main · history · palettes · contrast · settings · about**,
  with a back arrow on sub-views and `Esc` to return. The 1.0.0 full-tab manager page
  (`palettes.html` / `.css` / `.js`) is deleted; nothing opens a browser tab.
- The main view has **no "Copy as" row** — each HEX / RGB / HSL row has its own copy icon.
  The preferred format lives in Settings, where it drives copy-on-pick and swatch taps.
- **Recent shows 10 picks**, in a 5 × 2 grid. **History shows every stored pick**, up to 100.
- History tiles carry their own select and delete buttons, always visible rather than
  hover-only, so they work on touch.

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
  supported in 1.0.4 because `tabs.captureVisibleTab` is not dependable there. The Firefox
  Add-ons listing must not be marked Android-compatible for this version.
- Permissions: `activeTab`, `scripting`, `storage`, `clipboardWrite`. No host permissions.
- No network code of any kind. Nothing leaves the browser.
- Shipped as two standalone packages built from the same code. `manifest.json` is the only
  file that differs between them.
