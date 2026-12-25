# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [2.1.32] - 2026-12-25

### Changed
- The real logo (globe with red crown) replaces the drawn crown on the welcome screen, start page and menu (`king_logo_light.xml` / `king_logo_dark.xml`, picked by theme).
- Translate: on-device translation through GeckoView `TranslationsController` first (page language from the translations delegate), Google Translate as fallback; second tap restores the original.
- Release builds strip `Log.v/d/i` calls (`proguard-rules.pro`).
