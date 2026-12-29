# King Dark

**Store name:** King Dark - Dark Mode for Site

Pitch-black (AMOLED) dark mode for every website. Part of the King Ecosystem.

**Built by Yashwanth Ram Somireddy under the TeamExyKings brand.**

Free. No ads, no login, no telemetry, no remote code. Everything it knows lives
in `storage.local` on your own device, never leaves it, and never expires.

- **Version:** 1.1.2
- **Chrome package:** Chrome on desktop (Chrome for Android has no extension support)
- **Firefox package:** Firefox desktop, Firefox for Android, and King Browser
- **Repo:** private
- **Contact:** Yashwanthramsomireddy@gmail.com

---

## The two packages

King Dark ships as two full standalone folders built from the same code:

| | |
|---|---|
| `King-Dark-Chrome` | load unpacked in Chrome, or upload to the Chrome Web Store |
| `King-Dark-Firefox` | load in Firefox, or upload to Firefox Add-ons |

**Exactly two files differ between them. Everything else is byte-identical.**

### 1. `manifest.json` — the real difference

| | Chrome | Firefox |
|---|---|---|
| Background | `service_worker` | `scripts` (event page) |
| Add-on id | — | `browser_specific_settings.gecko.id` = `king-dark@teamexykings.in` |
| Minimum version | `minimum_chrome_version: 116` | `strict_min_version` 140 desktop, `gecko_android` 142 |
| Data collection | — | `data_collection_permissions.required: ["none"]` |
| Native shortcut | `commands` → `Alt+Shift+K` | **absent** — the `commands` API is unsupported on Firefox for Android, and one package serves desktop and Android |

### 2. `lib/build.js` — the only JavaScript that differs

Four strings the About panel shows: build target, store name, which platforms
the package serves, and whether the browser has a shortcut settings page to
link to.

Both copies live in this working folder as `lib/build.js` (Chrome) and
`lib/build.firefox.js` (Firefox). The Firefox package ships `build.firefox.js`
**renamed to `build.js`**, so the import path is the same in both.

The user's own keyboard shortcut is **not** in either: it is a setting handled
by the content engine, which is why it works identically in both builds.

---

## What it does

### Dark by default

Turn it on once — the **Turn on everywhere** button in the pop-up — and every
site you open is pitch black, including ones you have never visited. There is
no per-site setup. One tap on the switch excludes a site, permanently.

| | |
|---|---|
| **Two shades** | Pitch Black (`#000`, the default) and Dark Grey |
| **Blacklist mode** (default) | Everything is dark; the list holds what to leave alone |
| **Whitelist mode** | Nothing is dark except what is in the list |
| **Per site** | Automatic / Always dark / Excluded — saved permanently |
| **When** | All the time, only while the system theme is dark, or only between two times of day |
| **Tuning** | Brightness, contrast and sepia sliders, applied live |
| **No white flash** | Pages paint dark on their very first frame |
| **Video untouched** | The whole player box, not just the `<video>` tag |
| **Other extensions untouched** | Their injected panels keep their own colours |
| **Skips dark sites** | A site that already ships a dark theme is left alone |
| **Keyboard** | Any combination you choose; `Alt+Shift+K` by default |
| **Backup** | Export and import the whole configuration as JSON |

### Everything is in the pop-up

There is no options tab. The pop-up header carries a **gear** icon and an
**info** icon:

- **Home** — the switch for this site, Automatic/Always/Excluded, shade, the
  three sliders, and the blacklist/whitelist chip.
- **Settings** (gear) — master on/off, when to darken, the keyboard shortcut
  recorder, the four "leave alone" switches, the full site list, and
  export / import / reset.
- **About** (info) — version, **developer: Yashwanth Ram Somireddy**, **brand:
  TeamExyKings**, platforms, the shortcut, the privacy promises, links and
  credits.

---

## How the engine works

King Dark does not write a hand-made theme per site. It inverts the page and
then hands back the parts that must not be inverted:

1. `html` gets `filter: invert(1) hue-rotate(180deg)`. White becomes `#000`,
   black text becomes white, and the hue rotation keeps blues blue instead of
   turning them orange.
2. `img`, `video`, `canvas`, `picture`, `embed`, `object` and elements carrying
   a photographic `background-image` get the same filter again, which cancels
   the first one out on them.
