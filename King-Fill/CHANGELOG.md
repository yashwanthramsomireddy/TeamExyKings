# Changelog — King Fill

## [1.1.0] — 19 December 2026

First store release. Fixes everything found in 1.0.0 testing, moves the whole
interface to a pitch-black monochrome theme, and widens aspect-ratio coverage.

### Fixed
- **Every action button in the panel was dead.** A `stopPropagation` listener on
  `.panel` sat between the buttons and the click delegate on the shadow root, so
  Auto Fill, Fit my screen, Reset zoom, Reset picture, Flip, Rotate, Centre,
  Save frame, and the header's settings/reset/close icons never fired. The
  delegate now lives on `.panel` itself.
- **`TypeError: Cannot read properties of null (reading 'style')` in `applyAccent`.**
  A settings broadcast reached tabs where no panel was mounted. `applyAccent`,
  `layout`, `sync` and `removeYtButton` are now all safe before mount.
- **`NotFoundError` from `insertBefore` on the YouTube player button.**
  `insertBefore` needs a direct child, and the settings button can sit inside a
  wrapper in current player builds. The button is now inserted relative to the
  reference button's own parent, with an append fallback, and the whole insert is
  wrapped so a player rebuild mid-insert cannot throw.
- Duplicate player buttons after a player rebuild; the button is now re-injected
  only when the previous one has actually left the document.
- `innerWidth` was referenced without `window.`, which could throw in strict
  contexts.
- The focus-dim cut-out did not follow the page as you scrolled.
- The MutationObserver and the scroll handler now coalesce into one update per
  animation frame instead of firing on every page mutation.
- The shadow-DOM sweep in video detection only runs when the light DOM has no
  usable video.

### Changed
- **Monochrome pitch-black interface.** White accent by default, redesigned
  toggles with a sliding knob, sliders with a filled track, smoother panel open
  and tab transitions, more breathing room throughout.
- **Wider panel (404 px) and wider popup (384 px)** so nothing is cramped.
- Accent colour picker now offers white and light grey first; cyan, amber, green
  and red remain available in settings.
- The popup shows the keyboard shortcuts at a glance.
- The crop shortcut cycles a short, useful list (Off, My screen, 16:9, 18:9,
  21:9, 32:9, 2.39) rather than all twenty ratios.

### Added
- **About** — an ⓘ icon in the panel header opens an About pane naming the
  developer (Yashwanth Ram Somireddy) and the TeamExyKings brand, with version,
  price, tracking and data-collection facts and links to the website, about,
  privacy, terms and support email. The same card is on the settings page and in
  the popup.
- **Twenty crop ratios**, grouped as display and film:
  display 9:16, 1:1, 5:4, 4:3, 3:2, 16:10, 5:3, 16:9, 18:9, 21:9, 24:10, 32:9,
  32:10; film 1.66, 1.85, 2.00, 2.20, 2.35, 2.39, 2.76 — plus Off and My screen.
  Each chip carries a tooltip saying what it is for.
- Every crop chip, preset chip, toggle and action button is now covered by a test
  that dispatches a real DOM click.
- **Firefox build** — a second package with its own manifest (add-on ID, event
  page, data-collection declaration, Firefox 140 desktop / 142 Android minimums).
- `docs/store_description.txt`, `docs/app_icons/` and `docs/store_promo_assets/`.

### Known limits
- Protected (DRM) streams — Netflix, Prime Video, JioHotstar, Disney+, Max — do
  not allow any extension to read their pixels. Frame scanning, sharpness, glow
  and saving a frame are unavailable there; everything else works. The panel
  detects this and explains it rather than failing silently.
- Frame interpolation and HDR boost are deliberately not included; neither can be
  done honestly in a browser extension.
