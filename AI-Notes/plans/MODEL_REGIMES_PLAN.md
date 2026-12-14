# Model regimes and boundaries (arc mrg)

Started 2026-12-13.

## Dustin's ask (2026-12-13)

"We should also be looking at the equations for how motors work at different levels and accounting for boundary
levels and manufacturing levels where we start encountering those boundaries so we can tell when we should change the
equations we are using."

**Goal:** every motor model states the regime it is valid in, as computable regime numbers with boundaries. Every card
evaluates them at every point it reports. Leaving a regime names the model to switch to, or the gap if none exists.
Manufacturing levels (arc mfl) supply the inputs that move a design across boundaries: gap tolerance, achievable fill,
lamination thickness and wall thickness.

## 1. What exists (reuse)

| Piece | Where | Use |
|---|---|---|
| Validity domain per dim; "outside-validity = the model shifts with the state, nothing is falsified" | tensortree `TensorMapping.validity_json` + `tensortree_discover._validity_coverage` | Same semantics for model boundaries |
| Solver choice by linearity / time mode / dimension | materialsScience `multiphysics_resolver` (mpe-1) | The regime check hands it the needed linearity / time mode |
| Graded confidence AP1–AP9 | graded-confidence rule | Leaving a regime drops the card's grade |
| Existing card checks | axf-2 back-iron saturation → D-axf-7; axf-3 FEM ratio | The first boundary already handled; generalise it |
| Manufacturing limits | mech `ManufacturingLimit` (basis cited / measured / derived / knob / undetermined) | Tolerance and fill inputs; undetermined → regime unknown |

## 2. Regime numbers for motors (first set)

The thresholds below are knobs until sourced (D-mrg-6).

| Regime number | Formula | Valid side | Model inside | Beyond: switch to | Moved by manufacturing |
|---|---|---|---|---|---|
| Iron saturation | B_iron / B_sat | < 0.6 | Linear / ideal-iron fields | Saturating FEM (axf-3); > 1: bounds (D-axf-7) | Steel grade, disc thickness |
| Eddy penetration | t_solid / (2 δ_steel), δ = √(ρ / (π f μ)) | < 1 | Magnetostatic flux linkage, copper-only loss | Laminate, or a transient eddy FEM (gap: not built) | **Lamination thickness:** solid bar versus sheet stack |
| Wire skin effect | d_wire / δ_cu | < 1 | DC resistance | AC resistance (Dowell, gap) | Wire gauge, Litz |
| Current rise | stroke time / (L/R) | > 3 | Flat-topped current (SRM co-energy) | Current-waveform simulation (stepper_dynamics-like, gap for SRM) | Turns, i.e. fill |
| Gap to pole pitch | g / τ | < 0.1 | 1-D gap formula | 3-D / 2-D field (axf-2 image model, FEM) | Gap tolerance |
| Coil Biot | h L / k_winding | < 0.1 | One-node thermal (h A ΔT) | Conduction inside the coil (gap) | Fill, potting |
| Gap tolerance | tol / g | < 0.1 | Single-value card | Card as a band (min / max) | **The level:** FDM, bladed FDM, resin |
| Fill achieved vs assumed | f_achieved / f_card | ≈ 1 | Card turns | Recompute turns | Hand scramble, grooved spool, bladed groove |
| 2-D section | (r_o − r_i) / τ | > 1 | 2-D at mean radius | 3-D FEM (gap) | Geometry only |

## 3. Where the current designs sit (computed 2026-12-13)

**axf-5 SRM, solid low-carbon steel** (μ_r ≈ 1000 assumed, 8.41 MS/m):
- Skin depth is 5.5 mm at 1 Hz, 1.2 mm at 20 Hz and 0.3 mm at 300 Hz.
- With four flux pulses per revolution per phase, the steel carries the full flux only below these speeds:

  | Part | Speed limit |
  |---|---|
  | 14.5 mm teeth | 0.14 rev/s |
  | 6 mm back discs | 0.84 rev/s |

