# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.18.0] — 2027-01-02

**versionCode 93 · versionName 3.18.0 · wear versionCode 1093**

### Added

- **Start and End boxes beside the ringtone range slider.** A slider is
  quick but not exact — on a three-minute track a pixel is worth about half
  a second, so picking the bar a chorus starts on means landing near it
  rather than on it. The boxes take `1:10` and also a bare `65`, because a
  number keypad does not always offer a colon.

  Each box holds its own text while it has focus rather than being redrawn
  from the range on every keystroke. Reformatting as you type is what makes
  a field impossible to edit: delete the `3` from `0:36` and a
  value-driven field would put back `0:06` before the next key landed. A
  half-typed `1:` is ignored until it becomes a time, and `1:5` is rejected
  too — accepting it would jump the handle to 0:05 in the middle of typing
  0:50.

### Fixed

- **"Volume" was drawn as "Volu / me" on a 360 dp phone.** Six chips sit in
  that row, and with 14 dp of padding a side they asked for more width than
  an S22 has. `Arrangement.SpaceEvenly` measures each child at the width it
  asks for and spreads the *leftover* between them — so with no leftover
  there is nothing to spread and the children get squeezed instead. The
  384 dp S22 Ultra had the room, which is why it only ever showed on the
  smaller phone.

  Each chip now takes an equal sixth of the row through `weight(1f)`,
  padding is 6 dp a side, and every label is capped at one line with an
  ellipsis. Label length no longer enters into the arithmetic.

- **Opening the volume slider pushed the play controls into the navigation
  bar.** Now playing is one column with no scrolling; the volume row is
  inserted above the transport controls, and the weighted spacers that are
  meant to give way are already at nothing on a 360×780 dp screen before it
  opens. The fixed gaps now shrink by 22% while the row is open, which is
  about what the row and its padding cost.

## [3.17.9] — 2026-12-31

**versionCode 92 · versionName 3.17.9 · wear versionCode 1092**

### Fixed

- **The app froze while a trimmed ringtone was being saved.** A hang report
  from an S22 Ultra on Android 16 caught the main thread six seconds deep
  inside `MediaCodec.dequeueOutputBuffer`, with `dispatchTouchEvent` and the
  dialog still on the stack beneath it. `applyRingtone` was being called
  straight from the Set button's `onClick`, so a touch event ran an entire
  decode-and-encode pass before it returned. Six seconds past the ANR
  threshold, and the longer the chosen section the likelier it got.

  The work now runs on `Dispatchers.IO` and the button reads *Saving…*
  while it does.

  The dialog stays up and refuses to be dismissed until the write
  finishes — back and taps outside included. That is not only manners: the
  coroutine lives in the composition's scope, so letting the dialog close
  would cancel the write part way and leave a half-written file in the
  user's Ringtones folder.

  Worth noting against 3.17.8: that release removed the audio loss in the
  same loop, which means it does *more* work than 3.17.7 did, not less. It
  would have made this hang more likely rather than less.

### Checked, not changed

- Every other user of `MediaCodec`, `MediaMuxer` and
  `MediaMetadataRetriever` was audited for the same fault. The watch
  artwork decode in `PlaybackService` already wraps itself in
  `withContext(Dispatchers.IO)`, and the ringtone preview already uses
  `prepareAsync`. The Set button was the only main-thread codec call in the
  app.

## [3.17.8] — 2026-12-30

**versionCode 91 · versionName 3.17.8 · wear versionCode 1091**

### Fixed

