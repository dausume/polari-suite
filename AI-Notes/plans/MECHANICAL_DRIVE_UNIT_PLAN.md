# Mechanical Drive Units (arc mdu)

Dustin, 2026-12-27: "a pretty good new open source reference engine for combining encoder, engine, and gearbox into
one Mechanical Drive Unit. Please Look into YH-JM1 and the YHorizon-Robot open source software and hardware ... for
robotics portions send them to isle ... for engine stuff please take that yourself and incorporate that into new
models for electric engines we can modulate on while ensuring to take account for material differences and the fact
those materials may be non-abundant, but we can still use the design for studies and modulation."

## Source and licence

- YHorizon-Robot/YHorizon-JM @ f201eae4 (2026-12-17). firmware/host-rs/sdk/tools GPL-3.0-only; mechanical/hardware/
  images/docs CERN-OHL-S-2.0. Open, commercial use allowed, strongly reciprocal. A commercial licence exists; not needed.
- whole_body_tracking (same org): an unchanged fork of HybridRobotics/whole_body_tracking, MIT. Robotics: isle.
- YHorizon-HALL-Lab: no licence -> all rights reserved, not used.
- Only facts are taken (dimensions measured from STEP, values in board_config.h / README / gear drawings); no code or
  text copied, so nothing of ours becomes a derivative.

## Split

- isle: arm joints, CAN Motor Protocol V1.0, SDKs (Python / C / Rust host), group sync. Hand-off sent 2026-12-27 with
  the row names; isle will link arm-joint rows to the drive unit rows and keep CAN binding as control-space rows.
- econ (this arc): motor + gearbox + encoder rows and engines.

## Built (mdu-1, local commit, not pushed)

