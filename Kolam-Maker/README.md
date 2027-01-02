# Kolam Maker

An offline kolam and rangoli designer for Android — rice-flour white lines on a pitch-black
floor. Draw along a pulli (dot) grid the way a kolam is set out, or draw freehand with radial
symmetry for a rangoli, then export a square PNG to your gallery.

A **TeamExyKings** app by **Yashwanth Ram Somireddy**.

- Package: `com.teamexykings.kolam`
- Version: **1.5.0** (versionCode 8)
- Min SDK 29 · Target SDK 36 · Kotlin 2.1.0 · AGP 8.9.1 · Gradle 8.11.1
- Free forever · no ads · no sign-in · no in-app purchases · no analytics or ad SDKs

---

## Features in 1.5.0

**A face kolam for every god**
- Ganesha, Lakshmi, Vishnu, Shiva, Krishna, Murugan, Durga, Saraswati, Hanuman and Surya
- The head in outline, the crown above it, the mark on the brow, and the halo or attribute worn
  on the head — the way a rangoli at the doorway draws them
- Symmetric line drawings from the app's own geometry; none traced from an image
- Seven designs per god now: six from symbols, one face. **140 patterns in all**

## Features in 1.4.0

**130 starter patterns**
- 70 state-wise across 12 regions, 60 god-wise across 10 deities — six designs for each god
- 85 in colour, 45 in white; Easy 43 · Medium 49 · Complex 38
- No filled white panels anywhere — selected tabs, chips and pills are marked by a white outline on black, not a white fill

## Features in 1.3.0

**God-wise kolams**
- 60 devotional designs across Ganesha, Lakshmi, Vishnu, Shiva, Krishna, Murugan, Durga,
  Saraswati, Hanuman and Surya — six each
- Built from each deity's own symbols (modak, lotus, kalash, footprints, conch, chakra,
  trishul, damaru, bilva, flute, peacock feather, vel, veena, gada, sun rays). No deity is
  depicted, and the app says so above the list, in every speciality text and in the FAQ
- The pattern list has a By state / By god switch

**Starter patterns at 1.3.0**
- 70 state-wise across 12 regions, 30 god-wise across 10 deities
- 62 in colour, 38 in white; Easy 33 · Medium 39 · Complex 28

## Features in 1.2.0

**Animated opening**
- A kolam draws itself as the app opens, then the name fades in; tap to skip
- Android 12+ also animates the system splash icon (`avd_kolam_splash.xml`, `values-v31/`)

**Kolam speciality, in seven languages**
- ⓘ on any starter pattern opens what the design is and what that state's floor art is known for
- Read aloud speaks it with the phone's own offline voice — no internet, nothing sent anywhere
- English, Tamil, Telugu, Kannada, Malayalam, Hindi, Gujarati, chosen in Settings › Language
- The app's own buttons stay English in this build

**Pop-ups**
- Every dialog, bottom sheet and the colour picker is pitch black with a white outline, in all themes

**Exit**
- Double Back from home closes the app — first Back opens Exit App?, second exits

## Features in 1.1.0

**Draw along (the play button)**
- Replays a design line by line, dot to dot, slowly enough to copy on the floor as it draws
- The next pulli dot is ringed just before the line reaches it; a white tip shows the pen
- Play/pause, restart, previous line, next line, draggable progress, four speeds (0.5×–2×)
- "Line 7 of 42 · dot 3 of 5" counter, and dots can be hidden
- Screen stays awake while the player is open — session only, never saved
- Opens from the editor toolbar, a saved design's menu, or a starter pattern's play badge

**AI-generated starter patterns (62 at 1.1.0, 100 now)**
- Grouped by state: Tamil Nadu, Andhra Pradesh, Karnataka, Kerala, Maharashtra, West Bengal,
  Bihar, Odisha, Rajasthan, Gujarat, Punjab, plus Modern
- Tagged Easy / Medium / Complex, with region and difficulty filters
- Coloured where the tradition is coloured (pookalam, muggu, mandana, festival rangoli) and
  white where it is white (pulli kolam, alpana, jhoti)



**Dot-grid mode**
- Square and diamond pulli layouts, 3×3 up to 21×21
- Straight and curved connections that snap to the nearest dot
- Dots can be hidden at any time, and are left out of the export by default

**Symmetry**
- None, mirror ↔, mirror ↕, mirror ✛, 4-way and 8-way rotational in dot-grid mode
- 6, 8 and 12-fold radial in freehand mode
- Symmetry is stored per stroke, so one design can mix several

**Freehand rangoli mode**
- Brush with a size slider, a 12-colour rangoli palette and an HSV custom colour picker
- Fill tool for closed shapes, optional glow, stroke eraser

**Projects**
- Auto-save while you draw, plus rename, duplicate, delete and draw-along

**Export**
- PNG at 1080 or 2048 square, on black, white or transparent
- Saved to `Pictures/Kolam Maker` through MediaStore — no storage permission
- Share straight from the export sheet

**App**
- Pitch Black (default), Dark, White, System and custom themes with an accent picker
- About, FAQ with search, full changelog, credits, support email, rate, share, more apps
- Update check on launch through Google Play In-App Updates
- Backup and restore every project as one JSON file through the system file picker

---

## Architecture

Native Kotlin, Jetpack Compose, Material 3, MVVM with manual ViewModel factories — no DI
framework.

