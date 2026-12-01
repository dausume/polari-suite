# Embedded Systems plan set: review R1 against the code, 2026-11-28

Status: **RULED 2026-11-28, building started.** Dustin: "Go with your recommendations", so R-1 to R-20 are ruled as
recommended, and §4 is now the slice list in force (it replaces the slice lists inside the individual plans). He also
added scope: contact forces and fastening torque are to be simulated, not left as gaps; see sub-plan K,
`CONTACT_AND_FASTENING_PLAN.md` (slices cft-1 to cft-10), which changes R-4 as noted there. Build progress is in §8.

This is the planning-specialist pass the umbrella plan (§9) asked for. It covers
EMBEDDED_SYSTEMS_APP_PLAN and sub-plans A–J.

- **Code tree checked:** `~/mech-app/framework`, branch `econ/mech-app-20261126` at `6ca292fa6`, clean, equal to
  `origin/mech-central`. All `file:line` anchors below refer to it, relative to `modules/` unless they start with `/` or `~`.
- **Plans checked:** this folder, at `c8e8eef` (= `origin/mech-central` of the suite).
- **What was run:** eight mech selftests on the host (§7), and one headless TechDraw probe (§3.6). Everything else is from
  reading code. Nothing in either repo was changed except the plan files in this folder (uncommitted).
- **How to use this file:** §1 is the verdict. §2 is the decision list for Dustin. §3 holds the findings behind them.
  §4 is the revised slice set, each slice with what it reuses and the test that proves it. §5 lists the anchor
  corrections already applied in the plan files.

## 1. Verdict

The thesis and the order (F, then G + H with J, then I, then B–E) hold. The materials work is built as claimed and its
selftests pass. Five things have to change before F and G are buildable:

1. **Three plans re-invent rows that already exist and that Dustin already ruled on.** The 2026-11-05 rulings in
   `MECH_FREECAD_INTERCHANGE_PLAN.md` §3.4.1 and §3.4.2 put assembly steps, tools and process order on composition's
   `RoutingDefinition` / `RoutingOperation`, and say a new row class needs a reason. The Bench already writes those rows.
   F6 (process route), F2's hand tools and J's "assembly step rows" do not mention any of it (§3.1).
2. **The physics that J's proof phase assumes does not exist.** There is no collision check on moving parts, no assembly
   order inference, and no multi-body engine. What exists is a one-joint motion engine with no geometry, and offline
   FreeCAD scripts that test a finished pose (§3.2). J needs an engine decision before asi-0b can be sliced.
3. **The furniture cannot be assembled from the new beam families yet.** Lattice beams, fittings and corner cubes are
   not connected to `MechPartVariant` / `MechPartInstance`, and there is no hinge, caster, panel, snap-fit or printed
   slide family (§3.3). F5 is marked "reserved for later"; it is needed first.
4. **F9 (ghost actuators) is mostly built already.** The engine does inverse dynamics for prescribed motion on one
   joint. What is missing is small, except for coupled joints (CoreXY), which is new work (§3.4).
5. **F7 names a mechanism that does not fit.** `SimSpaceBindingDefinition` binds a class, not an instance, and mech has
   its own 3-D path (Render rows, Blender worker, the Assembly Bench). Which one is "the 3-D scene" is undecided (§3.5).

The deferred plans B–E need only anchor corrections for now (§5); their designs are not re-sliced here.

## 2. Decisions (all ruled as recommended, Dustin 2026-11-28)

The "recommendation" column is the ruling. One change: in R-4, contact forces, insertion friction and fastening
torque are no longer permanent gaps. They become step checks as sub-plan K's slices land (cft-7); until then a step
shows them as named gaps.

| id | decision | recommendation | why |
|---|---|---|---|
| **R-1** | A part's process route and an assembly's step list: new rows (F6 `route_ref`, J "step rows"), or composition `RoutingDefinition` + `RoutingOperation` as ruled on 2026-11-05? | **Reuse routing rows.** One thin mech extension row per operation (`MechAssemblyOperation`, already named in §3.4.1) for what routing lacks: build orientation, insertion path, camera, checks, proof-record ref. | The Bench already emits `RoutingOperation` join rows with `join_method` and `tool_use_json` (`mech/custom/bench_design.py:245-261`). A second step model would have to be kept in step with it. |
| **R-2** | `RoutingOperation.capability_rung_ref` is free text today (`'T0'`, `'W2'`; no rung rows exist). Make it the name of a `ManufacturingCapability` row? | **Yes.** Keep the old rung labels valid as legacy values; feasibility treats an unresolvable name as a named gap. | It is the existing "which capability does this step assume" field, and `routing_report` already refuses a route with a step that states none. |
| **R-3** | Routing operation kinds are a validated tuple: `shape`, `join`, `condition-change`, `promote` (`composition/objects/routing/_shared.py:6`; an unknown kind silently becomes `shape`). Ordering a part has no kind. | **Add `procure`** to the tuple in composition. Map print / cut / drill / tap to `shape`, anneal and coating to `condition-change`, assembly to `join`. | One new value; everything else fits. Needs a composition change, so it is his call. |
| **R-4** | What counts as a step's "proof" in J phase 1, given §3.2? | **Version 1 proof = four checks on the real B-rep solids through the FreeCAD relay:** final pose has no interference; the insertion path is clear by a *swept-volume* intersection (exact for a straight-line or pure-rotation path, so not a sampled check); mobility after the join is what the joint says (`dof_solver`); fit numbers pass (`fit_checks`). Contact forces, friction during insertion and fastening torque are **named gaps**, shown on the step. | It uses real geometry, as ruled, and avoids hulls. PyBullet would need convex decomposition, which the ruling forbids. Mesh booleans (`mesh_contact.py`) need trimesh + manifold3d, not installed on econ, and a tessellation is an approximation of the part. |
| **R-5** | Is a tessellated mesh "real geometry" for collision, or only the B-rep solid? | **B-rep is the proof. Meshes may be used for speed only as a pre-filter that can say "possibly touching", never "clear".** | Keeps the 2026-11-28 ruling exact. Needed before anyone installs a mesh library for this. |
| **R-6** | Which 3-D scene do pfp-6 and J use: (a) sim-space 3-D bindings, (b) mech's Render rows + Blender worker, (c) the Assembly Bench component? | **(b) for rendered stills, video and sheets; (c) for interactive viewing and drill-down. Sim-space binding (F7) becomes a spike, not a dependency.** | (b) and (c) exist and already hold part identity. Sim-space binding is per class and has no mech user (§3.5). |
| R-7 | Capability limits: four JSON groups on one row (as written), or one row per limit? | **One `ManufacturingLimit` row per limit** (capability, group, key, value, unit, material or condition scope, basis, source), like `MaterialPropertyValue` and `instruments.InstrumentAccuracy`. | "Uncited value → provisional" then works exactly as material coverage does, and a page can list the gaps. |
| R-8 | An ideal actuator: a new actuator row now, or `MechMotionCase` as it is? | **No new row yet.** A position or velocity drive on a `MechMotionCase` already is the ideal actuator. Add the missing summary values and the label (dma-7). Add an actuator row when a real motor has to bind to it. | Follows the 2026-11-05 rule: no new class without a relationship the existing rows cannot hold. |
| R-9 | Who does a `ToolAccess` row belong to: a Keycloak `sub`, or a named profile? | **A named access profile** (`dustin`, `starter-voron-0.2`), with an optional `owner_sub`. | The sample profiles must work with no login. Users are otherwise known only by `sub` (`polariapps/.../UserAppPreference.py:28`). |
| R-10 | Sign-offs and venues: new rows, or household `SkillDefinition` / `PersonSkill` and zones `SiteDefinition`? | **Own small fields in `shopprofiles`** (held sign-offs as a list on the profile; venue named as a `SiteDefinition` when zones is loaded). | household's rows are keyed by `person_name` for meal work; borrowing them couples two unrelated modules. |
| R-11 | Supplier offerings: a new offering class, or existing rows? | **A capability row of operation kind `procure`** (same limit rows: sizes, cut-to-length, tolerance, plus lead time), naming a `supplychain.SupplySourceProfile` and `PriceCitation` rows for supplier and dated price. | `PriceCitation` already has price, `observed_at`, `citation_url`, `is_estimate`. It has no lead time or size limits, which the limit rows supply. |
| R-12 | F3 / F4 vocabularies: the plan's new kebab names (`mount-hole`, `slot-run`, `bore-tap`), or the existing ones? | **Keep the existing names.** Seed `MechFeatureKind` rows from the current tuple (it already has `solder`, `bond`, `mount_face`, `hole_pattern`, `slot`, `bore`, `thread`) and add only `electrical_contact`, `wire_anchor`, `splice_face`, `snap_hook`. For retention, `solder` is already there; add `crimp`, `header-mate`, `screw-terminal`, `press-fit-pin`. | Renaming would break every seeded feature and the pairing lookup. Neither field is validated today, so nothing blocks the additions. |
| R-13 | An aggregate part (H): a new "logical part → pieces → joints" row model, or a `CompositionNode`? | **A `CompositionNode`** whose members are the pieces and whose interfaces are the splices; the logical `MechPartInstance` points at it through `component_ref`. | That is how mech already nests things (D-mxc-8), and it keeps one identity in the parent assembly. |
| R-14 | F8, the electronics → mech naming map "as data rows", now? | **Not now.** The table exists (`MECH_FREECAD_INTERCHANGE_PLAN.md:120-133`). Make rows when the generator that reads them is built (emm-1). | Rows with no reader cannot be tested. |
| R-15 | Post-processing *effects* (annealing changes properties, coating adds thickness) in the first feasibility version? | **Cut from version 1.** Route steps and their capability limits first; effects when a furniture part needs one. | It is the largest part of F §1b and no proof piece depends on it. |
| R-16 | Which materials work blocks furniture? The plan says "mat-3 and mat-4". | **Only the printing part of mat-4,** plus printed conditions for ABS and a new ASA material, plus a `creep` requirement. mat-3 (magnetics, appearance, wax) moves to before the crucible pilot. | Printed conditions exist only for `pla` and `petg`; there is no ASA at all, and Voron parts are specified in ABS/ASA (§3.7). |
| R-17 | Voron capability seeds in `voron`, as ruled. `voron` requires `hardwareapps` and `islemesh` and still has a custom API. Confirm? | **Confirm, with one condition:** mech's feasibility must refuse with a named knob when no capability rows are loaded, and a selftest must prove mech passes with `voron` and `shopprofiles` absent. | Otherwise the "default starter machine" becomes a hidden dependency of mech. |
| R-18 | Where is this built? Code is on `econ/mech-app-20261126` (= `mech-central`); plans are on the suite's local `codex/mech-freecad-desktop` (tip = `mech-central`); `~/mech-fw` is an older tree with untracked `.FCBak` files. | **Build on the econ mech-app branches and keep publishing to `mech-central`.** Leave `dev-mech` alone until pol-core is told. | Answers umbrella §9 item 8. |
| R-19 | Blender: scripts say "Blender 4"; econ has 3.0.1 (`/usr/bin`) and 3.6.23 (`~/opt`). | Render on isle-core if it has 4.x, or install 4.x on econ; decide before asi-2. | Untested on 3.x. |
| R-20 | The slice-number clash in the materials plan: `mat-9` is "retire `properties_json`" in §3 and "coverage" in §5; `D-mat-5` is cited but never defined. | Coverage keeps **mat-9**; retirement becomes **mat-10** under a new **D-mat-5** (his call, after parity). Applied in the plan file. | Bookkeeping only. |