- **The card's curve out to its 75 rev/s "base speed" is outside the model.**
- Current rise: L/R is 6.9 ms, against a stroke time of 83 ms at 1 rev/s and 17 ms at 5 rev/s. A flat-topped current
  holds to about 4 rev/s.
- **Gap tolerance:** at 0.5 mm gaps, ±0.2 mm (FDM-class) gives a torque band of about 71–167 % of the card value;
  ±0.05 mm (resin or bladed) gives about 91–111 %.
- **Fix:** cut the card at its validity edge. A real SRM speed range needs laminated teeth, discs and segments (sheet
  stacks, for example recycled transformer laminations; a materials route to check) or a transient eddy model.

**PM designs (axf-2/3/4):**
- g/τ is 0.9–1.26, far outside the 1-D gap formula. That is why the field model is 3-D (images), and the 1-D value in
  checks is only a reference.
- The rotor back iron turns with the magnets, so it sees no alternating flux: no eddy boundary there.
- The coreless stator has no iron. Wire of 0.2–0.32 mm against copper skin depth of 9 mm at 50 Hz and 3.8 mm at 300 Hz
  is far inside the DC-resistance regime.
- Coil Biot is about 0.06, so the one-node thermal model holds, given an assumed k_winding of 0.7 W/m·K (to source).

## 4. Rulings (judgement, adopted 2026-12-13)

**Rows**
- **D-mrg-1:** a model's validity is data. `ModelValidityBoundary` rows live in materialsScience core, because the
  boundaries are physics, not motor-only. Each row holds:
  - model_ref (a MODEL_REF or EquationDefinition name);
  - regime_ref (the EquationDefinition that computes the regime number);
  - the valid range and a "near" band;
  - beyond_ref (the model to switch to, or `gap: <what is missing>`);
  - effect (what goes wrong outside);
  - basis and source.

  Semantics follow tensortree validity: outside means "use another model", not "the model is false".
- **D-mrg-2:** regime numbers are EquationDefinition rows, dimensionless where possible.

**Cards**
- **D-mrg-3:** every model card evaluates its boundaries at every operating point it reports.
  - Points outside are not reported as card values. Curves end at the validity edge, without a zero point, so drive
    sizing never reads past it.
  - The card carries `validity_edges` (the regime, its value, and where it was crossed) and its gaps say which model
    would extend it.

**Inputs and solvers**
- **D-mrg-4:** manufacturing levels supply the regime inputs from ManufacturingLimit rows: gap tolerance, achievable
  fill, lamination thickness, groove wall.
  - An undetermined limit leaves the regime unknown (unknown stays unknown).
  - A tolerance past 0.1 of the gap turns the card into a min / max band.
- **D-mrg-5:** the regime check outputs the needed solver linearity and time mode (nonlinear-material when saturation
  > 0.6; transient-eddy when penetration > 1), and the mpe resolver picks the engine or names the gap.

**Thresholds**
- **D-mrg-6:** thresholds start as knobs (basis `knob`) with a warning band, until sourced.

## 4b. Quantitative framework (Dustin, 2026-12-13): D-mrg-7..14

Dustin's framework, pasted 2026-12-13, extends §2–4 from boundaries to three separate metrics. It covers:
- conductors: electron Knudsen, Mayadas–Shatzkes, ballistic, confinement, skin, proximity;
- cores: reluctance weight, saturation and nonlinearity, demagnetisation, hysteresis/eddy crossover, core skin depth;
- micromagnetics: exchange length, wall width, superparamagnetic KV/kT and ωτ;
- geometry: solenoid aspect, fringing, axial/radial ratio, active copper fraction;
- windings: winding factor, field THD, torque ripple, fault capacity;
- thermal and manufacturing: αΔT, Biot, Fourier, dielectric stress, winding position tolerance, winding tension;
- implementation: an activation matrix, log-smoothstep activation, log-sensitivities, a registry schema and solver
  accuracy levels.

