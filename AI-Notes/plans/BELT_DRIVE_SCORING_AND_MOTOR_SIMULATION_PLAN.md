# Belt drive search and stepper motor simulation plan

Status: implementation in progress, updated 2026-12-03. Saved geometry search, fixed-score enumeration, synthetic-tested averaged/PWM two-phase PM electrical models, saved ideal rigid belt coupling, and discrete operating-case envelopes linked to single-duty search now exist locally. Exact hardware calibration, hybrid/vendor-specific switching fidelity, physical belt checks, multi-duty optimization and adaptive refinement remain unfinished. See `../handoffs/BELT_DRIVE_SEARCH_AND_STEPPER_HANDOFF.md` for current implementation and validation details. No deployment, commit or push is requested.

Build reusable belt-drive units by searching parts and dimensions against one fixed engineer-defined score in Polari's existing democratic scoring system. Extend the electric motor app with real stepper dynamics so both the search and later digital twins use the same motor models. A torque-speed lookup alone does not satisfy the digital-twin requirement.

## Decisions from Dustin

- Use the existing democratic scoring system with one fixed engineer-defined score; no election is needed for this initial profile.
- Search for desired input/output performance, safety and survivability specific to belts and their component parts. Permit alternative materials and manufacturing routes where evidence supports them.
- Keep metric quantities with conversions and suitable display scaling. Torque uses N·m / N·mm; angular backlash uses rad / mrad; linear play uses m / mm / µm and a stated measurement location.
- Persistent definitions and results must be Polari tree objects, using generic persistence, API and analysis/solution machinery. No custom API or direct database writes.
- Include electric motor app work: simulate the required stepper motors under actual electrical and driver-signal behaviour, reusable in digital twins.
- Preserve existing functionality and never relax an engineering check to obtain a pass.

## Existing implementation and motor inventory

Paths below are relative to `~/mech-app/framework`; the inventory describes code and seeds, not verified live database contents.

| Existing asset | What it supplies | Boundary |
|---|---|---|
| `modules/mech/custom/belt_drive.py`, `mech_belt_seed.py`, `mech_belt_selftest.py` | Local two-pulley GT2 analysis, catalogue compatibility, ratio, speed/torque, ideal pitch-line length and wrap, explicit unknown efficiency/backlash; generic analysis and solution registration | No saved drive definition, endless-belt selection, search, component load rating or coupled dynamics |
| `modules/mech/mech_catalog_seed.py` | GT2 16T/20T pulleys, 5 mm and some 8 mm bores; 6/9 mm belt widths; bearings and fasteners | Belt variants describe cut lengths, not verified endless belts; no inferred ratings |
| `modules/gears/custom/gear_motor.py` | Motor-to-transmission connection precedent and worst-torque duty comparison | Quasi-static; most speeds supplied/assumed; cannot substitute for a dynamic stepper model |
| `modules/motors/objects/motor/_shared.py` | `clock-lavet-m0`: custom Lavet motor design with winding, geometry and alternating-pulse configuration | A pulse-driven clock motor, not a conventional multiphase hybrid stepper |
| `modules/motors/custom/motor_designer.py`, `inductance.py` | Co-energy torque machinery and electrical/pulse modelling to inspect and reuse | Characterize supported topology and validity before extending |
| `modules/mech/custom/motion_engine.py` | One-axis mechanical dynamics, friction, inertia and optional compliant stops | No coupled multiphase electrical model or belt compliance/backlash dynamics |
| `modules/mech/custom/voron/specimen.py` | Voron A-idler geometry and equivalent rotor test | Applied torque is explicitly an ideal verification input, not a motor specification |
| `modules/voron/custom/printer_cfg.py` and Voron seeds | Printer/board/firmware configuration | Sim mode has `kinematics: none`; not a physical stepper simulation |
| NEMA 17 mentions in mech storage/gridfinity tests | Example package dimensions and mass for storage | Not a motor performance model or evidence of a particular installed motor |

No model-specific NEMA 17 torque-speed dataset was located in the inspected framework. A NEMA frame designation must not determine winding, inertia or torque parameters. Inventory existing CAD, kit BOMs, firmware and connected rows before adding duplicates. Verify each motor's exact manufacturer/model and source revision. Do not infer the frame/model of a Voron axis from the printer family alone.

Motor selection:

1. **Practical first drive:** an identified stepper from the intended Voron kit, with matched driver, supply and pulley interface. Prefer an existing owned NEMA 17 if the inventory confirms it; otherwise record the actual model. Exact part selection remains open until that inventory is complete.
2. **Regression/control:** `clock-lavet-m0`, retaining its existing pulse and clock behaviour. Use it to verify shared contracts and tiny-unit scaling; do not assume a GT2 stage is mechanically suitable for it or replace its clock train.
3. **Additional steppers:** other confirmed Voron axis/extruder motors, each with its own data. Introduce another frame size or winding variant only when identified, not from generic typical values.

