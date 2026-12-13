# Mechanical axis specs (arc mas)

**Ask (Dustin 2026-12-12):** "I'd like to start on making it so we can start deriving the belts and pulleys to use by
defining the range of forces and loads that can be handled by them. I'd like to start being able to define abstract
schematics of linear rails and pulleys and belts meant to move particular things with particular ranges of forces,
and we match to models or geometries likely to match it or can be proven to work."

**Same message:** "We are allowed to have commercial for things that don't have viable alternatives, I think motors are
acceptable for now." Recorded as **D-mbl-7** in MECH_BELTS_RAILS_PLAN.md.

## 1. Where it sits

```
MechMotionSpec (ranges)  ->  MechAxisConcept (kinds, counts, layout)  ->  MechConceptElement (load envelope)
                                                                      ->  MechCandidateMatch (open row, status, proof test)
          later (mas-4)  ->  MechGantryDefinition + MechAxisDriveTrain (mgt)  ->  MechNetwork / schematic (mns / msc)
```

This layer sits above the existing gantry / drivetrain (mgt) and schematic (mns, msc) rows. It does not duplicate
them: a matched concept becomes their input in mas-4.

## 2. Rulings (adopted by judgement)

- **D-mas-1:** a spec is ranges, never single numbers. Every derived load is the worst case over every corner of the
  ranges.
- **D-mas-2:** all physics lives in equation rows (part math models). The code holds only policy: corners,
  refusals and gaps.
- **D-mas-3:** candidate status is fails < unknown < derived-ok < proven, and a match takes the worst of its checks.
  - derived-ok needs our own math on open values to clear the concept's safety factor.
  - proven needs a recorded proof test.
  - A catalogue value never gives a status (D-mbl-6).
- **D-mas-4:** every candidate short of proven carries its proof test. The test is a static overload at the safety
  factor, plus a continuous run of max(life, 168 h) at the spec's worst corner. Long-term limits are hard.
- **D-mas-5:** a spec with a life below the one-week continuous bar is refused.
- **D-mas-6:** what the spec does not give stays a stated gap: friction, offsets, duty. It is never a hidden
  default. Unknown friction understates the drive force, and the result says so.
- **D-mas-7:** pretension T0 = k F / 2 with k >= 1, so the slack strand never goes slack (our rule; the example
  concepts use k = 1.25). The idler's worst hub load uses T1 on both strands, because the return strand reaches T1
  when the drive force reverses.

## 3. Phases

| Phase | What | State |
|---|---|---|
| mas-1 | specs, concepts, element envelopes (14 equation rows), open candidate matching, proof tests, page /display/mech-axis-specs, two example axes | built 2026-12-12 |
| mas-2 | our own capacity math: belt tension member and tooth shear from material rows; belt minimum bend diameter; ball-guide static rating from Hertz contact on our own geometry, then dynamic (Lundberg-Palmgren). Needs our own belt and guide geometry definitions (ball size, cord layout) | next |
| mas-3 | proof-test rows: a passed test sets a candidate to proven; test rigs as kits | |
| mas-4 | matched concept -> MechGantryDefinition + MechAxisDriveTrain (commercial motors allowed, D-mbl-7) -> mechanical schematic | |
| mas-5 | more concepts: closed-loop belt, two-motor gantries, lead / ball screw drives (mech_screw), V-wheels; counterweight on its own cord and 2:1 reeved belt layouts (the 25 kg bin lift, section 5) | |
| mas-6 | heavy-lift concepts: screw jack, block and tackle n:1, worm winch, screw-driven scissor, lever / cam short lift; lift time t = m g h / (eta P) from the motor's continuous rating | built 2026-12-12 as lift routes (section 9) |
| mas-7 | lock kinds as rows: pin / index, pawl and ratchet, hook, spring-applied brake, wedge / cam, self-locking screw or worm; form-lock strength from pin shear and tooth bending on material rows | built 2026-12-12 (pin, pawl, self-locking screw derived; hook / brake / wedge owed = mas-7b, with nut thread shear and catch stiffness) |
| mas-8 | lift-lock-transfer sequences: per-stage load path, hand-off checks, lock-seated interlock before any horizontal move | |
| mas-10 (built 2026-12-12, section 10) | controlled lowering and catch: powered descent, passive speed limiters (shorted-winding motor brake, eddy-current brake with one-way clutch, centrifugal governor, load-pressure brake, viscous damper; hydraulic restrictor with pressure compensation and burst valve later), catch energy from the limited speed, energy absorber, catch count (D-mas-13..15) | |
| mas-9 | horizontal transfer as a mas belt axis with rolling resistance (F = Crr m g, open Crr values cited into rows) as its process force | |

## 4. First results (mas-1 examples)

**Tool head, X axis:** 0.5-2 kg, horizontal, -5..20 N process force, profile rail, one carriage.
- **Belt:** drive force -11..26 N; pretension 16.25 N; tight side 29.25 N.
- **Idler:** hub load 58.5 N. The F623 / F624 / F625 idler bearings are derived-ok: F623 static margin 3.08, L10
  786 Mrev against 3.9 Mrev needed in one week.
- **Belts, pulleys and rails:** unknown (no open capacity).

**Kit bin lift, vertical:** 0.5-3.5 kg, two rods with two bushings each.
- **Belt:** drive force 3.9..41.3 N.
- **Idler:** hub load 93 N. The F623 idler **fails** (static margin 1.94 < 2); F624 and F625 are derived-ok.
- **Guide:** 20.7 N per block from the pitch couple, plus 10.3 N side load from the yaw couple.

**What that tells us:** the guide, belt and pulley capacity math (mas-2) is what turns most candidates from unknown
into a real answer.