The closed-form values were spot-checked on 2026-12-13 and reproduce: MS α = 0.1 gives +14.6 %, α = 1 gives +139 %;
surface 1 % at 2.925 µm; l_ex(Fe) 3.38 nm; δ_w 65.7 nm; 15 nm Fe gives KV/kT 20.48 and τ 0.78 s; reluctance weights;
f_cross 233 Hz at 0.35 mm, which implies ρ_c ≈ 4.7e-7 Ω·m; solenoid error; axial/radial ratio; winding-factor copper
loss; αΔT.

**The three metrics**
- **D-mrg-7: three metrics that are never conflated.**
  - **Applicability** a(Π) ∈ [0, 1]: how appropriate a model is here.
  - **Contribution** w_i = |Q_i| / Σ|Q_j|: the share of an output (loss, force) from one mechanism.
  - **Sensitivity** S = ∂ln y / ∂ln x: what a parameter change does to performance.

  A card reports all three. Contribution needs the loss breakdown, so copper-only cards report "contribution unknown
  for unmodelled mechanisms", not 100 % copper.
- **D-mrg-8: one registry row per physics model, replacing D-mrg-1's narrower boundary row.** `PhysicsModelApplicability`
  (materialsScience core) holds:
  - identity: model_id, category, model_type (baseline / correction / replacement), baseline_model;
  - the regime number, as an EquationDefinition ref;
  - regime bands (min, max, classification);
  - activation start / full;
  - required inputs and outputs;
  - **threshold_type** ∈ {calculated-crossover, representative-property, engineering-heuristic};
  - validation_status (heuristic → literature → measured);
  - basis / source.

  It follows the registry schema in Dustin's §13, stored as rows, not YAML.
- **D-mrg-9: activation selects; it does not blend.** The log-smoothstep a(Π) = 3u² − 2u³ ranks and escalates models.
  - Additive mechanisms (P_DC + P_skin + P_prox + core terms) are summed.
  - Alternative models of the same phenomenon are never averaged unless that interpolation has been validated.
  - An a(Π) above the escalation level requests the successor model or the solver (via the mpe resolver, D-mrg-5),
    or names the gap.

**Thresholds and values**
- **D-mrg-10: thresholds carry their type.** Calculated crossovers (f_cross, the reluctance weight) are exact within
  their model. Representative properties (λ_e = 39 nm, A_ex, K, B_s by material class) are inputs that need an open
  source before they are stored as values; until then they are marked representative-unsourced. Engineering
  heuristics (band edges) are knobs. Experiments replace heuristics progressively.
- **D-mrg-11: sensitivity is computed numerically from the card itself.** It uses log finite differences around the
  design point (step ±1 %, checked against ±2 %). Closed-form values (the solenoid F ∝ N²I²A/g², the reluctance-
  weighted S_g = −2w_g) are cross-checks.
  - The first use is ranking manufacturing improvements: gap, fill, wall, lamination against material changes.
  - Sobol or global methods come later, for the coupled models.

**Scope**
- **D-mrg-12: the activation matrix columns are OUR levels (D-mfl-12).** They are FDM, resin, bladed FDM and the
  explored wax-mould casting, plus the material scale of the core and magnet materials, evaluated separately.
  - Microfab and nano columns stay in the registry for MATERIALS: bonded hexaferrite particle size, carbonyl iron and
    magnetite powders, and any PVD copper go through the micromagnetic, superparamagnetic and Mayadas–Shatzkes
    checks.
  - They are not manufacturing levels to build.
  - A large FDM motor with a nanoparticle core still gets the nano material checks.
- **D-mrg-13: solver accuracy targets are a third, independent axis.**
  - S0 ±20 %, S1 ±10 %, S2 ±5 %, S3 ±2 %, S4 ±1 %, S5 < 1 %: numerical error against a reference solution, not against
    hardware.
  - This is distinct from the engine tier T0–T3 (the cost a resolver ranks on) and from graded confidence AP1–AP9
    (accountability).
  - A study states its target. A sweep runs at S0–S1, and only shortlisted designs escalate.
- **D-mrg-14: frame of reference.** Every frequency in a regime number is evaluated in the frame of the affected part:
  - rotor back iron in a synchronous PM motor sees DC;
  - SRM stator steel sees the phase pulse rate;
  - harmonics are taken at their local temporal frequency, not their spatial order.