- **A trimmed ringtone played about 1.5× too fast.** Two separate paths in
  the decode-and-encode loop were throwing decoded audio away, so the clip
  held less sound than the span it claimed and the same seconds were
  squeezed into a shorter file.

  The first was a size mismatch. A decoder frame and an encoder input
  buffer are not the same size — an MP3 frame decodes to 1152 samples where
  AAC takes 1024 — and the loop copied `min(decoded, room)` and dropped the
  remainder: a steady 12% loss on every MP3.

  The second was worse because it was intermittent. If `dequeueInputBuffer`
  found no free encoder buffer at that instant, the whole decoded frame was
  released unused, with no retry. A fast decoder against a busy encoder
  loses a great deal that way, and how much depends on the device — which
  is why the speed-up was not a tidy ratio and why it would have behaved
  differently on different phones.

  Decoded audio is now copied into a holding buffer before the decoder's
  buffer is returned, fed across as many encoder buffers as it takes, and a
  new decoder frame is only collected once the last one is spent. End of
  stream is queued only after every byte has been handed over. Timestamps
  are counted from the audio actually submitted rather than from the
  decoder's clock, so they stay right even if anything ever is dropped
  again.

### Changed

- **Moving a handle restarts the preview from the new start.** Dragging the
  start handle and going on hearing the old section is the opposite of what
  the control is for. The restart waits until the handle has been still for
  a moment — a `RangeSlider` reports every step of a drag, and restarting a
  `MediaPlayer` on each one would be a stutter rather than a preview.

## [3.17.7] — 2026-12-29

**versionCode 90 · versionName 3.17.7 · wear versionCode 1090**

### Changed

- **Set as ringtone opens on the section picker.** The picker, the range
  slider and the preview were all already there, behind a switch that
  started on "Whole track" — so the dialog said *Whole track*, people
  pressed Set, and the phone rang with the intro. The switch now starts the
  other way round. "Use the whole track" is still one tap away for the rare
  case that wants it.

- **The trimmed clip is saved to Download/King Player.** Two copies are
  filed from one cut:

  - the **ringtone** in `Ringtones/King Player`, because that is where
    Android decides a file *is* a ringtone — `IS_RINGTONE` is derived from
    the folder on modern versions, and a clip filed anywhere else can set
    correctly from inside the app and still be missing from the system's
    own ringtone list, or from whichever list the phone's maker puts in its
    place;
  - the **keepsake** in `Download/King Player`, which is the copy the user
    can actually find, keep and send on. `Ringtones/` is a folder most file
    managers bury.

  The cut runs once into a temporary file and both copies are written from
  it, so there is no second decode-and-encode pass for a file that would be
  byte-for-byte the same. A failure on the Download copy is swallowed: a
  full disk or an OEM that guards `Download/` must not cost the user their
  ringtone.

  The confirmation message now says where the clip went, because a file
  saved somewhere the user was not told about is a file they will never
  find again.

## [3.17.6] — 2026-12-28

**versionCode 89 · versionName 3.17.6 · wear versionCode 1089**

### Fixed

- **The play button on headphones did nothing when the app was open but
  idle.** Resuming from a cold start already worked: a button press revives
  the service, Media3 asks `onPlaybackResumption` what to resume, and the
  last queue comes back.

  The gap was the warm case. Opening King Player connects a controller,
  which starts the service and creates the session, so from that moment
  there is a live session holding an **empty** player. A press on the
  headset then routes straight through to `play()`, ExoPlayer has no items,
  and nothing happens — and `onPlaybackResumption` is never consulted,
  because Media3 asks it only when a button revives a session that was
  *gone*, not when a live one is merely empty. So the button worked after a
  reboot and stopped working once you had opened the app.

  `WrapNavigationPlayer` now catches a play against an empty queue and
  restores the last queue and position instead, through the same code
  `onPlaybackResumption` uses — the logic is shared rather than written
  twice, so the two routes cannot drift apart. `setPlayWhenReady(true)` is
  caught as well as `play()`, since some remotes send a combined
  play/pause that arrives by the other path. A flag guards against the
  double tap some headsets send starting two restores at once.

  This is the same fault the watch had in 3.16.4, in a different place.

## [3.17.5] — 2026-12-28

**versionCode 88 · versionName 3.17.5 · wear versionCode 1088**