## Architecture and ownership

The electric motor app owns motor definitions, electrical/magnetic/mechanical state and model validation. Electronics/driver and firmware modules supply driver configuration and signals; inspect their existing contracts before adding anything. Mech owns the belt assembly and transmitted loads. MaterialsScience owns structural FEM. Scoring owns score definitions and evaluation; the search orchestration owns attempts and ranking.

Reuse existing tree-object classes wherever their meaning fits. Proposed additions, subject to schema audit:

| Object | Purpose |
|---|---|
| Motor operating model or extension of existing motor definitions | Exact motor identity; topology; sourced winding/magnetic/inertia parameters; validity domain; geometry/component references |
| Motor driver binding | Existing driver/circuit and supply references; signal convention; current regulation configuration and provenance |
| Belt drive definition | Input/output shafts, pulley and endless-belt references, centre adjustment, bearings, material/process and assembly references |
| Belt drive search specification | Duty cases, explicit targets/tolerances, candidate domains, score revision, required checks and budget |
| Search run and candidate result | Reproducible attempts, source/model revisions, operating cases, quantities, check results, score breakdown and retained designs |

All new persistent classes inherit `treeObject`, use the standard initialization decorator, and enter the module manifest, imports, class registration and seed pathways. An analysis return dictionary is a transient report, not a replacement for a persistent design or run. No need for a second persistence layer. Saved results must remain interpretable after score or motor revisions change.

Reuse `ScoreSubject`, `ScoreTerm`, `ContextualizedValue`, `ScoreContext` and `ScoreConcept`. A candidate is a score subject; its computed or measured results are contextualized values. The context identifies duty, temperature, driver/supply, material/process and model/evidence revision. Avoid duplicating whole geometry for every attempt; retain references and parameter differences.

## Fixed engineering score

Create one versioned concept, proposed name `belt-drive-engineering-v1`, using existing scoring evaluation. No ballots, elections or new score engine. Engineer-selected weights are configuration with provenance, not claimed to be democratically elected.

Proposed initial weights for review and sensitivity testing:

| Group | Weight | Terms |
|---|---:|---|
| Required output fit | 40% | Speed target error, available torque margin over the duty, backlash limit, positioning error where modelled |
| Component safety margins | 30% | Belt tension/tooth capacity, pulley tooth/hub capacity, shaft and bearing limits, motor/driver current and thermal limits |
| Survivability | 20% | Duty-cycle/temperature suitability, fatigue or life estimate where supported, wear/creep and repeated belt flexure limits |
| Practicality | 10% | Envelope, material/process feasibility, procurement availability and cost with sources |

These weights are proposed policy, not measured facts. Define explicit subweights before execution; no hidden equal weighting or automatic redistribution when evidence is missing. Freeze the profile during each run. Evaluate alternate weights as separate sensitivity runs, not by changing a running search's objective.

Normalize against fixed duty targets and cited limits, with `levelize=False`; do not use candidate-pool min/max normalization. Exact-target speed uses distance from target, not simply “faster is better.” Minimum torque requirements saturate at a configured useful margin; do not reward unlimited torque at the expense of speed. Safety reserve utility saturates at stated policy bounds to avoid unlimited oversizing. Store physical quantities and units alongside dimensionless utilities. Specify how load-case results combine (worst required case for safety; an explicit duty weighting for performance).

Hard requirements are evaluated separately from the weighted objective. A failed mandatory check makes a candidate ineligible for recommendation. Missing required evidence makes it provisional. The existing scorer's missing-term penalty is useful but is not a safety gate. Keep feasible, provisional and failed rankings separate. Use constraint violation to guide exploration toward feasibility without presenting failed candidates as successful designs.

Survivability is not a probability of survival unless a calibrated probabilistic model exists. Do not derive fatigue life, creep resistance or belt ratings from tensile strength alone. Report unsupported checks as unassessed and name the evidence needed.

## Implementation sequence

### Phase 1 Inventory and contracts

Inventory motor/driver/electronics definitions, Voron source parts and existing simulation/score/search classes. Record exact kit motor IDs, geometry, shaft and mounting interfaces, driver and supply. Separate sourced values, measurements, derived values and assumptions. Preserve the clock model as a baseline.

Define duty cases: continuous and peak torque, speed or trajectory, acceleration, load inertia, reversals, ambient conditions, operating hours/cycles and acceptable position loss. No universal numeric safety factor is assumed; attach each required factor to its source or explicit engineering policy.

Deliverable: a motor/component evidence matrix and reviewed tree-object contracts, including score term definitions and required safety checks. Missing motor data must not block geometry-only exploration, but must block a claim of a physically qualified drive.

### Phase 2 Electric motor and driver simulation