### Motor regime numbers to build first (mrg-1), from the framework

| Regime number | Type | Bands / activation |
|---|---|---|
| r_w / δ (skin), with R_AC/R_DC ≈ 1 + Π⁴/48 for Π < 1 | calculated + heuristic bands | 0.25 / 0.5 / 1 / 2 / 5 |
| P_prox / P_DC, with P/l = π d⁴ ω² B² / (128 ρ) | calculated, B from the card's field | 0.01 / 0.05 / 0.1 / 0.3 / 1 |
| R_gap / R_core = g μ_r / l_c and the weight w_g | calculated | the weight itself; it sets S_g and S_μ |
| B / B_s and \|1 − μ_diff / μ_sec\| from the B-H row | representative + heuristic | 0.3 / 0.6 / 0.8 / 0.95; 0.05 / 0.2 / 0.5 |
| t / 2δ_core and f_cross = 6 ρ W_h / (π² B² t²) | calculated (W_h needs a source) | 0.1 / 0.5 / 1 / 3 |
| α ΔT, Biot, Fourier (pulsed) | calculated / heuristic | 1 / 5 / 10 / 20 %; 0.01 / 0.1 / 1 / 10 |
| g / w_p (fringing), L / 2r (solenoid), active copper fraction | calculated / heuristic | as tabled |
| k_w1 and copper loss ∝ 1 / k_w1²; field THD and per-harmonic eddy ratio | calculated | as tabled |
| σ_position / d_wire against the level's ManufacturingLimit | heuristic | 0.01 / 0.05 / 0.1 / 0.25 / 0.5 |
| Winding tension σ_w / σ_y | heuristic (σ_y needs a source) | 0.05 / 0.15 / 0.3 / 0.6 |
| Electron Kn, MS α, KV / kT, ωτ, D / l_ex | calculated (inputs need sources) | material checks only (D-mrg-12) |

## 5. Slices

- **mrg-0: DONE 2026-12-13** (framework f2439914).
  - The SRM card computes eddy penetration and current rise, ends its curve at the lowest edge and reports
    `validity_edges`.
  - Two equation rows: eq-axf-penetration-frequency and eq-axf-flat-top-speed.
  - Results: solid steel is valid to 0.143 rev/s; 0.5 mm laminations move the edge to 4.0 rev/s (current rise).
- **mrg-1 + mrg-1b: DONE 2026-12-13** (framework merge; branch econ/mrg1-20261213).

  **The module.** New module `model_regimes`, threaded into the boot tables (module_loading, app_taxonomy,
  feature_imports, polariServer seed pairs; the first boot proved it is needed).
  - 13 regime equations and 11 PhysicsModelApplicability rows.
  - `model-regime-check`; the selftest reproduces the framework's worked values (18/18).

  **The motor check.** `motors-axf-regime-check` builds the inputs in each part's frame:
  - v1909: skin 0.013 and proximity 0.004 are negligible; saturation → FEM already applied.
  - SRM: eddy diffusion sits at its edge (Π 1.00, the curve is cut there); the core carries 10 % of the reluctance.
  - Winding position stays not evaluated until mrg-2.

  **Sensitivities.** `motors-axf-sensitivity` uses central log differences, and is checked against the closed forms
  S_h 0.5, S_fill 0.5 and S_T 0.91. Holding torque, per 1 %:

  | Lever | v1909 (coreless PM) | SRM (step 5 %) |
  |---|---|---|
  | Stator plate thickness | −0.70 | — |
  | Tooth height | — | +1.31 |
  | Cooling h | +0.50 | +0.99 |
  | Fill | +0.48 | +0.97 |
  | Magnet thickness | +0.33 | — |
  | Back disc | +0.25 | +0.24 |
  | **Air gap** | **−0.24** | **−0.95** |
  | Steel μ_r | — | +0.13 (but −1.0 on the eddy speed edge) |
  | Winding limit (not a lever we pull) | +0.91 | +1.82 |

  **Reading:**
  - Gap precision is worth about 4× more on the SRM than on the coreless PM.
  - On the SRM a better steel grade buys little, because the gap dominates the reluctance. Laminations, not grade,
    set its speed.
  - Fill and cooling pay on both motors.
  - Thinner printed coil plates (resin / bladed) are the top manufacturing lever for the coreless PM.

