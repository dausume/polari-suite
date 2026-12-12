# Robot arms survey: stepper-driven group (arc kit-1e, robot handling of kit containers)

Date read: 2026-12-12. Scope: PAROL6, SSG-48 gripper, MSG gripper (Source Robotics), BCN3D Moveo, Thor (AngelLM).
Tags: [V] from the repo / maker file or maker site; [I] third party; [D] derived by me (method stated); [A] assumption.
Downloaded files were treated as untrusted data: nothing in them was run. Parsers (read-only) are in
`<scratchpad>/arm_scripts/` (`stl_fit_stepper.py`, `step_circles.py`, `threemf_bbox.py`, plus the shared
`stl_bbox.py`, `xlsx_dump.py`, `urdf_joints.py`), all run with `python3 -I`. PDFs were read with `pdftotext`.

## 0. Downloads

| Repo | Path | Size on disk | Commit (date) | Method |
|---|---|---|---|---|
| Source-Robotics/PAROL6-Desktop-robot-arm | ~/mech-app/incoming/robot-arms/PAROL6-Desktop-robot-arm | 451 MB (gh size 147 MB) | bfa5555 (2026-12-01) | clone --depth 1 |
| Source-Robotics/SSG-48-adaptive-electric-gripper | ~/mech-app/incoming/robot-arms/SSG-48-adaptive-electric-gripper | 251 MB (gh 127 MB) | 6a4d6d2 (2026-12-01) | clone --depth 1 |
| Source-Robotics/MSG-compliant-AI-stepper-gripper | ~/mech-app/incoming/robot-arms/MSG-compliant-AI-stepper-gripper | 61 MB (gh 30 MB) | 0f02794 (2026-11-24) | clone --depth 1 |
| BCN3D/BCN3D-Moveo | ~/mech-app/incoming/robot-arms/BCN3D-Moveo | 279 MB (gh 100 MB) | 0866a92 (2016-10-03) | clone --depth 1 |
| AngelLM/Thor | ~/mech-app/incoming/robot-arms/Thor | 451 MB | 286b081 (2025-05-09) | gh size 2.86 GB is history; HEAD tree only 286 MB, so cloned `--depth 1 --filter=blob:none` and checked out HEAD (full tree, no history) |

Also used, not in the repos:
- PAROL6 URDF and DH notes from Source-Robotics/robot_descriptions @340171f (the commit the PAROL6 repo pins) and `urdf/parol6_description/parol6_flange.urdf`, saved to `<scratchpad>/rd/`. This is a maker file, so [V].
- Thor BOM, 3D printing guide and firmware pages from the maker site, http://thor.angel-lm.com/documentation/{bom,3d-printing-guide,firmware,electronics}/, saved to `<scratchpad>/thor_web/`. This is the maker site, so [V]. The repo itself has no BOM.

## 1. Licences

| Item | LICENSE file | Covers | Open under our rule? |
|---|---|---|---|
| PAROL6 | `LICENSE` = "CERN Open Hardware Licence Version 2 - Strongly Reciprocal" (CERN-OHL-S-2.0) [V] | README: "everything in this repository except the firmware": STL, BOM, build instructions, print table, models [V] | YES (commercial use and derivatives allowed, reciprocal) |
| PAROL6 firmware | `PAROL6 control board main software/LICENSE` = GNU GPL v3 [V] | firmware and test firmware; the bundled libs (TMCStepper, AccelStepper, SerialFlash) keep their own licences [V] | YES |
| PAROL6 history | README: "Until 4 November 2026 the whole repository was under GPL-3.0" [V] | - | either way YES |
| PAROL6 control board | sold by Source Robotics; no PCB sources in this repo [V] | - | board design NOT in repo (gap) |
| SSG-48 | `LICENSE` = CERN-OHL-S-2.0 [V]; README: "Until 4 November 2026 it was under Apache-2.0" [V] | whole repo (mechanical; the driver firmware lives in a separate Spectral repo) | YES |
| MSG | `LICENSE` = CERN-OHL-S-2.0 [V] | whole repo (no firmware of its own; runs the STEPFOC driver firmware from a separate repo) [V] | YES |
| BCN3D Moveo | `LICENSE` = "The MIT License (MIT) Copyright (c) 2016 BCN3D Technologies" [V] | whole repo: SolidWorks CAD, STL, BOM, manual | YES |
| Moveo firmware | the bundled Marlin sources carry GPL headers (e.g. Marlin_main.cpp, planner.cpp) [V] | FIRMWARE/Marlin_BCN3D_Moveo | YES (GPL), stock Marlin |
| Thor | `LICENSE` = "Attribution-ShareAlike 4.0 International" (CC BY-SA 4.0) [V]; README: "All source files published under CC-BY-SA-4.0" [V] | FreeCAD sources, STEP, STL, mods | YES |
| Thor ControlPCB | separate repo AngelLM/ThorControlPCB (KiCad), not downloaded [V site] | - | not checked |
| Thor alt board Fly Super8Pro | the maker says it is "not OpenSource" [V site] | - | NOT open (bought part only) |

