# Machine priority, shared modules and modular shape math (arc `mpm`), PLAN (mpm-1..5 and mcat-1 done)

Opened 2026-12-16 by isle-core at Dustin's direction.

> "I'd like to set priorities and groups of machines so we can prioritize the machines we need most and try to
> establish those with similar parts so we can optimize and convert parts into modular equations so we can create
> parameter spaces optimizing different machines as needed." ... "math shape definitions for optimizing reuse and
> compressing the amount of data we use is critical when we are going to have many many machine definitions in one
> computer" (Dustin, 2026-12-16)

Related plans:
- `OSE_MACHINES_SURVEY.md` (arc ose, the 565 openmachines projects);
- `PART_ARCHETYPES_PLAN.md` (archetypes, knobs, design matrix);
- `MECH_FREECAD_INTERCHANGE_PLAN.md` (families, variants and generators; Polari is the source of truth);
- `PRINTED_FURNITURE_PROOF_PLAN.md` (parametric assemblies);
- `BELT_DRIVE_SCORING_AND_MOTOR_SIMULATION_PLAN.md` and `MECH_AXIS_SPECS_PLAN.md` (searches);
- `GAS_HANDLING_PLAN.md`.

## 1. Rulings already made (Dustin, 2026-12-16)

- **D-mpm-1, priority basis: bootstrapping first.** Machines that make the parts of other machines rank first:
  the torch table, ironworker, welder, drill press, induction furnace, CNC and 3D printer. The weights are data that
  Dustin can change; they are never constants in code.
- **D-mpm-2, the first group to decompose: hydraulics / Power Cube.** That is LifeTrac, MicroTrac, the Power Cube,
  hydraulic motors and cylinders, Quick Attach and the implements.

## 2. What already exists (survey 2026-12-16): reuse it, do not rebuild it

- **Shape math:** mech `parametric_parts.FAMILY_GENERATORS` (rect-tube, rod, drilled-plate, annular-spacer, panel,
  brackets, ...), `families/` (fasteners, extrusions, revolved parts with closed-form volume, analytic profiles),
  and `MechPartFamily` / `MechPartVariant`. Every instance comes from a family name and parameters
  (`part_from_source('parametric:<family>', recipe)`), and its geometry is generated as MathShape rows.
