# Hand-buildable clocks: complete assemblies with jigs (arc cjg)

Status: PLANNED 2026-12-22. Parent arcs: srf (solenoid refinement), sic (impulse clock), swa (winding assembly),
jgn (jig_generation), as-1..3 (clock-assembly-m0).

## 0. Dustin, 2026-12-22 (verbatim)

> What's next? Do we have a viable build that can be done by hand for the Levesque clock?
> solenoid clock as well
> we want complete assemblies with jigs

"Levesque" = the Lavet clock stepper (speech-to-text).

## 1. Where each clock stands (2026-12-22)

### Lavet clock at 3.5 V (exp:lavet-clock-3v5)
- lav-1 (192 designs) put the cast geopolymer stator and bonded rotor at the top. These are the M0 castings, and
  mag-16 (motors.custom.motor_fatigue) already fails them. lav-1 had no life gate.
- Fatigue on the M0 part geometry, 10 y (required SF 4.0):

  | Part | Material | SF | Passes |
  |---|---|---|---|
  | stator | cast geopolymer ferrite | 1.48 (2.25 at 1 week) | no |
  | stator | fired ferrite ceramic | 36.9 | yes |
  | stator | electrical steel | 466 | yes |
  | rotor | bonded hexaferrite geopolymer | 0.63 | no |
  | rotor | sintered hexaferrite | 19.1 | yes |
  | pinion | plain geopolymer | 0.39 | no |
  | pinion | fired ceramic | 6.1 | yes |
  | index | every material except steel | 0.02–0.32 | no |
  | index | electrical steel | 4.02 | yes, barely |

  The stress comes from the mag-15 5 N handling load on the 2-D plate idealisation, not from the measured duty.
- lav-2 adds the part-life gate and the fired-ferrite stator option (288 designs). Results: §5.
- Hand-buildable candidates from lav-1, before the rerun. Both are steel stator, sintered rotor, AWG 40 and a
  0.2 mm notch, and both pass all 8 corners:
  - 0e3ef1c789: 12 mm traverse, 1 mm build, 1017 turns, 76 Ω, 46 mA, load margin 9.2;
  - 54bf93be21: 6 mm traverse, 504 turns, 92 mA (only 8 % under the 0.1 A ceiling).
- Still owed: the rotor-dynamics review (shortest pulse, overshoot), plus frame, dial and motion work, which are
  absent from clock-assembly-m0.

### Solenoid minute-impulse clock at 3.5 V
- Not viable as specified.
  - The direct 6 mm tick fails all 64 designs.
  - With the 4:1 lever (1.5 mm stroke), 5 of 32 designs pull in at the light load only (0.0076 N at the plunger), at
    60 mA and 4.7 mJ per tick.
  - Every design fails the 0.08 N upper load. That load is a knob (0.02 N ×4), not derived.
- The deciding work is sic-2, the pawl / ratchet / click model. It replaces the load and return-spring knobs with
  derived numbers.
- Springs: no spring design code exists yet (the mech_springs plan is in SOLENOID_REFINEMENT_PLAN).
- sic-1 part rows are not built.

## 2. What "complete assembly with jigs" means here (from existing rules)

- **Tree:** the same tree form as the shelf and swa assemblies (units / base / place / preload). Each jig adds exactly
  one fit step before the step it aligns and one remove step after it (nut-jig-rule, 2026-11-30).
- **Jig form:** one rigid solid with straight fences. It registers on external surfaces, never through holes that need
  fastening. Its fit and lift-off paths must sweep with zero interference.
- **Mounting:** every jig clamps to a table or stand (JigMountInterface) and declares how (jgn work supports).
- **Routes:** every jig strategy row has a hand_route and a machine_route (D-plw-12). The coverage check lists any gaps.
- **Parts:** parts are parametric generators reused across designs (reusable-generated-geometry). No part physics is
  written inline (part-math-models).
- **Proof:** the proof is a watchable, physics-proven assembly in a live Polari page (mech-wrapup-goals A,
  verify-in-live-polari). It is simulated only: no hardware.

## 3. Lavet clock: parts and jigs

| Part | Route (hand) | Jig / tool |
|---|---|---|
| printed spool on the square core | FDM print, smooth bore | J1 winding arbor: holds the spool on a hand crank or drill chuck, with a turn counter and a wire tension guide (wire_mechanics tension limit on PLA) |
| coil, AWG 40, ~1000 turns | hand-wound, smooth contact | J1; lead anchor + exit clips |
| stator: steel laminations or a fired ferrite plate | steel: cut / drill from sheet with a template; ferrite: cast in a printed mould, then kiln-fired | J2a lamination cut + drill template (registers on the sheet edge); J2b casting mould (a tool, not a jig: its shrink allowance needs a fired-shrinkage row) |
| rotor: bought sintered hexaferrite, diametric, 6 × 2 mm | bought (commercial-order; abundant oxide) | J3 press-fit fixture: rotor + pinion concentric on the arbor |
| pinion: fired ceramic or bought | fired / bought | J3 |
| air gap 0.8 mm + notch 0.2 mm | set at assembly | J4 gap shim gauge: go / no-go faces for the base gap and the notch side |
| frame plates + pillars (ABSENT today) | FDM or plywood; bushings | J5 plate drilling and alignment jig: arbor centres from the solved train |
| train wheels, hands (exist in clock-assembly-m0) | fired ceramic / geopolymer (hands: fatigue still to check) | J6 hand-setting fixture (12:00 datum) |
| dial, motion work 12:1, hour hand (ABSENT) | FDM / plywood | J5 |

## 4. Solenoid impulse clock: parts and jigs (after sic-2)