### 2a. Rulings of 2026-11-29 (Dustin), applied

- **Simulation validation replaces the physical build.** His words: "we do not intend to do physical validation, we
  only intend to do simulation validation before wrapping up." asi-4 "Dustin builds the cubby" becomes **"the
  simulated build is proven step by step"**: every step's proof record (`MechAssemblyRun`) on the B-rep solids and
  Polari's engines is the acceptance, and every result keeps saying it is a dry run, not a physical build. The cft
  plan's §6 line ("none of these is validated against a physical build until Dustin assembles the cubby") stands as a
  limit, with no physical build planned.
- **Priority: the assembly engine with animation and real physics.** "We need the assembly engine paired with
  animations being generated along with real physics evaluation. Perfect cost estimates are not as important as
  having real physics simulation resulting in an assembly step by step animation that proofs the concept." Then: "the
  main goal is to proof out the step by step simulation of sub-assemblies making some kind of sensible full assembly
  of the simulated shelving unit." Physics comes from Polari's own engines and the external engines already bound to
  no-code, woven as no-code solutions; Blender only renders. Gaps no allowed engine fills are recorded as structured
  gaps (PHYSICS_ENGINE_GAPS.md G1-G9) for later engines.
- **Cost precision is secondary** (BOM cost stays as built; no further precision work before the step proofs).
- **Gridfinity magnets are not relevant to shelving.** Gridfinity is for containers in grids only, so the magnet
  diameter is no longer listed as a gap for shelving use.

## 3. Findings

### 3.1 Routes, steps and tools already have rows (affects F2, F6, §1b, J §2, H §3)

- `composition.RoutingDefinition` (`composition/objects/routing/RoutingDefinition.py`): `variant_ref`, `per_unit`
  (`part` in the default; the Bench writes `assembly`).
- `composition.RoutingOperation` (`RoutingOperation.py:13-25`): `routing_ref`, `sequence`, `kind`,
  `capability_rung_ref`, `join_inputs_json`, `join_output_node_ref`, `join_method`, `tool_use_json`.
- `routing_report` (`routing/_shared.py`) marks a route **inadmissible** when any step states no capability.
- The Bench compiles every design into these rows (`mech/custom/bench_design.py:245-300`). A step's `tool_use` must be
  exactly `{method, tool_refs, approach, workholding, acceptance}` (`:139-158`); `tool_refs` are free-text names. Each
  operation is written with the note "Planned operation; physical fit and tool access unverified."
- `MECH_FREECAD_INTERCHANGE_PLAN.md` §3.4.1 (2026-11-05) specifies `MechAssemblyMethod`, `MechAssemblyOperation`,
  `MechAssemblyState`, `MechToolDefinition`, `MechAssemblyRun` over those rows, with per-step access and swept-tool
  checks and outcome levels. §3.4.2 rules that these are "required semantics, not authorization to duplicate". None of
  the five classes exists in code yet.
- pspp already has open process rows (`MaterialProcessDefinition`, `ProcessingStage`, `MaterialProcessExecution` with
  `device_id`). They describe material processing, not part routes; cite them, do not extend them.

**Consequence.** A part route and an assembly instruction set are both a `RoutingDefinition`. A capability row is what a
step's `capability_rung_ref` and a tool plan's `tool_refs` name. J's step rows become the §3.4.1
`MechAssemblyOperation`. See R-1, R-2, R-3.

### 3.2 What physics exists (affects J §2a–2c, G §4, I)

| capability | state | evidence |
|---|---|---|
| Motion | One degree of freedom, one joint per run, no geometry. Rotary runs refuse a load case and a contact row. | `mech/custom/motion_engine.py:4-9`; `motion_runs.py:52, 381-393` |
| Coupled joints (belt, gears, CoreXY) | Not in the engine. The kinds exist only for the mobility count. | `objects/assembly/_shared.py:15-49`; `motion_runs.py:660` writes `coupled_run_refs_json='{}'` |
| Mobility | A Grübler count, not a rank test. It does return rigid groups. | `mech/custom/dof_solver.py:6, 271-284, 400-411` |
| Fit | Numbers only (thread engagement, clearance holes, slot pairing). No geometry. | `mech/custom/fit_checks.py:5` |
| Interference, real geometry | Offline FreeCAD scripts on a **finished pose**: bounding-box pre-filter, then B-rep `common()` volume, 12 s limit per pair. Not rows, not an analysis. | `mech/custom/chassis/final_pose_audit.py:16, 61-66`; `native_pair_probe.py:12` |
| Insertion or removal path | None, apart from one single-purpose tool-sweep script. | `mech/custom/freecad/chassis_tool_access.py:41-42` |
| Mesh contact | Written, but needs trimesh and manifold3d. Neither is installed on econ. | `mech/custom/chassis/mesh_contact.py` |
| PyBullet | One collision-disabled sphere used to cross-check the rotary integrator. PyBullet is not installed on econ. | `mech/custom/physics/rotary_bullet_probe.py:11, 78-88` |
| Assembly order | Hand-authored `requires` lists. No inference of any kind. | `mech/custom/chassis/checklist.py:58`; `voron_checklist.py` |
| Staged assembly | Says of itself "not a physical assembly solver"; its motion is an exploded-view offset. | `mech/custom/chassis/staged_assembly.py:3, 28` |
| Readiness gates | Always answer `physics_ready: False` and `real_world_assembly_validated: False`. | `chassis/physics_readiness.py:40`; `geometry_proof_gate.py:19` |

All 96 files in `mech/custom/chassis/` (46 are selftests) are plain Python and JSON packages. None is a row class, and
none is wrapped as an analysis except `process.replay` through `mech-bench-replay`. Their input packages are pinned
files outside the repo (`~/collab/voron-*`).