3. Brightness / contrast / sepia are appended to the root filter. Because the
   media filter cancels only the invert and hue parts, those three land exactly
   once on media too, so photos track the rest of the page.
4. Dark Grey mode adds `contrast(0.88)` after the invert, which lifts pure black
   to roughly `#0f0f0f` and softens the whites. Media gets the reciprocal.

### Keeping a whole box out of it

An ancestor's filter cannot be cancelled on a descendant — but re-inverting a
box cancels it across everything inside. That is what `data-kd-keep="1"` does,
and it is how both of these work:

- **Video players.** `engine.js` finds the player box, not just the `<video>`
  tag: per-site selectors for thirteen video sites, and for everything else a
  walk up from each `<video>` to the nearest ancestor still within 1.6× its
  area, at most four levels. Controls, captions, thumbnails and end screens
  inside that box then look exactly as the site drew them.
- **Other extensions' panels.** Matched three ways: the `data-no-dark-mode`
  marker, King Ecosystem naming (`king-*` ids, classes and custom elements),
  and `position: fixed/absolute` with `z-index >= 2147480000`, which is the
  overlay pattern nearly every extension uses.

Nothing inside a kept box is corrected a second time — that rule has higher
specificity than the media rule, so a video inside a kept player is left alone
rather than inverted again.

**For your own extensions:** mark the root of any injected panel with
`data-no-dark-mode="true"` and King Dark will always skip it, no heuristics
involved.

### Why it paints with no white flash, and why it survives a restart

Reading settings from storage is asynchronous, so a naive filter-based dark
mode flashes white before the filter lands.

King Dark sidesteps that. The background worker registers a *static* stylesheet
with `scripting.registerContentScripts` at `document_start`, with
`persistAcrossSessions: true`. No JavaScript and no storage read stands between
the browser and the dark paint. `engine.js` runs immediately after and swaps the
static filter for the tuned one.

Registrations are re-synced on install, on **browser startup**, on any change to
the settings or the site list, on any host-permission change, and every time the
pop-up opens. Excluded sites are `excludeMatches`, so on those the scripts are
never injected at all — no flicker, not even briefly.

### Frames

A filter on the top frame's root already covers everything a nested frame
renders, so nested frames **never** get a root filter of their own — they would
be inverted twice. They only re-invert their own media. That is why
`dark-root.css` is registered with `allFrames: false` and `dark-media.css` with
`allFrames: true`.

---

## Permissions, and why each one is needed

| Permission | Why |
|---|---|
| `activeTab` | Darken the page in the current tab from the toolbar button without standing access to it. |
| `scripting` | Register the dark stylesheet and the engine at `document_start`. This is what makes the zero-flash first paint and the survives-a-restart behaviour possible. |
| `storage` | Keep your settings and site list on your device. |
| `optional_host_permissions` (`http://*/*`, `https://*/*`) | **Optional and never requested at install.** Requested once from the "Turn on everywhere" button, because darkening every site is what the extension is for. Declining still works — sites can be added one at a time instead. |

There is no blanket `<all_urls>` in the required permissions. A fresh install
can reach nothing until you ask it to.

---

## Install for development

**Chrome:** `chrome://extensions` → Developer mode on → *Load unpacked* → pick
the `King-Dark-Chrome` folder.

**Firefox:** `about:debugging#/runtime/this-firefox` → *Load Temporary Add-on* →
pick `manifest.json` inside the `King-Dark-Firefox` folder. For a persistent
install, zip the folder and sign it through AMO.

**Firefox for Android / King Browser:** extensions install only from AMO, so the
listing has to be live (or a self-hosted signed `.xpi`). In King Browser, use the
Extensions button to reach Firefox Add-ons.

No build step. No dependencies. Nothing to compile.

---

## Project layout

