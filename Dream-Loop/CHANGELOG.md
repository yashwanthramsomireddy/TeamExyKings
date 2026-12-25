# Changelog

All notable changes to DreamLoop are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [4.9.3] - 2026-12-24

### Changed
- Google Play 2027 requirements: release builds now shrink and optimise code with R8 (`minifyEnabled`, `shrinkResources`, `proguard-android-optimize.txt`) with keep rules for React Native, Expo, Hermes, Billing and speech recognition. Bitmap and memory audit: no oversized images bundled; no code changes needed.
- Exit confirm dialog: pressing Back again while "Exit App?" is open closes the app.
- FAQ: added "How do I change the look, font or text size?", "How do I close the app?" and "Where can I see what changed in each version?"; Support answer updated. Website home page mentions fonts and Compact layout.
- Changelog (this file and the in-app one) now holds the full history from 1.0.0.

## [4.9.2] - 2026-12-03

### Changed
- Support / Contact now opens a ready e-mail: subject "Dream Loop Support/Request - dd/MM/yyyy, h:mm:ss am/pm" and a body with a Description line plus device details (app name, version and build, device, Android version and API level, sent time). The subject and body are inside the mailto link so Gmail fills them in.

## [4.9.1] - 2026-11-20

### Added
- Changelog popup in About.

### Changed
- Credits now open as a popup; the separate Credits screen is removed.

## [4.9.0] - 2026-11-19

### Added
- Play update notice: About shows an update card and Home shows a one-time popup when a newer version is on Google Play (Play In-App Updates).
- "More apps by TeamExyKings" button in About.
- Exit confirm dialog: pressing Back on the home screen asks "Exit App?".

## [4.8.4] - 2026-11-11

### Added
- Font choice in Settings > Appearance: Dream, Clean, Classic, Rounded, Typewriter.
- About (i) and FAQ (?) icons in the Settings header.

### Changed
- Bottom tab bar no longer shows a grey highlight behind the selected tab.

## [4.8.3] - 2026-11-09

### Changed
- About icon: the corners of its rounded box now blink in turn, instead of glows around the logo.
- Admin dashboard opens on All time by default, and All time is now the first tab.

## [4.8.2] - 2026-11-08

### Changed
- Privacy, Terms, Child safety and FAQ links now point to the new website folder (teamexykings.in/Dream-Loop/).

## [4.8.1] - 2026-11-07

### Changed
- FAQ & help moved out of About into its own row in Settings.
- Labels on buttons, chips, tabs, mood picker and switches now shrink to stay on one line on small screens.
- Lucid dream switch explained more clearly, plus a new FAQ answer.

## [4.8.0] - 2026-11-05

### Added
- Compact layout switch in Settings: smaller text, tighter spacing and shorter buttons on every screen, for small phones.
- FAQ & help screen: 8 categories, 34 answers, with a search bar. Same content on the website (faq.html).
- Credits screen: every library, font and service grouped by tech stack, with what it is used for.
- About icon now glows softly in its four corners, with a gentle flicker.

### Changed
- Buttons shrink their text to fit instead of cutting it off ("Log your first dream" is now fully visible). About adapts to small screens.
- Dream Loop is for adults: the welcome screen now asks you to confirm you are 18 or older. Website pages, store listing and README updated to match.
- LICENSE and README now say the app is proprietary. Credits wording corrected.
- All website pages refreshed and linked to the new FAQ page.

## [4.7.0] - 2026-11-02

### Added
- New dream / edit screen: a Discard button next to Save. It asks first, then deletes the typed text and the saved draft and closes the screen.
- Admin dashboard: pull down to refresh the numbers.

## [4.6.0] - 2026-11-02

### Changed
- Version bump to 4.6.0 (versionCode 29), matching the build uploaded to Play. No code changes.

## [4.5.0] - 2026-11-01

### Changed
- Microphone is now declared optional in the manifest (`uses-feature android.hardware.microphone required=false`) so devices without a microphone can still install the app. Version 4.5.0, versionCode 28.

## [4.3.0] - 2026-10-31

### Added
- Mic button in "What happened?": tap, speak, tap again to stop. Words are added to the end of your text. Uses the phone's own speech service; audio is never stored or sent to us. Needs RECORD_AUDIO (asked on first tap).
- About Dream Loop now has "Child safety standards".

### Removed
- Community feature removed completely (screens, share button, moderation queue, publish-dream function, community.html, policy text). Migration 010_remove_community.sql drops its tables.

