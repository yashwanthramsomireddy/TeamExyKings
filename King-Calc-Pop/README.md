# King Calc Pop

**Calculator and unit converter, in your browser toolbar.** Part of the King
Ecosystem by **TeamExyKings**.

Free. No ads, no login, no accounts, no telemetry, no analytics, no remote
code. Works fully offline — the extension never makes a network request.

- Brand: TeamExyKings — <https://teamexykings.in>
- Built by: Yashwanth Ram Somireddy
- Contact: Yashwanthramsomireddy@gmail.com
- Version: **1.2.1**
- Source: private repository. This project is **not** open source.

---

## Chrome and Firefox are two separate projects

King Calc Pop ships as two complete, standalone project folders built from the
same code. **Exactly one file differs between them: `manifest.json`.** Every
other file is byte-identical.

| | Chrome build | Firefox build |
| --- | --- | --- |
| `minimum_chrome_version` | `96` | — |
| `browser_specific_settings.gecko.id` | — | `kingcalcpop@teamexykings.in` |
| `…gecko.strict_min_version` | — | `140.0` |
| `…gecko.data_collection_permissions` | — | `{ "required": ["none"] }` |
| `…gecko_android.strict_min_version` | — | `142.0` |

The Firefox data-collection declaration is mandatory for new submissions to
addons.mozilla.org from 3 November 2025; `none` is how an extension states
that it collects nothing.

No source file differs. The About panel works out which build is installed at
runtime by checking whether the manifest has `browser_specific_settings`, so
`src/` stays identical and the two folders cannot drift apart.

---

## What it does

### Calculator

- Standard and scientific modes (scientific is a toggle, remembered between sessions)
- Safe expression parser — no `eval`, no `new Function`, no dynamic code anywhere
- Live result preview as you type, before you press `=`
- History of the last **50** calculations; tap one to reuse it, or copy it
- Memory keys: `MC` `MR` `M+` `M−` `MS`, with an `M` badge on the display
- Keyboard input on desktop **and** an on-screen keypad everywhere
- Degrees / radians toggle for trigonometry
- Indian number grouping (lakh / crore) with an international and a plain option
- Decimal places: auto, or fixed at 0–10
- Copy the result with one tap

#### Half-typed expressions

A trailing operator or an unclosed bracket is not an error, it is an
expression you have not finished. The display shows the running value of the
completed part, dimmed:

| You have typed | Display shows |
| --- | --- |
| `8×` | `8` (dimmed) |
| `(2+3` | `5` (dimmed) |
| `200+10%−` | `220` (dimmed) |
| `8×7` | `56` (normal) |

Pressing `=` on a half-typed expression commits that value and records the
tidied form — `(2+3` is written to history as `(2+3)`.

Genuine mistakes still show an error in red: `5÷0` says *Cannot divide by
zero*, `abc` says *Unknown name*, `√(-4)` says *Cannot root a negative
number*. The parser tags only incompleteness as recoverable, so nothing real
gets silently swallowed.

### Unit converter

Eight categories: **length, weight, temperature, area, volume, speed, data
size, time**. Enter a value once and every unit in the category is shown at
the same time; tap any row to copy that value.

The ‹ and › arrows either side of the category strip step to the previous or
next category and scroll it into view — a mouse has no easy way to scroll a
strip sideways. They disable at each end. Swiping the strip still works.

The value box also accepts a small expression, so `12*3` in the converter
works the same as it does in the calculator.

India-specific units are built in:

| Unit | Category | Exact value |
| --- | --- | --- |
| Tola | Weight (gold) | 11.664 g |
| Sovereign (pavan) | Weight (gold) | 8 g |
| Troy ounce | Weight (gold) | 31.1034768 g |
| Masha | Weight (gold) | 0.972 g (1/12 tola) |
| Ratti | Weight (gold) | 0.1215 g (1/96 tola) |
| Cent | Land | 435.6 sq ft (1/100 acre) |
| Ground | Land | 2,400 sq ft |
| Guntha | Land | 1,089 sq ft (1/40 acre) |
| Quintal | Weight | 100 kg |
| Square yard (gaj) | Land | 9 sq ft |

> The jewellery **troy ounce** (31.1034768 g) and the kitchen **ounce**
> (28.349523125 g) are listed as separate units. Gold is always quoted in troy
> ounces, so the two must not be mixed up.

There is **no currency conversion** — that would need a live rate feed, and
this extension makes no network requests.

### Percentages

Percent is contextual, matching King Calc:

