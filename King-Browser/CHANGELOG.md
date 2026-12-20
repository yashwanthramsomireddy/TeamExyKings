# Changelog

All notable changes to King Browser are documented here. This file tracks the current release only.

## [2.1.25] - 2026-12-18

### Added
- Light view for Custom Tabs: `CustomTabActivity` (own screen with Close, site name, menu), reached from `MainActivity` when a web VIEW intent carries `android.support.customtabs.extra.SESSION` (no `CustomTabsService`, so no warm-up or pre-fetch). It applies GPC / Secure DNS / tracking settings before loading.
- Add to Home screen: `util/HomeShortcut.kt` (`ShortcutManagerCompat.requestPinShortcut`, letter-tile adaptive icon), menu entry hidden for incognito.
- Edge swipe back / forward in `BrowserScreen` (36 dp edge zone, Settings switch `edgeSwipeNav`), long-press Back and "Pages in this tab" list (`BackHistoryDialog`, reads `Tab.historyState` from `onSessionStateChange`; no `HistoryDelegate`, because setting one stops Gecko's session-state callbacks that tab restore relies on).
- Live tab cap: `TabManager.enforceLiveCap()` puts the least recently shown tabs to sleep above the cap (Settings `liveTabLimit`: Automatic 3 to 8 by RAM, 2/3/4/6/8, or no limit). The shown tab, media tabs and incognito tabs are never discarded.
