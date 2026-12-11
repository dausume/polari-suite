# Mechanical drives and mechanical gantries (arc mgt)

## 1. Rulings (Dustin 2026-12-08)

- **Model:** a gantry axis is a MECHANICAL GUIDE × a MECHANICAL DRIVE, arranged in a MECHANICAL GANTRY LAYOUT
  ("I agree").
- **Prefixes:** "preface everything with mechanical or mech". Classes are `Mech*`; row names and vocabulary values
  are `mech-*`.

## 2. Built (mech module)

**`MechDriveKind`** (13):

| Function | Drives |
|---|---|
| speed reducers | spur-gear-train, planetary, cycloidal, strain-wave, worm, belt-reduction, capstan |
| rotary-to-linear | belt-linear, lead-screw, ball-screw, rack-pinion |
| other | direct-linear-motor, none |

- gear_type_ref points at the gears module type where one exists.
- Cycloidal, planetary and belt carry the How To Mechatronics bench numbers (reference only).
- Strain-wave and capstan are named kinds with no geometry.

**`MechLinearGuideKind`** (5):
- profile-rail (rail-mgn);
- round-rod-bushing (rod + lm-bushing);
- v-wheel-extrusion (extrusion; GAP: no V-wheel family);
- plain-slide;
- drawer-slide.

**`MechGantryLayoutKind`** (5):
- single-axis, cartesian;
- corexy and h-bot (coupled belt: belt drives only on X/Y, 2 XY motors);
- bridge-dual-y.

**`MechGantryDefinition`** (5 examples):
- CoreXY MGN9/GT2;
- Z TR8x8 on 8 mm rods;
- bridge SFU1610 on MGN15;
- drawer guide-only;
- V-wheel/belt (shows the gap).

**`MechPartFamily ballscrew-sfu`:**
- SFU1610 from the vendored NopSCADlib leadnuts.scad tuple (GPL-3.0-or-later, commit 00ec289);
- the only ball nut in that source; SFU1204/1605 need a cited source;
- max length 1500 is a KNOB.

**Engine `mech/custom/mech_gantry.py`:**
- `gantry_check` and `all_gantries`.
- Refuses:
  - a speed reducer used as an axis drive;
  - a non-belt drive in a coupled layout;
  - travel + carriage beyond the guide family's length limit;
  - uncatalogued sizes.
- Derives travel per motor revolution: belt = teeth × pitch; screw = lead.
- States guide-only axes.
- Carries guide gaps.
- Scope: kinematic / catalogue consistency only.

**Analyses:** `mech-gantry-check`, `mech-gantry-check-all` (+ `mech-run-*`, on the `[MclSolutionSeed]` upsert pass).

**Selftest:** `mech_gantry_selftest` 33/33.

## 2b. Motor joined to an axis (mgt-2, Dustin 2026-12-08)

Ruling: "show gantry behavior with a joined motor, having behavior with both a motor and a drive in between to
modulate torque on a gantry would also be a useful sample".

**Row `MechAxisDriveTrain`:** gantry + axis + catalogue motor + ordered mechanical reducer stages
(`mech_stages_json`: drive_ref, ratio, efficiency, basis, source) + the stated load (moving mass, vertical, target
acceleration).

**Engine `mech/custom/mech_drivetrain.py`** (`drivetrain_check`, `all_drivetrains`), per pull-out curve point:
- v = n / i × s;  F = k × 2π T i η_r η_lin / s (N = J per metre);  usable = MARGIN × F.
- needed = m g [vertical] + (m + k J_rotor (2π i / s)²) a.
- k = axis motor count; on CoreXY / H-bot a pure X or Y move uses both motors (x = (a + b)/2 → forces add).
- lead-screw η derived from the thread (lead angle vs μ' = μ / cos 15°); the same comparison says whether it
  back-drives. Belt η 0.95 (knob, low end of the measured two-stage belt figure); ball screw 0.90 (knob).
- Knobs: MECH_STEPPER_TORQUE_MARGIN 0.5, MECH_LEADSCREW_FRICTION 0.15 (no sources held).
- Refuses: a non-reducer as a stage; a motor with no published curve; a load it cannot move at the lowest curve
  speed; a reducer whose reference build FAILED endurance (cycloidal, ~2 h: long-term limits are hard).
- Gaps: reducer output torque rating, reducer inertia, ≥ 1 week endurance.
- Vertical axes: says whether the load falls when unpowered.

**Samples (6):** CoreXY X (2 × MS17HD6P4200), Z TR8x8 (4118M-01), bridge Y SFU1610 (2 × ST5918L3008-A), and the
new `mech-gantry:lift-belt-mgn12` lifting 5 kg three ways: direct (refused), 16:1 planetary (works with gaps),
15:1 cycloidal (refused, endurance). Finding: through 16:1 the motor's rotor reflects as ~52 kg at the carriage.

**Analyses:** `mech-axis-drivetrain-check`, `mech-axis-drivetrain-check-all`. **Selftest:** `mech_drivetrain_selftest`
22/22.

## 3. Open

- **V-wheel part family:** needs an openly licensed dimension source.
- **Ball screw sizes:** more than SFU1610.
- **Rack / pinion:** a catalogue family.
- **Strain-wave and capstan:** geometry.
- **Load / speed:** done for steady pull-out (2b). Still open: stiffness, belt stretch, screw whip / critical
  speed, resonance, reducer torque ratings, and linking the belt search (belt-1) choices into trains.