**Consequence.** J's "full simulation of that join: insertion path, collision, contact and fit, fastening" and the
assembly-by-disassembly order are a **new engine**, not a promotion of existing code. R-4 proposes what version 1 of
that engine is. The plan's own outcome levels (§3.4.1: final geometry fits / a path is clear / an order is feasible /
loads meet criteria / measured complete) should be the coverage grades, replacing J's `complete` / `draft` / `refused`
three-way split with something that says *which* level was reached.

### 3.3 Beams and cubes are not assembly parts (affects G, H, F5)

- `MechExtrusionProfile`, `MechExtrusionBeam` and `MechExtrusionFitting` rows have no reference to or from
  `MechPartVariant`, `MechPartInstance` or `MechAssembly`. A beam's `build()` returns a MathShape row bundle
  (`mech/custom/families/extrusion_beam.py:238-266`), and stops there.
- `corner_cube.py` has `build()` and `native_shape()` but no seeded rows and no analysis.
- `ParametricAssembly` is a plain Python builder class (`mech/custom/parametric_assembly.py:18`). It is not a row and
  nothing instantiates it. G §2 says "each piece is a ParametricAssembly over families"; that is a thing to build.
- Families asked for by G that do not exist: hinge, caster, snap-fit, standoff, printed drawer slide. A panel exists only
  as `drilled-plate` and `voron-deck-panel` (`mech/custom/parametric_parts.py:17-24`). `drawer-slide` is a hand-entered
  catalogue family with no geometry generator (`mech/custom/catalog_import.py:1769-1828`).
- The Bench already has a path for generated parts (`MechBenchGeneratedPart`), which the bridge should reuse.
- `ASSEMBLY_KINDS` is validated and has no furniture kind (`desk`, `drawer_cassette`, `frame`, `clock_movement`,
  `printer`, `generic`); an unknown kind silently becomes `generic`.

**Consequence.** New slice dma-2 (§4) before any furniture assembly: a generated part becomes a variant with features
and mass. F5's `source_kind` / `source_ref` goes on the **variant** (the sized part), with `family` / `library` /
`generated` live now and `board` / `wire` reserved.

### 3.4 Ghost actuation is mostly there (affects F9, pfp-4, vtw-2)

- Position and velocity drives already report "the force REQUIRED to follow it (inverse dynamics)"
  (`mech/custom/motion_engine.py:393-423`); `required_drive()` returns peak, peak time and mean (`:510-528`).
- Every step records `drive` and `power_w` (`objects/motion/MechMotionSimState.py:41-72`), for kinematic drives too.
- `reflected_inertia()` exists (`motion_engine.py:582-598`) but only a selftest calls it.
- **Missing:** RMS force, peak and RMS power, a `drive_source` field on the run (`ghost` / `firmware-in-loop` /
  `measured`), and the fixed label on reports.
- **Limits that matter:** a rotary run refuses a load case and a contact row, so a door with a hanging load or hinge
  friction cannot run today. Coupled joints are absent, so CoreXY ghost drives (vtw-2) are new work. A workable first
  version for CoreXY needs no general multi-body engine: solve X and Y as two independent prescribed axes for force,
  then map force to motor torque through the belt Jacobian. F9 calls this "tracked"; it should be a named slice in I.

### 3.5 Sim binding and the 3-D scene (affects F7, pfp-6, emm-5)

- `SimSpaceBindingDefinition` is one row per **(class, dimensionality)**, named `<Class>-<2d|3d>`
  (`/simSpace/sim_space_binding_definition.py:29`). It has no instance reference; F7's "with an instance ref" is not how
  it works. Its `binding_json` maps position fields of the class's own rows.
- Nothing in mech, board, electrodevice or pcb references it.
- Mech's 3-D today is thirteen `Render*` rows and `mech-render-*` analyses, a Blender worker
  (`mech/custom/visualization/blender_worker.py:41`), and the interactive Assembly Bench component.
- A render batching policy already exists: `RenderAggregationPolicy` with `rigid-material`
  (`mech/custom/visualization/modes.py:7, 101-110`). It needs asset flags `grouping_certified`, `transform_group` and
  `visibility_group`, and nothing derives them. `dof_solver` already returns the rigid groups. **J §2b's rigid merging
  is the connection of these two**, not a new mechanism.

### 3.6 Drawings (affects asi-1)

Headless TechDraw probe on econ (FreeCAD 1.1.4, script in the session scratchpad, a 40 × 20 × 10 box):

| step | result |
|---|---|
| `import TechDraw` | works |
| `TechDraw.projectToSVG(shape, direction)` | works (returns SVG path data) |
| `DrawPage` + template + `DrawViewPart` | recomputes; 4 visible edges found |
| `TechDraw.writeDXFPage` | wrote a DXF |
| `DrawViewDimension` on `Edge0` | object created, state up to date, but the value read back as 0.0: **not proven** |
| page export to SVG / PDF | **not tested**; in FreeCAD those exports live in the GUI module |

No code in either tree uses TechDraw. The only drawing output today is the profile SVG from `extrusion_drawing`
(`mech/custom/extrusion_rows.py:291-299`).

**Consequence.** Make the plan's "fallback" the primary path: TechDraw for hidden-line projection only, and our own SVG
layer for dimensions, title block and pages. That also fits J's own rule that every dimension comes from a family
parameter, not from measuring geometry.

### 3.7 Manufacturing rows that exist (affects F2, pfp-0, vtw-0)

- `voron.PrinterDefinition` (`voron/objects/voron/PrinterDefinition.py:13, 36-40`): `bed_x_mm`, `bed_y_mm`, `bed_z_mm`
  as integers; no nozzle, material, temperature or feature limits. Models: `voron-2.4`, `voron-trident`, `voron-0`,
  `equivalent-corexy`. **One seed, `voron-2.4-350` (350 × 350 × 340). No `voron-0` seed.**
- `voron` still has a custom API (`voron/voron_api.py:12`) and requires `hardwareapps` and `islemesh`.
- `kirimoto.SlicerProfile` copies the bed size and nozzle from the printer.
- `printing_suite.PrintProfile.material` is free text (the one seed says `'PLA (generic)'`), and
  `PRINTABLE_FEEDSTOCKS = ('pla','wax','petg','abs')` is a hard-coded tuple (`printing_suite/custom/pipeline.py:29`).
- Printing process facts sit in Python subclasses, not rows: `PrintableReferenceMaterial` and `PLA`, `PETG`, `ABS`,
  nylon, TPU, PHA under `materials_science/objects/referenceMaterials/threeDimensionalPrintable/`.
- Core material facts: conditions are spelled **`printed-XY`** and **`printed-Z`** and exist only for `pla` and `petg`
  (`mech/custom/material_core.py:232, 279`). `abs`, `pa6`, `pa6-gf30` have no printed condition. **ASA does not
  exist.** "PA-CF" in D-pfp-3 does not exist either.
- Coverage: requirement names are `fdm-printing` and `extrusion-process`; a process section is
  `<material>#process@fdm-print`. **There is no `creep` requirement** (pfp-3 adds one, correctly).
- No row anywhere holds a tool's work envelope with tolerances, a user's access to a tool, a sign-off, or a lead time
  (lead time appears only in the legacy `materials_science` sourcing classes).
- There is no generic vocabulary row class in the framework. The local pattern is a small `*Kind` class per module
  (`MechExtrusionSideKind`, `MechExtrusionSupportKind`) or a Python table seeded into editable rows
  (`/materialsScience/material_vocabulary.py`).

## 4. Revised slices

Each slice lists what it builds on and the test that proves it. A test is a hand-computed selftest (`check()` lines, a
final `X/Y checks passed`) unless it says otherwise. Slices assume the recommendations in §2.

**Rules for every slice** (from the standing rulings): rows + analyses + pages, no custom API and no custom DB writes;
other modules by name only; nothing removed without a tested replacement; every existing mech selftest in §7 still
passes with the same counts.

### F. Data-model alignment (dma) — do in this order

