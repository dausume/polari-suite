# Gridfinity in the shelves: R1 (2026-11-29)

Dustin: shelves are being defined reusably for different scenarios, "and within those shelves we would likely embed
gridfinity subdividers for the specific parts". This note says what Gridfinity grid fits each cubby option and a shelf
space, what the example parts fill, and what is still missing. Branch `econ/mech-app-20261126`, not committed.

All figures below come from running `mech.mech_gridfinity_selftest` and `shelving.shelving_gridfinity_selftest` on the
generators as they stood on 2026-11-29. The cubby interiors are read from the generated geometry at run time, so
they follow any later generator change (the bracket cubby's opening changed during this pass, from 180 x 83.65 to
170 x 127.4, and the results below use the new one).

## 1. The dimensions and where they come from

**Licence rule.** Dustin's ruling: only sources under an open-source licence that allows commercial use. Nothing
non-commercial, nothing no-derivatives where we derive, and nothing without a stated licence. Only dimensions are taken
as data; the geometry is generated from scratch and no design file is copied.

**Sources.** All the numbers come from one MIT-licensed project, gridfinity-rebuilt-openscad (commit 910e22d):

- **S2, `src/core/standard.scad`.** Already held verbatim in the repo. The fetch on 2026-11-29 had the same commit and
  sha256.
- **S2B, `src/core/gridfinity-baseplate.scad`.** Fetched on 2026-11-29 only to read it. Its sha256 is recorded; the
  file is not stored.

How the licence was confirmed:
- The repository's LICENSE at that commit was fetched on 2026-11-29. It reads "MIT License / Copyright (c) 2023
  Kenneth Hodson", sha256 799eab97…, the same as the copy held beside standard.scad.
- The README at the same commit says the work is "licensed under the same license as Gridfinity, being a MIT License".
- Obligations: attribution (keep the notice). It is permissive, with no copyleft.

The first version of this note also cited a drawing under a non-commercial licence. It has been removed as a
source everywhere: from the table, the source rows, the selftest and this note.

| dimension | value | source (file: constant) |
|---|---|---|
| grid pitch | 42 mm | standard.scad: GRID_DIMENSIONS_MM |
| height unit | 7 mm | standard.scad: BASE_HEIGHT |
| bin outer per cell | 41.5 mm (0.5 mm gap) | standard.scad: BASE_TOP_DIMENSIONS, BASE_GAP_MM |
| bin corner radius | 3.75 mm | standard.scad: BASE_TOP_RADIUS |
| foot profile, bottom up | 45 deg 0.8, vertical 1.8, 45 deg 2.15 (4.75 high) | standard.scad: BASE_PROFILE |
| foot bottom | 35.6 mm | standard.scad: base_bottom_dimensions() (41.5 - 2 x 2.95) |
| foot corner radii | 3.75 / 1.6 / 0.8 | standard.scad: BASE_TOP_RADIUS, BASE_BOTTOM_RADIUS (the step radius follows from the profile) |
| stacking lip, tip up | 45 deg 0.7, vertical 1.8, 45 deg 1.9 (4.4 high, 2.6 deep) | standard.scad: STACKING_LIP_LINE |
| lip support under the tip | 1.2 mm | standard.scad: STACKING_LIP_SUPPORT_HEIGHT |
| baseplate cell / outer corner | 42 mm / 4 mm radius | gridfinity-baseplate.scad: BASEPLATE_DIMENSIONS, BASEPLATE_OUTER_DIAMETER |
| baseplate socket, bottom up | 45 deg 0.7, vertical 1.8, 45 deg 2.15, plus 0.35 clearance | gridfinity-baseplate.scad: _BASEPLATE_PROFILE |
| baseplate height | 5 mm | gridfinity-baseplate.scad: BASEPLATE_HEIGHT |
| magnet height / magnet hole | 2 mm / 6.5 mm dia, 2.4 deep | standard.scad: MAGNET_HEIGHT, MAGNET_HOLE_RADIUS, MAGNET_HOLE_DEPTH |
| screw hole | 3.0 mm | standard.scad: SCREW_HOLE_RADIUS |
| hole centre from cell edge | 8.0 mm | standard.scad: d_hole_from_side |
| wall | 0.95 mm (a parameter; this is its default) | standard.scad: d_wall |
| divider | 1.2 mm | standard.scad: d_div |