### Fixed

- **A video opened from another app started in the music player.** Reported
  against a clip exported by King Reel and opened straight from its share
  sheet: King Player came up on Now Playing with sound, no picture and a
  blank cover.

  Three faults, stacked. `AppIntents.parse` took only the action and the
  URI and **dropped the MIME type**, so the one piece of information that
  settles the question was thrown away at the door. `openUri` then searched
  the songs first and the videos second, with a loose `endsWith` match that
  let a track claim a file merely for sharing the end of its path. And the
  fallback for anything the library did not hold played it as audio
  unconditionally — which is every file another app has just written,
  because MediaStore has not indexed it yet.

  The type now travels with the request (falling back to
  `Intent.resolveType`, then to the file extension, for senders that omit
  it), decides which half of the library is searched, and decides which
  player gets the file when neither half has it.

- **A video the scan has not seen now plays anyway.** It gets a stand-in
  library entry built from the URI — name, size and type through
  `ContentResolver`, so it works for any provider, not just MediaStore —
  which is enough for the video player to open it. Duration and frame size
  are left to the player, which reports both as soon as the file is open.
  Deleting is not offered for such a file: there is no MediaStore row to
  delete, and the grant that arrived with the intent is to read it.

## [3.17.4] — 2026-12-28

**versionCode 87 · versionName 3.17.4 · wear versionCode 1087**

### Changed

- **The exit prompt is now two buttons.** "Exit App?" / "Are you sure you
  want to close the application?" / *No, Stay* · *Yes, Exit*. Back twice
  still closes the app, and the second press does exactly what "Yes, Exit"
  does.

- **"Run in background" has been removed** from that prompt. Pressing Home
  or swiping the app away does the same thing — the foreground service and
  its notification keep playback and the queue alive either way — so the
  button was a shortcut to behaviour Android already provides, and dropping
  it is what lets two short labels replace three long ones. The FAQ now
  says this.

- **The dialog outline is more visible**, from 16% to 28% white over the
  panel colour. Still a hairline, no longer one you have to look for.

### Fixed

- **Menus were not King Player's popups at all.** All eight dropdown menus
  — the three-dot track and video menus, the sort menus, the skin and EQ
  preset pickers — went straight to Material, so they took their container
  from the page theme: on the white theme they were pale grey cards with no
  outline sitting next to black dialogs with hairlines. They now go through
  one `KingDropdownMenu` shell, with the same pitch-black panel, the same
  outline and the same corner as every dialog.

- **One dialog was also still Material's own** — the hide/show folder
  prompt in the video tab — with the same result. It now goes through
  `KingAlertDialog` like the rest.

- **Popups could be tinted with the accent colour.** `surfaceTint` was left
  at its default, which is `primary`, and Material lays that over a surface
  in proportion to the surface's tonal elevation; menus carry 3 dp of it as
  standard. A "pitch black" panel therefore came out a shade of the accent
  — the same fault that turned the watch blue in 3.17.1. The scheme now
  sets `surfaceTint` transparent, which fixes every surface at once
  including any added later, rather than each one passing
  `tonalElevation = 0.dp` and the next one forgetting.

- **No button label in the app can wrap any more.** Every label on a
  `TextButton` is capped at one line — 65 of them across 21 files — so a
  narrow screen or a raised font or display size can no longer break one
  mid-phrase. Body text and menu items still wrap, as they must.

## [3.17.3] — 2026-12-28

**versionCode 86 · versionName 3.17.3 · wear versionCode 1086**

### Fixed