| slice | builds | reuses | test |
|---|---|---|---|
| **dma-1** vocabulary rows | `MechFeatureKind` rows seeded from `FEATURE_KINDS` plus the four reserved kinds; four retention values added in composition (R-12) | `mech/objects/catalog/_shared.py:6-8`; the `*Kind` row pattern | every seeded `MechFeature.kind` resolves to a kind row; reserved kinds have zero users; mech catalogue selftest still 63/63 |
| **dma-2** generated part → variant | `source_kind` / `source_ref` on `MechPartVariant`; analysis `mech-part-from-source` that makes a variant, its `MechFeature` rows (end faces, slot runs, end taps) and mass from a beam, fitting, corner cube or `parametric_parts` family; corner cube seeded as rows | `MechBenchGeneratedPart`; `extrusion_beam.analyse`; `corner_cube.build` | a beam of a known profile and length gives a variant whose mass equals the beam row's and whose slot-feature count equals sides × runs (hand-counted); two beams + one corner cube + screws give mobility 0 from `mech-assembly-dof`; existing variants unchanged |
| **dma-3** capability rows | classes `ManufacturingCapability` and `ManufacturingLimit` in mech, no machine seeds (R-7) | pattern of `MaterialPropertyValue` | a fixture capability with one cited and one uncited limit grades `provisional` and lists the uncited one; a missing limit is reported as a gap, not as zero |
| **dma-4** part route | analysis that writes a `RoutingDefinition` (`per_unit='part'`) with operations naming capabilities (R-1, R-2); build orientation on the mech extension row; material condition derived from orientation | composition routing rows; `routing_report` | a beam lying flat resolves `printed-XY` in bending and standing resolves `printed-Z`; a route with a step naming no capability is inadmissible in `routing_report`; `procure` step accepted (R-3) |
| **dma-5** feasibility v1 | analysis `mech-part-feasibility`: envelope (three axis fits and the bed diagonal), material in list, minimum wall against nozzle width, for prism-like families | dma-2, dma-3, dma-4; `material_coverage` grading words | 1200 mm beam on a 350 × 350 × 345 envelope refuses and names the excess; piece count for a stated maximum piece length is the hand-computed ceiling; a 480 mm beam fits the diagonal (√(350² + 350²) = 495 mm) and reports that orientation; a material not in the list refuses naming both |
| **dma-6** access and seeds (absorbs pfp-0 and vtw-0) | `ToolAccess` + scenarios in mech; Voron 0.2, 2.4 sizes and SV08 capability rows and a `voron-0` printer seed in `voron`; module `shopprofiles` with `dustin`, `starter-voron-0.2`, `makerspace-member` and the Nova Labs fleet (R-9, R-10, R-17) | `voron.PrinterDefinition` by name | the same shelf beam under `dustin` and `starter-voron-0.2` gives different piece counts (both hand-computed); "after sign-offs" names the XL sign-off; with `voron` and `shopprofiles` not loaded, mech selftests pass and feasibility refuses naming the knob; every seeded limit has a source or is graded provisional |
| **dma-7** ghost actuation | RMS force, peak and RMS power in the run summary; `drive_source` on `MechMotionRun`; fixed label in every report; rotary runs accept a constant load torque (R-8) | `motion_engine.required_drive` | constant-velocity slide: required force = μ·N by hand; a sinusoidal position profile: RMS = peak/√2 within the step error; every run with a kinematic drive carries the label and `drive_source='ghost'`; motion selftest still 41/41 |
| **dma-8** printing materials (F1, reduced) | `process@fdm-print` values for pla, petg, abs from the printable reference classes, with parity; printed conditions for abs; new `asa`; `PrintProfile.material` resolves to a core name through aliases; `creep` requirement (R-16) | `material_view`, `material_coverage` | parity: each migrated value equals the class attribute after unit conversion; `pla` grades valid or provisional for `fdm-printing`, never invalid; any sustained-load check grades invalid for `creep` until data exists |
| **dma-9** scene spike (F7) | one written answer: can a mech part instance be shown through a `MechPartInstance-3d` sim-space binding, and what would the placement need to look like (R-6) | `SimSpaceBindingDefinition` | a recorded yes or no with the blocking reason; no production code |

Not sliced now: F8 naming-map rows (R-14), post-processing effects (R-15), supplier offerings beyond a `procure` step
with a named supplier (R-11 when a part is ordered), self-made tools (after pfp-2, since each jig needs a route and
instructions).

### G. Printed furniture (pfp) and H. aggregation (agg)

| slice | builds | needs | test |
|---|---|---|---|
| **pfp-1** printed-lattice rules | minimum wall and tie against nozzle multiples, overhang and bridge limits, read from limit rows, applied to the lattice tree | dma-3, dma-5 | a profile with a 0.6 mm tie on a 0.4 mm nozzle refuses naming both; the seeded 2020 lattice passes |
| **pfp-1b** furniture families | `panel` (plain and drilled), `shelf-bracket`; `ParametricAssembly` made a real generator that writes `MechAssembly` rows from parameters; furniture assembly kinds added | dma-2 | changing `width` regenerates the assembly with the hand-computed new beam lengths; mobility stays 0 |
| **pfp-2** cubby | panels + corner cubes, screw joints only (no snap-fit family yet); manufacturing report | pfp-1b, dma-5, dma-6 | every part feasible in one piece under `dustin`; report totals (part count, mass) match hand sums; mobility 0 |
| **agg-0** aggregate + beam split | aggregate as a `CompositionNode` (R-13); split engine for straight beams against limit rows | dma-5 | 1200 mm at a 345 mm maximum piece gives 4 pieces whose lengths sum to 1200; each piece feasible |
| **agg-1** beam splices | core-stud and splice-plate joint models; series-compliance effective E·I; placement rule; one 2-D FEM comparison | agg-0; `fem_engine` (2-D only) | a zero-compliance joint returns the monolithic E·I exactly; the FEM tip deflection of one spliced case agrees with the model within a stated tolerance; a joint at mid-span of a simply supported beam is flagged |
| **pfp-3** spliced shelf | 600 × 300 × 800 unit; deflection under a stated load; creep graded | agg-1, dma-8 | mid-span deflection of one shelf beam equals 5wL⁴/(384·E·I_eff) by hand; the long-term result is shown invalid for creep |
| **agg-2** panel tiles on a beam grid | tile split and seam strategy | agg-0, pfp-1b | tile count and sizes by hand for one shelf bottom; every tile edge lands on a beam |
| **pfp-4** drawer cabinet | drawer on the catalogue slide first (a `procure` part); printed-slide family as a second step; ghost-driven open and close | dma-7; `mfx-3-drawer-cassette` (`mech/mech_motion_seed.py:201-273`, cases at `:113-147`) | opening force equals the mfx-3 hand value for the same load; end stop reached; label present |
| **pfp-5** door cabinet | hinge family; door swing as a ghost-driven revolute; door sag by FEM or hand formula, not by the motion engine | dma-7 rotary load | swing reaches its limit; sag formula checked by hand |
| **pfp-6** pages | scene, animation and report pages on the R-6 scene | asi-2 | page rows resolve; each table has a plain-words description |

agg-3 (keys, snap-fits) and agg-4 (egg-crate, flanges) stay as written, after pfp-3.

### J. Assembly instructions (asi)

| slice | builds | needs | test |
|---|---|---|---|
| **asi-0** steps as rows | `MechAssemblyOperation` bound to each `RoutingOperation` (R-1); instruction-set row that names child sets by hash; a reader that turns existing Bench routes into instruction sets | Bench routing output | every Bench design in the selftest fixtures yields one instruction set with as many steps as join operations; changing one child changes its hash and marks the parent stale |
| **asi-0a** order without geometry | order from the tree and joint graph only: sub-assemblies first, base part first, fasteners last; grade "order proposed, paths unverified" | `dof_solver` groups | for the cubby the order is a valid topological order of the joint graph (checked by hand for a 5-part case); every assembly either generates or refuses with a named reason |
| **asi-1** part sheets | projection through TechDraw, dimensions and page as our own SVG from family parameters (§3.6); "tolerance not defined" where no limit row exists | dma-2, dma-3 | every dimension printed on a corner-cube sheet equals a family parameter; the SVG is produced headless on econ |
| **asi-2** proof engine v1 | the four checks of R-4 as one analysis through the FreeCAD relay, on the minimum part set per join; proof record stored with input hash | R-4, R-5 ruled; FreeCAD relay | a peg into a hole along its axis passes; the same peg approached sideways fails naming the blocking part; a panel placed before the part it traps fails; a changed parameter makes the record stale |
| **asi-2a** order with geometry | assembly-by-disassembly using asi-2's swept check for removal directions | asi-2 | a 3-part case with exactly one valid order returns it; a case with no clear removal refuses naming the part |
| **asi-3** playback and merging | replay of recorded motion; rigid merging by deriving the render grouping flags from `dof_solver` groups (§3.5) | asi-2; R-19 | merged group membership equals the rigid groups; selecting a member splits the group; a hinge never merges |
| **asi-4** composition, cubby set, ~~a person builds it~~ **the simulated build is proven step by step** (ruled 2026-11-29, §2a) | as written | pfp-2, asi-1..3 | ~~Dustin builds the cubby; confusions recorded per step id~~ every step of the cubby and the shelf unit has a `MechAssemblyRun` proof record on the B-rep solids and Polari's engines, levels and gaps stated |

