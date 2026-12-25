# King Fill — Video Zoom & Fit

**Fill any screen. No black bars.**
A Chrome, Edge and Firefox extension by **TeamExyKings** that zooms, stretches and crops any video until it
fills your display — ultrawide, 16:10 laptop or ordinary 16:9 monitor — with picture tuning, screen glow and
subtitle lift on top.

Built and maintained by **Yashwanth Ram Somireddy** under the TeamExyKings brand.

**Everything is free.** No ads, no accounts, no subscriptions, no tracking, nothing locked behind a paywall.

- Version: **1.2.7**
- Manifest: **V3**
- Minimum versions: **Chrome / Edge 111**, **Firefox 140** desktop, **Firefox 142** Android
- Dependencies: **none** (no frameworks, no remote code, no network calls)

---

## Features

### Fill
| Feature | What it does |
|---|---|
| **Auto Fill** | One click removes black bars. On unprotected video it scans the frame itself; elsewhere it fits the picture to the player box. |
| **Fill slider** | Fine zoom from ×0.5 to ×3 (the upper limit is adjustable up to ×5). |
| **Stretch** | Widens the picture towards the edges of the player without cropping the top and bottom. |
| **Crop to aspect** | Twenty ratios, grouped. Display: 9:16, 1:1, 5:4, 4:3, 3:2, 16:10, 5:3, 16:9, 18:9, 21:9, 24:10, 32:9, 32:10. Film: 1.66, 1.85, 2.00, 2.20, 2.35, 2.39, 2.76. Plus **Fit my screen**, which reads your real display ratio. |
| **Pan X / Y** | Choose which part stays on screen once you are zoomed in. |
| **Flip / Rotate** | Mirror a workout or dance video; rotate a clip filmed sideways. |

### Picture
Brightness, Contrast, Colour, Warmth and Sharpness, plus one-click **Cinema / Sports / Gaming / Music** presets.

### Glow
The video's own light spilled into the space around the player, with Spread, Intensity, Blur, Rate and a **Pulse**
that reacts to the picture. Sampling happens locally at 48×27 pixels; nothing leaves the device.

### Extras — the things nobody else does
| Feature | What it does |
|---|---|
| **Subtitle lift** | Zooming pushes subtitles off the bottom of the screen. Lift brings them back **without moving the picture**. |
| **Hold to compare** | Hold `Alt`+`Z` to peek at the untouched original, release to return. |
| **Focus dim** | Dims the page around the player so the room goes dark and the picture does not. |
| **Save a frame** | Writes the current frame as a PNG, cropped and colour-corrected the way you are watching it. |

### Everywhere else
- **Remembers** your settings per site or per video, and recalculates the zoom for the window size you are in now
  rather than replaying a stale number.
- **Keyboard shortcuts** for everything, all remappable.
- **Settings and Info live in the toolbar popup**, behind the gear and ⓘ icons. There is no options page and
  nothing opens in a new tab.
- **Export / import** your whole configuration as JSON.
- **Chrome sync** support (optional, your own Google account — we never see it).

---

## Honest limits — please read

Netflix, Prime Video, JioHotstar, Disney+ and Max play through **protected (DRM)** video. The browser does not let
*any* extension read those pixels. That is a platform rule, not something code can work around.

| Feature | Protected streams | YouTube, Vimeo, Twitch, video files |
|---|---|---|
| Zoom, stretch, pan, crop presets | ✅ | ✅ |
| Brightness, contrast, colour, warmth | ✅ | ✅ |
| Flip, rotate, subtitle lift, focus dim | ✅ | ✅ |
| Auto Fill — player letterboxing | ✅ | ✅ |
| Auto Fill — scanning built-in bars | ❌ | ✅ |
| Sharpness, Glow, Save a frame | ❌ | ✅ |

On a protected stream the **crop ratios** clear built-in black bars in one click — 2.39 for a cinema film, 2.00
for most modern streaming releases, or 21:9 to match an ultrawide display. The panel detects this automatically,
greys out what cannot work and says why.

Deliberately **not** shipped, because neither can be done honestly in a browser extension:
- **Frame interpolation / motion smoothing** — real-time 24→60 fps needs every frame decoded, analysed and
  re-rendered. Impossible on protected video and far too heavy elsewhere.
- **HDR boost** — needs extended-range output that is inconsistent across Chrome versions and does nothing at all
  on an SDR monitor.

---

## Install (development)

**Chrome / Edge**
1. Open `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. **Load unpacked** → select this folder
4. Open any video and click the King Fill icon in the player

**Firefox**
1. Open `about:debugging` → **This Firefox**
2. **Load Temporary Add-on** → pick `manifest.json` in this folder
3. Approve the site list when Firefox asks
4. Open any video and click the King Fill icon in the player

A temporary add-on is removed when Firefox closes. For a permanent install, sign the package on
[addons.mozilla.org](https://addons.mozilla.org/developers/).

## Using it

| Action | How |
|---|---|
| Auto Fill | Click the King Fill icon in the player, or `Alt`+`F` |
| Fine-tune the zoom | Scroll on the player icon, or `Alt`+`↑` / `Alt`+`↓` (hold `Shift` for bigger steps) |
| Open the panel | Right-click the player icon, or `Alt`+`P` |
| Next / previous crop | `Alt`+`→` / `Alt`+`←`, or `Alt`+`C` |
| Reset everything | `Alt`+`Shift`+`F` |
| Compare with the original | Hold `Alt`+`Z` |
| Save a frame | `Alt`+`S` |
| Toggle glow / focus dim | `Alt`+`G` / `Alt`+`D` |

The four browser-level shortcuts are changed at `chrome://extensions/shortcuts` (Chrome / Edge) or from the gear
menu on `about:addons` → **Manage Extension Shortcuts** (Firefox); the rest are remapped in the popup's Settings
view.

