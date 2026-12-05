# King Browser

A lightweight, private Android browser under the TeamExyKings brand. Free forever, no ads, no subscription, no login required, no analytics or tracking in the browser itself. Google sign-in is available but entirely optional — see "Optional: Google Drive backup setup" below.

## Stack

- Kotlin, Jetpack Compose + Material3
- **GeckoView** (Mozilla) as the rendering engine — not the system WebView. This is a deliberate choice: WebView has no extension API at all, and GeckoView is the only option that gives King Browser real WebExtensions support (for BTM) without forking and maintaining a browser engine.
- MVVM with manual factories (no Hilt) — see `viewmodel/ViewModelFactory.kt`
- Room (bookmarks, history, downloads) + DataStore (settings)
- Navigation Compose, SplashScreen API
- Min SDK 29, Target SDK 36, AGP 8.9.1, Gradle 8.11.1

## Before you build

1. **BTM extension build.** BTM is already bundled in `app/src/main/assets/extensions/btm/` (manifest.json plus its scripts and assets) and installs as a built-in extension on first launch.
2. **Signing.** Add to your **user-level** `~/.gradle/gradle.properties` (not this project's `gradle.properties`):
   ```
   KINGBROWSER_UPLOAD_STORE_FILE=/absolute/path/to/your/keystore.jks
   KINGBROWSER_UPLOAD_STORE_PASSWORD=...
   KINGBROWSER_UPLOAD_KEY_ALIAS=...
   KINGBROWSER_UPLOAD_KEY_PASSWORD=...
   ```
3. **Gradle wrapper jar.** This zip doesn't include `gradle/wrapper/gradle-wrapper.jar` (binary file). Open the project in Android Studio and let it sync — Android Studio will fetch/regenerate the wrapper jar automatically. If you need it manually: `gradle wrapper --gradle-version 8.11.1`.
4. First sync will download GeckoView (~tens of MB per ABI) from Mozilla's Maven repo — make sure that's reachable.

## Optional: Google Drive backup setup

Drive backup is opt-in — the app builds and runs fully without this. "Sign in with Google" shows a readable error until the setup below is done (a SHA-1 mismatch reports "developer error").

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project (or reuse a TeamExyKings one).
2. Enable the **Google Drive API** (APIs & Services → Library).
3. Configure the **OAuth consent screen** — add the `.../auth/drive.file` scope (non-sensitive: the app only sees files it creates itself). While the app is in Testing, add your testers' Google accounts under **Test users**.
4. Under **Credentials → Create Credentials → OAuth client ID**, create **Android** clients for package `com.teamexykings.kingbrowser`, one per SHA-1:
   - your **debug** keystore (for local testing),
   - your **upload** keystore (`keytool -list -v -keystore <your-keystore>.jks -alias <your-alias>`),
   - the **Play App Signing** key (Play Console → Test and release → Setup → App signing → "App signing key certificate" SHA-1). Builds installed from Google Play are re-signed with this key, so this is the one that matters for testers.
   - No client ID goes in the code — Play Services matches package name + SHA-1.
5. No server involved. Backups are one file, `King_bookmarks.html`, in a `king_browser` folder in the user's Drive.

## Project layout

```
app/src/main/java/com/teamexykings/kingbrowser/
  engine/       GeckoEngine (runtime), Tab, TabManager — the browser core
  extensions/   ExtensionManager — bundles/installs BTM as a built-in WebExtension
  data/
    db/         Room entities + DAOs (bookmarks, history, downloads)
    repo/       Repositories wrapping the DAOs
    settings/   DataStore-backed settings repository
    backup/     Chrome/Firefox-compatible bookmarks.html import/export — also
                the backup format (King_bookmarks.html)
  drive/        Optional Google Sign-In + Drive backup/restore/delete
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

## Known gaps in this v1.0.8 build (expected — report anything beyond these)

- Extensions beyond BTM aren't supported yet (by design).
- Drive backup needs the Cloud Console setup above before "Sign in with Google" will succeed. It also uses Google's older GoogleSignIn library, which is deprecated but still works; migrating to Credential Manager + AuthorizationClient is planned.
- Backup is bookmarks only (King_bookmarks.html). Settings and history are not backed up. Restore adds missing bookmarks and never deletes existing ones.
- Bookmark folders are a flat label on each bookmark — no empty folders, no nesting. Importing nested folders flattens them to the innermost folder name.
- The bookmarks database changed in v1.0.3 without a real migration (`fallbackToDestructiveMigration()` — see `AppDatabase.kt`). Fine while in closed testing; bookmarks are wiped if the database version changes again.
- Camera/microphone/location: each request asks Allow/Block. Location answers are remembered per site (regular tabs only) and cleared via Clear browsing data → Site permissions; camera/microphone are asked every time. There is no per-site permission manager screen yet. File-upload pickers on web pages are not implemented.
- Tracking protection and HTTPS-only apply through GeckoView settings (Enhanced Tracking Protection level, HTTPS-only mode); they were written against the GeckoView API without a compile check in the build sandbox, so report any build error or no-op.
- The update-available check only works for builds installed from Google Play.
- The pull-down-to-reveal-tabs gesture opens as a simple overlay rather than tracking your finger continuously.
- The bundled BTM extension makes its own small network requests (install/update notice, favicons, optional weather/Pro licence) — documented in the Privacy Policy.

## Testing & reporting back

Build and test on your phone as usual — paste any errors/stack traces back and they'll get fixed in the next zip, which will again include this README, an updated CHANGELOG.md, and release notes for that version.