- **Solenoid:** the 3.5 V lever-variant spool, wound with J1. The brass liner is inserted with a press jig. The plunger
  return spring is coiled on a mandrel jig (mech_springs) or bought.
- **Lever 4:1:** the pivot pin is fitted in a plate jig.
- **60-tooth ratchet, drive pawl, backstop click, overrun lock:** sic-1 rows. A pawl / click alignment jig sets the
  engagement depth go / no-go.
- **Motion work, hands, frame, dial:** shared with the Lavet clock (the same generators).

## 5. lav-2 results

Run 2026-12-22: 288 designs, complete in 73 s (scratchpad mbs/runs-lavet2).
- **Rejected by part life: 192.** That covers every geopolymer stator and every bonded rotor.
- **Pass all 8 corners: 28.** Every one has a sintered rotor:
  - fired-ferrite stator: 24 (AWG 40: 12, AWG 42: 8, AWG 44: 4);
  - steel stator: 4 (AWG 40 only).
- Every passing design has the 0.2 mm notch.
- Hand-build picks. Both use AWG 40 (0.08 mm, the sturdiest wire of the three), a sintered rotor and a 0.2 mm notch:

  | Row | Key | Stator | Coil | Current | Energy | Load margin | Why |
  |---|---|---|---|---|---|---|---|
  | clock-lavet-3v5-h1 | 0e3ef1c789 | bought electrical steel | 12 × 1 mm, 1017 turns, 76 Ω | 46 mA | 2.4 mJ/step (15 ms) | 9.2 | first build: fewest turns, no kiln |
  | clock-lavet-3v5-h2 | 85734514e5 | fired ferrite (local) | 12 × 3 mm, 3164 turns, 304 Ω | 11.5 mA | 0.60 mJ/step | 2.85 | local route: needs the cone 8–10 kiln firing |

- Every result is quasi-static: the pulse length is not validated.

## 6. Order (proposed; judgement-on-open-rulings: adopted unless Dustin changes it)

| Slice | Content |
|---|---|
| cjg-1 | lav-2 rerun (fatigue gate). Pick the hand-build Lavet design row (clock-lavet-3v5-h1) from it: steel or fired-ferrite stator, sintered rotor, AWG 40 |
| cjg-2 | Shared clock parts as generators: frame plates + pillars, dial, motion work 12:1, hour hand; check hand fatigue; train centres from solve_train |
| cjg-3 | Jig strategy rows in jig_generation (J1–J6, each with hand and machine routes and a mount interface) + generators |
| cjg-4 | Lavet assembly tree rows (fit / remove steps per jig); winding steps reuse the swa tree form (single smooth-wound spool) |
| cjg-5 | Proofs: fit / interference sweep, gap gauge, timekeeping proof with the new motor row, life per part |
| cjg-6 | Live page: assembly animation (Codex renders the wire tube; swa-5) |
| cjg-7 | Solenoid: sic-1 parts + sic-2 pawl model. Rerun the lever task against derived loads. Only if a design passes: its tree + jigs (cjg-3/4 reused) |

## 6. cjg-2/3 built (2026-12-22, framework 3195eba6 on motor-families-taxonomy, local)

Analysis `motors-clock-build` (motors.custom.clock_build / clock_build_solenoid, data motors.clock_build_data),
selftest motors.clock_build_selftest 24/24.

**Lavet (cjg-lavet-h1): every check passes (simulated / derived, nothing built).**
- Train (gears.clock_build_gear_seed): module 1.0 FDM, 10:50 / 10:60 / 10:60 / 10:100 -> seconds 1 rpm,
  minute 1/60; motion work 10:30 + 8:32 (8t shifted +0.5, wheel -0.5), both pairs CD 20 mm. solve_train exact.
- Layout: arbors searched at 15-degree steps, 1 mm clearance knob; plate 115 x 172 mm, worst clearance 0.04 mm.
- Motor: AWG 40, 12x3, 3164 turns, 304 ohm, 96 m wire, fired ferrite + bought sintered rotor; steps all 8 corners.
- Hands: minute + hour imbalance at the rotor 5.96e-8 N m vs the motor's worst 3.85e-6 (seconds hand counterweighted).
- Cell: 0.83-1.64 years at 15.6 ms, 1.59-3.08 at 7.8 ms (upper bound; pulse not validated).
- Winding: about 53 min by hand at one crank turn a second (knob), 5 min on a motor winder.
- Feasibility: one person viable once the stator firing is closed (shared kiln or bought stator); a microfactory
  can build all of it now.

**Solenoid (cjg-solenoid-h1): mechanics pass, solenoid design owed.**
- Ratchet: 60t at 48 mm tip; pitch 5.03 mm inside the 6 mm tick, 0.97 mm overtravel to the banking pin.
- Tick load: the hands at the plunger give 7.59 mN, at the task's low band of 7.6 mN (an independent cross-check).
- Feasibility: one person viable with home tools (no kiln).
- Solenoid: the cell-lever4 geometry run was paused at 6/32 for release 107 (checkpoint in scratchpad
  mbs/runs-cell-lever4). The early designs pull in cold but not at the hot thin-wire corner; where one works, the
  cell lasts an upper bound of 5.8-9.6 years. SOLENOID_PICK is None until the run resumes.

**Jigs: `jig-family:clock-build`, 11 JigStrategy rows (not-built).** Each has a hand route, a machine route and a
mount. Generators owed (cjg-4).

**Gaps:**
- PLA creep / fatigue rows; fired-ferrite shrinkage; notch fired tolerance.
- The pawl / click load model (sic-2); pivot friction.
- HC74 / HC00 / HC4040 / HC21 standing current; no cited step times.
