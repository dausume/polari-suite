# Magnetic class catalogue + motor part materials + composite compatibility (arc mcl)

## 1. Ask

Dustin, 2026-12-07: "build a catalog of different kinds of materials and magnetic behavior categorizations that are
needed for different parts of a motor. We also need to account for compatibility of different kinds of materials for
being composited, like compositing metals together that are ferrimagnetic and ferromagnetic for tuning magnetic field
amplification."

## 2. Reused, not duplicated

- **MagneticMaterialOption:** 33 options, the material catalogue.
- **MaterialUseRole:** 10 roles.
- **composition.custom.part_roles:** the active roles (moving, colliding, field-inert, flux-carrying,
  torque-magnet-active, current-carrying ...) and their property checks; `role_viability` is called as is.
- **MaterialInteraction:** galvanic pairs, read if present.
- **MotorKindDefinition:** arc mcd; slots name the kinds they occur in.

## 3. Built (magnetics module, all rows seeded)

| Row | Count | What |
|---|---|---|
| `MagneticBehaviourClass` | 12 | Ordering: dia / para / ferro / ferri / antiferro / superpara. Coercivity: soft (<1 kA/m) / semi-hard / hard (>10 kA/m), both bounds knobs. Conduction: conductor (≥1e5 S/m) / resistive / insulator (≤1e-6), knobs. |
| `MaterialMagneticProfile` | 33 | Ordering per option (textbook class). Curie temperature cited from Wikipedia "Curie temperature" (CC BY-SA, fetched 2026-12-07) where stated; else undetermined (a gap). Coercivity and conduction classes are DERIVED from h_c and sigma, never stored. |
| `MotorPartSlot` | 16 | Stator core, rotor core, PM, plunger, solenoid frame, winding, insulation, shaft, magnet carrier, retention sleeve, bore liner, flux barrier, flux shunt, housing, bearing, pinion. Each lists its allowed classes, active roles and motor kinds. |
| `MagneticCompositeRule` | 13 | Pairs of ordering classes: coupling scale, what it tunes, effective rule, process hazards, default verdict. |

**Engine `magnetics/custom/magnetic_composite.py`:**
- `classes_of`
- `hs_bounds`: Hashin–Shtrikman 1962
- `composite_check`:
  - the rule;
  - HS μ bounds;
  - volume-average saturation;
  - percolation ~0.16 (Scher & Zallen 1970);
  - Curie cap with a 50 K margin (knob);
  - the exchange-spring condition for hard + soft (Kneller & Hawig 1991);
  - a galvanic lookup, or a gap.
- `part_materials`: the class screen plus `role_viability`.
- `material_class_table`

**Analyses and solutions:**
- `magnetics-composite-check`, `magnetics-motor-part-materials`, `magnetics-material-classes`;
- `magnetics-run-*`.

**Selftest:** `magnetic_class_selftest` 34/34 (HS hand values 2.60796 / 264.984 for μ 1/1000 at 35 %; saturation
1.64 T).

## 4. Physics carried with every verdict

Compositing does not AMPLIFY beyond the constituents:
- the effective μ is within the HS bounds;
- saturation is the volume average.

**Ferro + ferri** is a soft magnetic composite. It tunes eddy loss against μ against saturation. Hazards:
- Fe + Fe3O4 → wüstite above ~570 °C (Darken & Gurry 1945);
- iron oxidises in air during firing.

**Hard + soft** gains (BH)max only when exchange-coupled at the ~10 nm scale. Coarser mixtures LOWER the coercivity.

## 5. Open

