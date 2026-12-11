# Belt drive search and stepper simulation handoff

2026-12-02. Start implementation from this handoff and `../plans/BELT_DRIVE_SCORING_AND_MOTOR_SIMULATION_PLAN.md`. Dustin requested this handoff to start work on that plan. Continue the existing work; do not restart with another general proposal.

## Objective and agreed direction

Build belt-drive units from selectable parts/materials and search their parameters for desired output performance, safety and survivability. Use one fixed engineer-defined score in the existing democratic scoring system. No election is required. Add real stepper simulation to the electric motor app so later digital twins can drive the motors through electrical/driver signals, rather than prescribing their motion.

Dustin's explicit architectural requirement: any new persistent objects are Polari `treeObject` classes, automatically incorporated through Polari's normal database/API structuring. Use AnalysisDefinition/SolutionDefinition for operations. No unnecessary custom API or DB machinery.

Metric quantities are canonical, with conversions for display: N·m and N·mm for torque, rad and mrad for rotary backlash, m/mm/µm for linear play. Angular backlash, tooth clearance and axis lost motion are different quantities; record the shaft/location and measurement conditions.

## Working copies and preservation

| Repository | Branch | HEAD at handoff |
|---|---|---|
| `~/mech-app/framework` | `econ/mech-app-20261126` | `80403d264e810d48a7d4291b2aec74cca8258215` |
| `~/mech-suite` | `codex/mech-freecad-desktop` | `1c7f55668d2f6853be5cf778ab351ad4992da920` |

All new belt implementation is **uncommitted** in the framework:

- New `modules/mech/custom/belt_drive.py`.
- New `modules/mech/mech_belt_seed.py`.
- New `modules/mech/mech_belt_selftest.py`.
- Modified `modules/mech/mech_motion_seed.py`: appends belt analysis/solution seed pairs.
- Modified `modules/mech/polari-app.json`: registers files, seed imports and selftest.

The suite has the new plan and this handoff, plus pre-existing uncommitted research notes/handoff and edits to `ASSEMBLY_VIDEO_HANDOFF.md` and `MERGE_READINESS_AUDIT_R1.md`. Preserve all of them. Inspect current status before editing; do not reset these trees or assume the branch HEAD includes the work.

Nothing from this belt work has been deployed or written into a running Polari database. No new persistent belt or motor class exists yet.

## What the initial belt code actually does

`mech-timing-belt` is an analysis calling `mech.custom.belt_drive:timing_belt`. `mech-run-timing-belt` is its generic no-code solution.

It resolves three existing MechPartVariant rows (driver pulley, driven pulley, belt), checks GT2 profile and width, and screens an open two-pulley layout. It calculates ratio, same-direction speed, torque when efficiency is supplied, ideal pitch radii, wrap and continuous pitch-line length. Inputs/results use SI quantities with explicit metric display conversions. Efficiency and output angular backlash stay unknown unless supplied. Supplied values are not marked measured.

Important boundaries:

- Existing belt catalogue rows are cut-length references, not proven endless belts.
- It does not round the required length into an available integer-tooth belt or solve installation adjustment.
- No tension, component rating, bearing reaction, material-specific capacity, wear, fatigue or coupled dynamic model exists here.
- No search, score bridge, saved drive unit or motor binding exists here.
- Its report explicitly sets `physical_completion_verified=False`.
- The first slice is GT2-only; generalizing profiles requires explicit profile data and validation.

Tests run successfully during this session, from the framework directory with `PYTHONPATH=.:modules`:

- `python3 -m mech.mech_belt_selftest`: 5 unittest cases, including refusal subcases, hand arithmetic, treeObject class ancestry and actual generic no-code solution execution.
- `python3 -m mech.mech_analysis_selftest`: 25/25 checks.
- `python3 -m gears.gears_selftest`: 68/68 checks.
- `git diff --check`: clean for tracked changes.

These were host tests, not in-container/live verification. Follow the suite README and `pol` workflow for integrated checks; do not claim deployed validation from them.

## Motor findings and open inventory

Confirmed: `clock-lavet-m0` in `modules/motors/objects/motor/_shared.py`. This is the custom Lavet clock motor, with geometry/winding configuration and alternating-pulse drive. Existing `motor_designer.py`, `inductance.py`, clock simulations and tests are reuse candidates. Preserve its topology and pulse behaviour; do not treat it as a standard two-phase hybrid stepper or presume it can physically drive a GT2 stage.

The framework's NEMA 17 mentions found so far are package dimensions/mass in storage/gridfinity examples and a commercial comparison. They are not a model-specific torque-speed envelope. Dustin believes the Voron work has motor models; inspect the source CAD/inventory, other local artifacts and actual rows before concluding they do not exist. Distinguish geometry, firmware configuration and a physical electrical/mechanical model.

