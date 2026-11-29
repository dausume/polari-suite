# Printed furniture proof (pfp) — sub-plan G of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** pfp-0 is absorbed into dma-6; a families slice (pfp-1b) is added before the cubby; slices are re-cut with tests. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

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
  - **the existing drawer example `mfx-3` with motion cases and checks** (`mech_motion_seed.py`: assembly `mfx-3-drawer-cassette` `:201-273`, motion cases `:113-147`);
  - Bench (MechBenchDesign);
  - FreeCAD relay for geometry / STEP;
  - parametric_parts (drilled plate, rod, rect tube, ...).
- **Shelf / wheel survey:** Malawey MIT repos, the 8020 cabinet playlist (`designs/mech-reference/SHELF_ASSEMBLY_SOURCES.md`).
- **Printers:** voron PrinterDefinition, printing_suite PrintProfile (to verify, and to become ManufacturingCapability
  rows in F2).

## 2. The proof set (small to mid storage, all printed)

| piece | what it proves |
|---|---|
| **Desktop organiser / cubby** (≤ one print volume per part, panels + printed corner cubes) | single-print parts, snap / screw joins, material + orientation choice |
| **Small shelf unit** (e.g. 600 × 300 × 800 mm) on printed lattice beams | beams longer than the bed: beams become **segments joined by splices** (sub-plan H); shelf deflection under load with printed E*I; creep flagged |
| **Drawer cabinet** (2–3 drawers, printed slides) | moving joints: slide joint, friction (core tribology), end stops; **animation** through the motion engine (reuse mfx-3) |
| **Hinged-door cabinet** | revolute joints, hinge families (the hinge GrabCAD references give dimensional facts), door sag |
| optional **rolling cart** | casters (purchased, as library parts), wheel / caster bracket families, tipping check |

Each piece is a ParametricAssembly over families (R1: today `ParametricAssembly` is an unused Python class, and
there is no hinge, caster, snap-fit, panel or printed-slide family; see slice pfp-1b), so width, depth, height, shelf count and drawer count are parameters.

## 3. Manufacturing realities (from ManufacturingCapability, F2 / F §1a)

Every limit below is read from the capability rows of the tools in the route; none is hard-coded per machine kind.
"Extruder" in his request meant whatever tool makes the part (ruling 2026-11-28), so printers, extruders, saws and
drills are all checked the same way.

1. **Dimensions.** No part exceeds the tool's envelope or stock limits in its chosen orientation. A beam lies flat along
   X, Y or the bed diagonal; a panel lies flat. Oversize parts are refused, naming the excess, or handed to aggregation
   (H).
2. **Printed extrusion shapes.** A printed "extrusion" is a lattice profile made as a prism. Max length comes from the
   envelope for that orientation; max cross-section from the footprint. Orientation sets the material condition
   (lying down = printed-XY in bending; standing up = printed-Z, weak in bending).
3. **Scales.** Minimum wall / tie / hole vs the tool's resolution (nozzle-width multiples for FDM); slot lips and
   overhangs within its overhang limit (45° lattice flanks already suit FDM); bridging spans.
4. **Tolerances and fits.** Hole shrinkage and clearances for pins, screws and slots come from the tool's tolerance rows
   per material; self-tapping into printed bores vs heat-set inserts (pull-out per material, cited where possible).
5. **Materials.** The chosen core material must be in the tool's material list; otherwise refused, naming both.
6. **Time and material.** Time and mass per part from volume and the tool's throughput (rough, labelled).
7. **Post-processing.** Routes include post-processing steps (support removal, insert installation, tapping, reaming,
   annealing, coating). Their effects on dimensions, features and material condition are applied before the checks;
   for example an annealed shelf beam uses the annealed property values and shrinkage.
8. **Make vs buy.** Any part may instead be ordered (a `procure` step against a supplier offering). Hardware (screws,
   inserts, casters, hinges if bought) is procure-only.
9. **Tool gap.** The manufacturing report lists, per part: made with owned tools; to order (price, lead time); needs
   aggregation; or needs a catalog tool we do not have.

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
  - parts list, each with its route (make / procure / post-process steps), orientation, piece count, time and material;
  - aggregated parts, with their joints;
  - every refusal named.

## 5. Slices

- **pfp-0** ManufacturingCapability seeds (Voron rows in `voron`; Nova Labs and the `dustin` / `starter-voron-0.2`
  access profiles as separate sample profiles, F §1a); route policy (makerspace FDM first when held, else Voron 0.2);
  every furniture piece run under both profiles, so the splice counts show the difference;
  feasibility analysis, orientation-aware, for families (beam, plate, panel, corner cube).
- **pfp-1** printed-lattice process rules (min wall / tie vs nozzle, overhang / bridging checks on the lattice tree);
  printed material condition from orientation.
- **pfp-2** organiser / cubby assembly (single-print parts), joints, manufacturing report.
- **pfp-3** shelf unit with spliced printed beams (needs agg-1), load deflection with coverage gating, creep requirement
  added.
- **pfp-4** drawer cabinet, slides and animation (reuse mfx-3 / motion runs), friction from core tribology; drawers and
  doors driven by ghost actuators (F9), reporting the force needed to open them.
- **pfp-5** door cabinet with hinges; optional cart.
- **pfp-6** pages: assembly scene + animation + manufacturing report.
- Every piece also gets its instruction set (sub-plan J): step animations and sheets. Acceptance includes a person
  building the cubby from them.

## 6. Decisions for Dustin

- **D-pfp-1** RESOLVED 2026-11-28: "extruder" was not a specific term; every manufacturing tool gets its limits defined
  (materials, tolerances, scales, dimensions) as ManufacturingCapability rows (F §1a). The proof uses the printers.
- **D-pfp-2** Which printers to model first (bed sizes decide splice counts); same list as D-dma-3.
- **D-pfp-3** Default printed material for structure (PETG vs PLA; R1: PA-CF is not in the core model, `pa6-gf30` is, and only `pla` / `petg` have printed conditions) and the shelf design load.
- **D-pfp-4** Which three storage pieces form the acceptance set (recommended: cubby, spliced shelf, drawer cabinet).