### Other websites
King Fill ships enabled on the major video sites only. On anything else, click the King Fill icon in the **toolbar**
and choose **Enable on this site** — access is granted for that one site, and removable from the popup's Settings
view.
This is why installing King Fill does **not** show the "read and change all your data on all websites" warning.

---

## Permissions

| Permission | Why |
|---|---|
| `storage` | Saves your settings in your browser. |
| `scripting` | Starts the extension on a site you explicitly enabled. |
| `activeTab` | Lets the toolbar menu read the address of the tab you are looking at, so **Enable on this site** knows which single site to request. Applies only while that menu is open. |
| Listed video hosts | Finds the video player and adjusts it. |
| `optional_host_permissions` | Requested one site at a time, only when you press **Enable on this site**. |
| `web_accessible_resources` | Lets the in-player info view open the About, Privacy and Terms pages. |

No analytics, no telemetry, no remote code, no network requests of any kind.

---

## Project layout

```
manifest.json
src/
  shared/      defaults.js (settings, presets, crop ratios, site adapters)
               storage.js  (settings, per-site and per-video memory, backup)
  content/     engine.js   (video detection, geometry, picture, auto-fill, subtitles, snapshot)
               glow.js     (low-resolution sampling and the glow layer)
               ui.js       (Shadow DOM panel, player button, toasts)
               main.js     (boot, observers, shortcuts, persistence, messaging)
               kingfill.css
  popup/       popup.html / .css / .js  (main actions, Settings and Info — no options page)
  background/  service-worker.js
icons/         16 / 32 / 48 / 128
docs/
  store_description.txt      listing copy, permission justifications, URLs
  manifest-differences.md    Chrome vs Firefox manifest table
  app_icons/                 icon16/48/128/512, amo_listing_icon_32x32 / 64x64
  store_promo_assets/        PromoTile_440x280, Marquee_1400x560,
                             SocialKit_Banner_1200x630, SocialKit_Poster_1080x1080
  tests/                     headless DOM harness (development only — see below)
index.html              landing / about page
privacy-policy.html
terms-of-service.html
manifest.chrome.json    not shipped inside the zips
manifest.firefox.json   not shipped inside the zips
CHANGELOG.md
RELEASE_NOTES_1.2.7.md
LICENSE
```

### Design notes
- The panel is rendered in a **Shadow DOM** so no site stylesheet can break it, and it is mounted **inside the
  player container** so it survives fullscreen.
- The video is moved with `transform` and coloured with `filter` — both GPU-composited, so the cost is effectively
  zero. Sharpness uses an SVG convolution filter, which does take the slow path; it is therefore gated behind the
  same pixel-access check as glow.
- One capability probe (`probePixelAccess`) drives every feature that needs pixels, so a protected stream degrades
  predictably instead of failing feature by feature.
- Clipping is done by setting `overflow:hidden` on the player container, and the original value is restored on
  teardown — disabling or uninstalling leaves no styles behind.
- Chrome re-serialises `style.transform` (and drops a zero second argument to `translate`), so never compare it
  as a raw string.
- The panel stops click propagation so the host page never sees it. Any delegated handler must therefore live on
  `.panel`, not on the shadow root — a delegate above that listener never fires.
- `insertBefore` needs a **direct child** as its reference node; `querySelector` returns any descendant. Insert
  relative to `ref.parentElement`.
- Auto Fill is **closed-loop**: it applies a zoom, measures the picture the browser is painting
  (`renderedContent()`), and corrects. Never trust the geometry model alone — sites lay players out in ways no
  single formula predicts. The loop bails out if a correction does not change the measurement, so a stale or
  stubbed `getBoundingClientRect` cannot drive the zoom to the ceiling.
- The *Maximum zoom* setting is the Fill **slider's** upper end, not a physics limit. `apply()` clamps to a
  separate hard ceiling so Auto Fill is never silently capped.
- An extension page linked from a content script must be in `web_accessible_resources` or the browser refuses to
  open it.

### Tests
`docs/tests/` contains a headless DOM harness: geometry maths, picture filters, protected-video behaviour,
memory, panel mounting, teardown, and — added in 1.1.0 — a suite that dispatches **real DOM clicks** on every
button, chip, toggle and slider. That last suite exists because 1.0.0 shipped with every action button dead;
calling handlers directly had passed, clicking them would not have.

```
npm install jsdom
node docs/tests/smoke.js    # engine geometry, filters, panel, storage, teardown
node docs/tests/flow.js     # boot, protected sites, memory, commands, messaging
node docs/tests/clicks.js   # real clicks on every control, YouTube button edge cases
node docs/tests/fill.js     # Auto Fill across eight real player geometries
```

These are development files only and are **not** part of the extension. Remove the `docs/tests/` folder before
uploading to the Chrome Web Store.

---

## Chrome and Firefox

Both builds ship **identical code**; only `manifest.json` differs. The two source manifests live in the project
root as `manifest.chrome.json` and `manifest.firefox.json`, and the build copies the right one into place. See
`docs/manifest-differences.md` for the table.

Note that Firefox MV3 treats declared host permissions as user-granted: Firefox prompts at install, and the
content script does not run on the listed video sites until the user accepts.

---

## Credits

Built with plain HTML, CSS and JavaScript on the Manifest V3 extension platform. No third-party libraries,
frameworks or assets are used. The icon, panel, web pages and all code are original work by TeamExyKings.

Developer: **Yashwanth Ram Somireddy** · Brand: **TeamExyKings**

© 2026 TeamExyKings. All rights reserved. See `LICENSE`.
Contact: Yashwanthramsomireddy@gmail.com · https://teamexykings.in
