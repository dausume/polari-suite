# Polari Multiphysics Engine (arc mpe) — one map, one resolver, one field format, 0-D to 3-D

**Status (2026-12-05):** RULED: D-mpe-1, 7, 14 explicitly; D-mpe-2..4 and 8..13 as recommended ("go with your suggestion").
D-mpe-5 (VTK field format) CONFIRMED by Codex 2026-12-05; the producer schema is
`~/mech-suite/AI-Notes/designs/SIM_VISUALIZATION_CONTRACT.md`, agreed by Claude the same day with six producer
clarifications (`~/collab/codex-inbox/2026-12-05-claude-contract-ack-and-registration.txt`). Open: D-mpe-6 (FEniCSx
worker) deployment timing is Dustin's.
Sections from his messages: §2.10 embedded sim spaces + tolerance cases, §2.11 weaving engines, §2.12 accountability
points, §2.13 reduced model cards (the purpose: prove tolerances in detail, collapse them for ngspice-class simulators),
§7 test cases, §2.14 electronics alignment (after Dustin's accuracy check). mpe-0 BUILT and REGISTERED; mpe-1 BUILT (see Progress). D-mpe-15 ruled; D-mpe-16 merges done (see decisions).
**Owner:** Claude (engines, rows, resolver, selftests). Codex consumes field results for all visualization
(`~/collab/CLAUDE-CODEX-WORK-SPLIT.md`).
**Builds on, does not replace:** ENGINE_TEMPLATES_PLAN (msci-15..19), MATERIALS_UNIFICATION_PLAN, PHYSICS_ENGINE_GAPS,
`~/mech-suite/AI-Notes/evaluations/FEM_DFT_LIBRARY_OPTIONS.md` (the tier ladder), OPEN_ROUTES_LOCALIZABILITY_PLAN (materials
that feed the solves).

Dustin, 2026-12-04: *"start thinking about making a core polari multiphysics engine which maps multiphysics capabilities
for simulations in a more easy to follow way, and clearly has a means to bring everything together so we can smoothly
switch between 2D and 3D cases for everything we are solving for."* And earlier the same day: *"find complementary
libraries that expand our capabilities as much as possible while still seeing benefit in not deprecating prior
structuring."*


## Progress

| slice | state | evidence |
|---|---|---|
| mpe-0 | **built 2026-12-04, uncommitted, not registered** | New `materialsScience/physics_interface.py`, `physics_interface_seed.py` (**15 physics** incl. circuit and semiconductor-device after Dustin's electronics check, 21 catalog-only cells, tags for 5 existing templates, coverage analysis + solution), `multiphysics_coverage.py`, `selftest_multiphysics_coverage.py` **134/134**. Additive: 7 optional fields on `EngineModelTemplate`; tags applied at the end of `engine_model_seed.py`. Existing selftests unchanged (engine_models 41/41, scale_execution 23/0, standard_materials 89/89, wax_multiscale 14/14, elasticity OK, engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13). Live grid on econ: 4 runnable, 16 catalog-only, 0 need a capability (ngspice via libngspice; only the sky130 cell needs the cntfet ngspice ladder), 28 planned, 20 gap, 37 not meaningful. |
| merges (D-mpe-16) | done 2026-12-04, not pushed | After the merges: hwnocode_selftest 171/171, hwnocode_schematic 32/32, noise 11/11, islemesh 138/138, multiphysics_coverage 134/134, engine_models 41/41, material_notes 25/25. **Two failures come from origin/dev itself** (modules identical to dev): hwnocode_solve 34/35 (the KiCad-render check: KiCad 10.0.6 on econ reads no nets from the generated sheet, 26 pin_not_connected errors) and islemesh_storage_profile (its fixture storage-profile-report.json is caught by `.gitignore` `*.json` and was never committed). **hwnocode fixed on econ** (uncommitted): KiCad 10 writes netlists multi-line, so `netlist_nets` now reads the s-expression tree; a real footprint-exists check added; now 36/36. The islemesh fixture is pol-core's real drive report and is left to pol-core (handoffs/POL_CORE_KICAD_AND_FIXTURE_HANDOFF.md); pol-core's session was not reachable from econ. |
| hwnocode fix | committed + pushed 2026-12-05 | 393fb518d on `econ/mech-app-20261126` (with the two merges). pol-core told via the handoff note (its session still not reachable). |
| mpe-0 registration | **done 2026-12-05, uncommitted** | Codex confirmed the belt/stepper edits are its own (12-05). `polariServer.py`, additive only: imports, `PhysicsInterface` + `MaterialNote` in defClassList, `*physics_seed_pairs()` + `('MaterialNote', ...)` after `DFTModelDefinition`. The 5 existing templates are re-seeded inside `physics_seed_pairs` with `_converge` on their tag fields, so an instance whose DB already holds them gets the tags. Server module imports; all 47 seeded rows construct with the real classes. |
| mpe-1 | **built 2026-12-05, uncommitted** | (1) `engines/analytic_references.py`: 11 closed-form T0 cells (long solenoid, loop, skin depth, wire resistance, slab, lumped capacity, cantilever + Timoshenko shear, Lame cylinder, thermal strain, Darcy 1-D, RL step), each derived in its docstring, with named-region study paths (`PARAMS`). (2) `multiphysics_adapters.py`: 11 adapters over existing engines into `ENGINE_REGISTRY` (dipole, wire, 2-D magnetostatic, plate steady + transient, thermal RC, Darcy, ngspice deck, CNT F0, 1-DOF motion, Hertz); engines untouched, imported lazily; the 9 engines that take a `manager` or a derived parameter block, plus Codex's uncommitted stepper, stay catalog-only (reasons in the module). (3) `multiphysics_resolver.py`: cheapest live cell (tier, then cost, then name; X only on request), linearity and time mode must fit, a study's filled inputs pick among cells of one physics; refusals name the gap (planned slice / gap / not meaningful / capability + suggestion / catalog-only); dimension-neutral study keys and `study_problems`; analysis `msci-multiphysics-resolve` + solution. (4) `model_execution`: one additive branch, a FEMModelDefinition without `physics_ref` that names `domain.physics` + `domain.dimension` is resolved and run, result persisted on the row; `check_capability_requirements` now knows the always/ngspice/kwant/darcy roots (shared with the grid). Selftests: **multiphysics_resolver 53/53** (hand values; adapter = direct engine byte-for-byte; switching dimension refuses naming the slice; physics_ref rows run as before), multiphysics_coverage **181/181** (hand table updated), engine_models 41/41 (registry-coverage check widened to both seeds), scale_execution 23/0, standard_materials 89/89, wax_multiscale 14/14, elasticity OK, engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13, material_notes 25/25, material_model 13/13. Live grid on econ: **23 runnable** (was 4), 5 catalog-only, 0 need a capability, 27 planned, 13 gap, 37 not meaningful. Not done in mpe-1: `compare-dimensions` analysis (needs a second dimension for one physics: mpe-3). |
| mpe-2 | **committed 2026-12-05 (9a05bfff3, with mpe-0/1 and orl-0; Codex's belt/stepper server lines left out, stepper cell listed only once its engine is in the tree); auto-persist added after, uncommitted** | meshio 5.3.5 (MIT) installed on econ (`pip --user`) and added to `requirements.txt` (both Dockerfiles install from it). (1) `field_results.py`: `FieldResultSet` row (registered in `polariServer.py`, additive) + `write_field_result` / `read_field_result` (binary VTU via meshio + manifest JSON, format `polari-field-result/1`, reproducible sha256) + `validate_manifest` / `validate_mesh` = Codex's consumer refusal list as code, run on write AND read; `curl_az` (B from P1 A_z, cell data); `from_magnetostatic_2d`; frames for planar (x, y, 0) and axisymmetric (r, z, 0) + axis. (2) `field_fixtures.py`: five fixtures for Codex in `~/collab/field-fixtures-20261205/` — F1 FEM magnetic vector (iron slots, regions), F2 thermal gradient with a k +/-5 % tolerance band and no uncertainty band, F3 uniform Cartesian B, F4a axisymmetric azimuthal B + axial J, F4b axisymmetric radial Lame displacement; analysis `msci-field-fixtures`. (3) Codex told (`codex-inbox/2026-12-05-claude-mpe2-field-fixtures.txt`), incl. the SimSpace adapter answer (cell vs point data). Selftests: **field_results 67/67** (hand values for every fixture, 20 one-fault refusal cases, tamper refusal, byte-reproducible hash); resolver 53/53, coverage 181/181, engine_models 41/41, material_notes 25/25, scale_execution 23/0, standard_materials 89/89, material_model 13/13; server module imports. After the commit: (4) `persist_from_run` + `FIELD_EXPORTERS`: a run whose engine has an exporter and returns a field leaves `<study>-field-<step>` (VTU + manifest + row; earlier steps never overwritten; AP1 passed only when the study states physics + dimension; a failed export is reported, never a failed run), hooked into `model_execution` after the row persist; (5) the 2-D magnetostatic cell got its study schema (`MAGNETOSTATIC_2D_STUDY`: domain.box, materials.regions, sourceTerms.coil), so a (magnetostatics, 2d-planar) study resolves and runs. field_results **78/78** (study run = direct engine inductance, file reads back, step 1 does not overwrite step 0, no-field study gets no file); engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13. Not yet: plate / elasticity solvers exporting their meshes (plate returns only a sampled map). |
| mpe-3 (magnetostatics) | **built 2026-12-05, uncommitted** | `engines/fem_axisym_magnetostatic.py`: linear axisymmetric magnetostatics on the (r, z) section, scikit-fem P1 for **A_phi** (weak form of curl nu curl A = J with dV = 2 pi r dr dz; A = 0 on axis and box), L from energy pi a.K.a, B per cell (B_z = dA/dr + A/r at the centroid, exact for a uniform field), on-axis B_z = 2 A(r1)/r1. A psi = r A_phi formulation was tried first and measured 38 % low on the axis (P1 cannot follow psi ~ r^2 there) while its energy looked fine — rejected, reason kept in the module docstring. Registry key `fem.axisym-magnetostatic` (adapter), cell with study schema `AXISYM_MAGNETOSTATIC_STUDY` (domain.box r/z, materials.regions, sourceTerms.coil.sections; reduction.axis required by study_problems), field exporter `from_axisym_magnetostatic` (A_phi point, B cylindrical cell, the study's axis in the frame, revolved label). magnetostatics x 2d-axisymmetric is now **runnable** (was planned). Reference (AP2 for the cell): centre B of a finite solenoid within 1 % of mu0 N I / sqrt(l^2 + 4R^2); one loop within 2 % of mu0 I / 2R; L within 1 % of Lorenz/Nagaoka (Nagaoka checked against his table) using the energy-equivalent sheet radius R_eq^2 = R^2 + 2Rt/3 — measured: the mean-radius offset scales with winding thickness t/R (0.958/0.984/0.995 at 0.1/0.025/0.005), i.e. physics, not solver. Selftests: **axisym_magnetostatic 32/32** (references, monotone mesh convergence, linearity, polarity, iron core raises L, refusals, tight-box warning, study run end to end with its field result), coverage **184/184** (hand table: axisym runnable), field_results 78/78, resolver 53/53, engine_models 41/41, scale_execution 23/0, engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13, standard_materials 89/89, material_model 13/13, material_notes 25/25; server imports. Remaining in mpe-3: axisymmetric conduction, electric current, elasticity (thick-cylinder reference). |
| mpe-3 (elasticity) | **built 2026-12-05, uncommitted** | `engines/fem_axisym_elasticity.py`: linear isotropic small-strain elasticity of a tube / solid cylinder on its (r, z) section, scikit-fem **P2** (u_r, u_z), hoop strain u_r / r, virtual work with dV = 2 pi r dr dz; loads: bore and outside pressure; ends open / closed (cap thrust as axial traction) / plane-strain, frictionless rollers. Registry `fem.axisym-elasticity`, cell + `AXISYM_ELASTICITY_STUDY` (domain.tube, materials.wall E/nu, sourceTerms.pressure — not the BC section, which validation reads as a typed list), exporter `from_axisym_elasticity` (u cylindrical point vector, five cell stress scalars). linear-elasticity x 2d-axisymmetric now **runnable**. Reference (AP2): Lame for all three end conditions — u_r at bore and outside within 0.05 % (hand values 1.96667 / 1.86667 / 1.90667 um), u_z at the end within 0.1 %, bore-cell hoop stress within 0.5 %, solid cylinder under outside pressure within 0.05 %; refine 1 already within 0.5 %. One expectation of mine was wrong and was corrected, not the solver: peak von Mises is a CELL MEAN, so it sits at the bore cell centroid (43.1 MPa), not at r = a (46.7 MPa). Selftests: **axisym_elasticity 31/31**, coverage **188/188** (hand table asserts both axisymmetric cells runnable), axisym_magnetostatic 32/32, field_results 78/78, resolver 53/53, engine_models 41/41, scale_execution 23/0, fem_elasticity 41/0, elasticity_model OK, engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13, standard_materials 89/89, material_model 13/13; server imports. Remaining in mpe-3: axisymmetric conduction and electric current. |
| mpe-3 (heat, current, 1-D) — **mpe-3 complete** | **built 2026-12-05, uncommitted** (mpe-3 magnetostatics + elasticity committed in dea7ef4b6) | `engines/fem_scalar_field.py`: one P2 core for steady scalar diffusion (heat -div(k grad T) = q; DC current -div(sigma grad V) = 0) on a rectangular section, axisymmetric (weight r, totals x 2 pi) or planar (x depth); edges inner/outer/bottom/top with temperature / convection / flux / potential / current density, partial edges via `span` (mesh lines at span ends and region edges); flows through fixed edges from the consistent residual, so balances close to round-off. Wrappers = four cells: `fem.axisym-heat`, `fem.axisym-current`, `fem.planar-current`, and `fem.heat-1d` (layered slab / cylinder / sphere on a line mesh). Edge conditions live in `domain.edges` and the 1-D geometry in `domain.geometry_1d` (the boundaryConditions section and domain.shape are read by the existing FEM validator). Exporter `from_scalar_field` (T_K or V_V point, flux cell vector, Joule heat cell for current — the coupling quantity for mpe-6). References (AP2): tube-wall heat flow 2266.18 W (1e-6), log profile (1e-3 K, P2 cannot represent ln r exactly — tolerance stated), heated rod centre 312.5 K, film 800 / 812.5 K, bore flux 31.416 W; tube-wall R 2.2064 micro-ohm, rod 1.27324 milli-ohm, bar 5 milli-ohm, series halves 3.75 milli-ohm, J = 1e7 A/m2, Joule = V I; 1-D composite slab 1.392857 K/W, pipe 3.90318, sphere shell 0.795775, heated sphere 335 / 333.333 K. Selftests: **scalar_field 39/39**, coverage **204/204** (hand table asserts all five new cells runnable), axisym_elasticity 31/31, axisym_magnetostatic 32/32, field_results 78/78, resolver 53/53, engine_models 41/41, scale_execution 23/0, fem_elasticity 41/0, engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13, standard_materials 89/89, material_model 13/13; server imports. Next: mpe-6 (coupledModels stage; current -> Joule -> temperature -> resistivity). |
| mpe-6 | **built 2026-12-05, uncommitted** | (1) `model_execution.prepare_model` split out of `_execute_model_body` (find, resolve, validate, capability gate, inputs; behaviour identical — refusals unchanged, every execution selftest passes); success returns `row` + `runner` + `inputs`. (2) `coupled_models.py`: `run_coupled(spec)` — studies prepared once, rows never mutated mid-iteration; transfers result -> engine input with a FIXED transform list (identity, scale, sigma_of_T, rho_of_T; no expression eval) and optional `$value` templates; Picard sweeps with optional relaxation; converged sweep persisted on each row with `__coupled` {stage, converged, iterations} plus field results; unconverged = refusal with the history and the successive-change ratio (>= 1 named as runaway / no fixed point). (3) `simulations/coupled_models_stage.py`: the `coupledModels` stage kind (run_stage_search report contract; gate reads `__coupled` on the rows), wired additively into `simulation_api` dispatch and `engine_model_stage.stage_verdict`. (4) heat/current results gained `TMeanK` / `VMeanV` (volume-weighted). W7 test (closed form derived in the selftest: dT = P0 Rth / (1 - alpha P0 Rth), Rth = 1/(2 pi R L h) + 1/(8 pi k L)): copper wire R 0.5 mm, L 0.1 m, h 50: 10 A -> 14.368352 K, equal to the closed form (7 sweeps); 30 A -> 235.865 K; relaxation 0.5 same point; 50 A (gain 1.336 > 1) refused 'no steady state' with change ratio 1.336 = the hand gain. Selftests: **coupled_models 25/25**, scalar_field 39/39, axisym_elasticity 31/31, axisym_magnetostatic 32/32, field_results 78/78, resolver 53/53, coverage 204/204, engine_models 41/41, scale_execution 23/0, fem_elasticity 41/0, engine_model_op 8/8, engine_model_stage 15/15, sub_model_stage 13/13, msim_profile 15/15, multi_scale_page 48/48, wind_coupling 30/30, wax_multiscale 14/14, standard_materials 89/89, material_model 13/13, material_notes 25/25; server + simulation_api import. Not done: frontend stage-kind picker (if it lists kinds), electro-thermal coverage row pointing at coupledModels. |
| mpe-8 (first table) | **built 2026-12-05, uncommitted** | `engines/lookup_tables.solenoid_inductance_table`: the axisymmetric magnetostatic cell solved at each plunger offset (regions marked `moves`), L(x), dL/dx by central differences, F = 1/2 I^2 dL/dx (virtual work, linear material only — stated in `validity`), emitted as `force_table` {q mm, value N/A^2, per current_squared}. `mech/custom/motion_engine.integrate` gained `model.force_table` (additive: F(q, t) = interpolated value x I(t)^2 added to the drive at every force evaluation; refuses without limits, limits outside the table, or a non-force drive — no extrapolation of a field solve). Selftest **lookup_tables 20/20**: dL/dx vs long-solenoid reference with finite-coil factor (mu_r 1.1 within 1 %, mu_r 2 within 2.5 %), I^2 scaling, motion with constant / current-squared / spring tables vs closed forms, and FEM table -> plunger: kinetic energy = table work within 0.5 %, integral F dx = 1/2 I^2 dL within 3 %. mech_motion 41/41, mech_stop 51/51 unchanged. Not done: an AnalysisDefinition/cell row for the table (resolver would compete with the axisym cell — needs a `lookup` dimension or an analysis row, D-mpe to rule), saturation (nonlinear) tables, the mpe-9 actuator wiring. |
| mpe-9 (engine side) | **built 2026-12-05, uncommitted; Codex leads the actuator and renders** | `engines/solenoid_actuator.py`: `simulate_actuator` (state = flux linkage, x, v, coil T; voltage/current drive with duty; copper R(T); spring/preload/load; hard inelastic stops reporting impact speed/energy = W9 input; PCHIP L(x) with force = its derivative so the energy balance closes ~1e-12, reported per run; peak B scaled from the table with a 1.2 T knee warning), `coil_from_winding` (IEC 60028 copper, wire-diameter corners), `corner_sweep`, `lamination_eddy_loss` (classical; refuses without a cited resistivity). `solenoid_actuator_case.py`: spec -> L(x) table with a static-sweep FieldResultSet per plunger position -> transient per core material -> corner band, eddy line (refused, not zeroed), thermal settling estimate + insulation-class check (IEC 60085), summary.json + series JSON (MechMotionSimState names + electrical) + rows; analysis `msci-solenoid-actuator`; adapters `table.solenoid-inductance`, `lumped.solenoid-actuator`; cells magnetostatics x lumped and electromechanical x lumped now runnable. `field_results.save_row` factored out of persist_from_run (same behaviour). Selftests **solenoid_actuator 26/26**, **solenoid_actuator_case 25/25**, coverage 210/210, engine_models 41/41, rest unchanged. Demo (~/collab/actuator-demo-20261205): pull-in 124 ms (band 117-133 ms over the wire tolerance), electrical vs mild steel differs ~1 % (air path dominates: no frame), a 50 % duty demo headed for ~870 K and is now flagged 'would fail'. Handoff: ~/collab/codex-inbox/2026-12-05-claude-mpe9-actuator-engines.txt (also flags my additive force_table edit to Codex's motion_engine.py for accept/revert). Not done: saturation, solid-core eddy delay, derived coil Rth/Cth, frame/pole regions in the case spec, Monte Carlo (mpe-11), ngspice coil card (mpe-14). |
| mpe-9 (frame comparison) | **built 2026-12-05, uncommitted; Codex's provisional fixture** | Codex asked (codex-outbox 2026-12-05-codex-mpe9-consumer-and-geometry) for open vs framed (return sleeve, cap, pole 0.5 mm from full stroke, lower washer), both cores, with mesh and domain convergence. **The convergence check overturned the first demo**: (a) the uniform mesh on the 1 m box understated L at full stroke by ~30 % at refine 12 -> opt-in graded mesh (`fem_engine._mesh_aligned_to_features(focus=)`, `solve_axisym_magnetostatic(mesh_focus={cell_m})`, `lookup_tables(cell_m=)`; one window over the whole sweep; default unchanged); (b) r_max 0.1 m squeezed the open core (-6 % force at rest) -> demo box r_max 0.4 (0.3 -> 0.4 changes 0.1 %); (c) rest on the table edge gave a one-sided slope that decided whether the plunger moved -> `stroke_m` + guard positions behind rest (none past full stroke: pole contact). Converged, the open demo breaks away with 2 % margin (0.510 N vs 0.5 N preload, pull-in 162 ms, the thin-wire corner never moves); the 124 ms of the first demo is superseded. Added: `geometry_report` (refuses overlaps, plunger contact with iron = singular zero gap, out-of-box, missing part_ref; reports gaps per position), frame regions (`material` core or {mu_r, source}), `region_id` + region map in the axisym field files (0 air, 1 coil, 2 plunger, 3.. frame), solver `regionMeanBT` + `owner_cell` (volume-mean |B| per region; peak cell |B| is a corner singularity, +25 % per halving), `saturation_check` (region mean x instantaneous current vs 1.2 T screening knee -> PROVISIONAL; knee current per position), `corner_sweep` lists corners without pull-in (were silently dropped), `solenoid_frame_compare.py` + analysis `msci-solenoid-frame-compare`. Results (~/collab/actuator-frame-compare-20261205): framed L 20.4 / 224 mH vs open 7.7 / 30.3 mH; framed breakaway margin 38 %, pull-in 83 ms (band 80-87); framed pole mean |B| 3.2 T at the 0.5 mm gap -> PROVISIONAL, impact 250 mJ is an upper bound; plunger leaves the lower washer after 10 mm (asked Codex). Mesh 0.5 -> 0.25 mm: L <= 0.9 %, F/I^2 <= 1.2 %, region-mean B <= 1 %; domain: open force 0.02 % at rest. Selftests **solenoid_frame_compare 29/29** (clearance hand values, thick-solenoid centre B 14.773 mT within 1 % on the graded mesh, iron never lowers L, knee currents, missing corner, refusals), solenoid_actuator_case 25/25 (core-swap check now on L, not pull-in: pull-in moves 7 % at a 2 % margin), solenoid_actuator 26/26. Handoff: ~/collab/codex-inbox/2026-12-05-claude-mpe9-frame-comparison.txt. Next: saturating (nonlinear) table — the framed actuator's holding force and impact need it. |
| mpe-9 (saturation + derived loads) | **built 2026-12-05, uncommitted** | Dustin: "go on to the saturating model", "start at bh curve", and derive the mechanical/thermal tensors caused by the EM solve without plugging them back in. **B-H** (`engines/bh_curves.py`): M400-50A (44 pyleecan points, Apache-2.0, sha256 recorded, origin of the data not stated -> labelled), low-carbon steel as a labelled Frohlich model (J_s 2.145 T, Kittel; mu_ri given); PCHIP H(B), continued past the data on B = J_s + mu0 H. **Nonlinear solver** (`fem_axisym_magnetostatic_nl.py`): Newton on the energy functional with line search; infinite solenoid with iron bore within 0.5 % (refine 32), 1 mA run equals the linear solver. **Table** (`lookup_tables.saturating_flux_table`): lambda(x, I) on positions x 13 currents (0.05..1.25 x V/R + I_ss), continuation in I, and the Maxwell-shell force on the moving body at every (x, I) (`force_N`). **Transient** (`solenoid_actuator._SaturatingMagnetics`): one co-energy W'(x, I); cubic Hermite in x with the SOLVED forces as x-slopes (F interpolated in I^2 so lambda(x, 0) = 0 between nodes); flux = dW'/dI, force = dW'/dx; energy closes to 1e-11; currents above the table refused; a lambda not increasing in I between nodes refused. **Found on the way**: secant (PCHIP) slopes put the saturated force 29 % low at x = 39 mm (147 N vs 207 N fine virtual work vs 208 N Maxwell shell) -> the Hermite/solved-force scheme. **Derived one-way loads** (`em_derived_fields.py`, written per field position under <case>/<core>/derived/): J x B and Joule density (loads.vtu), vacuum Maxwell stress tensor (9 comp., non-magnetic cells only), body forces by weighted shell (with the winding-crossing correction) and edge tractions (tractions.json, polari-em-tractions/1); stress inside iron, magnetostriction, iron eddy/hysteresis heat labelled not assessed; nothing fed back. **Results** (~/collab/actuator-saturation-20261205, 437 MB; analysis `msci-solenoid-saturation-compare`): saturation moves pull-in by only +1..8 % (open 172 / 188 ms vs 162 / 173 linear; framed 84 / 87 ms vs 83 / 85, band 81-91) because the stroke is spent at low B; framed L at full stroke 140 / 143 mH (linear 224); pole mean |B| 1.93 / 1.99 T (linear said 3.2 T -> the PROVISIONAL is resolved by the nonlinear model); impact 251 / 245 mJ (unchanged: set by the travel, not the end); holding force at the 0.5 mm stop 373 / 398 N; coil force at full stroke 7.3 / 8.0 N; Joule 81.6 W at I_ss continuous. Third law residual <= 1.5 % of the plunger force; Maxwell vs table force exact at nodes. Mesh 0.5 -> 0.25 mm: lambda <= 0.35 %, region-mean B <= 0.46 %. Selftests **saturating_magnetics 45/45**, **em_derived_fields 15/15**. Next: two-node thermal from the winding (81 W is high for this coil), lumped eddy from time-harmonic solves, validation W2/W14. |
| mpe-9 (two-node thermal) | **built 2026-12-05, uncommitted** | Dustin: "move onto that" (the winding thermal model after the 81.6 W finding). `engines/winding_thermal.py`: winding mean node + case node (frame parts; none for the open core), every R and C derived: winding k_eff by Maxwell / Hashin-Shtrikman lower bound for coated wires in air (fill 0.375 -> 0.057 W/m K), radial solution with heat out of the outer face (R_mean 6.1, R_hot 9.9 K/W), air gap ln(r2/r1)/(2 pi k h) + gap radiation (gap Ra checked: 37, conduction), Churchill-Chu / Lloyd-Moran natural convection at the film temperature + radiation, air by Sutherland (White), solids Incropera A.1. Hot spot from the winding's own profile (T_s + (T_w - T_s) R_hot/R_mean), NOT from instantaneous pulse power (that gave 607 K: the winding's internal diffusion time smooths pulses). Transient: `simulate_actuator(thermal={'network'})` adds case_T_K + hot_spot_T_K (state 7, energy bookkeeping unchanged). Long run (`long_run`, case `_thermal_long_run`): cycle-averaged heat P(T) from isothermal full drive periods at T_amb + 0/100/200/300 K (the 1/R scaling was 2.4 % off), checked by one more period at the steady T (<= 0.15 %), ripple per pulse, case emissivity bracket 0.1..0.9, curve file thermal-long-run.json. Demo inputs a datasheet must replace are marked ASSUMED (wire od, enamel k, emissivities). **Results** (24 V, 10 % duty, ~/collab/actuator-saturation-20261205): open winding mean 374 K, hot spot 398 K (class F margin 30 K), within 1 K after ~40 min; framed mean 390 K, hot spot 413 K (margin 15 K; 410..419 K over emissivity 0.9..0.1), case only 313 K, within 1 K after ~2 h. The framed coil runs HOTTER than the open one: the 2 mm air gap (9.6 K/W) is the largest resistance, larger than the winding (6.1) and the case surface (2.9) -> filling the gap (bobbin / potting) is the lever. Ripple 0.3 K per pulse. Also fixed: Radau trial states probing ~1 % past a saturating table aborted runs -> clamp for trial states only, accepted states still refused strictly. Selftests **winding_thermal 21/21**, solenoid_actuator_case 26/26 (two-node checks), saturating_magnetics 45/45. Next: lumped eddy from time-harmonic solves; validation W2/W14. |
| mpe-9 (eddy + hot pull-in) | **built 2026-12-06, uncommitted** | Dustin: "go ahead" (lumped eddy from time-harmonic solves). `engines/fem_axisym_eddy.py`: time-harmonic A_phi, (K + j w M_sigma) A = f, lambda complex, Z = j w lambda / I, loss 1/2 sigma w^2 |A|^2, Poynting check; matches the Bessel cylinder-in-solenoid solution (0.5 %) and its low-frequency limit. `engines/eddy_lumped.py`: passive Foster admittance Y_e = sum g_k / (1 + j w tau_k), tau_k fixed (3/decade, half a decade past the band), g_k >= 0 by NNLS with relative weighting; fit <= 2.7 % (R_eddy and L drop) on the demo, 9 freqs 1..100 Hz, 0.25 mm mesh. Transient: I = i_m + sum i_k, branch-flux states psi_k (the branch-current form stalled when g_k(x) -> 0 at a stop), eddy heat to the case node; Radau segment that lands a float-spacing hair short of its end is rerun with BDF (warned). Nominal mu_r and a low bracket (x 0.125) for saturated iron. **Results** (~/collab/actuator-saturation-20261205): eddy delays pull-in by <= 5 ms (framed low-carbon 86.7 -> 91.8 ms, low-mu 94.0); per 10 s run eddy loss open 17-61 mJ, framed 0.29-1.73 J; R_eddy at full stroke 100 Hz: open 0.45/1.5 ohm, framed 22/29 ohm. Eddy heat into the case is milliwatts (negligible thermally). **Finding: the actuator fails hot.** Pull-in per isothermal period vs winding temperature (bisected to 1 K): the hottest winding that still pulls in is open 295/294 K, framed 336/330 K (elec./low-carbon steel), against steady winding means 374 K (open) and 390 K (framed) at 24 V 10 % duty: neither design pulls in once warm (the wire-tolerance corners only cover ambient). Now warned per core (`thermalSettling.hotPullIn`). Selftests eddy_currents 15/15, solenoid_actuator 26/26, saturating_magnetics 45/45, solenoid_actuator_case 32/32. Next: design response is Codex's (drive voltage / turns / preload / gap fill); validation W2/W14. |
| W1/W2/W14 (cross-solver validation) | **W1 + W2 + W14 built 2026-12-06, uncommitted** | Dustin: "go ahead and start" (validation), approved installing Gmsh, GetDP and the dolfinx image, capped. `engines/cross_solver_axisym.py`: one Gmsh mesh with named groups (air 1, coil 2, iron 3.., axis 10, box 11; gmsh 4.15.2 pip --user, GPL) solved by our scikit-fem solvers (new optional `mesh=` on fem_axisym_magnetostatic and _nl, additive), FEniCSx dolfinx 0.11 P1/P2 in `dolfinx/dolfinx:stable` (LGPL; docker --cpus 2 --memory 3g --network none, BLAS/OMP threads 1) and GetDP (BF_PerpendicularEdge, VolAxiSqu; integration convention measured on the coil volume). Cases: air solenoid (exact thick-solenoid on-axis B), linear iron plunger, Frohlich plunger at 150 A (mean |B| 1.94 T, lambda/A -17 %) and at 1e-6 x. **Results** (~/collab/cross-solver-20261206/cross-solver-report.json, analysis `msci-cross-solver-axisym`): dolfinx P1 with the same quadrature rule = scikit-fem P1 to 4e-14 on air, linear iron AND the saturated Newton solve (identical discretisation, independent code: assembly + Newton verified); with dolfinx's higher rule the difference is O(h^2) quadrature of the u/r terms (7e-6 at 2 mm, 6e-8 at 1 mm). dolfinx P2 vs exact: centre 1.1e-4, coil ends 2e-4. Our P1 at 1 mm: centre 2.8e-4, coil ends 4.5e-3, low-field fringe point 5.6 % (P1 point values in weak-field regions are coarse: use lambda and region means, which converge). Low current = linear to 8e-9 on every engine (W2). Two harness bugs found and fixed: Gmsh pads OCC bounding boxes (~1e-7) so boundary curves went undetected; refining only the parts' window hid the far-field error from the h -> h/2 estimate (0.1 %). Selftest **cross_solver 7/7 + 1 skipped (GetDP)**. GetDP binary download blocked by the auto-mode classifier; Dustin installed GetDP 4.0.0 in `~/opt/getdp`. **W14 result:** integration convention measured as the full turn (scale 1); one fix, B_z = -CompY[{d a}] (GetDP's out-of-plane curl sign, magnitude was already right); GetDP vs exact on axis: centre 2.5e-4, coil ends 4.0e-3 (same order as our P1); lambda flux = energy to 1e-6; GetDP vs dolfinx P2 within the mesh-change tolerance on every quantity, air (lambda 6e-4) and linear iron plunger (lambda 1.2e-3, mean B 2.8e-3); saturated case linear-only (GetDP skipped there; skfem = dolfinx covers it). Selftest **cross_solver 12/12**. |
| mpe-9 (study export, browser-ready) | **part 1 built 2026-12-06, uncommitted; part 2 (rows) proposed** | Codex handoff 2026-12-06 (Dustin: hand backend to Claude); Dustin: the end result runs in Polari in the browser, Blender only the first renderer, three.js-compatible objects stored in Polari, cross-comparisons at every translation; reuse the SimSpace multi-level / multi-scale structures. `materialsScience/solenoid_study_export.py`: per case x core `study.json` (polari-solenoid-study/1: parts with stable ids/partRefs/roles/regionIds/materials/rects in m, winding, frame + the one mm->m conversion, transient-playback vs static-field modes with exact field currents, eddy flag, failsHot + thermal assumptions + lower-washer note, corrected labels, every file re-hashed vs summary) and `study.glb` (glTF 2.0: lathe solids per part, partRef extras, y-up root rotation, recorded q(t) as a LINEAR translation animation at the series times). Checks: rebuilt spec geometry = every solved VTU region extent (worst 5.6e-17 m; mismatching spec refused), glb boxes 1.3e-8 m, animation 4.6e-7, three.js r169 GLTFLoader + AnimationMixer in node reproduces the series positions, compare_glb for Blender parity. Producer fixes: no 'None' label, B-H label no longer says no eddy loss, summary eddy label conditional, series fieldMeanings/electricalDrive/eddyNetworkInTransient/thermalModel, field sample plunger_offset_m/coil_current_A, coil/plunger part_refs, run_case writes spec.json. Selftest **solenoid_study_export 10/10**, solenoid_actuator_case 32/32. Contract part 1+2: ~/collab/codex-inbox/2026-12-06-claude-solenoid-study-contract.txt. Next (part 2, after Codex answers): SimulationRun 'precomputed' import with MechMotionSimState + new SolenoidActuatorSimState, MultiScaleSimulationDefinition solenoid-actuator-study with scene/graph panels and fanOut over the 4 runs, SimSpace rows, glb as content-addressed Mesh3DDefinition (gltf). |
| mpe-9 (reusable generated geometry, two designs) | **built + run 2026-12-06, uncommitted** | Dustin: geometry is reusable, generated by Polari code, proven on >= 2 designs (two solenoid sizes/applications), subdivided into real sub-parts (stator core, spool with wire guidance, the accurately coiled wire). `materialsScience/solenoid_geometry.py`: generate(params) -> part tree (assembly > stator {pole, housing, top-plate, bottom-plate}, plunger, spool {spool-tube with pitch-groove feature, spool-flange-lower with lead slot, spool-flange-upper}, winding) with stable refs gen:solenoid/<design>/<part>, materials, features; winding_layout (layered / orthocyclic, turn radii, build, fill, R from the actual turns), helix_centreline (every turn), interference + stroke-clearance checks; the run_case spec (winding_model pack | window) and case_spec(); display_meshes for glTF (slotted flange as a partial sweep, wire as a LINE_STRIP). Designs: A demo-24v-40mm (reproduces the solved fixture to 5.6e-17 m with winding_model window) and B latch-12v-6mm (Ø6 plunger, 6 mm stroke, 1400 turns 0.2 mm, 19 layers, 28.4 ohm, housing r 11 mm). **Findings on the demo:** 800 turns occupy 4.28 mm of the 8 mm window (8 layers x 108), so the smeared envelope spread the current over ~2x the real area; R from the turn radii 6.17 ohm vs 7.06 ohm from the envelope mean radius (-13 %); the demo plunger mass 0.05 kg contradicts its geometry (0.198 kg steel). three.js r169 loads both generated glbs (9 solid sub-parts + the wire line, 19,208 / 33,619 points). Shared-file plan: register as a `mech-parametric-assembly` GENERATORS entry ('solenoid-actuator', writes MechAssembly + MechPartInstance + prismatic MechJoint), announced, not added. Selftest **solenoid_geometry 13/13**. Runs: ~/collab/solenoid-generated-20261206 (both designs, pack winding, saturating, two-node thermal, hot pull-in, no eddy). **Results (elec / low-C steel):** A (pack winding) pulls in cold 79/81 ms, FAILS HOT, steady winding 412.5 K (smeared demo 390 K); B rev 1 never pulls in (force at rest 0.125/0.117 N < 0.15 N preload); B rev 2 (preload 0.05 N, 20 N/m) WORKS: cold 27/28 ms, at its steady 329 K still 32/34 ms, pulls in up to ~431/421 K. All exported (study.json + study.glb), import-verified, three.js-loaded. **Catalogue + FreeCAD (Dustin 2026-12-06 "go ahead"):** part-source kind `solenoid:<design>/<part>` (part_source._from_solenoid over new families/revolved_parts: the generated (r,z) rects as MathShape cylinder/box CSG rows, exact closed-form volume incl. the lead slot; features bottom/top/axis(/outer); winding mass = copper from wire length, steel/nylon mass undetermined until those are core material rows); GENERATORS 'solenoid-actuator' (custom/solenoid_assembly: 9 instances at study z0, 7 fixed joints each checked against the rects, plunger slider in the bottom-plate bore with limits travel 0..stroke; parametric_assembly.fasten gained optional limits, additive); native CAD custom/solenoid_cad.export_native -> freecad/solenoid_native.py (freecadcmd): FCStd + STEP from the SAME rows via corner_cube.native_shape, wire as exact per-turn helices. Checks: volumes = closed form <=1.3e-14, boxes exact, wire points on helices <=8.9e-6 mm, helix length exact 3e-8, FCStd/STEP round trip exact, FreeCAD vs study.glb axial 1.3e-8 m. Found: one OCC helix edge over 75 fine turns is 46 % short (per-turn edges fix it). Files ~/collab/solenoid-generated-20261206/cad/. Selftest **mech_solenoid 18/18**; part_source 44/44, furniture 56/56 (generator list check extended), cubby 30/30. |
| mpe-17 (solenoid viability space, epoxy-laminated cores, printed spools) | **planned 2026-12-06, V0 (printed spool) built** | Dustin 2026-12-06: printed PLA / PLA+ spools (standard 0.4 nozzle, printed wire grooves, optional epoxy); core laminations EACH epoxy-coated (definitely), epoxy between core and spool where needed, concentric spool shells optionally epoxy-coated (explore: structure vs obstruction); several concentric spools with their own wire sizes; shapes: C/D-frame laminated stacks AND round partly laminated; automate the MAXIMUM VIABLE size per material set by accounting for every failure case and mapping the "space of configuration parameters where success is likely". See §2.15. |
| mpe-9 (part 2: rows, multi-scale study) | **built 2026-12-06, uncommitted** | Dustin: Codex at its usage limit, do not wait, leave notices (~/collab/codex-inbox/2026-12-06-claude-solenoid-part2-built-NOTICE.txt). `solenoid_actuator_state.py` SolenoidActuatorSimState; `solenoid_study_rows.py` import_study: precomputed SimulationRun (solenoid-actuator-transient) + per-step MechMotionSimState and SolenoidActuatorSimState on the same run + FieldResultSet per static sample, refuses on any changed hash, idempotent; seeds: SimulationDefinition, 4 GraphDefinitions, MultiScaleSimulationDefinition solenoid-actuator-study (graph panels; scene panels wait for a frontend GLTFLoader), AnalysisDefinition msci-solenoid-study-import. polariServer.py: 3 additive lines. Selftest **solenoid_study_rows 8/8** (build_series = recorded series exactly), multi_scale_page 48/48, msim_profile 15/15, coverage 210/210. Export now carries the generated sub-part tree for generated designs. Newton (fem_axisym_magnetostatic_nl): reported stagnation stop (energy flat < 1e-13 for 3 its, update < 1e-6) after the generated 24 V design stalled at 2e-8. **Finding:** generated latch rev 1 never pulls in (force at rest 0.125 / 0.117 N < 0.15 N preload); study engineering.pullsInCold; rev 2 (preload 0.05 N, 20 N/m) running. Not done: mech-parametric-assembly registration (MechPartInstance needs catalogue variants with part sources; generated revolved / wound parts need a part-source kind first). |
| mpe-0 page | waiting | The grid page needs an Angular component (frontend 3-D views are Codex's; a 2-D grid component is small). The analysis already returns everything the page shows. |

Finding from the live grid (2026-12-04): closed-form references existed only inside selftests, so `analytic` showed as a
gap for most physics. Done in mpe-1 (11 T0 cells). Done in mpe-2 (FieldResultSet + VTU + five fixtures). Auto-persist done; mpe-3 magnetostatics done. Axisymmetric elasticity done too. Next: the rest of mpe-3
(axisymmetric conduction, electric current).

---

## 0. What this plan answers

1. **What can Polari simulate, at what dimension, on which solver, right now?** One page shows it: a grid of physics ×
   dimension, each cell saying available / needs the worker / planned / gap, with the evidence.
2. **How do I switch one problem from 2-D to 3-D (or to a lumped model) without redefining it?** One study definition
   whose materials, boundaries and sources are named by region, not by mesh, so the same definition runs at any
   dimension that has a solver.
3. **How do physics feed each other?** Coil current → magnetic field → force → motion; current → Joule heat →
   temperature → resistivity; heat → expansion → stress. Named quantities flow between solves.
4. **How does every result get drawn?** One field-result format that Codex renders, whatever solver or dimension
   produced it.
5. **How do we know a reduced (2-D or lumped) answer is good enough for a 3-D part?** Every reduction states its
   assumption and is checked against a higher dimension, an analytic result, or another solver.

**What it is not:** a new solver. The core engine is a *map + resolver + format* over the solvers we have and the ones we
add. Solvers stay replaceable; nothing existing is retired (D-mpe-1).

---

## 1. What already exists (the backbone — keep all of it)

| piece | where | role in the multiphysics engine |
|---|---|---|
| `EngineModelTemplate` | `materialsScience/engine_model_template.py`, seeds in `engine_model_seed.py` | The catalog of runnable studies with typed parameter slots by section. **Becomes one cell of the map** (one physics × dimension × tier). |
| `FEMModelDefinition` | `materialsScience/fem_model_definition.py` | One configured problem, COMSOL-style sections (domain → materials → BCs → sources → mesh → solver → results), values or live `objectRef` bindings. **Becomes the dimension-neutral study.** |
| `ENGINE_REGISTRY` + `model_execution` | `materialsScience/scale_execution.py`, `model_execution.py` | Capability gate → resolve bindings → run → persist on the row. **The resolver dispatches through it.** |
| `capability()` + `remote.py` ladder | every engine; `materialsScience/engines/remote.py` | Honest availability, worker routing by knob/topology. **The tier mechanism.** |
| `engineModel` stage, `MultiScaleSimulationDefinition`, `MultiScaleSimulationProfile.fidelity_ladder_json` | `simulations/` | One-shot solves chained with `derive`. **One-way coupling already works here.** |
| `SimulationRun`, `simulation_runner`, `simulation_series`, `SimulationCouplingDefinition` | `simulations/` | Time stepping and cross-space data flow (`wind_field_grid_sim_state` is already a 3-D field as state). **Transient coupling and motion.** |
| `material_view` + `MaterialPropertyValue` (condition/grade) | `materialsScience/` | Where every material property a physics needs is read, including temperature-dependent conditions. |

**Engines that exist but are not in the map yet** (each gets an adapter cell; the engine itself is untouched):

| engine | physics | dimension | file |
|---|---|---|---|
| `solve_steady_conduction`, `effective_conductivity` | heat conduction / homogenisation | 2-D planar (MeshTri) | `materialsScience/engines/fem_engine.py` |
| `solve_elasticity_2d` (+ orthotropic, holes, convergence) | linear elasticity | 2-D plane stress/strain | same |
| `solve_magnetostatic_2d`, `inductance_mesh_convergence` | magnetostatics, linear | 2-D planar | same |
| `solve_plate_conduction_2d`, `solve_plate_transient_2d` | heat in thin plates, steady + transient | 2-D plate | `fem_plate_thermal.py`, `fem_plate_transient.py` |
| `solve_head_field` | porous (Darcy) flow | 2-D planar | `darcy_engine.py` |
| sfepy homogenisation | effective properties | 2-D/3-D (worker) | msci-engines worker |
| `MagneticCircuitDefinition` | magnetostatics, reluctance network | lumped (0-D) | `modules/magnetics/magnet_circuit_basis.py` |
| `field_views` dipole / straight wire | magnetostatics in air, exact | 3-D analytic | `modules/magnetics/custom/field_views.py` |
| `inductance.solve_inductance`, `pulse_response` | magnetostatics + circuit | 2-D + lumped | `modules/motors/custom/inductance.py` |
| `stepper_dynamics` | electromechanical (L di/dt, J dω/dt) | lumped | `modules/motors/custom/stepper_dynamics.py` |
| `thermal_rc`, `thermal_cauer` | transient heat networks | lumped | `materialsScience/engines/` |
| ngspice runs | electric circuits | lumped | `electrodevice/custom/spice_run.py`, `pcb/custom/spice_runs.py` |
| `pcb/custom/electrothermal` | electro-thermal two-way loop | lumped | `modules/pcb/custom/electrothermal.py` |
| `motion_engine.integrate` | rigid motion, 1 DOF | 1-D | `modules/mech/custom/motion_engine.py` |
| `contact_forces` (Hertz, press/snap fit) | contact mechanics, closed form | analytic | `modules/mech/custom/contact_forces.py` |
| `motor_stress`, `motor_fatigue` | stress verdicts | uses 2-D FEM | `modules/motors/custom/` |
| `md`, `lattice_dynamics`, `meso`, `transport`, `dft`, `sintering` | finer scales | — | stay in the multi-scale ladder; they feed material properties, not fields |

Nothing today is 3-D FEM. Every FEM solve is a 2-D triangle mesh on a rectangle-based domain.

---

## 2. Design

### 2.1 Four things make up the core engine

1. **PhysicsInterface rows** — what each physics *is*, independent of dimension and solver.
2. **Implementation cells** — `EngineModelTemplate` rows tagged with (physics, dimension, tier, linearity, time mode).
   The coverage grid is just these rows grouped.
3. **The resolver** — given a study (physics + dimension + needs), picks the cheapest live cell, or refuses naming the
   missing cell and the knob that would fill it.
4. **FieldResult** — one result format (rows + VTK file) for every field-producing cell, with honesty labels.

### 2.2 PhysicsInterface (new row class, `materialsScience/physics_interface.py`)

One row per physics, written the way the textbook states it. Proposed fields:

- `name` (e.g. `magnetostatics`, `magnetoquasistatics` (eddy currents), `electric-current` (DC conduction),
  `electrostatics`, `heat-conduction`, `heat-transient`, `linear-elasticity`, `thermal-expansion`, `porous-flow`,
  `rigid-motion`, `circuit`, `homogenisation`)
- `primary_field_json` — symbol, name, unit, scalar/vector (e.g. A, magnetic vector potential, Wb/m, vector)
- `equation_text` — the governing equation, plain (∇×(ν∇×A) = J)
- `material_properties_json` — which MaterialPropertyValue keys it needs, with units (`mu_r` or B-H curve, `sigma_S_m`,
  `k_W_mK`, `rho_kg_m3`, `cp_J_kgK`, `E_Pa`, `nu`, `alpha_1_K`)
- `boundary_condition_kinds_json`, `source_kinds_json` — the allowed BC and source kinds, by name
- `outputs_json` — derived quantities with units (B_T, H_A_m, force_N, inductance_H, joule_heat_W_m3, T_K,
  sigma_vm_Pa, …)
- `provides_json` / `consumes_json` — the **coupling quantities** it can hand to or take from another physics (§2.6)
- `reductions_json` — which dimensions are meaningful and what each assumes (§2.3)
- `lumped_equivalent` — the 0-D model of the same physics (magnetostatics → magnetic circuit; heat → thermal RC;
  electric-current → circuit)

The existing `physics_ref` on FEMModelDefinition today names a template (`fem-steady-conduction`). The resolver accepts
either a template name (old rows keep working byte-for-byte) or a PhysicsInterface name (new rows).

### 2.3 The dimension ladder (one vocabulary for everything)

| dimension | what it assumes | results scale how | validity check stated on the run |
|---|---|---|---|
| `analytic` | closed form for an idealised shape | exact for that shape | shape matches the ideal (e.g. long solenoid L ≫ r) |
| `lumped` (0-D) | each part is one node (reluctance, thermal resistance, circuit element) | exact for the network | fringing/leakage stated as factors, not hidden |
| `1d` | variation along one axis only | per unit cross-section | cross-section uniform |
| `2d-planar` | infinitely long in depth, nothing varies along it | per metre of depth × actual depth | depth ≫ section size; end effects named |
| `2d-axisymmetric` | everything is a solid of revolution | integrated over 2πr | **the part really is round**: no slots, no flats, no off-axis features (checked from geometry) |
| `2d-plate` | thin sheet, uniform through thickness | per sheet | thickness ≪ width |
| `3d` | none | direct | mesh convergence only |

Every cell, every run and every rendered frame carries its dimension and its assumption as an honesty label.

### 2.4 Implementation cells: `EngineModelTemplate`, extended additively

New optional fields on the existing class (defaults keep every current row valid):
`physics_interface`, `dimension`, `tier`, `linearity` (`linear` / `nonlinear-material` / `nonlinear-geometric`),
`time_mode` (`static` / `transient` / `frequency`), `reference_check_json` (§2.8).

Tiers (from the July evaluation, extended):

| tier | what | where | always available? |
|---|---|---|---|
| `T0` | analytic and lumped (field_views, magnetic circuit, thermal RC, ngspice) | backend | yes (ngspice where installed) |
| `T1` | scikit-fem (BSD-3) | backend, pure Python | yes |
| `T2` | sfepy (BSD-3) | msci-engines worker | when the worker is up |
| `T3` | FEniCSx (LGPL-3) + Gmsh (GPL-2+) | new `fem` worker (D-mpe-6) | when deployed |
| `X` | GetDP (GPL-2+) or Elmer (GPL/LGPL) | external, cross-check only | optional |

**The coverage grid** = an analysis `multiphysics-coverage` that groups template rows by (physics, dimension) and asks
each cell's `capability()` live. A DisplayDefinition page shows the grid; clicking a cell lists its templates, tier,
reference check and last validation result. This is the "easy to follow" map.

### 2.5 The study: `FEMModelDefinition`, made dimension-neutral (additive keys only)

- `domain_json` gains `geometry_ref` (a part / CAD shape / primitive set), `dimension`, and `reduction`
  (`{"axis": [point, direction]}` for axisymmetric, `{"plane": …}` for planar, `{"thickness_m": …}` for plate).
- Regions and boundaries are **named** (`coil`, `core`, `plunger`, `air`, `outer-boundary`, `core-face`). Materials,
  BCs and sources refer to names, never to mesh entities. This is what lets one study run at any dimension.
- `mesh_json` gains `mesher` (`structured` today, `skfem`, `gmsh`) and a target size per region.
- **Switching dimension = changing `domain_json.dimension`.** The resolver finds a cell for the new dimension; the
  geometry reducer (§2.7) produces the section; materials/BCs/sources carry over by name. If no cell exists, the run
  refuses and names the gap (e.g. "magnetoquasistatics × 3d needs T3; worker not deployed").
- An analysis `compare-dimensions` runs one study at two dimensions and reports the difference in each output, so the
  reduction error is a number, not a guess.

### 2.6 Coupling: named quantities, three strengths

Each PhysicsInterface lists what it provides and consumes, with units (`joule_heat_W_m3`, `temperature_K`,
`magnetic_force_N`, `body_force_N_m3`, `displacement_m`, `current_density_A_m2`).

| strength | example | mechanism | new? |
|---|---|---|---|
| one-way | magnetic force → elasticity load | `engineModel` stages with `derive` | exists |
| two-way, iterated | current → Joule heat → temperature → resistivity(T) → current | new stage kind `coupledModels`: run A, pass, run B, pass back, repeat to a stated tolerance, report the iteration history | new, small |
| monolithic | eddy currents + heat solved together | a T3 cell whose template names several physics | needs T3 |
| over time | solenoid force(x, I) → plunger motion → back-EMF → current | `SimulationRun` + `SimulationCouplingDefinition`; field solves precomputed as lookup tables over position and current, so the time loop stays cheap | exists; lookup-table cell new |

Temperature-dependent material values come from `MaterialPropertyValue` conditions; a missing temperature dependence is
a refusal for the two-way case, not a silent constant.

### 2.7 Geometry and meshing (one source, any dimension)

1. Geometry source: a mech part / mathshapes CAD shape (STEP through the existing CAD worker) or a set of primitives.
2. Reducer: 3-D → 2-D section (planar cut or half-section through the axis), with the axisymmetry check of §2.3 run on
   the geometry. Region names are kept.
3. Mesher: `structured` (today's rectangles, kept), scikit-fem built-ins, or **Gmsh** on the worker for real CAD in 2-D
   and 3-D. One labelled mesh feeds every tier.
4. Lamination stacks are not meshed sheet by sheet: sfepy homogenisation turns the stack into one anisotropic material
   (conducts along sheets, not across), and the thin-sheet eddy formula gives per-sheet loss. Codex can still draw
   per-sheet eddy paths from that.

### 2.8 Validation: every cell has a reference check

`reference_check_json` names one of:
- `analytic` — a closed form (long solenoid B = μ₀NI/L, Timoshenko cantilever, 1-D slab conduction);
- `cross-tier` — same study on another tier (T1 vs T3, or vs X);
- `cross-dimension` — an axisymmetric part solved in 2-D-axisymmetric and in 3-D must agree within the mesh tolerance;
- `measured` — a value measured on a real part, **made by a named manufacturing route** (laser-cut mild-steel
  laminations, a wound coil of a stated wire grade). The simulation is run across that route's variation cases
  (§2.10: its tolerance and grade limits from `ManufacturingLimit` / `MaterialPropertyValue`), and the measurement
  must fall inside the predicted band. Dustin 2026-12-04: *"we can check for real values within tolerances from
  specific manufacturing methods, so provisional in that way makes sense."* This is the strongest check: it tests
  the reduction, the material values and the tolerances together.

These checks are evidence for the **accountability points** (§2.12). A single provisional/valid flag was too coarse to
show how close a model is to robust (Dustin 2026-12-04), so valid / provisional / invalid becomes a one-word summary of
the highest point reached. Mesh convergence stays mandatory as it already is.

### 2.9 FieldResult (the contract with Codex)

- A small row `FieldResultSet`: `name`, `model_ref` or `run_ref`, `step`, `time_s`, `dimension`, `reduction`,
  `fields_json` (name, unit, scalar/vector, location node/cell), `honesty_labels_json`, `solver_json` (tier, library,
  version, linearity), `file_ref`.
- The file: **VTK (`.vtu`) written with meshio** (MIT, pure Python, so it rides the backend). Units in field names
  (`B_T`, `J_A_m2`, `T_K`, `sigma_vm_Pa`, `u_m`). Region names as a cell field so Codex can map fields to parts.
- Axisymmetric results are stored as the 2-D section plus the axis; **revolving for display is Codex's job** and the
  label "revolved axisymmetric field" goes on the render. A true 3-D result carries no such label.
- Where the file lives (local artifact dir vs pol-file-store) is D-mpe-9.
- Codex refines this in `~/mech-suite/AI-Notes/designs/SIM_VISUALIZATION_CONTRACT.md`; this section is the producer side.

### 2.10 Embedded sim spaces: zoom into a detail, straighten it, and run its tolerance cases

Dustin, 2026-12-04 (his example, kept close to his words): take a model of a wire whose path is defined by an equation;
select a segment of that progression; assess the segment under varying conditions — one worst case where it *barely*
meets the tolerance requirements, one optimal; convert it into a 2-D analysis of its electric and magnetic behaviour,
*correcting the wire so it is not curving* and treating it as one flat piece, to see how current flows through it and
what field it produces; observe both cases so the **variance** is known. *"We want to account for the fact that those
are different but related sim-spaces, and we may never realize important physics unless we choose to embed simulated
analysis of lower level embedded sim spaces of details, like assessing the difference in what happens if the wire is
imperfect within our tolerances and what that means for us in real life."*

**What it is called elsewhere** (it does have several names): *submodelling* or *global–local analysis* in FEM (cut a
detail out of a bigger model, drive its boundary from the bigger model's answer); *multi-scale* when the detail is at a
genuinely smaller length scale (microstructure under a part); *corner-case* or *tolerance analysis* for worst/best
cases, and *uncertainty quantification* when the spread is sampled. In Polari: an **embedded sim space**. It is a
different simulation space from its parent, linked to it in both directions.

**Three pieces, one new and two reused:**

1. **Extraction (new row, `SubspaceExtraction`).** Links a parent study (or a part's geometry) to a child study:
   - `selector` — what to cut out: a parameter range along an equation-defined path (wire centreline, s from s0 to s1),
     a named region, or a box;
   - `transform` — how to simplify it: `none`, `straighten` (unroll a curved segment into a straight one of the same
     length and cross-section, in its own local frame), `section` (cut a 2-D cross-section), `flatten` (lay a thin
     curved sheet flat);
   - `inherits` — what the child takes from the parent: the current through it, the field or temperature on its
     boundary sampled from the parent's FieldResult (that is what makes it global–local and not a guess);
   - `drops` — **what the simplification throws away, stated**: straightening a coil segment loses bend-induced
     current crowding and the field from neighbouring turns. This becomes an honesty label on every child result, and,
     where a solver can do both, a check that runs curved vs straightened and reports the difference;
   - `returns` — what goes back up to the parent as values: resistance per metre, hot-spot temperature rise, local
     field contribution, peak current density. Detail feeds the bigger model; the bigger model does not re-solve the
     detail.

2. **Variation cases (new, small: `VariationCaseSet`).** Generates the conditions the child runs under, from rows that
   already hold limits:
   - dimensional tolerances (`ManufacturingLimit` rows in group `tolerance`, a part's toleranced dimensions — wire
     diameter, insulation thickness, ovality, a nick depth);
   - material spread (`MaterialPropertyValue` per grade/condition — resistivity of the actual copper grade, temperature);
   - operating range (current, temperature, frequency).
   It produces `nominal`, `optimal` (the corner that maximises margin), `worst` (the corner where the requirement is
   *barely* met or first fails — found by searching the corners, the existing `search`/`feasibility` stage intents) and,
   optionally, `sampled` (N random draws inside the tolerances, for a spread and not just the two ends). The output is
   per-quantity: nominal value, worst, optimal, spread, and the **margin at the worst case** against the requirement.

3. **Running it (reused).** The child is an ordinary dimension-neutral study (§2.5) at whatever dimension the transform
   produced, resolved through the grid (§2.4). The parent ↔ child link is a `MultiScaleSimulationDefinition` space with
   a coupling, so it uses the multi-scale machinery that already exists. The variance travels upward with the values:
   the parent sees "resistance 0.084–0.091 Ω/m" (illustrative numbers only), not one number pretending to be exact.

**The wire example, end to end** (mpe-12's first case):
1. Parent: the solenoid coil, helix by equation, lumped (R, L) or axisymmetric field.
2. Extract s ∈ [s0, s1], one turn; transform `straighten`; inherit the coil current and the parent field at the
   segment's surface.
3. Child 2-D cross-section: current density in the conductor (uniform at DC; skin and proximity effect at the PWM
   frequency) and the field around it.
4. Variation: wire diameter at minimum, nominal and maximum tolerance; a nick at the deepest allowed depth; copper
   resistivity at the grade's limit; temperature at the rated maximum.
5. Results: Joule heat per metre and hot-spot rise for each case, the worst-case margin against the insulation class,
   the curved-vs-straight difference where available. These return to the coil's thermal model as a band.
6. Codex renders the child fields for each case side by side, labelled "straightened segment" and with the case name.

**Rule (embedded spaces):** a child result never silently stands in for the parent. It returns named values with their spread and its
`drops` label, and the parent's grade can only be as good as its worst embedded case (the weakest-link rule
OPEN_ROUTES uses for scores).

### 2.11 Weaving the engines into one: where each engine makes another one better

Dustin, 2026-12-04, on D-mpe-6 (the FEniCSx worker): *"assess places where they can be sensibly meshed together with
other engines over polari to enhance each other so they can start being woven into acting like a singular multiphysics
engine."*

**What makes engines weavable** is a shared set of five hand-off forms. Every engine speaks some of them, and Polari
(stages, `coupledModels`, `SimulationRun`) carries them between engines:

| hand-off | what passes | example |
|---|---|---|
| **H1 named mesh** | one labelled mesh (regions + boundaries by name) | Gmsh mesh read by scikit-fem, sfepy and FEniCSx alike |
| **H2 field** | a FieldResult used as *input*: interpolated onto the next engine's mesh as a source, load or boundary value | Joule heat field from the current solve → heat source in the thermal solve |
| **H3 lumped extraction** | a field solve reduced to circuit-like numbers: R, L(x), C, reluctance, Rth / Foster stages | 3-D field → L(x) and R(T) for ngspice; FEM thermal → Cauer ladder for `pcb/electrothermal` |
| **H4 lookup table** | an output tabulated over a grid of inputs, for fast use in a time loop | force(x, I), L(x) for `motion_engine` |
| **H5 material property** | a value with condition/grade and basis, through `MaterialPropertyValue` | sfepy effective permeability of a lamination stack; DFT/MD-derived values |

**The weave points, assessed** (✓ = both sides exist today; ○ = one side exists, the other is in this plan; value is
for the solenoid / motors / boards work):

| # | engines woven | hand-off | what each gains | state | value |
|---|---|---|---|---|---|
| W1 | Gmsh → scikit-fem, sfepy, FEniCSx, GetDP | H1 | one geometry and mesh for every tier; real CAD instead of rectangles; cross-tier checks compare like with like | ○ | high |
| W2 | scikit-fem (T1) ↔ FEniCSx (T3) | same study, H2 | T1 gives instant previews and the selftest reference; T3 gives size, nonlinearity and coupling; each checks the other | ○ | high |
| W3 | sfepy homogenisation → scikit-fem / FEniCSx magnetics and heat | H5 | laminated cores, composites and printed lattices enter field solves as one anisotropic material instead of a mesh nobody can afford | ✓ sfepy / ○ link | high |
| W4 | FEniCSx or scikit-fem magnetics → `motion_engine` → `SimulationRun` | H4 | the 1-D motion engine gets real force and inductance curves instead of constants; the field engine never has to time-step motion | ○ | **highest** (solenoid) |
| W5 | field solves ↔ ngspice | H3 one way; ngspice current waveform → transient eddy solve the other way | circuits get field-derived L(x), R(T), parasitic C; the field solve gets the real drive waveform (PWM edges, back-EMF) | ✓ ngspice, ✓ `inductance.py` partly / ○ | high |
| W6 | FEM thermal ↔ `thermal_rc` / `thermal_cauer` / `pcb/electrothermal` | H3 (FEM → Foster/Cauer fit); lumped network → Robin boundary on FEM | the board's fast lumped loop gets networks derived from geometry, not guessed; FEM gets realistic surroundings | ✓ both sides / ○ fit | high |
| W7 | current solve → heat solve → resistivity(T) | H2 + H5, `coupledModels` | self-heating coils and traces settle to a real temperature | ○ | high |
| W8 | heat solve → elasticity (thermal expansion) → `motor_stress` / `motor_fatigue` | H2 | stress verdicts include thermal stress; fatigue counts thermal cycles | ✓ elasticity, ✓ verdicts / ○ link | medium |
| W9 | magnetics → elasticity (magnetic force as load) | H2 | does the plunger stop or frame deflect or crack under pull-in | ○ | medium |
| W10 | DFT / MD / lattice dynamics / meso / transport → field solves | H5 (existing multi-scale ladder) | properties with no datasheet (new composites, sol-gel, printed materials) can still drive a field solve, labelled derived | ✓ both sides | medium |
| W11 | cheap tier ↔ expensive tier inside `VariationCaseSet` (multi-fidelity) | same study at two tiers | the corner search runs on T0/T1; only the found worst and optimal corners are rerun on T3 — tolerance studies stay affordable | ○ | high |
| W12 | embedded child spaces (§2.10) ↔ parent | H2 down (boundary values), H5/H3 up (values with spread) | detail physics changes the big model without re-solving it | ○ | high |
| W13 | rigid/contact dynamics (MuJoCo/Chrono, future G1) ↔ FEM | contact forces → loads (H2); FEM stiffness → compliant contact (H5) | assembly steps get stresses; contact gets real stiffness | gap | later |
| W14 | GetDP / Elmer ↔ every FEM cell | same study | independent second answer for the reference set | ○ | medium |
| W15 | every field engine → Codex / Blender | FieldResult (§2.9) | one renderer for all physics and dimensions | ○ | high |

Two things already share more than they show: `darcy_engine` and `solve_steady_conduction` are the *same* equation
(the darcy docstring says so), and the magnetostatic homogenisation reuses the conduction solve by analogy. In the grid
they become one implementation serving several PhysicsInterfaces, labelled as the analogy.

**What turns this into "one engine" in practice:** the resolver (§2.4) picks a cell per physics; the hand-off forms
above carry results between cells; `coupledModels` / stages / `SimulationRun` order them. A user asks for "the
solenoid's force, temperature and stress over a 10 s duty cycle with its wire tolerances" and the woven set runs
W1 → W3 → W4/W5 → W7 → W8 → W11/W12 without the user choosing engines. Each hand-off is visible on the run, so it is
never a black box.

### 2.12 Accountability points: the road to a robust model, up to just before real-life proof

Dustin, 2026-12-04, two messages: *"specify different levels of confidence based on the known context of what it is we
are modelling rather than just labelling everything as provisional until it is proven in real life"*, then *"Or
different known accountability points to try and reach a robust model, up until just before proofing it in real life.
With a robust model also accounting for what parts of the model are tolerances and uncertainties."*

So a model climbs a fixed ladder of **accountability points**. Each point is a concrete claim with a recorded check.
Passing them all gives a **robust model**: as sure as we can be without building it, with every tolerance and every
uncertainty named and bounded. **Real-life proof** comes after, and the robust model hands it a prediction written down
in advance.

#### Tolerances and uncertainties are different things, and the model keeps them apart

| | **tolerance** | **uncertainty** |
|---|---|---|
| what it is | variation we know and accept: the manufacturing route's tolerances, the material grade's range, the operating range in the requirement | what we don't know well enough: weakly sourced values, mesh error, error from a simplification, physics left out, and whether our process really holds its stated tolerance |
| where its size comes from | rows that already exist: `ManufacturingLimit` (group `tolerance`), `MaterialPropertyValue` per grade/condition, the requirement | the accountability checks themselves: convergence, cross-dimension and cross-solver differences, input basis, measurement residuals |
| what we do about it | **design for it**: the part must work across the whole tolerance band (worst case still meets the requirement) | **shrink it or cover it**: reach more accountability points, measure, or keep enough margin to swallow it |
| can it be unbounded? | no; a tolerance always has limits from its row | yes, and an unbounded uncertainty blocks a robust model until it is bounded or measured |

Every input slot of a study is tagged `exact`, `tolerance` (range + source row) or `uncertainty` (range or `unbounded`,
basis, and what would reduce it). Every output reports four things: nominal value, **tolerance band**, **uncertainty
band**, and their combination. It also gives a contribution table: which input or error drives most of each band.

#### The accountability points

| AP | claim | passes when | what it bounds |
|---|---|---|---|
| **AP1 physics stated** | we are solving the right equations | PhysicsInterface chosen; assumptions and validity ranges written on the study; dimension and simplification declared | — (makes the rest checkable) |
| **AP2 solver verified** | the engine solves those equations correctly | the cell's reference check passes (§2.8, analytic) | solver error |
| **AP3 mesh converged** | the numbers are not a mesh artefact | convergence run on *this* study; numerical error estimated | numerical uncertainty |
| **AP4 inputs accounted** | every input value is known, toleranced or bounded | every slot tagged exact / tolerance / uncertainty with a basis; no `undetermined` left unbounded | input uncertainty listed; tolerances sourced |
| **AP5 simplification justified** | the shortcut suits this part | geometry check passes (round, thin, long), and the dropped effects are sized by a cross-dimension run or an embedded space (§2.10) | simplification uncertainty |
| **AP6 regime confirmed** | the physics holds where the part actually operates | the operating point stays inside the validity ranges **in every variation case**, not just nominal (peak B under saturation for a linear solve, t < δ for the thin-sheet formula) | regime violations ruled out |
| **AP7 tolerance-bounded** | we know the spread the real parts will have | nominal / optimal / worst cases (± sampled) run over the route's tolerances and grades; tolerance band and sensitivity ranking computed | tolerance band |
| **AP8 cross-checked** | an independent path agrees | a second tier, solver, dimension or embedded detail agrees within the combined band; model-form uncertainty estimated from the difference | model-form uncertainty |
| **AP9 robust model** | it will meet the requirement, as far as modelling can tell | worst-case margin (across the tolerance band) is larger than the remaining uncertainty band; no uncertainty unbounded; **the predicted measurement and its band for the real test are written down** | — (ready for proof) |
| *proof (beyond the model)* | real parts behave as predicted | parts made by the named route are measured and fall inside the AP9 prediction; then repeated across parts and batches | turns uncertainty into measured fact |

Rules:
- A point is `passed`, `not-yet`, `failed`, or `not-applicable` **with a stated reason** (a lumped model has no mesh, so
  AP3 does not apply, and the reason says so).
- Points are ordered, but a later check can be run early. The model's level is the highest point with everything
  below it passed or justifiably not applicable.
- Context decides how hard each point is. A round solenoid with datasheet materials in its linear range can reach AP9
  with no physical part. A new printed composite with DFT-derived permeability stalls at AP4 until its permeability is
  bounded or measured. Our laser-cut mild-steel laminations stall at AP4 on edge damage (`low-carbon-steel:note:2`)
  until the effect is bounded.
- A failed point is never hidden. A failed AP6 (saturation on a linear solver) means use a nonlinear cell, not lower
  the bar.
- **AP9's written prediction is the test plan for proofing.** A measurement outside it is a failed proof. The report
  names the tolerance or uncertainty most likely responsible, from the contribution table.

#### What a result shows

The ladder with each point's state and evidence; the four-part band against the requirement; the contribution table,
split into tolerances and uncertainties; and **"next point to reach"**, with the cheapest check that would get there.
valid / provisional / invalid stay as a one-word summary: *valid* = AP9 reached (robust, ready for proof);
*provisional* = some point not yet reached, naming which; *invalid* = a point failed. Codex renders the ladder beside
the field views.

### 2.13 Reduced model cards: prove the tolerances in detail, then collapse them for fast simulators

Dustin, 2026-12-04: *"a lot of the purpose of this is to be able to do these detailed models just so we can proof out
the real world implications of the tolerances, so we can then in more simple simulations like ngspice just use the
simplified data with tolerances collapsed to simulate different realities that can emerge under conditions where
tolerances were met."*

This is the reason for the whole stack. Detailed field models and embedded spaces are expensive and run a few times.
Their job is to answer *"given these manufacturing tolerances, what range of R, L(x), force, R_th … will real parts
actually have?"* That answer is collapsed into a small card that fast simulators run thousands of times. Electronics
already works this way (a SPICE model card with process corners and Monte Carlo deviations).

**`ReducedModelCard` (new row):**
- `source_study_ref` and the accountability level it reached (§2.12). A card inherits that level, so an AP5 card is
  labelled AP5 everywhere it is used.
- `target` — the simulator and element it feeds: an ngspice subcircuit (R, L(x) as a table or behavioural source, C),
  a `motion_engine` force/inductance table (H4), a thermal Foster/Cauer network (H3), a magnetic-circuit reluctance.
- `parameters_json` — each parameter with nominal value, unit, and its **tolerance** (from route/grade rows, through the
  variation cases) and **uncertainty** (from the model), kept separate as everywhere else.
- `realities_json` — **named corner sets**, not independent ranges. Parameters that come from the same physical cause
  move together: a thinner wire raises R *and* changes the coil's fill and L. Collapsing them into separate ± ranges
  would let a simulator combine values that no real part can have. So each corner is a whole consistent part: `nominal`,
  `worst-<requirement>`, `optimal`, and named extremes (`thin-wire-hot`, `thick-lamination`). For sampling, there is a
  `correlation` matrix or a set of sampled whole parts drawn from the detailed model.
- `validity_json` — the operating range the card was characterised over (current, temperature, frequency, plunger
  travel). A simulator using the card outside it is refused (that would be an AP6 violation one level down).
- `exported_json` — the generated artifacts: `.subckt` / `.model` text with `.param` corners and `mc` deviations for
  ngspice, tables for motion_engine, network stages for thermal.

**The loop, end to end:**
1. Detailed model (2-D/3-D, embedded spaces) climbs the accountability points.
2. Variation cases over the route's tolerances give whole-part corners and samples (§2.10, AP7).
3. Lumped extraction (H3) and lookup tables (H4) turn each corner into simple parameters. That is the card.
4. ngspice, motion_engine and the thermal networks run the card's realities: every corner, or Monte Carlo over the
   sampled parts, under many operating conditions (drive voltages, duty cycles, ambient temperatures).
5. Results come back as *"under every reality where tolerances were met, the actuator pulls in within 18–26 ms; in
   reality `thin-wire-hot` at 40 °C ambient it does not latch"* (illustrative numbers only). Codex can show each reality
   as a variant render.
6. When a real part is measured (proof), it is checked against the card's corners. A miss feeds back to the
   detailed model, not just the card.

**Rules:**
- A card never claims more than its source: level, validity range and both bands travel with it.
- Changing the source (material swap, new route, tighter tolerance) marks its cards stale and regenerates them; old
  cards are kept as history, not deleted.
- The card is the *only* way detailed results enter fast simulators, so every ngspice tolerance figure traces back to a
  manufacturing route and a detailed model.

### 2.14 Electronics simulation already exists at depth: align with it, do not rebuild it

Dustin, 2026-12-04: *"are you certain this is accurate? I think we had a lot of work done on electronics simulation,
please check that."* The first grid was not accurate: it showed circuits as one ngspice cell and no device physics. The
check (this checkout, every local and GitHub branch, the suite plans) found:

| area | what exists | where | plan |
|---|---|---|---|
| circuits | ngspice decks built from Polari's own rows; temperature sweeps; IEC 61000-4-2 ESD events; shared-library runner | `pcb/custom/kicad_spice.py`, `spice_temperature.py`, `esd_events.py`, `spice_runs.py`; `electrodevice/custom/ngspice_shared.py` | KICAD_INTERCHANGE, TEMPERATURE, DRIVERS_AND_ESD |
| devices → cells | sky130 BSIM4 devices and cells run in ngspice **with corner and mismatch model files**, Liberty timing/power tables produced | `computelod/custom/lod3_devices.py`, `lod4_devices.py` | COMPUTE_LOD_TENSOR (lod-3b, lod-4c) |
| semiconductor devices | CNT-FET fidelity ladder F0 analytical → F1 compact (VS model) → F2 top-of-barrier → F3 NEGF (kwant) → F4 atomistic (planned); silicon MOSFET rows on the same contract; fields U(x), n(x) along the channel; transport regimes | `cntfet/`, `sifet/` | CNT_FET_SIMULATION, FET_* plans |
| compiled model cards | Verilog-A → OpenVAF → OSDI for ngspice, trusted only after a **numerical-equivalence regression** against the Python reference over a grid of bias, size and temperature | `cntfet/custom/cnt_osdi.py` | CNT_FET S1d |
| variation | **Monte Carlo over process distributions** with the same metric ruler as everything else | `cntfet/custom/cnt_montecarlo.py` | CNT_FET S3 |
| upward characterisation | `CharacterizationMapping`: a result of one level against another, **conditions required** (voltage, temperature, load, corner), `evidence_level` none / analytical / simulated / measured; `ComputeMapping` downward | `computelod/objects/computelod/` | COMPUTE_LOD_TENSOR F2 |
| abstraction levels | the ComputeLOD ladder: source → compiler → ISA → microarchitecture → RTL → logic → standard cells → devices → layout → fabrication → materials | `computelod/` | COMPUTE_LOD_TENSOR F1 |
| logic, RTL, firmware | pure-Python logic reference vs Verilator; Renode hardware twin; CBMC/cppcheck formal tier; emulated scope | `hwdigital/custom/logic_sim.py`, `grpcbridge/hwsim_basis.py`, `firmwarefaults/`, `instruments/` | HARDWARE_SIMULATION, BENCH_SOLUTION_SIM |
| electro-thermal | circuit heats board, board temperature changes circuit; part Zth networks | `pcb/custom/electrothermal.py`, `thermal.py`; `thermal_rc`, `thermal_cauer` | TEMPERATURE |
| noise | 9 coupling mechanisms, 17 sources, 14 receivers as seed rows | **unmerged** local branch `econ/noise-0` (8c91fd54f) | NOISE_SIMULATION (polari-suite AI-Notes) |
| schematic synthesis | schematic components, solver, HardwareFeature rows, one KiCad sheet per hardware solution | **on `origin/dev`, not yet in this branch** (hwnocode cb-1..6, 22 files) | — |

Unmerged electronics work found: `origin/dev` is 5 commits ahead of this branch (hwnocode schematic solver, islemesh
storage rows); local `econ/noise-0` (noise seed rows); local `econ/hal-chipdesc*` / `econ/hal-c3-rows` (HAL chip
descriptions). Work on pol-core that was never pushed cannot be seen from here.

**What changes in this plan because of it:**

1. **Grid:** `circuit` and `semiconductor-device` are PhysicsInterfaces now (mpe-0 seed), with the existing engines
   as cells. `electric-current` keeps field conduction (bars, traces, washers); its lumped level *is* the circuit
   physics. Logic, RTL, ISA and firmware are not field physics. They stay on the **ComputeLOD ladder**. A PhysicsInterface
   points at the ComputeLOD rung it meets (circuit ↔ devices/standard cells; semiconductor-device ↔ devices).
2. **The field "dimension" ladder and the ComputeLOD "abstraction" ladder are two axes of one map.** Fields go analytic
   → lumped → 1-D → 2-D → 3-D. Computing goes materials → devices → cells → logic → … . They meet at the lumped/device
   level: a field solve's lumped extraction (H3) produces the same kind of thing as a device's compact model. Both are
   model cards a circuit simulator runs.
3. **Reduced model cards (§2.13) build on what electronics already does,** not a parallel invention:
   - the record of "detail result → simple parameters under stated conditions" is a **`CharacterizationMapping`**
     (conditions required, evidence level). A reduced model card is a CharacterizationMapping plus its exported artifact
     and its corner set, so `ReducedModelCard` becomes either an extension of it or a thin row that references it
     (D-mpe-15);
   - **corners and mismatch** follow the sky130 precedent (named corner files plus a mismatch file), which is how
     "whole-part realities" (§2.13) look in SPICE already;
   - **a card is trusted only after it matches its reference** over a grid of conditions, the cnt_osdi rule. That is
     the card's own accountability check;
   - **variation** reuses the cnt_montecarlo pattern (process distributions → population → same metric ruler) for
     `VariationCaseSet` (mpe-11).
4. **Accountability points ↔ evidence_level:** `evidence_level` none / analytical / simulated / measured is the coarse
   form of the accountability ladder (AP2 analytical reference, AP3–AP8 simulated, proof = measured). A mapping between
   them is recorded so electronics rows and multiphysics rows read the same way.
5. **The solenoid's drive circuit** (mpe-9) uses the existing ngspice path: the coil card (R, L(x), R_th corners) is
   loaded into a deck built the same way `pcb/custom/kicad_spice.py` builds board decks, and ESD or temperature sweeps
   can run on the actuator's driver unchanged.

---

### 2.15 Solenoid viability space (mpe-17)

Goal (Dustin 2026-12-06): given a material set (core sheet + its epoxy, spool polymer, coat epoxy, wire + enamel,
printer, supply), find the region of configuration parameters where a solenoid is likely to work, and the largest
viable one. Every failure case we can name is a check with a margin; success = every margin positive.

Families (geometry generators, all reusing the part tree / CAD / glTF / rows path of mpe-9):
  F1 round, partly laminated   end plates = stacked epoxy-coated annular discs (radial flux in the sheet plane);
                               plunger / pole / housing solid or axial-strip bundles; axisymmetric field model with a
                               homogenised stacking factor (labelled)
  F2 C/D-frame stack           flat cut sheets, each epoxy-coated, stacked to a depth; rectangular plunger; planar
                               2-D field model x depth (new planar mode of the nonlinear magnetostatic engine, checked
                               against GetDP planar)
  spools                       1..n concentric printed spool shells, each with its own wire size / turns / circuit
                               (series, or separate pull-in + hold); epoxy between core and inner spool; per-shell
                               coat optional
Rule: sheets lie along the flux. A sheet stack with the flux crossing the epoxy layers is refused (series gaps).

Failure modes (each a margin, each from a cited limit or a labelled knob):
  thermal       spool polymer HDT; epoxy Tg / service; enamel thermal class; lamination coat limit
  printability  wall / flange / slot / groove layers (solenoid_spool_fdm); build volume (ManufacturingLimit rows)
  fit           window fits the turns (per spool), coats fit clearances, plunger clears over the stroke, stack depth
  supply        current <= supply limit, power, voltage set
  wire          stocked diameters (cited IEC 60317 table), enamel grade OD
  magnetic      force at rest >= preload x margin; seated holding force; B in the steel <= stacking factor x J_sat
  dynamics      pull-in time (FEM confirmation only)
  eddy          solid parts: fem_axisym_eddy / lumped; laminated: tau = mu sigma t^2 / 12 vs the pulse
Method (§2.13 reduced model cards): fast models (layout R, two-node thermal, reluctance force calibrated against the
FEM runs, printability, fit) sweep the space (Latin hypercube); classify pass / fail per mode; the frontier and the
largest passing designs are confirmed by full FEM runs; FEM-vs-fast disagreement widens the "likely" band.
Slices: V0 printed spool (built) | V1 data (wire table, enamel classes, lamination sheet + coat + stacking factor) |
V2 viability framework + fast models + sweep on F1 single spool | V3 concentric spools (multi-coil in run_case) |
V4 laminated homogenisation + F1 disc plates | V5 planar engine + F2 C/D-frame generator | V6 frontier FEM
confirmation + report.

Built 2026-12-06 (uncommitted), Dustin: "process of elimination of what is unlikely ... explore places we think are
likely ... creep parameters to expand ... defining spaces of known failures ... where failure is likely and for what
reason":
  simulations/design_space.py  generic Explorer (any evaluator returning per-mode margins): seed (LHS) ->
      eliminate (failure implies failure over the hinted-worse orthant; hints are DECLARED then checked on
      one-axis pairs and DROPPED when contradicted) -> predict (kNN margins, P(success)) -> explore (uncertain,
      not eliminated) -> creep (one axis to a wall, bisect to tol, the failing mode = the boundary's reason) ->
      expand (at a wall, probe the other axes, trade the one that buys margin on the limiting mode to ITS wall,
      grow again; reports "limited by m, trade y blocked by n") -> report (success box, failures by reason,
      boundaries, measured sensitivities "lower x to gain heat margin", largest viable). Every point keeps its
      origin. selftest_design_space 14/14 on an analytic problem with known walls (largest x 0.7392 vs true 0.74).
  materialsScience/magnet_wire.py  IEC 60317-0-1 Table 1 (grades 1-3 max OD, 0.100-1.000 mm) + enamel classes
      (PU 155/180, PEI 180, PEI+PAI 200, PAI 220, PI 240); untabled sizes refused.
  materialsScience/electrical_steel_laminations.py  M400-50A (0.50 mm, 7700, J min/typ, SF >= 0.96), coats C3/C5/C6,
      Backlack bonding (stabolit 70: 150 C service); resistivity NOT published for plain M400-50A (eddy tau refused).
      Geometric SF: 3 um mill coat 0.988, 50 um hand epoxy 0.833 (17 % of the core section lost).
  materialsScience/solenoid_viability.py  point -> design (base proportions x plunger radius; flux-continuity housing
      wall and plates t = r_p/2, sized AFTER the FDM rules; turns = fill x fit) -> cheap modes (geometry +
      printability, build volume, supply current, thermal per limit: spool HDT, coat service, enamel class) in ms;
      field tier (3 focused nonlinear solves: min force over the stroke at the HOT current vs load + plunger weight)
      only when cheap passes. Fast thermal = the run's two-node network, conservative by 1-2 K vs full runs.
      selftest_solenoid_viability 11/11.
  First cheap maps (PLA / PLA+, 164 points, 1.6 s): small sizes fail on PLA HDT and supply; growing the plunger
  radius stops at the build volume (~56 mm radius) with the trade window-depth blocked at its range end. Without
  the field tier size has no upper limit except the bed (bigger = cooler): the force tier is what bounds it.

Limit-state surfaces (Dustin 2026-12-06: "breaking boundaries" -> "let's use limit-state-surface as the object
definition"): row class simulations/limit_state_surface.LimitStateSurface (registered in polariServer, additive),
one row per (design space, failure mode): boundary points ON g = 0 (regula falsi / Illinois between a pass and a
fail of that mode, true-margin root), unit normals toward safety (direction cosines = which axes drive the failure),
masked stretches (another mode fails first), a quadratic margin surrogate stored as coefficients + recipe so
P(fail) = Phi(-g_hat/sd) is recomputed from the row alone (design_space_rows.p_fail), and the box's likely-fail /
uncertain / likely-safe fractions. Pass/fail-only margins are labelled '+binary' (no fit). AnalysisDefinition
design-space-solenoid-limit-states writes them. selftest_design_space 22/22.
First solenoid map (PLA, cheap tier, 634 points, 9 s): build volume (driven by plunger radius + window depth, R2
0.98, 43 % of the box likely fails), PLA HDT (stroke then plunger radius: small coils run hot; R2 0.82, 46 %
uncertain), enamel 155 (2 % likely fail), supply (plunger radius / stroke; R2 0.67), wire fit (stroke). Geometry +
printability never failed in this box (no surface). Output: ~/collab/solenoid-generated-20261206/
limit-state-surfaces-pla.json.

V3a + V4 built 2026-12-06 (uncommitted):
  engines: coils may carry their own `turns` (nl / linear / eddy axisym solvers; series flux linkage exact: a coil
  split in two = one coil on the same mesh to 1e-16); winding_thermal.layered_radial_resistances (concentric
  annuli, exact per layer: one layer = the closed form 3e-13, a passive shell adds ln(r2/r1)/(2 pi k h) exactly) and
  winding_network 'layers' + case 'gap_fill' (potted gap: conduction at the fill's k, no radiation); bh_curves.
  stacked_curve(base, SF, 'along' | 'across') (registered by name; along B = SF B + (1-SF) mu0 H, across H = SF H +
  (1-SF) B/mu0: at SF 0.8, 1.2 T needs x290 the field across vs x3.3 along).
  materialsScience/solenoid_multispool.py: compose(spool-1 design, outer shells, gap_fill, shell_coat[, thickness])
  -> parts, per-coil rects with turns, series R, layered thermal layers (k from the cited material rows: PLA 0.182,
  832C 0.3; XTC-3D has no k -> refused), housing moved out and resized by flux continuity. One spool through it =
  the single-spool network exactly. selftest_solenoid_multispool 13/13 (caught: winding seated in its printed
  groove flagged as a clash, which failed half the space; fixed).
  Viability axes now: n_spools, outer_wire_d_mm, gap_fill (air | 832C), shell_coat_mm, plate_build (solid |
  laminated discs), plunger_build (solid | axial strips = plunger + pole), sheet_epoxy_um; modes added: core sheet
  epoxy service (vs case node), eddy response (first-mode diffusion tau, upper bound with mu_ri, vs a required
  response time x 1/3 ASSUMED; resistivity 4.6e-7 = pyleecan M400-50A file, labelled). SF = 0.96 (grade min) x
  t/(t + 2 epoxy). Limit-state rows gain switch_effects_json (every alternative of every discrete axis evaluated
  at each boundary point: delta margin, masked-by, rescues). selftest_design_space 24/24, viability 17/17.
  Findings (cheap tier, PLA, 998 points): on the PLA-HDT surface potting is worth ~11-25 K; concentric shells
  OBSTRUCT heat (back to 1 spool +13 K, rescued 9/9; 3 spools -1 K); shell-bore epoxy coats are thermally neutral
  (+-1 K; structural effect not modelled); finer wire gains 10-27 K at fixed V (weaker coil: the force tier will
  charge for it). Solid plunger / pole tau ~17 ms (r 3 mm) vs a sheet 0.28 ms: the axial parts are the eddy
  bottleneck, which is why plates-only lamination barely helps and F2 (all flat sheets) is the natural laminated form.
  Printed latch (latch-12v-6mm-r2-fdm) run + exported: pulls in 29 ms cold, 35 ms at its steady 324.8 K, not
  failing hot; PLA spool face 54.2 C vs 54 C limit (fails by 0.2 K); imported as rows.
  Open: V3b multi-coil transient in run_case; field tier (needs the CPU slots); surrogate R2 ~0.5 with the switch
  axes (needs physics features); V5 planar engine + C/D-frame family.

V5 built 2026-12-06 (uncommitted): engines/fem_planar_magnetostatic_nl (A_z on the sheet plane x stack depth, same
Newton-on-energy as the axisymmetric solver, coil sides as signed go/return rects with own turns, open coils refused,
2-D weighted Maxwell shell force x depth). Checks (selftest_planar_magnetostatic 8/8): energy = 1/2 lambda I to
2e-16; shell force vs virtual work within 0.8 % (both converge first order, extrapolated -1.846 / -1.858 N on the
C-core); GetDP 4.0.0 planar (engines/cross_solver_planar, independent Gmsh mesh) flux linkage 0.28 / 0.19 / 0.12 %
apart at 0.5 / 0.25 / 0.125 mm, closing faster than either solver's own mesh change; M400 saturates (x10 current ->
x62 force); an SF 0.8 stack gives less force than solid. Family F2: materialsScience/solenoid_dframe (all parts one
epoxy-coated sheet stack, flux along the sheets by construction; legs/yokes w_p/2 by flux continuity; printed
rectangular bobbin, rounded-rectangle turns; 0.1 mm stop shim ASSUMED; thermal = an equivalent round winding with the
same inner perimeter, open: conservative, labelled) + solenoid_viability_dframe (same mode contract; eddy always
passes: every part laminated) (selftest_solenoid_dframe 9/9). Analysis family param 'round' | 'dframe'.
Example: 8 x 10 mm plunger, 4 mm stroke, 12 V, 10 % duty, PLA bobbin: 0.95 N min over the stroke hot vs 0.6 N needed,
bobbin 13 K under HDT. Cheap map (1061 points, 3.9 s): sheet epoxy has NO cheap-tier effect (its cost is force only);
thermal binds (conservative open-winding model). Field-tier maps for both families queued after the demo-fdm run.

Surrogate choice (2026-12-06): LimitStateSurface surrogates are chosen by 5-fold cross-validated BRIER score of
P(fail) (what they are for) over basis {linear, log of positive axes} x target {g, asinh(g / median|g|)} (asinh keeps
the boundary at g = 0 and stops far, runaway-hot designs dominating least squares; a power-law test margin picks
log/identity exactly). Stored: basis, target, coefficients, cv scores per candidate. Effect: thermal surfaces went
from R2 ~0.5 (linear) to held-out misclassification 11-21 % (thermal / supply), 1-6 % (geometric); uncertain shares
of the box fell (D-frame PLA 61 -> 29 %, D-frame supply 90 -> 28 %, round PLA 58 -> 42 %). selftest_design_space 25/25.

Field-tier maps (2026-12-06, ~/collab/solenoid-generated-20261206/field-{dframe,round-noresp}): D-frame 260 points,
200 force solves, 67 viable; force surface located (drivers: stroke lower, load lower, w_p LOWER: at fixed V a bigger
frame with the same wire loses ampere-turns, NI ~ V A_wire / MLT; wire >= 0.4 mm +2 N at the boundary, <= 0.315 mm
-1.1..-1.5 N; sheet epoxy +-0.2 N, noise-level below saturation). Largest viable hit the w_p range end (30 mm): not a
limit. Round (no response limit; with response_s 0.03 half the round space failed eddy first): 160 points, 51 force
solves, 0 viable, best -0.23 N. Cross-check: the viability force tier on the working latch r2 gives 0.083 N open at
0.312 A, matching the transient's own table (0.074 N at 0.325 A, fewer turns): the tier is right; the round failures
come from the LOAD MODEL: a constant force_req over the whole stroke + lifting the plunger (round plunger = coil +
stroke long: 2-4 N for big ones; the latch itself would fail lifting its own 0.052 N). Open: position-dependent loads
(spring preload + rate) and orientation as axes, so the force criterion is force(x) > load(x) pointwise.

Browser pages (2026-12-06, Dustin: "3D visualizations on polari web ... configured pages"): every imported study
run gets configured rows: SolenoidStudyPart (parts), plunger_* on SolenoidActuatorSimState, SimSpaceDefinition
solenoid-assembly-3d--<run> / solenoid-section-2d--<run>, MultiScaleSimulationDefinition solenoid-actuator-study--<run>
(page /multi-scale-sim/<name>: both scenes + 4 graphs pinned to the run). Additive compiler display extras
(simSpace/compilers/common.apply_display_fields). selftest_solenoid_study_rows 12/12; real Firefox on the production
SimSpaceViewer 19/19 (~/collab/solenoid-scene-check). Live deploy + running the import analysis: not done (no local
stack running). Open: |B| field layer on the 2-D scene (renderer triangle limit), glTF loading.

### mpe-18 (BUILT 2026-12-06, uncommitted): everything as Polari rows, persistence chosen per study
Dustin: "re-implement ... using polari objects and functions tied into the objectTree and engine so they are
accessible via polari and have polari apis and databases autogenerated so they cannot just be lost"; "We do not need
to persist everything but it should be possible to persist everything"; "reference existing polari functionality".

Reuse map (survey 2026-12-06):
- Engine stays: simulations/design_space.Explorer (sink per point, LHS / eliminate / explore / creep / expand /
  limit states). Add Explorer.from_points() so a run rebuilds from stored points (resume).
- New rows (simulations/, one class per file, registered beside LimitStateSurface in polariServer):
  DesignSpaceDefinition (axes_json, hints_json, fixed_json, evaluator_ref, family, material_set_json,
  persist_policy_json), DesignSpaceRun (definition_ref, state, phase, cursor, rng_seed, evaluated, viable, counts per
  mode, policy, queue/lease ids, error), DesignSpacePoint (run_ref, point_json, origin, parent, ok, first_failure,
  modes_json, size_json, eval_s, field_ref). LimitStateSurface stays the summary output (design_space_ref = run).
- Execution: bounded batches, the belt_search / run_stage_search pattern (each call evaluates N points, appends,
  saves the cursor; next = last persisted + 1, as run_step), wrapped in simulationLocks gate + lease heartbeat and a
  SimulationQueueEntry (sim_kind 'search'); runner._dispatch gains the 'design-space' kind (additive). Pure
  evaluations go through execution_backend.parallel_map (serial | processes | dask). Exposed as AnalysisDefinition +
  SolutionDefinition rows (msci-run-*), so any page / no-code graph drives it.
- Persistence: explicit saveInstanceInDB per row (the run_step / _bump_run_counters pattern; constructing a row does
  NOT save it), schedule_persist as backstop. persist_policy_json: points all | deciding (boundary pairs, frontier,
  first-failure changes) | none; fields keep-files | summary (sha256 + stats only) | none; a storage estimate before
  start in the shape of POST /api/simulations/{sim_ref}/storage-estimate. Summaries (surfaces, counts) are ALWAYS
  persisted.
- Transient studies: run_case becomes an analysis that writes the SimulationRun + MechMotionSimState /
  SolenoidActuatorSimState rows itself (recording interval + field_save_overrides_json = the existing per-run save
  knobs), static fields as FieldResultSet rows (sweep_ref / run_ref already exist; file kept or summary per policy);
  study.json / glb become exports of rows, not the source. Scenes and pages are written by the same analysis.
- Gap (decision): nothing runs off the request thread today (sim_queue docstring; CROSS_INSTANCE_SIM_PLAN future).
- Rulings 2026-12-06: execution = bounded batches (no background runner added); default point policy = deciding.
- Built: simulations/design_space_{definition,run,point}.py (rows, registered in polariServer beside
  LimitStateSurface); simulations/design_space_runner.py (start_run with storage estimate; step_run = replay with
  memo under simulation_gate 'search', each new point + run counters saved as evaluated; completion writes the
  surfaces, report, then prunes per policy; run_to_completion); design_space_rows: analyses design-space-define-
  solenoid / -start / -step (+ the old one-shot name now runs through rows) and a run-<analysis> SolutionDefinition
  each. solenoid_study_rows.run_design = AnalysisDefinition msci-solenoid-design-run (generate -> run_case with
  manager -> export -> import; resumes: imported cores skipped, verified study.json re-imported without solving;
  fields keep-files | summary). Fixed: import_study deduped field rows by objectTables KEY (ids in live) -> by name.
- Evidence: selftest_design_space_runner 16/16 (batches of 7 with simulated restarts every 3: 0 re-evaluations,
  same points, same surfaces as one batch); cheap tier stub run: round 713 points / 29 batches / 28 s, dframe 300 /
  12 / 4 s; deciding pruned only 5-12 % there (boundary searches are most points). Live check: see below.
- Live 2026-12-07: dframe cheap + FEM-tier runs complete through solutions (FEM: 428 evaluated, 52 viable, 9
  surfaces, resumed across a restart); 4 study pages re-imported. Fixed live: solution inputs arrive as None (all
  analyses normalise), core seeder only CREATES rows (imports upsert their bindings), compile boundClassesOnly
  (foreign FEMFieldState leaked into 2-D), 3-D scenes in mm (three-renderer near plane 0.1), viewport half-extents.
- Dustin 2026-12-07: parts "too abstract", hover must name the part, tab through parts, Blender-detailed renders with
  spool grooves. Done my side: SolenoidStudyPart.part_type + part_type() map; tooltip label-first (core, additive);
  geometry bundle polari.solenoid-geometry.v1 (msci-solenoid-geometry-bundle; bundles for 6 designs in
  ~/collab/solenoid-geometry-bundles); non-FDM groove pitch made consistent with the helix. Handoff to Codex:
  ~/collab/codex-inbox/HANDOFF-claude-20261207-solenoid-detailed-render.md (R1 Blender from bundle, R2 per-part GLB
  + manifest, R3 glb-part / section-polygon renderer, R4 parts panel, R5 hover); feedback expected in
  ~/collab/claude-inbox/. My open: bundles for multispool + D-frame, lead paths, asset rows import.
- 2026-12-07 later (Codex feedback FEEDBACK-codex-solenoid-geometry-20261207.md; Dustin: "a wire needs to actually
  look like a wire not just a block in the 3d picture"):
  - **Bug fixed (Codex finding 1).** The helix pitch (n-1)·od/n put same-angle neighbours 5 µm inside each other.
    The path is now a CROSSOVER winding (`solenoid_geometry.CROSSOVER_FRACTION` = 1/12, a labelled display/CAD knob):
    - circles one OD apart, stepping over the last 1/12 of each revolution;
    - the last turn of a layer climbs to the next layer (od/√2 bulge, reported);
    - the wire ends at the final crossover, where the lead leaves.
  - **Second bug found.** A partial DOWN layer now holds the top turns (`winding_layout`). Physics-neutral: same pack,
    same length.
  - **Groove.** Its features carry path 'crossover' and pitch = od.
  - **`wire_pieces()`:** the same path as exact arcs + ramps.
  - **Bundle v2** (`~/collab/solenoid-geometry-bundles/v2/`, schema polari.solenoid-geometry.v2) adds:
    - `sections`: true r-z polygons at θ = π/2, wires as one circle per turn, printed grooves as notches;
    - the concentric family (`bundle_multispool`);
    - the D-frame family (`bundle_dframe`: rounded-rectangle crossover turns, drawn length = the R model to 1e-9;
      `solenoid_dframe.generate` now exposes `layout`; dframe-largest-viable written).
  - **New analysis `msci-solenoid-attach-detail`** (`solenoid_detail_rows`): attaches section polygons (2-D) and
    Codex's GLB assets (3-D, LOD full = the wire swept along every turn) to a run's SolenoidStudyPart rows.
    - Fail-closed per part: partRef + rect to 1 nm; asset sha256 re-hashed.
    - Adds RenderPartAsset rows.
    - Labels assets built from an older bundle.
    - New part fields: shape_ref_2d / shape_ref_3d / detail_ref.
    - New core binding option `display.shapeRefField` (additive).
    - A re-import resets the rows to envelopes.
  - **Selftests:** geometry 14/14, bundle 31/31, detail rows 9/9, study rows 15/15, multispool 13/13, spool 21/21,
    export 10/10.
  - **Serving GLBs: OPEN, Dustin to rule.** Polari has no generic file route, and a custom API is ruled out; for now a
    dev static path `/solenoid-assets/` on the :4200 dev server.
  - **FreeCAD** (`mech/custom/freecad/solenoid_native.py`) is on the crossover pieces: the wire is exact (1.5e-11 mm,
    length 1e-8). The printable groove boolean is NOT certified: 1.7 % over the analytic volume, body STL not closed;
    the report fails closed.
  - **Codex reply:** ~/collab/codex-inbox/REPLY-claude-20261207-geometry-v2-wire.md (rebuild from v2, R6 close-up,
    R7 capped wire section, parts-panel dispatch).
  - **LIVE-VERIFIED** (2026-12-07, headless capture of the gen-demo-24v-40mm-fdm page):
    - 3 runs attached, 9/9 parts each;
    - 3-D: inner parts drawn as GLBs, while housing and end plates stay cut-away envelopes (`ENCLOSING_3D`: the uncut
      housing GLB had hidden everything);
    - 2-D: section polygons;
    - the parts panel is on every per-run page; selecting a part highlights it in both scenes;
    - the isolated winding, zoomed in, shows individual round turns;
    - the run picker now defaults to the page's pinned run (core frontend, additive).

## 3. The coverage grid today (honest; built by mpe-0 from rows, this is the hand version)

✓ = exists (tier), ○ = planned in this arc, — = not meaningful, gap = named, not planned yet.

| physics | analytic | lumped | 2d-planar | 2d-axisym | 2d-plate | 3d |
|---|---|---|---|---|---|---|
| magnetostatics | ✓ T0 dipole, wire (air only) | ✓ T0 magnetic circuit | ✓ T1 linear | ○ T1 | — | ○ T1 linear (edge elements), ○ T3 nonlinear |
| magnetoquasistatics (eddy) | ○ thin-sheet loss | gap | ○ T3 | ○ T3 | — | ○ T3 |
| electric current (field conduction) | gap (closed forms only in selftests) | — (that level is `circuit`) | ○ T1 | ○ T1 | gap | ○ T1 |
| **circuit** | gap (closed forms only in selftests) | ✓ T0 ngspice: decks from rows, temperature sweeps, ESD, sky130 corners/mismatch, OSDI models | — | — | — | — |
| **semiconductor device** | ✓ T0 F0 band structure | ✓ T0 F1 VS compact, silicon MOSFET rows | ✓ T0 F2 top-of-barrier; ✓ T2 F3 NEGF (kwant) | gap (TCAD) | — | gap (TCAD) |
| heat conduction, steady | ✓ (selftests) | ✓ T0 thermal RC | ✓ T1 | ○ T1 | ✓ T1 | ○ T1 |
| heat, transient | — | ✓ T0 RC/Cauer | ○ T1 | ○ T1 | ✓ T1 | ○ T1/T3 |
| linear elasticity | ✓ (closed forms) | — | ✓ T1 | ○ T1 | gap (plate bending, G5) | ○ T1, T3 |
| thermal expansion → stress | — | — | ○ coupled | ○ | gap | ○ T3 |
| porous flow | — | — | ✓ T1 | gap | — | gap |
| homogenisation | ✓ Voigt/Reuss | — | ✓ T1 | — | — | ✓ T2 sfepy |
| electro-thermal | — | ✓ T0 pcb electrothermal | ○ coupledModels | ○ | gap | ○ T3 |
| rigid motion | ✓ | ✓ 1-DOF motion_engine | — | — | — | gap (G1–G8) |
| contact | ✓ Hertz, press/snap fit | — | gap (cft-9) | — | — | gap |

---

## 4. Slices

| slice | delivers | depends on | owner |
|---|---|---|---|
| **mpe-0** | `PhysicsInterface` rows for the physics in §3; additive fields on `EngineModelTemplate`; adapter cells for every engine in §1's second table (engines untouched); `multiphysics-coverage` analysis + DisplayDefinition grid page; selftest (grid matches hand table) | — | Claude |
| **mpe-1** | Dimension-neutral study keys on `FEMModelDefinition`; the resolver (cheapest live cell, refusal names the gap); old `physics_ref` rows run byte-identical (parity rerun of existing selftests) | mpe-0 | Claude |
| **mpe-2** | `FieldResultSet` row + meshio VTK writer; existing 2-D solves (magnetostatic, conduction, elasticity, plate) emit field files; contract agreed with Codex | mpe-0; meshio added to backend requirements | Claude produces, Codex consumes |
| **mpe-3** | 2-D axisymmetric cells in T1: magnetostatics, conduction, electric current, elasticity; reference checks (long solenoid, thick cylinder) | mpe-1 | Claude |
| **mpe-4** | Geometry reducer (3-D part → named 2-D section, axisymmetry check); Gmsh meshing on the worker; one labelled mesh for all tiers | mpe-1; Gmsh where the worker runs | Claude |
| **mpe-5** | 3-D linear cells in T1 (scikit-fem tets: P1 heat/current/elasticity, Nédélec edge elements for magnetostatics with a gauge); cross-dimension checks against mpe-3 | mpe-3, mpe-4 | Claude |
| **mpe-6** | `coupledModels` stage kind (two-way iteration with history); first chain: current → Joule heat → temperature → resistivity | mpe-1 | Claude |
| **mpe-7** | T3 worker: FEniCSx + Gmsh container behind `remote.py`; nonlinear B-H, eddy currents, monolithic coupling; cross-tier checks vs T1 | D-mpe-6 (deployment) | Claude; deployment Dustin |
| **mpe-8** | Lookup-table cells: force(x, I), inductance(x) precomputed over a grid, consumed by `motion_engine` and `SimulationRun` for transients | mpe-3 (axisym) or mpe-5 | Claude |
| **mpe-9** | **First full consumer: the solenoid linear actuator** — axisymmetric force and inductance vs plunger position, laminated core as a homogenised material, mild vs silicon steel swap (D-orl-14), coil heating, plunger motion; every field to Codex as FieldResultSets | mpe-2, 3, 6, 8 | Claude engines; Codex leads the actuator and its renders |
| **mpe-10** | Cross-check tier X: GetDP (or Elmer) driven from the same study for a reference set of cells | mpe-4 | Claude |
| **mpe-11** | `VariationCaseSet`: nominal / optimal / worst (corner search through existing stage intents) / sampled cases from tolerance, grade and operating-range rows; per-quantity spread and worst-case margin; selftest on a hand-computed resistor (R = ρL/A over diameter tolerance) | mpe-1 | Claude |
| **mpe-12** | `SubspaceExtraction`: selector along an equation-defined path or region; transforms none/straighten/section/flatten with stated `drops`; inherits boundary values from the parent FieldResult; returns values with spread to the parent; first case = one straightened coil turn (§2.10) | mpe-2, mpe-3, mpe-11 | Claude engines; Codex renders cases side by side |

| **mpe-13** | Hand-off forms H1–H5 as shared code: field-to-mesh interpolation (H2), lumped extraction R/L/C/Rth and Foster fit (H3), lookup tables (H4); weave points W4, W5, W7, W3 first, each with a selftest showing the woven answer matches the hand or analytic one | mpe-2; H1 needs mpe-4 | Claude |
| **mpe-14** | `ReducedModelCard` row; generator from a study + its variation cases (whole-part corners, correlations); exporters for ngspice (`.subckt` with `.param` corners and Monte Carlo), motion_engine tables, thermal networks; validity refusal; stale-and-regenerate on source change. First card: the solenoid coil (R, L(x), R_th) for ngspice + motion_engine | mpe-11, mpe-13 | Claude |

Order: mpe-0 → 1 → 2 → 3 → 11 → 8 → 13 (W4/W5/W7/W3) → 12 → 14 (cards) → 9 (solenoid with its wire variance) → 4 → 5 → 6 → 7 → 10.

---

## 5. Out of scope here

- Multi-body contact dynamics (MuJoCo/Chrono, PHYSICS_ENGINE_GAPS G1–G8) — a separate engine family; it plugs into the
  same grid as `rigid-motion` cells later.
- Fluids beyond Darcy (casting flow, cooling air) — named as a gap row.
- High-frequency/RF electromagnetics (Palace territory).
- Rendering — Codex's.

---

## 6. Decisions for Dustin

| id | question | recommendation |
|---|---|---|
| D-mpe-1 | The core engine is a map + resolver + result format over existing and added solvers, not a new solver; nothing existing retired | **RULED yes** (Dustin 2026-12-04) |
| D-mpe-2 | New `PhysicsInterface` row class, plus additive fields on `EngineModelTemplate` (instead of a parallel catalog) | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-3 | Simple whole-part models (a coil as one resistance + one inductance; a core as one reluctance; a part as one thermal resistance) count as the coarsest *level of detail* of the same physics, in the same grid as field solves — so a study can zoom from "one number per part" down to a 3-D field and embedded details (§2.10) | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-11 | Embedded sim spaces (§2.10): `SubspaceExtraction` (cut out, simplify with stated losses, inherit from parent, return values with spread) as a new row | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-12 | Variation cases: nominal / optimal / worst (barely meets the requirement) always; sampled spread optional per study; the parent's grade is capped by its worst embedded case | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-4 | Coupling: reuse `engineModel` stages (one-way) and `SimulationCouplingDefinition` (time); add only the `coupledModels` stage kind; monolithic only on T3 | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-5 | Field format: VTK via meshio, `FieldResultSet` row; Codex confirms as consumer | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion"); format still to be confirmed by Codex as consumer |
| D-mpe-6 | Deploy a T3 `fem` worker (FEniCSx + Gmsh), as its own module/container behind `remote.py` | Dustin 2026-12-04: assess where engines can be woven together to enhance each other, so they act as one multiphysics engine — answered in §2.11 (W1–W15) and slice mpe-13. Deployment timing and host still his call |
| D-mpe-13 | Weave through the five hand-off forms H1–H5 (named mesh, field as input, lumped extraction, lookup table, material property) rather than engine-to-engine adapters; first weave points W4, W5, W7, W3 for the solenoid | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-7 | Accountability points AP1–AP9 (§2.12) up to a robust model just before real-life proof; inputs tagged exact / tolerance / uncertainty; outputs carry separate tolerance and uncertainty bands; AP9 writes the prediction the real test must hit | **RULED yes** (Dustin 2026-12-04: framed it, then "sounds good to me" on the nine points) |
| D-mpe-8 | First consumer is the solenoid actuator (mpe-9) | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-9 | Where field files live: local artifact directory first, pol-file-store later | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-10 | Cross-check engine: GetDP (axisymmetric + 3-D in one tool) over Elmer | **RULED as recommended** (Dustin 2026-12-04: "go with your suggestion") |
| D-mpe-14 | Reduced model cards (§2.13): the detailed models exist to prove what tolerances mean in the real world, then collapse into simple parameters with tolerance corners and distributions for fast simulators (ngspice, motion_engine, thermal RC) to run many realities | **RULED** (Dustin 2026-12-04, his stated purpose) |
| D-mpe-15 | Build reduced model cards on `CharacterizationMapping` (conditions + evidence level) and the sky130 corner/mismatch and cnt_osdi equivalence precedents; record the evidence_level ↔ accountability-point mapping; treat ComputeLOD as the abstraction axis beside the field dimension axis | **RULED yes** (Dustin 2026-12-04) |
| D-mpe-16 | Merge `origin/dev` (hwnocode schematic solver) and `econ/noise-0` into this branch before electronics-facing slices | **RULED: merge first** (Dustin 2026-12-04). DONE: merge commits 4abab0119 (origin/dev) and 41e4d127d (econ/noise-0) on econ/mech-app-20261126, not pushed; the econ/hal-chipdesc* and econ/hal-c3-rows branches were already fully contained (git cherry: 0 unmatched). Codex's uncommitted belt/stepper registration lines in polariServer.py and feature_imports.py were kept out of the merge commits and reapplied unchanged |

---

## 7. Test cases (Dustin 2026-12-04: "test cases for all of them … both individually and with them interweaving")

Every case has a hand or closed-form answer, so selftests stay hand-computed (`X/Y checks passed`). Tolerances are
stated per case at build time from mesh convergence, never picked to pass. Numbers in brackets are the reference form.

### 7.1 Individual cells (one physics, one dimension, one engine)

| physics | dimension / tier | case | reference |
|---|---|---|---|
| magnetostatics | analytic T0 | dipole far field vs current loop at r ≫ R | m = I·πR²; fields agree to O((R/r)²) |
| magnetostatics | lumped T0 | C-core with air gap | B = μ₀NI / (g + l_core/μ_r) |
| magnetostatics | 2d-planar T1 | straight round wire, inside and outside | B = μ₀Ir/(2πa²) inside, μ₀I/(2πr) outside |
| magnetostatics | 2d-axisym T1 | long solenoid interior; finite solenoid on axis | B = μ₀nI; B = (μ₀nI/2)(cos θ₁ − cos θ₂) |
| magnetostatics | 3d T1 | single current loop on axis | B = μ₀IR² / (2(R²+z²)^{3/2}) |
| magnetostatics | 3d T1/T3 | iron sphere in a uniform field | B_inside = 3μ_r/(μ_r+2) · B₀ |
| magnetostatics, nonlinear | any T3 | C-core with a B-H curve: low current vs deep saturation | low current = linear answer; saturated: B flattens at B_sat, gap stops dominating |
| eddy currents | analytic T0 | thin-sheet loss per volume | P = π²t²f²B²/(6ρ) (sinusoidal, t ≪ δ) |
| eddy currents | 1d/2d T3 | field into a conducting half-space | decays as e^{−z/δ}, δ = √(2ρ/(ωμ)) |
| eddy currents | 2d-axisym T3 | round wire AC resistance at high frequency | R_ac/R_dc → a/(2δ) |
| electric current | lumped / 3d | straight bar | R = ρL/A |
| electric current | 2d-axisym T1 | radial current through a washer | R = ρ ln(b/a) / (2πt) |
| heat, steady | 1d/2d T1 | slab with fixed faces; cylinder wall | ΔT = qL/k; R = ln(r₂/r₁)/(2πkL) |
| heat, steady | 2d-plate T1 | long fin from a hot base | θ(x)/θ_b = cosh m(L−x)/cosh mL, m = √(2h/(kt)) |
| heat, transient | lumped T0 | small body cooling (Bi < 0.1) | T − T∞ = (T₀ − T∞)·e^{−t/τ}, τ = ρcV/(hA) |
| heat, transient | 1d/2d T1 | semi-infinite body, sudden surface step | erfc(x / (2√(αt))) |
| elasticity | 2d-planar T1 | cantilever tip load (exists: −0.9 % vs Timoshenko); plate with a hole | Timoshenko; K_t = 3 (Kirsch) |
| elasticity | 2d-axisym T1 | thick pressurised cylinder | Lamé σ_r, σ_θ |
| elasticity | 3d T1 | cube in uniaxial tension | uniform σ = F/A, ε = σ/E, lateral −νε |
| thermal expansion | 1d/2d | free bar heated; clamped bar heated | σ = 0; σ = −EαΔT |
| porous flow | 1d/2d T1 | column of soil | Q = KAΔh/L; the same numbers as the conduction case (same equation) |
| homogenisation | T1, T2 | layered stack, along vs across the layers | arithmetic mean along, harmonic mean across (exact for layers) |
| homogenisation | T1, T2 | random two-phase mix | inside the Hashin–Shtrikman bounds |
| circuit | lumped ngspice | RL step | i = (V/R)(1 − e^{−tR/L}) |
| rigid motion | 1d | constant force from rest (exists) | x = Ft²/(2m) |
| lumped thermal | T0 | Foster → Cauer conversion (exists) | same Z_th(t) both forms |
| **cross-dimension** | 2d-axisym vs 3d | the same finite solenoid in both | agree within the 3-D mesh tolerance (D-mpe-7) |
| **cross-dimension** | 2d-planar vs 3d | long bar, depth increased step by step | 3-D per-metre answer converges to 2-D |
| **cross-tier** | T1 vs T3 (and X) | every case above that both tiers support | same answer within both tolerances |
| **variation** (mpe-11) | lumped | wire resistance over a diameter tolerance | worst R = ρL/(π(d_min/2)²); corner search finds that corner; sampled mean lies between the corners |
| **embedded space** (mpe-12) | 2d section | one helix turn straightened, at DC | R per metre equals the straight-wire value; curvature correction is O((a/R_bend)²), reported in `drops` |
| **measured band** (D-mpe-7 c) | any | a coil wound from a stated wire grade: predicted R band from its diameter tolerance and resistivity limits; a bench reading inside the band promotes the result to valid, outside it flags the model or the route | reading ∈ [R_optimal, R_worst]; a reading outside is reported with which input most likely explains it |

**Accountability-point cases** (§2.12):
- round solenoid, axisymmetric, datasheet values, linear range, converged, tolerances run, cross-checked in 3-D: reaches
  AP9 with no physical part, and writes the predicted inductance and its band for the bench;
- the same at a drive that saturates the core: AP6 fails in the worst case even though nominal is fine; the result
  stays at AP5 and names the nonlinear cell needed;
- a material permeability left `undetermined`: AP4 fails with "unbounded uncertainty", and AP9 is unreachable until it
  is bounded;
- a slotted part solved axisymmetric: AP5 fails and says so;
- band split: wire resistance where the diameter tolerance (tolerance band) and an uncited resistivity (uncertainty
  band) are reported separately and the contribution table ranks them correctly by hand calculation;
- AP9 rule: worst-case margin 3× the uncertainty band passes, 0.5× fails;
- proof: a measurement outside the AP9 prediction is a failed proof, naming the top contributor.

**Reduced-model-card cases** (§2.13):
- a resistor card from R = ρL/A over diameter and resistivity tolerances: corners match the hand values; the exported
  ngspice `.param` corners reproduce them in an operating-point run;
- correlated corners: a wire card where thinner wire raises R and lowers L; no exported corner pairs high R with high L
  unless the detailed model produced such a part;
- an RL card in ngspice: each corner's step-response time constant equals that corner's L/R;
- a card used outside its validity range (current above characterisation) is refused;
- a material swap on the source marks the card stale; the regenerated card differs, the old one is kept.

**Refusal cases** (the engine must say no, by name):
- a missing grid cell refuses and names the missing physics × dimension and the tier that would fill it;
- an axisymmetric run on a slotted or flatted part refuses its reduction check;
- two-way heating with no temperature dependence on the material refuses; it does not run with a constant;
- a run whose iteration diverges (thermal runaway) is reported as diverged, never as converged.

### 7.2 Woven cases (one per weave point in §2.11)

| W | case | what must hold |
|---|---|---|
| W1 | one Gmsh mesh of a coil and core read by T1 and T3 | same node count, the same region names, region areas/volumes sum to the geometry's |
| W2 | long solenoid on T1 and T3; T3 nonlinear at very low current | both match μ₀nI; nonlinear-at-low-current equals linear |
| W3 | lamination stack homogenised by sfepy, then a 2-D magnetic solve | in-plane μ_eff = fill-weighted arithmetic mean, through-plane = harmonic; the effective-material solve matches an explicitly meshed 4-layer coarse stack |
| W4 | solenoid force table → `motion_engine` | force by virtual work (F = ½I² dL/dx) equals force by Maxwell stress; a constant-force table reproduces x = Ft²/(2m); lossless run: ∫F dx equals the final kinetic energy |
| W5 | field-derived L and R → ngspice RL step; ngspice square wave → eddy solve | time constant = L/R from the field solve; eddy loss equals the sum of the per-harmonic thin-sheet losses |
| W6 | FEM plate → Foster fit → Cauer → `pcb/electrothermal` | the fit's steady R_th equals the FEM's ΔT/P; step response within the fit tolerance |
| W7 | wire with ρ(T) = ρ₀(1 + αΔT) and convective cooling, through `coupledModels` | converges to the closed-form equilibrium temperature; past the runaway current it reports no solution |
| W8 | heated clamped bar → stress → fatigue | σ = −EαΔT; thermal cycles appear in the fatigue count |
| W9 | magnetic pull on a plunger → stress in its end stop | stop stress = F/A_contact; deflection matches a hand spring calculation |
| W10 | a derived material value (from the DFT/MD ladder) bound into a field solve | result carries basis `derived`; changing the upstream value changes the downstream result (live binding) |
| W11 | variation corner search on T1, rerun on T3 | monotone case: the T1 corner is the T3 brute-force corner; T3 runs = 2, not 2ⁿ |
| W12 | coil R from the lumped parent vs the sum of child segments with tolerances | the child band contains the parent's nominal; the parent's grade is capped by the worst child |
| W13 | contact dynamics → FEM | placeholder: the run refuses and names gap G1 until an engine exists |
| W14 | GetDP vs T1 on the axisymmetric solenoid | same B on axis and same inductance within both tolerances |
| W15 | every FieldResultSet | writes VTK; meshio reads it back; units are in the field names; honesty labels present; Codex's render test passes on it (Codex owns that half) |

**End-to-end woven case (mpe-9, the solenoid):** a 10 s duty cycle at a stated drive, with wire tolerances and mild
vs silicon steel. It must reproduce, from parts already tested above: force and inductance vs position (W4), the
current waveform (W5), coil temperature settling (W7), stop stress (W9), and the worst/optimal band (W11, W12). Every
hand-off is listed on the run. Swapping silicon steel for mild steel changes only the material binding and moves the
eddy-loss and temperature results in the direction §3.4 of OPEN_ROUTES predicts.