- **Assemblies as generator plus parameters:** `parametric_assembly(generator, parameters_json)`, one assembly per
  parameter hash. The `MechSystemDefinition` template is not a row yet (mxc-2, isle's schematics arc).
- **Knobs and equations:** `PartArchetypeDefinition` (parameter_set_json, equation_refs_json), `EquationDefinition`
  (sympy), and `DesignMatrixDefinition` (coupling and tuning order).
- **Searching parameter spaces:** experiment_optimization (`ExperimentCampaign` / `ExperimentParameter` /
  `ExperimentTarget`), the belt search (bounded enumeration with a score), and drive sizing.
- **Machines:** openmachines `OpenDesignProject` / `OpenDesignSpec` / `OpenDesignFile` / `OpenDesignGasRole`,
  `ManufacturingCapability` / `ManufacturingLimit`, and one `EngineeredItem` per machine.
- **Missing:** a machine priority, a module shared by several machines, and a breakdown of each machine into shape
  references.

## 3. The design

### 3.1 Data compression: a machine is references, not geometry

- A part is stored as `family + parameters`, a few hundred bytes. It is never a mesh or CAD file in the database.
  Geometry is regenerated on demand. A CAD file stays only as a reference in the store (D-ose-2) and as the source
  the parameters were read from.
- **Identical parts are stored once.** A part's identity is a hash of its family and its normalised parameters
  (the same idea as the parametric-assembly parameter hash). Machines point at that one part row with a quantity.
- **A shared module is stored once too.** The Power Cube, Quick Attach plate or Universal Axis is a parametric
  assembly that machines reference with their own parameter values. A tractor holds a few module references, not
  thousands of parts.
- **Measure it:** each machine records bytes as references against the bytes of its CAD files in the store (mpm-5).

### 3.2 Priority (mpm-1)

- `MachinePriorityWeights`: one row of weights, a decision row naming D-mpm-1. It is a knob, never presented as a
  fact.
- `MachinePriority`: one row per OSE machine or version. It holds the score, the rank, and each component with the
  inputs it was computed from. Every input is an existing cited row; the weights are the only knobs.
  - **bootstrap:** the machine has a part-making capability, meaning mech operation kind `shape` (cut, drill, saw,
    print, cast) or `join` (weld). `condition-change` (heat treat, gas making, pressing earth) does not count.
  - **maturity:** from the GVCS stage the chart states. Off the chart, from whether the page states achieved
    figures.
  - **documentation:** whether it has cited figures and CAD files in the store.
  - **shared:** how many shared module groups the machine belongs to. This is 0 until mpm-2.

### 3.3 Shared module groups (mpm-2)

- `MachineModuleGroup`: one shared module (Power Cube, Quick Attach, hydraulic motor, hydraulic cylinder,
  Universal Axis, Universal Rotor, Universal Power Supply, ...).
- `MachineModuleUse`: machine X uses module Y, with the exact page quote that says so. Keyword counts are useless:
  every OSE page carries a navigation box naming the Power Cube and CEB.
- From the groups, find machines with the same parts, the candidates for converging onto one parametric module.

### 3.4 Decomposition of the first group (mpm-3: hydraulics / Power Cube)

Sources, in order:
1. The FreeCAD files already in the reference store. Their bodies and bounding boxes are measured, so a tube body
   maps to `rect-tube(w, h, wall, length)`.
2. The BOM pages (wiki), with quotes.
3. The cited figures (engine hp, pump gpm, cylinder bore and stroke).

Each part becomes a family plus parameters (basis `cited` or `measured`). Anything that fits no family stays a
named gap for a new family; it is never forced into a wrong family. New families (hydraulic cylinder, hose fitting,
tank, ...) are proposed to the mech owners, not invented inside openmachines.

### 3.5 Parameter spaces (mpm-4)

- Each shared module gets a `PartArchetypeDefinition`: its knobs (Power Cube: engine power, pump displacement, tube
  section, tank volume; cylinder: bore, stroke, rod, pressure) and its equations as `EquationDefinition` rows.
  Examples: hydraulic power = p * Q; cylinder force = p * A; tube bending stress = M * c / I.
- The constraints are the cited figures and limits. The objective is mass, cost or part count, chosen per study.
  The search runs on experiment_optimization or a bounded enumeration like the belt search.
- One machine's optimum is a parameter set. Several machines sharing a module can be optimised jointly, so one
  module size serves the most machines.

### 3.6 Compression check (mpm-5)

For each decomposed machine, report the bytes as references against its store CAD, the number of unique parts,
and how many machines share each part.

## 4. Slices

| slice | what | owner |
|---|---|---|
| mpm-1 | priority weights + per-machine priority (openmachines rows, computed from cited rows) | isle; **done** (§6) |
| mpm-2 | shared module groups + machine-uses-module rows with quotes | isle; **done** (§6) |
| mpm-3 | hydraulics / Power Cube decomposition into family references (store FCStd + BOMs) | isle; new families with mech owners; **BOMs done** (§6), FCStd not yet |
| mpm-4 | module archetypes, equations and parameter spaces | isle with mech (archetypes); experiment_optimization as is; **done for hydraulics** (§6) |
| mpm-5 | compression and sharing report | isle; **done** (§6) |
| mpm-6 | more decomposed machines on shared stock and modules | isle; **CEB press v17.08 + v2509P, LifeTrac 6, Power Cube v17.11, D3D Pro v20.07 + v23.12 + Universal Axis done** (§6); versions: most recent + most stable only |

## 5. Decisions still open

- **D-mpm-3: RULED (Dustin 2026-12-16):** shared module groups live in openmachines, as recommended. A
  machine-neutral module row may later move to mech, next to the mxc-2 `MechSystemDefinition`.
- **D-mpm-4: RULED (Dustin 2026-12-16):** the objective is chosen per study. There is no default.
- Also on 2026-12-16, Dustin asked to "sub-divide the openmachines into different categories". This is built as
  mcat-1 (§6).

## 6. Status (2026-12-16, isle-core)

Framework dev-holiday b405cdf2; polari-rf-node 45a10d0. openmachines selftest ALL PASS, engineered_items 33/33,
manifests 35/36 (the existing mech failure, unchanged).

- **mpm-1** (a26d8e2e): `MachinePriorityWeights` and `MachinePriority`. 346 OSE machines and versions are ranked.
  - Bootstrap comes from capabilities or the page's stated purpose.
  - Top: torch table, 3D printer, circuit mill, induction furnace, drill press, ironworker. Welder 31, tractor 52.
- **mpm-2** (34bc1f59): `MachineModuleUse` holds 125 quoted uses on 83 machines. `MachineModuleGroup` has one row per
  module.
  - Counted members: Power Cube 24, hydraulic motor 17, pump 15, cylinder 14, Quick Attach 9, Universal Axis 5.
  - Keyword counting was rejected: every wiki page's navigation box names the Power Cube. The extraction agents
    quoted the machine's own sentences, and the merge checked each quote.
  - The merge also checked that each variant is in the quote. 12 agent variants were rewritten to the quote's own
    words or blanked, for example an invented "16-27 hp".
- **mpm-3** (b405cdf2): `MachineStockSection` (geometry only, named by hash), `MachinePart` (stock + material + cut,
  or a purchased spec) and `MachinePartUse` (the BOM line as the quote).
  - Sources: LifeTrac v25's generated bom.csv (on `ose:tractor`) and the wiki Power Cube VII BOM PDF (on
    `ose:power-cube-vii`).
  - 140 lines become 136 parts and 22 stock sections. The 2"×2"×1/4" angle is one row for both machines.
  - mech has generators only for rectangular-tube and solid-round-rod. The proposed families for the mech owners
    are angle-section, plate, flat-bar, round-tube, expanded-metal-sheet and rebar.
  - Not yet: FCStd bodies as part geometry; more BOMs (CEB press, other Power Cube versions, the circular knitic
    BOM .scad).