## 5. 25 kg bin lift (worked 2026-12-12, by hand on the mas equation rows)

Vertical lift of 1-25 kg on a 20T GT2 drive. Five options compared:

| Option | Belt tight side | Idler hub load | Drive torque |
|---|---|---|---|
| as is, a = 2 | 332 N | 664 N | 1.88 N m |
| slowed to a = 0.5 | 290 N | 580 N | 1.64 N m |
| + 13 kg counterweight on its own cord | 154 N | 308 N | 0.87 N m |
| + 2:1 moving pulley instead | 145 N | 290 N | 0.82 N m |
| **both (counterweight and 2:1)** | **77 N** | **154 N** | **0.44 N m** |

**Notes:**
- **Counterweight cord.** The counterweight must hang on its own cord. Hung from the belt loop, the belt still carries
  both weights.
- **With both changes:**
  - F625 idlers are derived-ok (static margin 2.47).
  - The belt stays unknown until its proof test (hold 154 N for 10 min, then run for a week).
  - The drive needs a printed ~3:1 reduction, because the 2:1 doubles belt speed to about 900 rpm.
- **Safety.** A 12 kg imbalance falls on power loss, so it needs a fail-safe lock (D-mas-10) or a self-locking screw.

## 6. Heavy lift with small motors: lift, lock, move (Dustin 2026-12-12)

**Ask:** "various systems where we can use motors to, albeit slowly, perform tasks to lift much larger objects than they
should be able to and then locking mechanisms allow them to hold it and use less expensive systems to move it
horizontally".

**Principle:** force is bought with time. t = m g h / (eta P). Illustration at 10 W shaft power (eta placeholders until
derived):

| Load, height | eta 0.3 (self-locking screw) | eta 0.9 (block and tackle) |
|---|---|---|
| 500 kg, 1 m | ~27 min | ~9 min |
| 500 kg, 20 mm | ~33 s | ~11 s |

So **lift only as high as needed.**

**Rulings (adopted by judgement):**
- **D-mas-8:** slow is acceptable. The motor stays within its continuous rating for the whole lift; lift time is
  derived, never assumed.
- **D-mas-9:** holding is a separate load path from the actuator.
  - Form locks (pin, pawl, hook) are preferred; their strength comes from shear and bending on material rows.
  - Friction locks (brake, wedge) need a stated proof.
  - A self-locking screw or worm counts as a lock only with a derived efficiency margin below 0.5 and a vibration
    proof test.
- **D-mas-10:** locks fail safe. A spring engages them and power releases them.
- **D-mas-11:** a horizontal move starts only with the load on its locks, the lift unloaded, and the lock confirmed
  seated. The horizontal drive is sized from rolling resistance.
- **D-mas-12:** lift height is minimised by design (pallet-jack style first).
- **Lock endurance:** locks hold for at least one week of continuous load (long-term limits are hard).
- **Hydraulics:** later. No open sources are held yet for seals and cylinders.

## 7. mas-7 locks (built 2026-12-12)

**Rows:** MechLockKind (6 kinds) and MechLockDesign. The analysis is mas-lock-check, using 10 more equation rows: hold
force, von Mises shear yield, pin shear / bearing / bending, tooth bending / shear, screw lead tangent and self-lock
margin, and drop energy.

**Policy:**
- Every check is on material yield (MechMaterialOption via composition material_prop).
- Textbook-prior values are flagged and get a coupon test.
- A week-long hold is derived-ok only for ductile metals. Polymers stay unknown until creep data is held.
- Locks that do not hold by themselves must be spring-engaged (D-mas-10).
- A fail-safe catch is unknown until a drop test, and the drop energy is derived.

**25 kg lift examples (hold 245.2 N):**
- Two 6 mm steel pins in double shear: shear margin 98.5, bearing margin 67.5. The catch is unknown (4.9 J drop).
- Printed PLA ratchet: tooth margin 2.18. The week-long hold is unknown (creep).
- TR8x8 brass nut: does not self-lock (1.25 < 2).
- TR8x2: self-locks dry (5.0). Test it with the lubricant it will run with.

**Choice:** steel pins, or a slow-lead screw, are the cheap derivable locks. Printed locks need creep data or a
metal insert.

**Owed (mas-7b):**
- hook (curved beam), brake (clamp x mu x r) and wedge / cam (self-tightening angle) math;
- nut thread shear;
- catch force from lock stiffness, which lets the drop test be predicted.

## 8. Controlled lowering, never dropping (Dustin 2026-12-12)

**Ask:** "Is there a hydraulic method we could use with gradual release to slowly lower instead of dropping or other
methods of slowly lowering instead of dropping while ensuring we are capable of handling dropping but not using it
as the normal method of lowering since it may shorten lifespan".

**Two layers on every lifting axis:** a controlled normal descent, and a passive speed limiter that works with no
power. The lock catch stays as the emergency path.

**Rulings (adopted by judgement):**
- **D-mas-13:** normal lowering is always powered or speed-controlled. A lock catch is an emergency event, counted
  against a rated catch count.
- **D-mas-14:** every vertical axis has a passive speed limiter that works without power. The catch energy is derived
  from the limited speed (1/2 m v^2 + m g s_absorber), not from free fall.
- **D-mas-15:** the catch path has an energy absorber (spring / elastomer / crush element) sized for that catch.
  Catches are logged, and the absorber is replaced after its rated count.

**Limiter options:**