`modules/mech/custom/voron/specimen.py` applies an explicitly ideal test torque to a source-derived idler ring. This is not a NEMA motor simulation. `modules/voron/custom/printer_cfg.py` sim mode uses `kinematics: none`; it is not motion physics.

First practical target: identify a motor from the intended Voron kit, with its actual driver, supply and shaft interface. Use a confirmed owned NEMA 17 if present, otherwise use the actual identified model. Do not guess winding resistance/inductance, torque, inertia or frame size from the word Voron. Source/model-specific missing data must stay visible. Use the clock motor as a regression/control case for shared contracts and small quantities.

## Start here

1. Read the main plan and inspect the five framework changes above. Read applicable repository instructions and preserve the working tree.
2. Inventory reusable motor, driver/circuit, signal, simulation, search and scoring row contracts. Check Voron CAD/BOM/firmware references for exact motor/driver identification. Consult local evidence first; ask Dustin only for information the sources cannot establish. Continue schema and geometry work while physical data is unresolved.
3. Implement the first saved belt-drive definition and search/duty contracts through tree objects, preferring extensions/references to existing concepts over duplicate classes. Register imports/classes/manifests and verify generic persistence/execution. Keep frozen input/model/score revisions on runs.
4. Add integer-tooth endless-belt selection and inverse centre-distance solving with installation adjustment, profile/width/bore checks and source-backed parts. Do not relabel the existing cut-length variants as endless belts.
5. Define the fixed engineering score using the existing scoring classes. Its normalization and constraints must be specified before search is meaningful. Geometry-only scoring can run provisionally while motor/rating evidence is collected.
6. Extend the electric motor app with the first identified stepper/driver physical model. Derive operating envelopes for inexpensive search and reuse the same underlying model for signal-driven coupled verification.
7. Add score-directed parameter search, then coupled belt/motor/load simulation and the first demonstrator. Follow the acceptance checks in the plan.

The next session is authorized to begin implementation within this scope. No commit, push, deployment, outreach or acquisition of additional design files is authorized by this handoff.

## Scoring and search details to preserve

Use `ScoreSubject`, `ScoreTerm`, `ContextualizedValue`, `ScoreContext` and one fixed `ScoreConcept`. Keep inputs and results contextualized by duty, material/process, temperature, driver/supply and evidence revision. No election or separate private scoring engine.

The plan proposes group weights 40% output fit, 30% safety reserve, 20% survivability, 10% practicality. **These are proposed, not user-approved numeric policy.** Define explicit subweights and normalization bounds; record policy provenance. Never invent engineering limits or fatigue data to populate a score.

Use fixed target/limit normalization and `levelize=False`, not candidate-relative normalization. Exact speed target error differs from a minimum torque requirement. Saturate utility above a stated useful reserve rather than rewarding unlimited oversizing. Keep policy unchanged during each search; sensitivity comparisons are separate runs.

Mandatory checks are eligibility gates. Known failures cannot be compensated by high scores elsewhere. Missing required evidence makes a candidate provisional. The existing scorer penalizes missing terms but that alone is not a safety gate. Survivability is not a numerical survival probability without a calibrated reliability model.

`simulations/multi_scale_search.py` already has candidate/attempt machinery, but stops at the first gate-passing candidate; its solver kind is reserved. Reuse contracts appropriately and introduce an explicit optimization path without changing existing first-success semantics globally. Begin with bounded discrete enumeration as a correctness baseline, then score-directed refinement across valid part/parameter neighbours. Report explored domain/budget and best evaluated result, not an unsupported global optimum.

## Stepper simulation scope

Electric motor app owns motor state and model validation. Reuse driver/electronics and firmware contracts after inspection. Needed state/physics includes phase voltages/currents, resistance and flux/inductance behaviour, back EMF, electromagnetic/detent torque, inertia and losses, plus thermal behaviour where parameterized.

Support an explicitly approximate current-regulated driver for search, then switching/event-level verification driven by STEP/DIR/ENABLE or the chosen driver's actual interface. Include current limits, supply voltage, phase/microstep references and timing. Commanded position must not replace actual rotor response. Demonstrate load-induced tracking error and loss of synchronism; distinguish holding torque from running torque and microstep resolution from positioning accuracy.

Use an agreed timebase and energy/power conventions for signal, driver, motor and load coupling. Establish numerical convergence and compare against model-specific measurements/datasheets. Real electrical behaviour is in scope; a static torque-speed lookup is only a derived acceleration of search, not completion of the motor work.

Mech owns belt/load physics; structural FEM remains in MaterialsScience. First demonstrator: one identified motor, two pulleys, an endless belt and a defined load. CoreXY is later coupled two-motor/two-axis work, not two independent simple stages.

## Standing rules and related work

