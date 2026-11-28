# Handoff: Embedded Systems app planning review (2026-11-28, econ)

## Your job

Review and refine the Embedded Systems app plan set against the actual code, as a planning specialist.
- Inspect the code each plan cites.
- Correct wrong anchors and assumptions.
- Tighten the slices so each is buildable and testable.
- Surface the decisions Dustin must make.

Do not build features unless Dustin asks. Do not commit or push unless he asks.

## Priority update (2026-11-28, later the same day)

Dustin re-ordered the work:
1. **F** `DATA_MODEL_ALIGNMENT_PLAN.md`: re-align the data models so an electronics merge is possible later. Build no
   electronics.
2. **G** `PRINTED_FURNITURE_PROOF_PLAN.md` with **H** `PART_AGGREGATION_PLAN.md` and **J** `ASSEMBLY_INSTRUCTIONS_PLAN.md`
   (step animations and dimensioned instruction sheets; Dustin finds written assembly instructions hard to follow, so
   this is critical, not cosmetic): prove the mechanics with small-to-mid
   printed storage furniture (assembly, animation, loads), within real machine limits (build volume; printed extrusion
   shapes; real extruder limits), and aggregate oversize parts from printable pieces (splices with two-way screws,
   panels on beam grids, keys, snap-fits only for light duty).
3. Then I `VORON_DIGITAL_TWIN_PLAN.md`: full Voron 0.2 model and simulations first (most of it exists: mech/custom/chassis,
   mech/custom/voron, ~/collab/voron-*), then the full Voron 2.4; builds of equivalents. The SV08 (owned) is a variant of the
   2.4 model; its capability row and the Nova Labs machines (capability-only) are seeded NOW with pfp-0. Tool access is
   per user (owned / makerspace / self-manufacturable / purchasable), F §1a-1b.
4. Then B / C / D / E (electronics mounting, joining, wiring, crucible pilot); after I.

Review F, G and H first. Their open decisions are D-dma-1..4, D-pfp-2..4, D-agg-1..3 and D-dma-6, D-asi-4 (D-vtw-1..5, D-dma-2/3/5 resolved).

**D-pfp-1 is resolved (Dustin, 2026-11-28):** "extruder" was not a specific term. Every manufacturing tool gets its
limits defined (materials, tolerances, scales, possible dimensions) as `ManufacturingCapability` rows, so a feasibility
analysis can say whether a part can be made with the tools we have, and which tool we would need if not. See F §1a.

## Where the reference snapshot is

Everything as of this handoff is on branch **`mech-central`**:
- `github.com/dausume/Polari-Framework` (framework);
- `github.com/dausume/polari-suite` (plans, handoffs, designs/mech-reference);
- the frontend's isle-core remote (`isle-core:isle-generic-frontend`).

## Read first

- Rules memory:
  - `~/.claude/projects/-home-dausume/memory/polari-foundations.md`
  - `polari-write-rules.md`
  - `polari-fem-not-freecad.md`
  - `material-model-arc.md`
  - `embedded-systems-app.md`
- The plans, all in `~/mech-suite/AI-Notes/plans/` (on mech-central; F, G and H added after the first snapshot):
  - `EMBEDDED_SYSTEMS_APP_PLAN.md`: the umbrella. §9 lists what to verify in code first.
  - A `MATERIALS_UNIFICATION_PLAN.md`: partly built. Its §5 is the progress log.
  - B `ELECTRONICS_MECH_MOUNTING_PLAN.md`
  - C `BOARD_JOINING_CONNECTORS_PLAN.md`
  - D `WIRING_HARNESS_PLAN.md`
  - E `CRUCIBLE_POUR_TEST_CASE_PLAN.md`: the pilot test case (deferred).
  - F `DATA_MODEL_ALIGNMENT_PLAN.md`: NOW.
  - G `PRINTED_FURNITURE_PROOF_PLAN.md`: NEXT.
  - H `PART_AGGREGATION_PLAN.md`: with G.
- Related existing plans in the same folder: ELECTRONICS_APP, BENCH_BOARDS, BREADBOARD_BUILD, DRIVERS_AND_ESD,
  PCB_FROM_SCRATCH, KICAD_INTERCHANGE, HARDWARE_SYSTEM_PINS, MECH_FREECAD_INTERCHANGE (its §3 maps electronics rows to
  mech rows), PART_ARCHETYPES, GEARS (planetary = gr-6), M2 (crucible hoist), shelved/WAX_MOLD_NESTING.

## Where the code is (important)

- **The code the plans cite is `~/mech-app/framework`, branch `econ/mech-app-20261126`.** Frontend is
  `~/mech-app/frontend`. Status doc: `~/mech-app/MECH_APP_INTEGRATION.md`.
- `~/mech-suite` is a suite checkout on branch `codex/mech-freecad-desktop`. It holds the plans, NOT the newest framework
  code. Don't review code there.
- Older duplicate plan copies exist in `~/polari-suite/AI-Notes`. Ignore them.

## State of the work (committed: framework 6ca292fa on econ/mech-app-20261126, pushed as mech-central)

