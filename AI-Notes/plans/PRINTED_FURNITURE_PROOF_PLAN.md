# Printed furniture proof (pfp) — sub-plan G of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

Status: **PLAN.** This is the NEXT test case, after data-model alignment (sub-plan F) and before any electronics work.

His words (2026-11-28): "make certain varying kinds of storage solutions and simulations of the furniture we wanted to
make work, simulating making furniture that is small to mid size using pure 3D printing (including 3D printing the
extrusion shapes) while accounting for the realities of the manufacturing machine in question. We cannot make parts
bigger than the print size, and extrusions cannot be made that are larger than what is capable of being put through an
extruder."

## 1. What exists to build on (econ tree; verify in review)

- **Extrusion beams:** lattice profiles, beams with segments and transition rules, slot runs, fittings (joining plates,
  end caps, slot covers), corner cube family, any core material with mass and E*I (`mech/custom/families/extrusion_*`,
  `corner_cube.py`, `/display/mech-beams`).
- **Materials:** printed PLA / PETG with printed-XY / printed-Z conditions (knobs), PA6-GF30; coverage grading
  (`/display/materials`).
- **Assembly and motion:**
  - MechAssembly / MechPartInstance / MechJoint;
  - the 1-DOF motion engine;
  - **the existing drawer example `mfx-3` with motion cases and checks** (`mech_motion_seed.py:89-240`);
  - Bench (MechBenchDesign);
  - FreeCAD relay for geometry / STEP;
  - parametric_parts (drilled plate, rod, rect tube, ...).
- **Shelf / wheel survey:** Malawey MIT repos, the 8020 cabinet playlist (`designs/mech-reference/SHELF_ASSEMBLY_SOURCES.md`).
- **Printers:** voron PrinterDefinition, printing_suite PrintProfile (to verify, and to become MachineCapability rows in
  F2).

## 2. The proof set (small to mid storage, all printed)

| piece | what it proves |
|---|---|
| **Desktop organiser / cubby** (≤ one print volume per part, panels + printed corner cubes) | single-print parts, snap / screw joins, material + orientation choice |
| **Small shelf unit** (e.g. 600 × 300 × 800 mm) on printed lattice beams | beams longer than the bed: beams become **segments joined by splices** (sub-plan H); shelf deflection under load with printed E*I; creep flagged |
| **Drawer cabinet** (2–3 drawers, printed slides) | moving joints: slide joint, friction (core tribology), end stops; **animation** through the motion engine (reuse mfx-3) |
| **Hinged-door cabinet** | revolute joints, hinge families (the hinge GrabCAD references give dimensional facts), door sag |
| optional **rolling cart** | casters (purchased, as library parts), wheel / caster bracket families, tipping check |

Each piece is a ParametricAssembly over families, so width, depth, height, shelf count and drawer count are parameters.

## 3. Manufacturing realities (from MachineCapability, F2)

1. **Build volume.** No printed part exceeds the machine's envelope in its chosen orientation. The check is
   orientation-aware: a beam lies flat along X, Y or the bed diagonal; a panel lies flat. An oversize part is refused,
   naming the excess, or handed to aggregation (H).
2. **Printed extrusion shapes.**
   - A printed "extrusion" is a lattice profile printed as a prism. Max length = the longest usable line in the build
     volume for that orientation.
   - Orientation sets the material condition: lying down = layer lines along the length (printed-XY in bending);
     standing up = printed-Z (weak in bending).
   - Max cross-section = what fits the bed footprint. Minimum wall / tie = nozzle-width multiples; slot lips and
     overhangs within printable angles (45° flanks in the lattice slots already suit FDM); bridging spans.
3. **Real extruders** (if "extruder" means a profile / pellet extruder, D-pfp-1): a die circumscribing circle and a
   throughput limit cap the cross-section. Length is unlimited but cut to transport length. That is a second
   MachineCapability kind against the same lattice profile.
4. **Tolerances and fits.** Printed hole shrinkage and clearances for pins, screws and slots (fit classes as data per
   machine / material); self-tapping into printed bores vs heat-set inserts (pull-out per material, cited where possible).
5. **Time and material.** Print time and filament mass per part, from volume and machine speed (rough, labelled).

## 4. Simulation and acceptance

- **Assembly:** every part placed, every joint defined; DOF solver confirms the intended mobility (fixed frame, 1-DOF
  drawers / doors).
- **Animation:**
  - drawer open / close;
  - door swing;
  - the motion engine with friction from core tribology;
  - checks: no-collision / end stops;
  - shown in the 3-D scene.
- **Static loads:**
  - shelf with a stated load (e.g. 10–20 kg) → beam / panel deflection and stress (FEM through materialsScience, gated
    by material coverage);
  - joints checked by the aggregation joint models (H).
- **Honesty:** polymer creep under sustained load is a tracked gap. Add a `creep` physics requirement to the coverage
  table; until creep data exists, long-term shelf loads are graded invalid / provisional and shown as such.
- **Manufacturing report per assembly:**
  - parts list, each with machine, orientation, piece count, print time and filament;
  - aggregated parts, with their joints;
  - every refusal named.

## 5. Slices

- **pfp-0** MachineCapability seeds (2–3 real printers, cited build volumes); orientation-aware fit check for families
  (beam, plate, panel, corner cube).
- **pfp-1** printed-lattice process rules (min wall / tie vs nozzle, overhang / bridging checks on the lattice tree);
  printed material condition from orientation.
- **pfp-2** organiser / cubby assembly (single-print parts), joints, manufacturing report.
- **pfp-3** shelf unit with spliced printed beams (needs agg-1), load deflection with coverage gating, creep requirement
  added.
- **pfp-4** drawer cabinet, slides and animation (reuse mfx-3 / motion runs), friction from core tribology.
- **pfp-5** door cabinet with hinges; optional cart.
- **pfp-6** pages: assembly scene + animation + manufacturing report.

## 6. Decisions for Dustin

- **D-pfp-1** "Extruder" = the 3-D printer printing extrusion shapes, or a real profile / pellet extruder as well?
  Recommended: plan both as MachineCapability kinds, prove the printer first.
- **D-pfp-2** Which printers to model first (bed sizes decide splice counts).
- **D-pfp-3** Default printed material for structure (PETG vs PLA vs PA-CF) and the shelf design load.
- **D-pfp-4** Which three storage pieces form the acceptance set (recommended: cubby, spliced shelf, drawer cabinet).