- **mrg-1:** `PhysicsModelApplicability` rows (D-mrg-8) and regime-number EquationDefinition rows for the first
  table above, plus a `model-regime-check` analysis over any motor card (PM and SRM first).
  - Output per model: Π, its band, a(Π), and the successor or gap.
  - Also the contribution weights where the card has the breakdown, and the needed linearity / time mode.
- **mrg-1b:** a `model-sensitivity` analysis: numeric log-sensitivities of the card outputs (torque, copper loss,
  rated current) to gap, fill, wall, wire diameter, steel μ and lamination. This ranks manufacturing improvements
  (D-mrg-11).
- **mrg-2:** manufacturing inputs.
  - Gap tolerance and fill come from ManufacturingLimit rows of the FDM / bladed-FDM / resin levels (arc mfl, D-mfl-12).
  - Cards become bands when tol/g > 0.1. Undetermined limits give an unknown regime.
- **mrg-2: DONE 2026-12-13** (branch econ/mrg2-20261213). `motors-axf-level-bands`.

  **Limits** (mech ManufacturingLimit `dimensional_tol_mm`):
  - FDM 0.15–0.20 mm and resin 0.05 mm, cited from Abbasi et al., Applied Sciences 15(4) 2245 (2025, open access;
    50 mm cubes, Ultimaker S3 and a laser-SLA Form 3, which is not MSLA).
  - Bladed FDM (P2) stays **undetermined** until the coupon test measures it.

  **Method:** the card is re-run at gap − t and gap + t; t/g is the `manufacturing.gap_tolerance` regime. s/d is
  checked with s = t, a proxy that holds for pocketed or grooved formers only.

  | Design | Level | t/g | Torque band | Winding s/d |
  |---|---|---|---|---|
  | v1909 (gap 1.0 mm, 0.2 mm wire) | FDM | 0.20 | 0.0832–0.0924 N·m (10.4 %) | 1.0: poor control |
  | v1909 | resin | 0.05 | 0.0865–0.0888 N·m (2.6 %; first order 2.4 %) | 0.25: packing concerns |
  | SRM (gap 0.5 mm) | FDM | 0.40 | 0.0193–0.0428 N·m (87 %) | 0.39 |
  | SRM | resin | 0.10 | 0.0246–0.0298 N·m (19 %) | 0.10: controlled |
  | Either | bladed FDM | unknown | no band | not evaluated |

  **Reading:**
  - An FDM-printed SRM gap cannot be relied on: its torque spans about 2×.
  - Resin brings it to ±10 %.
  - For fine wire (0.2 mm), even resin pockets cannot place turns; scramble winding is what is really happening there.
  - Assumptions: both gaps move together (worst case); no stack-up of several parts (T-tier work); a range limit is
    taken at its high end.

- **D-mrg-15 (Dustin 2026-12-13): no in-person bladed-FDM test.** "There is no way I will be able to do the blade
  FDM in person test."
  - P2's tolerance stays `undetermined`: no band and an unknown regime.
  - It can only become known by measurement elsewhere (someone with the setup, or a published open measurement) or
    by an mfl-2 process model, entered with basis `derived` and labelled as such. No guessed number.
  - Until then the designs are judged at P1: FDM or resin.