- Commit/push only when Dustin asks. Commit author must be `Dustin Etts <his git e-mail, as in his git config>` using explicit git `-c` overrides; agent only as Co-Authored-By.
- No custom APIs or direct DB access; no removal without a tested replacement.
- B-rep is geometry proof; mesh is only a pre-filter. Never relax engineering criteria to get a passing result.
- No invented source values, ratings, URLs or measured status. Preserve licence/provenance restrictions in `REFERENCE_BUILDS_AND_DRIVES_HANDOFF.md`; do not execute downloaded source scripts.
- Do not touch `dev-mech` / `mech-central`; no `pgrep` wait loops. Docker is permitted, but leave `isle-*` containers, swarm services and images to isle tooling. Use `pol` per the suite guide.
- Shelf-video repair and merge readiness remain separate parked threads.

Read next: `../plans/BELT_DRIVE_SCORING_AND_MOTOR_SIMULATION_PLAN.md`, `REFERENCE_BUILDS_AND_DRIVES_HANDOFF.md`, `../plans/MECHANICAL_DRIVES_CATALOG.md`, and relevant motor/Voron plans linked from the main plan.

## Continuation: saved contracts and inverse sizing (2026-12-02)

The earlier sections describe the starting state. Additional uncommitted implementation now exists:

- `MechBeltDriveDefinition` and `MechBeltSearchSpec` in `modules/mech/objects/belt/`, re-exported by `mech_belt_basis.py`. Both use `treeObject`/`treeObjectInit`. The drive references existing assembly, motor and load rows; the search input holds explicit duty/domain/check/policy references. The search specification is a declarative contract, **not an implemented optimizer**.
- Registered in the module manifest, `polariApiServer/feature_imports.py`, the server definition-class list, and empty seed pairs (no fabricated production designs).
- `mech-endless-belt` / `mech-run-endless-belt` solve the ideal pitch-line center distance for an explicitly endless GT2 catalogue variant. Requires integer teeth, source/provenance references, explicit adjustment/installation travel and nominal shaft diameters. Refuses cut lengths, impossible ranges, missing evidence references, profile/width/bore mismatches and insufficient installation travel. Source references are recorded, not independently authenticated by the sizing operation.
- `mech-belt-definition-geometry` and its solution read a saved definition. The geometry report includes frozen catalogue inputs, a SHA256 input fingerprint and model revision. This is still a transient report; persisted search runs/results and resumability remain to implement.
- No production endless-belt variant was invented or seeded. The new tests use a clearly synthetic 116-tooth fixture. No ratings, tension/stretch, shaft retention, mounting, material capacity or motor dynamics are claimed. Geometry results remain provisional.

Local motor evidence:

| Source inspected | Finding | Boundary |
|---|---|---|
| `~/Downloads/V0.2 Master Assembly RC2.zip`, member `V0.2 Master Assembly RC2.step` | PRODUCT records #2456291 `Nema14`, #2456320 `Nema14 (1)`, #2456441 `36mm Round Stepper Motor` | CAD labels only; not manufacturer/model, ownership or electrical data. This does not support assuming NEMA17. Read archive text only; no source scripts executed. |
| `~/collab/voron-20261117/cad-extract/OCCURRENCES.json` and `~/collab/chassis-20261118/source/OCCURRENCES.json` | Inspected extracted idler/frame inventory | No exact motor identity established by those subsets. |
| `modules/voron/custom/printer_cfg.py`, `board_pins.py` | TMC2209 configuration generation and STEP/DIR/ENABLE pin maps | Templates, not confirmation of installed hardware, current or supply. |
| `motors/objects/motor/MotorDesignDefinition.py`, `_shared.py` | Reusable motor row with topology-specific params/drive JSON; supported topology list currently excludes a two-phase hybrid stepper | Unknown topology silently falls back to Lavet: extend/validate explicitly before adding a hybrid model. Preserve clock seeds. |
| `motors/custom/inductance.py` | Field-derived inductance and RL pulse-response machinery | Topology-specific applicability must be checked before hybrid reuse. |
| `electrodevice/objects/circuit/CircuitDefinition.py`; `board/objects/board/SignalRoute.py` | Circuit analysis/netlist contract; firmware pin routing and configuration references | Neither alone is a timestamped chopper-driver/motor dynamics model. |

No live database inventory was performed. User was asked which kit/motor, driver and supply should be the first target; no values were inferred from the CAD labels.

Contract audit for the next slice:

- Reuse `MechLoadCase.rotary_dynamics_json` for reduced inertia/loss data, and the existing assembly/part/material rows. Do not duplicate their schemas in the drive.
- Existing `ScoreTerm` fixed min/max normalization clamps to [0,1], allowing saturated torque reserve and inverted absolute speed error. `ScoreConcept.levelize=False` is required for pool-independent scores. Use the existing `score_concept` engine; term bounds, subweights, duty aggregation and mandatory limits still need explicit policy. No score policy was installed by this continuation.
- Correction to the earlier search inventory: `multi_scale_search.run_stage_search` already supports `continue_after_winner=True` and `search.stopPolicy='exhaustive'`. These accumulate winners but retain the first valid `winner`; they do **not** maximize an engineering score. Grid generation can truncate at `MAX_CANDIDATES`; an optimization adapter must report domain coverage explicitly.