| Limiter | Law | Notes |
|---|---|---|
| shorted-winding motor brake | c = k_t k_e / R reflected to the carriage | normally-closed relay; commercial motor data allowed (D-mbl-7) |
| PM eddy-current disc | c from disc conductivity, field, radius | no wear; one-way clutch so it does not drag on the lift; uses the magnetics / mpe lumped-eddy work |
| centrifugal governor | engages above a set speed | shoe wear |
| load-pressure (Weston) brake | lowering by driving through the clamped discs | likely expired patents; disc wear |
| viscous rotary damper + one-way clutch | fluid shear | fluid ageing unknown |
| hydraulic restrictor | v = (C_d A_o / A_p) sqrt(2 m g / (rho A_p)) | load-dependent without a pressure-compensated valve; needs a hose-burst valve; no open seal / cylinder designs held yet |

**Example (25 kg, v_max 50 mm/s):**
- c = m g / v = 4 900 N s/m at the carriage. That is about 0.2 N m s/rad on a 20T GT2 shaft, or 0.002 N m s/rad at
  a disc after a 10:1 step-up.
- Catch energy 1/2 m v^2 is about 0.03 J, against 4.9 J for a free 20 mm drop.

**Equations owed as rows:**
- terminal speed v = m g / c;
- shorted-winding damping;
- eddy disc damping;
- orifice flow;
- catch energy with absorber stroke.

## 9. Lift routes per scenario (mas-6 / mas-10 first slice, built 2026-12-12)

**Ask (Dustin):** "devise multiple routes so we can leverage them appropriately per scenario they are suited to".

**Rows:** MechLiftRoute (7 routes; hydraulic deferred) and MechRouteFit. The analysis is mas-route-plan (spec, shaft
power). It uses 6 more equation rows (lift energy, power-limited time, screw lowering work, sheave efficiency q^n,
limiter damping, limited-speed catch energy) and reuses mech's eq-mech-leadscrew-efficiency.

**D-mas-16:** each route's suited envelope (mass, height, strokes per hour) is a judgement. It tightens as capacity
math (mas-2, mas-7b) lands.

**Results:**

| Scenario | 10 W | 40 W |
|---|---|---|
| fast picker 0.2-3 kg, 400 mm, 20/min | belt + counterweight, belt + eddy | same |
| bin lift 1-25 kg, 400 mm, 6/min | none (needs ~11 W) | belt 2:1 + counterweight (catch 0.6 J vs 2.4 J free drop) |
| crate store 5-80 kg, 2 m, 4/h | none | 4:1 tackle on a worm winch |
| shelf unit 40-300 kg, 30 mm, 2/h | lever jack, scissor, tackle (~0.5 W) | same |

**Screw routes:**
- They self-lock (TR8x2 margin 5.0; worm 4.7).
- Dry efficiency is about 0.14-0.16, so they suit rare, heavy, short lifts.
- Lubrication would raise efficiency but lower the lock margin. Testing with the real lubricant decides.

**Owed:**
- acceleration power and counterweight inertia;
- scissor force versus angle;
- rope / belt / sheave efficiencies derived instead of knobs (q = 0.95);
- eddy and shorted-winding damping as equation rows, from magnet and motor data;
- hydraulic route once open seal and cylinder designs are held.

## 10. mas-7b, mas-10, mas-9, mas-8 (built 2026-12-12, in that order as Dustin asked)

### mas-7b: the rest of the lock math
- **Hook:** Winkler-Bach curved beam (rectangular section; the load acts through the centre of curvature) plus bar
  bearing.
- **Spring brake:** n mu F R / r, with the friction of the lining on the disc.
- **Wedge / cam grip:** self-tightening mu / tan(angle), contact crush n mu sigma A; the release force is found by
  test.
- **Screw:** nut and screw thread strip.
- **Catch:** peak force w + sqrt(w^2 + 2 k E) against the weakest strength. E is the contact energy at the limiter's
  speed when one is fitted, else a free drop.

Results (25 kg, 245 N):

| Lock | Result |
|---|---|
| steel pins + 200 N/mm bumper behind a 50 mm/s limiter | catch peak 515 N, margin 32: derived-ok overall |
| TR8x2 brass nut | strip 21.8 kN: derived-ok |
| 6 x 5 mm steel hook | static x3.6, but the catch margin is 1.71: fails; it needs a deeper section |
| plywood-lined brake, 200 N spring | 660 N (x2.7); lining wear / compression set unknown |
| steel wedge at 5 degrees | self-tightening x6.5, crush 8.4 kN |

### mas-10: passive speed limiters
**MechSpeedLimiter** and **mas-limiter-check**, using 10 equation rows.

Shorted windings:
- The braking torque is n k^2 w R / (2 (R^2 + (p w L)^2)). It peaks at R / (p L), so a stepper (p = 50) peaks at low
  speed and a load past the peak runs away. The check requires peak / load >= SF.
- LDO 42STH48 on the counterweighted bin (12 kg net), 2:1 belt:
  - 3:1 fails (1.29), even though it would settle at 8 mm/s.
  - 6:1 passes (2.58; 1.7 mm/s).
- **Correction to section 5:** option E's "~3:1 printed reduction" is not enough once the shorted stepper is also the
  limiter. Use about 6:1 (at least 4.7:1).

Eddy disc:
- The gap flux B_r 2h / (2h + s) is an upper bound. The damping is f g t B^2 A R^2, with f a named knob.
- The law is valid only below half the critical pole speed 2 / (mu0 g t).
- Hexaferrite (0.39 T, abundant: D-orl element tiers) on 3 mm aluminium:
  - direct on the pulley: 1.17 m/s, fails;
  - 4:1 step-up: 73 mm/s, margin 4.1.