- **A button in the exit prompt broke across two lines on some devices.**
  The platform caps a dialog's width at roughly 280–320 dp; after the
  panel's 22 dp side padding that leaves about 236–276 dp for the buttons,
  and the exit prompt is the app's only three-button dialog — *Run in
  background · Stay · Exit* needs close to 271 dp. It fit on a wide phone
  at the default font scale and missed on a narrower or denser screen, or
  on any device whose owner had raised the font or display size, and a
  plain `Row` answers a miss by squeezing its last-measured children until
  their labels wrap mid-phrase. The button row is a `FlowRow` now, so a
  whole button moves to a second line instead, and every label is capped
  at one line. Every dialog in the app goes through the same shell, so
  this holds for all of them and for longer labels in future.

### Changed

- **The cover behind the watch controls is blurred** on Wear OS 12 and
  above. What makes a cover hard to sit text on is its detail rather than
  its brightness, and a scrim heavy enough to bury detail also buries the
  colour worth showing; blurring removes the detail and keeps the colour,
  so the scrim over it drops from 0.34–0.62 to 0.22–0.50 and noticeably
  more of the artwork comes through. `RenderEffect` needs API 31, so
  watches below it keep the sharp cover and the original scrim rather than
  a sharp cover under a scrim tuned for a blurred one.

## [3.17.2] — 2026-12-25

**versionCode 85 · versionName 3.17.2**

### Fixed

- **The album art backdrop was all but invisible.** It was being dimmed
  twice — the image drawn at 0.55 alpha *and* a scrim over it at 0.62 to
  0.93 — and the two multiplied: about a fifth of the cover survived at the
  top and a twentieth at the bottom. The image is now drawn at full
  strength and the scrim alone does the dimming, at 0.34 to 0.62, lighter
  at the top where the title sits and heavier at the bottom where the small
  icon row stops being readable first.

- With the cover showing through at better than half strength, text can
  land on anything — a white sleeve, a busy photograph — and no single
  scrim value survives all of them. The title, artist and time readout now
  carry a zero-offset blurred shadow in the theme's own colour, which reads
  as a faint outline rather than a drop shadow and is invisible when the
  backdrop is off.

## [3.17.1] — 2026-12-25

**versionCode 84 · versionName 3.17.1**

### Added

- **The cover fills the watch screen**, behind the controls. Dimmed, then
  covered by a gradient built from the theme's own background colour —
  which is what keeps the controls legible. Album art is arbitrary, so a
  fixed overlay opacity that works over a dark sleeve fails over a white
  one; drawing the scrim from the theme means it dims towards white under
  the white theme instead of muddying it. Off switch in Settings.

  The small sleeve is dropped while the backdrop is on. The same picture
  twice is clutter, and the room it frees goes to the title.

- **A settings button** in the row on Now playing, replacing the long press
  on browse. A gesture nobody can see is a feature nobody finds. Five icons
  across a round screen means each is 26dp rather than 30.

- **Long titles scroll.** A watch is too narrow for most track names, and
  an ellipsis halfway through one tells you nothing.

### Fixed

- **Album art reached the watch only for tracks started from the watch's
  own browse list.** The publisher read the MediaItem's metadata, and only
  items resolved through the browse tree carry `artworkData` — items queued
  from the phone's own lists have their covers resolved lazily through
  `KingBitmapLoader` instead. So the same track had a cover when started one
  way and none when started the other. It now reads the file's embedded art
  through `EmbeddedArt`, the same cache the phone's own screens draw from,
  and falls back to the metadata only if that finds nothing.

  That bitmap comes from a shared cache, so it is deliberately not recycled
  after sending; freeing it would have taken the cover out from under Now
  playing on the phone.

- Artwork raised from 120px to 240px, since it is now a full-screen
  backdrop rather than a thumbnail.

## [3.17.0] — 2026-12-25

**versionCode 83 · versionName 3.17.0**

### Added

- **Settings on the watch**, reached by holding the list button on Now
  playing. Deliberately short: a watch is not where anyone wants to
  configure anything, and everything to do with playback already lives on
  the phone, where a second place to set it would only be a second place to
  get it wrong.