- **mcat-1** (framework 0e75d6b5, rf-node da2a322): the category tree.
  - `MachineCategory`: level 1 is the six GVCS categories plus `unassigned`; level 2 is the machine family (407).
  - `MachineCategoryAssignment` has one row per project, with its basis and evidence: GVCS chart 181, the pages'
    own wiki category tags 168 (fixed mapping tables; ties reported), kind 3, process 11, cited related
    projects 46, unassigned 156 (82 outside designs, 74 OSE pages).
  - Result: energy 155, industry 88, habitat 78, agriculture 55, materials 21, transportation 12.
  - Possible follow-up: an agent pass that quotes each unassigned page's purpose, so those families can be placed.
- **mpm-4** (framework c7ee30eb, rf-node 8507836; scratch boot SERVER READY, 0 tracebacks): hydraulics / Power Cube as parameter spaces.
  - **mech:** a new `angle-section` family. Its native FreeCAD 1.1.4 solid equals the closed form. The other
    proposed stocks need no new family: plate / flat bar → drilled-plate, round tube → annular-spacer, rebar →
    solid-round-rod. 18 BOM parts now carry their blank's mech recipe.
  - **Equations:** 10 quoted from OSE pages, as EquationDefinition rows. 7 reproduce the worked example on their own
    page.
  - **Archetypes:** Power Cube, hydraulic cylinder and hydraulic motor (composition PartArchetypeDefinition), each
    with a model and checks.
  - **Stated values:** 45 `MachineModuleParameter` rows from cited specs.
  - **Studies:** `study_rows()` builds a BayBE campaign per study (D-mpm-4). It refuses a study without named
    targets, and refuses a knob that has no stated range.
  - **Gaps:** OSE never states shaft speed or volumetric efficiency as specs, so a study must fix or bound them.
    The LifeTrac v25 hydraulic BOM is internally inconsistent: 1.4 cipr at 3600 rpm × 0.85 is 18.5 GPM, not the
    11 GPM it prints. That is reported, not corrected.
- **mpm-4m** (framework 26bb7181, rf-node b027b53): the hydraulic parameter spaces are metric throughout (kW, bar,
  L/min, cm³/rev, mm, kN, N·m). Factors derive from the exact unit definitions. Each equation keeps OSE's imperial
  form and quote; the selftest proves the two forms agree and reproduces OSE's worked examples. Stated values keep
  the printed number and unit.
