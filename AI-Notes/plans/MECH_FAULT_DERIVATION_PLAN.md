# Mechanical fault derivation (arc mfd)

Dustin, 2026-12-11: "deriving from mechanical schematics what potential faults exist and under what conditions they
would occur, so we can determine ways to automatically implement fault detection and prevention and schematic
revision". His order: this plan, then the binderless press as the test case, then a ringing calculation, then a
soundproofing calculation.

## 1. What exists (survey 2026-12-11, dev-holiday a2d66123 + every branch + both AI-Notes trees)

- **Schematic rows (mns, merged).**
  - `MechNetwork` holds nodes, levels and elements. Elements are typed by `MechNetworkElementKind` with a bond-graph
    role: GY, I, TF, C, R, Se, constraint or ground.
  - There are 20 seeded kinds, from motors and reducers to screws, belts, guides, gravity and ground.
  - Supporting pieces: seven views, a state space, and `MechNetworkSimRun` (stepper sync: loses steps, follows,
    rings).
  - Elements carry no limits of their own. Limits come from the rows they reference.
- **Components and assembly schematics (msc-1/2/5).** These cover `MechSchematicComponent`, Part, Port, Check, and
  `AssemblySchematic*`, with checks for interface-realised, retention, assembly step, fit and DOF.
  - **The code is in no commit or branch.** It exists only as untracked files in the live server's working tree
    (~/mech-app/framework), next to other uncommitted changes to mech and materialsScience. → mfd-0.
- **Failure-mode catalogue.** composition `FailureModeDefinition` has 11 seeds: fretting, preload loss, back-out,
  Archard wear, brittle fracture, crack growth, bond-line shear, thermal mismatch, and others.
  - It is referenced by interfaces, composition nodes and part archetypes. Only `at-leadscrew` actually names one.
  - Doctrine (PART_COMPOSITION_PRACTICE_MAP §2): failure modes are enumerated per interface and per part, never per
    assembly.
- **Checks that already evaluate a failure condition.** Each is a detector at design time:
  - fit_checks (MechConflict);
  - dof_solver;
  - joint_fastening (VDI 2230: tension, strip, bearing, slip, separation);
  - contact_forces;
  - drivetrain_check (force and speed against the motor curve);
  - mech_network_sim (lost steps);
  - screw_axis_check (whirl, buckling, back-drive, PV, L10, thermal);
  - split_nut;
  - shelf and panel checks;
  - part_requirements (long-term upper limits);
  - clinch_cframe (fatigue detail categories);
  - solenoid_lifetime (thermal, creep, wear, impact; solenoid-specific);
  - motor_fatigue / contact_wear;
  - mech_protection (guards, load paths);
  - material_origami (mobility, wood at metal, damping).

  They use several verdict vocabularies.
- **Patterns to mirror.**
  - **firmwarefaults:**
    - a fault kind breaks an Assumption;
    - a Technique restores it, at a measured cost;
    - a Scenario forces the fault before and after the technique;
    - the ScenarioRun outcome refutes or witnesses the claim.
  - **cmod `fault_signatures`:** derives the build faults of a circuit from its rows, then ranks them (suggest-only).
  - **hwnocode `schematic_rules`:** conditioning parts are placed, not needed, or needed.
- **Revisions that exist.**
  - Search tools: fastener_variants (equivalent part variants at the same locations), motor_fatigue
    `substitution_search`, belt_search, panel / beam option studies, and beam_split.
  - proof_recompute writes new rows beside old ones and never overwrites.
  - No generator adds a protection device or revises a mechanical schematic.
- **Not found anywhere:** FMEA, fault trees, HAZOP, criticality ranking, a generic (non-solenoid) wear / S-N /
  bearing-life engine, and hydraulic or thermal element kinds in mns.

## 2. Shape (proposed)

A fault is derived, not hand-listed. Each step reuses what exists:

1. **Fault rules, as rows: `MechFaultRule`.**
   - Fields:
     - what it applies to (element kind, bond role, component kind, joint kind or interface);
     - the failure mode it raises (a `FailureModeDefinition` ref; new system-level modes are seeded there, D-mfd-2);
     - the condition, stated as the check that evaluates it (an AnalysisDefinition plus the result field whose
       crossing is the fault);
     - the operating variable the threshold is reported in (load, speed, temperature, cycles, time);
     - what a fault looks like at run time (the observable: current rise, position error, temperature, sound);
     - the guard kinds that can prevent or contain it (mech_protection);
     - the revision kinds that remove it.
   - The rules are data, like hwnocode's schematic rules, so a new rule needs no code.
2. **Derivation run → `MechFaultCandidate` rows.**
   - Walk a MechNetwork with its components, the assembly schematic, joints and interfaces. Apply every matching rule
     and run its check.
   - Each candidate records:
     - the element;
     - the mode;
     - **the condition under which it occurs**: the threshold in the operating variable, e.g. "stalls above 412 N at
       40 mm/s" or "strips above 3.1 kN preload";
     - the margin at the stated duty;
     - status: occurs, margin, or not evaluated (with its gaps; unknown is never a pass).
   - Candidates are new rows per run (the proof_recompute pattern), so revisions are compared, never overwritten.