### mas-9: sideways transfer
- **D-mas-18 (adopted):** rolling resistance only from open sources, as ranges, and planning uses the top of the
  range. A missing pair is unknown and gets a pull test; no guessed value.
  - Held: Wikipedia "Rolling resistance" (CC BY-SA 4.0) for steel wheel / rail 0.0010-0.0024, steel balls
    0.0010-0.0015, cast iron / rail 0.0019-0.0065, pneumatic tyre / concrete 0.010-0.015.
  - Polyurethane and nylon casters, and wood floors: no open value found.
- **MechRollingPair, MechTransferRoute, mas-transfer-plan.** Sliding uses the material-pair friction, with static
  friction for breakaway.
- **300 kg roll at 0.1 m/s:**

  | Route | Resistance | Peak power | Result |
  |---|---|---|---|
  | steel wheels on track | 7 N | 4.1 W | best |
  | pneumatic casters | 44 N | 8.2 W | suited |
  | UHMWPE skids | 588 N breakaway | 65 W | fails |
  | PU casters | — | — | unknown |

### mas-8: lift, lock, transfer as one sequence
- **D-mas-17 (adopted):** move sideways only with the load on its lock and the lift drive unloaded. Release the lock
  only after the drive has taken the load back.
- **MechLiftSequence** and **mas-sequence-check** run the lift fit, lock check, limiter check and transfer fit on one
  shaft power.
  - A route that cannot hold by itself must name a limiter (D-mas-14).
  - The lock must be for the lift's spec.
  - The whole cycle must fit the transfer duty.
  - Seven steps are written with their guards.
- **Results:**
  - 300 kg shelf (lever jack, 4 x 8 mm pins, steel wheels): derived-ok, 159 s cycle.
  - The same shelf on skids fails at the transfer.
  - 25 kg bin (counterweighted belt, pins, shorted 6:1, ball carriages): derived-ok.

### Still owed
- mas-2 capacity math: belt cords, bend diameter, Hertz contact for wheels and guides.
- Acceleration power in mas-route-plan.
- Scissor force versus angle.
- Measured return-path factor (mpe FEM or a spin-down test).
- Rolling values for PU casters (pull test) and wear rates for brake linings.

## 11. Scaling 5-100 kg, and distributing the load (Dustin 2026-12-12)

**Asks:**
- "solve for 5 kg, 50 kg, 75 kg and 100 kg ... a test of how adaptive of a system we can make".
- Then: "we can try and use multiple lightweight motors and force amplifiers in parallel ... we can distribute the
  load if possible" (open source only, but not one motor only).

**Offline sweep** (scratchpad, not repo; the 25 kg bin scenario at each mass):
- **Locks:** they scale cleanly.
  - 2 steel pins pass at 3 mm up to 100 kg.
  - Hook depth grows 4 -> 25 mm.
  - PLA pawl width grows 5 -> 40 mm (creep stays unknown).
  - Plywood brake spring grows 50 -> 600 N.
  - The TR8x2 nut passes at every mass.
- **Gap found:** mas-route-plan ignores the motor torque-speed curve and the gear ratio. A route that cannot hold by
  itself uses its drive ratio for the shorted-winding limiter too, and the limiter needs a ratio that grows with mass
  while the lift speed falls with ratio. The coupled check, with 35 of 38 catalogue motors having pull-out curves,
  gives the fastest safe lift per mass x route x motor:
  - belt 2:1 + counterweight on one NEMA 17: 440 mm/s at 5 kg down to 17.5 mm/s at 100 kg (25:1);
  - on one NEMA 34: 137 mm/s at 100 kg.
- **Other findings:**
  - The eddy disc at the seeded size fails at 50 kg and above.
  - Screw jacks only suit rare lifts.
  - Belt routes above 50 kg are capped by judgement only (belt capacity, mas-2, unknown).
  - Transfer power is acceleration-dominated.

**Distributed drives** (NEMA 17 HT17-275 only; gang derate 0.9; worst-unit share 1.25 on 4 points; both knobs):

| belt 2:1 + counterweight | 25 kg | 50 kg | 100 kg |
|---|---|---|---|
| 1 motor | 72.5 mm/s @ 6:1 | 35 @ 12:1 | 17.5 @ 25:1 |
| 2 ganged on one shaft | 145 @ 3:1 | 70 @ 6:1 | 35 @ 12:1 |
| 4 ganged on one shaft | 292 @ 1.5:1 | 142 @ 3:1 | 70 @ 6:1 |
| 4 corner units, 1 motor each | 257 @ 1.5:1 | 120 @ 4:1 | 57.5 @ 8:1 |

- Ganging adds torque and shorted-winding braking, so it lowers the limiter's ratio as well as raising speed.
- Corner units are a little slower (worst-unit share), but every unit's belt, bearings, pins and lock carry about a
  quarter of the load. That brings 75-100 kg back inside the range already derived (~15 kg net per counterweighted
  corner at 100 kg).

**D-mas-19 (adopted by judgement):** a lift may use n motors ganged on one shaft and / or u distributed lift units
(force amplifiers in parallel).
- **Sizing:**
  - Ganged motors: torque and braking x n x a gang derate.
  - Distributed units: each unit sized for mass x share / u, where share is the worst-unit load share. Both factors
    stay named knobs until a test measures them.
- **Synchronisation is required:**
  - a mechanical tie shaft between units is preferred;
  - otherwise the same step signal plus a check that position error stays below the lock engagement travel.
- **Each unit carries its own lock** (and its own limiter where it cannot hold itself). The platform must stay safe
  with any one unit's drive failed, so a lock is sized for its worst share plus the dropped unit's share redistributed.
- **Search order:** the fewest, then the smallest, motors and units that meet the duty.