Our rule: all five are open. CERN-OHL-S and CC BY-SA are share-alike, so derivatives must stay under the same licence.

## 2. Bills of materials (bought parts)

### 2a. PAROL6 (BOM/README.md [V]; joints mapped from firmware `motor_init.cpp` and `constants.h` [V])

Per joint:

| Joint | Motor [V BOM] (mapping [D] from the firmware current limits and BOM counts) | Reducer [V firmware `reduction_ratio`] | Drive | Homing sensor |
|---|---|---|---|---|
| J1 base yaw | 17HS24-2104S NEMA17, 42x42x60, 65 Ncm, 2.1 A, 1.8 deg (fw max 2000 mA) | 6.4 = 96/15 (fw comment) | HTD3M belt 396 mm x 6 mm, bought 15T pulley (5 mm bore) driving a 96T printed pulley in the turret [D] | inductive [D] |
| J2 shoulder | 17HS24-2104S (fw 2000 mA) | 20 | bought EG17-G20 planetary (StepperOnline EG series, BOM link "backlash 20 arc-min"), shaft coupler direct | ZW12-3 limit switch [V manual] |
| J3 elbow | 17HS16-2004S1, 42x42x40, 45 Ncm, 2 A (fw 1900 mA) | 18.095 = 20 x 38/42 | EG17-G20 planetary, then HTD3M belt 342 mm over printed 42T and 38T pulleys | limit switch [V] |
| J4 forearm roll | 17HS16-2004S1 (fw 1700 mA, "enclosed") | 4 | HTD3M belt 201 mm, bought 12T pulley to printed J4_output_pulley (48T [D]) | inductive [D] |
| J5 wrist pitch | 17HS16-2004S1 (fw 1700 mA) | 4 | HTD3M belt 246 mm, bought 12T pulley to printed HTD3_48_J5_pulley (48T) | limit switch [V] |
| J6 tool roll | 17HS08-1004S, 42x42x20, 16 Ncm, 1 A (fw 965 mA) | 10 | bought EG17-G10 planetary ("backlash 15 arc-min") | inductive [D] |

All parts:

| Category | Parts [V] |
|---|---|
| Motors | 6 x NEMA17, 1.8 deg, StepperOnline: 1 x 17HS08-1004S, 3 x 17HS16-2004S1, 2 x 17HS24-2104S. No encoders: open loop ("open-loop hardware", robot_descriptions DH/ACTUATION) [V] |
| Gearboxes (bought) | 2 x EG17-G20 (20:1), 1 x EG17-G10 (10:1), NEMA17 input. Cheaper option: StepperOnline MG series (more backlash) |
| Belts | HTD3M, 6 mm wide, closed: 396, 342, 201, 246 mm |
| Pulleys (bought) | 2 x HTD3M 12T (5 mm bore, 10 mm wide); 1 x HTD3M 15T (5 mm bore) |
| Couplers | 3 x rigid "shaft coupler, 8 mm hole, M4 screw holes" (flange type; one of them is the tool flange on J6, see section 4) |
| Bearings | 1 x AXK3552 needle thrust 35x52x4 with washers; 5 x NSK HR32906J tapered roller (J3, J4, J5); 4 x NSK HR32907J tapered roller (J1, J2); 20 x 3x8x4 and 20 x 3x10x4 ball bearings as belt tensioners (3x8x4 = 693ZZ size, 3x10x4 = 623ZZ size [D]) |
| Fasteners (ISO 4762 unless noted) | M4: x10 (20), x14 (10), x16 (30), x50 (10). M3: x8 (50), x12 (30), x14 (30), x16 (10), x25 (10), x35 (10). M2x10 (10). M3x8 low head, 2 mm head (10). M3x6 pan Phillips (10). M3x15 countersunk (2). M3 nut ISO 4032 (10). M3 brass inserts 6 mm (4). Screws mostly tapped straight into printed holes [V manual] |
| Small-bed option | dowel pins 4x18 (3) and 6x22 (4), two-part epoxy |
| Electronics | PAROL6 control board (bought from Source Robotics; STM32F446RE per platformio env `genericSTM32F446RE` [V]); 6 x TMC5160 drivers; 24 V 5 A PSU (Mean Well EDR-120-24 link); 3 x ZW12-3 limit switches; inductive sensors: 4 mm NPN NO, GX-F8A, M5 NPN NO; NC e-stop + PG7 gland; Noctua NF-A4x20 5 V fan; GX16 2-pin power connector; XT30; USB-B; M8 4-pin female gripper connector; firmware 32 microsteps (`MICROSTEP 32`) |
| Bus | USB to PC; CAN to the electric gripper over the M8 4-pin connector (`coms_CAN.cpp`) [V] |
| Pneumatic option | MHZ2-16D gripper, 24 V 5/2 valve, PC4-M5 fittings, 4 mm tube; vacuum cup + inline generator |
| Prices | none in the repo BOM (affiliate links only) |