- **Two themes — pitch black and white — pitch black by default.** Same
  reasoning as the phone: on an OLED panel a true black pixel is a pixel
  switched off, and this is the screen most likely to be left on while
  something plays. White is for bright sunlight, where black can wash out.
  The white theme uses a darker tertiary grey than the black one, because a
  grey that reads as "quiet" on black is simply unreadable on white.

- **About on the watch** — version, brand, developer and contact. The
  phone's About carries licences, credits, a changelog and the privacy
  policy; none of that is readable on a watch and all of it is a tap away
  on the phone.

### Changed

- **The watch is actually black now.** Wear's Material fills a Chip or a
  Button with the theme's *primary* colour by default, so with an accent as
  primary a list of chips became a wall of solid blue and the black theme
  stopped looking black at all. Surfaces are painted from the surface
  colour, and the accent is kept for the few things that should catch the
  eye — the play button, the row you are on.

### Fixed

- **Album art on the watch vanished whenever the watch app was opened**,
  and came back only at the next track change.

  A DataItem replaces its predecessor whole, so anything left out is gone.
  Answering the watch's refresh published state with no artwork attached,
  which deleted it — and because the refresh is sent every time the watch
  app opens, the cover disappeared on opening. The publisher now keeps the
  bytes it last sent, a few kilobytes at 120 pixels square, and attaches
  them to every item, so each one is self-contained. A null artwork key now
  means "leave the artwork alone" rather than "there is none"; the empty
  string is how a track with no cover says so.

## [3.16.4] — 2026-12-25

**versionCode 82 · versionName 3.16.4**

### Added

- **Play from the watch starts the phone from cold.** Pressing play with an
  empty queue used to do nothing at all — no track loaded, nothing to
  resume, and the button failed silently. On a watch that is the whole
  interaction: you open it to start the music, not to find there is nothing
  to start. An empty queue is now read as "find me something", and the
  phone plays the most recently played tracks, or everything if there are
  none. The idle screen leads with a play button rather than only offering
  browse.

### Fixed

- **The watch could sit on "Asking your phone" forever**, with a song
  playing on the phone. Two causes, both in the same path:

  1. The watch read existing state with `wear://*/kingplayer/state`. The
     `*` is not a wildcard — it parses as a literal host and matches no
     node — so the read came back empty however much state the phone had
     written. The all-nodes form carries no authority at all, scheme and
     path only.
  2. Google Play services only delivers a DataItem whose bytes have
     changed. The `force` flag skipped King Player's own check but not
     that one, so answering a REFRESH while the same track played on
     produced an item identical to the one already synced: no change event,
     no reply, and the watch waited for something that was never coming.
     Every publish now carries a timestamp, so a forced publish is a real
     publish.

  The watch also stops waiting after four seconds and shows the controls
  instead. An honest "nothing playing" with a working play button beats a
  spinner that never resolves.

## [3.16.3] — 2026-12-25

**versionCode 81 · versionName 3.16.3**

### Added

- **Back twice to leave.** With "Exit King Player?" showing, another back
  press closes the app.

  The handler is composed inside the dialog rather than beside it. KingDialog
  is a real `Dialog`, so its window takes the back press and would otherwise
  route it to `onDismissRequest` — the dialog would close and two back
  presses would have achieved nothing. A `BackHandler` inside the dialog's
  own content takes it first.

  It does what the Exit button does, not something gentler. The gesture reads
  as "get me out", and a shortcut that quietly backgrounded the app while the
  button of the same name tore it down would be two meanings for one word.

### Fixed

- **The watch said "Looking for your phone" on a fresh install**, with the
  phone sitting beside it, until something had been played at least once.

  The watch decided it had a phone by whether a state message had arrived,
  and the phone only writes its state while the playback service is alive.
  Install both, open the watch, and there was simply nothing to read — the
  watch could not tell "no phone" from "phone here, nothing playing yet".
  That was the first thing a new user would have seen.

  Three changes: the watch now asks Play services for the node list, which
  answers the question actually being asked; it sends a `REFRESH` command on
  open; and the phone answers that from `PlayerBus` without connecting a
  `MediaBrowser`, so a watch opening never starts the playback service just
  to be told nothing is playing. The screen now has three states rather than
  two — looking for the phone, asking it, and what it said.

