# Solenoid impulse clock (arc sic)

**Dustin 2026-12-07:**
- "for the solenoid case with the cheap spool option, we have to not make an engine out of it"
- Then, on the minute-impulse clock: "Yeah another clock sounds good since we already designed another clock with our
  other primitive electric engine".

The goal is a long-term demonstration. The clock must run continuously for at least 1 week (rule
[long-term-limits-hard]), and the aim is months.

## 1. What it is

A slave-clock movement of the historic kind (impulse dials driven once a minute):
- The **solenoid** is the cheap-spool design `viab-3spool` with the brass bore liner (arc swa).
- Once a minute, its **drive pawl** pushes a **60-tooth ratchet wheel** one tooth. The wheel sits on the minute
  arbor, so 1 tooth = 1 minute = 6° of the minute hand.
- A **backstop click** stops the wheel running back.
- An **overrun lock** stops it running forward past one tooth, because the strike carries far more energy than the
  tick needs (§3).
- **Motion work 12:1** drives the hour hand.
- There is no seconds hand: the drive only ticks once a minute.

## 2. Structure: mirror the M0 clock, compute nothing twice

The M0 clock is `modules/motors/clock_assembly_seed.py` and `clock-assembly-m0`.

- **Umbrella design row:** `clock-assembly-sic`. Like `clock-assembly-m0`, it is a container. Its drive member is the
  solenoid design rows (arc swa), not `clock-lavet-m0`.
- **Part rows** (MotorPartDefinition, shape-derived mass): ratchet wheel, drive pawl, backstop click, overrun lock,
  motion-work pinion and wheel, minute hand, hour hand.
  - Hands: reuse the M0 hand shapes (`clock-hand-minute`, 80 mm, 0.25 g; hour hand likewise).
  - Gears: from the same tooth math as the M0 train.
- **Hand drivability:** the same check as M0 (`_hand_drivability`). Each hand's imbalance m·g·r_cg is compared with
  the torque the pawl delivers through the solved ratios.
- **Timekeeping proof:** the same shape as `timekeeping_proof`. Pulses go to teeth advanced (simulated per tick), then
  through the ratios to hand angles, compared with true time. Every missed or extra tooth is exactly one minute lost
  or gained, and it is reported, not averaged.
- **Life:** `solenoid_lifetime` at 1/60 Hz, plus the new mechanisms of this movement: wear of the ratchet teeth and
  pawl tip, fatigue of the click spring, and impact at the overrun lock.
- **Rules:** no custom APIs. Everything is rows plus Analysis/Solution definitions (the M0 routes are older and are
  not to be copied).

## 3. Rough feasibility (hand estimates, 2026-12-07, NOT simulated)

| Item | Rough value |
|---|---|
| Minute hand imbalance (M0 hand 0.25 g, cg ~35 mm) | ~0.09 mN·m → lifting 6° takes ~0.01 mJ |
| Solenoid stroke energy at 12 V | ~11 mJ (simulated), so >1000× the tick's need |
| At 6 V (rough scaling) | ~2.8 mJ, start force ~0.11 N: still ~100× |
| Ratchet wheel (pitch ≈ stroke 6 mm − ~1 mm pickup allowance) | 60 × 5 mm pitch → ~48 mm radius (96 mm wheel; M0's minute wheel is 180 mm) |
| Duty at 26 ms per minute | 0.04 %: the coil stays near ambient |
| Liner wear life (the solenoid's limiting mechanism at 1 Hz, ×60) | ~165–580 days |
| Strokes per week / per year | 10 080 / 525 600 |

What the rough numbers say:
1. **Energy is not the problem; too much energy is.**
   - The design case is an exact one-tooth advance with a positive lock: the pawl drives the wheel into the overrun
     lock at the end of the stroke, with no free flight.
   - Choose the **lowest drive voltage that still advances with margin.** This is a knob. It lowers the impact, the
     wear and the heat together.
2. **The weak start force (0.43 N at 12 V) is enough.** The pawl load at ~48 mm radius is in the mN range, plus the
   click spring.
3. **The new mechanisms are the click spring and the pawl tip.** These need cited spring and wear data.

## 4. Proof that it ran (hardware, later)

- The coil current dips when the plunger moves and seats (back-EMF).
- The controller logs that dip on every pulse: commanded vs completed strokes. That is a measured reliability count.
- The cmod (firmware) module is where this would live.

## 5. Phases (proposed)

| Phase | Content |
|---|---|
| sic-0 | This plan + the rough budget (done) |
| sic-1 | Part rows + shapes (ratchet 60t, pawl, click, overrun lock, motion work, hands), masses, hand drivability |
| sic-2 | Per-tick model: solenoid table + pawl/wheel/click → advance exactly one tooth over corners (voltage, 20–40 °C, friction); choose the drive voltage |
| sic-3 | Timekeeping proof (pulses → teeth → hands vs true time) |
| sic-4 | Life: lifetime mechanisms at 1/60 Hz + ratchet/pawl/click mechanisms (cited data) |
| sic-5 | Assembly animation (shelf/swa tree form) + live page |
| sic-6 | Stroke-logging firmware (cmod) |

## 6. Defaults taken (change any)

- One pulse per minute (historic slave dials also used 30 s; that would need a 120-tooth wheel).
- Wall scale, the same as the M0 datum. Minute and hour hands only.

## 7. Variants (Dustin 2026-12-07: "remove the second hand for that variant, we had other clock variants as well")

- **Seconds hand:** the minute-impulse variant has NO seconds hand. That is a property of the variant, not of the
  clock in general. The M0 (1 pulse/s) keeps its seconds hand and counterweight.
- **Existing variants** (modules/motors, scale_goals):
  - Five ClockScaleDefinition rows: sc-wristwatch, sc-desk-clock, sc-wall-clock (the M0 datum), sc-large-wall
    (60 cm station clock) and sc-tower-clock (2 m).
  - Six MotorGoalSpec rows: one per scale, plus goal-strict-local-wall-clock.
  - Only the wall clock (clock-assembly-m0) is a built assembly. The watch is blocked, desk and station are
    unassessed, and the tower is blocked at a table edge.
- **The drive kind becomes a variant axis:**
  - Lavet stepper (seconds pulses, seconds hand), as in M0.
  - Solenoid minute impulse (no seconds hand), as here.
  - The scale rows are untouched; sic adds a variant (additive), it does not edit M0's rows.
- **Note:** minute impulses were historically the drive for station and tower slave dials. Once the wall variant is
  proven, sc-large-wall is the natural second scale for sic (rough torque check per tick first).