Validation so far: 14/14 host belt tests (geometry/dispatch and real tree registration/API serialization) with `hasServer=False, hasDB=False`, existing mech analysis (25/25), gears (68/68), manifest conformance and tracked diff whitespace checks. Docker socket access was denied, so no integrated container or database-restart validation is claimed. A preliminary manager probe with `hasServer=True` was stopped; use the server-disabled fixture for these tests. No commit, push or deployment was performed.

Next: identify a source-backed endless-belt product and actual motor/driver pair; implement policy validation and persistent revision-frozen runs, connect scoring and bounded optimization, then electrical and coupled verification. These remain outstanding; the full plan is not complete.

## Continuation: fixed-policy validation and frozen preparation (2026-12-02)

Additional uncommitted framework changes:

- `custom/belt_search.py`: `mech-belt-search-policy` validates explicit positive term weights, fixed finite min/max bounds, boolean direction, `levelize=False`, weighted-mean aggregation, term provenance and search policy provenance/revision. This first adapter deliberately refuses nested concepts, duplicate terms, preselected subjects, automatic normalization and unsupported bundle fields. Required ScoreContext parent chains are frozen, with missing references/cycles refused. It validates configuration only; it does not evaluate a score or establish the adequacy of engineering policy.
- `MechBeltSearchRun`: normal `treeObject` registration in basis, manifest, lazy imports, server class list and empty seed pairs. No production score policy or run is seeded. Mech declares scoring/motors dependencies in the manifest and core module-loading dependency table.
- `mech-prepare-belt-search` / `mech-run-prepare-belt-search`: creates a prepared run through the tree constructor and existing persistence debounce. Requires explicit discrete driver/driven/belt domains, records full Cartesian size separately from the evaluation budget, and freezes specification, definition, catalogue constructor fields, score/context content and explicitly referenced motor/load rows. Content SHA256 detects changed inputs or edited snapshots when preparing the same name again; identical preparation is idempotent. Generic editing is still possible: this is an integrity check, not storage-level immutability.
- Run fields include state, evaluated count, results and stop reason for subsequent execution. Current state is `prepared`, count zero, stop reason `not_started`. **No optimizer, score bridge, resumed execution, candidate results or safety-gate evaluator has been implemented.** Duty/check JSON is shape-checked and preserved, not validated as an executable engineering policy. Assembly references remain references; the preparation snapshot is not a complete coupled-physics closure.
- `mech_belt_search_selftest.py` covers policy refusal subcases, context closure/cycles, domain size versus budget, snapshot isolation, real tree/API serialization, generic solution dispatch, idempotence and refusal of edited/revised runs. Uses synthetic policy/part fixtures only, with persistence scheduling mocked in the server-disabled tree test.

Validation: new preparation tests pass; belt regression 14/14, mech analysis 25/25, gears 68/68; targeted `moduleService.manifests.conform('mech')` passes. The broad manifest suite exposed unrelated cmod/instruments definition registration and board engine deploy/binding failures; these were not changed. `pol modules selftest mech` was attempted but Docker socket permission was denied. No container, live database restart or deployment validation is claimed. No commit or push.

Physical inputs remain unresolved. Asked for the actual motor/driver/supply and target output speed/torque or load; no answer received during this continuation. The proposed 40/30/20/10 policy remains uninstalled. Next implement the scoring bridge and bounded/resumable geometry enumeration against these frozen inputs, with explicit metric bindings/duty aggregation and eligibility gates; obtain exact component evidence and numerical duty/policy before qualified physical search or the first motor demonstrator.

## Continuation: bounded geometry execution and scoring bridge (2026-12-03)

`mech-execute-belt-search` / `mech-run-execute-belt-search` now execute and resume a prepared run. This is the bounded discrete enumeration baseline, not adaptive neighbour refinement or coupled optimization.

