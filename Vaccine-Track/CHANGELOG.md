# Changelog

## 1.0.2 (versionCode 3) - 2 January 2027

Build fix release. No feature or data changes.

- Fixed `Conflicting overloads: AppDatePickerDialog` / `Overload resolution ambiguity`, which broke
  `:app:compileReleaseKotlin`. The date picker was moved into `AppDialog.kt` in 1.0.1 while the old
  `ui/components/DatePickerField.kt` still declared it, so both existed in projects updated by
  overwriting files. `AppDatePickerDialog` now lives in `DatePickerField.kt` again (in its new
  pitch-black outlined form) and `AppDialog.kt` keeps only `AppAlertDialog` and `AppDialogSurface`,
  so overwriting alone resolves it - nothing has to be deleted.
- The knock-on `Unresolved reference 'it'` errors in `BabyDialog.kt`, `GrowthScreen.kt` and
  `VaccinesScreen.kt` were caused by the same ambiguity and are gone with it.
- Replaced the deprecated `defaultConfig.resourceConfigurations` with
  `androidResources.localeFilters`, clearing the configuration warning on AGP 8.9.1.
