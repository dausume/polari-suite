# Assembly-step physics from Polari's no-code-bound engines (spike R1, cft-10 moved up), 2026-11-29

The file name is kept from the original brief, a rigid-body engine spike. Its subject changed during the spike because
of three rulings from Dustin:
1. "Handling physics is something polari itself can handle more readily than blender and should have things for that,
   but the rendering itself should be on blender primarily."
2. "External engines for physics are fine as well, so long as they are integrated into polari already and thereby able
   to be bound via polari no-code."
3. "I would not disregard adding more physics engines if they fill gaps we need, just record the pieces of physics they
   fill as gaps."

So this document records three things:
- what the **allowed set** (Polari-native code plus engines already integrated through no-code) computes for each
  assembly step, shown by runs;
- the weaving pattern that the step engine should use;
- the gaps. The gaps table is also saved on its own as `AI-Notes/plans/PHYSICS_ENGINE_GAPS.md`.

The earlier external-engine work (Chrono, MuJoCo, PyBullet, Blender rigid body) is kept in §8 as supporting
evidence.

**Machine.** econ: Intel N95 (4 cores), 7.6 GB RAM, no GPU, system Python 3.10.12, about 5.5 GB disk free after the
spike.

**Where the work lives.** Everything is in `~/opt/physics-spike/` (scripts in `scripts/`, outputs in `out/`). The
framework was used READ-ONLY, with `PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=~/mech-app/framework:~/mech-app/framework/modules`.
Rows were seeded only in in-process managers. Nothing was committed.

**How numbers are marked.** Every number below comes from a run in this spike, unless it is marked *(inferred)* or
*(closed form)*. Material values:
- PLA density 1240 kg/m³ and E 3.5 GPa (moulded) come from `mech/custom/registry/material_properties.py` (`pla`,
  textbook-prior).
- E 2300 MPa printed-XY is the cited Prusament row that the FEM analysis read.
- μ = 0.35 is the core's `pla` vs `steel_carbon` μ_kinetic prior. It is used as a **test input**, because no PLA-on-PLA
  pair exists (a named gap).
- Stop stiffnesses k = E·A/L and damping ratio ζ = 0.05 are **stated test knobs**.

## 1. Answer in three sentences

1. Polari's allowed set already gives a real, closed-form-exact time history for every *on-path* assembly action: the
   1-DOF `mech-motion-run` (friction stick/slip, ghost drive = required hand force, compliant Kelvin-Voigt seat),
   `fastening.tightening_run` (angle, torque and preload), `mech-panel-load-check` and the scikit-fem FEM. All of
   these can be woven into one SolutionDefinition through `AnalysisCall` nodes, and a 5-node woven chain ran end to end
   on the generated cubby in 6.9 s.
2. "B-rep path proof (geometry) + Polari 1-DOF dynamics along the proven path + quasi-static checks" can honestly be
   called *physics along the proven path*. It cannot honestly be called a free multi-body simulation: it cannot
   discover a rest pose, jamming, tipping, or multi-contact settling. Those must stay named gaps on the step.
3. The smallest extensions worth building are all Polari-native:
   - (a) optional `q0`/`v0` on `MechMotionCase`, plus a step-timeline builder that writes the `simulated` block (§7);
   - (b) a quasi-static tip-margin analysis;
   - (c) fastening data rows (μ_thread, PLA compressive and shear strength, screw class), because fastening grades
     invalid today.
   A general contact engine (MuJoCo 4 with mesh SDFs looked best in §8) is a later, medium-size addition for the
   settling and jamming gaps only.

## 2. Inventory: what the allowed set can compute

### 2.1 The weaving layer (polariNoCode)

- **`call_analysis(manager, analysis, params)`** (`polariNoCode/analysis_calls.py:55`)
  - `analysis` is an AnalysisDefinition row name or a bare `module:function`.
  - The callable is `fn(manager, **params) -> dict`, and the result gets `_analysis` provenance.
  - The manager can be a `SimpleNamespace(objectTables=…, idList=[])`. No database or server is needed.
  - The row's only binding field is `callable_ref`.
- **SolutionDefinition** (`polariApiServer/solutionDefinition.py`)
  - `definition` holds the graph JSON. `SolutionExecutionEngine(manager).execute(graph, input_params, StepConfig(...))`
    walks it and returns an `ExecutionTrace`.
  - Node kinds that matter here:
    - **`AnalysisCall`** `{analysis, params:{k: literal | valueSource}, resultVariable, pick}`. The result lands in
      `context[resultVariable]`, and its top-level keys are also **spread flat** into the context, which is how a later
      node reads them.
    - `MathOperation`, `ConditionalChain`, `ForLoop` / `ForEach`.
    - `SolutionInvocation` (solution-as-step, isolated context).
    - `EngineModelOperation`, which runs `materialsScience.model_execution.execute_model` over the 14 seeded
      `EngineModelTemplate`s.
    - `CalculusOperation` / `MatrixEquationOperation` (sympy-based; `ode_solve` is symbolic only).
  - `graph_builder` (`node, solution, math, ret, var_src, …`) is the authoring DSL.
