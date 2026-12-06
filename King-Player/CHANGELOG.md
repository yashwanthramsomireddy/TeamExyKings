# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.1.2] — 2026-12-06

**versionCode 45 · versionName 3.1.2**

### Fixed

- **Cover art missing in the notification shade and lock screen**, a 3.0.4
  regression. `ArtProvider` was applied to every media item including the
  session metadata, which is read by apps that never browse and so never get
  a URI grant; the provider is not exported, so SystemUI and Samsung's
  `com.ba.cp.controller` took a `SecurityException` 54 times in one capture.

  Browse rows keep the provider URI — resolved in the browsing app's process,
  where Android Auto holds a grant. Session metadata returns to the track's
  own URI, which is what `KingBitmapLoader` is designed around: embedded tag
  art per track, handed to Media3 as a bitmap, so outside consumers need no
  URI and no permission. Not MediaStore's album-art URI, which is the
  tempting fix and the one `KingBitmapLoader` exists to avoid — one picture
  per album, empty on many Android 10+ devices.

- **False hang reports.** The watchdog filed a 28,855ms block whose attached
  stack was the main thread sitting idle in `nativePollOnce` — a thread
  waiting for work, which would have answered the poke immediately. The cause
  was Android's cached-app freezer suspending a backgrounded process while
  the clock kept running. Reporting now requires three signals to agree: the
  watchdog's own sleep did not lose time, the stack is not idle at the top,
  and the app is visible. A genuine foreground hang is unaffected; 17 tests
  cover it, including the real 3.0.3 stack.

## [3.1.1] — 2026-12-06

**versionCode 44 · versionName 3.1.1**

3.1.0 did not compile and was never shipped. `android.os.Bundle` was used by
the new favourite button and never imported, which failed
`compileReleaseKotlin` with four errors — the
`'onCustomCommand' overrides nothing` one being a cascade, since an
unresolved parameter type cannot match the signature it overrides.

A static check was added to the build's own pre-package suite to catch this
class of error, which nothing previously could: the import linter only knew a
hand-maintained list of symbols, and the whole-tree Kotlin parse filters out
"Unresolved reference" because without the Android SDK on the classpath every
Android symbol is unresolved. The new check leans on the fact that Kotlin
auto-imports only `kotlin.*`, `java.lang` and the file's own package, so any
capitalised type that is neither imported, declared locally, nor a builtin is
a genuine error — no SDK needed. It was regression-tested by removing the
`Bundle` import again and confirming it reports it.

Everything below shipped as part of this version.

The car's browse screen is now configured from the phone, and two controls
that were missing from it have been put back.

### Added

- **Music tab arranging.** Settings → Music tabs gains arrows beside each
  tab. The order is stored by tab *name* rather than position, so it survives
  new tabs being inserted in a later version — 3.0 added Artists in the
  middle of the list and Most played at the end, and a stored position would
  quietly have meant a different tab after that update.

- **The car's browse root follows that arrangement.** A head unit shows the
  first three entries and hides the rest behind an overflow button, so the
  order is not cosmetic: it decides what is reachable in one tap while
  driving. The dialog marks which three reach the car.

  Changes propagate to a connected car within about a second, via
  `notifyChildrenChanged` on the root. Without that, moving a tab would not
  have reached the car until the next connection — on a drive where the phone
  stays plugged in, possibly the next day.

- **Artists, Recent and Most played in the browse tree.** Built in 3.0 but
  never exposed to Android Auto, which could only see Tracks, Albums,
  Playlists, Favourites and Folders. Artists are grouped on the folded name,
  matching the phone, so one oddly-cased tag does not list an artist twice.

- **Grid layout for albums and artists in the car**, via
  `EXTRAS_KEY_CONTENT_STYLE_BROWSABLE`. Tracks inside an album or artist are
  explicitly hinted as a list rather than inheriting the grid.

- **A favourite button on the car's playback screen**, as a `CommandButton`
  with Media3's semantic heart icon so the head unit draws it in the same
  weight as the buttons either side. Bundled drawables remain as the fallback
  for older browsers that read only a resource id.

  Shuffle and repeat were deliberately left out: `DEFAULT_PLAYER_COMMANDS` is
  `addAllCommands()`, so the car already draws them natively, and custom
  buttons would have duplicated the native pair.

### Fixed

- **Next and previous vanished at the end of a folder in the car.** A head
  unit builds its transport row from the commands the session reports, and
  ExoPlayer withdraws `COMMAND_SEEK_TO_NEXT` once nothing follows the current
  item with repeat off. On the phone that dims a button; in the car it removes
  it and the row reflows.

  Both commands are now always reported while the queue holds more than one
  track, through a `ForwardingPlayer` that wraps: next on the last track goes
  to the first, previous on the first goes to the last.

  Scoped so that playback behaviour is unchanged — reaching the end of a
  folder still stops rather than looping, because the wrap applies to a button
  the user pressed and not to auto-advance, and previous still restarts the
  current track when pressed a few seconds in. Applies on the phone too, since
  the phone's UI drives the same session.

### Changed

- The root, Recently played and Most played are excluded from the browse
  cache. All three now change independently of the song list, so a cache
  cleared only on rescan would have served a stale tab order or a stale
  recent list.
