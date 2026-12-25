# Changelog

## 1.6.2 (versionCode 10) — 25 Dec 2026

- Home: pressing Back twice quickly closes the app (first press closes the "Exit App?" pop-up, the second exits); tapping outside the pop-up no longer dismisses it; added a hint line
- Release build: `isDebuggable = false` / `isJniDebuggable = false` made explicit, `Log.d`/`Log.v` stripped by R8, and `bundleRelease` now refuses to build without an upload key
- FAQ: MP3 added to the formats answer, new "How do I close the app?" item
- Website: privacy policy and terms updated (25 Dec 2026), mention of the bundled MP3 encoder