- **Time stepping.** This lives in `simulations/`: `SimulationDefinition(time_step_seconds, duration_seconds)`,
  `SimulationExecutionSolution`, and `simulation_runner.run_step`. Each step is a graph that starts at a
  `SimulationStateStep` and writes `*SimState` rows through `SimStepNextState` / `SimStepContribution`.
  - Seeded users: `pendulum-2d`, `newtonian-pendulum-3d` and `wind-field-3d`.
  - This is the general place for a hand-authored integrator. The mech motion engine does not use it: it integrates
    inside its own analysis and lands `MechMotionSimState` rows directly.
- **ExecutionTrace.** It has `executionId, solutionName, status, steps[], startedAt, completedAt, finalReturnValue`.
  Each step has `stepIndex, stateName, stateClassName, contextBefore/After, contextDiff, durationMs, executionResult,
  logOutput`.
  - **A trace is per graph node, not per physical time step.** It records *which analyses ran with which inputs and
    results*, which makes it the provenance of a step proof.
  - The replayable time history is the run's rows: `MechMotionSimState` (one per recorded step) and `MechMotionVector`
    (`samples_json` per signal).
- **Rendering hand-off.** `mech-render-execute` → `mech.custom.visualization.engine:execute_recording` (driver
  contract `begin, advance(time_s, frame), render, release, finish`). Blender runs as a worker subprocess
  (`visualization/blender_worker.py`). Blender is display only.
- **Remote engines.** `materialsScience/engines/remote.py`:
  - Plain HTTP JSON `POST {url}{path}` (urllib, through `polariApiServer.outbound.http_request` for tracing).
  - URL ladder: env `MSCI_ENGINES_URL` → the `topology.engine_metering` binding → `provider_registry` → an honest
    refusal.
  - It never raises; it returns `{ok: False, error, suggestion}`. Usage is metered. **There is no auth**, only trace
    headers.
  - The worker (falcon, `docker-compose.msci-engines.yml`: pyscf, pymatgen, sfepy) is **not in this checkout**, and the
    URLs are unset on econ.
  - `mathshapes/cad_remote.py` is the same client pattern for `CAD_ENGINES_URL`.
  - This is the existing path for running a future contact engine off the framework process (K-3).

### 2.2 Physics engines and analyses (Polari-native unless stated)

