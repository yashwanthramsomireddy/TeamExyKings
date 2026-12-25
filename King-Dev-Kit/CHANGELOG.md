# Changelog

All notable changes to King Dev Kit. This file keeps the latest released version only.

## [1.1.1] - 2026-12-25

A popup-sizing and theming fix.

### Fixed
- **The popup is now actually wide.** 1.1.0 asked for `min(100vw, 760px)`, but a browser sizes a
  popup from its own content, so `100vw` was measured against the narrow window the popup starts
  with and it never grew — the width stayed where it began. The popup root now carries a plain
  pixel width (788 px), which is what forces the window out, and `js/popup.js` narrows it to the
  real screen width on a phone using `screen.availWidth`, a value that does not depend on the
  popup viewport. No `vw` or `%` clamp is used for popup width anywhere, because any of them
  reintroduces the same circular measurement.
- **Scrollbars are pitch black.** The white scrollbar was the one piece of chrome giving the theme
  away. `color-scheme: dark` plus `scrollbar-width` / `scrollbar-color` (Firefox) and
  `::-webkit-scrollbar` rules (Chrome) now cover the popup, the full-tab page, textareas, the JSON
  tree, the diff pane, every table, and the About, Privacy and Terms pages.

### Notes
- No tool behaviour changed in this release; it is presentation only.
- Chrome and Firefox packages are built from the same code; only `manifest.json` differs.
