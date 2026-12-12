# Robot arm standards (arc arm) - survey of open-source arms against our catalogue

Dustin, 2026-12-12: "let us go through and download those models and see how compatible they are with what we already
have and what kind of motors and the like they use. I would like to see if they have features we can standardize on."

**Evidence** (all read 2026-12-12; each fact tagged [V] / [I] / [D] / [A]):
- research_notes/robot_arms_servo.md
- research_notes/robot_arms_stepper.md
- research_notes/robot_arms_actuator.md

**Downloads:** shallow clones in `~/mech-app/incoming/robot-arms/` (about 4.5 GB). Nothing from them was run.

## 1. The arms

| Arm | Licence (hardware) | Drive class | Actuators | Bus / supply | Payload, reach | Tool interface | Largest print |
|---|---|---|---|---|---|---|---|
| SO-101 | Apache-2.0 | servo | 6x Feetech STS3215 | TTL 1 Mbps, 5 V / 12 V | 150 g (I), 441 mm | STS horn: 4x M3 on Ø14, Ø7 bore | fits 180 |
| SO-ARM-102 | CERN-OHL-P-2.0 | servo | STS3235 / STS3250 / ST3215, 12 V | TTL 1 Mbps, 12 V | 300 g, 483 mm | STS horn | 3MF only (LFS 404) |
| Koch v1.1 | Apache-2.0 | servo | Dynamixel XL430 x2, XL330 x4 | TTL 1 Mbps (Dynamixel 2.0), 12 V + 5 V | not stated | XL330 horn, M2 | fits 180 |
| PAROL6 | CERN-OHL-S-2.0 | stepper | 6x NEMA17 (20 / 40 / 60 mm); EG17 planetary + printed HTD3M belts | TMC5160, 24 V; CAN to gripper (M8 4-pin) | 0.5-1 kg, 408 mm | 8 mm flange coupler, 4x M4 ~ Ø24 (D) | 230.7 mm (250, or 180 split) |
| BCN3D Moveo | MIT | stepper | NEMA17 / 23 / 14; PG5 planetary; printed T5 pulleys | TB6560 + RAMPS, 24 V | not stated | none | 271 mm box (350) |
| Thor | CC BY-SA 4.0 | stepper | 7x NEMA17 (PG5 on J2 / J3); printed spur + differential wrist (~28:1, D) | A4988 + GRBL, 12 V | 750 g, ~422 mm (D) | 3x M3 on Ø40 | 290 mm (350, or 180 split) |
| OpenArm 2.0 | CERN-OHL-S-2.0 | actuator | Damiao DM-J8009P / J4340P / J4340 / J4310 | CAN-FD 1/5 Mbps, 24 V | 4.1 kg, ~594 mm (D) | DM output 6x M3 on Ø27 | 162 mm (180); mostly machined Al + sheet |
| OpenManipulator-X | **Apache-2.0** (official repo ROBOTIS-GIT/open_manipulator: LICENSE + 42 link meshes incl. OM-X; Dustin checked 2026-12-12) | servo | 5x Dynamixel XM430-W350 | TTL 1 Mbps, 12 V | 500 g, 380 mm | FR12 frames, M2.5 | sim meshes, may not be print-ready |

**Grippers:**

| Gripper | Licence | Drive | Stroke, force | Mount |
|---|---|---|---|---|
| Robonine parallel | CC BY 4.0 (open either way) | 1x STS3215, rack and pinion on 6 mm rods | 84 mm, 120 N | STS horn |
| Grip4SO101 | MIT | GT2 belt on 2x MGN7C | not stated | STS horn |
| SSG-48 | CERN-OHL-S-2.0 | GBM5208 gimbal BLDC, MGN7 | 48 mm, 8-80 N | 54.1 mm spigot + 4x M3 on Ø66; UR coupler = ISO 9409-1-50-4-M6 (D) |
| MSG | CERN-OHL-S-2.0 | NEMA17 + 32DP pinion, MGN7 | 55-155 mm, 31-76 N | same as SSG-48 |

**Reciprocity:** derivatives of CERN-OHL-S and CC BY-SA designs that we distribute stay under the same licence. Closed
bought parts (servos, Damiao motors) are allowed inside them.

## 2. Against our catalogue

- **Already modelled:**
  - ISO 4762 / 10642 / 4026 / 4032 / 7089 fasteners;
  - 608 / 624 / 625 bearings;
  - MGN7 rails;
  - GT2 belts and pulleys;
  - NEMA 14 / 17 / 23 frames;
  - the planetary reducer kind.
- **Same family, new size:**
  - M2 / M2.5 screws;
  - bearings 623, 693, 6812, 16014, MR106 / MR126, 6802, flanged 6803;
  - 4040 and 6060 extrusion;
  - the StepperOnline NEMA17 models;
  - EG17 / PG5 planetaries as rows under the planetary kind.