| piece | solves | DOF | records per step | stated limits | no-code binding |
|---|---|---|---|---|---|
| `mech/custom/motion_engine.integrate` | M·q̈ = F_drive − friction(μ_s/μ_k stick-slip, N or N(q)) − c·q̇ − detent − load − gravity_component. Velocity-Verlet; RK4 inside a compliant stop, with the entry step split at the exact crossing. Drives: force, or a ghost position/velocity drive (inverse dynamics → required force). Compliant stop F = max(0, k·x + c·ẋ). | 1 (linear or rotary) | `t_s, q, q_dot, q_ddot, drive, friction, normal, side_force, tip_moment_nm, power_w, at_limit, stop_force`; summary has peaks, RMS, `stop_peak_force`, penetration, contact time, absorbed energy | "ONE degree of freedom … no compliance, no backlash"; side force and tip moment are reported but "do not feed back"; no Hertz; no default stiffness | via `mech-motion-run` |
| `mech-motion-run` → `analyses:motion_run` → `motion_runs.run_polari` | builds the model from rows: `MechJoint.limits_json` (limits and `stop_max`/`stop_min`), `MechContact.mu_json`, `MechLoadCase.loads_json` (mass → inertia and N), `MechMotionCase` (drive, formula, duration, step_s) | 1 | lands `MechMotionRun`, `SimulationRun`, `MechMotionSimState` per recorded step, and `MechMotionVector` per signal | always starts at rest at the lower limit (no q0/v0); records every engine step (`dt = min(step_s, 1 ms)`), so a stiff compliant stop (dt ≈ 1e-5 s) produces tens of thousands of rows (§5) | `mech-motion-run`, `mech-run-motion-run` |
| `mech/custom/fastening` | T ↔ F (0.159P + 0.577μd₂ + μD_m/2); A_s; screw, frustum and clamped stiffness; the five joint checks; **`tightening_run`**: states over angle (run-in, tighten) | 1 (angle) | `phase, angle, angle_past_snug, advance, preload, torque` | ±30 % with prior μ; running torque not modelled; linear elastic, no yield; no embedding or relaxation | pure functions (no row) |
| `mech-joint-fastening` → `joint_fastening` | reads screw, stack and materials from rows; recommended torque, preload range, grade | — | — | grades provisional or invalid by name | `mech-joint-fastening` |
| `mech/custom/contact_forces` | press fit (Lamé), snap fit, sliding insertion μN, Hertz point and line | static | — | "nothing here is seeded as an analysis" | **none** (pure functions) |
| `mech-assembly-reactions` → `reactions.assembly_reactions` | 6 equilibrium equations per rigid body, solved by SVD; verdict by rank (determinate / redundant / mechanism) | 6 per body (statics) | reactions per joint, friction demand, residuals | rigid; bilateral joints; refuses a redundant set (needs cft-8) | `mech-assembly-reactions` |
| `mech-assembly-dof` | Grübler/Kutzbach count | — | — | "not a rank test" | `mech-assembly-dof` |
| `mech-panel-load-check` (+ `-option-study`, `-hybrid-ladder`) | closed-form strip / Navier plate, edge draw-in, slot-lip bearing, rail sag | static | checks with demand, capacity, utilisation | "closed form only"; creep always named | yes |
| `beam_mechanics` | sections, unit-load deflection, simply supported spans | static | — | — | used by `mech-beam-strategy-*` |
| **scikit-fem** (external, integrated; BSD) `materialsScience/engines/fem_engine` | 2-D plane elasticity on a rectangle (with a hole option), conduction, magnetostatics | 2-D field | stress tensor, von Mises, tip deflection | 2-D only, linear, one material per solve | `mech-beam-fem-cross-check`; EngineModelTemplates `fem-*` (no AnalysisDefinition binds the templates themselves) |
| `fem_plate_transient`, `fem_plate_thermal`, `thermal_rc`, `thermal_cauer` | thermal (time history: `times[]`) | 2-D field / lumped | yes | thermal only | pcb's own API; no mech analysis |
| `md_engine`, `meso_engine`, `lattice_dynamics_engine` (ASE, LGPL), `transport_engine`, `darcy_engine`, `dft_engine` | materials-scale physics | — | — | not relevant to assembly steps | EngineModelTemplates |
| `chassis/helical_dynamics.simulate` | ideal helical constraint folded into 1 rotary DOF | 1 | `t_s, q_rad, omega, x_m, v_m_s`, energies | "no thread contact, fit, friction, preload" | none |
| `chassis/mesh_contact`, `chassis/native_pair_probe` | static overlap volume (mesh, or B-rep `common()`) | — | — | no force model, no time | none |
| `animation/timeline.py`, `chassis/staged_assembly`, `prescribed_motion` | kinematic step chaining (lerp, slerp, screw) | — | keyframes | "never a solver result" | none |
| FreeCAD (external, LGPL) | geometry relay; `freecad_motion.py` comparison | — | CSV | "never FEM (D-mxc-7)" | `mech-freecad-compare` |
| Blender (external, GPL-2+) | display meshes, LOD, recordings | — | — | "never simulation geometry" | `mech-render-*` |
| PyBullet `mech/custom/physics/rotary_bullet_probe.py` | one-axis torque comparison | 1 | — | "NOT a … collision/contact model" | **loose probe**: CLI and selftest only, not integrated |

Counts:
- **129 seeded AnalysisDefinitions**: mech 87, nutrition 26, shelving 7, mathshapes 6, hwnocode 2, vpn 1.
- **About 134 SolutionDefinitions.** For mech, each analysis has a `mech-run-*` wrapper of the form DirectInvocation →
  AnalysisCall → ReturnValue.

The mechanics-relevant ones are:
- `mech-motion-run`, `mech-freecad-compare`
- `mech-assembly-dof`, `mech-assembly-check`, `mech-assembly-reactions`, `mech-pairing(s)`
- `mech-joint-fastening`
- `mech-beam-fem-cross-check`, `mech-beam-strategy-study/-compare`, `mech-beam-splice`, `mech-beam-split`
- `mech-panel-load-check/-option-study/-hybrid-ladder`, `shelving-load-study`
- `mech-shelf-unit-check`, `mech-frame-corner-comparison`, `mech-parametric-assembly`
- `mech-lattice-print-rules`, `mech-part-feasibility*`
- `mech-render-*` (11 rows)

There is **no thermal analysis for printed parts in mech**. *(The inventory was done by two read-only sub-agents. I
spot-checked the counts and bindings against the seed listing and the runs below.)*