3. **Detection and prevention → suggested guards.**
   - For each candidate above a margin bar, propose:
     - **detection:** the observable, a sensor and the firmware technique (firmwarefaults rows);
     - **prevention:** a guard kind on the element's load path, with the trip band it would NEED (between normal ×
       margin and the member's capacity).
   - Suggested `MechFaultGuard` rows are marked suggested, with unknown bands, and checked by `mpr-path-check`. The
     schematic gains the guard only when a person accepts it (suggest-only, D-mfd-4).
4. **Revisions → `MechRevisionSuggestion` rows.**
   - Each suggestion names the fault it removes and how: part swap through the existing searches, a ratio change, an
     added damper (mor-2), an added guard, or a split / stiffened member.
   - It records the re-run of the derivation on the revised copy, showing which candidates went away and which
     appeared.
5. **Fault injection (later).** As firmwarefaults forces a fault on a firmware twin, mns-sim forces a mechanical
   fault: a jam, a dropped load, a missed blow, a stuck valve. It then shows whether the proposed detection sees it,
   and in how long.
6. **Fault trees (later).** Combinations, such as a guard failing at the same time as an overload, and common causes
   such as moisture at every wood joint.

## 3. Phases

- **mfd-0: put the msc component code under version control.**
  - Port the untracked msc files from the live tree into a branch from dev-holiday, together with their edits to
    tracked mech files (mech_network_basis / seed / page and the others they need).
  - Run their selftests and a used-DB boot, then merge.
  - Nothing in the live tree is touched or restarted; the files are copied.
- **mfd-1:** `MechFaultRule` and `MechFaultCandidate`, the first rules over the existing checks (drivetrain, mns-sim,
  screw axis, joint_fastening, fit, guards, origami), and the derivation over the seeded gantry networks.
- **mfd-2:** detection and prevention, as suggested guards with the bands they need, plus firmware techniques.
- **mfd-3:** revision suggestions, with a before / after derivation.
- **mfd-4: the binderless press as the test case.**
  - This needs new element kinds: a hydraulic domain (pump or jack, piston = TF by area, relief valve) and a thermal
    domain (platen heater, conduction, steam).
  - It also needs the press's own faults:
    - over-closure;
    - eccentric load / platen tilt;
    - steam blow-out at opening;
    - overheat (wood ≤ 80 °C is not the limit here; the process limit rows are);
    - frame fatigue;
    - hose burst.