asi-5 and asi-6 stay as written.

### I. Voron (vtw)

- **vtw-0** is absorbed into dma-6.
- **vtw-1** must be read as "promote the chassis work to rows", not "reconcile": the 0.2 model is Python and JSON outside
  the object tree (§3.2). The printer splice was already specified as slice mxc-8 in
  `MECH_FREECAD_INTERCHANGE_PLAN.md` §9.3 (`PrinterDefinition.assembly_ref` → a `MechAssembly`; `max_accel` becomes a
  check). vtw-1 should cite and adopt it.
- **vtw-2** needs a named sub-slice for the two-axis CoreXY drive (§3.4) before any ghost torque can be reported.
- vtw-6 needs ABS / ASA printed conditions (dma-8).

### A. Materials (mat)

Built as claimed. Remaining order: dma-8 (the printing part of mat-4) now; mat-3 and the rest of mat-4 before the
crucible pilot; mat-5; then mat-10 retirement (R-20).

## 5. Anchor and fact corrections applied in the plan files

| plan | was | is |
|---|---|---|
| umbrella §1 | Uno data at `board/custom/pv_shapes.py:218-331` | constants `:217-225`, builder `board_row()` `:320-343`; the fourth hole (14.0, 48.0) is an uncited knob; the Uno has no thickness |
| umbrella §1, F8 | mapping table at `MECH_FREECAD_INTERCHANGE_PLAN.md:118-131` | `:120-133` |
| umbrella §2 | "like the electronics app composes its twelve modules" | no `electronics` app manifest exists; the nearest is `uno_core_demo/polari-app.json`; suite compositions are rows in `suiteapps/suiteapps_seed.py` |
| umbrella §4 | built work is "econ, uncommitted" | committed at `6ca292fa6`, published as `mech-central` |
| umbrella §5 D-esa-3, bjc §1 | `solder` is a new retention scheme | `solder` is already in `RETENTION_SCHEMES` and in mech `FEATURE_KINDS`; only `crimp`, `header-mate`, `screw-terminal`, `press-fit-pin` are new |
| umbrella §9.3 | "whether retention schemes are an open vocabulary" | answered: a tuple in code that `InterfaceDefinition` does not validate |
| umbrella §9.4, cpt §1 | hoist rows at `objects/m2_lift/_shared.py:12-205` | seeds `:12-84`, `hoist_report` `:91-204`, `lift_proof` from `:205`; margin `LIFT_MARGIN` `:11` |
| umbrella §9.5, cpt §1 | `solve_train` refuses at `gear_kinematics.py:46, ~227` | chainable list `:43-46`; refusal `:217-227`; `solve_train` at `:135`; GEARS_PLAN gr-6 is "planetary + worm" |
| umbrella §9.6, cpt §1 | fill refusal at `objects/fill_sim/_shared.py:9-62` | priors `:9-16` (`geopolymer-slurry`, `water-test`); refusal `:54-59` |
| emm §1 | `BenchBoard` listed beside board rows | it is `electrodevice/objects/layout/BenchBoard.py`; `BreadboardLayout` field is `pitch_mm`; `BenchConnection` kinds comment omits `mounted`, which `bench_mount.py:82` writes |
| emm §1 | breadboard seeds `_board_seeds.py:18-41` | models `:18-45`, layouts `:53-62`, outlines `:64-69`; the BUD board has an outline row (47.0 × 36.1, not drawable) and its 8.4 mm depth only in the basis text |
| cpt §1 | hollow frustum `shape_geometry.py:180-669` | `:180-232` (inside test and properties) and the shell mesh from `:669` |
| cpt §1 | "spool / drum" at `spool_geometry.py:48` | a spool from a winding; no drum |
| cpt §1 | `ThermalProcessingProfile` under waxprint | `/materialsScience/thermal_windows.py:30` (beeswax `:70`, carnauba `:79`) |
| cpt §1 | ULN2003 PartBoard (no anchor) | `board/custom/part_seed.py:56`; confirmed no thermocouple amplifier, SSR, heater MOSFET or stepper-driver rows |
| pfp §1 | drawer example at `mech_motion_seed.py:89-240` | assembly `mfx-3-drawer-cassette` `:201-273`; motion cases `:113-147`; load cases `:87-103` |
| pfp §1 | "ParametricAssembly over families" exists | a Python class nothing uses; see pfp-1b |
| pfp §6 | PA-CF as a candidate material | not in the core; `pa6-gf30` is |
| dma F6 | "extrusion profile / beam / fitting rows already carry material + process" | profile and beam carry both; the fitting has material only |
| dma F3, F4 | new kebab vocabularies | existing names kept (R-12) |
| dma F7 | binding "with an instance ref" | bindings are per class (§3.5) |
| dma F9 | "extends MechMotionCase … to an actuator row; inverse dynamics per run" | inverse dynamics exists (§3.4) |
| asi §2 | "the plan promotes these to rows" | all of it is outside the object tree; order is hand-authored (§3.2); TechDraw result in §3.6 |
| vtw §3.2 | (correct) | confirmed: one seed, no `voron-0` seed |
| mat §3, §5 | `mat-9` used twice; `D-mat-5` undefined | coverage = mat-9, retirement = mat-10 under D-mat-5 |

## 6. What was confirmed correct

- `MechPartInstance.placement_json` and `MechJoint.interface_ref` can carry a board with no schema change (umbrella §9.1).
- `bench_mount.py` is 2-D (x, y, rotation), one connection per landed pin, kind `mounted` (umbrella §9.2). It should be
  mirrored into 3-D by the generator, not generalised in place: its landing test is the electrical truth.
- Uno outline 66.04 × 50.80 mm with three cited 3.20 mm holes; `protoboard` and `pcb` board kinds are reserved.
- `PcbBoard.thickness_mm` and `outline_json`; `.step` typed as `3d-model` with no parser; `pcb/custom/ingest.py:117`.
- M2 hoist numbers (2.0 kg, 15 mm drum, worm 30:1 at 0.4, pulley 2:1, 0.02 m/s, margin 1.5, 24 h hold gate at
  `motors/m2_product_seed.py:163`).
- `planetary_ratio` with a `buildable` flag (`gears/custom/planetary.py:86, 124`); no seeded planetary train.
- `auger_melt` (lumped, Biot gate, enthalpy), `WaxFeedstockDefinition` values, `top-gate-default` sprue strategy,
  `pot_shape_from_definition` at `mathshapes/custom/shape_modify.py:301`.
- Module name `embedded` is free (74 modules listed, no clash).
- Every plan the umbrella cites exists; `WAX_MOLD_NESTING_PLAN.md` is under `shelved/`.

## 7. Baseline for "nothing regressed"

Host run on econ, 2026-11-28, tree `6ca292fa6` (`PYTHONPATH=.:modules python3 -m <module>`):

| selftest | result |
|---|---|
| `mech.mech_catalog_selftest` | 63/63 |
| `mech.mech_material_selftest` | 53/53 |
| `mech.mech_assembly_selftest` | 96/96 |
| `mech.mech_motion_selftest` | 41/41 |
| `mech.mech_analysis_selftest` | 25/25 |
| `mech.custom.extrusion_rows_selftest` | OK |
| `mech.custom.material_core_selftest` | OK |
| `mech.mech_rotary_selftest` | OK |

Not run: the in-container `pol modules selftest`, the composition, voron and board suites, and anything needing
PyBullet, trimesh, manifold3d, bpy or Karma (none of those is available on econ).

## 8. Build progress

Started 2026-11-28 on `econ/mech-app-20261126`, uncommitted. A slice is "verified" when its selftest and the §7
baselines were re-run on the combined tree by the reviewing session (host run; in-container `pol` selftests not run).