- **mrg-3a: DONE 2026-12-13** (branch econ/mrg3-20261213): the laminated-steel SRM.

  **Stacked steel model.** `BHCurve(stack=k)` with flux along the sheets: B = k B_steel + (1 − k) μ0 H.
  - For the Frohlich curve this is exact: J_s and μ_ri − 1 scale by k.
  - The M400 table is transformed point by point.
  - Both NL engines pass a region's `stack`.

  **Sheet orientation.** The sheets have a RADIAL normal, so all in-plane flux runs along them: a tape-wound back
  ring, and radially stacked tooth and segment strip packs. The tooth-to-ring butt joint is not modelled.

  **Eddy loss.** The card now carries the classical loss π²B²f²t²/6ρ as an upper bound. Hysteresis is still not
  modelled.

  | Design | Stacking factor (knob) | Torque | Eddy edge | Card ends at |
  |---|---|---|---|---|
  | Solid mild steel | 1 | 0.0269 N·m | 0.14 rev/s | eddy, 0.14 rev/s |
  | 0.5 mm mild steel | 0.90 | 0.0265 N·m | 120 rev/s | flat-top current, 4.08 rev/s |
  | 0.25 mm mild shim | 0.85 | 0.0262 N·m | 482 rev/s | flat-top current, 4.11 rev/s |
  | 0.5 mm M400-50A (commercial) | 0.95 | 0.0301 N·m | 96 rev/s | flat-top current, 3.70 rev/s |

  **Reading:**
  - Ordinary 0.5 mm low-carbon sheet (open) is enough: it widens the valid range 29×.
  - Thinner shim or electrical steel buys nothing until the next edge moves. That edge is the L/R current rise, so
    the next successor is the SRM current-waveform simulation (mrg-3b).

- **D-mrg-16 (Dustin 2026-12-13): cool by conduction to fins and a fan, not by a hotter limit.**
  Dustin: "Is there a non-conductive and non-magnetic aluminium...", then "likely epoxy or sol-gel filled with
  alumina powder".

  **Materials:**
  - **In the field:** windings and formers are potted in **alumina-filled epoxy**, or **alumina-filled sol-gel** where
    thin. Both are electrically insulating, with no eddy currents.
  - **Outside the field:** aluminium frame and fins, with a fan. A metal part near the field is slotted or laminated.

  **Fan failure:** the fan is a wear part. A temperature sensor cuts the current back to the still-air rating (the
  ≥ 1 week continuous rule).

  **Next (mrg-3t), the thermal network:** winding → potting → former → frame → fins (fin efficiency) → fan air (h
  from airflow). It replaces the single lumped h, with each layer's material as a row. Then the variants: fan,
  larger diameter, two stages, M400.

  **Caveats to model:**
  - Conductivity rises steeply with filler loading, and so does viscosity: vacuum degassing (the vacuum-pump
    dependency) and pressure filling.
  - Sol-gel shrinks and cracks in thick sections (thin layers only), and is porous unless densified.
  - Epoxy cure exotherm and glass transition: fine at our temperatures, but checked.
  - Every conductivity value must be cited from an open source, or stays unknown.