```
manifest.json              The browser's manifest (differs per package)
background.js              Registrations, on-demand injection, badge, migration
engine/
  dark-root.css            Static zero-flash root filter (top frame only)
  dark-media.css           Static media re-invert + keep rules (all frames)
  engine.js                The engine: decides, tunes, tags, watches the DOM
lib/
  api.js                   browser ?? chrome, plus feature detection
  build.js                 Build-specific strings (differs per package)
  defaults.js              Settings shape, defaults, validation, 1.0.0 migration
  settings.js              storage.local wrappers, the shouldDarken rule, URL helpers
  filters.js               Filter string builders
  sitefixes.js             Per-site player selectors and fixes
popup/                     The entire UI: Home, Settings, About
icons/                     16 / 32 / 48 / 128
index.html                 Product page
privacy-policy.html        Privacy policy (also opened from About)
terms-of-service.html      Terms (also opened from About)
CHANGELOG.md
RELEASE_NOTES_1.1.2.md
README.md
LICENSE                    All rights reserved - proprietary, closed source
docs/
  store_description.txt    One set of store copy, used as-is on both stores
  TEST_STEPS.md            Manual test pass for Chrome, Firefox and Android
  app_icons/               16 / 48 / 128 / 512 plus AMO listing icons 32 and 64
  store_promo_assets/      Promo tile, marquee, social banner and poster
```

### Three copies on purpose

Content scripts cannot be ES modules, so `engine/engine.js` imports nothing and
carries its own copy of:

- the filter maths (`lib/filters.js`),
- the site fix list (`lib/sitefixes.js`),
- the `shouldDarken` rule (`lib/settings.js`).

**Change both copies.** Each is marked with a comment saying so.

---

## Per-site fixes

`lib/sitefixes.js` holds the exceptions. An entry can carry:

- `player` — selectors for the video player box, handed back untouched
- `skipMedia` — selectors that must not be re-inverted (logos, map tiles)
- `css` — extra CSS appended after the engine's own rules

Matching walks up the domain, so an entry for `example.com` covers
`www.example.com` and `app.example.com`.

Tuned video sites: YouTube, YouTube-nocookie, Vimeo, Twitch, Dailymotion,
Netflix, Prime Video, Hotstar, JioCinema, SonyLIV, Zee5, Hulu, Disney+ and
Spotify. Every other site falls back to the generic player-box walk.

---

## Android and King Browser

The Firefox package is Android-compatible (`gecko_android`, minimum 142), so one
AMO listing serves Firefox desktop, Firefox for Android and **King Browser**.
King Dark is **not** bundled inside King Browser — users install it from the
Firefox Add-ons listing through King Browser's Extensions button, so store
updates reach it. (Bundling repeats the BTM mistake: the same extension id in two
places conflicts, and a bundled copy never updates.)

King Browser has its own **Dark pages** and **True dark** switches. Running those
and King Dark together darkens the page twice. King Browser turns its own two
switches off when King Dark is installed and shows a pop-up saying so; a user who
wants all three can turn them back on.

Written for Android throughout:

- Pop-up is `min(100vw, 380px)` wide with 44px minimum touch targets and a
  scrolling body; Settings and About are panels in the same pop-up, so there is
  no options tab to open on a phone.
- Nothing depends on hover or right-click.
- The keyboard shortcut is handled by the content script, not the `commands`
  API, so it works on Android with a keyboard attached — and the Firefox
  manifest declares no `commands` at all.
- `commands`, `notifications` and badge text are all feature-detected.
- No `chrome_url_overrides`.
- No state is kept in the background worker — everything is read back from
  storage, because Chrome tears the worker down and Android is stricter still.

**Reduced on Android:** no toolbar badge on Firefox for Android.

---

## Known limitations

These are inherent to filter-based dark mode, not bugs:

- **Fixed backgrounds.** A filter on the root element makes `html` a containing
  block, so a handful of sites lose a `position: fixed` backdrop. The trade-off
  buys dark mode on every site without a hand-written theme for each one.
- **Browser-internal pages.** `chrome://`, `about:`, the new tab page and the
  add-on stores are off limits to every extension. The pop-up says so instead of
  failing quietly.
- **Closed shadow roots.** CSS cannot reach into a closed shadow root and
  neither can King Dark. Open roots are handled.
- **Canvas-rendered apps** (maps, some editors, PDF viewers) draw their own
  pixels. Use the fix list or exclude the site.
- **Grey mode and photos.** Dark Grey's contrast shift cannot be cancelled
  exactly on media, so photos are a touch flatter than in Pitch Black. Pitch
  Black is exact.
- **The max-z-index rule** that protects other extensions' panels can also catch
  a site's own full-screen modal, which would then keep its light colours. The
  switch in Settings turns that rule off.

---

## Privacy

No analytics, no network requests, no remote code, no accounts. `storage.local`
holds your settings and your site list; nothing else is recorded and nothing is
transmitted. See `privacy-policy.html`.

---

© TeamExyKings. All rights reserved. Private repository.
