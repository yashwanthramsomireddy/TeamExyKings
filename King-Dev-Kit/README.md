# King Dev Kit

Twelve developer tools in one browser popup — JSON, Base64, Timestamp, Regex, Diff, HTML, CSS,
Python, URL, Hash & ID, JWT and Text — built under the **TeamExyKings** brand by
**Yashwanth Ram Somireddy**.

Free · no ads · no login · no telemetry · no remote code · works fully offline.

- Version: **1.1.1**
- Firefox add-on ID: `kingdevkit@teamexykings.in`
- Website: https://teamexykings.in
- Support: Yashwanthramsomireddy@gmail.com
- Privacy policy: https://teamexykings.in/King-Dev-Kit/privacy-policy.html
- Terms of service: https://teamexykings.in/King-Dev-Kit/terms-of-service.html

> This repository is **private and proprietary**. King Dev Kit is **not open source** —
> see `LICENSE` (All Rights Reserved). On AMO, pick a custom/proprietary licence, not one of the
> open-source presets.

---

## Targets

| Target | Package | Notes |
|---|---|---|
| Chrome / Edge desktop | Chrome zip | MV3 service worker |
| Firefox desktop | Firefox zip | MV3 event page, min 140 |
| Firefox for Android | same Firefox listing | min 142, marked Android compatible |
| King Browser (GeckoView) | same Firefox listing | installed through King Browser's Extensions button |

Chrome for Android has no extension support, so the Chrome package is desktop-only.

**Extensions are not bundled inside King Browser.** Users install King Dev Kit from the Firefox
Add-ons listing through King Browser's Extensions button. Bundling a copy would collide on the same
add-on ID and would never receive store updates.

---

## The tools

### JSON
Format, minify and validate. The parser is written for this extension — not `JSON.parse` — so it
reports **line and column** for every error, keeps the original key order, preserves big-number
text instead of rounding it, and warns about duplicate keys. Collapsible tree with lazy branch
building, copy-path on any node (`$.a.b[0]["odd key"]`), optional key sorting, 2 / 4 / tab indent.

### Base64
UTF-8 safe both ways via `TextEncoder` / `TextDecoder`. URL-safe variant, optional 76-column
wrapping, `data:` prefix accepted on decode. In the full-tab page: file and image encoding by
picker or drag-and-drop, image preview, copy data URL, and "save decoded bytes as a file".

### Timestamp
Epoch seconds or milliseconds to a readable date and back, with auto unit detection. **IST
(Asia/Kolkata) is the default**, UTC is always shown alongside, and any IANA zone can be typed.
DST-correct in both directions (two-pass offset resolution, no date library). Live clock.

### Regex
JavaScript flavour with the `g i m s u` flags. Live match highlighting, capture-group table
including named groups, replace preview supporting `$&`, `$1`, `$<name>` and `$$`. Input capped at
200,000 characters and 10,000 matches; zero-length matches advance instead of looping forever.

### Diff
Line diff using our own **Myers O(ND)** implementation — no diff library. Common prefix and suffix
are trimmed first; if the two sides are too far apart to align, the middle is reported as one
replaced block rather than hanging the tab. Inline and side-by-side, ignore whitespace, ignore
case, collapse unchanged runs, line numbers, character-level highlighting, copy unified diff.