### 2b. SSG-48 gripper (BOM/README.md + legacy PDF [V])

Not a stepper: it uses a BLDC gimbal motor.

| Category | Parts [V] |
|---|---|
| Motor | 1 x GBM5208-75 gimbal BLDC (datasheet in repo: 12-16 V, about 15 ohm). Direct drive, no gearbox: a printed pinion ("gripper gear") on the motor drives the jaws [V manual] |
| Driver / bus | Spectral micro BLDC driver (Source Robotics), 24 V, CAN. Cables: XH 2.54 2P for 24 V, ZH 1.5 2P for CAN, M8 4-pin male. 100K NTC 3950 thermistor in the windings (stops at 75 C). 6x2.5 mm diametric magnet for the encoder |
| Linear guide | 1 x MGN7 rail 100 mm, 2 x MGN7C carriages |
| Coupler | 1 x rigid flange shaft coupler, 8 mm bore, M4 holes (the PAROL6 J6 interface) |
| Fasteners | M2.5x8 (4), M2x4 (8), M3x5 cheese head (5), M2x10 (1, legacy list 3+1), M3x8 cheese head (7), M4x10 (4), M3x12 (4), M3x10 (4); M3 brass inserts 4.5 OD: 3 mm long (1), 5 mm long (15) |
| Bearings | V2 "large bearing" body: the bearing is NOT listed in the BOM (gap) |
| Specs [V README] | stroke 48 mm; grip force 8-80 N; jaw speed 180 mm/s; 440 g |

### 2c. MSG gripper (BOM.md [V])

| Category | Parts [V] |
|---|---|
| Motor (choose 1) | NEMA17 1.8 deg: 17HS08-1004S (21.5 mm, about 31 N grip), 17HS16-2004S1 (40 mm, about 50 N), 17HS24-2104S (60 mm, about 76 N), at 1.5 / 2.0 / 2.1 A [V VERSIONS.md]. These are the same three motor models as PAROL6 |
| Driver / bus | STEPFOC closed-loop FOC stepper controller (Source Robotics), 24 V, CAN; magnetic encoder (6x2.5 mm diametric magnet + 8x2.5 or 8x3 magnet); 100K NTC; OV9732 camera, 100 deg |
| Transmission | bought 32P (32 DP) 21T pinion for a 5 mm shaft, meshing with racks on the jaw carriers [D from parts]; MGN7 rail 100, 150 or 200 mm + 2 x MGN7C. Stroke 55 / 105 / 155 mm |
| Coupler | 1 x rigid flange coupler, 8 mm bore, M4 holes (same part as SSG / PAROL6) |
| Fasteners | M3 nut (1), M4x10 (2), M3x6 cheese head (4), M3x25 (4), M3x8 (6), M2x10 (1), M2x4 (8), M2.5x8 (6), M2x6 (4); motor screws M3x22 / x40 / x60 by motor (4); M3 brass inserts 5 mm (8) |
| Other | thermal cement; sponge tape 30x1 mm |
| Specs [V README] | 31-76 N; 190 mm/s; 380 g with the 150 mm rail |

### 2d. BCN3D Moveo (BOM PDF + User Manual PDF [V]; joint mapping from the manual assembly steps [V])

5-axis arm plus a servo gripper.

| Joint | Motor [V] | Reducer / drive [V parts; ratio NOT stated] |
|---|---|---|
| J1 base yaw ("Large nema 17") | SM42HT47-1684, NEMA17, 1.8 deg, 1.68 A, 3600 g.cm (about 0.35 Nm) | T5 belt; bought T5 10T pulley (5 mm bore) to a printed pulley on rotary plate 1M2A. Turntable "Sistema rodaments" = 8 x 625ZZ on 5x10 spacers + 2 x 608ZZ on an M8x65 pivot [V manual] |
| J2 shoulder | 2 x SM57HT112-3004A, NEMA23, 112 mm, 8 mm flat shaft, 3 A, 28 kg.cm | T5 belts; 2 x T5 14T pulleys (8 mm bore) to a printed pulley; 134 mm smooth bar as the axle |
| J3 elbow | 17HS19-1684S-PG5, NEMA17 + bought 5:1 planetary (0.35 deg/step, 2 Nm, 1.68 A) | 5:1 gearbox then T5 belt; 14T 8 mm pulley; 114 mm smooth bar |
| J4 forearm roll | SM42HT33-1334, NEMA17 34 mm, 1.33 A, 2200 g.cm | direct: 5-8 mm rigid coupling + M8 x 42 mm rod |
| J5 wrist pitch | SM35HT36-1004A, NEMA14, 1 A, 1400 g.cm | T5 belt; T5 10T pulley (5 mm bore); 80 mm smooth bar |
| Gripper | servo, 180 deg, 55 g, 13 kg.cm (the CAD names a Futaba S3003) | printed spur gear pair (servo gear + idler gear) |

