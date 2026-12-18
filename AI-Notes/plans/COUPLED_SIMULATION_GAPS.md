# Coupled simulation: where the domains meet, and what is missing (arc csim)

Status: **SURVEY ONLY, 2026-12-18.** Nothing here is built. Read from framework `dev-holiday` 6ebd1a84 (the survey), with the owner's direction of the same day in sections 6 and 7.

The owner's ask (2026-12-18): start moving toward engines, assemblies, mechanical parts and electronics in one
shared simulation, or in separate simulations kept in sync by relaying values between each other. This file maps what
each domain can simulate today, what already links two domains, and the gaps between them. Paths are relative to
`polari-framework/`.

## 1. What each domain simulates today

| Domain | Time-stepped pieces | One-shot pieces |
|---|---|---|
| Mechanical | `modules/mech/custom/motion_engine.py` `integrate` (1 degree of freedom; the drive is a formula of time only); `mech_network_sim.py` `simulate` (bond-graph network, fixed-step RK4; the motor is a catalogue torque curve) | axis sizing (`mech_axis_specs/custom/drive_size.py`), screws (speed and load typed in), rails, belts |
| Motors | `motors/custom/stepper_dynamics.py` `simulate` (step / direction / enable events in, PWM bridge in `stepper_driver.py`); `srm_drive_sim.py` (phase voltage -> current -> torque, at a **fixed** speed); `axf_srm_transient.py` (spin-up with a speed loop); `srm_winding_thermal.py` (loss in, winding temperature out) | design cards, campaigns, gap stack, control compatibility |
| Solenoid | `materialsScience` `engines/solenoid_actuator.py` `simulate_actuator`: circuit, force, motion and heat in one run | - |
| Electronics | firmware twins (`board/custom/twin.py` simavr for the UNO, `twin_c3.py` QEMU for the C3), long-lived processes; bench struct-node runs on the twin | SPICE (`electrodevice/custom/spice_run.py`, `.op` per circuit state) |
| Assemblies | none | degree-of-freedom count (`mech/custom/dof_solver.py`), joints and fits (composition, tolerancing), animation scripts |

Every time-stepped engine above runs its **whole duration in one call** and writes finished rows. None can be asked
for "one more step" from outside.

## 2. The shared machinery that exists

- `simulations/simulation_runner.py` `run_step`: advances one dt over no-code step solutions, state in `*SimState` rows.
- `simulations/simulation_coupling.py` `apply_couplings`, driven by `SimulationCouplingDefinition` rows: pulls the
  source run forward, holds its last value, samples it through a saved equation and injects it into the target's step.
  Users today: the wind -> pendulum example, tensortree, a Voron specimen. **No domain module calls `run_step`**: mech
  motion, the solenoid and the motors all write precomputed runs.
- `simulationLocks`: leases and a queue. Mutual exclusion only; nothing schedules participants.
- `materialsScience` `ENGINE_REGISTRY` and `coupled_models.py` `run_coupled`: one calling convention for engines
  (adapters exist for `spice.deck`, `mech.motion-1dof`, `lumped.solenoid-actuator`) and a fixed-point iteration between
  **static** studies.
- `polariRefs` (cross-instance): remote reads and writes of rows. No step-by-step relay between simulations on two
  instances.

## 3. Links that already cross a domain

| Link | Kind |
|---|---|
| motors -> tolerancing (`axf_gap_stack`), composition -> tolerancing (stacks), tolerancing -> mech features | one-shot read |
| motors -> mech catalogue (`axf_mech_suggest`), axis sizing -> motor cards | stored data |
| mech belt -> stepper (`mech/custom/belt_motor.py`: the belt as reflected inertia, drag and load inside `stepper_simulation`) | live, but one monolithic run |
| solenoid circuit <-> motion (inside `simulate_actuator`) | live, monolithic |
| motor <-> firmware (`control_compat`, `srm_timing_replay`) | firmware as timing parameters; no firmware runs |
| **electronics <-> mechanical** | **none.** board, cmod, hal, electrodevice, pcb, hwnocode, instruments and firmwarefaults do not import mech or motors, and the reverse holds too (two selftests aside) |

## 4. Gaps