`~/mech-app/framework` has 9 modified and 21 new files/directories:
- **Materials (sub-plan A, slices mat-0/1/2/6/7/8/9):**
  - `materialsScience/material_vocabulary.py`, `material_sections.py`, `material_view.py`, `material_coverage.py`,
    `selftest_material_model.py`;
  - edits to `materials_basis.py` (MSM aliases_json), `property_meanings.py`, `engines/fem_engine.py` (orthotropic path),
    `polariApiServer/polariServer.py` (class registration and seeds);
  - `modules/composition/custom/data_refs.py` (falls back to the core model);
  - `modules/mech/custom/material_core.py` plus its selftest; `material_registry.py` (MSCI_REFS = CORE_NAMES);
  - regenerated `mech_material_seed.py`;
  - page `/display/materials` (`mech_material_model_page.py`, `mech_material_model_seed.py`).
- **Extrusions:**
  - `modules/mech/custom/families/extrusion_lattice.py`, `extrusion_beam.py`, `extrusion_fittings.py`;
  - `custom/extrusion_rows.py` plus its selftest;
  - `objects/extrusion/*` (13 classes);
  - `mech_extrusion_{basis,seed,page}.py`, page `/display/mech-beams`.
- **Corner cube family:** `families/corner_cube.py` plus its unit and native selftests.
- `modules/mech/polari-app.json` and `mech_motion_seed.py` wire all of the above.

Selftests: all green at handoff. Host commands, from `~/mech-app/framework`, prefix `PYTHONPATH=.:modules python3 -m`:
- `mech.custom.extrusion_rows_selftest` (about 3 min)
- `mech.custom.material_core_selftest`
- `mech.custom.families.corner_cube_selftest`
- `mech.mech_material_selftest`
- `composition.composition_selftest`
- `mech.custom.library_rows_selftest`
- `materialsScience.selftest_material_model`
- `materialsScience.selftest_materials_basis`
- `materialsScience.selftest_standard_materials`
- `materialsScience.selftest_fem_elasticity`
- `materialsScience.selftest_material_detail`

FreeCAD-side checks run with `~/opt/freecad/bin/freecadcmd`, for example `corner_cube_native_selftest.run(...)`.

**Not verified:**
- No backend boot. Boot takes about 20 min with `POLARI_LAZY_BOOT=on` and listens on port 3000.
- The new pages have not been clicked through.
- No `pol modules conform`.

## Known facts the review should rely on (verified in this session)

- `motors/m2_lift` already models a crucible hoist: CrucibleHoistRequirement, 2.0 kg, drum r 15 mm, worm 30:1
  self-locking η 0.4, pulley 2:1; `hoist_report`, `lift_proof`, a 24 h hold gate (`objects/m2_lift/_shared.py:12-205`).
- `gears/custom/planetary.py` has planetary_ratio and configurations, but no planetary train is seeded, and `solve_train`
  refuses planetary chaining (`gear_kinematics.py:46, ~227`).
- `casting` simulate_fill accepts only geopolymer-slurry and water-test (`objects/fill_sim/_shared.py:9-62`).
- No crucible, heater, temperature-sensor, standard mold block or pour-opening objects exist anywhere.
- Boards:
  - Uno R3 outline 66.04 × 50.80 and 3 cited mounting holes (a 4th is an uncited knob) in `board/custom/pv_shapes.py:218-331`;
  - breadboard seeds in `electrodevice/objects/layout/_board_seeds.py`;
  - protoboard and pcb BoardModel kinds are reserved;
  - no Z, thickness or 3-D refs;
  - no electronics row references a mech or composition row;
  - `board/custom/bench_mount.py` does 2-D board-on-board only.
- `SimSpaceBindingDefinition` is not used by any electronics module.
- There are no row classes for wires, harnesses, connector housings or solder joints; no thermocouple amplifier, SSR or
  stepper-driver rows beyond PartBoard driver kinds (ULN2003); and no wire length, gauge or bend radius.

## Dustin's standing rules (apply to every plan revision)

- Polari rows + python analyses (AnalysisDefinition / SolutionDefinition) + no-code pages. No custom APIs, no direct DB
  writes (use attributes + `schedule_persist`). Modules reference each other by name only.
- Never remove existing functionality without a tested replacement. FEM stays in materialsScience, never FreeCAD FEM.
- Derive-or-cite; honest refusals that name the knob. Licence: no NC or personal-use sources; take dimensional facts
  only, never copy geometry or code.
- One material model: parts reference core materials; incomplete is allowed but must be tracked. Physics runs gate on
  `material_coverage.assert_valid` (valid / provisional / invalid / excluded).
- Parts are math families (MathShape CSG + Matrix rows, native FreeCAD check, selftest), so sizes vary by function.
- Firmware is out of scope for the pilot's first pass.

## Open decisions (proposals, not rulings)

- D-esa-1..6 (umbrella §5).
- D-emm-1..3, D-bjc-1..3, D-wrh-1..3.
- D-cpt-1..5, the most consequential being D-cpt-1: the planetary is not self-locking, so the hoist needs a brake,
  worm + planetary, or stepper hold with a drop analysis.
- Materials: D-mat-4 (move core seeds to a materialsScience seedPairs manifest) and D-mat-5 (retire the mirrored
  properties_json after parity).

## Suggested review order

1. Umbrella §9 checks in code.
2. Sub-plan E's "exists" table, line by line.
3. B and C schemas against composition.InterfaceDefinition / MechPartInstance.
4. D's reliance on the extrusion slot runs.
5. A's remaining slices mat-3/4/5.

Then return a revised plan set and a decision list for Dustin.
