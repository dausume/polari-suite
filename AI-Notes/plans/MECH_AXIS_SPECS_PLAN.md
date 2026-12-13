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
| mas-6 | heavy-lift concepts: screw jack, block and tackle n:1, worm winch, screw-driven scissor, lever / cam short lift; lift time t = m g h / (eta P) from the motor's continuous rating | |
| mas-7 | lock kinds as rows: pin / index, pawl and ratchet, hook, spring-applied brake, wedge / cam, self-locking screw or worm; form-lock strength from pin shear and tooth bending on material rows (derivable now) | |
| mas-8 | lift-lock-transfer sequences: per-stage load path, hand-off checks, lock-seated interlock before any horizontal move | |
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