**Shared concepts that do not exist**
1. **No common time base or step protocol.** The AVR twin counts cycles at 16 MHz and can pause (`{"run": false}`); the
   C3 twin counts nanoseconds and has no pause (`twin_kinds.py`); mech and motors use seconds on their own dt; the core
   runner uses `time_step_seconds`. Nothing is a co-simulation master.
2. **No typed signal or port.** Pads are levels `0 / 1 / z`, not voltages. Drives are formulas or constants. PWM exists
   as twin edges, never as duty and frequency. The nearest things to a port: `SimulationCouplingDefinition`,
   `PhysicsInterface.provides_json / consumes_json`, and the bond-graph roles (`GY` = a motor port).
3. **No unit system.** Units are field-name suffixes and free text; `MotorModelEntry` (mH, g cm2) and the stepper model
   (H, kg m2) disagree for the same quantity.
4. **Three stepper models** (`stepper_dynamics`, `mech_network_sim`, `drive_size`) read two different motor rows.
5. **Time series are stored three ways**: `MechMotionVector.samples_json`, `WaveformCapture`, `StructNodeRunSignal`
   (cycles).

**Adapters that do not exist**
6. Twin pin edges -> `stepper_dynamics` events. The event shape `{time_s, step, direction, enable}` fits; nothing
   converts the twin's edge output (cycles -> seconds).
7. Motor shaft -> mech joint. `motion_engine` drives are functions of time; there is no torque source of
   (position, speed, time). `mech_network_sim` takes a torque curve, not a live motor.
8. Mech position -> a pin or an ADC. `board/custom/twin_sessions.py` `inject` exists; no simulation calls it.
9. Python engines -> `run_step` and the coupling rows. Couplings only reach no-code step solutions.
10. Transient SPICE following the twin's pin timeline (cst-3 in PROTOTYPING_VIEWS_PLAN.md): not built.

**Engine capability that does not exist**
11. No engine can be stepped from outside (see section 1).
12. No electrical driver circuit on the electronics side (drivers live only in motors: `PwmBridge`,
    `PowerStageProfile`), and no encoder or sensor model. `BenchSolution` has hardware, firmware and thermal legs and
    **no mechanical leg**.
13. `srm_drive_sim` holds the rotor speed fixed and its switching ideal; a coupled run needs a shaft state and the
    bus voltage and switch states from the electronics side.
14. Rigid-body contact (gap G1 in PHYSICS_ENGINE_GAPS.md).

**On paper only**: the Voron full twin (VORON_DIGITAL_TWIN_PLAN.md), boards mounted into mech models
(ELECTRONICS_MECH_MOUNTING_PLAN.md), the W4 / W5 handoffs of MULTIPHYSICS_ENGINE_PLAN.md.

## 5. Candidate first slices (smallest first)

**S1. Firmware STEP / DIR -> stepper -> belt, replayed.** One-way and offline: run the firmware on the AVR twin,
record its step and direction edges, convert them to events, run `belt_motor_simulation`.
- Reuses: the AVR twin and its pin watch, `stepper_dynamics` with `PwmBridge`, `belt_motor.py`, `MotorVerificationRun`.
- New: the edge-trace -> events converter (gap 6). Optional: the final position injected back (gap 8).

**S2. Firmware PWM -> solenoid -> plunger, in windows.** Two-way: simulate N ms, exchange, repeat.
- Reuses: twin PWM edges, `simulate_actuator` (it already takes a duty-cycle drive), its rows on one `SimulationRun`.
- New: edges -> duty and period; the plunger's end-stop read back as a pin level through `inject`; a windowed stepping
  wrapper (gap 11 for one engine).

**S3. The coupling-row route.** The general answer; the most new work.
- Reuses: `SimulationCouplingDefinition`, `apply_couplings`, `run_step`, `MechMotionSimState`, the
  `mech.motion-1dof` adapter.
- New: a Python-engine step adapter so `run_step` can advance an engine one dt (gap 9); a state-dependent torque
  drive (gap 7); a stepper state class; a twin participant that pauses and steps (the AVR can; the C3 cannot, gap 1).

