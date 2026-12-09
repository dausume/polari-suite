# Embedded Systems app (esa): mechanical + electronics + materials as one app — umbrella PLAN, 2026-11-28

> **Review R1 (2026-11-28):** checked against the code. Sections 2, 5 and 6 stand. Slices F / G / H / J are re-cut, and 20 decisions (R-1..R-20) are open; anchors below are corrected in place. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN.**

**Re-ordered 2026-11-28 (his words):** "We do not want to do everything to merge electronics and mechanics until after
we proof mechanics at least sort of works with some furniture model assembly and animation anyways. But what we want to
do is re-align the data models so we are capable of doing that merge later." The order is now:
1. **F** data-model alignment;
2. **G** printed-furniture proof, with **H** part aggregation;
3. then B / C / D / E (electronics mounting, joining, wiring, crucible pilot), which stay as written but are deferred.
The electronics merge remains the end goal; §6 below is the long-range order.

- Nothing here is built, except the materials sub-plan's first slices (see §4).
- Written from two read-only code surveys of `~/mech-app/framework` (econ branch `econ/mech-app-20261126`), so the
  file:line anchors refer to that tree.
- A planning-specialised review pass will re-inspect the code against this plan; §9 lists what it should check first.

## 0. His words (2026-11-28, quoted)

> "if we are already merging materials, perhaps we should also be looking at ways we need to merge electronics as well.
> We should look at ways we mount simulations and boards custom, breadboards, protoboards, pcbs, etc, from electronics
> into mechanical models. And we also should look at the mechanical portion needed for more complex electronics like
> sautering to merge two pcbs with joins and things like custom printed connectors made from open source models and
> purchasable standard models we need."
>
> "a sample electronic that acts as a way to test that combining different PCBs can be mounted onto protoboards with
> sauter and then the protoboards and breadboards being able to generically be mounted to beams with particular mounts,
> and possibly sensor specific mounts that get connected to another electronic via wiring while accounting for that
> wiring both at the mechanical level (ensuring it stays tight and organized with brackets if needed and guided through
> the chassis as needed)."
>
> "What I'd like to start designing first is a crucible-like pulley where the crucible is made of aluminum, we will want
> to heat it and be able to detect when it gets to temperature, and then be able to lift it. … the aluminum crucible
> filled with wax can be lifted and then moved and poured into a standard sized mold block with a standard opening …
> all of the sub-assemblies and parts defined in a way so that the mold can have wax poured into it easily and
> repeatedly. And we can re-use the models as math models to define various sizes of crucibles and mold slots."
>
> "We are not at first trying to solve exactly how this works in terms of firmware, just trying to generally be able to
> mount an arduino which we already have modelled with a breadboard we already have and tentative placement for the
> different sensors and actuators … I think we have planetary gear boxes we could use to amplify lift capability."

Standing rules that apply throughout ([[polari-foundations]], [[polari-write-rules]], [[polari-fem-not-freecad]]):
- Row classes plus python analyses wrapped as AnalysisDefinition / SolutionDefinition, and no-code pages. No custom APIs
  and no custom DB patterns.
- Modules reference each other by NAME through `manager.objectTables`, never by import.
- Nothing is removed without a tested replacement.
- Structural, thermal and FEM work goes through materialsScience engines, never FreeCAD FEM.
- Derive-or-cite, with an honest refusal that names the knob.

## 1. The thesis

Mechanical and electronic design meet in ONE place: **a part placed in 3-D that has physical interfaces.** Today:
- **Mech** already has the 3-D placement (`MechPartInstance.placement_json`) and physical joints (`MechJoint` →
  `composition.InterfaceDefinition`). Its materials are now the shared core model (sub-plan A).
- **Electronics** has 2-D board-frame geometry:
  - `BoardFoothold` x_mm / y_mm;
  - `PcbBoard` outline / thickness;
  - `BreadboardLayout` pitch;
  - the Uno R3 outline 66.04 × 50.80 mm and 3 cited mounting holes (`board/custom/pv_shapes.py:217-225` constants, `:320-343` builder; a fourth hole at (14.0, 48.0) is an uncited knob);
  - board-on-board mounting in 2-D (`board/custom/bench_mount.py`).

  It has no Z, no thickness for devboards, no 3-D model ref, no cables, and **no row that points at a mech or
  composition row**.