- `MechBeltSearchSpec.metric_bindings_json` explicitly maps every policy term to a geometry metric and transform. Available metrics: `ratio` (unit `1`), center/belt length/inward/outward adjustment (unit `m`), and driver/driven wrap (unit `rad`). `identity` uses the physical value; `absolute-error` requires an explicit target and lower-is-better score direction. ScoreTerm units must match. No numerical weights, bounds, targets or products were seeded.
- Example binding: `{"ratio-error":{"metric":"ratio","transform":"absolute-error","target":1.25}}`. This is syntax documentation, not adopted engineering policy.
- Required checks use `{name, metric, unit, min and/or max, provenance}`. Known geometry violations fail eligibility independently of score. Unsupported evidence quantities stay `unassessed`, never pass. The implicit `geometry` check cannot be overridden. Every otherwise passing candidate remains **provisional** because physical capacity, motor behaviour, fatigue and mounting/retention are unassessed.
- Execution uses frozen catalogue/policy content, the existing `score_concept` engine, and existing ScoreSubject/ScoreContext/ContextualizedValue classes. Candidate reports, score breakdowns and scoring-row snapshots are persisted in the run's `results_json`; they are not separately installed into global scoring tables. A run context records the input/model/score revisions and derived evidence status.
- Deterministic driver/driven/belt enumeration uses a contiguous cursor. `batch_size` is 1..1000; the total budget remains frozen. The report separates `batch_complete`, `budget_exhausted` and `domain_exhausted`, full domain size, evaluated count, provisional ranking and failed candidates. It reports the **best evaluated candidate**, always with an empty qualified list. Completion at budget exhaustion does not imply exhaustive coverage.
- `results_revision` detects edited result content before resume. Preparation revision is now v2; execution fingerprints the adapter, belt model and scoring/timeframe implementation sources and refuses implementation drift. Prepare a new run after a code/policy/input revision. Old v1 prepared runs are retained but cannot execute with this adapter.
- Operation calls serialize through a process-local lock. This assumes the normal single-writer Polari manager, not multiple independent writers sharing the same run. Generic edits are not prevented at storage level; hashes/cursor checks detect inconsistency. No custom database or API machinery was introduced.
- Nonempty operating duty cases are explicitly refused by this geometry executor. Their aggregation and speed/torque/motor-envelope terms remain future work; no duty is silently ignored. Unknown metric bindings and unsupported transforms also refuse before updating the row.

Tests cover best-after-first selection; fixed scoring independent of enumeration order; absolute-target error; budget versus full-domain coverage; mid-run constructor reload; live catalogue/policy mutation isolation; edited/stale-run refusals; mandatory failure despite a higher score; missing capacity evidence; cut-length rejection; generic solution dispatch; and real tree/API serialization of result/scoring snapshots. Integrated database-restart validation remains outstanding: `pol modules selftest mech` again failed at Docker socket permission. No live rows were written, no deployment/commit/push occurred.

Still outstanding: adaptive score-directed refinement, independently browsable candidate score rows if needed by UI, executable duty aggregation and physical capacity checks, source-backed production endless belts, exact motor/driver/supply identity and parameters, electrical/driver simulation, coupled dynamics and measured validation. The prior physical-input question remains unanswered; implementation has not supplied guessed hardware or numeric engineering policy.

Host validation for this continuation: search preparation/execution 9/9 tests, belt 14/14, mech analysis 25/25, gears 68/68, scoring 65/65; targeted mech manifest conformance and both repositories' tracked whitespace checks passed. These are host checks, not container or database-restart results.

## User-requested follow-on (2026-12-03)

After this belt-drive/motor work is finished, Dustin wants laser cutting for plywood, aluminum, acrylic and steel, followed by material-specific strategies for forming finished parts. Examples: bent metal corners and a specially patterned middle section of plywood that permits folding it onto itself into a two-layer structural stack. Full queued scope is recorded in `../plans/BELT_DRIVE_SCORING_AND_MOTOR_SIMULATION_PLAN.md` under “Queued next: laser cutting and material-specific forming.” This is a follow-on, not a replacement for the active work. The plywood stack's solid-like behaviour is a design objective to validate, not an established property.

## Continuation: electrical PM stepper and ideal belt coupling (2026-12-03)

New uncommitted motor implementation:

