# Changelog

All notable changes to King GPS Camera.
This file carries the latest released version only; the full history lives in
the app's own Changelog screen under About.

## [1.0.2] — 2026-12-28

Version code 5. Interface consistency pass. No change to the photos the app
produces.

### Changed
- Every popup in the app now goes through one shared component: pitch-black
  sheet, 1px white outline, 18dp corners. The two Photos popups — delete
  confirmation and the photo preview — were still on the old elevated-grey
  background with no outline; they match the rest now.
- Popup button labels are measured with wrapping off, so a label such as
  "No, Stay" can never split across two lines. Where two labels will not fit
  side by side, Android stacks them instead of breaking the words.
- Exit prompt reworded to "Exit App?" / "Are you sure you want to close the
  application?" with "No, Stay" and "Yes, Exit".

### Unchanged
- Every feature, setting, stamp layout and saved-photo format.
- Back twice on the viewfinder still exits: the first press raises the prompt,
  the second closes the app.
