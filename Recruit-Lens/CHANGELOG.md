# RecruitLens — Changelog
TeamExyKings

---

## v2.13 (double Back exits; app version 3.1.5, versionCode 39)
- **Exit App?:** pressing the phone's Back button again while the "Exit App?" window is open now closes the app (same as Yes, Exit). `AppAlert` has a new `onBack` option; only the home screen's exit window uses it, every other popup still just closes on Back.
- **FAQ:** new entry "How do I close the app?"; the photo answer now says the phone may keep a temporary copy in the app's own cache until Android clears it.
- **Privacy Policy:** same photo-cache wording in section 3; "Last updated" is now 25 December 2026. Upload `privacy-policy.html` to the website.
- **Release check:** the production build is a release build (`bundleRelease`, not debuggable, signed with the upload key, `NODE_ENV=production`); `RL_TEST_BUILD` is empty so no "test build" label shows. No code change needed.
- **Build memory (fix):** the 3.1.5 build stopped in `lintVitalAnalyzeRelease` with `OutOfMemoryError: Metaspace`, and the log still said 2 GiB heap / 512 MiB metaspace, so the setting in `android/gradle.properties` was being overridden (a `org.gradle.jvmargs` line in `~/.gradle/gradle.properties` wins over the project file). `scripts/build-aab.mjs` now passes `-Dorg.gradle.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=1024m ...` on the Gradle command line, which wins over every file, and warns if your global file sets its own value.
- No database or Edge Function change.