- **mfd-5:** fault injection in mns-sim.
- **Then (Dustin's order):**
  - a ringing calculation: scikit-fem modal analysis with strain-energy fractions, feeding mor-2's damping check;
  - a soundproofing calculation: radiated sound and transmission loss. This is likely a separate model, and it needs
    its own sourced research first.

## 4. Rulings (Dustin 2026-12-11)

- **D-mfd-1 (mfd-0), RULED yes:** port the uncommitted msc component code from the live tree into dev-holiday before building on
  it? Recommended: yes. The other uncommitted changes in that tree are left alone and listed for Dustin.
- **D-mfd-2, RULED yes (extend the catalogue):** add system-level faults (stall, lost steps, jam, over-travel, over-closure, overload, overheat,
  resonance, loosening, back-drive, buckling, whirl) as `FailureModeDefinition` rows with locus element / interface,
  rather than a new catalogue? Recommended: yes. It keeps one catalogue and fits the per-part / per-interface doctrine.
- **D-mfd-3, RULED both:**
  - Margin and consequence is the default ranking. Occurrence is shown only where a rate is held, as in
    firmwarefaults.
  - The FMEA risk priority number (severity × occurrence × detection) is an optional view, computed only when
    someone states the scores as judgement inputs.
  - Neither view invents scores.
- **D-mfd-4 (not asked; the existing knobs-and-suggestions rule):** detection, guards and revisions are suggest-only rows that a person accepts? Recommended: yes. This is
  the existing knobs-and-suggestions rule.
- **D-mfd-4 adopted 2026-12-12** (Dustin: "on other issues just go with your judgement"): yes, suggest-only.
- **Hand-stroke knob (150 strokes per close), adopted as is 2026-12-12 on the same authority.** It stays a knob (basis
  knob, provisional): over it grades needs-check, never fail. It is changed by editing the knob, not the code.
- **D-mfd-5 (mfd-4), RULED: "both electric and by hand solutions that can solve large press cases".**
  - The test case is a press FAMILY, not one coupon press:
    - one parametric frame / platen / drive design sized from the panel and pressure (the coupon at about 20 tf up to
      the 100–150 t multi-opening route);
    - drive variants for a hand-pumped jack and an electric pump with a valve.
  - Faults are derived per variant and per size, so the derivation has to show which faults appear only at scale or
    only with power (pump, motor, relief valve, runaway).

## 5. Progress

- **mfd-0, done 2026-12-11:** msc-1/2/5 ported from the live tree into `econ/msc-port-20261211` (a0c7f1b2). Only the
  msc hunks of the live tree's tracked edits were taken. Selftests: components 13/13, assembly schematic 12/12, network
  32/32, sim 16/16, gantry 33/33.
  - Still uncommitted in the live tree (left alone for Dustin):
    - the api/endpoint retirement in mech (bench_api, category_api, implementation_api, parametric_api,
      mech_endpoints deleted);
    - the materialsScience family / route edits;
    - the custom/material_gears, library_rows_client and bench_client manifest entries;
    - many selftest edits.
- **mfd-1, built 2026-12-11:** module `mech_faults` (`econ/mfd1-20261211`, 99a61ce5).
  - Rows: MechFaultRule, MechFaultDerivation, MechFaultCandidate, MechFaultScore.
  - 10 rules over 10 detectors.
  - 12 `fm-mech-*` failure modes with locus `element`.
  - Selftest 29/29.

- **mfd-4a, built 2026-12-11:** module `mech_press` on the same branch (4bafdf80).
  - Datasheet component rows and `MechPressDesign`.
  - `mpress-check` and `mpress-family`.
  - In mech_faults: 15 press rules and `mfd-derive press=`.
  - 6 more `fm-mech-*` failure modes.
  - Selftests: mech_press 25/25, mech_faults 33/33.
- **First family result (5 MPa, 200 C, S355 frame):**
  - **200 × 200 mm (20 tf):** works by hand (2 × RC-256, Holmatro pump, 144 N handle, 48 strokes) and electric
    (1 × RC-256, ZE3, under 10 s).
  - **500 × 500 mm (128 tf):** the hand drive needs 214 strokes, over the knob (needs-check). Electric is
    2 × RR-1006 with ZE3, about 1 min.
  - **1 × 1 m (510 tf):**
    - Hand needs 9 × RR-1006, about 860 strokes, and the pump reservoir fails: 6.0 L of oil to move against 1.8 L
      usable.
    - Electric is 6 × RR-1006 with ZE3, about 3 min. The trapped oil reaches the relief after about 4 K of warming.
  - **Across all sizes:**
    - crosshead deflection (0.15 mm/m) sets the frame depth;
    - rod fatigue is unknown (no category held);
    - heat into the hydraulics and platen guidance are needs-check.
- **mfd-4b (next):**
  - hydraulic and thermal mns element kinds, so the press is also a schematic network;
  - mfd-2 suggestions and mfd-3 revisions exercised on these presses.

## 6. mfd-4: the binderless press family (D-mfd-5)

**Ruling (Dustin 2026-12-11):** "both electric and by hand solutions that can solve large press cases".

The press is a parametric family, generated from the job rather than drawn once:

- **Inputs:**
  - panel X × Y;
  - number of openings;
  - pressure and temperature, taken from the plant_composites process-limit rows (2–8 MPa, 160–220 °C,
    5–30 min);
  - drive: hand or electric.
- **Force:** F = p X Y. The frame takes F (plus the eccentric-load allowance). Cylinders take F at the system pressure.
- **Hand drive:**
  - a hand pump and cylinders;
  - handle force no more than the 200 N bar (toggle_press precedent);
  - two-speed displacement;
  - strokes and time to close and to reach pressure;
  - a held pressure that decays over the hold.
  
  At large sizes the hand route is graded honestly: the number of strokes may make it impractical without being
  impossible.
- **Electric drive:**
  - a power pack (flow, kW, duty);
  - a pressure switch / auto-hold;
  - a relief valve;
  - the motor and its own faults.
- **Frame:**
  - tie-rod (4-post) or H-frame;
  - column tension;
  - crosshead bending and deflection, for platen parallelism;
  - fatigue by cycles per day, using the clinch_cframe FHWA categories.
- **Platens:**
  - heated (cartridge power per area; Sheetpress CC BY-SA reference);
  - deflection against pressure uniformity;
  - insulation board between platen and crosshead, checked for compressive strength at temperature and for keeping
    seals and oil below their temperature limit.
- **Thickness (stop) bars** set the panel thickness and are the over-closure guard.
- **Schematic:** new mns element kinds.
  - Hydraulic domain:
    - pump (flow source);
    - cylinder (TF by area);
    - relief valve (R with a crack pressure);
    - check valve;
    - hose (C, and its burst rating).
  - Thermal domain:
    - heater (heat source);
    - platen (thermal C);
    - conduction and insulation (R).
- **Faults it must derive, each with its condition:**
  - over-pressure;
  - hose burst;
  - over-closure;
  - platen tilt from eccentric load;
  - overheat (process limit and seal limit);
  - pressure decay during the hold;
  - steam blow-out at opening;
  - frame fatigue;
  - hand-stroke impracticality;
  - motor overload / stuck valve (electric).
- **Sourced data:** being gathered into `research_notes/hydraulic_hot_press_data.md`. Datasheet figures are facts
  and are cited. Designs are only open-licensed ones.
- **Order:** the press rows and generator come first. mfd-2 (suggested detection and guards) and mfd-3 (revisions) are
  then built and exercised on the press, which gives them a real machine to work on.