- **spec-metric** (framework 13da46f8, rf-node 0eacf9c; scratch boot clean): every OpenDesignSpec carries metric values
  beside its printed value, derived at seed time from exact unit definitions. 629 converted, 7 refused with a
  reason (no scale, typos, torque printed in lb). See the openmachines README.
- **mpm-5** (framework 196e8ff2, rf-node b7f7e2f; scratch boot clean): `MachineFootprint` rows.
  - **vs CAD:** LifeTrac v25 is 68 KB as references against 1.88 MB of store CAD (28×).
  - **Module stored once:** the Power Cube is 76 KB once against 1.54 MB copied into its 24 users (20×).
  - **vs a flat BOM table:** references gain only 1.03–1.18×, because parts rarely repeat across the two
    decomposed machines.
  - **Source-URL interning** was measured and rejected: −5% on specs, −17% on part uses, +10% on module uses.
  - **Conclusion:** the gains come from structure (references instead of CAD; modules stored once), so the way to
    raise them is more decomposed machines on shared modules.
- **Version rule (Dustin 2026-12-16):** BOMs only for a machine's most recent and its most stable version (both
  if they differ), not every version. Every version stays a project row.
- **mpm-6 / 6b** (framework e5bd672e, rf-node a8a2ce9; host selftests, no boot: rows of existing classes only):
  the CEB press v17.08 BOM, OSE's stable version ("Version 17.08 is our most current model").
  - Source: the Google Sheet the wiki page links under "BOM", read row by row. Vendor contact e-mails are never
    quoted.
  - 57 rows. 4 of its 11 stock sections are rows Power Cube VII and LifeTrac already store. Gaps stay gaps: tube
    shape, DOM ID/OD, sheet size unit.
  - The 2011 Manual Version BOM from the first mpm-6 pass was removed: it is neither the most recent nor the most
    stable version.
- **mpm-7 / 7b** (framework 8b9816e8, rf-node 0a8528c; host selftests, no boot):
  - **CEB press v2509P**, the most recent version: CNC plate blanks from its parametric OpenSCAD (vars.scad
    evaluated, 178 variables). The sources disagree on counts (assembly model, export cut lists, CNC layout), so
    each row quotes all three. 35 rows, sharing the 1/2" and 1/8" plate rows with v17.08.
  - **LifeTrac 6**, the stable version: its main order sheet is deleted (HTTP 410). The surviving steel order (11
    rows) has quantities per order; how many tractors one order builds is not printed. The 1/2" plate row is now
    used by four machines.
- **mpm-8** (framework 2b28eb4a, rf-node b4b5a15; host selftests, no boot): **Power Cube v17.11**, the most recent complete
  Power Cube with a BOM. v19.02 has only a CAD file; v18.01 is the auxiliary cube fed from v17.11's tank.
  - 21 rows, per cube. Fills (hydraulic fluid, engine oil) are not parts.
  - Its expanded-steel guard is the same part row as Power Cube VII's: the first part shared across two versions
    of one module.
- **Version status:** the version rule is met for all three machines. CEB press v17.08 (stable) and v2509P (most
  recent); LifeTrac 6 (stable) and v25 (most recent); Power Cube VII (stable) and v17.11 (most recent with a BOM).
- **mpm-9** (framework d90484a3, rf-node 77f434b5; host selftests, no boot): **D3D Pro and the Universal Axis.**
  - Version rule for the 3D printer: D3D Pro v20.07 ("Stable Release Version", 3D_Printer_Genealogy) and v23.12
    (newest in the genealogy; new project row). 44 + 83 BOM rows, each quoting its sheet row.
  - Standard bought parts are matched by designation (type + size), so one row serves both printers and the axis.
  - The Universal Axis (8 mm) is stored once, as ONE axis: the D3D Mega v23.05 sheet states its 11 axes, and each
    row tied to the axes is its total / 11 (exact). Rod length stays open; belt length is OSE's formula
    (`eq-om-ua-belt-length`, 2x + 127 mm; x not defined by the sheet). 4 more users by quote (group of 9).
    Footprint: 15 KB once vs 101 KB copied into 9 users.
  - **Quick Attach stays a gap:** OSE's Bobcat-standard sources print no quantities, and the V2 drawing's SAE
    J2513 numbers are not tied to named dimensions ("Width spacing needs to be double checked").
  - Other multi-version machines (backhoe, sawmill, trencher, ironworker, torch table, filament maker): no version
    named stable and no complete BOM for the newest, so no decomposition (survey 2026-12-17).
