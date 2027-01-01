# Changelog

All notable changes to King Kids Drawing are documented here.

## [1.2.0] - 2027-01-01

### Added
- Done! button: saves the drawing, then says what it is ("It's a bird!") using the phone's offline text-to-speech
- 3D pop-out card celebration (swinging layered card + confetti) after Done!
- Coloring pages know their own name; free drawings use a "What did you draw?" picture picker
- 10 new brushes (Crayon, Pencil, Watercolor, Spray, Glitter, Rainbow, Neon, Stars, Hearts, Bubbles), drawn deterministically so undo/redo and saved drawings replay identically
- 8 colour palettes plus a custom colour button
- Settings > Sound > Say the name out loud (on by default, included in backup)

### Changed
- Kid-friendly canvas: larger tool buttons, 44dp colour dots with a selection ring, brush picker sheet with live previews, controls shown only for the active tool
- Marker brush is slightly translucent
- Manifest: `<queries>` entry so text-to-speech can be found on Android 11+
