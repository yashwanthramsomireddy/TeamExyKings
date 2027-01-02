# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [3.0.5] - 2027-01-02

### Fixed
- Flickering while scrolling pages and BTM's new tab: the page view now uses Gecko's TextureView backend, which does not flash when the view is resized, moved or faded.
- Auto-hide bars need a slightly longer scroll before hiding or returning, so they no longer flip on small scrolls.
