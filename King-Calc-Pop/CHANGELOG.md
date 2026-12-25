# Changelog

All notable changes to King Calc Pop.
This file keeps the latest released version only.

## [1.2.1] - 2026-12-25

### Fixed

- **The popup collapsed to a sliver.** 1.2.0 bounded the shell with
  `max-height: 100vh` (and `height: 100vh` on tall viewports) so the content
  area could scroll. That was the wrong tool: a browser sizes an extension
  popup window *from* the document, so while the popup is being laid out the
  viewport height is not yet settled, and a `vh` unit can resolve against a
  zero-height viewport — clamping the whole popup shut.

  The shell is now a fixed **590px in pixels**, with no `vh` unit anywhere in
  the height axis. A genuinely tall viewport — a phone, where the popup is a
  full page, or `popup.html` opened in a tab — is handled by an `is-tall`
  class that `main.js` sets from `window.innerHeight` after layout and keeps
  in sync on resize. If that script never ran, the popup would still be a
  usable fixed-height 590px, so the failure mode is harmless.

  `tests/popup.render.mjs` now fails if any height declaration in `popup.css`
  uses a `vh` unit, so this cannot come back.

Everything added in 1.2.0 — the converter category arrows, the white theme and
the Mono accent — is unchanged and unaffected.
