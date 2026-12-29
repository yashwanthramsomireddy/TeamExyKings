# Changelog

All notable changes to King Reel. This file carries the latest version only; the full,
never-trimmed history lives in the app under **About > Changelog**
(`app/src/main/java/com/teamexykings/kingreel/about/ChangelogHistory.kt`).

## [2.5.2] - 2026-12-29

**versionCode 17 · versionName 2.5.2**

### Fixed
- **`RowScope.AnimatedVisibility ... cannot be called in this context` broke `compileReleaseKotlin`.** The Preview label's `AnimatedVisibility` sat in a `Box` inside the top bar's `actions` lambda, which is a `RowScope`; Kotlin bound the call to the `RowScope` overload while the innermost receiver was `BoxScope`. The three following "@Composable invocations" errors were fallout from the same lambda, not separate faults.
- Replaced with a plain `animateFloatAsState` alpha — same 220ms in, 260ms out, same two-second hold, same first-three-opens rule, and no scoped composable to resolve against the wrong receiver.
- Swept the codebase for the rest of that family: all 2D `align` calls and `matchParentSize` are inside a `Box`, all `weight` calls inside a `Row` or `Column`, and no `AnimatedVisibility` remains.
