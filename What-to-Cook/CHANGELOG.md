# Changelog

All notable changes to What to Cook.

## [1.2.1] — 2 January 2027

**versionCode 4**

### Changed
- **Read aloud is findable now.** A speaker button sits on every dish that has a method —
  in the dish list, beside today's planned meals on the home screen, and on the pick result.
  One tap opens the recipe and starts reading immediately, instead of opening the screen and
  waiting for a second tap.
- New **Recipes** card on the home screen, showing how many dishes have a method and opening
  the dish list filtered to exactly those.
- New **With method** filter in the dish list, and dishes that have a method are marked in
  their tag line. "Show hidden" moved onto the count line to make room.
- Read-aloud transport controls are now round icon buttons spaced evenly, rather than four
  weighted buttons that could crowd on a narrow phone.
- The pick result offers "Add a method" instead of "How to make it" when the dish has none,
  so the button tells the truth.

### Fixed
- Long dish names, ingredients and steps wrapped badly or ran past the edge in several
  places. The planner slots, dish list rows, today's meals on the home screen, history rows,
  vote tally rows, recipe ingredients, recipe steps and the tip card now all give the text
  the space left over instead of letting it overflow.
- Planner toolbar labels shrunk so Fill, Share and Clear fit together on a small screen.

### Internal
- `PickFilters` gains `methodOnly`; the set of dishes that have a method is derived once in
  the view model from the built-in methods plus anything the user has written.