- **The only bridge today is a table in a plan** (`MECH_FREECAD_INTERCHANGE_PLAN.md:120-133`: Bench→MechAssembly,
  BenchBoard→MechPartInstance, BoardFoothold→MechFeature, BenchConnection→MechJoint).

So the app is not a new stack. It is **links + a few missing physical objects** in four places:
1. every board-like thing becomes a mech part instance;
2. every electrical connection that is also a physical join becomes an interface;
3. every wire becomes a routed physical object;
4. every part draws its properties from the one material model.

## 2. App shape

- **Module `embedded` (new, thin), manifest `modules/embedded/polari-app.json`.** It requires mech, board,
  electrodevice, pcb, composition, gears, motors and casting (by name), and owns only the cross-domain rows and pages:
  - board placements in assemblies;
  - wiring harnesses;
  - the pilot test case.
- **Electronics** stays where it is: the `electronics` app manifest from ELECTRONICS_APP_PLAN over board, pcb,
  electrodevice and friends. **Mech** stays in `mech`.
- The Embedded Systems app manifest composes electronics + mech + embedded, like the electronics app is planned to compose its twelve
  modules. (Review R1: no `electronics` app manifest exists yet; the nearest built example is
  `uno_core_demo/polari-app.json`, and suite compositions are rows in `suiteapps/suiteapps_seed.py`.)
- **Recommendation D-esa-1:** a separate `embedded` module, not cross-links planted inside board or mech. This keeps each
  domain module importing nothing from the other.

## 3. Sub-plans

| id | plan | arc | scope |
|---|---|---|---|
| A | `MATERIALS_UNIFICATION_PLAN.md` | mat | One core material (MaterialsScienceMaterial) with section / value / constituent sub-objects; coverage per physics. **Partly built** (§4). |
| B | `ELECTRONICS_MECH_MOUNTING_PLAN.md` | emm (deferred) | Boards, breadboards, protoboards and PCBs as 3-D parts: thickness, mounting holes, standoffs, carrier plates, beam/slot mounts, sensor mounts; simulations bound into mech scenes. |
| C | `BOARD_JOINING_CONNECTORS_PLAN.md` | bjc (deferred) | Solder joints and board-to-board joins as interfaces; connector catalogue (standard purchasable + open-source models); custom printed connectors as math families. |
| D | `WIRING_HARNESS_PLAN.md` | wrh (deferred) | Wires and cables as physical objects (gauge, length, bend radius, slack); routing through the chassis along beam slots, clips and brackets; net ↔ wire binding. |
| F | `DATA_MODEL_ALIGNMENT_PLAN.md` | dma | **NOW.** Re-align mech data so the electronics merge needs no redesign later: finish materials for printing, ManufacturingCapability rows for every tool (materials, dimensions, scales, tolerances) with a feasibility / tool-gap analysis, open feature / interface vocabularies with reserved electrical kinds, typed part sources, process route per part, one sim binding, the electronics → mech naming map as data. |
| G | `PRINTED_FURNITURE_PROOF_PLAN.md` | pfp | **NEXT.** Small-to-mid storage furniture, all 3-D printed (including printed extrusion shapes), within real machine limits; assembly, animation, loads, manufacturing report. |
| H | `PART_AGGREGATION_PLAN.md` | agg | **With G.** Oversize parts from printable pieces: beam splices (core stud "two-way screws", splice plates), panels on beam grids, keys, snap-fits for light duty; joint models and effective stiffness. |
| I | `VORON_DIGITAL_TWIN_PLAN.md` | vtw | Fleet capability rows (Nova Labs Prusa / Bambu / Folgertech / resin machines, capability only) NOW with pfp-0. SV08 (owned) is a variant of the full 2.4 model. Full models AFTER G: Voron 0.2 first (most of its model exists in mech/custom/chassis), then Voron 2.4 (frame, CoreXY motion, electronics, Klipper in the loop, build report for an equivalent): the first full embedded-systems target. |
| J | `ASSEMBLY_INSTRUCTIONS_PLAN.md` | asi | **With G, then I.** Autogenerated for every defined assembly and composed from sub-assembly instruction sets (referenced by hash, build N×, overrides on top, coverage report). From one set of assembly-step rows: step-by-step animations per sub-assembly and overall (drill-down), and generated instruction sheets (dimensioned part drawings from family parameters, tolerances where known, actual-size hardware, picture steps, checks), for builders of any background. The first full set is the cubby; then Dustin's Voron 0.2 kit build. |
| K | `CONTACT_AND_FASTENING_PLAN.md` | cft | **With F, G and J** (added 2026-11-28). Fastening: torque ↔ preload, joint checks (screw tension, thread stripping, crushing under the head, slip, separation), a torque-angle run, loss of preload. Contact: joint reactions, contact pressure, insertion force, compliant stops, FEM contact, and a spike on a general multi-body contact engine. These become checks on each assembly step. |
| E | `CRUCIBLE_POUR_TEST_CASE_PLAN.md` | cpt | *(deferred until G is proven)* The pilot: heated aluminium crucible, temperature sensing, planetary-assisted hoist, traverse, tilt-pour into a standard mold block; Uno + breadboard on the frame. Exercises A-D. |