**Next (mas-11):** drive sizing as rows.
- Motor curve x gear ratio x n ganged x u units, coupled with the limiter.
- A MechScaleStudy row runs a sweep like this from the page.
- Then mas-2 capacity math, so per-unit belts and bearings are derived, not capped by judgement.

## 12. Queued after lift / move is worked out: Open Source Ecology axial flux motors (Dustin 2026-12-12)

- **Ask:** "something we want to queue up once you think these systems for lifting and moving are worked out is
  exploring the axial flux motors from Open Source Ecology". Dustin will send info for planning.
- **Not started.** Wait for that info and for the lift / move arc to settle (mas-2 capacity math, scissor model, the
  measured gang / share knobs).
- **Where it plugs in** (to check against the info when it arrives):
  - the motors module (MotorCatalogEntry / designed motors) and the magnetics material rows;
  - mas-11 drive sizing, which needs a torque-speed curve, R, L, current and holding (or rated) torque per motor;
  - the shorted-winding limiter (a PM axial-flux motor brakes when shorted, with low pole-count inductance behaving
    differently from a stepper);
  - D-mbl-7: an open motor design would replace the commercial-motor allowance where it fits.

### 12a. Planning info from Dustin (2026-12-12; from a ChatGPT conversation, so UNVERIFIED until checked at the source)

**Claimed history:**
- OSE produced a working axial flux motor prototype, mostly 2019-2020.
- Michel's modular axial flux motor (2019): FreeCAD models, printed parts, steel rotor discs, coil windings, a BOM,
  a dynamometer log.
- Dirk's working motor (2020), confirmed in OSE's 27 July 2020 progress report.
- A proposed collaborative development event targeting >= 70 % efficiency; achievement not verified.

**Resources named:**
- FreeCAD GitLab repository;
- interactive 3D model "modular axial flux motor v02";
- Michel's development log;
- Dirk's motor development page;
- the OSE axial flux motor project page;
- the OSE electric motor research page.

**Claimed status:**
- Demonstrated: concept, published FreeCAD parts, fabrication, a running motor, a BOM.
- Unverified: measured efficiency, industrial grade, kits, anything after 2020.

**Main issue:** the OSE design relies on high-strength permanent magnets. NdFeB is a rare material: commercial or
recycled only (D-orl-22).

**Variants proposed:**
1. PM axial flux with commercial magnets, for early microfactory generations.
2. Ferrite axial flux: lower power density, abundant materials. Hexaferrite rows are held (B_r 0.39 T).
3. Axial flux switched reluctance: copper (or aluminium) windings, soft iron / laminated steel, no magnets. This
   ties into the laminated cores, automated coil winding and local actuator work. It is a substantial
   electromagnetic redesign, not a material swap.

**Suggested route:** import Michel's FreeCAD designs as the starting point, set a multiphysics baseline, then explore
magnet-free derivatives instead of designing the mechanics from scratch.

**Proposed phases (axf):**

| Phase | Scope |
|---|---|
| axf-0 | Verify every claim at the primary sources (OSE wiki pages, the GitLab repo and its LICENCE file, the 2020 progress report). Download into incoming/ only if the licence passes the source rule (open, commercial + derivatives). Keep the source CAD until every part regenerates from our math (keep-sources rule). |
| axf-1 | Import the FreeCAD parts as reference geometry, then regenerate them as parametric Polari generators (reusable-geometry rule): stator, rotor discs, coil former, frame. |
| axf-2 | PM axial flux model as rows: torque constant from B_r, air gap, turns and mean radius; R from wire rows; L lumped then FEM. Baseline with the mpe engines (scikit-fem / GetDP tiers). |
| axf-3 | Output a motor card (MotorCatalogEntry-shaped: torque-speed, R, L, k, holding / rated torque) so mas-11 drive sizing and the mas-10 shorted-winding limiter can use it. |
| axf-4 | Ferrite variant (hexaferrite rows): power-density penalty quantified on the same card. |
| axf-5 | Magnet-free axial flux switched reluctance: a new electromagnetic design (pole geometry, aligned / unaligned inductance, converter). Note it gives NO shorted-winding braking: such a lift needs another limiter (eddy disc, self-locking screw). |

**Proposed rulings (judgement, to confirm when axf starts):**
- **D-axf-1:** OSE material is used only after axf-0 confirms its licence. Every claim stays labelled unverified
  until a primary source is read.
- **D-axf-2:** every variant must produce the same motor card, so it can be compared with catalogue motors in mas-11.
- **D-axf-3:** NdFeB variants count as commercial / recycled-feedstock only (D-orl-22). Ferrite and magnet-free
  variants are the localizable targets.

**Start:** once the lift / move arc is settled (mas-2 capacity math, scissor model, measured gang / share knobs).

## 13. Capacity math (mas-2a / mas-2b, 2026-12-12)

**mas-2a: wheels and skids (merged d0df7ea0).**
- Transfer routes carry `wheels_json`.
- Wheels: Hertz line / V-flank / point contact to first yield, p0 = 1.67 (line) or 1.60 (point) x sigma_y
  (Johnson 1985).
- Skids: bearing pressure against yield.
- Check: SF 2 with a 1.25 worst-wheel share on 4 wheels.
- Unknown, not ranked: ball carriages (no open rating, D-mbl-6), tyres and PU treads.
- Polymers carry a creep gap. Rolling-contact fatigue is not derived.
- Result: 25 x 10 mm steel wheels yield first at 2 746 N each, so 4 wheels carry about 448 kg at SF 2.

