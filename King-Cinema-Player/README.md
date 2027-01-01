# King Cinema Player

A pitch-black video player for Windows, built around one idea: **no black bars
on an ultrawide screen**, without turning everyone's faces into ovals.

Free forever. No ads, no sign-in, no telemetry.

- **Platform:** Windows 10 22H2 and Windows 11, 64-bit
- **Engine:** libmpv (GPL build) with the OpenGL render API
- **Interface:** Qt 6 + QML, dynamically linked
- **Licence:** GNU GPL v3 or later
- **Home:** <https://teamexykings.in>
- **Contact:** Yashwanthramsomireddy@gmail.com

> **Version 0.1.0 is the phase 0 spike.** It proves the two hard parts —
> libmpv inside the Qt Quick scene graph, and all five fill modes including
> Smart Stretch. Subtitles, playlists, the equaliser, the Resume shelf,
> settings and the FAQ arrive in v1.0.0. See [Roadmap](#roadmap).

---

## The fill modes

| Mode | What it does |
|---|---|
| **Fit** | Whole frame visible. Bars where the shapes disagree. |
| **Fill** | Uniform scale until the frame covers the window. Edges are cropped. |
| **Stretch** | Uniform non-proportional stretch. Fills everything, distorts everything. |
| **Smart Stretch** | The centre of the picture stays geometrically correct; the distortion is pushed progressively out to the edges. Strength 0–100%. |
| **Custom** | Manual aspect override (16:9, 21:9, 4:3, free), zoom and pan. |

`A` cycles the modes. Right-click opens the radial quick menu. `L` opens the
Aspect Lab.

### How Smart Stretch works

mpv is told `keepaspect=no`, so the frame is stretched uniformly to fill the
window with no bars in it at all. A fragment shader then re-maps one axis:

```
u = g(x) = x + (c/2)·(t − t³),    t = 2x − 1
```

- `g(0) = 0` and `g(1) = 1`, so the picture still fills the window exactly
- `g'(x) = 1 + c·(1 − 3t²)`, whose mean over the frame is exactly 1
- `g'(0.5) = 1 + c`, the slope in the middle

Set `c = k − 1`, where `k` is the aspect ratio the uniform stretch applied, and
the centre samples the texture `k` times faster than the edges — which exactly
cancels that stretch. The middle of the frame is correct, the outer thirds
absorb the difference.

Both directions are handled the same way:

- narrow video on a wide display (would pillarbox) → the **X** axis is re-mapped
- wide film on a 16:9 display (would letterbox) → the **Y** axis is re-mapped

`c` is clamped at `0.45`. Past that, `g'` would go negative at the edges and the
image would fold back on itself. On a 32:9 display showing 16:9 material the
ideal `c` would be 1.0, so the clamp bites and the centre is only partly
corrected — the Aspect Lab says so in plain words when that happens, and Fill
or Custom usually read better on those shapes.

The strength slider scales `c` linearly, so 0% is a plain uniform stretch and
100% is as close to a correct centre as the clamp allows.

---

## Building

Short version:

```bat
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
      -DMPV_ROOT=C:/dev/mpv-dev ^
      -DCMAKE_PREFIX_PATH=C:/Qt/6.8.1/msvc2022_64
cmake --build build
```

You need MSVC 2022 Build Tools, Qt 6.5 or newer (with Qt Shader Tools), CMake
3.21+, Ninja, and an extracted `mpv-dev-x86_64` package.
Full walkthrough, including where to get libmpv and how to run `windeployqt`:
**[docs/BUILD.md](docs/BUILD.md)**.

---

## Repository layout

```
CMakeLists.txt            build definition
CMakePresets.json         msvc-release / msvc-debug presets
src/                      C++: mpv bridge, fill maths, settings, Win32 chrome
qml/                      QML: player shell, control bar, Aspect Lab, About
shaders/                  smart_stretch.frag
resources/                app icon and Windows version resource
packaging/                Inno Setup script and build scripts
docs/                     BUILD.md and docs/assets (icons, banners, captures)
index.html                download page
privacy-policy.html       \
terms-of-service.html      | the four legal pages, flat at the root
child-data-notice.html     |
cookies-notice.html       /
```

---

## Privacy

Everything happens on the machine.

- No account, no sign-in, no analytics, no telemetry of any kind
- Recently played files and resume positions are stored locally, in
  `%APPDATA%\TeamExyKings\King Cinema Player` — or in an `.ini` next to the
  executable in the portable build
- Crash logs stay on the machine; nothing is uploaded
- The **one** network request the app can make is the update check on launch,
  against the GitHub releases API. It can be switched off, and when it is off
  the app makes no network requests at all

No downloading from video sites, and no DVD or Blu-ray decryption: plain files
and unencrypted ISO images only.

---

## Roadmap

| Phase | Contents | Status |
|---|---|---|
| **0** | libmpv in Qt, 4K HEVC MKV playback, all fill modes | **v0.1.0 — this release** |
| **1** | Subtitles, playlists, resume shelf, speed, A-B loop, equaliser, screenshots, rotate/crop, deinterlace, mini player, SMTC, settings, FAQ, file associations | v1.0.0 |
| **2** | HDR passthrough, equaliser polish, per-monitor profiles, hover thumbnails, unencrypted ISO | v1.1.0 |
| **3** | ARM64, localisation | v1.2.0 |

---

## Licence

GNU GPL v3 or later — see [LICENSE](LICENSE).

This is a GPL build: it links libmpv built with GPL components enabled, so the
combined work is GPL. Third-party components and their licences are listed in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) and in the in-app Credits
screen.

Application code, interface, icon, name and the Smart Stretch maths are
original work by Yashwanth Ram Somireddy for TeamExyKings. Nothing is taken
from any other player.