### Changed
- Settings: Account now sits above About. About holds one row, "About Dream Loop", which has Privacy, Terms, Child safety, Credits and Support (no more duplicates).
- Admin dashboard still shows for the admin id only.
- Version 4.3.0 (versionCode 27) kept in app.config.js, package.json, package-lock.json and config fallback.

## [3.4.4] - 2026-10-31

### Fixed
- App crashed on launch on Android 14+: DETECT_SCREEN_CAPTURE was removed from the manifest, but expo-screen-capture needs it at startup (it registers a screenshot callback). It must stay. Only the photo/video permissions (READ_MEDIA_*) are removed.

## [3.4.3] - 2026-11-01

### Changed
- Version bump to versionCode 21. The photo/video permission from expo-screen-capture is removed through the manifest (`tools:node="remove"` lines) and `blockedPermissions` in app.config.js.

## [3.4.2] - 2026-10-31

### Fixed
- Play upload error about photo/video permissions: the screenshot-lock library added READ_MEDIA_IMAGES to the manifest. It is now removed (the app never reads your photos).

## [3.4.1] - 2026-10-30

### Removed
- Razorpay: the code, the `react-native-razorpay` package and its three Supabase functions. Payments are Google Play Billing only.

## [3.4.0] - 2026-10-29

### Added
- About: glowing logo, Credits popup, Support (pre-filled mail), Share,.
- Age confirmation (13+) before sign-in or guest mode.
- Web pages: account-deletion, refund-policy; copyright takedown note in Terms.

### Changed
- Display name is now "Dream Loop". Source-code link removed. Support e-mail is Yashwanthramsomireddy@gmail.com.

## [3.3.0] - 2026-10-25

### Changed
- "Save encrypted backup to phone" now opens the share sheet so you choose where the file lives. The app no longer writes into Downloads itself, because files owned by the app can be removed when its storage is cleared.

## [3.2.0] - 2026-10-24

### Added
- **Community dreams (optional, 18+):** share a dream anonymously (title, story, mood, month only). Four safety layers: on-phone check, server word screen (handles disguised spellings, Hindi/Telugu terms, minors-related rules), AI classifier, and reports. New dreams are visible (`Y`) only when every check is clean; otherwise they stay `N` until you approve them in Settings → Moderation queue. Three reports from different accounts hide a dream. Repeat violations switch sharing off. Account deletion removes shared dreams.
- In-app Community feed (Report, Not interested), My shared dreams (remove any time), Home card, and a public read-only `community.html`.
- **Encrypted backups:** AES-256-GCM with a scrypt-derived key from your passphrase, for Google Drive and a new "Save encrypted backup to phone" file. Restore handles both encrypted and older plain backups, from Drive or a file. Auto-backup needs the passphrase remembered on the phone.
- **Screenshots and screen recording are blocked** (switch off for the store-screenshot build with `EXPO_PUBLIC_ALLOW_SCREENSHOTS=true`).
- Moderation queue and child-safety link in the app; child-safety page.

### Changed
- One type scale for the whole app (new styles: reading, stat, balance, micro), tabular digits, button labels stay on one line, text scaling capped so layouts hold.
- Crisper privacy policy and terms.

## [3.0.9] - 2026-10-22

### Fixed
- "Permission denied for table profiles / ai_usage_log": new SQL migration `008_grants_fix.sql` gives the signed-in role table access (row-level security still limits each person to their own rows; admin tables only for the admin email). This is what kept the balance at 0 and blocked the Admin screen.
- About screen and Settings show the installed version with its build number, e.g. "3.0.9 (14)".

### Added
- Link to the project page on the About screen (removed again in 3.4.0).

## [3.0.8] - 2026-10-22

### Added
- About screen (Settings → About DreamLoop): logo, version, "Built by Yashwanth Ram Somireddy", Visit website, Privacy policy, Terms of use, Share DreamLoop.
- Admin dashboard (admin account only): This month / Last month / All time, gross sales, estimated Play and Razorpay fees, net, AI cost, estimated profit, revenue by provider.
- Google Play top-ups: credits are added after Google confirms the purchase on the server (Play Billing live).

### Fixed
- Credits balance showing 0 after a purchase or on reopen: the profile now reloads with a retry, refreshes when the app returns to the foreground, and updates immediately after a purchase or AI call.
- "Free interpretations left" now counts down after each free interpretation.
- Version number is read from the installed build, so it always matches the store version.
- The Credits screen shows the reason if the balance can't be loaded, with tap to retry.

