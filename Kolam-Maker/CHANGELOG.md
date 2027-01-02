# Changelog — Kolam Maker

## 1.5.0 (versionCode 8) — 2 January 2027

### A face kolam for every god
Ten new designs — Ganesha Face, Lakshmi Face, Vishnu Face, Shiva Face, Krishna Face, Murugan
Face, Durga Face, Saraswati Face, Hanuman Face and Surya Face — drawn the way a rangoli at the
doorway draws them: the head in outline, the crown above it, the mark on the brow, and the halo
or attribute worn on the head.

Each god now has **seven** designs: six built from that deity's symbols, and one face.
**140 patterns in all** — 70 state-wise, 70 god-wise.

Every face is a symmetric line drawing produced by the app's own geometry: an oval head,
mirrored eyes and brows, a nose and a smile, a crown. Ganesha keeps the trunk curling to one
side and Shiva the crescent set off-centre, as the tradition draws them. None is traced from an
image.

### Wording corrected
The app used to say "no deity is depicted" above the god-wise list, which stopped being true
with this build. The notice, the FAQ, the speciality text, the web pages and the store listing
now say which designs are symbols and which are faces.

## 1.4.2 (versionCode 7) — 2 January 2027

### Fixed: the white box at the top of the screen
Opening **Start from a pattern** or **Export** drew a white box framing the top section of the
screen, with a stray line across the middle.

The cause was the white outline added to bottom sheets in 1.2.0. A sheet's container is as tall
as its content, which here is taller than the screen, so the outline was drawn around a box
extending past the top of the display: only its two side edges and its bottom edge were visible,
which read as a box around the wrong part of the screen.

Bottom sheets now have no outline. They are still pitch black, separated from the page by the
surface and the drag handle. Dialogs keep their white outline — they are small and centred,
where a frame is what was wanted.

## 1.4.1 (versionCode 6) — 2 January 2027

### No white panels left
A selected tab, chip or filter is now marked by a **white outline on black** instead of a white
fill. Changed in:

- the **By state / By god** switch in the pattern list
- the **Easy / Medium / Complex** filter and the region / deity filter
- the **Dot grid / Freehand** switch in the editor
- the tool, symmetry, grid-type, export-size and export-background chips
- every pill in Settings — language, theme, accent and default grid
- the play button in the draw-along player, now an outlined circle
- the play badge on a pattern tile, now a black circle with a white outline

The one filled white button left is **Visit website** on the About screen, which is deliberate —
it matches the About layout you gave me from King Calc.

## 1.4.0 (versionCode 5) — 2 January 2027

### Six designs for every god
Thirty more devotional designs, taking each deity from three to six and the devotional set from
30 to 60. Same rule as before: built only from the symbols that deity is known by, **no deity is
depicted**.

| Deity | Added |
|---|---|
| Ganesha | Modak Ring, Ganapati Chakra, Vakratunda Loop |
| Lakshmi | Eight Lotus Petals, Coin Ring, Deepavali Padam |
| Vishnu | Shankha and Chakra, Tulsi Ring, Garuda Wings |
| Shiva | Chandra Arc, Rudraksha Ring, Tandava Spiral |
| Krishna | Makhan Matki, Vrindavan Vine, Kadamba Bloom |
| Murugan | Shakti Vel, Kavadi Arch, Twelve Arms |
| Durga | Kumkum Star, Shakti Chakra, Garba Circle |
| Saraswati | Veena Strings, Hamsa Curve, White Eight |
| Hanuman | Sanjeevani Leaf, Bhakti Ring, Flying Arc |
| Surya | Seven Rays, Sunrise Lotus, Morning Arghya |

### Totals
- **130 starter patterns**: 70 state-wise, 60 god-wise
- 85 in colour, 45 in white; Easy 43 · Medium 49 · Complex 38

### Look
- The home screen's **New dot-grid kolam** button and the export sheet's **Save to gallery**
  button are no longer filled white panels. They are pitch black with a heavier white outline,
  matching every other control and pop-up in the app.

### Under the hood
- New drawing primitives: `arc()` for crescents and arches, `scatter()` for beads, coins, bells
  and droplets set around a circle.
- New speciality motif for scattered shapes, written in all seven languages.
