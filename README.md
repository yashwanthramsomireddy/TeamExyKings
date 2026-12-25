# TeamExyKings — Official Website

**teamexykings.in** · GitHub Pages · Single-file HTML

---

## What this is

The official website of TeamExyKings — a developer collective building free tools, browser
extensions, and apps, with a legacy archive of custom Samsung ROMs & kernels from 2014–2020.

Version 4 rebuilds the site in the **blue 3D design language**: AMOLED black, raised cards with a
solid lower edge, pressed-in wells, and two WebGL stages — an extruded 3D crown in the hero and a
tile grid of every project.

---

## Stack

| Layer | Choice |
|---|---|
| HTML / CSS / JS | Vanilla — no frameworks, no npm, no build step |
| 3D / WebGL | Three.js r158 (CDN) |
| Animations | GSAP 3.12.5 + ScrollTrigger (CDN) |
| Fonts | Google Fonts — Anton, Inter, Space Grotesk, JetBrains Mono |
| Hosting | GitHub Pages |
| Domain | GoDaddy → `teamexykings.in` |

Everything ships in a **single `index.html`**. No bundler, nothing to install.

---

## Development

Open `index.html` directly in a browser — no server required for local preview.

The two libraries load from `cdn.jsdelivr.net` as pinned npm builds, each with an `unpkg.com` fallback. Do not move them to cdnjs: cdnjs only serves three.js under the old `rNNN` names up to r128, so an `/r158/` path there 404s and both 3D stages silently disappear. If the CDN is blocked the page still works: the
3D stages are skipped, every card, link and section stays usable, and the stats fill in without
the count-up animation.

---

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site — markup, styles, data and scripts |
| `404.html` | Not-found page |
| `manifest.json` | PWA manifest (name, icons, theme colour) |
| `robots.txt`, `sitemap.xml` | Search engine basics |
| `assets/` | Icons, OG images and social logos |

---

## Editing the data

Three arrays near the top of the `<script>` block drive everything. Change them and the cards, the
3D stage, the tab counts, the stats bar and the footer ticker all follow — no number is typed
twice anywhere on the page.

- **`PROJECTS`** — one entry per tool. `status` is `live`, `testing` or `soon`, which sets both the
  badge and the colour of its tile on the 3D stage. `"#"` or `null` in `github`, `store`,
  `firefoxStore`, `playStore`, `home` or `privacy` means "no link yet" and that button is hidden.
  Card descriptions come from each app folder's `README.md`.
- **`LEGACY`** — series → devices → builds. Every build is `{ name, link }`; `"#"` is a placeholder
  until the real download URL exists.
- **`TEAM`** — one entry per member. `github`, `linkedin`, `xda`, `youtube`, `paypal`, `upi` are
  `null` to hide or a URL string to show.

Per-app web pages (`privacy-policy.html`, `terms-of-service.html`, etc.) live in the site repo's
`<App-Name>/` folders, served at `teamexykings.in/<App-Name>/`.

---

## Sections

| # | Section | Notes |
|---|---|---|
| — | Hero | 3D crown on a lit platform, text left / crown right on desktop, crown above the text on phones |
| 01 | Projects | 3D tile grid (tap a tile → detail panel) + tabbed cards; "All" is a scroll strip, categories are a grid |
| 02 | Legacy Archive | Series tabs with build counts, raised device cards, build chips linking to AFH / XDA |
| 03 | Community | Raised cards with pressed-in link rows |
| 04 | About | Team history |
| 05 | FAQ | Expandable `<details>` accordion |
| 06 | Credits | Scroll strip of raised cards |
| 07 | Team | Scroll strip of member cards with links and donate buttons |

---

## The 3D design language

Four reusable classes carry the whole look, so new sections match without new CSS:

- **`.slab`** — a card standing off the page: 1px light line inside the top edge, a solid 6px lower
  edge, a soft shadow. Add `.lift` for the hover rise.
- **`.key`** / **`.ghost`** — buttons that press down 3–4px when clicked.
- **`.glass`** — a floating translucent panel with a background blur.
- **`.well`** (as a background) — anything that should look pressed into the page: inputs, tracks,
  icon tiles, the footer ticker.

Colours live in the `[data-theme="black"]` and `[data-theme="white"]` blocks at the top of the
stylesheet. Black is the default; the toggle in the nav switches themes and remembers the choice
in `localStorage`.

`TEKScene` (bottom of the file) runs both WebGL stages and needs only `THREE`. It takes
`kind: 'crown'` or `kind: 'tiles'`, and exposes `theme()`, `show()`, `select()`, `zoomBy()`,
`turn()`, `home()` and `dispose()`.

---

## Accessibility & performance

- Two WebGL contexts only; both pause when scrolled out of view or when the tab is hidden.
- `prefers-reduced-motion` stops the crown float, the drifting motes, the camera sway, the ticker
  and the Legacy auto-cycle, and makes the scroll strips jump instead of glide.
- Every strip scrolls natively — wheel, shift-wheel, trackpad, swipe and scrollbar drag all work;
  the prev/next buttons are an extra, not the only way.

---

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

---

## License & Copyright

© 2014–2026 TeamExyKings · All Rights Reserved · Chennai, India

Website content is the intellectual property of TeamExyKings. No content may be copied or
redistributed without written permission.

Tools and source code released via GitHub are subject to their respective open-source licences.