| You type | Result |
| --- | --- |
| `200 + 10%` | `220` |
| `200 − 10%` | `180` |
| `200 × 10%` | `20` |
| `200 ÷ 10%` | `2000` |
| `50%` on its own | `0.5` |

### Themes

Two monochrome themes, chosen in Settings:

| Theme | Background | Default accent |
| --- | --- | --- |
| **Pitch black** (default) | `#000000` | white |
| White | `#ffffff` | black |

The accent is the only colour. It defaults to **Mono**, which follows the
theme, so the popup is fully monochrome unless you change it. Eight accents
are available — mono, sky, cyan, emerald, lime, amber, violet, rose. The label
colour on accent-filled controls flips between black and white by WCAG
relative luminance, so every choice stays readable on both themes.

### Popup height

The shell is a fixed **590px in pixels**, just under Chrome's 600px popup cap.
Keypad rows are `minmax(44px, 1fr)`: they share whatever height is left and
never drop below the 44px touch minimum. Standard mode needs about 572px, so
every row including `=` is visible on open.

**There is no `vh` unit anywhere in the height axis, deliberately.** A browser
sizes an extension popup window *from* the document, so while the popup is
being laid out the viewport height is not yet settled; `height: 100vh` or
`max-height: 100vh` can resolve against a zero-height viewport and collapse
the popup to a sliver. A tall viewport — a phone, where the popup is a full
page, or `popup.html` opened in a tab for screenshots — is handled instead by
an `is-tall` class that `main.js` sets from `window.innerHeight` after layout
and keeps in sync on resize. If that script never ran, the popup would still
be a perfectly usable 590px.

`tests/popup.render.mjs` asserts that no height declaration in `popup.css`
contains a `vh` unit, so this cannot regress.

With scientific mode on, the three extra rows push the content past 590px and
the content area scrolls. Fitting it inside the cap would mean keys under
44px, so it scrolls instead. On Android the viewport is taller and it fits.

### Settings and About

Both live inside the popup; there is no separate options tab.

- **Settings** (⚙) — theme, accent colour, number grouping, decimal places,
  angle unit.
- **About** (ⓘ) — version and build, developer credit, the TeamExyKings brand,
  and links to the website, privacy policy, terms of service and support email.

---

## Browser support

| Target | Status | Notes |
| --- | --- | --- |
| Chrome desktop | Supported | Chrome Web Store package |
| Edge / Brave / other Chromium desktop | Supported | Same package |
| Firefox desktop | Supported | Firefox 140+ |
| Firefox for Android | Supported | Firefox 142+, same AMO listing |
| King Browser (GeckoView) | Supported | Installed from the Firefox Add-ons listing through King Browser's **Extensions** button |
| Chrome for Android | **Not possible** | Chrome on Android has no extension support at all, so the Chrome package is desktop-only |

### King Browser

King Calc Pop is **not bundled inside King Browser**. Bundling a copy caused
two problems with BTM: the bundled copy and the store copy share one extension
id and conflict, and store updates never reach the bundled copy. Users install
it from the Firefox Add-ons listing through King Browser's Extensions button,
and it updates itself from there like any other add-on.

### What is different on Android

Nothing is removed. The whole feature set runs on Firefox for Android and in
King Browser. The only differences are:

- **Input** — there is no physical keyboard, so the on-screen keypad is used.
  The keypad is identical on every platform; desktop simply also accepts
  keystrokes.
- **Haptics** — a short vibration on each key press, only where
  `navigator.vibrate` exists (Android). Silent on desktop.
- **Reaching the popup** — on Firefox for Android the toolbar button lives in
  the browser's main menu under *Extensions*, not on the toolbar itself.

No keyboard shortcut is registered on any platform: the `commands` API is
unsupported on Firefox for Android, so it is never used. `chrome_url_overrides`
is not used either, for the same reason.

---

## Permissions

| Permission | Why |
| --- | --- |
| `storage` | Saves your settings (theme, accent, grouping, decimals, angle, scientific mode), your memory value, your last 50 calculations and the in-progress expression on your own device, using `storage.local`. Nothing is sent anywhere. |

That is the complete list. No host permissions, no `tabs`, no `activeTab`, no
content scripts, no background service worker, no network access of any kind.

---

## Install for testing

### Chrome desktop

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the Chrome project folder.

### Firefox desktop

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `manifest.json` in the Firefox project folder.

A temporary add-on is removed when Firefox closes. For a persistent install,
use a signed build from the Firefox Add-ons listing.

### Firefox for Android / King Browser