- **`:wear` would not compile.** `Modifier.combinedClickable`, used for the
  long press on the Now playing shortcut row, is still behind
  `ExperimentalFoundationApi`. The phone module opts in through
  `freeCompilerArgs` and the wear module did not, so the same call compiled
  in one and failed in the other. The wear module now carries the same
  opt-ins.

- **`:wear` would not sync.** `wear/build.gradle.kts` used `File()` in its
  signing block without `import java.io.File`, which is not one of Kotlin's
  default imports. The script failed to compile, so Gradle created the
  `:wear` project but never configured it — and Android Studio reported that
  as `Task 'prepareKotlinBuildScriptModel' not found in project ':wear'`,
  which says nothing about the real cause. `app/build.gradle.kts` has had the
  same import at the top all along.

### Store assets

- The feature graphic read "Free forever · No ads · No tracking". It now
  reads "**No internet**": a claim about what the app is able to do rather
  than about what it chooses not to do, and since 3.16.0 the manifest removes
  the permission outright rather than merely omitting it.
- Removed `docs/play-assets/store_desc.txt`, a second copy of the Play
  description that had drifted out of date — it still described neither the
  watch nor Scan device. `docs/store_desc.txt` is the only copy.

## [3.16.0] — 2026-12-24

**versionCode 78 · versionName 3.16.0 · adds the `:wear` module**

### Added

- **A Wear OS companion**, in a new `:wear` module. Play/pause, next,
  previous, repeat, shuffle, favourite, a progress bar, five browse tabs and
  About.

  It is a remote control, not a player. The phone holds the music and does
  the playing; the watch sends presses and draws what the phone reports. That
  is why it needs no media permission, no storage and no network — and why it
  works with whatever the phone is playing through, the car included. The
  watch never talks to the car: it tells the phone, and Android Auto is
  another view of the same playback.

  - **State** travels as a Data Layer DataItem, which Google Play services
    keeps in step and persists. A watch that was out of range or asleep still
    opens showing the right thing instead of blank.
  - **Commands** travel as messages, which are dropped if undelivered —
    correct here, since nobody wants a "pause" from ten minutes ago acted on
    when the watch reconnects.
  - **Position is not sent repeatedly.** The watch counts forward from the
    last reading it received, by its own clock. A message a second to animate
    a progress line would cost battery on both devices for a number that can
    be worked out.
  - **Artwork** is sent once per track at 120px, and only when the track
    changes.
  - **Browse** goes through a `MediaBrowser` onto the same library tree
    Android Auto uses, so the watch and the car cannot drift apart. The queue
    tab is the player's live timeline rather than a tree node, so tapping a
    row seeks within what is loaded instead of rebuilding the queue and
    losing your place in a shuffle.
  - Shuffle, repeat and favourite go through the session's existing custom
    commands rather than reaching past them into the player — which is what
    left the saved setting and the player disagreeing in the bug fixed in
    3.15.0.

### Changed

- **The phone manifest now refuses `INTERNET` and `ACCESS_NETWORK_STATE`
  outright**, with `tools:node="remove"`.

  Both the Play update check and the watch link work by talking to Google
  Play services over IPC; that process does the networking under its own
  permissions and ours needs none. But either library could begin merging
  the permission in some future version, and a permission arriving that way
  is silent — nobody reviews a dependency bump for it. This makes "no
  network access" a property of the build rather than a promise, so the
  store listing cannot quietly gain "has full network access" between
  releases.

### Packaging