**mas-2b: belts, ropes and cords.**
- **D-mas-20 (judgement, adopted):** tension-member capacity comes only from our own tests, since no open source
  gives a belt's cords or a rope's strength.
  - Allowable = min(lowest of >= 3 break samples / 5, a creep load held 168 h with the last day's elongation <= 10 %
    of the total).
  - Untested members are unknown and get a planned MechTensionTest row: break target 5 x working, creep target
    1.25 x working for 168 h.
  - Why 5: lifting-gear practice puts rope safety factors around 5. The paid standards are not used, so 5 is our
    judgement. It also covers bending over small pulleys and wear until a bent-strand test exists.
- Strand tension = m (g + a) / falls, plus the counterweight cord.
- 25 kg on GT2x6 at 2:1 gives 128.8 N per strand, so the targets are a 644 N break and a 161 N creep.
- At 4 units (7.8 kg each) it is 40 N per strand.
- Drive options on untested members are `unknown`, not `derived-ok`.

**Still owed:**
- Scissor force versus angle.
- Measuring the gang derate / unit share knobs.
- Pull tests for PU and POM rolling resistance.
- Bent-strand fatigue: a belt running over pulleys for a week.

## 14. Scissor (mas-12 / 12b, 2026-12-13) and close-out

**Scissor sizing.**
- The scissor is sized through its arm angles: force n W / tan t and lift rate n v / tan t.
- The screw root is checked in tension, and the geometric reach replaces the judged 178 mm cap.
- Pins and arms use one-stage statics at the closed angle.
- Sequences now include a tension-members part.

**Findings.**
- One TR8 scissor fails at 100 kg (5 675 N at 10 deg). Two pass.
- The 6 x 30 arms are good to about 213 kg closed, under the judged 500 kg envelope.

**Status:** lift and move computation is done until test results arrive. The open items are tests only (sections
11-13). The axf arc (section 12a) starts next.

### 12b. axf-0 result: the OSE claims checked at the source (2026-12-13)

**Sources read:**
- OSE wiki pages (all footers: "Content is available under CreativeCommons by-sa4.0 unless otherwise noted"):
  - 3D_Printed_Axial_Flux_Electric_Motor (edited 28 Dec 2020);
  - Dirk_3D_Printed_Electric_Motor_Development (28 Dec 2020);
  - Michel_Log (29 Jan 2020);
  - 3D_Printed_Electric_Motor (5 Sep 2020);
  - Open_Source_Electric_Motor_Analysis_of_Industry_Standards (27 Jul 2020).
- GitLab mi_shell/ose_freecad_models via its API.
- GitHub dazzor/3dPrintedAxialFluxMotor via its API.

**Verified:**
- **Michel (Dhoore) designed "Axial Flux Motor version 1909"**, marked "still in development phase".
  - FreeCAD repo created 14 Oct 2019, last activity 18 Oct 2019.
  - 52 entries: casing, rotor (metal plate plus 1 / 2 / 3 mm plastic plates, fan), stator front / back plates, simple
    versions, and supplier STEP files (9/16 in magnet discs, 12 mm shaft collar, 12x28x8 bearing).
  - Rotor discs were cut from 1 mm steel sheet with a 73 mm hole saw (Michel Log).
- **Dirk built and ran a motor inspired by Michel's.**
  - The wiki says he "built and run a 3D printed axial flux motor successfully".
  - Dirk's page: "30W stack tested. Does not get warm", "30W per rotor/stator section, scalable", "easily stackable
    to 10-20 stacks".
  - Build details: 0.2 mm wire in 6 sections of 6 m; 22 x 7 mm NdFeB N50 magnets; press-fit windings; printed body;
    "fidget spinner" bearings.
  - Dirk's page licence: "CC-BY-SA-4.0 International, GPLv3, DIN SPEC 3105". Its "Full CAD" link has no URL.
- **70 % target:** a 24 h virtual hackathon on 18 Aug 2020 (invitation dated 29 May 2020) aimed at "a working
  prototype of at least 70% efficiency". No result is reported anywhere.

**Not supported / corrected:**
- No "27 July 2020 progress report" was found. 27 Jul 2020 is only a page edit date.
- No measured performance at all: no torque, speed, efficiency, voltage, current or dynamometer data. Dirk's own
  progress table shows "Data Collection" at 0 %.
- The BOM is a heading with no list or costs (v1909), plus a 10 % stub page.
- Nothing dated after 2020.

**Licences:**
- **GitLab CAD repo:** NO licence file. Its READMEs say only "Repository for ose freecad models" and "Ferdi was
  here!". The CC BY-SA footer covers the wiki's content, not the GitLab files. The repo is NOT cleared under the
  source rule, so it was not downloaded (D-axf-1).
- **GitHub dazzor repo** (2021; MotorBuild.pdf, STLs, an Arduino BLDC controller image): no licence, not cleared,
  not downloaded. Its link to the OSE work is not established.
- **The wiki text and Dirk's stated numbers** are CC BY-SA 4.0 and usable with attribution.

**Rulings (judgement, adopted):**
- **D-axf-1** confirmed: no OSE CAD is imported until its files carry an open licence. Asking Michel Dhoore to add
  one is Dustin's call, an outward contact.
- **D-axf-4:** design our own parametric axial-flux generator from first principles. Michel's and Dirk's wiki
  numbers (CC BY-SA, cited) are the reference point: 70 mm 1 mm steel rotor discs, 9/16 in or 22 x 7 mm discs,
  0.2 mm wire, 30 W per stack, a stackable architecture. This also suits the keep-sources-until-math rule, since
  there is no source to keep.
- **D-axf-5:** stacking (n rotor / stator sections on one shaft) maps directly onto D-mas-19 ganging. Model a stack as
  n ganged sections in mas-11.