Suggested order: S1 proves the electronics-to-motor seam with almost no new code; S2 forces the windowed exchange and
the feedback path; S3 turns what S2 learned into the shared protocol (time base, port type, units: gaps 1 to 3).

## 6. The owner's direction on the clock (2026-12-18)

His words: "a common clock may be something we have to create. We need to be capable of controlling stopping the
simulation of embedded systems entirely. Our own simulation stepping clock can and should be something seperate that
syncs with those clocks but can vary what steps it takes through time as needed."

**Checked the same day (his prompt: "I think we do already for sim spaces"): much of the clock exists.** The sim
spaces (`simSpace`, `simSpace2D`, `simSpace3D`) are the viewers: they project the state rows of a run at a step. The
clock they show is the simulation runner's, and it already does this:

- **A run is advanced one step per call** (`simulation_runner.run_step`, door `POST /api/simulations/.../step`), so a
  run is stopped between calls by construction; `.../run` loops it.
- **Each run has its own step size** (`SimulationRun.time_step_seconds` overrides the definition's).
- **Runs on different step sizes are synced**: `simulation_coupling.apply_couplings` pulls the source run forward
  until it covers the target's time, then takes its latest value at or before that time (zero-order hold), with a
  cycle guard. This is the "separate clocks, synced" mechanism, between two Polari runs.

What it does **not** do yet, so what is actually new:

- **Variable steps within a run.** Time is `step x dt` with one dt per run; a run cannot take a short step now and a
  long one later.
- **A participant whose clock is not ours.** Coupling only pulls another `SimulationRun` made of no-code step
  solutions. A firmware twin (cycles / ns) or a Python engine cannot be the source or the target.
- **Stopping a twin.** The runner stopping between steps does not stop a twin: twins run on wall-clock time.

So the work is an **extension of the existing runner and coupling rows**, not a second clock beside them.

What follows from his direction:

1. **Polari's simulation clock is the runner's, extended to variable steps.** It is not any engine's clock. It holds
   simulated time, decides the next step, and may take steps of different sizes (short around a pin edge or a
   contact, long while nothing changes). New: a run's time stops being `step x dt` and is stored per step.
2. **Each participant keeps its own clock and is synced to ours.** A participant states its unit and rate (the twins
   already do: `twin_kinds.py` `clock` = cycles at 16 MHz, or ns), and converts "advance to simulated time T" into its
   own count. The sync rule is the contract: advance to T, stop there, report state and the events on the way.
3. **An embedded twin must be stoppable entirely, on command.** Stopped means its virtual time does not move: no
   wall-clock drift while the rest of the simulation computes.
   - AVR twin (simavr): has `{"run": false}` and `{"run": true}` today. Missing: "run until cycle N, then stop"
     (a bounded advance), and a stop that is confirmed with the cycle it stopped at.
   - C3 twin (QEMU): has no pause at all (`twin_kinds.py`). It already runs with `-icount`, so its virtual time is
     instruction-counted and can be held; the stop / continue / run-until controls have to be added to the twin and
     its worker door. This is now a requirement, not a nice-to-have.
4. **Engines that run their whole duration in one call** (gap 11) become participants by gaining the same bounded
   advance: keep state, advance to T, return.

This settles "shared or synced": **synced participants under one Polari clock.** It also reorders the slices: the
clock and the twin stop / run-until controls come first, because S2 and S3 both stand on them. S1 (one-way replay)
needs neither and can still go first as the proof of the electronics-to-motor seam.

Not yet decided (design work, his call when drafted): how the clock picks a step (fixed, event-driven from pin
edges, error-controlled), what happens when a participant cannot stop exactly at T (it overshoots by part of an
instruction or a solver step), and whether a twin joins as a coupling source / target (pulled like a run) or as a
participant inside one run's step.

## 7. First slice (the owner, 2026-12-18): paired sim spaces that advance together (csim-1)

His words: "something we likely need to do towards that is just taking two sim spaces that move forward together and
are able to self-lock and wait for response from their paired SimSpaces. Doing a test case with pairing two kinds of
sim spaces may be a good first step."

Why it is new: today's coupling is **one-way**. The target pulls its source forward and samples it; the source never
waits for the target, and a coupling in both directions trips the cycle guard (`simulation_coupling._pull_source`:
"Coupling cycle detected ... sampling whatever rows it already has"), so one side silently reads stale values. The
lease in `simulationLocks` is one global "one mutator at a time" lock, not a wait between two runs.

What csim-1 would add, all inside Polari (no twin, no engine):
- **A pairing** between two runs: each names the other, the quantities it gives and takes, and the sync times.
- **A paired step.** A run that reaches a sync time T posts its state for T and **locks itself**: it does not step
  past T until its pair has posted its own state for T. Then both read each other's posted state and both go on.
  Between sync times each run takes its own steps at its own dt.
- **A waiting state that is said**: `waiting-on-pair` with the pair's name and the time waited for, never a silent
  default. A pair that never answers leaves the run waiting, not finished.

Test case (two kinds of sim space, an answer known in closed form): **two pendulums joined by a spring**, one shown
in a 2D sim space and one in a 3D sim space, each its own run with its own dt. Small-angle coupled pendulums have
two normal modes, so the positions over time are known exactly. Checks:
- the two runs' positions match the closed form within the integrator's error, and energy passes back and forth at
  the beat frequency;
- neither run is ever past a sync time its pair has not reached (read from the stored steps);
- stepping only one run makes it stop at the next sync time in `waiting-on-pair`; stepping the pair releases it;
- with the pairing removed, each run is a plain pendulum again (nothing else changed);
- the same two runs coupled the old one-way route in both directions show the stale read, which is the reason for
  the pairing.

**His corrections, the same day:** "this can actually be for N-paired sim spaces, and this is not meant to replace
the heirarchal multiscale simspace architecture which serves a different purpose. There should be specifically
defined stepping orders for a single step defining how a single step occurs across the multipel sim spaces."

So csim-1 is shaped like this, not as a two-run special case:

- **A group of N paired sim spaces**, not a pair. Two is the smallest group. The group is its own definition row
  that names its member runs; a run's lock is on the **group's** step, and it waits for every member it reads from.
- **It sits beside the multi-scale architecture, it does not replace it.** `MultiScaleSimulationDefinition` is the
  hierarchy: stages in order, each gated by the results of the one before, with derived values flowing down into
  the next stage's initial conditions (material first, then the pendulum made of it). A paired group is peers at
  the **same** simulated time exchanging state while they all advance. The two compose: a multi-scale stage may run
  a paired group (its `coStep` stage kind is the natural place), and nothing in `stages_json`, its gates or
  `derive` changes.
- **The order of one step is defined data, not an accident of who called first.** The group carries a **step
  order**: the ordered phases of ONE group step, each naming which members act and what they do. For example
  1. `advance` A and B to the sync time (each on its own dt), 2. `post` A, B, 3. `exchange` (each reads what the
  others posted), 4. `advance` C, which reads A and B from this same step, 5. `post` C, 6. `commit` the group step.
  The same members with a different order are a different scheme, and which one is used is said in the run:
  all-advance-then-exchange (every member reads the others' values from the previous sync time) or one-after-another
  (a later member reads an earlier member's value from this step). The order is validated when the group is saved:
  every member appears, nothing reads a value that no earlier phase posts, and a member that never posts cannot be
  read.
- **The lock follows the order.** A member that has done its phase is locked until the group reaches the next phase
  that names it; `waiting-on-pair` becomes `waiting-on-group` and says the phase and the members it waits for.

The test case grows to match: **three** pendulums in a row joined by two springs (three normal modes, still a
closed-form answer), across the 2D and 3D sim spaces, run once with each of the two step orders above. The checks
of the two-pendulum case stay, plus: the stored steps show the phases happened in the stated order, the two orders
give answers that differ by the amount their schemes predict (and both converge on the closed form as the sync
interval shrinks), and an order that reads an unposted value is refused at save.

What csim-1 leaves for later: variable steps, a participant with a foreign clock (a twin), an engine as a participant.
The paired step is the contract those will join.

## 8. Open questions for the owner

- Which machine is the first target: a stepper axis (UNO twin, belt or screw), or the solenoid?
- Should the port and unit contract (gaps 2 and 3) be settled before S2, or drawn from what S2 needs?
