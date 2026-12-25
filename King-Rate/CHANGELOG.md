# Changelog

All notable changes to King Rate. This file keeps the latest version only.

## [1.1.1] — 25 December 2026

### Fixed
- Scrollbars were drawn in the browser's light style, showing as white against the pitch-black
  theme — in the popup, in the Settings panel and on the three web pages.
- The "My price (₹ per gram)" number field's spin buttons were white for the same reason.
- Root cause for both: the pages never declared `color-scheme: dark`, so the browser painted every
  native control light. Declaring it fixes the spin buttons, the select dropdown lists and the
  focus rings in one go, and the scrollbars are additionally styled for Chromium and Firefox.

### Unchanged
- No functional change. Rates, cities, refresh, badge and alerts all behave exactly as in 1.1.0.