All parts:

| Category | Parts [V] |
|---|---|
| Belts | Breco T5, 16 mm wide, 1.8 m total (cut to length) |
| Bearings | 10 x 608ZZ; 8 x 625ZZ; 9 x 624ZZ; 3 x 623ZZ (belt tensioners T2M1/T3M1/T4M1); sintered bronze ("selfoil") bushings: 8 x 5x8x10, 2 x 8x12x20 |
| Shafts | chrome smooth bar (8 mm per CAD names) 134, 114, 80 mm; M8 rod 42 mm |
| Electronics | Arduino Mega 2560 + RAMPS 1.4; 6 x TB6560 drivers; 24 V 320 W PSU; 24-to-12 V converter; 24 V fans 80x80 and 50x50; IEC cable; USB. No endstops and no encoders in the BOM (gap). Stock Marlin (MOTHERBOARD 33 = RAMPS) |
| Fasteners (metric; head type not stated) | M3: x8 (4), x10 (30), x12 (6), x16 (13), x20 (4), x25 (5), x30 (2), x35 (4), x40 (7). M4: x10 (2), x12 (2), x16 (8), x20 (3), x25 (4), x30 (8), x40 (4), x45 (6), x60 (4). M5: x14 (120), x20 (8). M8x65 (1). Nuts: M3 (30), M4 (4). Locknuts: M4 (18), M5 (16), M8 (2). M3 washers (10). Brass inserts M3 (20), M4 (3) |
| Base | wood board 550 x 550 x 16 mm |
| Prices | none |

### 2e. Thor (maker site BOM page [V site]; repo has no BOM)

7 steppers for 6 DOF plus a servo gripper.

| Joint (G-code axis) | Motor [V site BOM links] | Reducer [V parts]; total ratio [D] from GRBL steps/deg on the firmware page, with 1/16 microstep [A] (A4988, ControlPCB has 24 jumpers for 8 drivers = 3 each = MS1-3 all set) and 3200 microsteps/rev = 8.889 steps/deg |
|---|---|---|
| Art1 yaw (A, 44.5 steps/deg) | 17HS15-0404S, NEMA17 39 mm, 40 Ncm, 0.4 A, 12 V | GT2 belt / printed gear (Art1GearMotor); total about 5.0:1 [D] |
| Art2 roll, 2 motors (B and C, 270, must match) | 2 x 17HS13-0404S-PG5, NEMA17 33 mm + bought 5:1 planetary (site says 121.2 Ncm) | 5:1 gearbox, then printed gears (Art2MotorGear x 2); total about 30.4:1 [D] |
| Art3 roll (D, 265) | 17HS13-0404S-PG5 | 5:1 gearbox, then GT2 belt (Art3Pulley + 2 tensioners); total about 29.8:1 [D] |
| Art4 yaw (X, 20) | 17HS13-0404S1, NEMA17 34 mm, 26 Ncm, 0.4 A | printed gears (Art4MotorGear to Art4TransmissionColumn); total about 2.25:1 [D, low; check] |
| Art5 + Art6 wrist (Y and Z, 250 each) | 2 x 17HS13-0404S1 | printed differential gearset (Art56SmallGear x 2, Art56GearPlate). The site says "Y, Z ... will rotate the wrist (5th & 6th Art)". Total about 28.1:1 [D] |

All parts:

| Category | Parts [V site] |
|---|---|
| Belts and pulleys | GT2 6 mm: 2 x closed 208 mm (104 T), 1 x open 1000 mm. Pulleys GT2 20T 5 mm bore (3), 40T 5 mm bore (2) |
| Bearings | 1 x 16014ZZ (thin deep-groove, 70x110x13 [D from the ISO 160xx series]); 11 x 625ZZ; 2 x MF84ZZ (flanged 4x8x3); 30-40 x 6 mm balls, plastic or metal, for the PRINTED Art4BearingRing ball bearing (a mod gives a 5.98 mm ball version) |
| Shafts | 4 x 14 mm (2); 5 x 14.5, 32, 102, 128 mm |
| Screws | M2 x4 (2), x6 (3), x10 (2). M3 x6 (4), x8 (60), x10 (4), x12 (35), x14 (2), x16 (37), x20 (12), x25 (16), x30 (8), x40 (15), x46 (8). M4x20 (4). M5x16 (1). Nuts: M2 (4), M3 (155), M4 (4), M5 (1). M3 heat inserts 4.2 OD x 3 mm (6). 12 x magnets 8x1 mm |
| Electronics | Arduino Mega + Thor ControlPCB (open, KiCad, RAMPS-1.4 derived, 8 drivers) OR Fly Super8Pro (RRF, not open); 8 x A4988; 4 x optical endstops (optodisks) + 1 micro endstop; fans 12 V: 4 x 50x50x10, 7 x 40x40x10; DC jack; buttons; MG995 servo for the gripper. Firmware GRBL 0.9j "Thor version" or RRF. Supply 12 V per the fan and motor ratings [D] |
| Filament | 3-4 kg PLA/PETG + 0.5 kg ABS |
| Prices | none per part; README: "Hardware cost below 350 EUR" [V] |

