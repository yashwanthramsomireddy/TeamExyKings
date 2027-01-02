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

## True dark (AMOLED)

Built-in extension `app/src/main/assets/truedark/` (King True Dark, id `truedark@teamexykings.com`). Installed with `ensureBuiltIn`, enabled or disabled by `BrowserViewModel.applyDarkSettings()` (setting + schedule, re-checked every minute). `dark.js` inverts the page (`invert(1) hue-rotate(180deg)`), flips images, video and canvas back, and removes itself on pages whose own background is already dark. Skipped sites are stored in the extension's `storage.local` and edited on `sites.html`. Hidden from the Extensions list. Known limits: CSS background images (not inline) may look inverted; very heavy pages can be slower; a brief light flash is possible on dark sites before detection runs.

## King HTML Editor

`EditorActivity` (own task via `documentLaunchMode="always"`, no launcher icon) hosts `TextViewerScreen` for text/*, JSON, XML and JavaScript files opened from file managers: line numbers, undo/redo, find, text size, Save a copy to Downloads (never writes the original, 2 MB limit). "Preview in King Browser" hands the HTML to `MainActivity` via `pendingExternalUrl` as a data: URL. `MainActivity` itself only accepts `text/html` and `application/xhtml+xml` file intents (read off-thread, 1.5 MB cap, shown as a data: page; relative resources won't load). Browser menu "Edit in King HTML Editor" reopens `lastHtmlFile` in the editor.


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

## Known gaps in this v2.1.22 build (expected — report anything beyond these)

- Other extensions install from Firefox Add-ons or a pasted .xpi link and need the user's approval. Only extensions that work on Firefox for Android will run. The add-on install flow (WebExtensionController install + PromptDelegate) is new in 1.0.9 and needs on-device testing.
- Backup is bookmarks only (King_bookmarks.html). Settings and history are not backed up. Restore adds missing bookmarks and never deletes existing ones.
- Bookmark folders are a flat label on each bookmark — no empty folders, no nesting. Importing nested folders flattens them to the innermost folder name.
- The bookmarks database changed in v1.0.3 without a real migration (`fallbackToDestructiveMigration()` — see `AppDatabase.kt`). Fine while in closed testing; bookmarks are wiped if the database version changes again.
- Camera/microphone/location: each request asks Allow/Block. Location answers are remembered per site (regular tabs only) and cleared via Clear browsing data → Site permissions; camera/microphone are asked every time. There is no per-site permission manager screen yet. File-upload pickers on web pages open the system file chooser (new in 1.0.15, needs on-device testing).
- Tracking protection and HTTPS-only apply through GeckoView settings (Enhanced Tracking Protection level, HTTPS-only mode); they were written against the GeckoView API without a compile check in the build sandbox, so report any build error or no-op.
- True dark (new in 2.1.0) uses `ensureBuiltIn`, `enable`/`disable` and `setAllowedInPrivateBrowsing` on GeckoView's WebExtensionController, written without a compile check in the build sandbox, and the page-colour script needs on-device testing on many sites (log tag `KingDark`).
- Search by image (new in 2.1.1) opens each engine's own upload page; the Google Lens link intercept matches search.app.goo.gl links that contain the Lens app address. Both need on-device testing.
- Tab handling (2.1.2): background sessions are paused with `GeckoSession.setActive(false)` and restored tabs load lazily (`Tab.pendingUrl`); extension on/off uses `WebExtensionController.enable/disable` with `EnableSource.USER`. Both were written without a compile check and need on-device testing with many tabs open.
- Tab cards in the switcher use our own horizontal drag (`SwipeToCloseBox` in `TabsScreen.kt`) instead of Material's SwipeToDismissBox, which could close a tab mid-hold. Needs on-device testing.
- Extensions (2.1.8, 2.1.9 adds `setTabActive`): `ExtensionManager` now sets a `WebExtension.TabDelegate` (tabs.create -> `TabManager.newExtensionTab`, options page), a per-session `SessionTabDelegate` (tabs.update/remove allowed) and an `ActionDelegate` (toolbar pop-up shown in a dialog on the Extensions screen). Restored `moz-extension:` pages wait for `TabManager.extensionsReady`. Bars hide with a fade only (one relayout) to cut scroll jank; `onLinkTapped` draws the tap ring. Not compiled or tested on device.
- Appearance (2.1.7): nine fonts in `res/font` (Open Sans, Lora, Roboto Slab, Atkinson Hyperlegible added; one regular weight each, Bold/Italic are synthesized), `fontBold`/`fontItalic`, `TabCloseAnimation` (SLIDE/SHRINK/TILT/OFF) and `newTabAnimation` settings. Address-bar icons use `AnimatedBarIcon`. Pull-to-reload fires on finger release. New-tab rise-up is driven by `TabManager.newTabAnimTick`. Not compiled or tested on device.
- Tab state (2.1.6): `ProgressDelegate.onSessionStateChange` keeps `Tab.lastState`; `TabManager.saveTabStates()` writes each normal tab's `SessionState.toString()` to `filesDir/tabstates/<position>.txt` (debounced 3 s, max 2 MB each); restored tabs are all lazy and call `restoreState(SessionState.fromString(..))` on first show. Written without a compile check; needs on-device testing (a form half-filled, force-stop, reopen).
- The update-available check only works for builds installed from Google Play.
- The pull-down-to-reveal-tabs gesture opens as a simple overlay rather than tracking your finger continuously.
- BTM, if the user installs it from Firefox Add-ons, makes its own small network requests (install/update notice, favicons, optional weather) — documented in the Privacy Policy.

## Testing & reporting back

Build and test on your phone as usual — paste any errors/stack traces back and they'll get fixed in the next zip, which will again include this README, an updated CHANGELOG.md, and release notes for that version.
- Tab sounds (2.1.13): `util/TabSounds.kt` plays ten built-in sounds (`res/raw/snd_*.ogg`, generated by us) with `SoundPool`, and a user file with `MediaPlayer` after `importCustom` checks size (500 KB) and length (5 s). `TabManager.onTabSound` fires on open and close. Home page bookmarks are grouped by folder in `HomeContent.kt`; removed items are kept in `homeHidden` ("u:address" / "f:folder"), the bookmarks table is never touched. Not compiled or tested on device.
- Tabs (2.1.14): `TabManager.openInBackground` / `loopTabs` are read from settings; `moveTab` reorders inside the tab's own (normal/incognito) group via a long press menu in `TabsScreen` (not drag and drop). Pull-to-reload only starts in the top 160 dp, middle 60% of the page. Settings gained a Tabs group. Not compiled or tested on device.
- Downloads (2.1.15): `DownloadEntity` gained `filePath` and `incognito` (Room v3, `MIGRATION_2_3`). The folder button tries Samsung My Files (`samsung.myfiles.intent.action.LAUNCH_MY_FILES` with `START_PATH`), then `ACTION_VIEW_DOWNLOADS`, then a document-provider folder view; the Samsung intent needs testing on a real Samsung phone. Not compiled or tested on device.
- Touch cursor (2.1.16): `ui/components/TouchCursor.kt` draws the circle; `BrowserScreen` tracks the finger in the existing page `pointerInput` (Initial pass, nothing consumed). `ExtensionManager` records each extension's `baseUrl` in `king_ext_addresses` prefs and flags a change (`InstalledExtension.addressChanged`). Not compiled or tested on device.
- Start-up and links (2.1.17): `Tab.expectsLoad` stops Gecko's first about:blank location from overwriting the real address; `Tab.loadUrl` sets the address and loading state at once; `TabManager.openExternal` selects and activates the tab. `ErrorPage` builds a data: page from `NavigationDelegate.onLoadError`. Extension "Open mode" reads `action.default_popup` from the installed .xpi under `filesDir/mozilla` (`ExtensionManager.popupPageUrl`). `LocalPopupStyle` colours the bottom pop-ups. Bars: `TabManager.fingersDown` and PDF check stop toggling during zoom. Not compiled or tested on device.
- Memory (2.1.18): `storeThumb` recycles the full capture and keeps a 16-bit 420 px preview; `TabManager.trimMemory()` (called from `KingBrowserApp.onTrimMemory`) drops previews of non-current tabs and `TabCards` reloads them from disk. Not compiled or tested on device.
- Extension prompts (2.1.19): `askExtraAccess` reuses `pendingInstall` for optional/update permission requests; `ExtensionManager.badges` holds toolbar badge text; `newTabSeq` signals tabs.create. Not compiled or tested on device.
- King Dark (2.1.20): `ExtensionManager.onDarkExtensionOn` fires on install / user enable; `BrowserViewModel` turns off darkPages + trueDark and sets `darkNotice`, shown by `ExtensionInstallDialog`. Not compiled or tested on device.
- Tab safety and memory (2.1.21): `Tab.lastRealUrl`, `TabManager.recoverTab` (onKill/onCrash), `discardBackgroundTabs` (onTrimMemory). Not compiled or tested on device.
- Paint watchdog (2.1.22): `Tab.painted`, `TabManager.watchPaint`, resume hook in `BrowserScreen`. Not compiled or tested on device.
- Media (2.1.23): `MediaControl` + `MediaPlaybackService` mirror GeckoView `MediaSession` into a media notification; `TabManager.videoFullscreen` + `onUserLeaveHint` picture-in-picture; `SplashOverlay` start-up animation. Not compiled or tested on device.
- v3.0.5: scroll flicker fix (TextureView page backend, calmer auto-hide bars). Not compiled or tested on device.
- v3.0.4: QR-scanner return / engine-recovery fix, BTM new-tab address always current, state saved on background. Not compiled or tested on device.
- v3.0.3: tab-restore fixes (blank engine page no longer replaces a saved address; blank states dropped; restore verified), smoother scrolling (isolated cursor layer, off-thread state text). Not compiled or tested on device.
- v3.0.2: shared `KingPopupSurface`/`KingPopupTheme`/`FitText` in `KingDialog.kt` (black pop-ups with white outline, one-line titles/buttons); new Exit App? text; native page prompts styled in `PagePrompts.stylePopup`. Not compiled or tested on device.
- v3.0.1: `SplashOverlay.kt` redesigned (no box; globe + crown as separate vectors `king_logo_globe`/`king_logo_crown`); system splash icon is `king_logo_light`. Not compiled or tested on device.
- v3.0: engine chip only on start page/BTM page (+ `engineChipEverywhere` setting), `SettingsNav.openGroup` for "Search settings", BTM label clear in `onValueChange`. Not compiled or tested on device.
- Build fix (2.1.34): `safe()` helper added to `PagePrompts.kt`; `ime` import in `BrowserScreen.kt`. Not compiled or tested on device.
- BTM label (2.1.33): address bar label `Bookmark Tab Manager`, cleared on focus (`BrowserScreen.kt` onFocusChanged). Not compiled or tested on device.
- Logo / Translate / logs (2.1.32): `KingMark` now shows `king_logo_light`/`king_logo_dark` vectors; `TabManager.translatePage` uses GeckoView `TranslationsController` (Google Translate fallback); proguard strips `Log.v/d/i` in release. Not compiled or tested on device.
- Exit (2.1.31): Back pressed while the "Exit App?" dialog shows calls `finish()` (BrowserScreen). Not compiled or tested on device.
- Icon (2.1.30): red crown in `drawable/ic_launcher_foreground.xml` (white + red path); store icon, feature graphic tile and `icon.png` redrawn. Not compiled or tested on device.
- QR scan (2.1.29): `MainActivity.startQrScan` (ZXing `ScanContract`), dialog in `BrowserScreen`, `qrScanButton` setting. Not compiled or tested on device.
- Welcome + menu (2.1.28): `WelcomeScreen`, `DefaultBrowser` (RoleManager), `BrowserMenuSheet` (ModalBottomSheet), engine picker and typed-text suggestion in `BrowserScreen`, start page redesign in `HomeContent`. Not compiled or tested on device.
- Fixes (2.1.27): `MainActivity` is `singleTask` so links from other apps (e.g. "Open in browser") reuse the one browser screen. Not compiled or tested on device.
- Fixes (2.1.26): `PagePrompts` (select drop-downs, date/time pickers, alert/confirm/prompt, HTTP auth), paint watchdog only after background (`paintedAtStop`), `imePadding` + `adjustResize`, tab swipe slide + label, multi-step undo. Not compiled or tested on device.
- Shell parity (2.1.25): `CustomTabActivity` light view (MainActivity forwards VIEW intents that carry the custom-tabs session extra; no `CustomTabsService`), `HomeShortcut` (pinned launcher shortcut), edge swipes + long-press Back list (`Tab.historyState`, `BackHistoryDialog`), `TabManager.enforceLiveCap` + `liveTabCap` (RAM-based or Settings). Not compiled or tested on device.
- Passwords (2.1.24): `PasswordStore` (SQLite + Keystore AES-GCM), `LoginAutofill` (GeckoView autocomplete delegate + prompts), `PasswordsScreen`; Secure DNS via `GeckoRuntimeSettings.setTrustedRecursiveResolverMode/Uri`, GPC via `setGlobalPrivacyControl`. Not compiled or tested on device.
