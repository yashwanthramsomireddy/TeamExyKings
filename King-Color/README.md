# King Color — Eyedropper & Palettes

A web eyedropper browser extension by **TeamExyKings**, built by **Yashwanth Ram Somireddy**.
Pick any pixel on any page with a magnifier loupe, read it as HEX / RGB / HSL with its nearest
colour name, keep a history of the last 100 picks, group them into palettes, export them, and
check WCAG contrast between any two colours.

Free. No ads, no login, no telemetry, no remote code. Nothing ever leaves the browser.

- **Version:** 1.0.4
- **Targets:** Chrome desktop, Firefox desktop
- **Not Android in v1** — see [Platform support](#platform-support)
- **Repo:** private
- **Licence:** proprietary, All Rights Reserved — see `LICENSE`
- **Site:** https://teamexykings.in/King-Color/

---

## The two packages

This project ships as **two full standalone zips** built from the same code:

| Package | Contents |
| --- | --- |
| `King-Color-Chrome-v1.0.4.zip` | Complete project with the **Chrome** `manifest.json` |
| `King-Color-Firefox-v1.0.4.zip` | Complete project with the **Firefox** `manifest.json` |

### Exactly one file differs: `manifest.json`

Every other file in the two zips is byte-for-byte identical. The differences are:

| | Chrome | Firefox |
| --- | --- | --- |
| Add-on ID | — | `browser_specific_settings.gecko.id` = `kingcolor@teamexykings.in` |
| Minimum version | `minimum_chrome_version: "114"` | `strict_min_version: "140.0"` |
| Data collection | — | `data_collection_permissions.required: ["none"]` |
| Background | `"service_worker": "background.js"` | `"scripts": ["background.js"]` **and** `"service_worker"` |

Everything else — name, version, description, icons, action, the four permissions and the
`commands` block — is the same in both.

`background.js` is deliberately a **plain classic script with no `import` statements**, which
is why one file can serve as a Chrome MV3 service worker *and* a Firefox MV3 event page.
ES modules are used only in the popup and manager pages, where `<script type="module">` is
universally supported.

### Loading unpacked for development

- **Chrome** — `chrome://extensions` → Developer mode → Load unpacked → pick the unzipped
  Chrome folder.
- **Firefox** — `about:debugging#/runtime/this-firefox` → Load Temporary Add-on → pick
  `manifest.json` inside the unzipped Firefox folder.

Both zips can be uploaded to their store as they are. The extra `docs/`, `*.md` and web-page
files are ignored by the browser and harmless in review; strip them first if you prefer a
leaner upload.

---

## Features

| Area | What it does |
| --- | --- |
| Pick | Full-viewport overlay with an 8× magnifier loupe, pixel grid and centre reticle. Click to pick, `Esc` or right-click to cancel, arrow keys to nudge one pixel (`Shift` + arrow for ten), `Enter` to pick, scroll wheel to move the page. |
| Read | HEX, RGB and HSL at once, plus the nearest CSS colour name (`≈` prefix when it is not an exact match). |
| Copy | A copy icon on every HEX / RGB / HSL row. The preferred format lives in Settings and drives copy-on-pick and swatch taps. |
| Recent | The 10 most recent picks, in a 5 × 2 grid under the last pick. |
| History | Every stored pick — up to 100, newest first. Re-picking an existing colour moves it to the top instead of duplicating it. Select, delete, copy all. |
| Palettes | Named palettes. Add from history in bulk, add a hex by hand, remove, rename, delete. |
| Export | CSS custom properties, JSON, or a PNG swatch sheet. |
| Import | Paste any text — one hex per line, a comma list or a whole CSS file — and every `#rrggbb` / `#rgb` found becomes a palette. |
| Contrast | WCAG 2.2 ratio between two colours with AA/AAA verdicts for normal text, large text and UI components, plus a live preview. |
| Settings | Preferred format, copy on pick, loupe zoom, pixel grid, keyboard shortcut, erase all data. |
| About | Developer, brand, version, contact, permissions and links. |

### Where the UI lives

**Everything is in the popup. Nothing opens a browser tab.** The popup is a six-view shell:

| View | Reached from |
| --- | --- |
| `main` | the default — pick button, last pick, Recent 10 |
| `history` | the History button at the bottom of main, or "See all" |
| `palettes` | the Palettes button at the bottom of main |
| `contrast` | the Contrast button at the bottom of main |
| `settings` | the gear icon in the header |
| `about` | the ⓘ icon in the header |

A back arrow appears in the header on every view but `main`, and `Esc` returns as well.
There is no options page and no manager tab — `palettes.html` existed in the 1.0.0 internal
build and has been deleted.

The main view has no format selector. Each HEX / RGB / HSL row carries its own copy icon,
which is all that row needs; the preferred format is a Settings concern, since that is what
copy-on-pick and the swatch taps use.

---

## How picking works

1. You click the toolbar button (or press the shortcut). That user gesture is what grants
   `activeTab` for the current tab.
2. The background script captures the visible tab as a **PNG** with
   `tabs.captureVisibleTab`. PNG, never JPEG — JPEG would quantise the exact pixels we are
   trying to read.
3. `picker.js` is injected and builds the overlay inside a **closed shadow root**, so no
   page CSS can reach it and it cannot restyle the page.
4. The loupe samples the captured bitmap, not the live DOM, so the overlay itself can never
   tint the reading. The capture is taken *before* the overlay exists.
5. Scroll position and device pixel ratio are handled together: the sampling scale is
   `screenshot.naturalWidth / window.innerWidth`, which stays correct under any DPR and any
   browser page zoom. Scrolling with the wheel moves the page and triggers a debounced
   (420 ms) re-capture with the overlay hidden for the shot.
6. On click the colour is written to `storage.local` and, if copy-on-pick is on, copied.

Firefox has no `EyeDropper` API, so the same screenshot method is used on both browsers.
One code path, identical results.

---

## Platform support

| Target | Status |
| --- | --- |
| Chrome desktop | Supported |
| Firefox desktop | Supported |
| Firefox for Android (and King Browser via GeckoView) | **Not supported in v1** |

`tabs.captureVisibleTab` is not dependable on Firefox for Android, and without a reliable
screenshot there is no eyedropper. The Firefox Add-ons listing for v1.0.4 must therefore
**not** be marked Android-compatible. Everything else in the extension — popup, settings,
about, history, palettes, contrast — is already built to the Android rules, so when capture
becomes reliable only the picker needs revisiting.

Android-readiness already in place:

- Popup is `min(100vw, 360px)` wide, every target is at least 44 px, nothing depends on
  hover, right-click or keyboard shortcuts.
- The full-tab manager is responsive down to ~320 px.
- Every non-universal API is feature detected (`commands`, `commands.getAll`,
  `storage.onChanged`, `canvas.toBlob`, `attachShadow`).
- No `chrome_url_overrides`, no background state — everything lives in `storage.local`.

**Deviation from the house Android rules, on purpose:** v1 does declare `commands`
(`Alt+Shift+C`). The rule exists because `commands` is unsupported on Android, and since this
extension is desktop-only and not listed as Android-compatible, the shortcut is worth having.
The background script feature-detects `api.commands` before touching it, so if the manifest
key is ever dropped for an Android build nothing breaks.

---

## Permissions

Four, all minimal, all justified:

| Permission | Why |
| --- | --- |
| `activeTab` | Read the pixels of the tab you are on, and only after you start a pick. There is no standing host access to any site, and no `host_permissions` at all. |
| `scripting` | Inject `picker.js` to draw the magnifier overlay for the duration of a pick. This is an API permission, not a host permission — it grants nothing on its own and only works on the tab `activeTab` has unlocked. |
| `storage` | Keep history, palettes and settings on the device. `storage.local` only — never `storage.sync`, so nothing is uploaded to a browser account. |
| `clipboardWrite` | Copy the colour you picked. |

Not requested: `<all_urls>`, `host_permissions`, `tabs`, `downloads`, `contextMenus`,
`notifications`, `idle`, `offscreen`, `webRequest`.

Exports download through a same-document `<a download>` click, which is why no `downloads`
permission is needed.

---

## Which tabs can be picked from

**King Color blocks nothing of its own.** There is no allow-list and no URL check anywhere
in the extension: `startPick` attempts `scripting.executeScript` on whatever tab is active
and lets the browser answer. Earlier builds pre-screened the URL and refused before trying,
which wrongly ruled out tabs that would in fact have worked — that code is gone.

What remains is enforced by the browser itself and cannot be worked around by any
extension, signed or not:

| Tab | Why |
| --- | --- |
| `chrome://`, `edge://`, `about:`, `moz-extension://` | Browser-internal pages. Script injection is refused at the engine level. |
| Chrome Web Store, Edge Add-ons, addons.mozilla.org | Hard-blocked by browser policy so an extension cannot tamper with its own listing. |
| The built-in PDF viewer | Itself a browser-internal page. |
| `view-source:` | Browser-internal. |

`file://` pages **do** work — they are not browser-internal, they just need the user to
switch on *Allow access to file URLs* for King Color (Chrome: `chrome://extensions` →
Details; Firefox: `about:addons` → Permissions). When a `file://` pick is refused, the popup
says exactly that rather than calling the page off limits, because the user can fix it.

---

## Project layout

```
manifest.json              MV3 manifest — the one file that differs per browser
background.js              Capture + inject. Classic script so one file serves both.
picker.js                  Injected overlay. Self-contained, no imports, closed shadow root.
popup.html / .css / .js    The entire UI: pick, history, palettes, contrast, settings, about
lib/color.js               Conversions, formatting, WCAG maths, hex-list parsing
lib/names.js               Nearest CSS colour name (redmean distance)
lib/store.js               storage.local wrapper
lib/clipboard.js           Copy + download helpers
icons/                     16 / 32 / 48 / 128 PNG — shipped with the extension
index.html                 Product page for teamexykings.in/King-Color/
privacy-policy.html        Privacy policy (also linked from the popup's About view)
terms-of-service.html      Terms of service (also linked from About)
LICENSE                    Proprietary — All Rights Reserved
CHANGELOG.md               Current release only
RELEASE_NOTES_1.0.4.md     Release notes + submission checklist
docs/store_description.txt One set of listing copy used as-is in both stores, plus the
                           Chrome review-form answers
docs/TEST_STEPS.md         Manual test pass
docs/app_icons/            amo_listing_icon_32x32, amo_listing_icon_64x64, icon16/48/128/512
docs/store_promo_assets/   Marquee_1400x560, PromoTile_440x280,
                           SocialKit_Banner_1200x630, SocialKit_Poster_1080x1080
```

`privacy-policy.html` and `terms-of-service.html` sit at the project root on purpose: they are
both published to the website *and* shipped inside the extension, so the About view can open
them offline.

---

## Theming note

`:root { color-scheme: dark }` plus explicit `::-webkit-scrollbar` track, thumb and corner
colours keep every scrollbar black — in the popup and on the three web pages. Without
`color-scheme`, Chromium paints a light scrollbar gutter over a dark page.

---

## Data and privacy

Everything is in `storage.local` under four keys:

| Key | Contents |
| --- | --- |
| `kc_history` | `[{ hex, ts }]`, newest first, capped at 100 |
| `kc_palettes` | `[{ id, name, colors[], ts }]` |
| `kc_settings` | `{ format, zoom, grid, copyOnPick }` |
| `kc_contrast` | `{ a, b }` — the two contrast slots |

**The page URL is never stored.** A pick records the colour and the time, nothing about where
it came from. There is no network code anywhere in the extension — no `fetch`, no
`XMLHttpRequest`, no analytics, no remote scripts, no CDN. Settings → **Erase all data**
clears the lot.

---

## Testing

See `docs/TEST_STEPS.md` for the full pass across Chrome, Firefox desktop, and the
Android / King Browser check that confirms the listing is correctly marked desktop-only.