- `:wear` is an independent application module sharing the phone's
  `applicationId`. It is **not** attached with `wearApp(project(":wear"))`:
  that is the Wear 1.x mechanism which embedded the watch APK inside the
  phone APK, it is deprecated, and AGP 9 removes it. Modern Wear OS wants
  the watch app built and uploaded as its own bundle onto a dedicated
  "Wear OS only" track under the same Play listing.

## [3.15.0] — 2026-12-24

**versionCode 77 · versionName 3.15.0**

### Added

- **Visual timing.** The spectrum is measured where the player hands samples
  to the audio sink, which is not where they are heard: the sink holds its own
  buffer, and over Bluetooth the headset or car stereo holds another after
  that. Published straight away the picture was right but early — a sixth of
  a second wired, noticeably more in a car — which reads as the visuals being
  out of time with the song.

  Analysed frames are now stamped with how many samples had gone past when
  they were produced, held in a pre-allocated ring, and published once old
  enough to match what the speaker is actually playing. The delay is a slider
  rather than a constant because the right number belongs to the device, not
  to us. Zero skips the ring entirely.

- **A source setting for the progress bar**, in Now playing visuals.
  *Live* draws the sound as it happens, *Track shape* draws the whole song,
  *Auto* is the previous behaviour. Holding the bar on Now playing opens the
  screen, which is how the shortcut chips above it already work — the bar was
  the one control there with settings and no way in.

  Live is the default. The bar had no setting before, and the result looked
  like a fault: the live spectrum stood in until the decoded shape arrived,
  so a track played for the first time animated and then stopped, and the
  same track played again never animated at all.

- **Scan device**, beside the layout button in the video tab. The library is
  whatever MediaStore holds, so a file Android has not indexed is invisible
  however many times the list is pulled down — refreshing cannot fix it, only
  a scan can. Walks the shared storage volumes and any SD card to a bounded
  depth, skips `.nomedia` folders, and offers the platform scanner everything
  the system decoders can open.

- **Hide a video folder** by holding it. The files are untouched; this only
  changes what is listed. A line at the top of the tab says how many are
  hidden and offers to show them, so a hidden folder cannot quietly become
  "my videos are missing".

### Changed

- The Music and Video tabs carry icons and pulse once when the app opens. As
  two words in a row they read as a heading rather than as something to press.

- The lyrics header no longer draws a background when the panel is inside Now
  playing. The fill exists to stop the Now playing bar printing through the
  full-screen sheet; in the panel there is nothing behind it to cover.

### Fixed

- **A single-track folder on "repeat this track" could start a different song
  by itself while the screen was locked.** Three causes, all of them the same
  mistake — repeat mode living in two places that could disagree:

  1. The player is built fresh whenever the service starts and ExoPlayer
     begins at `REPEAT_MODE_OFF`. Nothing put the saved mode back, so a
     service restart — which is exactly what happens with the screen locked
     and the UI long gone — silently dropped repeat and let the queue run on.
     The mode is now restored onto the player as it is created.
  2. The lock-screen repeat button cycled from the stored value rather than
     from what the player was doing, so once the two drifted a press jumped
     to a mode the user had just left. It now reads the player.
  3. `playQueue` applied `settings.value`, which is the built-in defaults
     until DataStore has emitted once — and the built-in repeat default is
     "repeat the queue". It now reads the stored value.

- **The transport row ran under the navigation bar on shorter phones.** Now
  playing is one column with no scrolling, so every fixed gap in it has to fit
  the shortest screen the app runs on, and it did not. The gaps now scale
  smoothly with screen height rather than snapping at some cut-off.

- The first play of a track no longer decodes it unless something is going to
  read the result.

## [3.14.1] — 2026-12-19

**versionCode 76 · versionName 3.14.1**

### Fixed

- Three compile errors in 3.14.0: `KingTextPrimary` does not exist in the
  theme — the name was invented from the pattern around `KingTextSecondary`
  and `KingTextTertiary` — and the video A–Z rail was aligned with
  `Alignment.CenterEnd` inside a `Column`, where `align` takes a horizontal
  alignment. The rail is now in a `Box`.