- **New families:**
  - hobby smart servos (Feetech STS, Dynamixel) and their horns;
  - Damiao joint actuators and their flanges;
  - gimbal BLDC motors;
  - tapered-roller and thrust-needle bearings;
  - HTD3M and T5 belts;
  - flange couplers;
  - heat-set inserts, shoulder bolts, standoffs, dowel pins;
  - bus adapters (Waveshare, U2D2, USB2CANFD) and drivers (TMC5160, STEPFOC);
  - cameras.
- **Openly licensed printed reducers** (fill the gap in our drives catalogue):
  - Thor's printed differential wrist, spur stages and printed ball ring (CC BY-SA, FreeCAD sources);
  - PAROL6's HTD3M belt stages (CERN-OHL-S, STL only);
  - Moveo's T5 pulleys (MIT).

  No printed cycloidal or strain-wave reducer was found.

## 3. Proposed standards (D-arm-1..8; adopt by judgement unless Dustin rules otherwise)

- **D-arm-1 Tool flange, two tiers joined by printed adapters.**
  - Small tier: the STS3215 horn pattern (4x M3 on Ø14, Ø7 bore). The SO-101 jaw and three grippers already share it.
  - Arm tier: ISO 9409-1. Proposed size 31.5-4-M5 for desktop arms, with an adapter to 50-4-M6 (the SSG-48 UR
    coupler).
  - The kit-container gripper is designed once, on the arm-tier flange.
  - **Owed:** the ISO 9409-1 dimensions from a citable source (both researchers quoted them from memory); the PAROL6
    flange and the STS horn circle measured on their STEP files.
- **D-arm-2 Three actuator classes,** each a family of catalogue rows that carries its output flange pattern:
  - servo-class: Feetech STS (Dynamixel as second vendor);
  - stepper-class: NEMA17 at 20 / 40 / 60 mm with a bought planetary or a printed stage;
  - actuator-class: Damiao DM-J43xx / J8009, with their flange patterns 6x M3 Ø27, 6x M3 Ø50, 6x M5 Ø32, 6x M4 Ø90.

  Our own joint designs copy these patterns so they swap.
- **D-arm-3 Bus and power:**
  - servo-class: TTL half-duplex 1 Mbps, followers at 12 V, leaders at 5 V;
  - everything else: 24 V + CAN / CAN-FD;
  - grippers: one fixed M8 4-pin pinout, 24 V + CAN (PAROL6's maker warns its two cable variants can damage the
    robot).
- **D-arm-4 Fasteners and bearings:**
  - fasteners: ISO 4762 M2 / M3 / M4, plus M3 heat-set inserts;
  - bearings: 623 / 625 / 608 for small joints, 68xx thin bearings for big bores;
  - new rows only where an arm needs them.
- **D-arm-5 Base:** M6 holes on a 30 mm grid (OpenArm; lines up with our 3030 extrusion), with printed adapters for
  clamp-mounted arms.
- **D-arm-6 Printed reducers:** catalogue Thor's differential wrist and spur stages and PAROL6's HTD3M stages as
  openly licensed reducer designs under our reducer kinds. Long-term limits (wear, creep, continuous duty) are unknown:
  no repo gives them.
- **D-arm-7 First arms to model:**
  - SO-101: cheapest, servo-class, sets the 150 g drawer limit;
  - PAROL6: stepper-class, most catalogue overlap, ISO-adaptable gripper;
  - OpenArm: reference for the heavy class.
- **D-arm-8 (Dustin checked, 2026-12-12): OpenManipulator-X is open under Apache-2.0** from its official GitHub repo.
  - The repo's LICENSE covers the software, the URDF and 42 link meshes (OM-X and its leader / follower variants).
  - The meshes are simulation models: they may be simplified and include servo bodies, so they are not assumed to be
    print-ready.
  - The separately published print files (Onshape, Thingiverse) show no licence and are not used.
  - The KitHandler row stays open; only its licence text changes (it cited the CC BY site footer).

## 4. Phases

- **arm-1:**
  - catalogue rows for the three actuator classes, the flange patterns, the new bearing / fastener sizes and the
    printed reducers;
  - KitHandler rows linked to their arm rows;
  - correct the OM-X licence text to Apache-2.0 (official repo).
- **arm-2:** flange adapter generator (small tier to ISO tier), with a fit check against KitGripOption.
- **arm-4 (Dustin, 2026-12-12: "if it is possible to regenerate all parts from math definitions now, then it is
  fine. If not we have more math definitions to flush out"):** math definitions for every arm part, so any part
  regenerates from rows.
  - **Not possible yet.** Today only belt / pulley pitch geometry and rail / bushing dimensions exist as math or rows.
    Arm links, servo horns, flange couplers, printed reducers (Thor differential, PAROL6 HTD stages), brackets and
    grippers do not.
  - Each part becomes a parametric generator (part math-model rows, at-* PartArchetypeDefinition).
  - The downloaded CAD (~/mech-app/incoming/robot-arms) is the reference our generated geometry is compared against
    (bounding box, hole patterns, mass).
  - **Downloads stay,** including the OpenArm release tarballs, until every part regenerates and matches.
- **arm-3:** SO-101 and PAROL6 as MechAssembly rows (bill of materials, kit them with maker_kits).