Existing plans these build on (read before slicing):
- ELECTRONICS_APP_PLAN, BENCH_BOARDS_PLAN, BREADBOARD_BUILD_PLAN, DRIVERS_AND_ESD_PLAN (board-on-board drv-2),
  PCB_FROM_SCRATCH_PLAN, KICAD_INTERCHANGE_PLAN, HARDWARE_SYSTEM_PINS_PLAN (enclosure levels E0–E5), PROTOTYPING_VIEWS_PLAN;
- MECH_FREECAD_INTERCHANGE_PLAN, MECH_KIT_PARTS_CATALOGUE, PART_ARCHETYPES_PLAN;
- GEARS_PLAN (planetary = gr-6), M2_PLAN (crucible hoist), shelved/WAX_MOLD_NESTING_PLAN, MVW_PRINT_SIM_PLAN,
  TEMPERATURE_PLAN;
- `~/mech-app/MECH_APP_INTEGRATION.md` (mech app status on econ).

## 4. What is already built that this leans on (econ, committed at `6ca292fa6` = `mech-central`, 2026-11-28)

- **Materials (A, slices mat-0, 1, 2, 6, 7, 8, 9):**
  - core sections and values;
  - 66 mech materials with parity;
  - orthotropic FEM;
  - wood/PP (anthracite), wood/PE, glass/PU FRP, stainless, aluminium alloys, structural steels, PA6-GF30, printed PLA/PETG;
  - coverage grading (valid / provisional / invalid / excluded) with gap lists; page `/display/materials`.
- **Extrusion beams** (`mech/custom/families/extrusion_lattice.py`, `extrusion_beam.py`):
  - N × M lattice profiles: cells, cores, sides, boundaries, junctions;
  - segments along the axis with transition rules;
  - slot runs;
  - any core material;
  - page `/display/mech-beams`.
- **Fittings** (`extrusion_fittings.py`): joining plates reproducing published OpenBuilds / 8020 plates; end caps; flush
  slot covers.
- **Corner cube family** (`corner_cube.py`): source-measured 2020/3030 configs plus derived sizes.

## 5. Spine decisions (recommendations for Dustin)

- **D-esa-1** One thin `embedded` module owns the cross-domain rows. Domain modules stay import-free of each other.
- **D-esa-2** A board on a mechanical model IS a `MechPartInstance` whose variant is generated from the board's own
  geometry rows:
  - BoardOutline / PcbBoard outline plus a thickness;
  - mounting holes as MechFeatures;
  - footholds as MechFeatures of kind `electrical-contact`.

  The board rows remain the electrical truth; the mech instance names them (`board_model_ref`, `board_instance_ref`).
- **D-esa-3** Every physical join that is also electrical — solder joint, header mate, screw terminal, crimp — is ONE
  `composition.InterfaceDefinition`. The electrical side (BenchConnection / SystemLink) and the mechanical side (MechJoint)
  both reference it. `solder` is already a retention scheme (and a mech feature kind); `crimp`, `header-mate`, `screw-terminal`
  and `press-fit-pin` are the new ones (review R1, R-12).
- **D-esa-4** A wire is a mech part (its own material, cross-section and length) on a routed path. Its two ends are
  interfaces. Its net is a name link to the electrical net.