## 3. Printed parts

Bed fit is [D]. Method: axis-aligned STL bounding box; a part counts as fitting bed B if its largest dimension is at most B in some orientation, with Z assumed to equal B (cube build volume). Placing a part diagonally can do better; for example the maker says the PAROL6 upper arm fits a 160.5 mm cube when rotated [V].

| Item | Count | Material / settings | Largest part (mm) | Fits 120 / 180 / 250 / 350 |
|---|---|---|---|---|
| PAROL6 | 46 STL files: core arm 33 (BASE 5, SHOULDER 8, UPPER_ARM 9, ELBOW 5, FOREARM 5, WRIST 1); plus ESTOP 2, gripper holders 6, utility 1, small-bed halves 4 | PETG for all parts [V manual]; Prusa MK2S; 0.2 mm layers, 3 perimeters, 6 top / 4 bottom, honeycomb infill 15-80% per part, 15% cooling [V PR_EXCEL.xlsx]. Masses listed for some parts (Upper arm 220 g, J1 turret 210 g, Elbow 215 g) | Upper_arm 102.0 x 230.7 x 28.0; J1_belt_cover_rework 114.9 x 179.9 x 20; J1_turret_rework_blocker 113.5 x 174.5 x 75 | 120: no (7 parts over 120). 180: yes with the SMALL_PRINT_BED split upper arm (161.6 max). 250: all. 350: all |
| SSG-48 | V2 set: body (or mirror), main_body_large_bearing, lid, guide cover, gear, magnet shaft, jaws x 2 [A], coupler, fin-ray jaws: about 10 parts [D] | PETG [A] (manual says PETG for PAROL6; SSG manual not explicit, gap) | Gripper_body 108.6 x 75.0 x 42.2 | all four beds |
| MSG | 3MF projects: common parts (8 objects), body 1, jaws 2, stepper cover 1, jaw attachments 2: about 14 [D] | 25% infill for all [V]; TPU pads 16% infill, 0 top/bottom, 2 walls [V]; PETG body [V jaws doc] | body for the 200 mm rail 35.3 x 48.5 x 203.0 (150 mm rail: 153.0; 100 mm rail: 103.0) | 100 mm-rail version fits 120. 150 mm rail needs 180. 200 mm rail needs 250 (or diagonal on 180 [D]) |
| Moveo | 32 STL files; 39 prints by BOM quantity (feet x 4, covers x 7, tool 9, ...) [V BOM] | not stated in the repo (gap) | Electronics Box 271.5 x 88 x 111; Suport Drivers 260 x 10 x 85; 2M1 160 x 200 x 160; 3M1 134.6 x 190.1 x 95 | 120: no. 180: no (2M1, 3M1, box). 250: arm yes, electronics box no. 350: all |
| Thor | 49 STL files (+ 23 mods); 68 prints by site table quantity, including the optional Art56Interface [D sum] | PLA for most; ABS for motor-contact parts (Art1GearMotor, Art1OptoFix, Art2MotorGear, Art4MotorFix, Art4MotorGear, Art56MotorHolderA/B); 0.3 mm layers, 3-4 walls, 20% infill, supports over 50 deg [V site] | Art2BodyA/B 130 x 290 x 32; Art2SideCover / BCover 120 x 280; BaseBot 175 x 200 x 65.5; BaseBoxBody 195 x 180 | 120: no. 180: only with the mods (Art2 split halves are 161.3 max, but BaseBot, BaseBox and the FlySuper8Pro box at 230 still do not fit). 250: all except the stock Art2 bodies and covers (280-290). 350: all |

## 4. Interfaces

Hole patterns were read from STEP CIRCLE entities with `step_circles.py` [D].