**Not found anywhere in the framework:**
- multi-DOF rigid-body dynamics;
- 3-D contact detection over time;
- tipping or stability margin;
- chaining motion runs into one physical timeline.

## 3. Demonstrated time histories on the cubby (all run)

The tree was built as `mech_panel_load_selftest` builds it: core materials, mech seeds, the voron and shopprofiles
machine rows, then `extrusion_refresh`. Building it took 75 s; it was pickled to `out/tree_cubby.pkl`, which reloads in
0.2 s.

`mech-parametric-assembly` (generator cubby, three-way corners) gave assembly `pa-cubby@b4276d0b7b7c`:
- 49 instances, 25 bodies, 53 joints, 24 screws;
- mass 2144.95 g;
- the same B-rep parts exported from the generators (`scripts/export_parts.py`, FreeCAD 1.1.4 headless). The cube3
  3030 volume is 16926.4 mm³ and the 30-2-flat rail section is 462.2 mm².

**(a) Rail (30-2-flat, 180 mm, 0.1032 kg) slid on the bench onto the cube key**
- Run through `call_analysis('mech-motion-run')`.
- Ghost drive at 20 mm/s:
  - The steady required push is **0.35412 N**. The closed form μmg = 0.35 × 0.10317 × 9.80665 = 0.35412 N, so the
    error is 0.
  - There is a start-up spike of 3.354 N at t = 0. It comes from the step-change velocity profile; a smooth profile
    removes it.
  - 100 samples per signal; wall time 0.011 s.