**Next: axf-2.** PM axial-flux model as rows:
- torque constant from B_r, gap, turns and mean radius;
- R from the wire rows;
- L lumped;
- a motor card (D-axf-2) built from Dirk's reference point. Its results must say "model, not measured" until a dyno
  test exists.

### 12c. Licence assertion and CAD import (2026-12-13)

**D-axf-1 revised.** Dustin asserted on 2026-12-13 that CC BY-SA 4.0 applies to the OSE axial-flux sources that
carry no directly listed licence (both repositories), and asked that this be taken at his word. Both are now used
under CC BY-SA 4.0 on that assertion; sources with their own listed licence keep it (wiki CC BY-SA 4.0; Dirk's
page CC BY-SA 4.0 / GPLv3 / DIN SPEC 3105). Attribution (Michel Dhoore / OSE; Richard Randazzo). The assertion is
recorded beside the files in `mech-app/incoming/ose-axial-flux/LICENCE-ASSERTION.md`.

**Fetched** (shallow clones, not executed; .fcstd read as zip + XML with `python -I`):
- `mi_shell-ose_freecad_models` @ 76cfc994 (Michel, v1909, 2019);
- `dazzor-3dPrintedAxialFluxMotor` @ 2ef1a8a3. This is Richard Randazzo's 2020 build (OpenSCAD, PLA, Ender 3), not
  OSE's. Its PDF credits a purchased manual (amazingdiyprojects.com); nothing from that manual is used.

**Michel v1909 geometry (read from the sketches):**

| Part | Numbers |
|---|---|
| Rotor plate, metal | Ø70 mm, 1 mm thick, Ø12 bore; 5-fold mounting pattern |
| Rotor plate, plastic (1/2/3 mm) | Ø70, Ø12.3 bore; **10 magnet pockets Ø15.3 on a 26 mm pitch radius** |
| Magnets (ordered parts) | discs 9/16 in (14.29 mm) x 1/16 in or 1/8 in |
| Stator plates front / back | Ø82, 3 mm and 3.4 mm; **10 coil pockets Ø15.3 at r 26** (each plate), wire channels |
| Casing | bearing plate Ø84 x 4 mm; spacers 16 / 2 / 1 mm; 6 bolts at r 37.5 |
| Bought parts | ball bearing 12x28x8, shaft collar 12 mm (metric) or 1/2 in |
| Fan | 12 mm tall, blades r 12.8 to 28 |

Open point: 10 magnets with 10 coil pockets per plate implies the front and back plates are offset to make the
phases; to be confirmed by rendering the assembly before the generator copies it.

**Randazzo 2020 build:** air-core coils on printed bobbins, 4 magnets : 3 coils, delta, N32 ½ x ¼ in (12.7 x 6.35
mm) magnets, 8 mm shaft, 22 mm OD bearings, ~1 mm gap each side, hall sensors, a 350–500 W 12–36 V BLDC controller,
tests at 12 V. No measured torque, speed or efficiency either.

**Effect on the plan:** D-axf-4 stands (own parametric generator; the keep-sources-until-math rule now applies, so
the downloads are kept until our generator regenerates every v1909 part). axf-2 uses Michel v1909 as reference
geometry and Randazzo's air-core 4:3 layout as a second reference design.

### 12d. axf-2: coreless axial-flux PM model cards (2026-12-13)

Branch `econ/axf2-20261213` (framework), merged into dev-holiday as 9d60a9e4. The topology is `axial-dual-rotor-coreless`: printed stator plates hold air-core
coils between two rotors of disc magnets.

**Rulings (judgement, adopted):**
- **D-axf-6:** model cards are `MotorModelEntry` rows. `MotorCatalogEntry` stays datasheet-only. Drive sizing reads
  model cards only when they are named or `include_models='yes'` is set, and an option driven by a model is never
  better than `unknown`.
- **D-axf-7:** when the back iron saturates, the image model overstates the field. The card then uses the **no-iron
  lower bound** and reports the ideal-iron upper bound beside it. The real motor lies between the two until axf-3
  (FEM with saturating steel) or a test settles it.

**Model** (`motors/custom/axial_flux.py`; 17 equation rows in `custom/axf_equations.py`):
- **Field:** each magnet is an ideal solenoid built from Gauss-Legendre current loops (elliptic integrals); iron discs are
  handled as images (24 a side).
- **Engine checks:**
  - every run compares the engine with the closed-form on-axis row: relative error 0;
  - the 1-D slab limit is matched;
  - truncation is < 0.05 % (selftest).
- **Coil linkage** over one pole pair → ψ₁ → k = p ψ₁.
- **Winding:** turns from fill or from wire length; R at 20 °C and hot; L by Wheeler.
- **Rating:** copper loss = h A ΔT up to the body limit. PLA: Tg 60–65 °C, less 10 K, so 50 °C.
- **Curve:** voltage-limited torque–speed curve, with copper-only efficiency (an upper bound).
- **Checks:** back-iron saturation; rotor pull by Maxwell stress on the midplane.

**Results (model, not measured):**

| Design | Phases / p | k, N·m/A | I rated, A | Holding, N·m | No-load, rps | Mass, kg |
|---|---|---|---|---|---|---|
| `axf-v1909-n50-2ph` (Michel v1909, 1 mm discs) | 2 / 5 | 0.207 (lower bound; ideal iron 0.314) | 0.198 | 0.058 (≤ 0.088) | 18.5 at 24 V | 0.30 |
| `axf-v1909-iron3-2ph` (3.2 mm discs, ours) | 2 / 5 | 0.314 | 0.198 | 0.088 | 12.2 at 24 V | 0.43 |
| `axf-r4to3-n32-3ph` (Randazzo 4:3, ours) | 3 / 6 | 0.132 | 0.510 | 0.101 | 8.3 at 12 V | 0.39 |