Implement the first identified stepper topology in the electric motor app. Reuse the current electromagnetic and inductance machinery where valid; establish conventions for electrical/mechanical angle, phase signs, phase offsets and units.

Represent phase voltage/current state, resistance, appropriate inductance/flux linkage dependence, back EMF, electromagnetic and detent torque, rotor inertia and losses. Couple load torque and mechanical motion. Introduce winding temperature/resistance and thermal state only with explicit parameters and a stated model; otherwise thermal capacity remains unassessed. Keep the Lavet path topology-specific.

Provide two explicit driver fidelity levels:

- Averaged current-regulated driver for search, with stated voltage/current limits, timing and approximation limits.
- Switching/event-level driver for selected digital-twin verification, consuming timestamped STEP/DIR/ENABLE or the actual selected driver interface, resolving phase current references, microstepping, current chopping/decay and relevant timing limits.

Do not substitute ideal commanded position for actual rotor motion. Compare demanded electrical steps with rotor motion to detect lag or loss of synchronism. Holding torque is not a running torque curve. Microstep command size is not a guarantee of achieved mechanical accuracy.

Define synchronized input/output contracts so a firmware/electronics simulation supplies signals and supply behaviour, while motor dynamics return currents, angle, speed, torque, losses and status. Include supply droop/shared power interaction when supported by the electronics model; explicitly mark ideal-supply runs. Establish time-step convergence, event ordering and energy-accounting checks before coupling multiple motors.

Deliverable: validated model of the first identified motor/driver pair, reusable by name, plus regression preservation of `clock-lavet-m0`. Derive operating envelopes under documented driver, voltage, temperature and load conditions for inexpensive search. Never extrapolate beyond validated conditions silently.

### Phase 3 Belt units and component checks

Add saved drive definitions and source-backed endless-belt variants. Search integer pulley tooth counts and belt tooth counts; solve centre distance within installation/tension adjustment bounds. Check profile, width, bores, shaft retention, mounting and clearance. Keep belt pitch diameter distinct from pulley outside diameter.

Allow discrete alternatives for belt construction, pulley material/process, shaft, bearings and supports. Belt body and reinforcement are separate material roles. A material substitution must trigger fresh geometry, stiffness, load and manufacturing checks. Do not freely scale a bought belt profile or preserve its rating after changing construction.

Compute transmitted forces, pretension requirements, shaft/bearing reactions and component checks using sourced methods valid for the selected construction. Include startup, reversal, overload and emergency-stop cases defined by the duty. Obtain applicable rating/derating data before declaring tooth engagement, minimum pulley size, tension or fatigue acceptable. Send structural FEM to MaterialsScience where necessary.

Deliverable: a buildable candidate definition with check-by-check evidence, or a clearly provisional/failed candidate. The score cannot supply missing ratings.

### Phase 4 Scoring and search

Register the fixed score and belt-specific terms in the existing democratic scoring module. Declare module dependencies and expose operations only through analyses/solutions.

Start with bounded discrete enumeration as a correctness baseline. Reuse candidate-generation and run/attempt contracts where suitable. `simulations/multi_scale_search.py` currently searches for a first gate-passing result and its solver mode is reserved; do not mistake it for a score maximizer or change its existing first-success semantics globally. Add an explicit optimization mode or adapter with its own acceptance tests.

Then use the score to direct a mixed discrete/continuous search: explore candidate combinations, retain high-ranking feasible and promising provisional candidates separately, and refine permitted neighbours (tooth counts, widths, belt lengths, adjustment ranges and material/process alternatives). Enforce physical/discrete constraints after each proposal. Use reproducible sampling for exploration if needed; name the algorithm and seed.

Use cheap geometry and motor-envelope checks first, coupled dynamics for the shortlist, and structural or switching-level runs where required. Cache by complete input/model/score revision. Record evaluation budget, covered domains, rejection reasons and stop reason. Report “best evaluated candidate”; claim a domain optimum only when the defined domain was exhaustively evaluated.

Deliverable: a saved, resumable search with ranked candidates, evidence coverage, physical results and score contributions. Return “no qualified candidate” when appropriate, with actionable limiting terms.

### Phase 5 Coupled drive and digital twin

Couple motor, belt, load inertia and friction with consistent force/torque and power conventions. Introduce belt elasticity/damping, backlash/lost motion and tooth skip only with an appropriate model and parameters; do not disguise prescribed motion as physical response.

The first demonstrator is one motor driving a two-pulley stage and a defined inertial/load fixture. Validate against an analytical limiting case and measured data when available. Then reuse it in a confirmed Voron axis. CoreXY requires the coupled two-motor/two-axis belt-path model and later full joint/structure validation; it is not two independent copies of the simple stage. Preserve the existing Voron source geometry and clock regression.