- **mpm-10** (framework 70a91420, rf-node 6930494a; host selftests, no boot): **Quick Attach V3, male side, from CAD.**
  - Source: the stored shapes of `File:Bobcat_QA_v3.fcstd` (sha1 d8f088d2b8). It closes mpm-9's gap for the male side.
  - Two identical final modules, 533.4 mm apart, so one attach is two modules: 12 rows, each component checked to lie
    wholly inside the final solid. Now 413 BOM lines, 396 parts, 39 stock sections, 10 projects.
  - Correction to the handoff: Pad003 (the hand lever) is 1/2" plate, but Pad004 is the round end of Pivot 1. The
    main attach plate is 1/4" (6.35 mm).
  - Open: overall width, material, welds, plate forming / flat pattern, spring, threads; the female side
    (`File:Bobcat-QA-female.FCStd`) is not read.
- **mpm-11** (framework cb24a200, rf-node 8e1869f1; scratch boot clean): **Quick Attach, female side**, from
  `File:Bobcat-QA-female.FCStd`: one bent 9.525 mm plate and two end plates, 1066.8 mm wide. Nominally the two sides
  mate with no overlap. Their sizes, fits and stacks are `tolerancing` rows; OSE states no tolerance, so all are unknown.
- **mpm-12** (same merge): **CAD bodies linked to parts** (task B, first part). 15 of D3D Pro v23.12's 17 printed parts,
  the Quick Attach parts, and the Universal Axis ends and closure, now one part row each for both printers (395 parts).
  Not linked: CarriageSide (four different bodies under one BOM line) and Spoolholder (a mesh).
- **mpm-13** (framework bd519456, rf-node e36a3f4f; scratch boot clean): **ISO 2768-c declared for the Quick Attach** (Dustin,
  2026-12-17), through a new `tolerancing` scope `machine-project` agreed with pol-core. The sides go together in height
  (2.17 mm left at worst, angles taken as exact). The hand lever and its pivot are both drawn 22.225 mm and can clash by
  up to 1 mm: it needs a stated fit. Still unknown: side play at the wedge pins (nothing says how the two modules are held
  apart) and the fits with bought bolts and pins.
- **mpm-14** (framework dev-holiday 7e71daf3; host selftests, no boot): **hand lever pivot H11/c11**, free-turning,
  boss made smaller (Dustin, 2026-12-17): hole 22.225 to 22.355 mm, boss 21.985 to 22.115 mm, play 0.11 to 0.37 mm.
- **mpm-15** (same merge): the boss step and the lever are both drawn 12.7 mm, so the bolt could clamp the lever. Dustin
  made the **step 14 mm** (2026-12-17): 0.3 to 2.3 mm of side play at ISO 2768-c. The drawn 12.7 is kept beside it
  (`DECLARED_SIZES`); the CAD file is not changed. Not checked: the shoulder bolt's length (it must reach 1.3 mm further).
- **mpm-16 was taken back out** in framework 7e0f4830: houses belong to the `buildings` module (BUILDINGS_PLAN.md). What follows is the record of what it was.
- **mpm-16** (framework dc65b2ab; host selftests, no boot): **Seed Eco-Home 4** from the "Final" sheet its BOM
  page links: 367 lines, 330 bought parts. The sheet is the buy list of more than one house ("both houses", "for 3
  houses", "150 R2000, 114 R1300") and prints no unit, so the lines are an `order` in units `as printed`; each keeps
  its Purpose note and nothing is split between houses. Lumber and sheet goods stay nominal names; no wood family is
  made up. Seed Eco-Home 7 has no BOM yet (page at 0 %, BOM page holds seven product links).
  - **To decide (Dustin):** whether to add wood stock families (they need actual sizes, which this sheet does not
    print; the Master sheet has an "Actual Dimensions" column that was not read), and whether a per-house split is
    wanted (it would need a source that states it).
- **Next:** FCStd bodies as part geometry for the other machines (handoff task B, started as mpm-12).
