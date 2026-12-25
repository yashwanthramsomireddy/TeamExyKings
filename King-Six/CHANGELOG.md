# Changelog

All notable changes to King Six. Format follows Keep a Changelog; versions follow SemVer.

## [1.9.3] (versionCode 21)
### Changed
- Pressing back a second time on the "Exit King Six?" pop-up now closes the app. Tapping outside the pop-up no longer dismisses it.
- Release build is explicitly non-debuggable (`isDebuggable = false`) and verbose/debug/info logging is stripped by R8; the debug-only plan panel exists in debug builds only.
- FAQ, privacy policy (in app and website) mention the support email's device details and the double-back exit.
