# Shelf / wheel / track assemblies — source survey (2026-11-27)

Sources Dustin pointed at, what each actually contains, and what we can take from it. Read from the video
descriptions and David Malawey's own MIT transcript wiki (github.com/davidmalawey/malawiki), not from watching video.

## 1. Playlist PLg3zSvn0EghtgptxbBeg2M-DhB5YTC0hz — "8020 Aluminum Cabinets" (DIY Cargo Trailer, Corey & Cait)
| video | content |
|---|---|
| L2hWexf1xzM Part 1: Profiles | 10-series (1"), 15-series (1.5"), 30-series profiles for cabinet framing |
| iBoecaVaWkA Part 2: Fasteners | 10-series economy / standard / drop-in T-nuts; 20-series gusseted brackets used on 10-series; 1/4-20 x 3/8" button heads |
| GC4a18X7wUI Part 3: Shopping list | exact BOM (Tnutz EX-1010, #8-32 drop-in nuts for hinges, DIY angle from 1" x 1/8" aluminium angle) |
| YEHwepJcNO4 Building the cabinets | assembly + mounting of the frames |
| yCtQ7A-wpCM / lNo_gciKwDc Shaker cabinets 1-2 | birch-ply panels on extrusion, hinges + hinge jig, cut list (Google Sheet -> cutlistoptimizer) |

No CAD files and no license: use as a **reference build** (BOM, joint patterns, panel-on-frame method), not as
copied geometry. Adds an inch family (1010/1515, 1/4-20, #8-32) that our catalog does not have yet.

## 2. David Malawey (MIT licensed repos)
- **WNROcEdzdWY "Intermediary Designs"** (notes PDF in openLab/docs/2026_IntermediaryDesigns.pdf): split a design at a
  standard intermediary element (module / port / feature) - DIN rail, door-knob spindle, Toyota engine mounts - so
  each side can be designed, tested and adopted independently. This is the layering for our shelves:
  **track** is the intermediary between wheel and shelf; the **Gridfinity grid** between bin and shelf bottom;
  the **caster peg** between caster and bracket.
- **cLrIE6ltErE "Aluminum Extrusions Fundamentals"** (transcript in malawiki raw/transcripts/2025-09-03_...):
  - 2020 -> M5, 3030 -> M6; end hole untapped (tap M6 in 2020, M8 in 3030)
  - ordinary slot vs **V-groove** profiles are sold under the same keywords but are different: V-groove is for wheel
    kits; his printed brackets fit the ordinary slot -> our track family must keep these as separate profiles
  - **cantilever demo [14:00]**: one 3030 corner bracket, 15 lb (~6.8 kg) hung at 15 cm (~10 N·m), M6 with large
    head + large nut, matched PH3 drive, 60 in-lb (~6.8 N·m) tightening, no gaps before preload; the top (tension)
    screw carries the joint, the bottom is compression -> a ready **validation fixture** for the bracket check
  - horizontals: steel **d-rail (DIN rail)** between two vertical extrusion frames is cheaper and tolerant of cut
    length -> a track/support family
  - wheels: off-the-shelf extrusion wheels "not cost competitive"; his printable bracket takes standard
    **rollerblade wheels** (608 bearings) on two fasteners
  - most common mistake: screw too long for the clamped section bottoms in the slot -> a fit check we already have
    the pieces for (fit_checks.available_engagement)
- **openSpin** (MIT): `casterBracket` - 3030 mount press-fitting the peg of office-chair casters (GrabCAD
  "caster-76mm-1"); `hub` - 608 press-fit flanged hub, M5 (GrabCAD "hub_0-1"); `turntable` - lazy-susan plate that
  carries a standing adult (GrabCAD "turntable-28")
- **openLab** (MIT): docs/2026_beamMaterials.xlsx (beam material comparison), 2026_FDMdesignRules.pdf,
  ref/2025_woodHandbook.pdf (USDA wood handbook - shelf-bottom moduli), ref/2024_bearingKoyo.pdf,
  guide_bearings_2024.pdf, brochure_superstrut / catalog_superstrut (strut channel), 2025_manual_RollingToolChest.pdf
  (Craftsman ball-bearing chest: 45 kg per drawer, 680 kg static per cabinet, push don't pull, brakes, tip risk on
  uneven floor - a commercial **benchmark**, not an open design)
- **SCUTTLE payload deck** (malawiki 2022-04-09): cargo-bin deck on 3030 rails, printed clamp blocks with set screws,
  laser-cut acrylic panel - a bin-on-deck reference like Gridfinity-on-shelf

**Licence caveat:** the repos are MIT, but the CAD for casterBracket / hub / turntable / rollerblade bracket is hosted
on GrabCAD (login needed; licence per model). Check each model page; downloaded files get pinned into the part
implementations package with sha256 like the existing FreeCAD assets.

## 3. Cross-reference with our Gridfinity rows (mech_catalog_seed, kennetek gridfinity-rebuilt 910e22d)
- grid 42 mm, height unit 7 mm, base gap 0.5 mm, stacking lip 4.4 mm; families gridfinity-bin / -baseplate / -lid;
  `fit_checks.grid_occupancy(plate_cells, bins)` already packs bins on a plate
- shelf sizing chain: part x quantity -> bin size (grid_x x grid_y x height_u) -> bins per baseplate
  (grid_occupancy) -> shelf bottom = n x 42 mm per side (+ clearance), clear height = bin height + lip + margin ->
  frame members around it (2020 / 3030 / 1010) -> bracket + bottom load check -> wheels / track per level

## 4. Families this adds to the plan (catalog rows, sourced)
| layer | family | source |
|---|---|---|
| track | extrusion slot (ordinary), V-slot (separate profile), steel DIN/d-rail TS35, aluminium angle | Malawey; playlist |
| rail wheel | V-slot wheel (POM/PC, roles exist), rollerblade wheel 608 + printed bracket | material seed; Malawey |
| floor wheel | office-chair peg caster (twin wheel, 50 / 76 mm) + 3030 casterBracket | openSpin |
| shelf bottom | birch ply on frame, acrylic / expanded PVC panel in slot, Gridfinity baseplate surface | playlist; SCUTTLE; Gridfinity |
| supports | corner brackets (exist), d-rail horizontals, inch 10/15-series + 1/4-20 fasteners | Malawey; playlist |
| fixtures | 3030 single-bracket cantilever 6.8 kg @ 150 mm; Craftsman chest 45 kg / drawer, 680 kg static | Malawey; openLab |

## 5. The Aluminum Carpenter (YouTube @TheAluminumCarpenter, Singapore) - NOT open source
- Jigs (freehand / offset drilling, perpendicular + alignment jigs, 1515-5050) are physical printed products sold at
  thealuminumcarpenter.com (SGD 45-105); no files, no licence. Design downloads (lab table SGD 35, trolley, study
  shelf, drawer cabinet, MFT bench; STEP + Shapr3D + STL/3MF) are paid, no licence stated; site ToS forbids copying
  without written permission. Use only as reference dimensions/ideas, never copy geometry.
- Useful references (metric 15-50 series): lab mobile table J95GLvCW55w 1450x800x836 mm, 40/50 series, heavy casters;
  "SHELF that will NEVER SAG" ALlPoaSD9bU 2020, every level carried by its own extrusion; LARGE TROLLEY qMbLi5j6zio
  3030 + 8" casters; no load figures published.
- Free alternatives to check: printables.com/model/32532 (2020/2040 drilling jigs), printables.com/model/1426252.