| slice | state | selftest | notes |
|---|---|---|---|
| dma-1 | verified | `mech.mech_vocab_selftest` 15/15 | 21 feature-kind rows; four retention values added in composition |
| dma-2 | verified | `mech.mech_part_source_selftest` 44/44 | analysis `mech-part-from-source`; corner cube seeded (26 families, 412 variants; the one changed expectation in `mech_analysis_selftest`). **Finding:** two beams + one corner cube give mobility 1, not 0: the cube has one anti-rotation key (+X face), so the +Y beam's spin about its screw is held by friction only. The test asserts 1 and names the beam. A second key or fastener is a design change (open). New slot key format `slot-<opening>/<pitch>` does not pair with the old catalogue `slot-B6/20` keys (open). |
| dma-3 | verified | `mech.mech_capability_selftest` 31/31 | `ManufacturingCapability`, `ManufacturingLimit`, analysis `mech-capability-coverage`; no machine seeds |
| dma-7 | verified | `mech.mech_ghost_selftest` 27/27 | `drive_source` gained a fourth value `force-drive`; rotary constant load torque |
| dma-8 | verified | `mech.custom.material_printing_selftest` 86/86, `printing_suite.material_ref_selftest` 8/8 | **every ABS and ASA value is provisional, none cited**; ASA service temperature and hazard values absent; `asa` not yet in `PRINTABLE_FEEDSTOCKS`; coverage lookup for process properties fixed |
| cft-1 | verified | `mech.mech_fastening_selftest` 46/46 | screw tension check is axial only (no tightening torsion yet) |
| cft-3 | verified | `mech.mech_contact_selftest` 51/51 | pure functions, not yet wired to steps |
| cft-6 | verified | `mech.mech_stop_selftest` 51/51 | stop stiffness lives in `MechJoint.limits_json` (`stop_max` / `stop_min`); hard stop unchanged |
| dma-4 | verified | `mech.mech_route_selftest` 50/50, `composition.composition_selftest` 75/75 | `procure` added to composition routing kinds; `MechAssemblyOperation` extension row; analysis `mech-part-route` |
| dma-5 | verified | `mech.mech_feasibility_selftest` 39/39 | analysis `mech-part-feasibility`. **Correction to the §4 test:** a beam fits a square bed diagonally only when length + width ≤ side·√2, so 480 × 30 mm does NOT fit 350 × 350 (510 > 495); 460 × 30 does |
| cft-2 | verified | `mech.mech_joint_fastening_selftest` 37/37 (`mech_fastening_selftest` now 49/49) | analysis `mech-joint-fastening`; `strength_class` on variants; property-class table (clause numbers from memory: check against the printed standards). **Data gaps:** pla has no compressive strength and al-6063 no shear strength in the core, so on real rows only screw tension bounds the torque and the result grades invalid, naming both. Thread friction priors are high (0.47). |
| cft-4 | verified | `mech.mech_reactions_selftest` 42/42 | analysis `mech-assembly-reactions`. **Data gaps:** no centre of mass on any part (an input for now); no assembly states "down"; seeded drawer load cases state no frame and are refused |
| dma-6 | verified | `mech.mech_access_selftest` 38/38, `shopprofiles.shopprofiles_selftest` 29/29, `voron.voron_capability_selftest` 14/14, `voron.voron_selftest` 16/16 | `AccessProfile`, `ToolAccess`, analysis `mech-part-feasibility-for-profile`; new module `shopprofiles`; 63 machine limits, 61 cited from maker pages read 2026-11-28, 2 uncited. No tolerances and no Voron material lists seeded (no source). **Open:** SV08 state entered as `unconfirmed` (Dustin to confirm it works); Voron 2.4-350 Z is 310 in the maker config but 340 in voron's older seed; MK4S is not on Nova Labs' 2026 FDM 101 list. 1200 mm beam: `dustin` now = 4 pieces (CORE One), after XL sign-off = 3; `starter-voron-0.2` = 9 pieces |
| pfp-1b | verified | `mech.mech_furniture_selftest` 56/56 | `panel`, `shelf-bracket` recipes; `ParametricAssembly` writes rows; analysis `mech-parametric-assembly`; `open-frame` generator. **Finding:** the seeded corner cube is a two-way L corner (screws on +X, +Y only), so a box frame comes out in 6 loose pieces, mobility 3, 8 invalid joints. A three-way cube is needed (in progress) |
| pfp-1 | verified | `mech.mech_lattice_rules_selftest` 32/32 | analysis `mech-lattice-print-rules`. **Finding:** the seeded 2020 lattice passes at a 0.4 mm nozzle only printed **standing**. Lying flat it is refused on overhang: every face has a T-slot, so the top slot's lips are 3.0 mm flat cantilevers and each side slot's upper lip is an unsupported island. The §4 line "the seeded 2020 lattice passes" is true for standing only |
| agg-0 | verified | `mech.mech_beam_split_selftest` 34/34 | analysis `mech-beam-split`; aggregate = `CompositionNode` + `InterfaceDefinition` per splice, no new row class; 1200 mm at 345 → 4 × 300 mm |
| print-orientation fix | verified | feasibility 50/50, lattice rules 34/34, access 41/41, beam split 36/36, shopprofiles 32/32, route 50/50 | `mech-part-feasibility` now checks each orientation against envelope AND print rules (default); old behaviour kept as labelled `orientation_mode='envelope-only'`. Slotted lattice beams are chosen **standing**: piece length capped by Z, bending in `printed-Z` (the weak condition). 1200 mm: 350 × 350 × 345 → 4 × 300; CORE One → 5 × 240; Voron 0.2 → 10 × 120. `dustin` by scenario is now 5, 4, 4, 4, 4. A flat-printable slot (45° lip underside) cannot be expressed by the current lattice grammar; what it would need is noted in `lattice_print_rules.py` |
| bracket corner | built, **not fastenable with today's rows** | `mech.mech_bracket_frame_selftest` 70/70 | `corner='bracket'` on `open-frame`; new recipe `corner-bracket` (new design; FreeCAD probe: valid solid, screws and hex key clear); analysis `mech-frame-corner-comparison`. No catalogue bracket fits (hole clearance, leg width, thread). **No catalogue T-nut fits the printed lattice slot**, so all 64 bracket screw positions are invalid joints and the frame is 28 loose bodies. With a test-only T-nut that fits: mobility 0 at 2 screws per leg. Missing: a T-nut row for M6 in an 8 mm slot (body ≤ 16.5 mm wide, ≤ 7 mm tall, stem ≤ 2 mm, shoulders clearing the 45° flank) |

| flat-printable slot | verified, partly feasible | `mech.mech_flat_slot_selftest` 64/64 | optional `slot_lip_underside_deg` on `MechExtrusionSystem` (0 = flat, all 16 existing presets hash-identical). A 45° lip underside prints lying flat for slots facing the bed or facing up; **a side-facing slot cannot print at any lip angle** (its upper lip starts in mid-air). Seeded as new designs: systems `p20-s6-flat`, `p30-s8-flat`, presets `20x20-2-flat`, `30-2-flat` (slots top and bottom, covered channels on the sides). New recipe `tslot-nut-sloped` (printed body, captive thin steel nut: M5 at 30 mm, M3 at 20 mm). FreeCAD probe passed. 1200 mm on 350 × 350 × 345: 3 × 400 mm lying, `printed-XY`. Evidence and what needs a real print: `AI-Notes/evaluations/FLAT_PRINTABLE_SLOT_EVALUATION.md`. A two-slot beam cannot make a bracket box frame (32 of 64 screw positions land on covered faces) |
| beam strategy study | verified | `mech.mech_beam_strategy_selftest` 66/66 | rows `MechBeamStudy`, `MechBeamStrategyResult` (kept per revision); analyses `mech-beam-strategy-study`, `-compare`, `mech-beam-fem-cross-check`. Eight duties run and kept. Record and reading: `AI-Notes/evaluations/BEAM_STRATEGY_STUDY_R1.md`. Shelf beam (540 mm clear span, 10 kg per beam **assumed**, limit span/200): stiffness governs, not strength; all printed results provisional; creep invalid; compression side and splice hardware not evaluated |

| materials: cited printed values | verified | material core OK, printing 86/86, joint fastening 37/37 | cited datasheet / paper / standard values replace priors for pla, petg, abs, asa (by direction) and 6063 / 6060 shear; evidence in `AI-Notes/evaluations/PRINTED_MATERIAL_DATA_R1.md`. Effects: corner-joint torque 6.65 → 1.92 N·m (crushing under the head governs; PLA compressive 26.87 MPa is the lowest of a 26.9–43.8 range); shelf-beam sag rises (PLA standing 2.91 mm knob fails 2.7; flat two-slot 2.58 passes; PETG flat fails). Still absent: creep modulus, PLA friction pairs |
| mat-3 + mat-6 rest | verified | magnetics core 23/23, motor stress core 6/6, fem field core 4/4, scale L0 14/14, appearance 9/9 + 10/10 | 33 magnetic options → 32 core materials (216 values parity); 57 MSM L0 values; appearance on 9 substances; motor_stress and fem_field read the core first. Changed: `opt-alumina` now refers to `alumina-ceramic`; `electrical-conduction` accepts conductivity. Every magnetic value is a prior; core-loss invalid for all 33 |
| mat-4 + mat-5 | verified | material process 196/196, casting 149/149, waxprint 215/215, printing-more 52/52 | process sections for casting, lost-wax, wax-print, melt-process, fdm-print (nylon, TPU, PHA); dangling names resolved (165 reader names resolve); 21 constituent rows; `rule_of_mixtures` + solution `mech-run-material-derive`. Not done: process readers still read their mirror tables; `asa` not in `PRINTABLE_FEEDSTOCKS` (no master feedstock or casting stage for it) |
| shelving (agg-1, pfp-2, pfp-3) | in progress | | |