```
app/src/main/java/com/teamexykings/kolam/
├─ KolamApp.kt             Application + Graph (manual service locator)
├─ MainActivity.kt         Splash, theme host, Navigation Compose graph
├─ model/Models.kt         Pt, Stroke, KolamDoc, enums, palette
├─ engine/
│   ├─ Geometry.kt         Dot grids, Catmull-Rom smoothing, symmetry, flattening, hit test
│   ├─ Patterns.kt         140 AI-generated designs by region, deity and difficulty
│   ├─ Playback.kt         Draw-along plan: line lengths, dot stops, partial path walking
│   └─ Exporter.kt         Bitmap render + MediaStore save + share
├─ data/
│   ├─ Database.kt         Room entity, DAO, database
│   ├─ ProjectRepository.kt  CRUD, JSON backup/restore
│   └─ SettingsRepository.kt DataStore preferences
├─ vm/ViewModels.kt        Home, Editor, Settings view models + factories
├─ content/
│   ├─ Content.kt         ChangelogHistory, FAQ, Credits
│   └─ Speciality.kt      AppLanguage (7), Motif, language packs, describe()
├─ util/                   AppInfo (support email, share, links), PlayUpdate, BackupIo, Speech
└─ ui/
    ├─ theme/Theme.kt      Pitch black / dark / white / system / custom schemes
    ├─ common/Common.kt    Top bar, About pill buttons, dialogs, colour picker
    ├─ home/HomeScreen.kt
    ├─ editor/             EditorScreen, KolamCanvas, EditorPanels, PatternPicker, PlaybackScreen
    ├─ splash/SplashScreen.kt  Animated opening
    ├─ settings/SettingsScreen.kt
    └─ about/              AboutScreen, CreditsScreen, FaqScreen, ChangelogScreen
```

### Why the geometry is normalised

Every point is stored in 0..1 space. The on-screen canvas and the PNG exporter run the *same*
`Geometry.flatten()` output, so a design can never look different once exported, and a 2048 px
export is as sharp as the phone preview.

### Why fill is a closed-shape fill

The fill tool closes the path you draw and fills it, instead of flood-filling pixels. That keeps
a design a list of editable strokes: undo stays exact, symmetry still applies to a filled shape,
and export is resolution-independent. A raster paint-bucket would force a pixel layer and break
all three.

---

## Building

1. Open the project folder in Android Studio (Ladybug or newer).
2. Let Gradle sync — it downloads Gradle 8.11.1 through the wrapper.
3. Run on a device with Android 10 (API 29) or newer.

`gradle/wrapper/gradle-wrapper.jar` is not in this zip. Android Studio regenerates it on the
first sync; from a terminal with Gradle installed you can also run `gradle wrapper`.

### Release signing

`app/build.gradle.kts` reads four Gradle properties:

```properties
KOLAM-MAKER_UPLOAD_STORE_FILE=C:/Users/Yash/Downloads/Kolam-Maker/docs/keystore/upload.jks
KOLAM-MAKER_UPLOAD_STORE_PASSWORD=…
KOLAM-MAKER_UPLOAD_KEY_ALIAS=…
KOLAM-MAKER_UPLOAD_KEY_PASSWORD=…
```

Keep them in `~/.gradle/gradle.properties` (on Windows,
`C:\Users\<you>\.gradle\gradle.properties`) rather than in the project. That file sits outside
the project, so a source zip can never overwrite it and the passwords never reach a repo;
Gradle merges it with the project's own `gradle.properties` automatically.

The property names contain a hyphen, so the build reads them with `findProperty()` — they
cannot be referenced as Kotlin identifiers. If any is missing or the keystore is not found, the
release build stays unsigned with a warning instead of failing.

R8 is on for release with `isMinifyEnabled` and `isShrinkResources`.

---

## Permissions

The app declares **no permissions of its own** — no INTERNET, no storage.

The Google Play In-App Updates library merges `INTERNET` and `ACCESS_NETWORK_STATE` into the
final manifest. That network access belongs to Google Play Services and is used only to ask Play
whether a newer version of the app exists. This is stated in `privacy-policy.html` and in the
in-app FAQ rather than being hidden.

---

## Web pages

Flat at the project root, ready to publish under `teamexykings.in/Kolam-Maker/`:

`index.html` · `privacy-policy.html` · `terms-of-service.html` · `child-data-notice.html` ·
`cookies-notice.html`

## Store assets

`docs/store-assets/` holds the Play listing images, and `docs/PLAY_STORE_LISTING.md` holds the
title, short description, full description and the "What's new" text for this build.

---

## Originality and the AI-generated label

No stroke, pattern or artwork in this app is traced or copied from a kolam book, a website or
another app. All 140 starter designs are **AI-generated**: produced by the parametric maths in
`engine/Patterns.kt` — petals, star polygons, loops, lattices, spirals and rings placed by
formula. The icon, palette and all graphics were drawn for TeamExyKings.

The state name on a design says which **style family** it takes after — that region's grid
habits, motifs and colours — not that it is an authentic or canonical example of that tradition.
That is stated in four places so it can't be missed: the notice above the pattern list
(`Patterns.NOTICE`), the FAQ, the credits screen, and the Play listing plus the web pages.

### How the draw-along replay works

`Playback.plan()` flattens the document through the same `Geometry.flatten()` the exporter uses,
measures each line, and records which grid dots each line passes through. `frameAt(progress)`
then walks that many units along the lines and returns completed paths, a partial path, the pen
point and the next dot. Because it replays the stored geometry rather than a recording, it works
on any design — one you drew, one you imported from a backup, or a starter pattern.