- **CONFLICT for Dustin:** the shared `field-inert` role caps σ at 1e3 S/m, so it refuses the brass bore liner. The
  solenoid's own eddy analysis gives a 15 µs time constant against a 16.6 ms stroke, so it is harmless there.
  Options:
  - (a) make the field-inert σ limit frequency-aware (eddy time constant vs the part's field-change time);
  - (b) a per-slot override with a reason;
  - (c) leave it.
- **Curie temperatures not found on the fetched pages:** NiZn / MnZn (composition-dependent), Fe16N2, MnAl-τ,
  electrical steel.
- **Galvanic pairs:** no MaterialInteraction galvanic rows exist yet. Iron + brass reports a gap.
- **Binder temperature limits** (wax, PLA, geopolymer) are not in the composite check; reported as a gap.
- **Antiferromagnetic and superparamagnetic** are classes only; no options use them yet.

## 6. Every category (Dustin 2026-12-07: "antiferromagnetic and all other magnetic material categorizations need done as well")

**Eight axes, 58 `MagneticBehaviourClass` rows,** named `<axis>:<value>`:

| Axis | Values |
|---|---|
| ordering / response (11) | diamagnetic, superconducting, paramagnetic, ferromagnetic, ferrimagnetic, antiferromagnetic, canted-antiferromagnetic, altermagnetic, helimagnetic, spin-glass, superparamagnetic |
| coercivity | soft, semi-hard, hard, n/a |
| conduction | conductor, resistive, insulator |
| anisotropy | uniaxial, cubic, shape, stress-, field-induced, exchange-interface, random-averaged, n/a |
| alignment | aligned, isotropic, n/a |
| microstructure | single-crystal ... colloid, wire (12) |
| functional | magnetostrictive, giant-magnetostrictive, magnetocaloric, magnetoresistive, Hall, magnetoelectric, magneto-optic, magnetic shape memory, metamagnetic, spin-reorientation, flux-pinning |
| mechanism | core / Landau / perfect diamagnetism; Curie / Pauli / Van Vleck paramagnetism |

**Profiles:**
- The 33 options gain anisotropy, alignment, microstructure, effects and mechanism (textbook class; '' where the option
  row does not say, e.g. whether a sintered hexaferrite is an aligned grade).
- 13 REFERENCE profiles (no option), so that every ordering class has a cited example. Temperatures are cited from
  Wikipedia, fetched 2026-12-07:

| Material | Class | Temperature |
|---|---|---|
| Cr | antiferromagnetic | Néel 308 K (the Chromium page says paramagnetic above 38 °C) |
| NiO | antiferromagnetic | Néel 525 K |
| MnO | antiferromagnetic | Néel 116 K |
| CoO | antiferromagnetic | Néel 291 K |
| hematite | canted antiferromagnetic | Néel 948 K; Morin 250 K; reclassified as a g-wave altermagnet |
| MnTe | altermagnetic | 307 K |
| MnSi | helimagnetic | < 29 K |
| CuMn | spin glass | ~30 K |
| YBCO | superconducting | Tc 93 K |
| NbTi | superconducting | Tc ~10 K |
| Terfenol-D | ferrimagnetic, giant-magnetostrictive | 0.002 m/m; Curie not stated |
| Galfenol | magnetostrictive | Curie not stated |
| nano-magnetite | superparamagnetic | 3–50 nm |

RuO₂ is left out: refuted as an altermagnet.

**Composite rules:** all 66 ordering pairs.
- The 13 explicit rules win.
- The rest are generated from group templates (inert / ordered / weak-net / compensated / frustrated / nano /
  superconducting).
- New verdicts: `conditional-cryogenic`, `not-useful-in-bulk`.

**Engine additions:**
- composite above the Néel temperature: the phase is paramagnetic there;
- superconductor at or above Tc: incompatible at that temperature;
- aligned hard magnet: must be formed in an aligning field.

**New slots (5):**
- position-sensor-element (needs a Hall or magnetoresistive effect);
- sensor-pinning-layer (antiferro / altermagnet; exchange bias, Meiklejohn & Bean 1956): where an antiferromagnet
  does a job in a motor;
- magnetostrictive-driver;
- superconducting-winding;
- ferrofluid-seal.

**New motor kind:** `magnetostrictive-actuator`; force principle and moving element `rod` added.

**Honest empties:**
- no magnetics option is antiferromagnetic, superconducting, Hall or magnetoresistive, so those slots list no viable
  material;
- adding sensor / AFM / HTS options is a separate catalogue step.

**Tests:** magnetic_class_selftest 46/46; magnetics suites 51 / 25 / 16 / 23 / 24; motor_card_selftest 22/22.

## 7. Field-inert made timing-aware (Dustin 2026-12-08: "go with your recommendation")

**`composition.custom.part_roles`** (additive):
- **Setting:** `EDDY_TIME_RATIO_MAX = 0.1` (KNOB).
- **Function `eddy_tau_s(sigma, t, r=None, mu_r=1)`:**
  - thin tube: μ0σtr/2 (L/R of a shell);
  - plate: μ0μrσd²/π² (slowest diffusion mode).
- **`role_viability(..., timing=None)`:**
  - a field-inert σ FAIL becomes a pass only when the timing evidence (field_change_time_s plus either eddy_tau_s or
    the wall geometry, from `timing` or the part row) gives τ ≤ 0.1 × t_change;
  - without evidence the 1e3 S/m cap stands;
  - μ and remanence are never affected.
- **Analysis `magnetics-motor-part-materials`:** gains field_change_time_s, wall_thickness_m, wall_radius_m and
  eddy_tau_s.
- **Brass liner (0.45 mm wall at 3.275 mm radius, σ 1.5e7):**
  - τ = 13.9 µs; against the 16.6 ms stroke, ratio 8.4e-4: passes;
  - the same wall under a 0.1 ms field change: ratio 0.139: fails.
- **Boot:** a new upsert pass `[MclSolutionSeed]` converges the mcl and mcd SolutionDefinition rows, so new parameters
  reach live graphs.
- **Still stale live:** AnalysisDefinition rows were seeded is_prior False, so their params_json documentation is not
  converged. The runnable solution graph is.
- **Tests:**
  - magnetic_class_selftest 49/49;
  - composition 75/75, motors 331/331, motor_card 22/22, magnetics 51/51 and material_core 23/23;
  - mech material 53/53, route 50/50, feasibility 50/50.
