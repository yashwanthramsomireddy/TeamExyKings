# What to Cook

An offline Android app that settles the daily question — *what should we cook today?*
Shuffle a dish, hold a family vote, or plan the whole week.

**Package:** `com.teamexykings.whattocook`
**Version:** 1.2.0 (versionCode 3)
**Brand:** TeamExyKings · Yashwanth Ram Somireddy

---

## What it does

| Feature | Notes |
|---|---|
| Dish library | 494 everyday dishes across South, North, East and West India, Indo-Chinese and Western cooking, tagged by cuisine, meal, diet and effort. Add, edit, hide or delete any of them. |
| Methods | 50 built-in methods (serves, timing, ingredients, numbered steps, a tip), written from scratch for this app. Users can write their own for any dish or edit a built-in one. |
| Read aloud | Step-by-step hands-free playback via the system `TextToSpeech` engine, with repeat, back, next, stop, auto-advance and tap-to-jump. |
| Share a dish | Name, tags and full method as plain text, from the recipe screen, the pick result, the vote winner or the dish list menu. |
| Pick for me | Shuffle animation that honours the cuisine, meal, diet and effort filters and skips anything cooked in the last *N* days. |
| Family vote | Pass the phone around, each person picks up to 3, the top dish wins. Local only, no accounts. |
| Weekly planner | Mon–Sun with breakfast / lunch / snack / dinner slots, plus auto-fill. |
| Cooked history | Drives the "skip recent" rule and flags anything cooked twice in 30 days. |
| Share | Day or week menu as plain text through the system share sheet. |
| Backup | Export / import everything as one JSON file via the system file picker. |
| Themes | Pitch Black (default), Dark, White, System, Custom + accent picker. Popups and bottom sheets use the same background with a light outline. |

**On the recipes.** Every built-in method was written from scratch for this app. Nothing is copied from any cookbook, blog or video, which is why there is no credits list. The `AboutRecipesScreen` says this to users in plain words, and the same statement appears on the website, in the Play description and in the FAQ. Keep it that way.

---

## Stack

- Kotlin 2.1.0, Jetpack Compose, Material 3
- MVVM with manual `ViewModelProvider.Factory` (no Hilt)
- Room for data, DataStore Preferences for settings
- Navigation Compose, AndroidX SplashScreen
- kotlinx.serialization for the backup file
- Google Play In-App Updates
- minSdk 29 · targetSdk 36 · compileSdk 36 · AGP 8.9.1 · Gradle 8.11.1 · JDK 17

---

## Project layout

```
build.gradle.kts              settings.gradle.kts      gradle.properties
gradle/libs.versions.toml     gradle/wrapper/
index.html  privacy-policy.html  terms-of-service.html
child-data-notice.html        cookies-notice.html
README.md  CHANGELOG.md  RELEASE_NOTES_1.2.0.md  STORE_LISTING.md
docs/store-assets/            ← Play listing images
app/
  build.gradle.kts  proguard-rules.pro
  src/main/AndroidManifest.xml
  src/main/res/                 icons, themes, colours
  src/main/java/com/teamexykings/whattocook/
      MainActivity.kt  WhatToCookApp.kt
      model/Tags.kt                         Cuisine / Meal / Diet / Effort
      data/DishSeed.kt                      the 494 starter dishes
      data/RecipeSeed.kt                    the 50 built-in methods, keyed by dish name
      model/Recipe.kt                       recipe model, share text, spoken parts
      speech/Speaker.kt                     TextToSpeech wrapper for read aloud
      data/SettingsStore.kt                 DataStore
      data/BackupManager.kt                 JSON export / import
      data/local/                           Room: AppDatabase, Daos, Entities
      data/repo/CookRepository.kt           pick logic, planner, history
      ui/CookViewModel.kt                   shared screen state
      ui/nav/AppNav.kt                      routes + bottom bar
      ui/common/                            top bar, chips, filters, dish picker, AppDialog
      ui/onboarding/ ui/home/ ui/pick/ ui/vote/
      ui/library/ ui/planner/ ui/history/
      ui/recipe/                            recipe screen, editor, About the recipes
      ui/settings/ ui/about/ ui/faq/
      update/UpdateManager.kt               Play in-app updates
      util/                                 dates, links, support email, menu text
```

---

## Building

1. Open the project folder in Android Studio and let it sync.
   The Gradle wrapper JAR is not in this zip — Android Studio provisions it on first sync.
   From a terminal you can instead run `gradle wrapper --gradle-version 8.11.1` once.
2. `./gradlew assembleDebug` for a test build, `./gradlew bundleRelease` for the Play bundle.

### Release signing

Read from `gradle.properties`, which is **deliberately not in the zip** so your keystore
passwords are never overwritten. The four keys it expects:

```
WHAT-TO-COOK_UPLOAD_STORE_FILE=C:/Users/Yash/Downloads/What-to-Cook/docs/keystore/upload.jks
WHAT-TO-COOK_UPLOAD_STORE_PASSWORD=...
WHAT-TO-COOK_UPLOAD_KEY_ALIAS=...
WHAT-TO-COOK_UPLOAD_KEY_PASSWORD=...
```

If any key is missing or the keystore file is not at that path, release builds stay
unsigned and Android Studio's *Generate Signed App Bundle* flow is used instead. The build
never fails just because signing is not set up.

`.gitignore` ignores stray `.jks` files but keeps `docs/keystore/` tracked, so the upload
key stays in the private repo alongside the project.

---

## Permissions

The app declares **no** permissions of its own.

`android.permission.INTERNET` appears in the merged manifest because the Google Play
In-App Update library is bundled. Play services performs the update check; the app itself
opens no connections. This is stated accurately in the privacy policy and the FAQ.

Read aloud uses `android.speech.tts.TextToSpeech`, which needs no permission and no
microphone. The app hands text to whichever engine the phone has; some engines are fully
offline, others are not, and the privacy policy says so rather than claiming otherwise.

---

## Web pages

The five HTML files sit flat at the project root and are written to be accurate to this
build. They are currently written for **`teamexykings.in/whattocook/`** — that path appears in
`util/AppLinks.kt` (`WEBSITE`, `PRIVACY_POLICY`, `TERMS`). Change it in that one file if you
host the pages under a different folder name.

---

## Things to keep in sync on every build

- `versionCode` and `versionName` in `app/build.gradle.kts`
- Room `version` in `AppDatabase.kt` plus a `Migration` whenever an entity changes
- `RecipeSeed` keys must exactly match `DishSeed` names, or the method never appears
- `ChangelogHistory` in `ui/about/ChangelogHistory.kt` (full history, never trimmed)
- `CHANGELOG.md` (latest version only)
- `RELEASE_NOTES_<version>.md` and the Play "What's new" text in `STORE_LISTING.md`
- The five HTML pages, the Play description and the in-app FAQ, if features changed