- Topology radial-outer-rotor-spm; engine motors.custom.spm_radial:
  - spm card: Carter (1900, public domain) + linear-recoil load line -> gap field; star-of-slots x pitch factor;
    K_t = 1.5 p lambda (the firmware's relation); turns back-solved from the stated K_t (no turn count is published)
    and checked against the stated R (implied wire 0.30 mm JM1, 0.39 mm JM2); dq voltage-limited speed; demag
    estimate at peak current.
  - variants: magnet (9 rows incl. NdFeB reference-only) x thickness (x1/x2/x3, outer rotor grows outward) x
    conductor (Cu / Al): 54 per motor, every one kept with status.
  - drive unit card: planetary stages through gears.custom.planetary (build rules + planet clearance), output torque /
    speed (ideal gearing), vernier encoder span (gcd rule).
- Class MechanicalDriveUnitDefinition; rows mdu-yh-jm1, mdu-yh-jm2; designs spm-yh-wk4310h-ref, spm-yh-wk5515h-ref.
- Measured (FreeCAD): both motors 24 slots / 28 poles, outer rotor. WK4310H: tip r 21.75, gap 0.55, arc magnets
  1.2 x 3.6 x 10. WK5515H: tip r 27.3, gap 0.29, flat magnets 1.3 x 5 x 15. JM1 gears 12/36/84 m0.5 (3 planets,
  45 steel hardened, 5 mm face); JM2 14/16/46 m0.5 + 15/45/105 m0.6, 3 planets each.
- Checks: selftest 21/21 (ratios 8 and 240/7, encoder spans 3.875 and +/-0.452 turns match the README; the JM1 measured
  5 N m sits under the ideal 5.9 N m peak).

## First results (MODEL, NdFeB grade assumed at the opt-ndfeb row's 1.3 T)

Same geometry, copper, motor-side:

| Motor | Magnet | K_t N m/A | rated torque N m | vs NdFeB | demag |
|---|---|---|---|---|---|
| WK4310H | NdFeB x1 | 0.230 | 0.391 | 1 | ok 2.35 |
| WK4310H | sintered hexaferrite x1 | 0.069 | 0.117 | 0.30 | ok 1.80 |
| WK4310H | sintered hexaferrite x3 | 0.091 | 0.155 | 0.40 | ok 4.1 |
| WK4310H | AlNiCo x1 | 0.113 | 0.192 | 0.49 | REFUSED 0.26 |
| WK5515H | NdFeB x1 | 0.140 | 0.350 | 1 | ok 3.8 |
| WK5515H | sintered hexaferrite x1 | 0.042 | 0.105 | 0.30 | ok 3.1 |
| WK5515H | sintered hexaferrite x3 | 0.050 | 0.124 | 0.35 | ok 7.9 |

Aluminium winding: rated torque x 0.78 (equal copper loss). Rewinding changes speed, not torque per copper loss.

## Not modelled / owed

- Iron and magnet eddy losses (no efficiency), tooth saturation (STEP merges core and coils), cogging, temperature.
- Gear losses and tooth strength (no cited efficiency or bending factor table yet); JM2 gear materials / face widths
  unknown.
- Magnet grade, lamination steel, conductor and turns are not stated by the source (assumed / back-solved).

## mdu-2..5 (2026-12-27, Dustin: "Gears likely the next priority, then 3 then 4 then 1"; local commits, not pushed)

- mdu-2 d951f0d9 gears.custom.gear_strength: Lewis bending on MEASURED tooth profiles, line-contact pressure, NASA
  TP-1622 sliding loss, planetary efficiency (Actuators 2026 15(7):396, CC BY). Rated against a 260 MPa medium-carbon
  steel PROXY (Materials 2021 14(15):4318, CC BY); no open 45-steel or pitting limit found.
  Peak: JM1 5.74 N m, 97.4 %, bending margin 2.2 (0.74 if one planet carries all); JM2 22.9 N m, 95.3 %, 1.6 (0.53).
- mdu-3 4f1ca136 motors.custom.spm_fem: hexaferrite / NdFeB K_t 0.30-0.34 (JM1), 0.33-0.37 (JM2) over tooth widths
  0.35-0.55. NdFeB saturates JM2's shell (2.1 T) and JM1's tooth tips (2.0 T); ferrite stays under 0.8 T there.
  Cogging not reported (mesh bias as large as the effect).
- mdu-4 e461c8c1 motors.custom.spm_thermal, 100 C hot spot, 40 C air, epoxy-potted, mounting carries no heat.
  JM1 current vs firmware 1.7 A: bare 0.62, 8 mm fins 0.99, fins + fan 1.43. JM2 vs 2.5 A: 1.15, 1.75, driver limit.
- DATA CONFLICT: stated inductance and stated K_t disagree for both motors (field: JM1 2.3-2.6 mH vs 0.45 stated; JM2
  0.26-0.30 vs 2.0). K_t kept (slot fit, JM1's measured 5 N m). JM2 torque is low confidence until K_t is measured.
  isle simulated JM1's current loop at 0.45, 2.3 and 2.6 mH (2026-12-27): upstream's bench figures do not settle it
  (0.92 ms at 350 Hz fits all three; 8.2 % overshoot at 425 Hz sits between 0 % and 18 %; the 0.34 ms rise fits none;
  isle's model has no feedback filter or delay). L stays UNRESOLVED until a unit is measured.
- mdu-5 ferrite routes, torque at equal copper heat vs as-built NdFeB:

| Route | JM1 | JM2 | Rotor OD mm (JM1 / JM2) |
|---|---|---|---|
| swap only | 0.31 | 0.34 | 49 / 60 |
| slim teeth | 0.38 | 0.40 | 49 / 60 |
| slim teeth, 3x magnets | 0.45 | 0.45 | 54 / 65 |
| the same, 2x stack | 0.71 | 0.69 | 54 / 65 |
| slim teeth + 3.33:1 stage (at the output) | 1.28 | 1.35 | 49 / 60 |
| spoke 6 mm | 0.49 | 0.59 | 57 / 67 |
| spoke 10 mm | 0.61 | 0.79 | 65 / 75 |
| spoke 10 mm, 1.5x stack | 0.80 | 1.03 | 65 / 75 |

  Spoke rows are 'bound': 0.1-4.4 % of the magnet passes coercivity at sharp corners. Not in any row: iron loss (the
  geared route runs the motor 3.3x faster), saturation under load (loaded_over_linear 0.87-0.98).

## mdu-6/7 (2026-12-27; local commit 1367cd4b, not pushed)

MODEL, 2-D. Continuous OUTPUT torque N m at the as-built output speed, 100 C hot spot, 8 mm fins, still air,
pessimistic steel loss. No bench test.

- mdu-6 steel loss at speed (motors.custom.spm_iron): slim-teeth ferrite + 3.33:1 at 1x output speed keeps 1.14 (JM1) /
  1.23 (JM2) of as-built NdFeB, before 2-3 % extra stage loss. The geared route holds.
- CORRECTION (mdg-1, 2026-12-27): the mdu-7 absolute torques below should be about 15 % higher (copper share and flux came from
  different turn counts); checked on as-built NdFeB and the straight ferrite swap, both units. Ratios stand. See
  MECHANICAL_DRIVE_GENERATOR_PLAN.md, mdg-1.
- mdu-7 shape search (motors.custom.spm_search): 81 points per case, same rotor OD, bore, stack and gap; best of each
  re-run on a finer mesh (moved by at most 4 %):

| Case | JM1 | JM2 |
|---|---|---|
| NdFeB, as-built shape | 2.59 | 17.1 |
| NdFeB, re-shaped | 2.83 | 21.0 |
| NdFeB, re-shaped + 4.8:1 stage | 7.68 | 70.4 |
| ferrite, as-built shape | 0.83 | 6.00 |
| ferrite, re-shaped | 1.18 | 9.80 |
| ferrite, re-shaped + 4.8:1 stage | 4.48 | 41.6 |
| output gears at zero bending margin | 12.7 | 36.1 |

- Direct swaps, as-built shape (coarse mesh), ratio to NdFeB JM1 / JM2: sintered hexaferrite 0.32 / 0.35, SrFe12O19
  0.31 / 0.35, BaFe12O19 0.31 / 0.34, aligned bonded ferrite 0.21 / 0.23, geopolymer-bonded ferrite 0.10 / 0.11.
  BOUND (demagnetise, torque not usable): AlNiCo 100 % of the magnet area, Fe16N2 86-100 %, MnAl 8-12 %; also bound in
  the ferrite shape.
- Best ferrite shapes: JM1 spoke 24 slots / 20 poles, 4.48 mm deep; JM1 geared surface 36/30, 1.90 mm magnets; JM2
  spoke 36/42, 4.01 mm deep (geared: the same shape). Magnet mass: ferrite 18 / 31 g against 9 / 20 g NdFeB as built.
- LIMITS: JM2 geared results exceed its output gears. The 4.8:1 stage also cuts the encoder's absolute range to
  3.875/4.8 = 0.81 output turns on JM1 (0.90/4.8 = 0.19 on JM2), so absolute output position is lost; JM1 needs an extra
  ratio of 3.875 or less, or another encoder arrangement. 4.8 is the top of the searched ratios, and several winners sit
  on range edges, so these are not proven optima. Rotor loss is not computed for spoke rotors and NdFeB eddy loss is not
  counted. Part of the steel at many winners is above the 1.5 T loss fit (extrapolated). JM2 K_t still low confidence.

## Proposals (not started)

1. Search with the gear limit and encoder range as constraints (first use of arc mdg).
2. The extra stage as a real drive unit row (tooth data, length, gear check).
3. Spoke rotor with set-back or chamfered magnet edges.
4. Hardness-based limits for 45 steel once an open source is found.