**Findings:**
- **v1909's 1 mm steel discs saturate:** about 5.1 T would be needed against roughly 2 T. Around 3.2 mm is needed to stay
  below 80 % of saturation.
- **The plate reading holds:** the two stator plates are 18° apart, which is 90° electrical, so v1909 is a two-phase
  machine. This was confirmed by the computed phase separation.
- **v1909 coils carry 6.37 m of 0.2 mm wire each,** which matches Dirk's "6 sections of 6 m".
- **Cooling limits v1909 to 3 W of copper loss** (h 10, PLA limit). That fits "does not get warm" at low power; 30 W would
  need forced air.
- **Copper-only efficiency peaks at 0.93 at light load** and is 0.65 at rated torque mid-speed. These are upper bounds,
  compared with the 70 % hackathon target.
- **Rotor pull is 33–77 N** (lower bound to ideal iron). The shaft collars and spacers must carry it.
- **Drive sizing:** the v1909 lower-bound card meets the 25 kg bin lift on the counterweighted belt at 3 ganged × 4 units,
  3:1, 83.8 mm/s (status `unknown`). It meets no duty on the fast tool-head axis.

**Next:**
- **axf-3:** FEM baseline with saturating steel (mpe engines), to settle the v1909 band and check the 3.2 mm fix.
- **A dyno and temperature-rise test plan** (MotorVerificationRun), so the cards can move off `model-not-measured`.
- **axf-4:** ferrite. **axf-5:** SRM, which gives no shorted-winding braking.


### 12e. axf-3 / axf-4: saturation FEM, test plan, ferrite (2026-12-13, framework c96f6479)

**axf-3: saturation correction.** `motors/custom/axial_flux_fem.py` unrolls the motor at the magnet pitch radius into
the saturating planar FEM engine.
- Magnets are entered as equivalent current sheets.
- It reports the ratio of the gap fundamental with B-H steel to the same model with ideal iron.
- The ratio is stable: mesh refinement 4/6, box margin 10/25 mm and pole count 8/12 each move it by less than 0.01.

| Disc | Ratio |
|---|---|
| v1909 1 mm, frohlich-iron | 0.849 |
| v1909 1 mm, M400-50A | 0.845 |
| 3.2 mm | 1.00 |
| no iron (as a fraction of ideal iron) | 0.605 |

The 3-D analytic model gives 0.66 for the no-iron case, which is consistent.

**D-axf-7 amended:** when the back iron saturates, the card is ideal iron × the FEM ratio. The no-iron and ideal-iron
bounds stay in checks.
- v1909: k 0.266 N·m/A, holding 0.074 N·m, no-load 14.3 rps at 24 V.

**Test plan.** `motors-axf-test-plan` (`custom/axf_tests.py`) writes four planned MotorVerificationRun rows, each with
its procedure, instruments and the card's prediction: back-EMF (drill + multimeter), resistance, holding torque (lever +
luggage scale) and temperature rise.
- Measured runs are compared at ±15 %. The card status becomes model-partly-checked, model-checked-against-test or
  model-contradicted-by-test.
- MotorVerificationRun kind gains `planned`.

**axf-4: ferrite** on the v1909 envelope with 6 mm discs and 3.2 mm steel:
- sintered hexaferrite: holding 0.031 N·m (35 % of NdFeB);
- our bonded hexaferrite (geopolymer, untested matrix): 0.0096 N·m (11 %).
- The demagnetisation check is still owed.

**Checks:** selftests axial_flux 43/43, motor_card 22/22, mech_axis_specs 102/102. A boot on a copy of the axf-2 DB
restored the existing DB with 0 crashes, wrote all five cards and the four planned tests, and ran drive-size with the
FEM-corrected card.

**Next:** axf-5 SRM (magnet-free).

### 12f. axf-5: magnet-free axial-flux SRM (2026-12-13)

**Model.** `motors/custom/axf_srm.py` (topology axial-dual-stator, kind axial-flux-reluctance).
- The machine is unrolled at the mean radius into the saturating planar FEM.
- The box is one full circumference centred on the A+ tooth, with its ends through the A− tooth. At the aligned and
  unaligned positions the field is mirror-symmetric about those planes, so the A = 0 edges are exact there.
- The current sweep gives ψ(i), then the co-energy loop, then the stroke-mean torque.
- The SRM arc rules are the same as M1's.

**Design axf-srm-6s4r-steel:** solid low-carbon steel, 6 teeth per stator, 4 segments, 0.5 mm gaps, v1909 radius band.

| Quantity | Value |
|---|---|
| Mean torque | 0.027 N·m at 1.5 A (heat-limited; steel at about 0.3 T) |
| Inductance, aligned / unaligned | 15.6 / 2.9 mH (hand magnetic circuit 15.7 mH) |
| Mass | 0.71 kg |

- No unpowered holding and no shorted braking.
- Drive sizing now gives reluctance-kind motors no braking credit (`_no_magnet`).
- The SRM test plan uses aligned / unaligned inductance tests instead of back-EMF.

**Validity (arc mrg, plans/MODEL_REGIMES_PLAN.md):**
- Solid steel holds the quasi-static card only to 0.143 rev/s, and the curve ends there.
- 0.5 mm laminations lift the edge to 4.0 rev/s, set by current rise.
- A useful SRM therefore needs laminated steel. A laminated design row and its sheet-stack route are next for this
  motor.
