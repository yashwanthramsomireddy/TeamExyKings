# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [3.0.4] - 2026-12-31

### Fixed
- Coming back from the QR scanner could show a black screen and then the home screen: when the engine stopped twice in a row the tab was left empty. It is now restored after a short delay.
- Tab addresses and saved states are written as soon as the app goes to the background.
- BTM's new-tab page is always opened at its current address (the saved one contains an internal id that can go stale).
- Page watchdog reacts after 2.5 s instead of 3.5 s.

### Included from 3.0.3 (not yet released)
- Restored or sleeping tabs keep their saved address; blank saved states are dropped; restores are verified.
- Smoother scrolling (touch cursor in its own layer, state text prepared off the main thread).
- Removed the temporary "Always on (keep screen on)" switch.
