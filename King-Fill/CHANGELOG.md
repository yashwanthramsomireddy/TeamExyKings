# Changelog — King Fill

## [1.2.8] — 27 December 2026

Fixes the Auto Fill failure found in 1.1.0 testing, moves Settings into the
toolbar popup, matches the player button to YouTube's own controls, and adds the
King Ecosystem dark-mode marker.

### Fixed
- **The Chrome Web Store refused the upload**: the manifest `description` was
  over the 132-character limit. It is now 111 characters, and the same text is
  used in both manifests and as the store summary.
- **The player button did not match the YouTube control bar.** Measured against a
  real bar, it was wrong in four ways, now all fixed:
  - **It rendered grey while every sibling was white.** `updateYtButton` cleared
    the inline colour to `''` when idle, dropping back to the player's dimmed
    inherited colour, and an extra `opacity: .9` darkened it further. The colour
    is now set explicitly — white when idle, the accent when a fill is active —
    and the opacity tweak is gone.
  - **It sat below the centre line of its neighbours.** The player's right-hand
    control group is a **flex container**, so `height: 100%` and `vertical-align`
    did nothing. The button now gets `align-self: center` and `flex: 0 0 auto`
    from the stylesheet, and its icon is `display: block` so it no longer rests
    on the text baseline. The rules are unscoped, so they hold wherever in the bar
    the button is inserted, and are inert outside a flex container.
  - **It latched an undersized fallback on load.** The sizing ran only when the
    button was created, and `ensureYtButton` returned early ever after. The
    control bar auto-hides, and a hidden bar measures 0x0, so a button created
    while it was hidden fell back to 36px and stayed there for the life of the
    page — which is most page loads. The size is now re-checked on every scan and
    on entering or leaving fullscreen, a zero measurement never overwrites a good
    one, and the write is skipped when nothing changed.
  - **Its box was assumed rather than measured.** The button now takes the width
    and height of a real sibling button, measured at runtime and set with
    `!important` so the player's own rules cannot override it, re-checked once
    after the player settles. A fixed size is not used, because the control bar
    scales with the player and the buttons are larger in fullscreen; 36px is only
    a fallback for when nothing can be measured.
  - **The icon overflowed its own button, and used the wrong grid.** Measured on
    a live player, the SVG was rendering **72x56 inside a 48x40 button**, and it
    was drawn on a 36x36 viewBox when the current YouTube controls use **24x24**
    — about a third too small once scaled.
    Pinning the SVG with an inline `width`/`height` set to `!important` did not
    hold: the page still rendered it at 72x56. Rather than keep trying to
    out-specify a stylesheet we do not control, **the icon is now rendered inside
    a shadow root**, which the page stylesheet cannot cross at all. A `<button>`
    cannot host a shadow root, so a `<span>` inside it does; `color` still
    inherits across the boundary, so `currentColor` keeps working. The artwork is
    redrawn on the 24 grid and sized in pixels from the measured button.
  - **The idle colour was forced to pure white.** The surrounding controls are
    `#eee`, so ours read brighter than its neighbours. It now copies the colour
    off the reference button instead of assuming one.
  - **The artwork was too small and drawn as a stroked outline.** Stroked icons
    read thin beside YouTube's filled ones, and host CSS of the form
    `.ytp-button svg { fill: #fff }` overrides a `fill="none"` attribute and
    turns a stroked icon into a featureless white blob. It is now a filled design
    with no stroke attributes at all, sized 26x18 inside the 36x36 viewBox to
    match the optical size of the CC, settings and fullscreen icons.
- **"Hold to compare" did not show the original.** It cleared the video's zoom
  and colour but left the glow layer and the focus-dim overlay up. All three now
  come off while the key is held.
- **"Reset everything" kept Glow switched on.** It was deliberate and it was the
  wrong call — a reset now clears glow and focus dim as well.
- **The glow layer could cover the video.** If the picture could not be measured,
  the cut-out over the video was never applied and the blurred layer painted over
  everything. It now hides itself rather than painting without a hole.
- **Auto Fill left black bars behind while reporting success.** Two causes: the
  zoom it worked out was silently capped by the *Maximum zoom* slider setting,
  and the result was never checked. Auto Fill is now closed-loop — it applies a
  zoom, measures the picture the browser is actually painting, and corrects up to
  three times. The slider limit no longer caps it; a separate hard ceiling
  applies instead.
- **Auto Fill now reports the truth.** The message is "Filled ×1.34", "Partly
  filled ×…", "Zoom limit reached — try a crop ratio", or "Could not measure this
  video". It never claims success it did not achieve.
- **`TypeError: Cannot read properties of null (reading 'classList')`.**
  `ensureYtButton` runs from the scan loop and the mutation observer, both of
  which can fire before the panel is built. Every reference to the floating
  button is now guarded.
- **Player button did not match the YouTube controls.** It was 40 px wide with
  its own padding and a 24×24 icon. It is now 48 px with no padding and a 36×36
  viewBox, which is how YouTube draws every other button in that bar.
- A video whose picture is narrower than the player could not be filled at all,
  because the needed zoom exceeded the slider limit.

### Changed
- **Settings now live inside the toolbar popup** — a scrollable Settings view
  behind the gear icon, with everything the separate options tab used to hold:
  general switches, accent colour, maximum zoom, the shortcut editor, the site
  list and backup. The options page is gone and nothing opens in a new tab.
- The install no longer opens a welcome tab; it shows a badge on the toolbar
  icon instead, cleared the first time the popup is opened.
- The panel's gear button is gone. Its ⓘ info view says where settings are.
- Info view restyled to one consistent layout in both the popup and the
  in-player panel: developer, brand, price, ads and tracking, data collected,
  then links.

### Added
- **`data-no-dark-mode="true"`**, the King Ecosystem marker, on the UI King Fill
  injects into the page, so **King Dark** re-inverts it instead of leaving it
  white. It is inert without King Dark installed.
  - `#kf-root` — the shadow host carrying the panel, the floating button and the
    toast. On the host, not inside the shadow root.
  - `#kf-dim` — the focus-dim overlay. Inverted it would turn white and wash the
    page out.
- `web_accessible_resources` for the About, Privacy and Terms pages, so the links
  in the in-player info view actually open. They were blocked before.
- A test suite covering Auto Fill across eight real player geometries — 21:9
  fullscreen, theater, 4:3 and vertical video in a 16:9 player, 32:9, 2.39 film,
  and an element box wider than its picture — each asserting that no black bars
  remain and that the reported result matches reality.

### Deliberately not done
- **`.kf-yt-button` and `#kf-glow` are not marked for King Dark.** Both sit
  *inside the player box*, which King Dark already leaves alone. They have to
  match their surroundings — the button its neighbouring controls, the glow the
  video it surrounds — so marking them would re-invert them independently and
  make them wrong.
- **A JSON formatter tab.** It needs no internet — `JSON.parse` is built into the
  browser — but a JSON tool inside a video extension breaks the Chrome Web Store
  single-purpose policy and is a likely rejection. It belongs in King Dev Kit.

### Known limits
- Protected (DRM) streams — Netflix, Prime Video, JioHotstar, Disney+, Max — do
  not allow any extension to read their pixels. Frame scanning, sharpness, glow
  and saving a frame are unavailable there; everything else works.
- Frame interpolation and HDR boost are deliberately not included; neither can be
  done honestly in a browser extension.
