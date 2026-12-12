# King Browser

A lightweight Android browser under the TeamExyKings brand. Free forever, no ads, no subscription, no login required, no analytics in the browser itself.

## Stack

- Kotlin, Jetpack Compose + Material3
- **GeckoView** (Mozilla) as the rendering engine — not the system WebView. This is a deliberate choice: WebView has no extension API at all, and GeckoView is the only option that gives King Browser real WebExtensions support (for BTM) without forking and maintaining a browser engine.
- MVVM with manual factories (no Hilt) — see `viewmodel/ViewModelFactory.kt`
- Room (bookmarks, history, downloads) + DataStore (settings)
- Navigation Compose, SplashScreen API
- Min SDK 29, Target SDK 36, AGP 8.9.1, Gradle 8.11.1

## Before you build

1. **BTM is not bundled.** Bookmark Tab Manager is installed by the user from Firefox Add-ons (Settings → Extensions → Get BTM). There is no `assets/extensions` folder.
2. **Signing.** Add to your **user-level** `~/.gradle/gradle.properties` (not this project's `gradle.properties`):
   ```
   KINGBROWSER_UPLOAD_STORE_FILE=/absolute/path/to/your/keystore.jks
   KINGBROWSER_UPLOAD_STORE_PASSWORD=...
   KINGBROWSER_UPLOAD_KEY_ALIAS=...
   KINGBROWSER_UPLOAD_KEY_PASSWORD=...
   ```
3. **Gradle wrapper jar.** This zip doesn't include `gradle/wrapper/gradle-wrapper.jar` (binary file). Open the project in Android Studio and let it sync — Android Studio will fetch/regenerate the wrapper jar automatically. If you need it manually: `gradle wrapper --gradle-version 8.11.1`.
4. First sync will download GeckoView (~tens of MB per ABI) from Mozilla's Maven repo — make sure that's reachable.

## Text / HTML viewer

From v2.0.1, a complete HTML page opened from a file manager is shown as a page; other files open in the editor. Menu → "Edit file (view source)" opens the editor for the page's file.

A VIEW intent filter (content:// and file://, `text/*`, JSON, XML, JavaScript) makes Android offer King Browser for text-like files. `MainActivity.readExternalLink` stores the Uri in `KingBrowserApp.pendingTextFile` and navigates to `Routes.TEXT_VIEWER` (`ui/screens/textviewer/TextViewerScreen.kt`): line-number gutter, monospace editor, undo/redo, find, text size, Save a copy to Downloads (the original is never written), and for HTML "Open as web page" (data: URL). Limit 2 MB; binary files are refused. Untested on device.

## Full screen
Scrolling down hides the address and bottom bars (Settings → Browsing → "Hide bars while scrolling"); scrolling up shows them. Menu → Full screen hides them and the Android system bars until the round exit button, Back, or the menu is used. Scroll detection uses `GeckoSession.ScrollDelegate` (`TabManager.onPageScrolled`); untested on device.

## Links that open other apps
`TabManager` handles `NavigationDelegate.onLoadRequest`: non-web schemes (tel:, mailto:, whatsapp:, tg:, upi:, intent: ...) are passed to Android with ACTION_VIEW, only when `request.hasUserGesture`; `intent:` links drop any component/selector and use `browser_fallback_url` if no app exists. Untested on device.

## Project layout

```
app/src/main/java/com/teamexykings/kingbrowser/
  engine/       GeckoEngine (runtime), Tab, TabManager — the browser core
  extensions/   ExtensionManager — installs/lists/removes WebExtensions (BTM comes from Firefox Add-ons)
  data/
    db/         Room entities + DAOs (bookmarks, history, downloads)
    repo/       Repositories wrapping the DAOs
    settings/   DataStore-backed settings repository
    backup/     Chrome/Firefox-compatible bookmarks.html import/export — also
                the backup format (King_bookmarks.html)
  viewmodel/    One ViewModel per screen + the manual ViewModelFactory
  ui/
    theme/      Pitch Black / White / System theme, accent colour, 5 fonts
    components/ Shared pill buttons, rounded cards
    screens/    Browser, Tabs, Bookmarks, History, Downloads, Extensions,
                Settings, Clear browsing data, About (+ Credits popup), FAQ
index.html,        Web pages for teamexykings.in/King-Browser/
privacy-policy.html,
terms-of-service.html
docs/store-assets/ icon-512.png, feature-graphic-1024x500.png — for the
                   Play Console store listing
```

## Known gaps in this v2.0.1 build (expected — report anything beyond these)

- Other extensions install from Firefox Add-ons or a pasted .xpi link and need the user's approval. Only extensions that work on Firefox for Android will run. The add-on install flow (WebExtensionController install + PromptDelegate) is new in 1.0.9 and needs on-device testing.
- Backup is bookmarks only (King_bookmarks.html). Settings and history are not backed up. Restore adds missing bookmarks and never deletes existing ones.
- Bookmark folders are a flat label on each bookmark — no empty folders, no nesting. Importing nested folders flattens them to the innermost folder name.
- The bookmarks database changed in v1.0.3 without a real migration (`fallbackToDestructiveMigration()` — see `AppDatabase.kt`). Fine while in closed testing; bookmarks are wiped if the database version changes again.
- Camera/microphone/location: each request asks Allow/Block. Location answers are remembered per site (regular tabs only) and cleared via Clear browsing data → Site permissions; camera/microphone are asked every time. There is no per-site permission manager screen yet. File-upload pickers on web pages open the system file chooser (new in 1.0.15, needs on-device testing).
- Tracking protection and HTTPS-only apply through GeckoView settings (Enhanced Tracking Protection level, HTTPS-only mode); they were written against the GeckoView API without a compile check in the build sandbox, so report any build error or no-op.
- The update-available check only works for builds installed from Google Play.
- The pull-down-to-reveal-tabs gesture opens as a simple overlay rather than tracking your finger continuously.
- BTM, if the user installs it from Firefox Add-ons, makes its own small network requests (install/update notice, favicons, optional weather) — documented in the Privacy Policy.

## Testing & reporting back

Build and test on your phone as usual — paste any errors/stack traces back and they'll get fixed in the next zip, which will again include this README, an updated CHANGELOG.md, and release notes for that version.