**What changed from the first version.** The removed drawing was the only source for three values:
- **Magnet diameter (6 mm): now a named gap.** No acceptable source fetched states the magnet itself. The hole
  (6.5 mm) and the magnet height (2 mm) come from standard.scad.
- **The "0.25 offset": dropped.** No code used it. The seated-height margin is now stated as plate height minus foot
  height, 5 - 4.75 = 0.25.
- **Foot bottom 35.6 and the foot radii: re-cited to standard.scad.** The values are unchanged.

No number used by the geometry changed, so no volume, mass or layout changed.

**The FreeCAD Gridfinity workbench.** It is information only, not a source.
- Licence: LGPL-2.1, confirmed from its LICENSE fetched at the recorded commit. That is open source and allows
  commercial use, but it is copyleft.
- Its solids were recorded earlier in `custom/reference/gridfinity-gui`.
- It differs from S2 in three places: the lip top is 1.5 + 0.4 against 1.9; the magnet hole is 6.2 against 6.5; the
  wall is 1.0 against 0.95. S2 is followed.

**How the parts are generated.** The bins and baseplates are generated from these numbers, printed in PLA by default.

- The 45-degree chamfers are taken exactly, and the corners are exact offset arcs.
- No internal fillet is modelled, so the volumes are exact for the generated shape.
- Check, 1 x 1 x 3 bin: 14339.4 mm3, 17.78 g. The LGPL-2.1 workbench's own 1 x 1 x 3 is 0.25 % larger (14375.6 mm3), a
  slightly different design. This is an information cross-check only.
- Check, 1 x 1 baseplate cell: 1379.4 mm3, 1.71 g.

## 2. What fits

Height units are checked two ways, and the smaller count is used:

- **Seated:** the bin sits on the plate under the clear height.
- **Entry:** the bin is carried in level through the front opening, above the plate, and then lowered into the
  sockets.

Loading a bin tilted is not checked. The cell count is floor(side / 42). The leftover becomes solid padding on the
plate, which is a zero-clearance fit. A print tolerance is a knob, `fit_clearance_mm`.

| space | floor used | cells | leftover (x / y) | height units (seated / entry) | baseplate |
|---|---|---|---|---|---|
| three-way cubby, in the floor well | well 180 x 140, on the floor panel | 4 x 3 | 12 / 14 mm | 28 / **26** | 180 x 140 x 5, 46.5 g, one piece |
| three-way cubby, on the rail tops | 180 x 183 | 4 x 4 | 12 / 15 | 26 / 25 | 57.9 g, but it **spans the 140 mm well unsupported**: not recommended, no floor check |
| bracket cubby | 170 x 200, flat floor | 4 x 4 | 2 / 32 | 17 / **16** (opening 127.4 high) | 170 x 200 x 5, 64.5 g, one piece |
| shelf unit 600 x 300 x 800, space 0 | 530 x 300 on the tiles | 12 x 7 | 26 / 6 | 48 / **47** | 530 x 300 x 5, 217.9 g, 2 tiles on the CORE One |

The shelf space has a 1 mm seam between tile rows, which the interior search reports as a "floor well". It is
narrower than a cell, so it is not used as a well, and the flat plate bridges it (named in the result).

## 3. Example fills

The parts are test inputs (typical figures), placed in the order given:

- NEMA 17, 42.3 x 42.3 x 72 mm, 350 g, x 6
- Arduino Uno, 68.6 x 53.4 x 15 mm, 25 g, x 10
- 608 bearing, 22 x 22 x 7 mm, 12 g, x 40
- M3x8 screws, x 100, as a bulk item

How the fill works:

- Bin sizes come from a small fixed set: footprints 1x1 up to 4x4, at 3 / 6 / 9 / 12 height units.
- The count per pocket comes from `mech-stowage-count`.
- Placement is simple row packing. The results are feasible layouts, **not maxima**.
- Bulk screws are skipped unless a packing fraction is given. That fraction is an uncited knob. With 0.3, one 1x1x6
  pocket holds 183 screws.