### HTML
Format and minify using **the browser's own parser** — a `<template>` for fragments (which, unlike
`DOMParser`, never invents `html`/`head`/`body` or moves a stray `<style>` into a head that was
never there) and `DOMParser` for whole documents. `pre` and `textarea` content is byte-preserved;
`script` and `style` bodies are re-indented. Also: escape text to entities, decode entities back
(through the browser's full entity table, with no `innerHTML` anywhere), and strip tags to readable
text with scripts and styles dropped.

### CSS
Format and minify with a character scanner that understands comments, strings, parentheses and
nested blocks — so a semicolon inside `url()` or a `data:` URI never splits a declaration, and
`@media` / `@supports` nest correctly. Unbalanced braces are reported with a line and column.
Selector lists are split on **top-level** commas only, so `:is(a, b)` stays intact. Includes a
colour converter (HEX, RGB, HSL, alpha, nearest named colour) and a **WCAG contrast check** with
AA and AAA pass or fail for normal and large text.

### Python
- **JSON → Python** literal, and **Python → JSON** — the Python parser handles tuples, sets,
  single and triple quotes, raw strings, `_` digit separators, trailing commas and `#` comments.
- **Dataclasses** — `@dataclass` definitions with types inferred from a JSON sample. Field names
  are made legal (`class` → `class_`, `my-key` → `my_key`, `3rd` → `f_3rd`) with the original key
  kept in a comment, and nested classes are emitted **before** the class that references them.
- **Re-indent** — leading whitespace only, tabs to spaces or back. Triple-quoted blocks are left
  exactly as they are, so docstrings and embedded text survive.
- **Quote** — any text as a Python string literal, with the safer quote character chosen for you.

This is deliberately **not** a Python formatter: there is no Python parser here, and nothing
rewrites your code beyond what each mode says it does.

### URL
`encodeURIComponent` / `decodeURIComponent` and `encodeURI` / `decodeURI`, plus **Parse**: scheme,
host, port, user, path, query, fragment and origin, with query parameters in a decoded table. A
malformed `%` escape is reported rather than thrown.

### Hash & ID
SHA-1, SHA-256, SHA-384 and SHA-512 from the browser's **WebCrypto**, in hex or Base64. UUID v4
via `crypto.randomUUID` (with a `getRandomValues` fallback) and random tokens of 16–64 bytes in hex
or Base64url. MD5 is deliberately absent: WebCrypto does not provide it, and this extension bundles
no crypto code of its own.

### JWT
Decode header and payload, pretty-printed. Claim table with `iat` / `exp` / `nbf` / `auth_time`
rendered in IST and as relative time, and badges for the algorithm, expiry and `alg: none`.
**Decoding only** — no signature is verified and no secret is ever requested, because a signing key
should never be pasted into a browser tool.

### Text
camelCase, PascalCase, snake_case, kebab-case, CONSTANT_CASE, dot.case, path/case, Title Case,
Sentence case, lower, UPPER and slugs — applied to the whole text or line by line. Sort, natural
sort (so `item10` follows `item9`), dedupe, reverse, trim, drop empty lines, number lines, join and
split on commas. Live counts: characters, characters without spaces, words, lines, paragraphs and
UTF-8 bytes.

---

## Permissions

| Permission | Required? | Why |
|---|---|---|
| `storage` | Required | Saves your last input per tool (capped at 100 KB per field) and your settings in `storage.local` on your device. Nothing is uploaded. |
| `contextMenus` (Chrome) / `menus` (Firefox) | **Optional, off by default** | Adds the right-click entry "Format selection as JSON". Requested only when you turn it on in the About tab, and revocable in the same place. |

No host permissions. The extension cannot read, change or monitor the pages you visit, and makes no
network requests of any kind.

---

## Settings and About

Both live **inside the popup**, not in a separate options tab. Open the popup and tap the **ⓘ**
button in the header, or the **About** tab:

- turn the right-click JSON entry on or off;
- forget all saved input in one tap (every tool);
- open the full-tab workbench;
- developer (Yashwanth Ram Somireddy), brand (TeamExyKings), version, detected engine, and links
  to the About, Privacy and Terms pages that ship with the extension;
- a live "On this browser" panel showing which optional features the current browser supports.

---

## Layout and Android behaviour

The popup is **788 px wide** on the desktop — Chrome and Firefox cap an extension popup at 800×600,
so this takes almost all of it. **Tabs wrap onto more rows instead of scrolling sideways**, and
nothing in the popup scrolls horizontally. On a phone it collapses to the full screen width and
rows stack to one column under 620 px, with every tap target at least 44 px.

> **Do not write the popup width as `min(100vw, …)`, `max-width: 100vw` or `max-width: 100%`.**
> A browser sizes a popup from its own content, so any of those is measured against the narrow
> window the popup starts with; the popup then never grows and the clamp silently wins. That is
> the bug 1.1.0 shipped. The width must be a plain pixel value on `html.popup-root`, and
> `js/popup.js` narrows it on small screens from `screen.availWidth`, which reports the physical
> screen rather than the popup viewport and so cannot feed back into the layout.

Scrollbars are themed black everywhere via `color-scheme: dark`, `scrollbar-width` /
`scrollbar-color` for Firefox and `::-webkit-scrollbar` rules for Chrome — in the popup, the
full-tab page, textareas, the JSON tree, the diff pane, tables and the bundled web pages.

Every tool works on Firefox for Android and inside King Browser. These things are reduced:

| Feature | Android |
|---|---|
| Right-click "Format selection as JSON" | **Not available** — Firefox for Android has no `contextMenus` API. Feature-detected; the About tab says so instead of failing. |
| Side-by-side diff | Falls back to the **inline** view on narrow screens; the view selector explains why. |
| File / image Base64 | Full-tab page only. The popup links to it rather than opening a file chooser that can close the popup. |

No `commands` and no `chrome_url_overrides` anywhere — both are unsupported on Android. The
background script keeps **no state**; everything lives in `storage.local`, so it is safe for the
service worker or event page to be killed at any time.

---

## Project layout

```
manifest.json              Chrome MV3 manifest  (the Firefox zip ships the Firefox one here)
background.js              Classic script: optional context menu only, no state
popup.html / fulltab.html  Popup shell and full-tab workbench
css/theme.css              Pitch-black design tokens, controls, 44 px tap targets, wrapping tabs
css/app.css                Layout + per-tool styles
js/api.js                  browser/chrome wrapper, feature detection, permission helpers
js/store.js                storage.local persistence, debounced, size-capped
js/ui.js                   DOM builders, toast, clipboard, download (no innerHTML anywhere)
js/shell.js                Tab bar, tool mounting, context-menu handoff
js/popup.js / js/fulltab.js  Entry points
js/tools/index.js          Tool registry (tab order)
js/tools/registry-ids.js   Tool ids for "forget saved input" (kept separate to avoid a cycle)
js/tools/io.js             Shared input/output panel and mode bar
js/tools/*-tool.js         json, base64, timestamp, regex, diff, html, css, python, url,
                           hash, jwt, text, about
js/lib/json-parse.js       Hand-written JSON parser + serialiser
js/lib/myers.js            Hand-written Myers diff
js/lib/html-format.js      HTML formatter, minifier and entity helpers
js/lib/css-format.js       CSS scanner, formatter and minifier
js/lib/color.js            Colour parsing, conversion, WCAG contrast
js/lib/py-convert.js       Python literal conversion, dataclasses, re-indent
js/lib/strcase.js          Case conversion, slugs, counts, natural sort
icons/                     16 / 32 / 48 / 128
docs/                      Store copy and store art
index.html                 About page (also opened from the About tab)
privacy-policy.html        Privacy policy
terms-of-service.html      Terms
LICENSE                    Proprietary, All Rights Reserved
CHANGELOG.md               Latest version only
RELEASE_NOTES_1.1.1.md     Store "what's new" text
```

Vanilla ES modules, HTML and CSS. No framework, no bundler, no build step, no third-party
libraries. CSP-safe: no `eval`, no inline scripts, no inline event handlers, and user text is never
written through `innerHTML`.

---

## Chrome vs Firefox packages

The two zips are built from the **same code**. Exactly **one file differs**:

- **`manifest.json`** — this is the only difference.
  - **Firefox:** `browser_specific_settings.gecko.id` = `kingdevkit@teamexykings.in`,
    `strict_min_version` 140 on desktop and `gecko_android` 142, the
    `data_collection_permissions: { required: ["none"] }` declaration, `background.scripts`
    (event page), and `optional_permissions: ["menus"]`.
  - **Chrome:** `background.service_worker`, and `optional_permissions: ["contextMenus"]`.
    No store `key`, no `oauth2` block and no `incognito` entry — King Dev Kit has no sign-in, no
    Drive integration and nothing to split per profile.

Every other file — all JavaScript, CSS, HTML, icons and docs — is byte-for-byte identical. The
permission name difference is handled at runtime by `menuPermissionName()` in `js/api.js`, which
reads whichever name the running build declares, so no JavaScript needs a per-browser copy.

Each package is a **complete standalone project folder** with the correct `manifest.json` already in
place — keep them as two separate folders. Neither zip contains a `manifest.firefox.json`.

### Producing the store upload

`docs/` holds store copy and art, and the Markdown files are for you, not the stores. Zip the
extension itself from inside the relevant folder:

```bash
# from inside King-Dev-Kit-Chrome/  or  King-Dev-Kit-Firefox/
zip -r ../upload.zip . -x "docs/*" "*.md" "*.git*"
```

What must be in the uploaded zip: `manifest.json`, `background.js`, `popup.html`, `fulltab.html`,
`index.html`, `privacy-policy.html`, `terms-of-service.html`, `css/`, `js/`, `icons/`. `LICENSE`
has no extension, so that command keeps it in the upload — which is what you want; both stores are
fine with it and it states the terms inside the package.

---

## Test steps

### Chrome / Edge desktop
1. `chrome://extensions` → enable **Developer mode** → **Load unpacked** → pick the folder.
2. Open the popup. Confirm it is **wide (about 788 px)**, pitch black, that the thirteen tabs wrap
   onto two rows, and that **nothing scrolls sideways**.
3. **JSON** — paste `{"a":1,"a":2,"b":[1,2,{"c":"x"}]}`. Expect "Valid JSON" plus a duplicate-key
   warning. Format, minify, toggle sort keys. Expand the tree, tap **path** on `c` — it should be
   `$.b[2].c`. Break the JSON and confirm the error names a line and column. Paste `{"a": None}`
   and confirm it suggests lowercase `null`.
4. **Base64** — type `Hello, வணக்கம்`, encode, decode back, confirm the Tamil survives. Toggle
   URL-safe and confirm `+ /` become `- _` with no padding.
5. **Timestamp** — enter `1766000000`; confirm it reads as seconds and that IST and UTC are 5:30
   apart. Use the date field with a US zone across a DST boundary (2027-03-14 02:30
   America/New_York) and confirm the epoch is sane.
6. **Regex** — `(\w+)@(\w+)\.com` with flag `g` over two addresses: two highlights, a group table,
   and `$2` previewing correctly.
7. **Diff** — paste two similar blocks. Check inline and side-by-side, ignore whitespace, ignore
   case, collapse, and **Copy unified diff**.
8. **HTML** — paste `<section><h2>Hi</h2><p>One <b>two</b></p></section>`. Format, then Minify and
   confirm the space before `<b>` survives. Escape, then Unescape `&lt;b&gt;caf&eacute;&lt;/b&gt;`
   → `<b>café</b>`. Strip tags on markup containing a `<script>` and confirm the script body is
   gone.
9. **CSS** — paste `.a{background:url("data:image/svg+xml;base64,AAA=");color:red}` and confirm it
   stays one declaration pair. Try `h1,h2{margin:0}` (selectors on their own lines) and
   `:is(a, b){color:red}` (stays on one line). Delete a `}` and confirm the error names a line.
   Switch to **Colour**, enter `#14b8a6` against `#000000`, and check the contrast verdict.
10. **Python** — JSON → Python on `{"a":true,"b":null}` → `True` / `None`. Python → JSON on
    `{'a': (1, 2), 'b': {3, 4}}`. Dataclasses on a nested object — confirm the nested class is
    defined first. Re-indent a tab-indented function with a docstring and confirm the docstring's
    inner spacing is untouched.
11. **URL** — encode `a b&c`, decode it back, then Parse a URL with two query parameters and
    confirm the table.
12. **Hash** — type `abc`; SHA-1 must be `a9993e364706816aba3e25717850c26c9cd0d89d`. Generate a
    UUID and a random token.
13. **JWT** — paste any token. Confirm the alg badge, the claim table with `exp` in IST, and the
    EXPIRED badge on an old token. Confirm it says the signature is not verified.
14. **Text** — `my cool var` → camelCase and CONSTANT_CASE; then a list with duplicates → Unique,
    Sort A-Z, natural sort.
15. **About** → turn on the right-click menu, accept the prompt, select JSON on any page,
    right-click → **Format selection as JSON**. The full tab should open with it formatted. Turn
    the permission off again and confirm the entry disappears.
16. Close and reopen the popup: the last tool and its input should come back. Then
    **About → Forget saved input** and confirm every tool is cleared.

### Firefox desktop
1. `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on** → pick `manifest.json` in
   the Firefox folder.
2. Repeat steps 2–16 above. At step 15 the permission is named **menus**.
3. `about:addons` → confirm the name, icon and description render, and that no data-collection
   warning appears beyond "no data collected".

### Firefox for Android and King Browser
1. Install from the Firefox Add-ons listing (or a collection, for pre-release testing).
2. Open the popup on a phone. Confirm it fills the width, the tabs wrap onto several rows with
   none hidden, every control is comfortably tappable, and nothing overflows horizontally.
3. **About** → confirm "Right-click menu: Not supported" and that no error is shown.
4. **Diff** → confirm it stays inline and the note explains the fallback.
5. **Base64** → confirm the popup shows the "open in full tab" link instead of a file picker, and
   that the picker works in the full tab.
6. **Hash** → confirm SHA digests still compute (WebCrypto is available on extension pages).
7. **Timestamp** → confirm the live clock ticks and the IST card matches the phone clock.
8. Repeat 2–7 inside **King Browser** after installing through its Extensions button.
9. Background the browser for a few minutes, reopen the popup, and confirm state is intact (proves
   nothing depends on the background script staying alive).

---

## Roadmap (v1.2 ideas)

Cron expression explainer · number base converter · query-string builder · CSV ⇄ JSON ·
SQL formatter.

---

© 2026 TeamExyKings · Yashwanth Ram Somireddy. All rights reserved.
