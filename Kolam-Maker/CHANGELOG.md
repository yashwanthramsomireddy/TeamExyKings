# Changelog — Kolam Maker

## 1.2.0 (versionCode 3) — 1 January 2027

### Animated splash
- The app opens by drawing a kolam on the black floor, then fading the name in. Tap to skip.
- On Android 12 and newer the system splash icon animates too — the line draws itself on and
  the pulli dots fade in. Android 10 and 11 show the static icon, then the in-app animation.

### Kolam speciality, in seven languages
- Every starter pattern has an ⓘ button that opens its speciality: the shape it is built from,
  what that state's floor art is known for, how hard it is to copy, and whether it is coloured.
- **Read aloud** speaks it using the phone's own offline text-to-speech voice. No internet, no
  account, nothing sent anywhere. If a voice is not installed, the app says so and explains
  where to add it.
- Languages: English, Tamil, Telugu, Kannada, Malayalam, Hindi, Gujarati. Chosen in
  Settings › Language; it changes both the written text and the spoken voice.
- The app's own buttons and labels stay in English in this build.

### Pop-ups
- Every pop-up is pitch black with a white outline — dialogs, bottom sheets, the colour picker
  and the update prompt — in all five themes.

### Exit
- Double Back closes the app: the first Back opens the Exit App? dialog, a second Back exits.

### Other
- App name simplified to **Kolam Maker** everywhere: launcher, About, web pages and the Play
  listing title.
- Release signing now reads the `KOLAM-MAKER_UPLOAD_*` Gradle properties.
- Fixed the configuration failure in 1.1.0 where `java.util.Properties()` inside the `android`
  block collided with Gradle's own `java` extension.
