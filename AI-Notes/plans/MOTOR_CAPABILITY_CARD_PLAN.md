# Motor capability card (arc mcd)

**Dustin, 2026-12-07:**
- "let's go to defining electric motors in terms of the Joules of [energy] they can produce"
- "rotary would be joules per full rotation ... that way all units are 1 and it is easier to memorize"
- "we also should account for the step time"
- "let's go ahead and standardize these as core metrics for stepper motors when analyzing them. Can we also get data
  on standard NEMA stepper motors and maybe some other US sourced stepper motors ... as well as additional commercial
  sourced stepper motor options."

## 1. The card (core metrics, one operating point)

| Metric | Unit | Notes |
|---|---|---|
| Energy per actuation | J per step / stroke | the headline |
| Energy per unit | J per rotation (= 2π N·m) or J per metre (= N) | "per one"; 1 N·m = 6.28 J/rev |
| Step time, reset time | s | the reset is a solenoid's return; 0 for a stepper |
| Power during the step | W | E / step time |
| Max rate from motion | Hz | what the dynamics allow |
| Sustained rate | Hz | the lowest of motion / thermal / life / rating, and which one |
| Sustained power | W = J/s | |
| Efficiency | – | mechanical J out / electrical J in |
| Holding | N·m or N | static; does no work; reported apart |
| Life | h, actuations | |

Every value carries a basis (cited | graph-read | measured | derived | simulated | estimate | knob | undetermined)
and a source. Undetermined = −1 plus an entry in the gaps list; never filled in.

## 2. Built (2026-12-07, uncommitted)

- **Rows** (motors module, registered additively in motor_basis, feature_imports, polariServer and the manifest):
  - `MotorCapabilityCard`: derived, written by the analysis, never seeded.
  - `MotorCatalogEntry`: a commercial motor exactly as its datasheet states it. No ladder rung: MotorDesignDefinition
    would coerce an unknown rung to M0.
- **Engine** `motors/custom/motor_card.py`:
  - `stepper_card(entry)` from datasheet values:
    - energy per step = pull-out torque at the lowest listed speed × step angle; with no curve, holding × step,
      labelled an estimate;
    - step time = 1.854/ω_n (pendulum released at 90° electrical; ω_n² = N_r·T_h/J), a LOWER bound;
    - efficiency = copper-only, an UPPER bound;
    - sustained = the rated current taken as continuous (ASSUMED).
  - `explicit_card(...)` for actuators carded by their own analyses.
- **Analyses + solutions:** `motors-capability-card`, `motors-capability-cards-catalog`.
- **Seed:** `motor_card_seed.py`, riding MOTORS_SEED_PAIRS.
- **Selftest:** `motor_card_selftest` 15/15 (hand-computed fixture).

## 3. First cards

| | Solenoid viab-3spool-brass, 12 V | M0 Lavet clock stepper |
|---|---|---|
| E per actuation | 11.07 mJ (simulated) | ~3 µJ (estimate) |
| Per unit | 1.84 J/m (= N) | ~5 µJ/rev |
| Step / reset | 16.6 / 23.9 ms (simulated) | ~0.1 s (hand estimate) / 0 |
| Step power | 0.67 W | ~25 µW |
| Motion-limited / sustained rate | 14.8 /s / 0.25 /s (life) | gap / 1 /s (design rate) |
| Sustained power | 2.8 mW | ~3 µW |
| Efficiency | 1.7 % | gap |
| Holding | 19.8 N | gap |
| Life | 264 h (estimate) | gap |

Payloads are in the swa scratchpad `cards/`.

## 4. Commercial catalogue

Two datasheet surveys, all values with sources:
- US companies: Lin, Applied Motion, Anaheim Automation, Haydon Kerk, Kollmorgen, SLO-SYN, Portescap;
- other makers: LDO (incl. the Voron kit motors), StepperOnline, Oriental, Nanotec, Trinamic, MOONS', NMB.