- **mrg-3t: DONE 2026-12-13** (D-mrg-16): a thermal network for the axial-flux cards. Dustin: "Let's try all 3 and
  see how far we can go with each."

  **Code.** `motors/custom/axf_thermal.py`. A design opts in with `thermal_path`: potting, former or plate, bond,
  fin sink and fan air speed.

  **Sources.** Conductivities are cited from open sources (`MOTOR_THERMAL_CONDUCTIVITY_SOURCES.md`).

  | Material | k, W/m·K | Source |
  |---|---|---|
  | Alumina | 26 | Wikipedia / NBS |
  | AlN | 120 | Kim 2022, high-oxygen local powder; 157–168 when well made |
  | Alumina-epoxy | 0.98 at 31 vol %, 1.51 at 55 vol % | CC BY papers |
  | AlN-epoxy | 6.83 at 52 vol % | CC BY paper |
  | PLA | 0.182 | |
  | Epoxy | 0.3 | |
  | Low-carbon steel | 52 | proxy: 1045 |
  | Electrical steel, in-plane | 21 | licence flagged |
  | Al 6061 | 154 | NIST |
  | Air | NBS tables | |

  **Constraints:**
  - Ceramics can't be fired around copper (they fire at 1500–1800 °C; copper melts at 1085 °C). So ceramics are
    pre-made formers, plates and spreaders, and a castable filled epoxy fills the winding.
  - **Undensified sol-gel is an insulator** (xerogel 0.05–0.15 W/m·K): thin electrical coats only, never the heat
    path.

  **Results** (50 °C winding limit; Al fins 15 mm / 1.5 mm / 5 mm pitch, fan 3 m/s). Torque in N·m; the fan-failed
  current is for the derate guard.

  | Cooling | v1909 PM | Laminated SRM (0.5 mm) |
  |---|---|---|
  | Old lumped card | 0.088 (optimistic) | 0.0265 (optimistic) |
  | Unpotted, PLA, no fins | 0.056 | 0.009 |
  | Unpotted, PLA, fins + fan | 0.056 | 0.026 |
  | Alumina-epoxy 55 % (potting + former/plate) | 0.105 | 0.171 |
  | Alumina ceramic former/plate + alumina-epoxy | 0.124 | 0.182 |
  | AlN ceramic former/plate + AlN-epoxy | **0.204** | **0.199** |
  | At 35 °C (10 °C above room): AlN | 0.132 | 0.086 |
  | Fan failed, AlN (50 °C) | 0.315 A of 0.459 | 2.66 A of 4.20 |

  **Reading:**
  - Potting the winding is the single biggest step: air inside the coil was the dominant resistance.
  - For the SRM all three materials land close together. The fin sink then dominates (0.56 of 0.63 K/W), so bigger
    fins or more air come next.
  - For the coreless PM the plate material matters. AlN is about 2× alumina because heat must cross the plate to the
    rim.
  - SRM saturation stays mild (0.93) at 4.2 A.
  - At about 40 W of copper loss for about 5 W of shaft power at 4 rev/s, efficiency at low speed is poor. That is
    torque bought with heat.
  - Not modelled (conservative): air movement in the gap, SRM slot faces, radiation.
  - The PM's radial and axial paths are combined in parallel from the hot spot, which is an approximation.

- **mrg-3b: DONE 2026-12-13**: the SRM current-waveform simulation (`motors/custom/axf_srm_waveform.py`, card
  `curve_model: waveform`).

  **Model:**
  - psi(θ, i) comes from the FEM aligned and unaligned curves with the idealised trapezoidal overlap profile. Fringing
    is not modelled.
  - Asymmetric half bridge at ±V_bus, with an average-model current regulator.
  - Angles are searched per speed, and I_ref is sized so RMS copper loss fits the thermal allowance.

  **Eddy loss:** now estimated from the FEM region-mean B, with the peak-B upper bound kept beside it. Eddy heat
  shares the thermal budget, and the curve ends at a new **thermal edge** where eddy loss alone uses it.

  **Checks:** slow conduction reproduces the co-energy torque (0.0262 vs 0.0265); energy balances within 0.2–1 %.

  **Results, 0.5 mm laminated mild steel, 24 V:**

  | Cooling | Standstill | 15 rev/s | 30 | 45 | 60 | Curve ends |
  |---|---|---|---|---|---|---|
  | Still air (5 W) | 0.024 N·m | 0.024 | 0.021 | 0.017 (4.9 W) | 0.012 | ~73–85 rev/s (thermal) |
  | AlN + fins + fan (40 W) | 0.18 N·m | 0.17 (16 W) | 0.14 (27 W) | 0.10 (29 W) | 0.077 (29 W) | ~90 rev/s (thermal) |
  | 0.25 mm shim, AlN path | 0.18 N·m | | | | 0.087 (33 W) | ~181 rev/s (thermal) |

  **Reading:**
  - The flat-top edge at 4 rev/s was the model's limit, not the motor's: torque holds to tens of rev/s.
  - At higher current the 24 V bus limits how fast the current builds, so torque falls sooner. Bus voltage is the
    next lever.
  - At high speed steel eddy loss takes the heat budget: thinner sheet extends the curve.

- **mrg-3:** successors in order of value.
  - Laminated-steel SRM design rows: a manufacturing route for sheet stacks.
  - AC resistance (Dowell).
  - SRM current-waveform simulation.
  - Transient eddy FEM: an mpe engine gap.

## mrg-3v / 3h / 3s: variants, hysteresis, silicon-steel grades (2026-12-13)

