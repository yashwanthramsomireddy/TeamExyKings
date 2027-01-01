# Changelog

All notable changes to King Cinema Player.
This file carries the latest version only; the full history lives in the app
under **About → Changelog**.

## [0.1.0] — 2027-01-01

Phase 0 spike. Proves the engine integration and the fill work before the rest
of v1.0.0 is written.

### Added

- **Playback engine** — libmpv running inside the Qt Quick scene graph through
  the OpenGL render API, with a `QQuickFramebufferObject` surface.
- **Hardware decoding** — `d3d11va` / `nvdec` with copy-back, software fallback
  when no GPU path is available. Verified target: 4K HEVC in MKV.
- **Fit mode** — whole frame visible, bars where the shapes disagree.
- **Fill mode** — uniform scale-to-fill with the edges cropped.
- **Stretch mode** — uniform non-proportional stretch.
- **Smart Stretch mode** — geometrically correct centre with progressively
  stretched edges, strength 0–100%, covering both the pillarbox case (narrow
  video on a wide display) and the letterbox case (wide film on 16:9).
- **Custom mode** — aspect override (16:9, 21:9, 4:3, free), zoom and pan.
- **Aspect Lab** — live panel showing the video and window shapes, the remap
  curve actually in use, a magnification strip, and the strength slider. Warns
  in plain words when a shape needs more correction than one pass can give.
- **Radial quick menu** — right-click anywhere to pick a fill mode.
- **Control bar** — auto-hiding, with a seekbar carrying a chapter ribbon and a
  hover time readout.
- **Pitch-black interface** — AMOLED black with a white accent; true black
  title bar on Windows 11 via `DWMWA_CAPTION_COLOR`, immersive dark mode on
  Windows 10 22H2.
- **About, Credits and Changelog screens**, in the house layout.
- **Optional update check** on launch against the GitHub releases API, and a
  manual check from the About screen. Off means no network requests at all.
- **Shell integration** — drag and drop, Open with, command-line argument, and
  single-instance handling that forwards the file to the running copy.
- **Resume positions and per-monitor fill profiles**, stored locally.
- **Portable mode** — a `portable.txt` next to the executable moves settings
  into an `.ini` beside it instead of `%APPDATA%`.
- Subtitle safe-area nudge when a mode crops the frame (provisional; the full
  treatment lands with subtitles in v1.0.0).

### Known limitations in this spike

- Subtitles, playlists, the Resume shelf, the equaliser, speed control, A-B
  loop, screenshots, rotate/crop, deinterlace, the mini player, SMTC and the
  settings and FAQ screens are not implemented yet — they are v1.0.0.
- HDR10, HLG and Dolby Vision are tone-mapped to SDR. Passthrough is phase 2.
- Hover thumbnails on the seekbar are phase 2; the hover readout shows the time
  only.
- Hardware decoding uses the copy-back path because the OpenGL render API
  cannot take a zero-copy D3D11 surface. Zero-copy needs the D3D11 render API,
  which is phase 2.
- Dolby Vision profile 5 is the weakest case in the tone-mapping path and may
  show shifted colour on some files.