| Item | Motor mounts | Wrist / end-effector interface | Base mounting |
|---|---|---|---|
| PAROL6 | NEMA17 faces (31 mm square, M3) on all joints; gearbox-to-motor screws come with the gearbox [V manual] | J6 = EG17-G10 output shaft (8 mm) carrying a bought rigid flange shaft coupler (8 mm bore, M4 holes). Tool parts bolt to the coupler with 4 x M4 on PCD about 24 mm [D: SSG generic coupler holes, 4 x 3.75 mm at r = 12.0]. Pneumatic holder: "4x m4 x 10 for the flange, 1x m4 x 6 set screw on the shaft" [V readme]. URDF flange frame 50.5 mm past wrist_3 [V]. NOT ISO 9409-1 | small_base.STEP plate, 10 mm thick [D]: 8 x M5 tapped (4.2 holes) on a 40 x 105 mm grid for the robot; 4 x 5.2 corner holes on a 225 x 225 square to the table; 6 x M4 (3.3) [D]. A big_base plate (2020-pitch hole grid) and a 4-way alu-profile connector print exist [V] |
| SSG-48 | GBM5208 gimbal pattern | Gripper side: 75 mm OD body, 54.1 mm spigot, 4 x M3 (3.2 through, 6.2 counterbore) on PCD 66.0 mm [D generic coupler STEP]. Arm side: PAROL6 coupler (the 8 mm flange coupler + 4 x M4 on PCD about 24 [D]); a PAR6 coupler; a generic blank; a UR adapter whose arm side has 4 x 6.5 holes (10 mm counterbore) on PCD 50.0, a 6 mm pin hole at r = 25, and a 31.4-31.6 spigot = ISO 9409-1-50-4-M6 geometry [D]. Fits other arms through the generic or UR coupler [V README "attach it to any robotic arm"] | - |
| MSG | the body takes a NEMA17 (4 x M3 on a 31 x 31 square, 6.5 counterbore) [D STEP]; spacer and cover per motor length | Same 54.1 mm ring as SSG (ring_cover and ring_cover-PAROL6 have a 54.1 / 32.1 recess) [D]. Same 8 mm flange coupler (BOM). Separate PAROL6 and PAR6 cables: "using incorrect one can damage your robot" [V]. Docs "mounting on any robot" are external, not read | - |
| Moveo | NEMA14/17/23 faces | No tool flange: the servo gripper's bottom plate is built into module 4 [V manual]. No interchange standard | wood board 550 x 550 x 16, M4x40 / M4x45 into printed base and feet [V] |
| Thor | NEMA17 faces; ABS motor holders | Art56Interface (optional print): 50 mm OD, 30 mm centre, 3 x M3 (3.4) on PCD 40.0 at 120 deg, plus 3 radial M3 at r = 21 [D STEP]. Its own pattern, NOT ISO 9409. Mods: SuctionCupToolHolder, Art4Body_ServoCircularConnector | BaseBot: 6 x 6.0 holes on PCD 172 (60 deg pitch) with 14 mm counterbores [D STEP]; base 175 x 200 |

## 5. Kinematics

| Item | DOF | Link lengths (mm) | Joint ranges | Reach / payload |
|---|---|---|---|---|
| PAROL6 | 6 [V] | URDF / DH [V robot_descriptions]: d1 110.5, a1 23.4, a2 180, a3 43.5, d4 177, d6 50.5 (flange) | J1 +/-97 deg, J2 -56/+57, J3 -74/+115, J4 +/-115, J5 +/-120, J6 continuous (+/-178 in the URDF limit) [V URDF] | reach 408 mm; payload 0.5-1 kg; repeatability 0.1 mm; 5.5 kg robot [V README] |
| SSG-48 | 1 (parallel jaws) | - | stroke 48 mm | 8-80 N, 440 g [V] |
| MSG | 1 | - | stroke 55 / 105 / 155 mm | 31 / 50 / 76 N, 380 g with 150 mm rail [V] |
| Moveo | 5 + gripper [V parts] | not stated (gap; only in SolidWorks CAD, not parsed) | not stated (gap) | not stated (gap); no number given |
| Thor | 6, yaw-roll-roll-yaw-roll-yaw [V] | ThorDimensions.png: base to J2 202, J2-J3 160, J3-J5 195, J5 to flange 67.15 [V] | not stated in repo; the site "Kinematics" page says "Coming soon" [V] | height 625 mm; payload 750 g including end effector [V]; reach from the J1 axis about 422 mm (160 + 195 + 67.15) [D] |

## 6. Catalogue comparison (bought parts vs what Polari models)