**Dustin's asks:**
- "we do not want to be eliminating these variants ... potting and fins vs not, ... different materials and sheet
  depth".
- "Hysteresis losses are something we want to account for".
- On silicon steel: "it seems viable for local production but difficult so we track it as another option".

**Built:**
- **mrg-3v (fw 5128bd4c):** MotorVariantAxis rows give each axis's options as params patches, with availability and
  source. MotorVariantRun keeps one row per combination. Analysis: motors-axf-variant-sweep.
  - Statuses: ok, **bound** (a loss term unknown, so the numbers are UPPER bounds), unknown, refused. Nothing is
    dropped.
  - **Deltas:** each option against the axis default, with every other axis held equal (paired runs), as the
    median / min / max % change in torque and peak power. The spread is the interaction: for example on the PM
    motor, fins + fan add +0.2 % on an unpotted PLA coil but up to +148 % once potted.
- **mrg-3h:** materialsScience/engines/steel_losses.py adds the hysteresis term k_h f B^alpha per grade, open
  sources only. The SRM card adds it to the eddy estimate, the thermal budget and the thermal end (eddy a f^2 plus
  hysteresis b f equals the allowance).
  - M400-50A: Bertotti fit to the pyleecan loss data (Apache-2.0), RMS 7 %.
  - ~3 % Si NO: M270-35A K_h from Wang 2025 SuST (CC BY 4.0).
  - Low-carbon steel, pure iron, 1 % Si, 6.5 % Si: **unknown**. The NETL 6.5 % datasheet licence is unclear, so it
    is not used. Those runs are "bound".
  - As-rolled (no final anneal) multiplies hysteresis by 2.0 (Lopez-Granados 2022 Metals, CC BY 4.0).
- **mrg-3s:** steel axis grades: mild, pure iron, 1 % Si, 3 % Si NO, M400, 6.5 % Si (CVD), grain-oriented (UNKNOWN:
  needs an anisotropic model), salvaged (UNKNOWN). Plus an anneal axis. Grade curves are Frohlich MODELs:
  - J_s cited (Sgobba CERN CC BY 3.0; Hiratani 2018 CC BY measured 1.79 T at 6.5 %; 1 % Si interpolated).
  - Resistivity from US 5,643,370 (expired full term) rho = 9.2 + 12.2 Si (uOhm cm).
  - mu_ri assumed (1000) or quoted (2000 for NO Si steel).
  - The difficulty column is Dustin's estimate from a screenshot, not a cited source.
  - Sources: MOTOR_STEEL_GRADE_SOURCES.md.
- **Licence notes from the source search:** US 5,308,411 and US 5,116,436 lapsed early for fees, so they are not
  full-term expired; US 12,451,737 is ACTIVE (its measured data only, recorded, not used in the model). The Ma 2023
  resistivities look formula-generated.

**Grade result** (AlN potting + former, fins + fan, 0.5 mm sheet, 24 V, waveform model):

| Steel | Status | Holding N*m | Peak W @ rev/s | Curve ends rev/s |
|---|---|---|---|---|
| mild (~0 % Si) | bound | 0.199 | 28.8 @ 33 | 88 |
| pure iron | bound | 0.199 | 28.0 @ 41 | 83 |
| 1 % Si | bound | 0.198 | 31.8 @ 74 | 119 |
| 3 % Si NO, annealed | ok | 0.217 | 34.9 @ 86 | 137 |
| 3 % Si NO, as rolled | ok | 0.217 | 28.0 @ 59 | 119 |
| M400-50A, annealed | ok | 0.209 | 30.1 @ 72 | 96 |
| 6.5 % Si | bound | 0.215 | 35.3 @ 84 | 223 |
| grain-oriented | unknown | - | - | - |
| salvaged | unknown | - | - | - |

"bound" rows omit hysteresis: real values are lower.

**Next:** open hysteresis data for low-carbon steel and pure iron (or a measured loop: a low-tech test-plan row, as
axf-3), an anisotropic B-H model for grain-oriented steel, and the PM card's stator-iron hysteresis.
