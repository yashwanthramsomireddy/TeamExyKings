# Changelog

All notable changes to King Player are recorded here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.11.6] — 2026-12-14

**versionCode 70 · versionName 3.11.6**

### Fixed

- **Four dialogs in the track menu did nothing when tapped on some phones,
  then opened later against the wrong track.** Reported on an Oppo Reno10 5G;
  never reproduced on a Galaxy S22 Ultra. It is not an OEM quirk — it is a
  race that fast devices happen to win.

  `TrackMenu` took the track from `songId`, which belongs to the host screen
  and is cleared the instant the menu closes. Every one of these dialogs was
  gated on `song != null` derived from it:

  | Menu item | Dialog |
  | --- | --- |
  | Track details | `TrackDetailsDialog` |
  | Crossfade and volume for this track | `TrackPrefsDialog` |
  | Set as | `SetAsDialog` |
  | Move to recycle bin / Delete from device | the confirmation |

  Tapping an item set its flag and emptied the gate in the same breath, so
  whether the dialog ever appeared came down to whether Compose happened to
  run one composition in between. Lose that race and nothing opens — and
  because the flag stays true, opening the menu on another track satisfies
  the gate again and the dialog appears then, **showing the details of, or
  acting on, the track whose menu was opened second**. On the delete
  confirmation that is the dangerous one: the dialog names the second track
  and deletes the second track, so it is at least self-consistent, but it is
  not the track the user chose.

  The menu now latches the track when the item is tapped and the dialogs read
  that, so a dialog is always about the track whose menu was open and no
  longer depends on composition timing.

  Checked the rest of the app for the same shape: the video player's details
  and delete dialogs look identical but are safe, because there the id is the
  screen's own route argument and is not cleared by a menu closing. No other
  menu in the app opens a dialog this way.

### Changed

- **A faint outline around every dialog.** `KingDialog` already drew a 1 dp
  border in full-strength white; `KingAlertDialog` drew none, so the two
  kinds of panel did not match. Both now share one definition at 16% alpha.

  Full white at 1 dp on pitch black reads as a frame drawn around the panel
  and pulls the eye to the border rather than to what the dialog says; 16% is
  enough to lift the panel off the page and no more. The value is read inside
  `KingDialogTheme`, so it is white here and would follow the scheme if that
  ever changed, and both shells share a corner radius so their outlines
  agree.

  Material's `AlertDialog` lays a tonal overlay over the container colour,
  which previously made a border there look wrong against the panel; pinning
  `tonalElevation` to zero removes the overlay and lets the Material shell
  carry the same hairline as the hand-built one.

### Verification

- Kotlin parse clean across all sources. XML valid.
- Same standing limit: the static-check suite and the test harness have not
  been rebuilt since the container was replaced, so this build has a parse
  check behind it rather than the full 22 checks.