## [3.0.2] - 2026-10-18

### Added
- Guest mode: "Try without signing in" on the welcome screen. Dreams, search, patterns, glossary, themes, app lock and reminder work with no account; AI insight, credits and Drive backup ask the user to sign in. Dreams written as a guest move to the Google account on first sign-in.

### Changed
- Credits screen shows ₹ only on India devices and $ only elsewhere (no currency tabs).
- Google sign-in return no longer shows "Unmatched route".

## [3.0.1] - 2026-10-18

### Changed
- Drive backups are now organised as `DreamLoop Backups / <year> / <yyyy-mm-dd> / dreamloop-backup-<time>.json`. Each manual "Back up now" adds a new file; silent auto-backups keep one `dreamloop-backup-auto.json` per day.
- Google sign-in return no longer shows "Unmatched route" (new `oauthredirect` screen).
- Credits screen no longer shows the ₹/$ selector: India devices see ₹ only, everyone else $ only.
- Restore always picks the newest backup (older single-file backups are still found).
- Supabase migration 007 is self-contained (creates anything missing from 005/006).

## [3.0.0] - 2026-10-17

A ground-up polish and reliability release.

### Added
- New brand: crescent-in-a-loop logo, adaptive + monochrome icons, splash, notification icon, Play Store assets.
- Theme system: Pitch Black (default, white accent), Grey, White, System, Custom background; accent colour picker with automatic contrast protection.
- Custom safe-area-aware tab bar with a centre "+" action; vector icons throughout (no emoji UI).
- Real Android date and time pickers in the entry editor; "Last night / Yesterday" shortcuts; draft autosave.
- On-device recurring-dream detection (free, private) with a Patterns tab: themes, 12-week heatmap, mood mix, lucid count, average clarity.
- Offline dream-symbol glossary (bundled, no server).
- Google Drive: connect, back up now, optional auto-backup, restore, and a first-launch restore offer.
- Optional biometric / screen-lock app lock; optional daily morning reminder.
- In-app account deletion (Google Play requirement) via new `delete-account` function.
- Region-aware credit packs: ₹ in India, $ elsewhere; Razorpay (direct installs) and Google Play Billing (Play installs), auto-selected.
- `verify-razorpay-payment` (instant, signature-verified credit) and `verify-play-purchase` functions; idempotent `grant_purchase()`.
- Empty-state illustration, toasts, bottom sheets, pull-through component kit.
- `index.html` and `terms.html`; refreshed `privacy-policy.html`.

### Changed
- **All dream and recurring-group data now lives only in local SQLite** (fixes "permission denied for table dreams").
- `analyze-dream` is JWT-authenticated (user id from the token), refunds charges on failure, caps input, and supports configurable model fallback chains.
- Excel export now charges 1 credit server-side through `spend_credits()`.
- Streaks and month/week counts use the phone's local date (previously UTC, off by a day around midnight).
- Release signing + Gradle memory settings moved into an Expo config plugin so `prebuild --clean` no longer loses them.
- Fonts bundled per-file (≈10 MB smaller APK); `userInterfaceStyle` is now automatic.

### Fixed
- Navigation bar overlapping the bottom tabs on gesture and 3-button devices.
- Mood filter chips stretching vertically in the Journal.
- Top-up buttons doing nothing (dead payment wiring replaced).
- Drive backup (replaced web-client flow with Android OAuth client + PKCE).
- Journal search filter was a no-op.

### Security
- Revoked client access to `add_credits`, `deduct_credits`, `increment_free_ai_use`, `get_credit_balance`; clients can no longer edit their own credit balance (migration 007).
- Closed the `admin_monthly_stats` view to non-service roles.
- Webhook uses constant-time signature comparison and is idempotent.

### Removed
- Weekly digest and check-in emails (`weekly-digest` function) — out of scope for a local-first app.
- Server-side `dreams` / `recurring_groups` tables (dropped by migration 007 only if empty).

## [2.0.0] - 2026-09
- Local-first journal, Drive backup groundwork, credits system, AI analysis, Excel export, admin dashboard.

## [1.0.0] - 2026-09

### Added
- First build: local-first dream journal (on-device SQLite, works offline), several entries per date, Google Drive backup and restore, AI recurring-pattern detection, Nightmare Resolver, a free AI tier, credits with five top-up plans, Excel export and an internal admin dashboard. Pre-release only; not published.