They land in `motors/motor_catalog_data.py`. Country of manufacture is recorded only where the maker states it.

## 5. Open

- **Lavet time-domain model:** clock_sim is quasi-static. It is needed for M0's step time, max rate and efficiency.
- **Step time from the stepper dynamics sim** (`motors-stepper-simulation`) instead of the pendulum bound, once
  catalogue motors have Kt (holding / (√2 I) when "both phases energized" is stated).
- **A page** (class-rows-table of cards, sortable by J/step, J/rev, W, efficiency).

## 6. Catalogue landed + live (2026-12-07, backend12)

- **`motors/motor_catalog_data.py`:** 31 MotorCatalogEntry rows.
  - US-headquartered makers: 14 (Lin 2, Applied Motion 5, Anaheim 6, Haydon Kerk 1).
  - Other makers: 17 (LDO 2, Trinamic 4, Oriental 5, Nanotec 5, MOONS' 1).
  - Frames NEMA 8–34; 28 with published torque–speed curves.
  - New field `curve_current_a`: the current the curve was taken at, where the datasheet states it (Anaheim 23Y/34Y
    ran above rating). The efficiency uses it.
- **Datasheet copies:** `~/collab/motor-datasheets/{us,intl}` (not in the repo).
- **Not reached** (403; archive workarounds not used): Kollmorgen, SLO-SYN, Portescap, StepperOnline. NMB not
  tried.
- **Live:**
  - 31 catalogue rows seeded.
  - `motors-run-capability-cards-catalog` wrote 31 cards with 0 refused; `motors-run-capability-card` wrote the
    solenoid and M0 explicit cards.
  - 33 MotorCapabilityCard rows in total.
- **Range:**
  - energy per full step from 0.72 mJ (NEMA 8) to 278 mJ (NEMA 34);
  - NEMA 17 at 9–27 mJ/step (1.8–5.3 J/rev);
  - step-time lower bound 0.74–1.54 ms;
  - sustained power 4–253 W.
  - The cheap-spool solenoid (11 mJ/stroke) sits inside the NEMA 17 band per actuation, but at 16.6 ms and 2.8 mW
    sustained.
- **Gaps:**
  - life: no datasheet gives one;
  - the two LDO Voron motors and the HT08: no curve;
  - M0: 4 fields.
- **Suites:** motors_selftest 331/331; motor_card_selftest 15/15.

## 7. Motor kinds (Dustin 2026-12-07: categorise by how they produce their base mechanical drive and in what format)

- **Row `MotorKindDefinition`** (11 seeded), placed on fixed axes (`_shared.KIND_AXES`):
  - force_principle (reluctance / permanent-magnet / hybrid / Lorentz / induction / piezo / electrostatic);
  - flux_path: the direction flux crosses the working gap (radial / axial / transverse / claw-pole). Kept SEPARATE
    from the output: an axial-flux motor still gives torque;
  - output_motion and output_quantity (torque → J per rotation card, force → J per metre card);
  - commutation; moving_element.
- **Links:**
  - MotorCatalogEntry.motor_kind;
  - the card copies the kind's axes, and a card whose motion contradicts its kind is refused;
  - design topologies map through `TOPOLOGY_KIND`; the design rows are not edited.
- **Kinds:** hybrid-stepper, can-stack-pm-stepper, lavet-clock-stepper (M0), plunger-solenoid, switched-reluctance
  (M1), pm-synchronous (M2), axial-flux-reluctance (M3 first variant), axial-flux-pm, brushed-dc (M2b drill),
  voice-coil, induction.
- **Live (backend13):** 11 kinds; 33 cards regrouped:
  - 31 hybrid-stepper (hybrid, radial, rotary-stepping, torque);
  - 1 plunger-solenoid (reluctance, axial, linear-stroke, force);
  - 1 lavet (PM, radial, rotary-stepping, torque).
- **Tests:** motor_card_selftest 22/22; motors_selftest 331/331.