- **D-esa-5** The pilot (E) is the acceptance case for B, C and D: each sub-plan's slices are ordered so the pilot can be
  assembled as early as possible with tentative placements, and refined after.
- **D-esa-6** Firmware is out of scope for the pilot's first pass. The pilot only proves that the Uno + breadboard,
  sensors and actuators mount, wire and fit (his words). Firmware binds later through the existing hwnocode /
  FirmwareSolution path.

## 6. Phases (long range; the 2026-11-28 re-order puts F, then G + H, before phase 1)

1. **Spine.**
   - emm-0/1: board → MechPartInstance, Uno and breadboard as 3-D parts.
   - bjc-0: interface kinds solder / crimp / header-mate.
   - wrh-0: wire rows.
   - Pilot cpt-0: frame and layout skeleton with tentative placements.
2. **Physical completeness.**
   - Thickness / standoffs / carrier plates and beam mounts (emm-2/3).
   - Connector catalogue (bjc-1/2).
   - Harness routing with clips (wrh-1/2).
   - Pilot crucible + mold families and hoist with planetary stage (cpt-1/2/3).
3. **Physics.**
   - Thermal: crucible heating and wax melt.
   - Lift: reflected inertia, holding torque, brake.
   - Pour: tilt torque, fill.
   - Wire: ampacity and temperature.
   - All through materialsScience / motors / casting engines, with material coverage gating every run.
4. **Views and walkthroughs.** A 3-D assembly scene with boards; build walkthrough steps (BREADBOARD_BUILD_PLAN style)
   extended to mechanical mounting and wiring.
5. **Firmware binding (later).** Pilot sensors and actuators become BoardPins / nets; hwnocode solution; twin; real hardware.

## 7. Cross-cutting rules for every sub-plan

- **Math families first.** Every new physical part (crucible, mold block, standoff, clip, connector housing, carrier
  plate) is a mech family: parameters → MathShape CSG + Matrix rows, a native FreeCAD check, and a selftest. That way
  sizes vary by function, as the extrusion / fittings / corner cube work does.
- **Licence rule.** Open-source references must not be NC or personal-use. Take dimensional facts and rules, never copy
  geometry or code. Vendor CAD is used under the vendor's terms and is never redistributed.
- **Material coverage gates physics.** A run states the physics it needs and calls `material_coverage.assert_valid`.
  Provisional reasons are echoed on the result, and invalid or excluded refuse.
- **Units:** mm in part definitions, cm in MathShape rows, SI in material values.

## 8. Decisions for Dustin (collected; each sub-plan has its own list)

- D-esa-1..6 above.
- B, C, D and E each end with their decision list.

## 9. What the review pass should verify in code first

1. That `MechPartInstance.placement_json` and `MechJoint.interface_ref` can carry a board without schema change, beyond
   the new `board_*` refs.
2. Whether `bench_mount` (board/custom/bench_mount.py) can be generalised to a 3-D placement, or must stay 2-D and be
   mirrored.
3. Whether `composition.InterfaceDefinition` retention schemes are an open vocabulary (`interface/_shared.py:13`). **Answered (R1):** a tuple in code that
   `InterfaceDefinition` does not validate; it already contains `solder`.
4. The `motors/m2_lift` hoist rows (`objects/m2_lift/_shared.py`: seeds `:12-84`, `hoist_report` `:91-204`, `lift_proof` from `:205`): reuse as the pilot hoist's requirement source
   vs a new requirement.
5. `gears` planetary: `planetary_ratio` exists, but `solve_train` refuses planetary chaining
   (`gear_kinematics.py:43-46` chainable list, refusal `:217-227`). The pilot needs that lifted (gr-6, which is
   "planetary + worm" in GEARS_PLAN).
6. `casting` fill sim refuses metals and has no wax material (`objects/fill_sim/_shared.py`: priors `:9-16`, refusal `:54-59`). The pilot needs a
   wax pour material.
7. Breadboard / protoboard / pcb `BoardModel` kinds are partly **reserved** (`electrodevice/objects/layout/_board_seeds.py`).
8. Where plans live for the econ mech-app branch, versus this suite copy. **Answered (R1, R-18):** code is `~/mech-app/framework` on
   `econ/mech-app-20261126` = `origin/mech-central`; these plans are `~/mech-suite` at the suite's `mech-central` tip.