Install from the Firefox Add-ons listing. For pre-release testing, use a
custom add-on collection on addons.mozilla.org and point Firefox for Android
at it under *Settings → Advanced → Custom Add-on collection*.

---

## Building the upload package

Each project folder also contains the docs, web pages and tests, which should
not be uploaded to a store. The build script copies out just the extension
files and zips them.

**Windows (PowerShell), from the project folder:**

```powershell
.\build.ps1
```

**macOS / Linux:**

```bash
./build.sh
```

The script reads `manifest.json`, works out whether this is the Chrome or the
Firefox project, and writes `dist/king-calc-pop-<target>-1.2.1.zip` containing
only `manifest.json`, `popup.html`, `popup.css`, `src/` and `icons/`.

### Regenerating icons and store art

```bash
pip install cairocffi pillow
python tools/make_icons.py
```

Writes `icons/`, `docs/app_icons/` and `docs/store_promo_assets/`. The 16px
icon is drawn pixel by pixel rather than scaled, because the vector mark
anti-aliases into grey mush at that size.

### Running the tests

```bash
# Engine: 127 checks, no dependencies
node tests/engine.test.mjs

# Popup wiring: 96 checks, needs jsdom
npm install --no-save jsdom
node tests/popup.render.mjs
```

`engine.test.mjs` covers arithmetic, operator precedence, the percent rules,
half-typed expressions, trigonometry in both angle modes, Indian grouping,
every India-specific unit constant, temperature conversion, and the error
paths.

`popup.render.mjs` boots the real popup modules against a jsdom document and
drives the UI the way a user would — tapping keys, switching tabs, opening
History and About, stepping the converter categories with the arrows, and
switching theme and accent — so wiring bugs surface without a browser. It is a smoke test, not a substitute for `TEST_STEPS.md` on real
browsers.

---

## Project layout

```
manifest.json              MV3 manifest (the only file that differs per build)
popup.html                 Popup shell
popup.css                  Pitch-black theme
src/
  main.js                  Popup entry point
  env.js                   api namespace, feature detection, build detection
  storage.js               storage.local wrapper
  settings.js              Settings, history, memory, session
  theme.js                 Themes, accent palette, CSS variable application
  links.js                 Website, policy and support URLs in one place
  calc/
    tokenizer.js           Expression -> tokens
    parser.js              Tokens -> AST (recursive descent)
    evaluate.js            AST -> number, contextual percent, live evaluation
    format.js              Indian / international grouping
  convert/
    units.js               Unit tables and constants
    convert.js             Conversion, including temperature
  ui/
    dom.js                 Element helpers, toast
    calculator.js          Calculator panel and keypad
    converter.js           Converter panel
    sheets.js              History, Settings and About sheets
icons/                     16, 32, 48, 128 (packaged)
docs/
  store_description.txt    Store copy for both stores
  app_icons/               Listing icons
  store_promo_assets/      Promo tiles and social kit
tests/engine.test.mjs      Engine tests (no dependencies)
tests/popup.render.mjs     Popup render smoke test (needs jsdom)
tools/make_icons.py        Icon and store-art generator
index.html                 Landing page
privacy-policy.html        Privacy policy
terms-of-service.html      Terms of service
build.ps1 / build.sh       Upload-package builders
```

There is **no background script**. Everything runs in the popup, and all state
is written to `storage.local` immediately, so the popup being destroyed at any
moment costs nothing.

---

## Architecture notes

- **One codebase, one gecko id.** `const api = globalThis.browser ?? globalThis.chrome`
  is the only namespace used.
- **Vanilla JS (ES modules), no framework and no bundler.** The popup loads
  `src/main.js` as a module; the browser resolves the rest.
- **No eval.** Expressions are tokenized, parsed into an AST and walked
  numerically. `alert(1)`, `constructor` and anything else that is not a
  number, a listed function or a listed constant is rejected by the parser.
- **Everything in storage.** Settings, history, memory and the in-progress
  expression are all in `storage.local`, never held only in memory.
- **Feature-detected.** `storage`, `navigator.clipboard` and `navigator.vibrate`
  are each probed before use, with a fallback or a silent skip.
- **Touch first.** Every control is at least 44px on its short side; the popup
  is `min(100vw, 360px)` wide and 590px tall on desktop; nothing depends on
  hover, right-click or a keyboard shortcut.

---

## Licence

Copyright © 2026 TeamExyKings (Yashwanth Ram Somireddy). All rights reserved.
This is proprietary software and is not open source. See `LICENSE`.
