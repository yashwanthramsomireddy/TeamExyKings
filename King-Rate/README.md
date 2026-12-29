# King Rate — Gold & Silver Rate

A free browser extension by **TeamExyKings**, built by **Yashwanth Ram Somireddy**, that shows
today's gold and silver rate in the toolbar. No ads, no sign-in, no telemetry, no remote code.
Private repository.

- **Version:** 1.1.3
- **Targets:** Chrome desktop · Firefox desktop · Firefox for Android (and therefore King Browser)
- **Stack:** Manifest V3, vanilla ES modules, no framework, no bundler
- **Storage:** `storage.local` only

---

## Two project folders

`King-Rate-Chrome` and `King-Rate-Firefox` hold the **same code**. Exactly one file differs:

| File | Difference |
|---|---|
| `manifest.json` | Firefox has `browser_specific_settings` (add-on id `kingrate@teamexykings.in`, `data_collection_permissions` declaring no data collected, `gecko_android`, `strict_min_version` 128) and `background.scripts`. Chrome has `background.service_worker`. |

Everything else — every script, page, style and icon — is byte-identical.

---

## Features

| | |
|---|---|
| Gold | 22K and 24K, per gram or per sovereign (8 g) |
| Silver | per gram and per kilogram |
| City | Chennai, Delhi and Mumbai, each with its own cached rate and its own history |
| Change | vs yesterday, computed from daily snapshots saved on the device |
| Badge | 22K gold per gram on the toolbar (desktop) |
| Alert | optional notification when gold crosses a price you set |
| Settings | inside the popup — gold unit, badge, price alert, refresh status |
| About | inside the popup — version, developer, brand, support email, links |
| Refresh | every 30 min via `alarms`, plus on popup open if the cache is older than 15 min |
| Offline | last good value is kept and labelled **stale** when a refresh fails |

The gold unit toggle applies to the gold card. Silver always shows per gram and per kilogram,
because silver is not quoted in sovereigns.

---

## Install for testing

### Chrome desktop
1. `chrome://extensions` → enable **Developer mode**
2. **Load unpacked** → select the `King-Rate-Chrome` folder
3. Pin King Rate so the badge is visible

### Firefox desktop
1. `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on**
2. Pick `manifest.json` inside the `King-Rate-Firefox` folder

### Firefox for Android / King Browser
1. Upload `dist/king-rate-firefox-v1.1.3.zip` to Firefox Add-ons and mark the listing
   **Android compatible** during submission
2. Install from the Add-ons listing on the phone
3. In King Browser, install through the **Extensions** button, which opens the same listing.
   The extension is deliberately **not bundled** inside King Browser: a bundled copy collides on
   the same add-on id and never receives store updates

---

## What is reduced on Android

| Feature | Firefox for Android / King Browser |
|---|---|
| Popup, city picker, unit toggle, refresh on open | Full support |
| Settings and About panels | Full support (they are part of the popup) |
| 30-minute background refresh | Works, but the background is suspended aggressively — the popup refresh is what you can rely on |
| Toolbar badge | Not shown. Feature-detected, so nothing breaks; the popup is the full view |
| Price alert notifications | Usually unavailable. The option is disabled with a note when the API is missing |
| Keyboard shortcuts, context menus, new-tab override | Not used at all, by design |

`commands` and `chrome_url_overrides` are never declared, since Android does not support them.

---

## Build

From inside either folder:

```bash
node build.mjs
```

It reads `manifest.json`, works out which browser the folder targets, and writes the store package
to `dist/king-rate-chrome-v1.1.3.zip` or `dist/king-rate-firefox-v1.1.3.zip`.

No dependencies — the zip writer uses only `node:zlib`. `docs/`, `tools/`, `build.mjs` and all
`.md` / `.txt` files are excluded from the store package.

---

## Permissions

| Permission | Why it is needed |
|---|---|
| `storage` | Saves settings, the last rate and ten days of daily snapshots on the device |
| `alarms` | Periodic 30-minute refresh while the browser runs |
| `notifications` *(optional)* | Requested only when the user switches the price alert on |
| Host access to the rate service | Fetches the published rate. One address, nothing else |

No `tabs`, no `scripting`, no content scripts, no `<all_urls>`, no page access of any kind.

---

## Project layout

```
manifest.json              MV3 manifest for this folder's browser
build.mjs                  Packager for this folder
LICENSE                    All Rights Reserved - proprietary, shipped in the store package
index.html                 Public page
privacy-policy.html        Public page
terms-of-service.html      Public page
src/config.js              Service address, candidate path templates, refresh windows, city list
src/background.js          Alarm, refresh, badge, price alert
src/lib/api.js             browser/chrome shim + feature detection
src/lib/rate-source.js     Fetch, endpoint discovery, response adapter  ← the only shape-aware file
src/lib/store.js           storage.local schema, daily snapshots
src/lib/format.js          Currency, badge text, relative time, change calculation
src/popup/                 Popup: rates, settings and about views
assets/css/popup.css       Pitch-black theme
icons/                     16 / 32 / 48 / 128 (packaged)
docs/store_description.txt Store copy: descriptions, single purpose, permissions, declarations
docs/app_icons/            Listing icon set (not packaged)
docs/store_promo_assets/   Marquee, promo tile, social banner and poster (not packaged)
docs/rate-service-notes.md Internal notes on the rate service (never published)
tools/check-adapter.mjs    Prints the normalised model for a payload (not packaged)
```

---

## The rate service

`src/lib/rate-source.js` is the only file that knows the response shape, and `src/config.js` holds
the address and the candidate paths.

Because the endpoint path was not confirmed when this was built, the extension **discovers** it:
candidate path **templates** (`/rates/{city}`, `/api/rates/{city}`, … down to `/`) are tried in
order until one returns JSON that normalises, and the winning template is remembered in storage.
A template rather than a resolved path, so that every city uses the same endpoint shape with its
own name substituted. The first attempt waits up to 60 seconds for a cold start; the probes after
it fail fast.

The adapter also copes with a cityless endpoint that returns every city at once: it narrows the
payload to the selected city — by object key, or by a `city` field in an array — before reading
any price.

To pin the adapter to the real payload:

```bash
node tools/check-adapter.mjs path/to/real-payload.json
```

Check the `<-` column against the real payload, then narrow the matchers at the top of
`rate-source.js` to the exact keys and cut `ratePathTemplates()` down to the one real template.
Nothing else in the extension changes.

Internal notes are in `docs/rate-service-notes.md` (internal only, never published).

---

## Public wording rule

Public-facing text — this README, the store copy, the privacy policy, the web pages and every
string in the UI — refers to the data only as **a published local rate source** for the selected
city ("Chennai Rate" where Chennai specifically is meant). The rate service name, its host and the
websites it reads are never named in any of them.

---

## Support

Yashwanthramsomireddy@gmail.com · [teamexykings.in](https://teamexykings.in)

© 2026 Yashwanth Ram Somireddy, trading as TeamExyKings. All Rights Reserved.
Private repository — proprietary, not open source. See `LICENSE`.
