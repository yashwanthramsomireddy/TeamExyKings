# Changelog

All notable changes to What to Cook.

## [1.2.0] — 2 January 2027

**versionCode 3**

### Added
- **Methods.** The app now shows how to make a dish, not only which one to cook. Each method
  has a serving size, prep and cook time, an ingredient list in everyday Indian kitchen
  measures, numbered steps and one practical tip.
- **50 built-in methods** to start with, spread across all six cuisines: 12 South Indian,
  12 North Indian, 6 East Indian, 8 West Indian, 5 Indo-Chinese and 7 Western. More are
  added each build.
- **Read aloud.** The method is spoken one part at a time using the text-to-speech voice
  already on the phone — ingredients first, then each step, then the tip. It pauses between
  steps and moves on by itself, and Repeat, Back, Next and Stop are one tap away. Tapping any
  step jumps straight to it, and the step being read is highlighted.
- **Keep the screen on** switch on the recipe screen, for while you cook. Session only, as
  with the rest of the apps — off again after the app is closed and reopened.
- **Write your own method** for any dish, or edit a built-in one. Your version takes
  precedence, and "Undo my edits" restores the one that shipped.
- **Share a dish** — name, tags and full method as plain text — from the recipe screen, the
  pick result, the vote winner, or the three-dot menu on any dish in the list.
- **About the recipes** screen stating plainly that every built-in method was written for
  this app and copied from nowhere, who the dishes themselves belong to, how complete the
  coverage is, and how to report a mistake.
- Recipe screens reachable by tapping a dish in the list, a planned meal on the home screen,
  the pick result or the vote winner.

### Changed
- Methods you write yourself are included in backup and restore. The backup format moves to
  version 2; files written by 1.0.0 and 1.1.0 still restore without trouble.
- The privacy policy, terms, child data notice, website and Play description no longer say
  the app contains no recipes, and now describe what is stored and how read-aloud works.
- A short safety line sits on every recipe: times are a guide, check food is properly cooked,
  and check ingredients for allergies.

### Internal
- Room schema moves to version 3, adding a `recipes` table for user-written methods, with a
  migration. Built-in methods live in code rather than the database, so later builds can
  correct them without touching anyone's data.
- No new permissions. Text-to-speech needs none; the app hands text to the system engine.
