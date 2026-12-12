# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [2.0.1] - 2026-12-12

### Changed
- Opening an .html file from a file manager or chat app now shows the page itself when the file is a complete web page (a working design). Files that are not complete pages open in the editor, as before.
- New menu item "Edit file (view source)" on a page opened this way, to jump into the editor for the same file.
- Opening a file while the app is starting is more reliable (short wait for the screen to be ready, with a log line for diagnosis).
