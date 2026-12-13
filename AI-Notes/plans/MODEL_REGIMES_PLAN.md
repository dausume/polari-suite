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

## 5. Slices

- **mrg-0: DONE 2026-12-13** (framework f2439914).
  - The SRM card computes eddy penetration and current rise, ends its curve at the lowest edge and reports
    `validity_edges`.
  - Two equation rows: eq-axf-penetration-frequency and eq-axf-flat-top-speed.
  - Results: solid steel is valid to 0.143 rev/s; 0.5 mm laminations move the edge to 4.0 rev/s (current rise).
- **mrg-1:** `ModelValidityBoundary` rows and the regime-number rows for §2, plus a `model-regime-check` analysis over
  any card (PM and SRM first). Output: inside / near / outside per regime, the edge, the successor or gap, and the
  needed linearity / time mode.
- **mrg-2:** manufacturing inputs.
  - Gap tolerance and fill come from ManufacturingLimit rows of the FDM / bladed-FDM / resin levels (arc mfl, D-mfl-12).
  - Cards become bands when tol/g > 0.1. Undetermined limits give an unknown regime.
- **mrg-3:** successors in order of value.
  - Laminated-steel SRM design rows: a manufacturing route for sheet stacks.
  - AC resistance (Dowell).
  - SRM current-waveform simulation.
  - Transient eddy FEM: an mpe engine gap.
