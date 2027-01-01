# Changelog — Milk Diary: Maid & Paper Log

All notable changes to this app are recorded here. The in-app changelog
(About → Changelog) keeps the full, never-trimmed history.

## [1.0.0] — 2027-01-01

### Added
- First release.
- **Services** — Milk, Newspaper, Maid, Cook, Car wash and a Custom kind you name yourself.
  Each carries its own unit, rate, usual daily quantity, weekly schedule, weekly offs and
  start date.
- **Morning and evening slots** for services delivered twice a day, marked separately.
- **Month calendar** per service — tap a day to mark Delivered, Absent or Extra, with the
  quantity when it differs from the usual.
- **Bulk marking** across a date range, with an option to skip that service's weekly offs,
  plus clearing marks over a range.
- **Rate history** with an effective-from date, so a rate change never rewrites an earlier
  month; each day bills at the rate that applied on it.
- **Monthly bills** per service and a running total, paid/unpaid status with the amount
  snapshotted at the time it was marked paid, and a month history.
- **Leave handling** for fixed-monthly services — allowed leaves a month, optional
  deduction of one day's share for each leave beyond the allowance, and extra days worked
  added back at the same rate.
- **Count unmarked days as delivered** per service, so only exceptions need marking; future
  days and days before the start date are never counted.
- **Sharing and export** — plain-text bill for WhatsApp, CSV per month, and a full JSON
  export/import through the system file picker for moving phones.
- **Optional daily reminder** to mark the day's entries, scheduled inexactly via WorkManager
  with a runtime notification permission request.
- **Themes** — Pitch Black (default), Dark, White, System and Custom background, with an
  accent colour picker defaulting to cool blue-white.
- **About screen** in the house layout with Visit website, Privacy policy, Terms of use,
  Changelog, Credits, Support / Contact, Rate us, Share and More TeamExyKings apps.
- **FAQ** with search, kept in step with what the app actually does.
- **Play update check** on open, with a card on Home and in About, and a one-time
  "what's new" popup per new version.
- **"Exit App?" confirmation** on Back from the home screen, with double-Back to exit:
  the first Back raises the popup, a second Back closes the app. Tapping outside or
  Stay dismisses it.
- **Popup styling** — dialogs, the calendar day sheet, the date and time pickers and the
  snackbar all use the app's own background colour with a white outline, so none of them
  falls back to Material's elevated grey surface on the pitch-black theme.
- Web pages: `index.html`, `privacy-policy.html`, `terms-of-service.html`,
  `child-data-notice.html`, `cookies-notice.html`.

### Notes
- The app declares no `INTERNET` permission of its own and makes no network calls. The
  Google Play in-app update library merges `android.permission.INTERNET` into the installed
  manifest; the privacy policy states this plainly.
- No storage permission, no exact alarms, no analytics SDK, no advertising SDK.
- R8 enabled in release with resource shrinking.