**Materials merge state:** mat-0 to mat-9 are done as migrations with parity; every old table remains as a mirror.
What is left before mech and electronics can share one material model: switch the remaining readers to the core
view, then the flip to core-first and retirement of the mirrors (mat-10, Dustin's call).

**Rulings, Dustin 2026-11-28 (applied):**
- The SV08 is an unassembled kit. Tools and assets carry a readiness status (`mech/objects/access/_shared.py`
  `READINESS`): in parts with no assembly yet (`in-parts`), partly assembled, being set up, working, broken,
  not stated. Both of his machines are seeded `in-parts`, so neither counts in the `now` scenario.
- Voron 2.4-350 Z height is 310 mm. The `voron-2.4-350` printer seed and the kirimoto slicer profile seed were
  changed from 340 to 310.
- At the makerspace, normal FDM, multi-filament FDM and UV (resin) printing are three separate class requirements
  (`shopprofiles_seed.SIGNOFF_CLASSES`). The MK4S is a normal FDM machine, so it stays under the normal-FDM class.
- Build both corner options (three-way cube and brackets).
- Extend the profile rules to allow flat-printable slots "if they are feasible in the real world" (in progress).
- Explore strategies that remedy the bending weakness of standing prints, including an added support part under
  the beam; try several, compare, and keep every result (in progress: `mech-beam-strategy-study`).
- Shelf design load: **10 kg per beam** "should be fine for our initial shelving targets" (settles D-pfp-3 for the
  first shelving).
- Shelf construction (recommendation accepted): four-slot posts printed standing, two-slot flat-printable rails
  printed lying flat, the rail-underneath strongback kept for longer spans; splices kept out of the middle fifth.
- Next work, in his words: "the rework on merging materials so we can later merge mech and electronics and building
  out the test shelving" → materials mat-3, mat-4, mat-5 and the missing printed-material strengths; then agg-1,
  pfp-2, pfp-3. Second batch committed locally: framework `3554c69ea`.
- "Your recommendations on other matters": (1) brackets fasten through a T-nut sized for the lattice slot, to be
  added as a new part (the standard slot is not widened); (2) today's work is committed locally, not pushed:
  framework `4ecc79662` on `econ/mech-app-20261126`.

| three-way cube (update) | verified | `mech.mech_corner3_selftest` 75/75 | seeded at 2020 (M5) and 3030 (M8); FreeCAD B-rep probe: one valid solid, zero screw-screw and screw-cube overlap, hex-key and insertion sweeps clear; three-way frame 400 × 300 × 350: 24 screws, 0 invalid joints, mobility 0. Not load-qualified; 2020 seat wall is 2.0 mm. Does not fit 2020 with M6 or 4040 with M12. Catalogue is now 27 families, 414 variants |

| agg-1 beam splices | built (host) | `mech.mech_splice_selftest` 29/29 | `custom/beam_splice.py`: core stud (M8 rod in the tapped core bores; on the neutral axis, adds no bending stiffness; k = E A_s z^2 / L_e, upper bound) and splice plate (F = M/d, V = F/n, k from plate stretch + slip; no slip modulus held -> no-slip upper bound; refused on the standard 30-4 slot: no T-nut fits). `mech-beam-split` takes `splice` (middle fifth forbidden by default, override recorded; stagger; hardware as node members; `print_limits='knob'` optional); `mech-beam-strategy-study` takes `splice_json` (knob kept, labelled). FEM: not expressible (one rectangle, one material) |
| pfp-2 cubby | built (host) | `mech.mech_cubby_selftest` 27/27 | generator `cubby` (`custom/furniture_units.py`), analysis `mech-manufacturing-report`. **Finding:** the ruled construction does not assemble as stated: three-way cube keys meet covered rail faces (18 invalid joints); bracket post legs have no T-nut in the standard slot (44 invalid). Fixes: x-rails turned + mirror-image cube at the 4 left-handed corners; posts `30-4-sloped` (written by the generator). Both then 0 invalid, mobility 0; every part one piece on the CORE One. Record: `AI-Notes/evaluations/TEST_SHELVING_R1.md` |
| pfp-3 shelf unit | built (host) | `mech.mech_shelf_selftest` 30/30 | generator `shelf-unit` (3 levels, tiles on a joist grid for the stated machine), analysis `mech-shelf-unit-check` (rows MechBeamStudy / MechBeamStrategyResult). 540 rails pass span/200 with plate splices by 0.2 mm on the no-slip bound; creep invalid; frame redundant (reactions verdict redundant, simple distribution used, labelled) |

**Class registration (done 2026-11-28, host-verified only):** 19 mech classes added to `polariServer.py`
`defClassList` and `feature_imports.py` (13 older extrusion rows; `MechFeatureKind`, `ManufacturingCapability`,
`ManufacturingLimit`, `MechAssemblyOperation`, `AccessProfile`, `ToolAccess`). `shopprofiles` added to
`FEATURE_IMPORT_BLOCKS` and the boot seed literal, gated on the module being enabled; README written.
`import polariApiServer.polariServer` succeeds; `selftest_manifests` defClassList check no longer lists mech, voron or
shopprofiles (22/25, same three checks failing as before, now for cmod, instruments and older manifest drift).
**Not verified:** a live boot (that `GET /<Class>` serves them and the seed rows persist). Still open: the extrusion
and material-model pages are imported but not in the server's page list, so they do not seed at boot; `mech` and
`mechanical` require `composition`, which is not in `FEATURE_MODULES` (pre-existing).

Baselines after these slices: catalogue 63/63, material 53/53, assembly 96/96, motion 41/41, analysis 25/25, rotary OK,
material core OK.

Found, not fixed: `mech/custom/motion_runs.py` `_upsert` calls `db.saveInstanceInDB` directly (older code; breaks the
2026-11-26 write rule; needs a tested replacement).

### 8a. Assembly step engine (asi-0, asi-0a, asi-2, asi-2a, cft-5, cft-7), 2026-11-29

Built on `econ/mech-app-20261126`, uncommitted. Host runs only (in-container `pol` selftests were not run). The
evaluation is `AI-Notes/evaluations/ASSEMBLY_STEP_PROOF_R1.md`.

| slice | state | selftest | notes |
|---|---|---|---|
| asi-0 / asi-0a steps as rows, order without geometry | verified | `mech.mech_assembly_steps_selftest` 23/23 | `custom/assembly_steps.py`, analysis `mech-assembly-steps`. Order by assembly-by-disassembly over units (single part, rung, planar frame; T-nut pre-loads) with a JOINT oracle: key-in-slot, capture with stops from row boxes, face contact after the screws are out. Rows: one composition `RoutingDefinition` per unit (`per_unit` assembly; its name carries the unit's hash in its own frame, so identical sub-assemblies share one), plus one `RoutingOperation` (kind `join`) and one `MechAssemblyOperation` per step (`insertion_path_json` and `checks_json` filled; `camera_json` is left to the animation builder). A re-run writes no new row. |
| asi-2 geometry | verified | `mech.mech_step_proof_selftest` 18/18 | `custom/assembly_geometry.py` + `custom/freecad/assembly_worker.py` (FreeCAD 1.1.4 bundled python, server per process, the native_pair_probe pattern generalised). Every variant of the cubby (10), the shelf unit (27), the bracket cubby and the open frame is built as one valid B-rep from its family / recipe rows (a recipe is rebuilt from the variant row and checked against its size_key), and cached by spec hash. B-rep mass is within 0.6 % of the rows' mass everywhere (T-nut +0.58 %, beams -0.03 to -0.14 %). Screw thread = a nominal-diameter cylinder (stated); its engagement is checked against pi/4 (d^2 - bore^2) e. Two generator pose conventions are corrected in the geometry and reported: T-nut rotation (the shoulders must lie across the slot) and T-nut origin (the recipe z = 0 is the lip underside, while the row places it on the slot face: 2 mm). |
| asi-2 proof engine v1 + cft-5 + cft-7 | verified (cubby), run (shelf) | as above | `custom/assembly_proof.py`. Final-pose `common()` (with a box pre-filter that only says "possibly touching"); planar contact area (400 mm^2 for the 20 x 20 block); EXACT swept volume (front-face extrusion, curved faces split at the silhouette; an inexact sweep never says clear); `dof_solver` on the partial assembly; `fit_checks`; insertion along the proven path (`motion_engine.ghost_drive`); tightening (`mech-joint-fastening`, then `fastening.tightening_run` against time); support-polygon stability. Proof record = the new row class `MechAssemblyRun` (named in MECH_FREECAD_INTERCHANGE_PLAN §3.4.1), keyed by input hash: a re-run recomputes nothing (55 of 55 reused for the cubby), and identical steps share one record (shelf: 135 of 335 reused). |
| woven physics | verified | as above | Four step-kind SolutionDefinitions (`mech-run-step-base / -slide / -subassembly / -fasten`) chain eight new primitive analyses with the existing `mech-joint-fastening` through the no-code engine (AnalysisCall plus context spreading; ExecutionTrace ids are kept on the records). Physics inputs come from the core material model with their credibility (`material_view.value` / `interaction`, coverage TRUSTED rules), and human-side rates from the new `hand-assembly` ManufacturingCapability (two knob-basis limit rows; no push or lift limit seeded). |
| asi-2a order with geometry | verified | as above | the same disassembly with the B-rep swept oracle (cached per body, direction and obstacle; travel = out of the whole assembly). |

**Findings (real, not fixed: each is a design change):**
- **Cubby:** the side panels' corner squares overlap the corner cubes by 99.5 mm^3 at each cube. Fix: notch the
  corners 5 x 5 mm, or capture the side panels on the posts only.
- **Rung sub-assemblies** (a rail with one cube) rest on the cube's protruding key on a bench: hold them, or build them
  on their side.
- **Shelf:** the bottom-level joint plates hang 6 mm below the corner cubes, and their M5 heads reach 8.75 mm below.
  The unit stands on screw heads. Fix: feet of at least 9 mm under the cubes, or joist ends joined without plates under
  the rails.
- **Shelf, bracket cubby:** the M5 into the captive ISO 4035 thin nut engages 2.7 mm, against `fit_checks`' 1 x d =
  5 mm. A regular nut needs a taller pocket in the sloped T-nut.
- **Bracket cubby:** a rail's T-nuts cannot be slid in once both rail ends are closed. This is an order change, and it
  was made: T-nuts are now pre-loaded into the member on the bench before it goes in.

**Data gaps hit by every screw step** (G6): mu_thread, the tapped material on the instances, ISO 7380-1 property
classes, a tightening factor. `mech-joint-fastening` grades every joint not-evaluated, so torque and clamp are not
computed; turns come from the fit numbers (7.2 for the cube screws).

**Other gaps:**
- No damping / loss property in the material vocabulary, so the seating impact is not computed.
- No PLA-on-PLA friction (self) value, so sliding friction is not computed where a part rests.
- No cited hand push or lift limit.

**R2 (2026-11-29), the design fixes as generator options (off by default; default assemblies keep their names):**
- **`cubby(side_panel_notch='yes')`:** the panel recipe's new optional `corner_notch_mm` (5.5 mm). Cubby
  `pa-cubby@a1f9f19a1d18` grades 7 valid / 48 provisional / **0 invalid**, against 7 / 39 / 9 before.
- **`shelf-unit(corner_feet='yes')`:** four printed 30 x 30 x 11 drilled-plate feet (H = 6 + k 2.75 + margin 2,
  knob), each a gravity rest joint (`limits.rest`). Shelf `pa-shelf-unit@f8d1e55c0ac2`: stability failures go from 43
  to **0**; it grades 38 / 183 / 118, against 38 / 154 / 143.
- **Bench orientation:** the step attribute `bench_orientation` re-proves an unstable sub-assembly lying on a side.
- **Thin captive nut: not fixable as asked.** ISO 4032 M5 (m 4.7, cited) is still under the 1 x d = 5 mm rule, and
  the 8 mm sloped slot gives only 4.63 mm of pocket height with 0.8 mm walls. This is a decision for Dustin; the 118
  remaining invalid shelf steps are this.
- `mech.mech_assembly_steps_selftest` is now 26/26.

**R3 (2026-11-29):**
- **Script:** `placements` (a stated pose for every body without a motion), `joins` (with declared clearances), and
  the replay contact check. Shelf 1859 and cubby 74 pairs pass. The bench staging rule is the moved set's own extent
  + 10 mm along its proven path.
- **Nut location:** coaxiality check (37 of 37 pass); insertion steps are capped at "approximately placed"; every
  following screw step states what holds its nut.
- **Jigs:** `custom/assembly_jigs.py`, 67 slot-comb jigs in 19 designs, each with fit / hold / withdraw steps
  (optional); the nut slot DOF is removed with the jig fitted (67 of 67).
- **Grades:** shelf 105 / 317 / 118; cubby 7 / 48 / 0.
- **Selftests:** `mech_step_proof` 21/21, `mech_assembly_steps` 26/26.

**R4 (2026-11-29), the fastening-time holder:**
- Through-hole locating pins (`assembly_jigs.pin_bodies`): 236 pins in 4 designs, over 118 joins.
- Step pattern: pin all the join's nuts, then per screw pull its pin and drive the screw.
- **236 / 236** screw steps prove every nut of their join is held along the slot by a named body (its screw or its
  pin).
- Spacer combs and clips were rejected for these joints; the reasons are in ASSEMBLY_STEP_PROOF_R1 §9.
- Shelf r4: 223 / 671 / 236. The 236 invalid steps are all the thin captive nut.
- The capture note now states the real side play: 2.0 mm for 4 mm panels.

- **R5 (2026-11-30):** jigs are fitted the step before the step they serve and removed the step after.
  - Steps carry `operation_kind`, `optional`, `serves_step` and `jigs`.
  - Pin pulls are ordered inside the served screw step by the per-motion `phase` and the step's `phases` list.
  - The jig strategy registry has a selector that records what it tried and why.
  - The beam jig is a go / no-go gauge, proven both ways. A missing nut is not detected (G10).
  - S1a saddle: infeasible on all 106 joins, because the mating part covers the stems. All 106 use pins.
  - Shelf: 567 script steps; replay 2095 / 0 failed. Output in scratchpad/assembly/shelf-unit-three-way-r5.
  - Details are in ASSEMBLY_STEP_PROOF_R1.md §10.
- **R6 (2026-11-30):** the pin-plate saddle (S1b) is built and is the default (`jigs='saddle'`).
  - It has depth-step pegs, which make it a go / no-go gauge and also detect a missing nut.
  - Clamps: snap arms over the beam edges, or snap teeth into the side slots.
  - Structure per join: fit step, served screw step (peg pulls by phase), remove step immediately after.
  - Split: 102 joins on the saddle, 16 on loose pins (brackets).
  - 66 saddles are still hand-held, 36 of them on downward faces, and named.
  - G19 is run (236 / 236).
  - Shelf: 693 script steps; replay 2269 / 0 failed.
  - Details are in ASSEMBLY_STEP_PROOF_R1.md §11; output in scratchpad/assembly/shelf-unit-three-way-r6.
- **R7 (2026-11-30):** the r6 holes are now proven or named; the counts are unchanged.
  - U-clip: built, but rejected on arm strain or a neighbouring joist.
  - Band, wedge key, first screw and temporary screw: each has a stated reason it does not fit.
  - Brackets: blocked by the saddle's straight-on path, so they stay on pins.
  - Seam clamps: the washer bore keeps the gauge threshold at 0.3 mm.
  - A saddle selftest on a small shelf was added; output in scratchpad/assembly/shelf-unit-three-way-r7.
- **R8 (2026-11-30):** one solid jig per join, with screw-head holes (dk + 1 mm) and external references only.
  - Forms: beam jig (end lip, side tab) or plate jig resting on the mating part. No pegs or pins.
  - Count: 102 of 118 joins.
  - The bench go / no-go jig now carries the screw holes too.
  - Thread minimum: a tool x material junction limit on ManufacturingLimit, `process:fdm-print` x pla = 5 mm, provisional.
  - The engagement rule is kept. `mech-fastener-variants` shows no fastener passes at slot depth 9 (the screw reach is
    the binding limit). Correction: depth 10.5 fails the profile rule `slot-fits` (at most 10.1 mm); four options (depth 10.0 + head washers, a cube-interface change, a sourced screw length, or keep r8) go to Dustin; see §13.
  - Details are in ASSEMBLY_STEP_PROOF_R1.md §13.