- `motors/custom/stepper_dynamics.py`: two-phase constant-inductance sinusoidal PM dynamics. Integrates two phase currents, actual rotor angle/speed, electrical work, winding copper loss, rotor viscous loss and external load work with RK4. Includes reciprocal torque/back-EMF constants, explicit rotor/load inertia, viscous loss and conservative harmonic detent torque. Energy residual includes inductive, kinetic and detent potential energy changes.
- Supported topology is explicitly `two-phase-pm-stepper`. This is **not a completed hybrid-stepper model**: variable-reluctance torque, mutual inductance, saturation, iron losses and thermal behaviour remain absent. Mathematical reference: [MathWorks Stepper Motor equations and limitations](https://www.mathworks.com/help/simscape-electrical/ref/steppermotor.html). No source defaults were copied as motor parameters. All numerical motor/driver fixtures are labeled synthetic tests; no production motor row was seeded.
- STEP/DIR/ENABLE events use seconds and split integration intervals at event times. Initial event specifies all levels with STEP low. Timestamps strictly increase. Direction/enable changes take effect before a simultaneous rising STEP. Accepted pulse count and signed commanded microstep offset are separate quantities. Commanded angle never replaces actual integrated rotor state.
- Driver fidelity: approximate proportional averaged current regulation with resistive feed-forward and ideal reversible supply voltage saturation. Reference amplitude is called `current_limit_a`; it is **not a hard physical current clamp or a protection rating**. Disable must explicitly specify `short` (zero phase voltages, ideal braking). No claim of TMC2209 or other real driver's switching/decay/disable fidelity. Switching-level verification remains outstanding.
- Explicit motor parameters: `resistance_ohm`, `inductance_h`, `torque_constant_nm_a`, `rotor_inertia_kg_m2`, `viscous_nm_s_rad`, `detent_torque_nm`, integer `electrical_cycles_per_rev`, and evidence metadata. Driver requires supply, current reference amplitude, regulation time, integer microsteps, initial electrical phase, explicit kind/disable mode, and evidence metadata. Load requires added inertia, signed opposing torque, viscous loss and basis. Zero losses are explicit inputs.
- `motors-stepper-simulation` / `motors-run-stepper-simulation`: generic analysis/solution registration through new `MOTORS_SEED_PAIRS`, manifest, feature imports and ordinary seed aggregation. Optional run name saves into the existing `MotorVerificationRun`, extended with frozen input/result JSON, input fingerprint and model revision. `kind=sim-electrical-averaged`; unknown steps-taken and clock error remain None. Run-name reuse refuses changed/edited content. Existing verification summary counts these as simulation, never measured.
- Unknown MotorDesignDefinition topology now raises instead of silently turning into Lavet. Default remains Lavet; clock seeds/topology/pulse behaviour are unchanged. The legacy three-phase torque-curve operation refuses the new two-phase topology explicitly.

New mech coupling:

- `mech/custom/belt_motor.py`, `mech-belt-motor-simulation` and its generic solution couple the saved drive geometry, its motor reference and its MechLoadCase to the same electrical solver.
- Requires caller-selected `coupling_model=ideal-rigid-lossless`. Output load inertia/viscous loss reflect by ratio squared; signed opposing output torque reflects by ratio. Shaft output torque is computed from output load acceleration/loss/torque, not by multiplying electromagnetic torque while ignoring rotor acceleration.
- Uses existing `MechLoadCase.rotary_dynamics_json`; refuses spatial loads and nonzero Coulomb friction for this first smooth limiting case. Reports motor and output trajectories, frozen evidence and fingerprint. Coupled report is transient; it does not yet save a coupled SimulationRun/MechMotionRun time series.
- Everything remains provisional. Belt/pulley inertia, compliance, tension, backlash, tooth skip, ratings and hardware validation are unmodelled. No production endless belt or exact owned motor/driver pair has been established.

Validation scope: synthetic RL rise/decay, saturation, precise event timing, motor motion independent of commands, overload causing unwrapped tracking error beyond one electrical cycle, energy balance, time-step convergence, reciprocal electromechanical power, detent energy, parameter/topology refusals, real tree/API serialization and generic motor solution execution. Coupled tests check an independently calculated initial acceleration/shaft torque, output work versus output kinetic energy, evidence revisions and generic dispatch. The cycle-error flag is a diagnostic, not a calibrated stall detector.

Additional local inventory: inspected the source display composition `~/collab/voron-full-source-20261121/printer-display-package/composition/nodes/voron-full-directory-z-axis-z-motor-assembly.json`. It names geometry members and explicitly is not a manufacturing BOM; it did not establish motor identity or electrical parameters.

Next: actual hardware/evidence identification and calibration; appropriate hybrid model where required; real driver switching/decay and thermal models; reusable operating-envelope generation and duty aggregation; belt capacity/compliance and saved coupled runs. Current geometry search still refuses nonempty operating duties, and adaptive search refinement is still outstanding. Laser cutting/forming remains queued after this workstream.

Final host checks for this slice: new stepper tests 7/7; coupled belt/motor tests 3/3; existing motors 331/331 (including clock regressions); belt search 9/9; belt geometry/tree tests 14/14; mech analysis 25/25; gears 68/68. Motors and mech manifest conformance, Python compilation and tracked whitespace checks passed. Solver rejects excessive electrical/control time steps and excessive RK-stage electrical-angle/stiffness steps; convergence is demonstrated on synthetic cases, not asserted for arbitrary parameters. `pol modules selftest motors` was attempted but Docker socket access was denied, so no container or database restart validation is claimed. No commit, push or deployment.

## Continuation: ideal PWM verification and saved coupled reports (2026-12-03)

The averaged model now has an explicit switched counterpart, sharing the same motor/load equations:

- `motors/custom/stepper_driver.py` implements an **ideal sampled PWM H-bridge**, not a vendor peak-current chopper. `drive_json.kind=pwm-current-regulated` requires `pwm_period_s` and `pwm_mode=signed-zero|bipolar`. Signed-zero applies sign(request)*supply then shorts the winding; bipolar applies +supply then -supply. Both implement the latched bounded voltage request's scheduled mean. Current control is sampled at carrier starts; it is not continuously re-evaluated inside a PWM interval.
- Integration splits at both phases' switching edges, carrier starts and input-signal events. Each RK interval holds its selected phase voltages fixed, including the left-limit endpoint evaluation. At coincident signal/carrier times, signal changes apply before carrier sampling. Disable immediately shorts both windings and cancels the latched schedule; re-enable waits until the next carrier start. Sampling/edge budget is explicit and refuses excessive requests.
- Switched configurations require all five `signal_timing` entries: `step_high_min_s`, `step_low_min_s`, `direction_setup_s`, `direction_hold_s`, `enable_setup_s`, plus nonempty `timing_basis`. Values are explicit nonnegative seconds. Synthetic zero timing limits are permitted as declared ideal fixtures; no device timing is inferred. Incomplete final high/hold intervals are refused. Averaged legacy fixtures retain their existing behavior.
- Physics source context: [TI's current-regulation/recirculation discussion](https://www.ti.com/lit/wp/slyy099a/slyy099a.pdf). The sampling/control law here is our explicit ideal model. **No TMC2209/vendor blanking, dead time, adaptive decay, transistor/diode losses or protection behavior is represented.** An ideal reversible supply remains assumed. Neither the current-reference amplitude nor sampled extrema are certified protection limits.
- Motor model revision is now `two-phase-pm-rk4-v2`; input snapshots also fingerprint the motor/driver implementation source. Saved PWM motor reports use `MotorVerificationRun.kind=sim-electrical-pwm`. Reusing a saved name with edited content or relabeled kind (including measured) refuses. No actual motor or driver row was seeded.

New `motors-compare-stepper-drivers` / `motors-run-compare-stepper-drivers`:

- Runs declared PWM and averaged versions of the same case without mutating the motor row. Caller specifies a final averaging window and explicit absolute tolerances for `angle_rad`, `speed_rad_s`, `mean_phase_current_a` and `energy_residual_j`.
- Current comparison uses time-weighted piecewise-linear quadrature, not an unweighted average of uneven switching samples. Energy criterion is the larger absolute balance residual of the two runs. `agreement_within_tolerances` is separate from successful execution and from hardware validation. Failure does not change tolerances. Agreement is limited to the supplied case/window.
- Synthetic comparison first exceeded its declared angle tolerance at the coarser carrier; reducing the PWM period met the same tolerance. Time-step refinement was separately checked with fixed carrier period. These are numerical consistency tests, not a real-driver match or an operating envelope.

Saved ideal belt/motor coupling:

- `mech-belt-motor-simulation` now accepts optional `run`. It persists the report, full motor/output sample snapshots and frozen inputs in the existing `MechMotionRun`, through the ordinary tree and persistence debounce.
- `inputs_sha256` records the combined input fingerprint. Name reuse is idempotent for unchanged content and refuses different inputs or edited reports. `drive_source=force-drive`; row `ok=False`, empty confirmation, and report summary `eligibility=provisional` prevent numerical execution success from asserting physical qualification. Geometry is a passing check; physical capacity is explicitly unassessed.
- This is report-backed persistence, not a new SimulationRun/MechMotionSimState timeline or resumable coupled integration. Motion-case/simulation-run references remain empty for the direct analysis. No custom database or API was added.
- The same coupling supports both averaged and PWM drivers, retaining the explicit ideal-rigid-lossless assumption and the same load-reflection equations.

Outstanding work remains exact hardware identification/calibration, vendor-specific switching behavior, hybrid/thermal models where required, operating-envelope generation and duty aggregation, physical belt checks/compliance, adaptive search refinement and measured validation. The laser cutting/forming workstream remains queued afterward. No commit, push or deployment.

Final host validation for this continuation: PWM driver/comparison tests 8/8, saved coupled/PWM coupling tests 5/5, existing stepper tests 7/7, motors 331/331 and belt search 9/9. Motors/mech manifest conformance, Python compilation and both repositories' tracked whitespace checks passed. `pol modules selftest motors` again failed at Docker socket access; no integrated container or database-restart validation is claimed.

## Continuation: discrete operating envelopes and exact duty-backed search (2026-12-03)

Operating-case evaluation now exists in `motors/custom/stepper_envelope.py`:

- Generic operations: `motors-prepare-stepper-envelope`, `motors-execute-stepper-envelope`, `motors-lookup-stepper-envelope`, each with a `motors-run-*` solution. Persistence reuses MotorVerificationRun with `kind=sim-operating-envelope` and a new `result_revision` checksum. No production cases or policy values are seeded.
- A case contains exactly `name`, signed `step_rate_hz`, explicit `load` (inertia, signed opposing torque, viscous loss, basis) and explicit motor `initial_state`. Protocol declares `duration_s`, `dt_s`, final averaging `window_s`, `start_delay_s`, `pulse_high_fraction` and total evaluation `budget`. These are constant pulse-rate launch/hold experiments, not an assertion of steady-state or continuous-duty capacity. Whole pulses are generated; unrepresentable/excessive event domains refuse. Real PWM timing requirements are checked using the declared driver contract.
- Acceptance policy explicitly supplies `speed_error_max_rad_s`, `tracking_error_max_rad`, `phase_current_max_a`, `energy_residual_max_j` and `provenance`. An observed complete electrical-cycle tracking slip also fails a case. Caller policy is never adjusted to obtain a pass. Numerical solver refusal is a separate `refused` result, not a fabricated physical failure/measurement.
- Reports retain finite-window mean speed, target/error, sampled maximum tracking error/current, energy accounting, voltage saturation and individual checks. `passed` means these finite model checks passed; every result remains hardware-unvalidated. No maximum running torque, holding-torque rating, thermal capacity or fatigue life is inferred.
- Inputs freeze motor/driver/source content, protocol, initial states, loads, acceptance policy and implementation fingerprints. Batch execution resumes a contiguous case prefix with explicit total domain, budget and stop reason. Content checks detect edited results/cursors; changed implementation requires a new envelope. Historical exact lookup remains possible with `model_implementation_current=False` explicitly reported.
- Lookup requires the exact envelope input fingerprint and complete evaluated case JSON. No interpolation, extrapolation, nearest-case selection or assumption that an unevaluated point passes. Failed/refused status is returned intact. Frozen source conditions remain available in the response.

Belt search now supports **one** finite duty through `mech/custom/belt_duty.py`:

- `MechBeltSearchSpec.duty_cases_json` may contain a single object with exactly: `name`, `kind=finite-envelope-case`, `coupling_model=ideal-rigid-lossless`, `envelope_ref`, `envelope_input_revision`, `load_case_ref`, signed `target_output_speed_rad_s`, signed `output_load_torque_nm`, and complete motor `initial_state`.
- Preparation checks that the envelope came from the drive's exact motor/driver/evidence content and freezes its evaluated results as well as its input revision. The existing load-case contract supplies output inertia/viscous loss; spatial loads and nonzero Coulomb friction refuse this limiting-case path.
- Per candidate, required motor STEP rate follows the ratio, motor electrical cycles and microsteps. Output load torque reflects by ratio, inertia and viscous loss by ratio squared. A unique evaluated case must match rate, reflected load and startup state. Matching permits only relative floating-point roundoff (1e-12), not an operating range. Missing, ambiguous, unevaluated or solver-refused cases remain unassessed; there is no interpolation or free extrapolation to nearby inertias/loads.
- A matched motor case contributes an automatic mandatory `motor_duty` gate. Failed model checks fail candidate eligibility regardless of score. Passing model checks still leave the drive provisional because component capacity and hardware validation remain missing.
- New score/check metrics: `output_speed_error_rad_s` (`rad/s`), `output_tracking_error_rad` (`rad`), `motor_phase_current_a` (`A`). Error metrics require identity transform and lower-is-better direction; existing fixed normalization/weights remain in the scoring engine. Missing motor metrics produce absent ContextualizedValue rows and the existing missing-term penalty, never zero-error fabricated data. The ScoreContext records the duty, matched case, protocol, policy and envelope revision.
- Search preparation revision is v3 and fingerprints motor/envelope/duty implementation sources as well as geometry/scoring. Existing prepared runs are retained but must be re-prepared under the new revision to execute. Multi-duty aggregation and torque-reserve/lifetime metrics are still unsupported, not silently averaged or invented.

Validation for this continuation: discrete-envelope tests 4/4 (including real tree/API serialization, generic preparation/execution, resume/reload, exact lookup and refusal paths); duty bridge tests 5/5 (including nonzero speed/torque reflection, inertia mismatch, unassessed/missing-score behavior, frozen source isolation and mandatory failures despite high scores). Existing belt search 9/9, stepper 7/7, motors 331/331 and mech analysis 25/25 passed. Motors/mech manifest conformance, compilation and whitespace checks passed. Tests use only synthetic fixtures. Docker socket access remains denied as recorded in the immediately preceding continuation; no container/database-restart validation, deployment, commit or push is claimed.

Remaining: confirmed hardware and source-backed production belt data; calibrated hybrid/vendor/thermal models where needed; physical belt capacity/compliance checks; multi-duty aggregation and adaptive score-directed refinement; physical demonstrator and measured validation. The infrastructure can now screen one exact finite motor experiment during geometry search, but it cannot yet qualify a real drive or derive a continuous torque-speed envelope.