## [3.14.0] — 2026-12-19

**versionCode 75 · versionName 3.14.0**

### Added

- A grid view for track lists, three covers a row.
- The A–Z rail in the video tab.
- Four more progress handles: heart, star, chevrons and capsule.

### Fixed

- Picking "Custom image" for the handle now offers the image picker on the
  same screen, rather than three sections away under Player controls.

## [3.13.1] — 2026-12-18

**versionCode 74 · versionName 3.13.1**

### Added

- Multi-select in track lists, by holding a track.
- Move tracks between folders, one or many. The MediaStore row is updated in
  place, so the id, the tags, the play counts and the date added all survive
  and nothing is re-encoded.
- A magnifier on the A–Z rail: letters swell around the finger, because at
  10sp a fingertip covers four of them.

### Fixed

- Moving many tracks to the bin asked for consent once per file, and each
  request overwrote the last, so only the final deletion went through. One
  request now covers the batch.

## [3.13.0] — 2026-12-18

**versionCode 73 · versionName 3.13.0**

### Added

- **Swipe across the album art to change track.** Right to left for the next
  one, left to right for the previous.

  On the sleeve rather than the whole screen, for two reasons: the screen
  already carries a vertical drag to leave Now Playing, and a horizontal
  detector spanning everything would sit over the progress bar and the lyrics
  panel. The decision is made on release, like the pull-down above it — a
  track that changes under a finger still mid-swipe reads as a misfire. The
  threshold is deliberately generous, because the sleeve is also where a tap
  switches the visual and a short drag meant as a tap should not skip.

- **An EQ button in the shortcut row**, beside Volume — what a thumb reaches
  for in the same moment, since both are "this does not sound right"
  adjustments. It never lights up, because it opens a screen rather than
  toggling something.

- **Shortcut backgrounds are now a choice, and off by default.** The row used
  to draw a filled box behind every active chip, five of them directly under
  the album art and competing with it. Settings → Now Playing → Shortcut
  background offers Rounded, Circle, Box, Squircle, Diamond, Hexagon and Star.

  The polygon and star geometry lives in the model rather than the composable
  so it can be tested — a star drawn with the wrong angular offset lands on
  its side, and no compiler catches that. 26 tests cover the point counts,
  the bounds, the alternating radii and the rejected inputs.

- **A setting to keep the accent colour off the shortcut row.** Off by
  default. With it on, the active shortcut is picked out in white instead.

- **A line above the row** saying that holding a shortcut opens its settings.
  That has been true for several versions and nothing on screen said so —
  only the content description, which a sighted user never hears. It retires
  itself the first time you hold one.

- **A WAVE button on the classic deck**, beside EQ. The bottom wave had no
  control in that style at all: the only switch lives in the modern player's
  shortcut row, so anyone on the classic deck had to change style, turn it
  off and change back.

- **Video: a setting to make a sideways swipe change video.** Off by default,
  and it has to be a choice rather than an addition — see below.

### Fixed

- **The wave bar ignored the classic skin.** It is drawn above every screen,
  so it knew nothing about which player was showing: with the usual "Album
  Art (Auto)" theme, a Phosphor-green deck sat under a bar coloured from the
  sleeve. While the classic player is in front the skin's own accent wins.

### Notes

- **The video swipe had to be a choice, not an addition.** A sideways drag in
  the video player already scrubs the timeline. Adding swipe-to-change-video
  on top would have taken away a feature that is already advertised in
  Settings, so it is a toggle: off means scrub as before, on means change
  video. Double-tap still skips ten seconds either way.

### Verification

- All seven static checks clean, Kotlin parse clean, XML valid.
- 26 new unit tests on the shape geometry.
- Scope of `route` at the wave-bar call site checked by hand, since a parse
  check cannot see scope and the compiler is not available here.
