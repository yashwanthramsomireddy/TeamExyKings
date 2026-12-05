# Changelog

All notable changes to King Calc Watch are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.0.0] - 2026-11-27

### Fixed
- "Keep screen on" now stays ON after the app is fully closed and reopened: the saved setting is
  read before the first screen is drawn and applied to the app window, so you don't have to
  switch it on again.