| Bought part | Arms | Catalogue status |
|---|---|---|
| ISO 4762 socket cap M3/M4/M5 | all | IN CATALOGUE (ISO 4762 family). New sizes possibly M2 x4/6/10, M2.5x8, M3x46, M4x50/60 (lengths to check) |
| Cheese head M3 (ISO 1207 [D]) | SSG, MSG, PAROL6 low-head | NEW FAMILY |
| Pan head Phillips M3x6 (ISO 7045 [D]) | PAROL6 | NEW FAMILY |
| Countersunk M3x15 | PAROL6 | IN CATALOGUE (ISO 10642) |
| Hex nuts M2-M5 ISO 4032 | all | IN CATALOGUE (M2 maybe a new size) |
| Nyloc nuts M4/M5/M8 (ISO 7040 [D]) | Moveo | NEW FAMILY (prevailing-torque nut) |
| Washers M3 | Moveo | IN CATALOGUE (ISO 7089) |
| Brass heat-set inserts M3 (3/5/6 mm, 4.2-4.5 OD), M4 | all | NEW FAMILY |
| Dowel pins 4x18, 6x22 (ISO 8734 / 2338 [D]) | PAROL6 small-bed | NEW FAMILY |
| 608ZZ, 624ZZ, 625ZZ | Moveo, Thor (625) | IN CATALOGUE |
| 623ZZ (3x10x4), 693ZZ-size 3x8x4 | Moveo, PAROL6 tensioners | SAME FAMILY, NEW SIZES |
| 16014ZZ thin deep-groove | Thor | SAME FAMILY, NEW SIZE (thin series, like 6808) |
| MF84ZZ flanged | Thor | SAME FAMILY, NEW VARIANT (flanged) |
| Loose 6 mm balls for a printed race | Thor | NEW FAMILY (printed-raceway bearing) |
| Tapered roller HR32906J / HR32907J | PAROL6 | NEW FAMILY (tapered roller, ISO 355 series 329) |
| AXK3552 needle thrust + washers | PAROL6 | NEW FAMILY (thrust needle) |
| Sintered bronze bushings 5x8x10, 8x12x20 | Moveo | NEW FAMILY (plain bushing; LM bushings are linear-ball) |
| MGN7 rail + MGN7C | SSG, MSG | IN CATALOGUE (MGN7); new lengths 100/150/200 |
| GT2 6 mm belt (208 closed, 1000 open), 20T/40T 5 mm bore | Thor | IN CATALOGUE (GT2); 40T may be a new size |
| HTD3M belt 6 mm (201/246/342/396), 12T/15T pulleys | PAROL6 | NEW FAMILY (HTD 3M profile) |
| T5 16 mm belt, T5 10T/14T pulleys | Moveo | NEW FAMILY (T5 metric trapezoidal) |
| 32DP 21T spur pinion, 5 mm bore | MSG | NEW FAMILY (bought spur gear) |
| Rigid flange coupler 8 mm bore with M4 holes | PAROL6, SSG, MSG | NEW FAMILY (shaft-to-flange coupling) |
| Rigid coupling 5-8 mm | Moveo | NEW FAMILY |
| Smooth rods 8 mm, 4/5 mm shafts | Moveo, Thor | check catalogue (not in the supplied list) |
| NEMA17 StepperOnline 17HS08-1004S / 17HS16-2004S1 / 17HS24-2104S / 17HS15-0404S / 17HS13-0404S1 / 17HS19-1684S-PG5 / 17HS13-0404S-PG5 | PAROL6, MSG, Thor, Moveo | SAME FAMILY (NEMA17 frame in catalogue); StepperOnline models are NEW ROWS. Gearmotor PG5 = new composite (motor + planetary) |
| SM42HT47-1684 / SM42HT33-1334 (NEMA17), SM35HT36-1004A (NEMA14), SM57HT112-3004A (NEMA23 112 mm, 8 mm flat shaft) | Moveo | SAME FAMILY (frames in catalogue), NEW MODELS |
| GBM5208-75 gimbal BLDC | SSG | NEW FAMILY (BLDC gimbal motor; not a stepper) |
| EG17-G20 / EG17-G10 precision planetary (NEMA17 input) | PAROL6 | REDUCER KIND "planetary" exists; bought model rows NEW |
| 5:1 planetary in PG5 gearmotors | Moveo, Thor | planetary kind; new rows |
| Drivers: TMC5160, A4988, TB6560; STEPFOC, Spectral micro BLDC | - | not in the supplied catalogue list (gap / new family: motor drivers) |
| Controllers: PAROL6 board (STM32F446), Arduino Mega + RAMPS 1.4, Thor ControlPCB, Fly Super8Pro | - | new family (motion controllers) |
| Sensors: ZW12-3 switch, inductive NPN 4 mm / M5, GX-F8A, optical endstops, micro endstop, NTC 100K 3950, diametric magnet | - | new family (sensors) |
| Connectors: M8 4-pin, GX16, XT30, XH/ZH | - | new family |

### Openly licensed printed reducers / transmissions (flag)

- **Thor (CC BY-SA 4.0)** [V]:
  - printed differential wrist: Art56SmallGear x 2 + Art56GearPlate, 2 motors, about 28:1 [D]. FreeCAD source included. MOST VALUABLE.
  - printed spur stages: Art2MotorGear after the 5:1 planetary; Art4MotorGear + Art4TransmissionColumn.
  - printed ball-bearing ring (Art4BearingRing, 6 mm balls; mod for 5.98 mm balls).
  - GT2 belt stage with printed pulley and tensioners (Art3).
