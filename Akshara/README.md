# Akshara - Kids Learning Games

One free Android app for ages 3 to 8, with six modules: letter tracing in seven languages,
Learn the Clock, Tables and Math, Animals, Rhymes, and Rewards.

- **Package** `com.teamexykings.akshara`
- **Version** 1.1.0 (versionCode 2)
- **Brand** TeamExyKings, by Yashwanth Ram Somireddy
- **Repo** private

## Stack

Kotlin, Jetpack Compose, Material 3. MVVM with manual `ViewModelProvider.Factory` classes, no
Hilt. Room for progress, DataStore for settings, Navigation Compose, the SplashScreen API.

| Setting | Value |
| --- | --- |
| minSdk | 29 |
| targetSdk / compileSdk | 36 |
| AGP | 8.9.1 |
| Gradle | 8.11.1 |
| Kotlin | 2.1.20 |
| Java / JVM target | 17 |

Test device: Samsung S22 Ultra, plus the Oppo Reno10 5G and the Motorola handset.

## What's in each module

**Letter tracing.** Fifteen sets across seven languages: English A-Z and a-z, numbers 0-20,
and vowels plus consonants in Tamil, Telugu, Hindi, Kannada, Gujarati and Malayalam. The
guide is the glyph's own outline, pulled from the font at runtime with `Paint.getTextPath`,
so there is no per-letter artwork and any script the typeface covers works. Scoring combines
coverage of the outline with how much of the child's ink landed on the letter, then applies a
leniency multiplier. A passing trace is read aloud. **Check** scores without moving on;
**Next** scores, shows the stars earned, then advances. No stroke-order animation in v1.

**Rhymes.** Twenty-one short rhymes, three per language, every one written for Akshara. Tap a
line to hear it, or read the whole rhyme through with queued speech. A plain English gloss
sits under each line and toggles from the top bar. See the note on copyright below.

**Learn the Clock.** A Canvas clock face with draggable hands. Play, "Set the time" and
"Match it" modes across four levels (o'clock, half past, quarter, five minutes).

**Tables and Math.** Tables 1-20 to read and hear, a practice quiz on a chosen table, a
sixty-second timed round, and add/subtract within 20.

**Animals.** 55 animals in five groups, each named in all seven languages. Pictures are emoji
drawn by the device's own system font. Sounds are optional (see below).

**Rewards.** Stars from every activity unlock 12 stickers, each drawn from Compose Canvas
primitives in `features/rewards/StickerArt.kt`.

## Why the rhymes are original

Every rhyme in `features/rhymes/RhymeData.kt` was written for this app. None is traditional,
folk or adapted.

That is a deliberate call, not laziness. A great many of the children's rhymes people assume
are public-domain folk are in fact film songs still under copyright, especially in Tamil,
Telugu, Hindi and Malayalam. A children's app on Google Play is a bad place to be wrong about
that, and original verse cannot be taken down. If a genuinely public-domain rhyme is added
later, record its title, first publication and date in `docs/asset-licenses.md` first.

## Policies this build follows

- Free forever: no ads, no sign-in, no analytics or ad SDK, no in-app purchases.
- No permission is declared by the app. `android.permission.INTERNET` is merged in by the
  Google Play in-app update library; the privacy policy and the FAQ both say so plainly.
- Data stays on the device. Cloud backup and device-to-device transfer are switched off in
  `res/xml/data_extraction_rules.xml`; progress moves phones only through the manual JSON
  export/import in Settings, via the system file picker, with no storage permission.
- Google Play Families: a parental gate (a multiplication question, no off switch) stands in
  front of the support email, every web link, Rate us and the Play update flow.
  **"More TeamExyKings apps" is ungated by choice** — see `Gates.GATE_MORE_APPS` in
  `core/util/Links.kt`, and the note in `docs/PLAY_STORE_LISTING.md`.
- R8 on in release: `isMinifyEnabled`, `isShrinkResources`, `proguard-android-optimize.txt`.

## Release signing

The build reads four Gradle properties:

```
AKSHARA_UPLOAD_STORE_FILE=C:/Users/Yash/Downloads/Akshara/docs/keystore/upload.jks
AKSHARA_UPLOAD_STORE_PASSWORD=...
AKSHARA_UPLOAD_KEY_ALIAS=...
AKSHARA_UPLOAD_KEY_PASSWORD=...
```

Put the real values in **`C:\Users\Yash\.gradle\gradle.properties`**, not in the project's
own `gradle.properties`. Gradle reads the user-level file at a higher precedence, so
overwriting the project folder from a new source zip leaves your passwords alone. The copy in
the project file is a reminder with blank values. If any value is blank, or the `.jks` is not
at that path, the release build stays unsigned rather than failing. More in
`docs/keystore/README.md`.

## Fonts (optional, read this before the first build)

Tracing works with no font files bundled: `GlyphFonts` falls back to the platform typeface,
which carries all seven scripts on every supported Android version. To pin the exact shapes
across devices, drop the OFL Noto files into `app/src/main/assets/fonts/`. See
`docs/FONTS.md` for the seven file names; each script falls back independently, so you can
bundle only the ones you care about.

## Animal sounds (optional)

`app/src/main/assets/animals/` is empty. Drop CC0 clips in as `<key>.mp3` (`cat.mp3`,
`dog.mp3`, ...) using the keys in `features/animals/AnimalData.kt`. Where a clip is missing
the app speaks the animal's name instead, so nothing breaks. Log every clip you add in
`docs/asset-licenses.md`.

## Before release

1. **Native-speaker review** of all six non-English languages: the letters, the 55 animal
   names, and the eighteen non-English rhymes. This is the one real blocker.
2. Confirm the Play Console target-audience and content questionnaire answers (ages 3-8,
   Families programme, no ads, no data collection).
3. Decide whether to restore the parental gate on "More TeamExyKings apps" before submitting.
4. Put `upload.jks` in `docs/keystore/` and fill the four properties above.

## Build

```
./gradlew assembleDebug
./gradlew bundleRelease
```

The Gradle wrapper JAR is not in this zip. Open the project in Android Studio once and it is
regenerated, or run `gradle wrapper --gradle-version 8.11.1`.

## Layout

```
.
├── app/                       Android module
│   └── src/main/
│       ├── assets/            fonts/ and animals/ (both optional, see above)
│       ├── java/com/teamexykings/akshara/
│       │   ├── core/          data, lang, speech, update, util
│       │   ├── features/      tracing, clock, math, animals, rhymes, rewards
│       │   └── ui/            theme, components, home, about, faq, settings, nav
│       └── res/
├── docs/
│   ├── asset-licenses.md      shown in the app under Credits
│   ├── FONTS.md
│   ├── keystore/              put upload.jks here (not in the zip)
│   ├── PLAY_STORE_LISTING.md  title, short and full description, what's new
│   └── store-assets/          icon, feature graphic, screenshots, social cards
├── index.html                 the five web pages, flat at the project root
├── privacy-policy.html
├── terms-of-service.html
├── child-data-notice.html
├── cookies-notice.html
├── CHANGELOG.md
└── RELEASE_NOTES_1.1.0.md
```