Deliverable: driver signals produce phase currents, rotor motion and load motion, with observable overload, tracking error and relevant thermal/voltage effects at the declared fidelity.

## Units and evidence

Canonical calculation/storage quantities: m, rad, s, N, N·m, kg, kg·m², A, V, ohm, H, W and explicit temperature convention. UI scaling: mm/µm, mrad, N·mm and RPM as a conversion from rad/s. Validate dimensions at boundaries and do not change stored values when display units change.

Distinguish output-shaft angular backlash from tooth clearance and linear axis lost motion. A measurement includes location, reversing load, method, radius if used, temperature and uncertainty. Preserve original units/source values and conversion provenance. Predicted, assumed and measured values cannot overwrite each other's evidence status.

## Acceptance and validation

1. Tree objects serialize and reload through normal Polari machinery; module manifests/dependencies and generic solution execution work. No bespoke endpoints or DB paths.
2. Hand-calculated belt ratio, direction, pitch length, centre-distance inversion and power balance; integer-tooth selection and impossible geometry refusals; unit conversion invariance.
3. Same candidate and fixed policy give the same score regardless of candidate pool/order. Missing safety evidence cannot qualify a candidate; known violations cannot be offset by cost or speed. Ranking changes are explained term by term.
4. Exhaustive small-domain test agrees with the optimizer's result; bounded/resumable attempts do not silently truncate the claimed domain; score/model revisions invalidate cache appropriately.
5. Electrical limiting cases, standstill current response, motor torque/angle conventions and energy balance; mechanical limiting cases and time-step convergence; current/supply saturation and deliberately insufficient torque produce the expected limitation rather than ideal tracking.
6. Calibrate against model-specific datasheets or measurements with their operating conditions. Reserve independent data for validation; report errors and validity domain. Simulation agreement alone is not hardware validation.
7. Retain existing mech/gear and clock tests. Test averaged and switching driver agreement within a declared tolerance and operating regime. No unsupported lifetime or safety certification claims.

## Immediate next work

Start Phase 1 with the actual Voron-kit motor and driver inventory, the motor-app contract audit and the fixed score schema. Implement the saved belt definition/endless-belt sizing alongside the motor model work, then derive the first operating envelope and connect it to the score-driven search. Geometry-only candidates may be explored sooner, with their missing motor/capacity evidence explicit.

Exact motor model, driver/supply conditions, desired duty, numeric safety policies and final score subweights remain inputs to resolve. The proposed weights above make the intended structure reviewable; they are not silently installed as approved engineering limits.

Related plans: `MECHANICAL_DRIVES_CATALOG.md`, `GEARS_PLAN.md`, `VORON_DIGITAL_TWIN_PLAN.md`, `MOTOR_GOALS_PLAN.md`. The shelf assembly-video and merge-readiness threads remain separate.

## Queued next: laser cutting and material-specific forming

Dustin requested this follow-on on 2026-12-03, **after completing the belt-drive and motor-simulation work**. Record the scope now; do not replace the active workstream or assume a machine purchase/selection.

Desired outcome: design parts from sheet stock using laser-cut flat patterns and material-specific forming/assembly strategies, carrying the relationship between stock, cut pattern, forming sequence and final part geometry.

- Materials in scope: plywood, acrylic, aluminum and steel. Establish cutting capability and process constraints for each material, thickness and machine from evidence; do not assume a single laser/process handles all four.
- Aluminum and steel: investigate cut blanks bent into corners, brackets and other part shapes. Model the flat-to-formed geometry, forming sequence, tooling access, bend allowances/radii, springback and final tolerances using material/process-specific data.
- Plywood: investigate Dustin's specific concept of cutting a pattern in the middle of a sheet so it folds back onto itself into a two-layer stack intended to act as one solid part. Preserve this as a fold-over structural concept, not merely a flexible hinge. Determine the pattern, remaining connections, fold location, layer registration, joining/bonding method and load transfer; verify whether the resulting stack achieves the required composite stiffness/strength rather than assuming it behaves like solid stock.
- Acrylic: investigate appropriate cut-and-form/join strategies separately, including whether a selected design needs controlled heating or assembly rather than a fold pattern. Determine constraints from the specific stock and process.

Start with existing laser-source inventory in `CNC_REFERENCE_BUILDS.md` §9 and existing manufacturing/material/geometry contracts. Reuse normal Polari tree objects and analyses/solutions; retain MaterialsScience ownership of material/structural validation. Preserve source provenance and distinguish experimental patterns from validated manufacturing recipes. No cutting parameters, machine suitability, plywood fold pattern or structural equivalence have been established by this scope note.

First deliverable when this workstream starts: a material/process capability matrix and a small set of flat-pattern-to-finished-part demonstrators, including a formed metal corner and the folded two-layer plywood concept, with explicit validation criteria.