- **PAROL6 (CERN-OHL-S-2.0)**: printed HTD3M pulleys: 96T in the J1 turret, 48T J4 / J5 output, 38T / 42T J3 (6.4:1 and 4:1 belt reducers). STL only, no native CAD in the repo (gap). The gearboxes themselves are bought.
- **Moveo (MIT)**: printed T5 driven pulleys in 1M2A, 2M2, 3M2 etc. (ratios not stated) and a servo spur-gear gripper. SolidWorks sources included.
- **SSG / MSG (CERN-OHL-S)**: printed pinion-and-rack jaw drives (SSG printed gear; MSG bought pinion and printed racks).
- None of the five has a printed cycloidal or strain-wave reducer.

## 7. Standardization candidates (across this group)

| Candidate | Evidence | Proposed common standard |
|---|---|---|
| NEMA17 motor frame | PAROL6 6/6 [V], MSG [V], Thor 7/7 [V], Moveo 3/5 [V] | NEMA17 (31 mm M3 square, 22 mm boss, 5 mm shaft) as the kit arm motor frame; NEMA23 / NEMA14 only as exceptions. [D] |
| Exact motor models | PAROL6 and MSG use the same three StepperOnline motors (17HS08-1004S / 17HS16-2004S1 / 17HS24-2104S) [V] | One 3-length NEMA17 family (20 / 40 / 60 mm) covers arm joints and gripper. [D] |
| Bought NEMA17 planetary | PAROL6 EG17 20:1 / 10:1; Moveo and Thor 5:1 PG5 [V] | Reducer interface = NEMA17 input face + 8 mm output shaft (EG17) as the bought baseline; Thor-style printed stage after it. [D] |
| Tool flange | PAROL6 / SSG / MSG: 8 mm-bore flange coupler + 4 x M4 PCD about 24 [D]; SSG gripper side 4 x M3 PCD 66 + 54.1 spigot [D]; SSG UR adapter = ISO 9409-1-50-4-M6 [D]; Thor 3 x M3 PCD 40 [D] | Adopt ISO 9409-1-50-4-M6 (PCD 50, 4 x M6, 6 mm pin, 31.5 spigot) as the kit tool flange; print per-arm adapters (the SSG UR coupler already shows the gripper side). Second choice: the Source Robotics 54.1 / PCD 66 M3 gripper face as an internal gripper standard. [D] |
| Gripper bus | SSG + MSG: 24 V + CAN on one M8 4-pin cable; PAROL6 board speaks CAN [V] | 24 V + CAN, M8 4-pin A-coded, with one pinout (the PAROL6 vs PAR6 cable mismatch shows the risk). [D] |
| Supply voltage | PAROL6 / SSG / MSG 24 V; Moveo 24 V (12 V aux); Thor 12 V [V / D] | 24 V DC. [D] |
| Drivers | TMC5160 (PAROL6), A4988 (Thor), TB6560 (Moveo), STEPFOC (MSG) [V] | Step/dir TMC-class drivers for joints; CAN closed-loop (STEPFOC-like) for end effectors. [D] |
| Linear guide | MGN7 + MGN7C in SSG and MSG [V]; MGN7 is in our catalogue | MGN7 for gripper jaws. [D] |
| Fasteners | M3 ISO 4762 dominates all five (PAROL6 140+, Thor 200+, Moveo 75+), M4 second; M3 brass heat-set inserts in all five [V] | M3 / M4 ISO 4762 + M3 heat-set insert (4.5 OD x 5 mm) as kit defaults. [D] |
| Bearings | 625ZZ (Moveo 8, Thor 11), 608ZZ (Moveo 10); small 3 mm-bore tensioner bearings (PAROL6 40, Moveo 3) [V] | 625 / 608 / 623 as the kit small-bearing set; tapered rollers (32906 / 32907) or thin 160xx for main joint bearings. [D] |
| Belts | HTD3M (PAROL6), GT2 (Thor), T5 (Moveo) [V] | GT2 (already in catalogue) for light stages; HTD3M as the load-stage profile (new). [D] |

## 8. Gaps

- PAROL6: control board PCB not in the repo (bought); no native CAD (STL + 2 STEP base plates only); printed pulley tooth counts are [D] from file names and ratios.
- SSG-48: V2 bearing missing from the BOM; driver is a bought Spectral board; print material not stated.
- MSG: assembly manual "PDF TODO"; the generic robot mount doc is external.
- Moveo: no reach, payload, joint ranges, belt ratios, endstops or print material in the repo. CAD is SolidWorks only (no STEP).
- Thor: BOM, print table and firmware only on the maker site; joint ranges not published ("Kinematics: Coming soon"); ratios [D] depend on 1/16 microstepping [A]. The Art4 total of about 2.25:1 looks low and should be checked against the FreeCAD gear counts.
- None of the five is rated against long-term continuous duty: no lifetime or duty-cycle data in any repo.
