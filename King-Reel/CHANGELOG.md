# Changelog

All notable changes to King Reel. This file carries the latest version only; the full,
never-trimmed history lives in the app under **About > Changelog**
(`app/src/main/java/com/teamexykings/kingreel/about/ChangelogHistory.kt`).

## [2.6.1] - 2026-12-29

**versionCode 19 · versionName 2.6.1**

### Fixed
- **`Return type of 'configure' is not a subtype...` broke `compileReleaseKotlin`.** `WarpEffects.kt` imported `android.util.Size`, but Media3 declares its own `Size` in `androidx.media3.common.util` and that is what `BaseGlShaderProgram.configure` returns — two classes, one name. Swapped the import and left a comment on the override.
- Everything else in the shader file had already resolved for the compiler to reach that line: the constructor arity, `drawFrame`'s signature, `GlProgram`'s source-string constructor, every `GlProgram` and `GlUtil` call, and `GlEffect.toGlShaderProgram`. The custom-shader pipeline is sound, so further warps are new branches in the same fragment shader.
- Checked every other Media3 override in the project for the same same-name-different-package trap; the rest return `android.graphics.Matrix`, `FloatArray` or `Bitmap`, all proven since 2.0.0.