- Hand push of 1 N (force drive) onto a compliant seat (k = E·A/L = 3.5 GPa × 400.5 mm² / 30 mm = 4.673e7 N/m,
  ζ = 0.05, dt = 1e-5 s, within the engine's own limit dt_max = 1.476e-5 s):
  - Arrival speed is 0.500 m/s.
  - **Peak seating force is 1023.7 N** at t = 0.0800 s. The undamped closed form is v√(km) + net drive = 1099.4 N;
    damping makes the simulated value 7 % lower.
  - Penetration is 0.0217 mm and contact lasts 0.148 ms. The rail rebounds; it is not seated at the end.
  - So a 1 N push sustained over 20 mm is a slam. The ghost approach is the realistic hand.
- Off-axis jamming **cannot be expressed** (a gap).

**(b) Screw M8×12 ISO 7380-1 into the rail end (joint `cube-0-00-+X-screw`)**
- `mech-joint-fastening` ran in 0.05 s and graded the joint **invalid**. The named reasons are:
  - μ_thread is missing (the tapped part has no material);
  - PLA holds no compressiveStrength;
  - no shear strength;
  - the ISO 7380-1 property classes are not established;
  - no tightening factor.
- Then `fastening.tightening_run` was run with μ_thread = μ_head = 0.35 (test inputs) and E_PLA = 2.3 GPa. The
  geometry came from the analysis's own reads: d 8, P 1.25, seat wall 3.0, hole 8.4, dk 14 standing in for d_w, and
  engagement 9.0 (an upper bound).
- The target preload of 1000 N is a test input.
- Results:
  - Torque is **3.6104 N·m**; the closed form F(0.159P + 0.577μd₂ + μD_m/2) gives 3.6104 N·m exactly.
  - 7.2 turns of run-in (9 / 1.25).
  - The angle past snug is 3.51°, equal to the closed form 2πF/(P·k_s) with k_s = 8.21e7 N/m.
  - 29 states.
- Mapped to time with a 0.5 rev/s hand rate (test knob), the run ends at 14.42 s. The preload rises in the last 0.02 s,
  because the joint is stiff.

**(c) Floor panel (180 × 150 × 4 mm, 0.1339 kg) slid 150 mm into the rail slots**
- Ghost drive at 50 mm/s through `mech-motion-run`:
  - The steady push is μmg = **0.4597 N**, which matches the closed form exactly.
  - 291 samples; wall time 0.047 s.
- A 1 N push onto a compliant seat (k = 1.68e7 N/m): arrival speed 1.10 m/s, peak 1535.8 N, against an undamped closed
  form of 1650.8 N.
- The slot-capture or lip-retention model is missing.

**(d) Cubby (2.145 kg) lifted and set down** (direct `integrate`: glue, because `run_polari` cannot set q0/v0 or a
gravity component)
- Lift by a ghost position drive 25(1 − cos πt) mm:
  - The peak required force is **21.5638 N**; the closed form m(g + 0.025π²) = 21.5640 N.
  - wall time 0.006 s.
- Set-down at 50 mm/s, released at contact, onto 4 posts (k = 4·E·A/L = 2.95e7 N/m), dt = 1e-5 s:
  - ζ = 0: **peak 419.378 N**, against the closed form mg + √((mg)² + (v√(km))²) = 419.393 N (−0.003 %).
  - ζ = 0.05: peak 390.07 N.
  - It is a rigid lumped spring, so these numbers are an upper bound for a hard floor.

**(e) Resting under gravity, and the loaded floor**
- `mech-assembly-reactions` (self weight, gravity [0, 0, −1]; centres of mass given as placeholder [0, 0, 0] part-frame
  points, because no row holds a centre of mass) returned **verdict "redundant"**:
  - rank 144 against 270 unknowns, so **126 redundant degrees**;
  - wall time 3.1 s;
  - the frame is grounded at cube-0-00, not on floor contacts.
- The verdict does not depend on the centre-of-mass values, but the reaction values would. That is why no reaction
  numbers are reported.
- So joint forces need cft-8 (a frame solver in materialsScience), and support reactions need floor-contact joints.
- `mech-panel-load-check` on the bottom panel at 28 kg, in 4.7 s:
  - bending tension 2.87 against 19.5 MPa (utilisation 0.147);
  - bending compression 2.87 against 13.44 MPa (utilisation 0.214);
  - **deflection 0.720 against L/200 = 0.725 mm (utilisation 0.993: pass, at the edge)**;
  - slot-lip bearing 0.381 against 13.44 MPa on each x-rail.
- The tip margin does not exist (a gap). *(Inferred, glue arithmetic:)* with the centre of mass at mid-height 125 mm
  (the cubby is symmetric top to bottom), the empty-cubby tip angle about the 200 mm side is atan(100/125) = 38.7°.

**Status of each step kind**

| step kind | works today as is | small glue needed | cannot be expressed |
|---|---|---|---|
| slide-insert (beam onto key) | ghost push force, compliant seat, through `mech-motion-run` | the normal force from `contact_forces` (interference, side load) into `MechContact` / the load case: today it is weight only | off-axis jamming, wedging, alignment while travelling |
| capture-panel | slide-in, as above | the same | lip retention, panel flexing in the slot |
| screw-fasten | `mech-joint-fastening`; the `tightening_run` history | data rows to lift grade "invalid"; `tightening_run` as an analysis (it is a pure function today); angle → time mapping | thread-level contact, stripping process, creep relaxation |
| carry-subassembly | the lift force by a 1-DOF ghost drive | q0/v0 for the set-down; vertical gravity_component from rows | a 6-DOF carried pose with rotation (an inverse-dynamics glue is small) |
| rest/stability | rank verdict; panel checks | centre-of-mass rows; floor-contact joints | tip margin (missing primitive); settling dynamics |
| loaded check | `mech-panel-load-check`; FEM cross-check | — | plate FEM (only plane 2-D exists); creep |

## 4. Cross-check: Polari against the closed form and against an external engine

Polari values come from `scripts/crosscheck_polari.py`, using `integrate` directly. Chrono values come from
`scripts/bench_chrono.py` (PyChrono 10 NSC, block as a triangle mesh on a mesh plate, r = 0.1 mm). Both use g = 9.81
and μ = 0.35 (test input). The block is 20 × 20 × 10 mm PLA, 4.96 g.

| case | closed form | Polari | err | Chrono 10 NSC | err |
|---|---|---|---|---|---|
| incline 15° (tan 0.268 < μ) | stays | stays | — | stays | — |
| incline 19° (tan 0.344) | stays | stays | — | stays | — |
| incline 20° (tan 0.364): a = g(sin θ − μ cos θ) | 0.12878 m/s² | 0.128783 | 0.0 % | 0.12878 | 0.0 % |
| incline 30°: a = 9.81(0.5 − 0.35·0.866) | 1.93150 m/s² | 1.931502 | 0.0 % | 1.9315 (dt 4e-3, 1e-3 and 2.5e-4 all equal) | 0.0 % |
| settle: N = mg | 0.04866 N | (1-DOF: N is an input) | — | 0.04866 N steady (std 0) | 0.0 % |
| spring stop v√(km), k 2e4, m 0.1, v 0.5 | 22.3607 N | 22.36034 (dt 1e-4), 22.36067 (dt 1e-5) | −0.0015 %, −0.00006 % | not run (no linear Hooke model exposed in this pychrono build; not pursued after the redirect) | — |
| slot push μN, N = 2 / 10 / 20 N | 0.7 / 3.5 / 7.0 N | 0.7 / 3.5 / 7.0 (max deviation 0) | 0.0 % | 1.006 / 4.433 / 11.89 N at dt 1e-4 (std 0.48 / 2.15 / 8.3); 6.12 N at dt 1e-3 for N = 10 | +44 / +27 / +70 % |

Reading:
- Polari's numbers are exact on the 1-DOF problems the video needs. They are trustworthy **for the stated model**:
  1-DOF, rigid, a lumped stop, prior μ.
- An external mesh engine reproduces gravity and friction on flat contacts exactly.
- Sliding along a mesh groove wall with a side load was noisy and biased high (+27 to +70 %) without tuning. So
  mesh-engine *forces* would need a convergence and tuning programme before being used as evidence.

## 5. Woven solution, end to end through the no-code path (run)

The graph is `scripts/demo_woven.py`, saved as `out/polari_steps/woven_solution_graph.json`. Rows were seeded only in
the process. The nodes are:

```
Start(DirectInvocation: assembly, load_kg=28, motion_case='c-ghost', load_case='c-load')
 → Panel  AnalysisCall mech-panel-load-check {assembly, panel:'bottom', load_kg}        5368 ms
 → Half   MathOperation rail_load_n = load_kg × 4.903325                               0.02 ms → 137.293 N
 → Fem    AnalysisCall mech-beam-fem-cross-check {pla, printed-XY, 180 × 30 mm, load_n = rail_load_n}   1306 ms
 → Motion AnalysisCall mech-motion-run {motion_case, load_case}                        82 ms
 → Return ReturnValue motion
```

**What it produced.**
- `trace.status = completed`, 6 trace steps, 6.85 s in total.
- The FEM (scikit-fem, the integrated external engine) gave tip deflection 48.78 / 51.41 / 52.25 mm at 560 / 2080 /
  8640 elements. Euler-Bernoulli gives 51.57 mm and Timoshenko 52.74 mm, so the finest mesh is −0.9 % from Timoshenko.
  This is a mesh-convergence grade.
- The FEM case is a solid 180 × 30 mm plane-stress cantilever, which is the analysis's fixed case. **It is a
  demonstration of data flowing between engines, not a model of the simply supported rail.**
- The motion node landed 291 `MechMotionSimState` rows, and its summary gave a steady push of μmg.

**What the trace holds.**
- Per node: `stateName, stateClassName, status, durationMs, executionResult` (`{'analysis', 'ok'}`), and the full
  `contextBefore/After/Diff`.
- So the trace is the **provenance of the step's physics evaluation**. The **replayable time history** is the run's
  `MechMotionSimState` / `MechMotionVector` rows, named by `run_ref`.

**Weaving hazards seen.**
1. AnalysisCall spreads every top-level result key into one flat context, so `ok`, `status`, `material` and `checks`
   from Panel are overwritten by Fem and Motion. Give each call a `pick`, or read through the `resultVariable` only.
2. `mech-motion-run` records every engine step. A stiff compliant seat (dt about 1e-5 s) then produces 12k to 50k rows:
   my first attempt with both hand-push cases did not finish in 900 s. The fix is a `record_dt` on `MechMotionCase`;
   `integrate()` already has the argument.

## 6. Gaps and recommendation

**Is it sufficient and honest?** The proposed pipeline is:
- the step's path, proved on the exact B-rep (asi-2 / R-5);
- plus Polari 1-DOF dynamics along that path (ghost drive = required hand force, compliant seat = seating force);
- plus quasi-static checks (fastening, panel load, FEM cross-check, rank-judged reactions).

This is honest as "physics along the proven path". Each recorded number is a real integration of the stated model,
exact against the closed form.

It must not be called a free simulation. It misses:
- rest-pose discovery and multi-contact settling (G1);
- jamming (G2);
- tipping (G3);
- body-to-body impact (G4);
- flexible contact (G5);
- thread contact and creep (G6, G7);
- carried 6-DOF poses (G8).

Rigid-body results never say anything about elastic sag, stress, creep or thread stripping. Those are the closed-form
and FEM checks.

**Recommended Polari-native extensions, smallest first.**
1. **q0/v0 and `record_dt` on `MechMotionCase`** (S). This lets runs chain, since each run starts from the previous
   `q_end` and `q_dot`, and keeps row counts sane.
2. **A step-timeline builder** (S). It reads each step's run rows and writes the `simulated` block (§7) for the
   animation builder, with grade and gaps carried through.
3. **`mech-tip-margin`** (S). Support polygon from the floor-contact features, centre of mass from the B-rep mass
   properties (FreeCAD gives these; `MechPartVariant` has no COM field today: add one), and the tip angle and
   overturning push.
4. **Fastening data** (S, data). μ_thread for steel against PLA, PLA compressiveStrength and shear strength per
   condition, and the ISO 7380-1 property classes. Without them every screw step grades invalid.
5. **`contact_forces` as analyses**, and their normal force feeding `MechContact`/`MechLoadCase` (S). Also a closed-form
   jam (peg-in-hole) check (S).
6. cft-8 (frame solver) for joint forces in the redundant frame (M, already planned). cft-9 / plate FEM for panel sag
   (M–L).

A general contact engine is still worth integrating later, **only for G1 and G2**, as a worker behind `remote.py` /
the K-3 worker pattern, wrapped as one AnalysisDefinition. See `PHYSICS_ENGINE_GAPS.md` for size and priority.

**Rulings needed from Dustin.**
- **R-a**: is "physics along the proven path" the claim the video may make, with G1–G4 shown as named gaps on the step
  sheet?
- **R-b**: may the spike's test inputs be replaced by seeded priors? These are the PLA-on-PLA μ (absent), the stop
  stiffness rule k = E·A/L, and ζ. Today they are knobs and would grade the step provisional.
- **R-c**: if G1 is taken up later, may MuJoCo's native mesh SDF be the representation? It uses the real non-convex
  mesh, not convex pieces, so it is compatible with the convex-hull ruling. R-5 still holds: mesh-based, it can say
  "settles / force needed", never "clear".
- **R-d**: the PyChrono conda build pulls in proprietary CUDA runtime and MKL. Is that acceptable, or must Chrono be
  built from source?

## 7. Proposed optional `simulated` block per step (schema `assembly-motion/1`)

It is compact: the path parameter against time along the step's proven path (straight line, rotation or screw), not
full poses.

```json
"simulated": {
  "engine": "polari:mech.motion_engine 1",
  "analysis": "mech-motion-run",
  "run_ref": "MechMotionRun name",
  "solution_trace_ref": "ExecutionTrace executionId (the woven step solution)",
  "inputs_sha256": "…",
  "path": {"kind": "line|rotation|screw", "param": "s_mm|theta_rad", "of_step_path": true},
  "dt_s": 1e-5, "record_dt_s": 0.01,
  "t_s": [0.0, 0.01, …],
  "s": [0.0, 0.2, …],
  "signals": {"drive_force_n": […], "friction_n": […], "stop_force_n": […],
              "torque_nm": […], "clamp_n": […]},
  "drive": {"kind": "ghost-velocity|ghost-position|force", "formula": "20", "ghost_label": "Ghost actuation: ideal drive, not a real motor or firmware"},
  "peak": {"drive_force_n": 0.354, "drive_force_t_s": 0.98, "stop_force_n": 1023.7, "stop_force_t_s": 0.08},
  "settle": {"verdict": "seated|rebounds|stuck|not-evaluated", "basis": "1-DOF along the proven path"},
  "checks": [{"analysis": "mech-joint-fastening", "grade": "invalid", "why": ["mu_thread", "…"]}],
  "grade": "valid|provisional|invalid",
  "provisional_inputs": ["mu 0.35 test input", "k = E*A/L knob", "zeta 0.05 knob"],
  "convergence": {"kind": "dt", "values": [1e-4, 1e-5], "peak_change_pct": 0.0015},
  "gaps": ["G2 off-axis jamming", "G3 tipping", "multi-contact settling (G1)"],
  "never": "clear"
}
```

Notes on the fields:
- `signals` holds only the series the step kind produces: slide has drive, friction and stop; screw has torque and
  clamp against t.
- The renderer only needs `path` + `t_s` + `s` to replay the motion on the proven path. Everything else is evidence
  for the step sheet.
- A future contact-engine step would add `"poses": {body: [[x, y, z, qw, qx, qy, qz], …]}`, `"mesh": {tessellation_mm,
  margin_mm}` and a mesh-convergence grade, and it would still never give the `clear` verdict (R-5).

**Run time on econ.**
- A ghost run of 100 to 300 samples takes 0.01 to 0.08 s.
- A compliant-stop run at dt 1e-5 s takes 0.08 to 0.5 s through direct `integrate`; through `run_polari`, row landing
  dominates.
- Panel check 4.7 to 5.4 s. FEM cross-check (3 meshes) 1.3 s. Reactions 3.1 s. Tree build 75 s, once.

**Determinism.** Every Polari path here is deterministic: no random numbers, fixed dt, an `inputs_sha256` on the motion
run. The hand-checkable selftests are the closed forms in §3 and §4.

## 8. External engines measured before the redirect (not integrated: supporting evidence)

### 8.1 Install and licence

| engine | install on econ | licence (how confirmed) | groove test (8 mm block in a 10 mm U-groove; floor = 14 mm, hull = 24 mm) |
|---|---|---|---|
| PyChrono 10.0.0 | micromamba prefix `~/opt/physics-spike/env` (py3.12; no system venv: `ensurepip` missing). 5.5 GB including dependencies; headless OK | BSD-3 (read: `dl/lic/chrono_LICENSE` from github projectchrono/chrono; conda-meta "BSD 3-Clause"). **The dependencies include the NVIDIA CUDA runtime (NVIDIA EULA) and Intel MKL (Intel Simplified Software Licence)**: both proprietary but redistributable (conda-meta) | NSC, mesh against mesh, radius 0.05–0.1 mm: **14.15–14.30, correct** (both the dynamic channel and a fixed one with the mesh in the body frame). Radius 0: fell through to 4.0. SMC E 1e7 dt 1e-5: 14.20–14.30, correct. SMC at E 3.5 GPa dt 1e-5: the block flew off. A fixed body with a shape-frame offset placed the mesh 9.29 mm high (23.49): my first verdict of "hull" was wrong; the cause was the offset, shown by `nonconvex_chrono3` |
| MuJoCo 4.0.1 | pip into the same prefix, about 100 MB, headless | Apache-2.0 (read: `mujoco-4.0.1.dist-info/licenses/LICENSE`) | plain `mesh` geom: **23.89, hull (wrong)**; the docs say "the collision detector works with the convex hull". Native `type="sdf" mesh=` without a plugin (SDFs native since 3.3.5, per the changelog): **13.93 (static) and 13.92 (both SDF), correct**. So K-3's "MuJoCo needs convex pieces" is out of date |
| PyBullet 3.25 | conda-forge (no pip wheel for py3.12) | zlib (read: bullet3 LICENSE.txt; conda-meta Zlib) | static mesh with `GEOM_FORCE_CONCAVE_TRIMESH`: **13.99, correct**. Default static: 24.99, hull. **Dynamic concave: fell through the ground (−4.56 m)**; dynamic default: hull. Not usable for moving non-convex parts |
| Blender 3.6.23 rigid body (Bullet) | already installed | GPL-2-or-later (read: `copyright.txt`) | passive channel, margin 0.1 mm: 14.10 (box) and 14.20 (mesh), correct. Default margin at metre scale: fell through. Active mesh against active mesh, metre scale, margin 0.1 mm: fell through. mm scene units (g = 9810): 14.01 and 14.04 relative to the channel, correct. **Poses only; no contact forces in the API.** Ruled out as the physics engine |

### 8.2 What was not done
- Real-part contact runs (beam onto the real cube key mesh, panel in the real rail slot) in an external engine: they
  were superseded by the redirect. The meshes are exported and ready in `out/parts/`.
- Chrono mesh-subdivision convergence: it timed out at 900 s on econ (a 200 mm plate subdivided to 2.5 mm).
- A Chrono linear spring-stop benchmark.
- Drake and Rapier were not tried.

### 8.3 What integrating one would take
- A wrapper on the worker, behind `remote.py`'s pattern, outside the framework process.
- An AnalysisDefinition `mech-step-settle`, plus its `mech-run-*` solution.
- A `requires.engines` manifest entry.
- The groove, incline and settle tests as the selftest.
- Size: medium.

## 9. Paths

**Scripts** (`~/opt/physics-spike/scripts/`):
- `export_parts.py` (FreeCAD export of cube3 3030, beam p30-s8 60 mm, rail 30-2-flat 80 mm, panel; STL at 3
  tessellations plus `parts.json` with B-rep volume, centre of mass and inertia)
- `geom.py`, `chrono_util.py`
- `nonconvex_{mujoco,pybullet,chrono,chrono2,chrono3,blender}.py`, `blender_rb.py`
- `bench_chrono.py`
- `polari_tree.py`, `demo_motion_steps.py`, `demo_tighten.py`, `demo_woven.py`, `crosscheck_polari.py`

**Outputs** (`~/opt/physics-spike/out/`):
- `parts/`, `meshes/`
- `nonconvex_*.json`, `bench_chrono.json`, `blender/`
- `polari_steps/` (`motion_steps.json`/`.log`, `tighten.json`, `woven_solution_graph.json`,
  `woven_trace_summary.json`, `cubby_reactions_rank.json`, `crosscheck_polari.json`)
- `tree_cubby.pkl`

**Gaps plan:** `~/mech-suite/AI-Notes/plans/PHYSICS_ENGINE_GAPS.md`.

**Disk.** The spike uses 5.9 GB, mostly the conda env. It can be deleted with `rm -rf ~/opt/physics-spike/env` if disk
is needed; the outputs do not depend on it.
