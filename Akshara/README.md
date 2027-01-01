# Akshara - Kids Learning Games

One free Android app for ages 3 to 8, with five modules: letter tracing in four languages,
Learn the Clock, Tables and Math, Animals, and Rewards.

- **Package** `com.teamexykings.akshara`
- **Version** 1.0.0 (versionCode 1)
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

**Letter tracing.** English A-Z and a-z, numbers 0-20, Tamil vowels and consonants, Telugu
vowels and consonants, Hindi swar and vyanjan. The guide is the glyph's own outline, pulled
from the font at runtime with `Paint.getTextPath`, so there is no per-letter artwork to draw
and any script the typeface covers works. Scoring combines coverage of the outline with how
much of the child's ink landed on the letter, then applies a leniency multiplier. No
stroke-order animation in v1.

**Learn the Clock.** A Canvas clock face with draggable hands. Play, "Set the time" and
"Match it" modes across four levels (o'clock, half past, quarter, five minutes).

**Tables and Math.** Tables 1-20 to read and hear, a practice quiz on a chosen table, a
sixty-second timed round, and add/subtract within 20.

**Animals.** 25 animals named in all four languages. Pictures are emoji drawn by the device's
own system font. Sounds are optional (see below).

**Rewards.** Stars from every activity unlock 12 stickers, each drawn from Compose Canvas
primitives in `features/rewards/StickerArt.kt`.

## Policies this build follows

- Free forever: no ads, no sign-in, no analytics or ad SDK, no in-app purchases.
- No permission is declared by the app. `android.permission.INTERNET` is merged in by the
  Google Play in-app update library; the privacy policy and the FAQ both say so plainly.
- Data stays on the device. Cloud backup and device-to-device transfer are switched off in
  `res/xml/data_extraction_rules.xml`; progress moves phones only through the manual JSON
  export/import in Settings, via the system file picker, with no storage permission.
- Google Play Families: a parental gate (a multiplication question, no off switch) stands in
  front of the support email, every web link, Rate us, More apps and the Play update flow.
- R8 on in release: `isMinifyEnabled`, `isShrinkResources`, `proguard-android-optimize.txt`.

## Fonts (optional, read this before the first build)

Tracing works with no font files bundled: `GlyphFonts` falls back to the platform typeface,
which carries Tamil, Telugu and Devanagari on every supported Android version. To pin the
exact shapes across devices, drop the OFL Noto files into `app/src/main/assets/fonts/`. See
`docs/FONTS.md` for the four file names.

## Animal sounds (optional)

`app/src/main/assets/animals/` is empty. Drop CC0 clips in as `<key>.mp3` (`cat.mp3`,
`dog.mp3`, ...) using the keys in `features/animals/AnimalData.kt`. Where a clip is missing
the app speaks the animal's name instead, so nothing breaks. Log every clip you add in
`docs/asset-licenses.md`.

## Before release

1. **Native-speaker review** of the Tamil, Telugu and Hindi letters and animal names. This is
   outstanding and should not ship without it.
2. Confirm the Play Console target-audience and content questionnaire answers (ages 3-8,
   Families programme, no ads, no data collection).
3. Drop `docs/keystore.properties` next to the keystore to enable release signing, or sign
   from Android Studio. The build works unsigned without it.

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
│       │   ├── core/          data, speech, update, util
│       │   ├── features/      tracing, clock, math, animals, rewards
│       │   └── ui/            theme, components, home, about, faq, settings, nav
│       └── res/
├── docs/
│   ├── asset-licenses.md      shown in the app under Credits
│   ├── FONTS.md
│   ├── PLAY_STORE_LISTING.md  title, short and full description, what's new
│   └── store-assets/          icon, feature graphic, screenshots, social cards
├── index.html                 the five web pages, flat at the project root
├── privacy-policy.html
├── terms-of-service.html
├── child-data-notice.html
├── cookies-notice.html
├── CHANGELOG.md
└── RELEASE_NOTES_1.0.0.md
```