**Three-way cubby (well), 12 cells:**
- Bins: one 3x3x12 bin with 4 motors, and one 3x1x12 bin with 4 Arduinos.
- Not stored: 2 motors, 6 Arduinos, 40 bearings (no room left).
- Mass: 1.79 kg. The floor allows 28.2 kg, so it passes.
- Gridfinity parts: 291 g printed, USD 8.74 of PLA, about 36 h at the default 8 g/h.

**Bracket cubby, 16 cells:**
- Bins: one with 4 motors, two with 4 Arduinos each, and one 1x1x12 bin with 15 bearings.
- Not stored: 2 motors, 2 Arduinos, 25 bearings.
- Mass: 2.19 kg. The floor allows 27.2 kg, so it passes.
- Gridfinity parts: 412 g printed, USD 12.36, about 52 h.

**Shelf space 0, 84 cells:**
- Bins:
  - a 3x3x12 bin with 4 motors and a 3x2x9 bin with 2 motors;
  - a 3x2x12 bin with all 10 Arduinos;
  - a 2x1x12 bin with all 40 bearings;
  - with the knob, a 1x1x6 bin with the 100 screws.
- Everything asked for is stored, in 12 of the 84 cells.
- Mass: 3.53 kg. The six level-0 tiles share the load by the area under the plate. The weakest tile sets an allowable
  of 77.3 kg, so it passes.
- Gridfinity parts: 697 g printed, USD 20.90, about 87 h.

A part too big for any bin, such as a 1 kg spool, is reported and not dropped. A load over the floor allowable is a
fail with both numbers: twelve 3 kg test blocks in the three-way cubby give 36.22 kg against 28.21 kg, a **fail**.

## 4. Where it lives

- **mech** has three analyses:
  - `mech-gridfinity-part`: one bin or baseplate as a generated variant.
  - `mech-gridfinity-layout`: cells, margins, height units, print tiles and plate mass.
  - `mech-gridfinity-fill`: bins, placement, mass against the floor, and cost.
- **Seeding.** The cited table is seeded as two generated families plus one new DimensionSource row (gridfinity-baseplate.scad,
  MIT). The held standard.scad row is reused.
- **Floor and cost checks.** The floor check is `mech-panel-load-check`, and the cost is `mech-bom-cost`, run on the
  Gridfinity set written as one assembly. Both are run by name.
- **shelving** gains:
  - the rows ShelvingGridLayout (one per shelf space) and ShelvingBinPlacement (one per bin);
  - the analysis `shelving-gridfinity-record`, keyed by revision like the other shelving rows.
- `shelving-evaluate` does not call `shelving-gridfinity-record` yet. Wiring it in would mean editing
  `shelving_records.py`.

## 5. Gaps and rulings

- **Magnet diameter.** Not held: no acceptable source fetched states it.
- **Older catalogue rows (for Dustin).** The pre-existing catalogue rows from mxc-1 (`catalog_import.py`,
  `mech_catalog_seed.py`) and `upstream/gridfinity-rebuilt-910e22d/SOURCE.json` still give
  gridfinity.xyz/specification as their standard URL. Their numbers come from the MIT standard.scad, not from the
  drawing. Those rows were not changed in this pass.
- **Copyleft in the repo.** The FreeCAD workbench reference (LGPL-2.1) stays held and is used for information only.
- **Packing.** The packing is greedy, so a better layout may exist. Bins are not stacked on bins. Tilted loading is
  not checked.
- **Seated height.** It is conservative by up to 0.25 mm (5 - 4.75).
- **Floor checks.**
  - Creep is not rated. This is carried from the panel check.
  - The shelf load is shared over the tiles by plan area: an approximation.
  - A plate laid flat over the three-way well is not load-checked.
- **Print time.** It uses the stated default of 8 g/h, which is not measured.
- **Tiles.** The baseplate is split into tiles on cell lines, with nothing joining them.
- **The older catalogue family.** The catalogue family `gridfinity-baseplate` (mxc-1) holds a 4.75 mm plate. S2B gives
  5 mm (4.65 profile + clearance). The old row is left as it was.
- **Generated families (ruling).** The generated parts are their own families, `gridfinity-*-gen`. Should they become
  `parametric:` recipe families in `parametric_parts.py` / `part_source.py`? That would mean editing shared files
  another agent was changing.
