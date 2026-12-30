# Mechanical Drive Generator (arc mdg)

Status: mdg-0, the radial PM part of mdg-1, mdg-2 (native module mech_gearbox + gear generator page) and mdg-3 (native module mech_encoders) built (2026-12-28, local commits, not pushed); rest is plan. Sample unit: arc mdu (MECHANICAL_DRIVE_UNIT_PLAN.md, YH-JM1 / YH-JM2).

## Ask (Dustin, 2026-12-27)

"keep the original mostly and/or use the best we find in our search, as a sample for how we can approach starting to
generate full Mechanical Drives from Engine-Gearbox-Encoder combinations, optimizing between the three for a full
solution. This will be our sample we use for making the independent engines for the 3 and designing the interconnects
to use those engines together with varying design choices per engine, to make a generic Mechanical Drive Generator."

## Shape

Three engines that never import one another, one set of interconnect rows between them, one generator on top.
Each engine: takes a REQUEST and design-choice rows, returns CANDIDATES. Every candidate is kept with its status
(ok / bound / refused / unknown) and why.

| Engine | Takes | Returns | Exists today | Missing |
|---|---|---|---|---|
| Motor | speed, torque, heat allowance, envelope, bus | torque-speed-loss curve, turns, current, mass, heat, bore | spm_iron.operating_point, spm_search; axial / SRM / DSPM cards and drive replays | one common output shape over the families |
| Gearbox | ratio, input speed and torque curve, envelope | stages, efficiency by load, tooth margins, length, backlash, inertia | gear_strength, planetary (ratio, build rules), planetary_geometry (outlines) | choosing teeth / module / face for a target; stage length; bearings; backlash |
| Encoder | motor speed, ratio, needed output resolution and absolute range | sensor + target + coupling, resolution, absolute range, error, length | vernier span rule in drive_unit_card; encoder budget in control_compat | an engine: resolution, eccentricity / runout error, magnet-to-sensor gap, stray motor field |

## Interconnects (rows, one per coupling; each names what it carries and which engine owns each side)

| Interconnect | Carries | Sample that shows it matters |
|---|---|---|
| shaft: motor -> gearbox | torque, speed, inertia, rotor-as-carrier geometry | ferrite needs about 3.3x the ratio to match NdFeB |
| shaft: motor -> encoder | speed, runout, stray field | electrical frequency 80 -> 267 Hz on JM1 |
| ratio: gearbox -> encoder | absolute range at the output | the 31-turn vernier spans 3.875 output turns on JM1; with 3.33:1 more, 1.16 (still absolute). JM2: 0.90 -> 0.27 (LOST: needs another tooth pair or an output sensor) |
| heat | motor, gear and driver loss into one case | copper is over 90 % of JM1's heat; the case, not the steel, sets torque |
| envelope | diameter shared, lengths add | magnet thickness eats stator radius inside a fixed diameter |
| electrical | bus voltage, driver current, control rate | the geared motor needs more driver current for the same bus |
| structure | bearing loads, stator mount, torque reaction | not modelled in mdu |

Reuse for the rows: composition InterfaceDefinition first; add a class only if it cannot hold these (check in mdg-0).

## Generator

1. Request row: output torque and speed (points or a duty cycle), envelope, bus, cooling, absolute range, resolution,
   material policy (abundant only / reference allowed).
2. Split the ratio: for each total ratio the motor engine gives the best motor at that speed, the gearbox engine the
   best train, the encoder engine the pairs that still meet the range.
3. Close the couplings: heat, length and current are shared, so iterate until the three agree.
4. Keep the trade-off set (torque, mass, length, loss, parts, sourcing) as rows, never one winner.
5. Emit a MechanicalDriveUnitDefinition row, so the existing cards evaluate generated and published units the same way.

Fair-comparison rule from mdu-7: a freedom given to one material is given to all (gearing was first counted as a
ferrite gain; it helps every magnet).

## Phases

- mdg-0 the request and interconnect rows; re-express YH-JM1 and YH-JM2 with them; the cards must return today's numbers.
  DONE: classes MechanicalGearboxDefinition, MechanicalEncoderDefinition, MechanicalDriveInterconnectKind (7 kinds),
  MechanicalDriveInterconnect (14, JM1 + JM2), MechanicalDriveRequest (each unit's own duty); analysis
  motors-drive-couplings. Cards byte-identical before and after; fresh boot seeded all rows and ran the analysis.
  InterfaceDefinition could not hold them (it says how parts are held, not what they exchange); interface_ref links one.
  Result: JM1 heat not met by 4 % at the firmware rating taken as continuous (8 mm fins, still air, mounting carries no
  heat); unknown on both: sensor speed limit, bearings. KNOBS: one absolute output turn (JM1), bending margin 1.0.
- mdg-1 motor engine: one output shape for the radial PM family, then axial PM, SRM, DSPM behind it.
  RADIAL PM BUILT 2026-12-27 (local): motors.custom.motor_engine (family-neutral; MODELS maps a topology to its model),
  motor_engine_spm, class MechanicalMotorCandidate (the shape), analysis motors-engine-motor (save_as writes the row).
  Shape: curve standstill to no-load (continuous and peak torque, what limits it, current, heat by part, efficiency),
  sizes, bore, masses, rotor inertia, winding, limits, gaps; plus ask(torque, speed). drive_couplings now sees the motor
  ONLY through it; its values did not change by a byte. Two levels: card (seconds, copper heat) and field (about 45 s,
  steel loss counted; three current scans serve every speed).
  Winding: as published, or free (copper share + the speed the bus must reach -> turns). Another slot count needs free.
  Results, 24 V, still air, 8 mm fins, output side, gears ideal:
  - given the shape search's own assumptions the field level gives its numbers back (2.598 / 17.097 N m).
  - CORRECTION to mdu-7: it took flux from the field but copper share from the card's lower turn count, so the stated
    K_t and resistance did not both hold. With both held: JM1 2.98 (was 2.59), JM2 19.8 (was 17.1), straight ferrite swap
    0.95 (0.83) and 6.9 (6.0): 15 % more in all four, so the ratios between magnets stand. The re-shaped and geared cases
    were NOT rerun. JM1's copper share is then 0.61, JM2's 0.20.
  - these are heat limits. At 24 V with a winding at 100 C, JM1 reaches 28 rpm at its rated torque, not the rated 43; at
    32 V (the published load run's bus) 55 rpm. The card says 43 because it uses the cold resistance.
- mdg-2 gearbox engine: pick teeth / module / face / planets for a ratio and load, with length and mass. Absorbs gmp-2,
  gmp-3 and gmp-7 of GEARTRAIN_MOTOR_PAIRING_PLAN.md.
  BUILT 2026-12-28 (local) as a NATIVE MODULE, not an engine (Dustin 2026-12-27: integrate with the existing gear work,
  native in Polari, open Python projects brought in directly). Survey first, findings:
  - gears already held ratio / build rules (planetary), layout, tooth bending + contact + sliding loss (gear_strength);
    mathshapes held the gear math object that draws teeth; mech held reducers only as a stated ratio and efficiency.
    No encoder code anywhere beyond a row and a span rule. No unmerged branch holds more.
  - open projects: pygears (inside the FreeCAD Gears workbench, GPL-3.0-or-later, pure Python) taken; python-gearbox
    left out (implements paid standards); cq_gears / bd_warehouse need a CAD kernel, not taken.
  What was built:
  - module mech_gearbox (threaded into the four boot tables like mech_screw; a manifest alone does not admit a module): MechanicalGearboxDefinition (moved out of
    motors, with the two YHorizon gearboxes), MechanicalGearboxSpace (search ranges + body rules, every one with its
    basis), MechanicalGearboxCandidate (the answer shape). Analyses mech-gearbox-check and mech-gearbox-size.
  - gears.custom.tooth_profile: teeth generated from the gear math object when no measured profile is held.
  - gears.custom.pygears_bridge + pinned copy under gears/custom/upstream: a second implementation. Tooth thickness agrees
    with ours within 0.03 of a module; it supplies the centre distance of a shifted pair, used to prove both meshes of
    a planetary stage share one centre distance.
  - sizing: every tooth set of the space for a ratio, one or two stages; face width solved from the bending relation;
    shifts by rule (sun just clear of undercut, planet opposite, ring with the planet: how JM1 is cut); all candidates
    kept with status and reason; the smallest checked in full; best-on-size flags, no single winner.
  - mech drivetrains can name a gearbox row as a reducer stage (mech-train:lift-yh-jm1-8): ratio, efficiency, tooth
    margin and inertia are then computed, and the "no torque rating held" gap goes away for that stage.
  - motors reads the gearbox only through mech_gearbox; the drive unit cards did not change by a byte.
  Results: JM1's as-built 12/36/84 module 0.5 set is among the candidates for its own ratio and load and passes; at a
  margin of 2 a 3 mm face is enough where the drawing has 5 (margin 4.07 as built). Generated teeth give a margin 6 %
  above the measured-teeth one for JM1 (cut gears are thinned for backlash; ours are not). Body sizes and masses are
  ESTIMATES from stated rules (ring wall, carrier plate, clearances), no housing or bearings.
  Shift sign: positive = thicker tooth, all three members, as the JM1 drawings state; the gear math object and pygears
  both count a ring's shift the other way and the code converts.
  - tip interference (added the same night): gears.custom.planetary_geometry already tested ring tips against the planet
    root. The sizing now runs it on every fully checked candidate and shortens the ring where needed. JM1 redrawn from its
    counts needs the ring tip at 20.40 mm; the drawing has 20.38.
  - GEAR GENERATOR + PAGE (Dustin 2026-12-28: "a gear generator and gear generator page similar to those in traditional
    cad"). What existed: gear math shapes (family gear) and planetary_shape_rows, but no form-driven generator, no
    dimension table, no drawing page. Built: mech_gearbox.custom.gear_generator (analyses mech-gear-generate: one gear
    or a pair; mech-gear-planetary: a stage from counts or from a gearbox / candidate row), row class
    MechanicalGearDrawing (label, SVG at 1 unit = 1 mm, DXF polylines, dimension table, math-shape parameter sets),
    configured page /display/mech-gears "Gear generator" (door-forms, the generic SVG panel, tables; no custom
    component, no custom door). Dimension table: diameters, pitches, tooth thickness, tip land, span measurement,
    centre distance, working pressure angle, contact ratio.
  Not done: backlash, bearings, carrier strength, pitting limit; cycloidal / strain-wave / compound stages (pygears
  holds a cycloid outline to start from); helical teeth; STEP export from the page (the math-shape rows are the route).
- mdg-3 encoder engine: vernier pair choice, resolution, gap and runout error, stray field from the motor field solve.
  BUILT 2026-12-28 (local) as a NATIVE MODULE mech_encoders (in the four boot tables, requires nothing):
  MechanicalEncoderDefinition (moved out of motors with the two YHorizon rows), MechanicalEncoderSpace,
  MechanicalEncoderCandidate; analyses mech-encoder-check and mech-encoder-size.
  - range: zb / gcd turns of the sensed shaft, / ratio at the output (the rule the drive unit card had; the card now
    calls this and did not change by a byte).
  - turn count: read from b - a za/zb in steps of gcd/zb of a turn; survives 180 gcd / zb degrees of error at the
    second gear (30 / 31: 5.8 deg). Proved against a brute-force decode. Margin needs the sensor error and the pair's
    backlash; neither is stated by the source, so it is unknown for JM1 / JM2.
  - resolution and angle lag at the output; commutation lag with pole pairs.
  - magnet: closed-form field of a diametral disc, on and off the axis; equals magpylib 5.1.1 (BSD-2-Clause) to 13
    digits, reference values held in the selftest, no new dependency. JM1's 5 x 2 mm disc gives 0.099 of its remanence
    1 mm from its face. Wander of the read angle with the sensor off the axis: 0.12 deg at 0.3 mm, 1 mm gap.
    Stray field: asin(Bs / B).
  - sizing: every tooth pair of the space against a range wanted. JM2 through one more reduction loses absolute range
    with 30 / 31; the search lists the pairs that keep it, widest step first.
  - no sensor datasheet figure is stored (bought parts: checklist only). Counts, error, delay and field window are
    inputs or unknown.
  Not done: the stray field taken from the motor field solve (it arrives as a number for now), tilt, temperature,
  sensors that read a field gradient, optical / inductive / resolver kinds, an open sensor design.
- mdg-4 the generator loop over the three. Acceptance: asked for JM1's own duty with NdFeB allowed, it must land near
  JM1; then the same request with abundant materials only.
- mdg-5 compression (gmp-5): gearbox inside the rotor bore, rotor as sun or carrier, shared bearings.
- mdg-6 geometry: generated CAD for the housing and interfaces. Robotics use of the units: isle.

## Generators as rows (2026-12-28, built local)

Dustin 2026-12-28: "we should make it so we can generate multiple types of stator teeth using different stator teeth
generators, same way we should have different encoder generators for different kinds of encoders, and engine
generators for different kinds of engines with different parameters"; and, on the gear generator refusing undercut:
"make an alternate generator then or modify if that rule was unnecessary".

Pattern: each part holds a row class whose rows name the functions that do the work ('package.module:function'), the
knobs with their basis, what the kind refuses, and a status (built / not-built / not-joined). One row is the default.
A new kind is a new row; a kind nobody has written is a row that says so.

- mech_gearbox: MechanicalGearToothGenerator. mgt-involute-clear (default, the gear math object, refuses undercut),
  mgt-involute-rack-cut (gears.custom.rack_cut_tooth: the tooth a rounded-tip rack leaves, undercut drawn, its cost
  stated), mgt-cycloidal (not built). Taken by the generator forms, the gearbox check (stage key tooth_generator) and
  the sizing search.
  - The undercut rule was unnecessary for the published hardware: the JM2 gears (14, 15, 16 teeth, zero shift) are
    cut with undercut; their measured teeth equal the rack-cut ones on the involute within 0.004 mm; the undercut
    costs 0.0003 to 0.0023 mm of involute and under 0.06 of contact ratio.
  - OPEN: the JM2 drawings' rings are full height (addendum 1.0 and 1.1 m); our fit rule shortens them to 0.76 and
    0.92 m, and generated full-height rings clash with generated planets when rolled. Whether the published ring is
    relieved at the tip was not looked at.
- mech_encoders: MechanicalEncoderGenerator. meg-vernier-pair (default), meg-motor-and-output (one output turn; turn
  count survives 180 / ratio deg at the output; proved by brute force), meg-single-turn, meg-optical-disc and
  meg-inductive-pcb (not built). generator='all' lists every built kind together.
- motors: MechanicalMotorGenerator, one per design topology, replaces the MODELS dict of motor_engine. Only
  mmg-radial-outer-rotor-spm is built; axial-dual-rotor-coreless, axial-dual-stator, radial-dual-salient, radial-dspm
  and axial-dspm are not-joined rows naming their own model module (joining them is the rest of mdg-1).
- motors: MechanicalStatorToothGenerator. mst-parallel-shoe (default), mst-straight-open (no shoe; at field detail
  JM1's torque constant falls 0.230 -> 0.208 N m/A and standstill continuous torque 0.389 -> 0.352 N m; the card does
  not see the tooth shape, its turns are back-solved from the stated torque constant), mst-tapered (not built: coil
  window, steel mass, analytic iron path and heat path each take the tooth as one width).
- motors: analysis motors-drive-control-numbers (read-only), asked for by isle for controlspace's drive control-plant
  (isle 2026-12-28: one analysis taking unit, SI numbers each with source and kind; unknown None with words). Isle
  accepted the shape and builds its own door on it. JM1 no-load 8.80 rad/s at the output by the motor model agrees
  with isle's twin (8.7). Isle renamed joint -> drive unit in controlspace (Dustin: a mechanical drive is not a joint).
- Local commits: 2c80a88d (gear tooth generators), then the encoder / motor / stator tooth generators and the control
  numbers. Verified on a test boot. Not pushed.

## Common and specific motor searches (direction 2026-12-28, not built)

Dustin 2026-12-28: "We should identify common motor searches vs specific motor searches, and have engines for both,
common would be materials for specific purposes, specific to particular motors would be tracking trends of
manipulation leading to better results in particular use cases and maybe manipulation of geometries/math-shapes
specific to a engine type".

Survey of what exists (2026-12-28):
- common in nature, but held per topology today: material axes as MotorVariantAxis rows (spm-magnet, spm-conductor,
  spm-magnet-thickness for radial PM; axf-steel, axf-sheet, axf-anneal, axf-potting, axf-former, axf-cooling for the
  axial kinds); winding to the bus (srm_turn_search, the motor engine's free winding); ganging (motor_gangs); an extra
  gear stage; temperature-class families (motor_families).
- specific: shape spaces (spm-shape-space; the design choices of campaign_srm, campaign_rsrm, campaign_dspm,
  campaign_pm); the stator tooth generators; trends only as axf_sensitivity (log-sensitivities, axial kinds) and the
  deltas of axf_variants.
- generic machinery both would run on: experiment_optimization (ExperimentCampaign, design_space, baybe_bridge).

Use cases (Dustin 2026-12-28): "a combination of both because the first set is for optimization and the second
specifies what it is being optimized towards, and when other larger assemblies are finding their own solutions they
will be looking for the latter"; "not a fixed list though, more so just a set of confirmed use cases and a set of
asserted use cases".

BUILT 2026-12-28 (local), the COMMON search:
- MechanicalDrivePurpose: what a drive is for, standing confirmed | asserted with its basis, pointing at the request
  rows that put numbers on it. Seeded: mdp-arm-drive-unit (confirmed: the two published units), mdp-gantry-axis and
  mdp-lift-axis (asserted, no request yet; each says where its numbers would come from).
- MechanicalMotorMaterialRole: magnet, conductor, core steel, sheet, anneal, potting, former; per topology the
  MotorVariantAxis row holding the choices, or why there is none.
- motors-material-search: every combination of one choice per role, opened in the motor engine with the unit's own
  gearbox, case and cooling and asked at the request's duty points; all kept. It never reads geometry.
  JM1 for the arm purpose, 18 combinations: none meets its own firmware rating; as-built copper + NdFeB leads at
  margin 0.964, aluminium + NdFeB 0.75, the best abundant magnet (MnAl, sintered hexaferrite) about 0.3.
- motors-purpose-solutions (read-only): a purpose, its standing, requests, the units serving it, candidates saved.
NOT BUILT: the SPECIFIC search (shape parameters per motor kind on its generator row; trend rows recording which
manipulation moved the result which way, per kind and use case); linking the asserted purposes to axis
specification rows; material roles for the kinds marked "no axis yet".

BUILT 2026-12-28 (local), the SPECIFIC search, first step (trends):
- MechanicalMotorShapeParameter (per motor kind; eight for the radial surface-magnet motor) and
  MechanicalMotorShapeTrend (kept: d ln margin / d ln number, direction, costs, runs, where it holds).
- motors-shape-trends, motors-shape-trends-kept (read-only).
- Card trends, arm drive unit: JM1 magnet width +0.53, thickness +0.36, gap -0.33, slot opening -0.08; the same with
  sintered hexaferrite; JM2 yoke radius -0.31, tooth tip radius +0.27, magnet width +0.40.
NOT DONE: field-detail trends (rotor shell and tooth width are only seen there); following a trend with a search
over that number; shape rows for the kinds not yet joined to the motor engine.

## Substitutes for the actuators of open arms (2026-12-28)

Dustin 2026-12-28: "we would like to find if we can use any of our motors as substitutes for the existing motors in
the open source solutions of arms".

Requests added from OpenArm 2.0's own documents (Apache-2.0): mdr-openarm-wrist-joint (3 N m rated at 120 rpm, 7 peak),
-elbow-joint (9 at 36 rpm, 27 peak), -shoulder-joint (20 at 100 rpm, 40 peak); peak held 4 s (its peak payload
definition). Checked with motors-drive-couplings:
- JM1 at the wrist: continuous motor torque 0.386 against 0.383 N m; motor speed 37.7 against 100.5 rad/s; peak needs
  3.9 A, driver 3.2 A; 58 x 58 mm 360 g against 56 x 46 mm 300 g.
- JM2 at the elbow: torque and gears hold; speed 89.6 against 129.3 rad/s; peak 5.9 A, driver 5.0 A; size not stated.
- JM2 at the shoulder: continuous torque just met; speed 16 %; gear bending fails at peak.
No drop-in. Torque is about there, speed is not: a ratio and winding question.
Buses: OpenArm CAN-FD 1 Mbit/s nominal, 5 data; SO-101, Koch, OpenManipulator-X TTL half-duplex serial 1 Mbit/s
(Feetech STS, Dynamixel 2.0); PAROL6, Thor, Moveo step and direction. Ours: classic CAN 2.0, 1 Mbit/s, own protocol.

Field-detail trends (own duty, arm use case; 27 runs and about 32 minutes per unit):
- JM1 (base margin 0.928): stator yoke radius -0.76, magnet width +0.39, gap -0.34, magnet thickness +0.22, tooth
  width -0.18, rotor shell +0.04.
- JM2 (base 1.570): stator yoke radius -1.18, rotor shell +0.19, tooth width -0.14, gap -0.13, magnets +0.11.
- The card missed the yoke: it sees it only as copper room, the field model also as steel that is not saturated.
- Tooth tip radius: a 5 % step up crosses the tooth tip and is refused. Radii should be moved as thicknesses. OWED.

## Our own motors behind the motor engine (2026-12-28, built local)

Dustin 2026-12-28: "making it so that our designed motors can be plugged into motor engine assemblies is critical,
because in the end what we are going to want is Mechanical Drivers made from our own custom motors".

- motors.custom.motor_engine_card: one adapter for every kind whose own model gives a card. The generator rows of
  axial-dual-stator, radial-dual-salient, radial-dspm, axial-dspm and axial-dual-rotor-coreless are now 'built' and
  name their card function (parameters_json card_ref). Patches reach the own model on a copy of the design row.
- What the adapter does not give, each listed in gaps: the drive simulation past the card's validity edge, peaks, the
  case and cooling of a drive unit (the card's own heat path and winding limit apply), a free winding, shape rows.
- Validity edges at 24 V: radial SRM 13 rad/s, axial SRM 26 rad/s (flat-topped current); radial hybrid about 350,
  axial hybrid about 490, coreless PM to its no-load speed.
- motors-own-motor-for-request (read-only): shaft power on each design's continuous curve over the power a request
  asks, the ratio at the best point and the ratio window, the motor alone against the envelope. Ideal reduction.
- OpenArm wrist joint (3 N m at 12.57 rad/s = 37.7 W), 13 seeded designs, all short: radial hybrid with M400 steel
  0.455 at ratio 31; the other sintered radial hybrids about 0.30; coreless PM r4to3 0.22; radial SRM under 0.02
  because its card ends at 13 rad/s.

OWED, in order: (1) the drive simulation as the second detail level for the reluctance and hybrid kinds, so their
curves run past the flat-top edge; (2) a drive unit row built around one of our motors (case, cooling, gearbox,
encoder) so the common and specific searches and the couplings check run on it; (3) shape parameter rows per kind;
(4) the campaign leaders as design rows (the seeded rows are the 50 C printed base designs).

Direction (Dustin 2026-12-28): "keep in mind we may want to implement ganging of motors within a single Drive Unit.
And if the individual or ganged drive units get too large to be joint mounted we will need to try and design cord
connected". To carry in the own-motor drive unit row (owed step 2): a gang count of identical motors on one shaft
(MotorGangDefinition and motors.custom.motor_gangs exist: stacked units lose shared end faces as cooling surface);
a mounting field joint-mounted | cord-connected, chosen by checking the unit against the joint envelope; the
cord-connected arrangement (unit off the joint, torque carried by a cord over a capstan) as its own interconnect
kind with its own losses, stretch and routing. Not built.


## Whole drive units from our own motors: shoulder first (2026-12-28/29, built local, uncommitted when written)

Dustin 2026-12-28: "a complete model we can use to solve the shoulder-case first", "joint mounted first since it is
on the shoulder itself so we do not have to worry about the weight"; "40:1 with 8 motors should be the target";
"as compact as possible while accounting for cooling differences, will need a new design"; "a singular Mech Driver
Box and what dimensions it would have and what its output shaft would be"; "a safety margin that is actually
appropriately sized ... in regards to steel fatigue limit".

Rows: `MechanicalMotorGangCooling` (mgc-touching / mgc-spaced / mgc-apart: per-position cooling patches),
`MechanicalDriveMounting` (mdm-joint-mounted / mdm-joint-on-base / mdm-cord-connected: which envelope values bind),
`MechanicalDriveUnitGenerator` (mdug-gang-planetary-vernier), requests `mdr-own-arm-shoulder-on-base`,
`mdr-own-arm-{elbow,wrist}-by-cord`. Analysis `motors-own-drive-unit-solve`.

Model: gang as one motor (`motor_engine.open_gang`, one simulation per position: end units keep one free face, middle
units none; a facing face keeps what a still-air vertical channel carries, Bar-Cohen & Rohsenow via
thermal_schematics) → reduction → planetary stages sized at the largest duty torque → open-frame box in line (sensing,
plate, motors, plate, stages, plate) → shafts sized in torsion on the fatigue limit → every interconnect checked.

Result (SIMULATED, axial SRM srx6-srm-axial-torque-s1, 36 V, 100 C winding limit, 8 mm gaps, fatigue margin 3):

| | motors | reduction | holds rated | holds peak | box L x across | output shaft |
|---|---|---|---|---|---|---|
| shoulder on base | 8 | 39.8 | yes (power margin 1.18) | yes, continuously | 465 x 117 mm | 17 mm |
| elbow by cord | 4 | 27 (joint pulley 40 / drum 20) | yes | yes, continuously | 255 x 117 mm | 12 mm |
| wrist bend by cord | 4 | 31 (25 / 20) | yes | yes, continuously | 252 x 117 mm | 10 mm |

Unit length 41 mm, case 97 mm; a middle unit keeps 0.82 of its cooling alone, an end unit 0.91. Motor mass 9.7 kg (8)
/ 4.9 kg (4). Two motors would hold the wrist; the elbow peak needs four.

Margin 3 is a provisional KNOB on the steel fatigue limit, for gear teeth and shafts alike: no open source gives one
factor (NASA-STD-5017B 4.12.1 lists what a gear analysis must cover; rating standards are paid). Replace with root
fillet stress by FEM + planet load sharing.

Still unknown on every unit: bearings, encoder speed limit, short-time (peak) motor rating, motor shaft bending,
room at the base.

## Cord and pulley systems: arc mpl, module mech_pulleys (2026-12-28/29, built local)

Dustin 2026-12-28: "a gang of 4 that acts on a pulley system. We will need two of those ganged motors. Then ...
arm-samplings of the arm at all angles it is meant to be capable of ... a more complex pulley-system-module in our
mechanical bench ... a pulley system that adapts and stays a valid solution for each of the samples". Answers: the
two gangs drive two cord-driven joints; samples = both (static sampler now, isle's MuJoCo samples later; format sent
to isle 2026-12-29).

mpl-1 built: see `modules/mech_pulleys/README.md`. Arm rows + 640-pose sampler (weight torque per joint), taut cord
path over pulleys in space, routing rule `mpr-full-turn` (eyelets through twists, a whole turn round an idler at
bends), per-pose check (wrap, fleet, slack vs tensioner travel, tension, load on passed joints).

Findings on OpenArm 2.0 (model):
- Elbow (joint 4) and wrist bend (joint 6) drives valid at all 640 poses; tensioner travel 2.4 / 2.8 mm.
- The drum follows the passed bends too: elbow drum 0.90 turns (25/20 radii, 15 mm idlers) against 0.63 for the
  joint alone. With the 30/31 vernier that caps the reduction, so the elbow uses a 40 mm joint pulley and 12 mm
  idlers (drum 1.11 turns, reduction 27).
- Passed bends are loaded: joint 2 carries idler radius / joint pulley radius of the elbow torque.
- Twist joints 3, 5, 7 are not served by this rule.

Owed (mpl-2 onward): save laid-out systems as rows on a live instance and a page for them; routing rule for twist
joints; two cord drives sharing joint 2's axis (idlers side by side: collisions not modelled); cord tension tests
(D-mas-20) before any capacity claim; stretch and friction; the tensioner and eyelets as parts; the coupling
matrix for control (isle); a search over knobs rather than hand-picked radii; fleet-angle limit source.

## mpl-2: twist joints, drives side by side, size search, cord loads on the shoulder, model cross-check (2026-12-29, built local)

Dustin 2026-12-29: "go ahead on all" (the four follow-ups). Via isle the same day (his words to isle): "we can do
multiple models but should cross compare them and be able to swap them as needed for accuracy or simplicity"; and a
role split: MuJoCo with simplified models for orchestration training, URDF with detailed simulation for refinement,
validation and proofing (capability, wear). Neither side has the detailed dynamic / wear simulation yet; who builds
it is not ruled.

Built:
- Routing row `mpr-quarter-turn-twist`: a driven twist joint's pulley lies on the arm's axis; a redirect idler per
  cord turns it a quarter turn onto the rim. Joints 3 and 5 valid at every pose. Joint 7 (a bend sitting on joint
  6's origin) still has no layout that closes: owed, probably a two-axis wrist rule.
- Knobs `lane_offset_mm`, `pulley_width_mm`; analysis `mech-pulley-fit` (pairs of pulleys on the same link).
  FINDING: a lane costs slack, because both cords then sit off the twist axes on the same side. 7 mm lanes with the
  first knobs are not valid; 4 mm pulleys, cords 5 mm apart, lanes +/-5.5 mm, eyelets 45 mm from each twist are
  valid and fit (75 pairs, no clash).
- Both drums of a drive on one shaft. Anchors and the tensioner's resting point are placed by the layout (least
  wrap / middle of the slack range).
- Analysis `mech-pulley-search`: every combination of candidate sizes (routing row `search_json`), screened then
  checked at all poses, ranked. Elbow and wrist bend: all 12 combinations valid; best = 9 mm idlers, 40 mm joint
  pulley: load share on passed bends 0.225, elbow peak tension 695 N, drum turns 1.035 / 0.932.
- `motors-own-drive-unit-solve` input `passed_cord_loads`: adds share x the passing drives' joint torque to a duty
  (worst case, all at once).
- Outside sample sets: `mech-arm-sample-set-load`, compare against static, `sample_set` input on the cord analyses.
  Arm row `mecharm-openarm-v2-with-hand` (hand of the MuJoCo v2 model as a point mass, source stated). With it the
  static model equals isle's MuJoCo statics to 0.01 N m on every joint over 577 reachable poses at 1 kg.

Units (SIMULATED motors as above, margin 3, 9 / 40 mm cord sizes, drum 20 mm):

| | motors | reduction | holds rated | holds peak | box L x across | output shaft |
|---|---|---|---|---|---|---|
| shoulder twist (joint 1) | 8 | 39.8 | yes | yes | 465 x 117 mm | 17 mm |
| shoulder bend (joint 2) with both cord drives passing | 10 | 39.7 | yes | yes | 565 x 120 mm | 17 mm |
| same with 8 or 9 motors | 8 / 9 | 39.8 | yes (1.04 / 1.17) | no: 1.23 N m asked, 1.04 / 1.17 held | | |
| elbow by cord | 4 | 27.7 | yes | yes | 255 x 117 mm | 12 mm |
| wrist bend by cord | 4 (2 also hold) | 19.6 | yes | yes | 248 x 117 mm | 8 mm |

Owed: joint 7; cords crossing cords and links, pulleys on different links; cord tests (695 N at the elbow peak);
a short-time motor rating (would let 8 motors hold the shoulder bend's 4 s peak); the coupling matrix for
control (isle); the reachable filter depends on the mount (isle's is the pedestal scene); detailed dynamics / wear.

## mpl-3: the drive bay, one shoulder box used four times (2026-12-29, built local)

Dustin 2026-12-29: "More than one box is fine so long as they can all rest on a single gantry assembly ... or two
paired gantry assemblies if necessary"; "If the shoulder joints need to be the strongest then it is preferable they
stay directly mounted rather than cord mounted"; "Split into two balanced halves"; "Instead of 5 motor 6 may be more
balancable?"; "we could use the same 2 6-sided motor boxes on both of those joints ... so we don't have to be making
as many different variations"; "so each can be like mirrored, so that there's less need to make different variants
of parts".

Built: rows `MechDriveBayLayout` (rule `mdb-shoulder-direct`) and `MechDriveBay`; analysis `mech-drive-bay`
(`mech_pulleys.custom.drive_bay`); solve input `units_on_joint`.

The arrangement (MODEL; motors SIMULATED as above):
- ONE shoulder box: 6 axial SRM, 39.2 : 1, 15 mm shaft, 360 x 117 mm, 7.5 kg of motors and gears. Used four times.
  A pair is one part twice, the second turned end for end and run the other way: the mounting must be the same seen
  from either side of the shaft (requirement, not yet a checked property of the box).
- Joint 2 (bend): two boxes riding on the first link, one each side, balanced. Margins held / asked: rated 1.52,
  peak 1.26 (with both cord drives passing, share 0.225 each). Adds 0.85 kg m2 to joint 1, sweeps 395 mm radius.
- Joint 1 (twist): two boxes on the gantry, above and below the axis, pinions on opposite sides of one gear on a
  hollow joint shaft (centres 127 mm; NOT designed). Margins: rated 1.72, peak 1.50. The axis stays free for cords.
- Elbow and wrist bend: 4-motor cord units across the arm, drums 105 mm behind joint 1 (27.7 : 1 / 19.6 : 1).
- Gantry room 543 across x 360 deep x 371 tall mm, 24.9 kg of motors and gears; no clashes. 32 motors in all.

Compared: 5 per half holds the bend peak at 1.06 only; one 8-motor unit on joint 1 also holds, but is a second variant.

Owed: the final gear pair and hollow shaft of joint 1; the joint structure between two halves and how two drives
share torque; the riding inertia in joint 1's duty (needs motion, not statics); packed cooling; whether one 4-motor
box can serve elbow and wrist; frames, bearings, drivers; the gantry itself.

## mpl-4: cord-box variants, single and paired (2026-12-29, built local)

Dustin 2026-12-29: "explore both that [one 4-motor box for elbow and wrist] and an alternate arm where we split into
2 2-motor boxes that are paired as well. By having paired and single-box variants and joint-mounted vs
gantry-mounted-pulley variants, we can start trying to narrow down ways we can optimize our arms per scenario".

The variant axes he names: per joint, (single | paired units) x (joint-mounted | gantry-mounted by cord).

Built: the bay rule places a cord drive as two equal units either side of its drums (`count 2`, needs `shaft_d_mm`),
one drive behind another (each at its own drum setback); check `cords_passing_shafts` (a cord of the drive further
back passes the nearer drive's shaft at drum radius x its share of the way from the eyelet; knob `cord_to_shaft_mm` 3).

Results (shoulder = four 6-motor boxes in all of them; motors SIMULATED, 36 V, margin 3; margins = held / asked):
- A two 4-motor designs (before): elbow 27.7:1 rated 2.75 peak 1.06; wrist 19.6:1. Gantry 543 mm across. 32 motors.
- B ONE 4-motor box x2: the elbow box (27.7:1, 12 mm shaft, 255 x 117 mm) also drives the wrist if the wrist's drum
  is larger (drum turns per joint turn 1.25 -> drum radius 32 mm against the 40 mm joint pulley): wrist rated 3.12,
  peak 2.58, motor 440 rad/s of 565 simulated. At 1.0 (40 mm drum) 3.20 / 2.07; at 2.0 the motor would need ~700
  rad/s, outside the simulation. Gantry 551 mm across. 32 motors, 2 box designs for the arm.
- C ONE 2-motor box x4, paired: box 28.4:1, 10 mm shaft, 152 x 117 mm, 2.49 kg. Elbow pair: rated 2.90, peak 1.13
  (better than the single 4: both motors of a 2-box are end units). Wrist pair (ratio 1.25): rated 3.13, peak 2.67.
  Elbow drive nearer the joint, wrist drive 127 mm behind it; wrist cords pass the elbow shaft 5.3 mm clear (the
  other order leaves 1.4 mm: clash). Gantry 344 mm across x 360 x 371. 32 motors, 2 box designs.
- D the same 2-motor box x3: elbow pair + ONE on the wrist (ratio 1.25): wrist rated 1.55, peak 1.35. 30 motors.
Cord routes re-checked at 640 poses (arm with hand, 1 kg) for wrist drums of 32 and 40 mm, near and far: all valid,
travel 3.81 mm (wrist), 3.22 mm (elbow), drum turns 0.58 / 0.47 (wrist), 1.035 (elbow).

NOT explored yet (proposed): joint-mounted elbow / wrist units (their mass on the arm raises every joint before
them: needs arm rows with the unit masses added, then the whole chain re-solved); a per-scenario comparison row.

## mpl-5: coherent ways of varying an arm; elbow and wrist units in the joints (2026-12-29, built local)

Dustin 2026-12-29: "eventually we will want to be able to develop ways of modulating these arms in terms of size and
motors and capability to suit particular needs"; "developing out what coherent ways of varying are for a robot arm
are important".

Built:
- `MechArmVariationAxis` rows: one coherent way of varying an arm each, with its values and WHAT IT DRAGS ALONG (the
  analyses to redo, in order). Seeded: mva-joint-mounting (on-base | on-joint | by-cord), mva-units-on-joint,
  mva-motors-per-unit, mva-box-sharing, mva-drum-ratio (all built); mva-payload, mva-motor-and-supply (partly);
  mva-arm-size (proposed).
- `MechArmDriveArrangement` rows + analysis `mech-arm-arrangement-loads`: a whole arm's drive (per joint: mounting,
  units, box, motors, size, mass) -> the riding units folded into the links, the arm sampled bare and with them, per
  joint the most the units add (`carried_nm`); motors, units, box designs counted.
- motors: solve input `carried_loads` (added to every duty point); requests `mdr-own-arm-elbow-on-joint`,
  `mdr-own-arm-wrist-on-joint`.
- The order that keeps an arrangement coherent: far end first. Wrist unit -> its weight on the elbow -> elbow unit
  -> both weights on the shoulder -> shoulder units -> bay.

Results (arm with hand, 1 kg at the tip, 640 poses; motors SIMULATED 36 V; margins held / asked):
- A 2.5 kg wrist unit in joint 6 adds 5.8 N m on the elbow (its rating: 9 rated, 27 peak) and 11 N m on each
  shoulder joint.
- E on-joint, single units: wrist 2 motors 38:1 (152 x 117 mm, 2.50 kg; 1.50 / 1.47); elbow 3 motors 128.5:1
  (220 x 120 mm, 4.17 kg; 1.49 / 1.53; 2 motors: 1.03 / 1.00); 6.7 kg rides at elbow and wrist and adds 20.5 N m to
  each shoulder joint (rating 20 rated, 40 peak): the 6-motor shoulder box no longer holds (0.85 / 0.91); 8 per box
  do (1.14 / 1.23; 459 mm, 10.0 kg), 10: 1.42 / 1.53. 37 motors, 3 box designs.
- F on-joint, paired units: wrist 2 x 2 motors (2.96 / 2.95: oversized; a pair of ONE-motor boxes would do but a
  lone motor is not in the saved gang simulation), elbow 2 x 2 motors 113:1 (166 mm, 2.70 kg each; 1.61 / 1.63);
  10.3 kg rides, +32.6 N m on each shoulder joint; shoulder boxes need 10 motors (1.09 / 1.29; 562 mm, 12.5 kg).
  48 motors.
- Against the cord arrangements B-D: 30-32 motors, nothing riding past the shoulder, 6-motor shoulder boxes.
- No on-joint unit fits the room of the fitted actuator (57 x 53 mm, 362 g at the elbow; ours 120 x 220 mm, 4.2 kg).
So on this arm, with these motors, driving elbow and wrist by cord is the lighter arrangement by a wide margin; in
the joint costs 5-16 more motors and room the arm does not have. Both stay as rows.

Limits of the comparison: statics; the duty of every joint is the fitted actuator's rating, not derived from the
payload (mva-payload 'partly'); the fitted actuators' own mass is not taken out of the links; the riding units are
not checked against the arm or the body; joints 3, 5, 7 are driven in none of the arrangements yet.

Next toward "modulating arms": a duty per joint derived from samples and a task (so payload and size axes become
real), a scaled arm row (needs a link mass model), a lone-motor and other gang simulations, and one analysis that
runs the whole chain of an arrangement (needs the unit solve to reuse a kept gang simulation instead of an hour's run).

### Attachments: weight and electricity per attachment (2026-12-29, proposed; with isle)

Dustin 2026-12-29: "We should also be counting weight and power in electricity needed per attachment as well, since
some will have screwdrivers, others may have low power alignment lasers attached, among other attachements needed
for assembly, discuss this with isle".
Axis row `mva-attachment` seeded as 'proposed'. Sent to isle (msg 8465d620): proposal = attachment rows (mass, mass
centre, working point, supply V, continuous / peak W, signal lines, working reaction, source), arm variant = hand or
changer + attachment + part, electrical budget per arm incl. the loom through the arm. Open with isle: who owns the
rows, which attachments first, MuJoCo body vs lumped mass, reaction loads, bus assumption. Not built until agreed.
isle's answer (2026-12-29, information): attachment rows are ISLE'S, module robot_mounts (RoboticToolCoupling,
RoboticToolHead with electrical_json {supply_v, continuous_w, peak_w, peak_s, duty, signals}, RoboticToolStation;
code tool_heads.py carried() = masses with places on the link); not committed yet, to come on isle/work. Mine: the
loom along the arm and the supply per arm (drives + attachment). First heads: compact screwdriver (benchmark 0.31 kg),
drill; laser next. OpenArm v2 cannot split hand from wrist: head = loads on the last link on top of the hand. Working
reaction on the joints is zero by D-mfc-7/8 (the jig dock takes spindle torque; the arm lets go during a press). No
bus limit on the control side. Open for Dustin (isle reports it): engine in the head (fed through the coupling,
cannot be let go while running) vs engine at the station (head is a bare spindle; no engine mass or power line on the arm).

## mpl-6: electricity per arm, attachment weight, the loom (2026-12-29, built local)

isle's attachment rows are on isle/work 019942b8 (robot_mounts; none seeded, none designed). Built on my side:
`MechArmSupplyRule` (row msr-drives-attachment-loom; knobs current density 4 A/mm2, drop 2 %, slack 1.3: all
PROVISIONAL, unsourced; copper from IACS), analysis `mech-arm-supply` (kept on the arrangement row as supply_json),
arrangement input `carried` (isle's carried() format), unit solve output `electrical` {rated_shaft_w,
most_continuous_input_w}.
Results (arm with hand, 1 kg; every drive at rated at once): C cord paired: 535 W at least, 1272 W at most continuous
(35 A at 36 V), loom copper 10 g (only the two shoulder-bend boxes ride: 6.7 A each). E on-joint single: 968 / 1491 W
(41 A), 26 g. Benchmark screwdriver 0.31 kg at the tool point adds 1.58 / 1.65 / 0.98 / 1.01 / 0.37 / 0.37 / 0.37 N m
on joints 1..7; its electrical need is not stated anywhere, so not counted (totals 'complete: false').
Owed: sourced loom sizing (heat check or public-domain derating table), peak draw, driver loss and place, loom
through twist joints, the loom's weight in the samples; per-attachment numbers once isle seeds heads.

## mpl-7: wire kinds and a wire fed from the gantry along the arm (2026-12-29, built local)

Dustin 2026-12-29 (he calls the wire supply "the loom"; my wiring bundle is renamed HARNESS to keep the words apart):
"let's make it something capable of looming generic wires if possible and/or ... optimized to different kinds of
wires like fiberglass wire or copper wire or carbon-nanotube-woven-rope"; "the loom itself should be able to be
mounted on the gantry so we do not have weight and threaded over a pulley system I believe with the ability to cut
the wire and strip it when needed"; "it should be a kind of arm attachement or series of arm attachements that get
composed". Purpose: winding wire into electronics being assembled.

Built: `MechWireKind` (mwk-copper-bare / -enamelled / -insulated, mwk-glass-fibre, mwk-cnt-rope; only IACS copper
resistivity and density are filled, every bend radius / pull is empty), routing row `mpr-feed-through`
(driven_kind 'feed', rule wire_feed:route_feed_through: one line, eyelet pairs at twists, a full turn round an idler
at bends), analysis `mech-wire-feed-route` -> `MechWireFeed` row, with the stations still to design (gantry: spool,
feed drive, take-up; end of arm: end guide, cutter, stripper).
Result on OpenArm v2 with hand, 640 poses, 15 mm idlers: valid past joint 4, 5 and 6; wire length in the arm 466 /
561 / 686 mm at the middle pose; it changes by 89 / 89 / 113 mm over the poses (the gantry take-up must absorb that).
Past joint 7 the line does not close (the joint-7 problem), so it ends 45 mm past joint 6, not at the tool point.
Bends not judged: no wire kind states a least bend radius yet.
Split proposed to isle (msg ab6ce046): end guide / cutter / stripper as composed RoboticToolHead rows, a wire passage
through the coupling, the span across joint 7: isle's. Spool, feed drive, take-up, the route, wire kinds: mine.
Owed: wire figures from sources or our own tests (bend radius, pull, cut and strip method per kind); friction ->
feed pull; wire stiffness; twist put into the wire by the twist joints; the gantry stations; the line beside the cord lanes.
RULED, Dustin 2026-12-29: "guide should always be there and stripper and cutter should be in series with it,
generally you guide it and then at the end of guiding it gets strip briefly and then cut". In the routing row:
stations end guide (always, 1) -> stripper (2) -> cutter (3), sequence guide / strip briefly / cut. isle's answers
(information): one head per coupling today; series stack = a head carrying a coupling face (small change on their
side); wire passage as a lines_json entry {kind passage, bore_m, lip_radius_m}; feed head on link6 by its own
coupling avoids crossing joint 7. MechWireKind gained max_twist_rad_per_m (empty).

## mpl-8 (2026-12-29): wire feed checks, gantry stations, sourced wire figures

Dustin: "build out what you think is needed go with recommendations".
- Sliding: the wire turns 2.99 rad round eyelet lips at every pose (past joint 6); end pull = entry pull x e^(mu x 2.99);
  mu unknown (no open source; own test owed).
- Twist: the three twist joints turn the wire's end up to 11.17 rad against the gantry end (17.7 rad/m): a swivel is
  needed. isle added a free-turning bore to the guide head (d57a4f4d); `for_heads.needs_swivel` True.
- Stations (MechWireStation): flanged spool (30 / 80 / 40 mm PROVISIONAL: 417 m of 0.64 mm enamelled, 1.19 kg),
  dancer take-up (68 mm travel, two falls), pinch feed proposed (needs mu). Analysis mech-wire-feed-gantry.
- Bend radii from NASA-STD-8739.4A / 8739.5A / EEE-INST-002 (bent once, not flexed): enamelled 1.5 d, insulated 3 d,
  glass fibre 10 d. 2 mm glass fibre needs 20 mm: 15 mm idlers and the 30 mm core fail. Bare copper, CNT rope: unknown.
- Live fault found and fixed: kept rows hand figures back as text (wire_row coerces).
- Open designs to borrow: WIRE_FEED_OPEN_DESIGNS_SURVEY.md. Dustin: the arm lays wire round jigs, assemblies and
  board to board, not only in circles; circle winders are another machine whose CAD we borrow.

## mpl-9 (2026-12-29): joint duty from a task

MechArmTask `mat-assembly-move` + analysis mech-arm-task-duty; motors solve input `duty`. Rated = most weight torque
over 640 poses; peak = + point-mass inertia (floor) x speed / reach time. Paired units count twice in inertia.
PROVISIONAL knobs: 1.3 rad/s (isle's fastest joint in 3 s moves, 183d0c1b), reached in 1.5 s, peak 4 s.
Cord arrangement C, hand, 1 kg (rated / peak N m): j1 16.4 / 17.6, j2 16.8 / 17.4, j3 7.3 / 7.5, j4 7.5 / 7.7,
j5-7 1.7 / 1.8. Solved, SIMULATED motors, 36 V, margin 3:
- shoulder: ONE 2-motor box at 128.5:1 per joint holds joint 2 (1.67 / 1.77; 165 x 120 mm, 2.74 kg); paired 3.33 / 3.53.
- elbow by cord, 2-motor box 136:1: 6.27 / 9.46; wrist: 27.8 / 42.8.
- left to itself the solve asks ~271:1, which the small planetary space cannot make: refused; 128.5:1 was given.
Reading: motor count is set almost wholly by the speed asked (a tenth of the maker's rated speed here), so the
movement side's timings decide it. Work split ruled by Dustin 2026-12-29: econ = engines + detailed physics (incl.
mechanical design of coupling, dock, heads per isle's reading, which Dustin confirmed to isle as "I agree with the
split of work" - isle's report); isle = MuJoCo, orchestration, firmware/HAL, rows.
Owed: timings per named task from isle (asked: 1.5 / 3 / 6 s moves); link turning inertia; several joints at once;
heat duty from timed steps; a lone-motor simulation (N=1 not in the kept gang run).

### mpl-9 addendum (2026-12-29): isle's measured moves against the unit solve
Cross-check: on isle's rack and dock poses (hand, 1.31 kg at the tool point) my statics equal the MuJoCo holding
torques to 0.01 N m on all joints. Short move (0.16 m): peak = hold + under 1 N m at 1.5 / 3 / 6 s (isle 1ac585ec).
Long reach (isle 235792e1): joint 1 over 4.887 rad, 0.41 kg m2, hold 16.65 N m; smooth moves 6 / 3 / 1.5 s:
peak speed 1.24 / 2.50 / 4.93 rad/s, peak torque 18.30 / 19.51 / 21.96 N m. Joint-1 unit, SIMULATED, 36 V, margin 3,
rated = hold at the move's peak speed (conservative for heat), held/asked rated / peak:
- 3 s: one 2-motor box 138.6:1 1.48 / 1.92; two 2.97 / 3.83.
- 1.5 s: one 2-motor box 70:1 FAILS 0.75 / 0.86; one 4-motor 75.6:1 1.47 / 1.78; two 2-motor 1.50 / 1.72.
- 6 s: refused, wants 284-313:1 (small planetary space cannot make it); 4- and 8-motor at 3 s likewise (148 / 155:1).
Caveats (isle): no joint speed limit in the model; 0.003-0.005 rad off target at the faster moves; one corner pose pair.
Owed: joint 2 on a long reach; higher-ratio gear space or a given ratio for slow tasks; heat from rms torque + moving share.

### Three-stage planetary space (2026-12-29)
Row mgs-planetary-small-three-stage (stages_max 3, three_stage_rule first-two-alike, both KNOBS); solve input
gear_space. A size takes 30-170 s (0.3-1.2 million sets). Long reach, 6 s move (1.24 rad/s), joint 1, SIMULATED:
one 2-motor box 282:1 2.90 / 4.03 (171 x 117 mm, 2.62 kg); one 4-motor 292:1 5.71 / 8.06; two 2-motor 5.79 / 8.06.
A lone motor cannot be solved (not in the kept gang run). Not live-checked (row and input only, offline + selftest).
Cycloidal stage as a second high-ratio variant: owed (Faze4 CERN-OHL-S, freecad.gears GPL-3.0 held).
isle wire-lay stand-in (f280d29b): 0.54 m path, joints 3 / 5 turn 0.68 / 0.66 rad (net -0.25 / -0.27), tool speed
mean 0.090 m/s peak 0.180 at 6 s: bare arm, labelled stand-in.

### Joint 2 against isle's two long-reach cases (2026-12-29)
isle: (A) fast, light: 3.49 rad travel, 3.52 / 1.76 / 0.88 rad/s at 6.83 / 4.86 / 4.00 N m peak; (B) loaded, slow:
hold 15.42, peak 16.94 / 16.56 / 16.39 N m at 1.03 / 0.52 / 0.26 rad/s (1.5 / 3 / 6 s). One unit, three duty points
(rated = B hold at B speed, fast = A, peak = B), three-stage space, SIMULATED, 36 V, margin 3, rated / peak:
- 1.5 s: one 2-motor box 144:1 2.30 / 2.19 (170 x 117 mm, 2.58 kg); 4-motor 4.42 / 4.37; two 2-motor 4.56 / 4.34.
- 3 s: one 2-motor box 311:1 4.91 / 5.61. 6 s: one 2-motor box 630:1 9.85 / 13.28.
Caveat: the pose set's largest joint-2 weight torque is 18.4 N m (above B's 15.42); case A is a corner pose with the
hand touching link 5 in the model. Encoder row enc-yh-jm2 owes isle: variant, shaft + whole-number turns, sign, zero.

### Holding at rest (2026-12-29): motors.custom.srm_standstill
The continuous curve starts at 31 rad/s; an arm mostly holds still. srx6-srm-axial-torque-s1, 36 V, 40 C ambient,
limit 100 C, spaced gang, ONE motor, worst rotor angle (SIMULATED, flux map at rest, loss in the on phase only):
- end unit: one phase on 2.10 A, 11.6 W, holds 0.0704 N m worst / 0.123 mean / 0.153 best; two phases on: 0.040 worst.
- middle unit: 0.0644 worst / 0.113 mean.
Turning at 31 rad/s the same motor holds 0.140 N m (gang of two 0.280): AT REST HALF OF THAT. One phase on beats two.
Against the solved units (asked motor torque at the hold): joint 2 one 2-motor box 1.5 s 144:1 asks 0.114 of 0.141
(1.23; 1.03 at the set's 18.4 N m); 3 s 311:1 2.7; joint 1 one 2-motor box 3 s 0.125 of 0.141 (1.13); 4-motor 1.5 s
0.228 of 0.270 (1.18). So the picks stand but with margins near 1.1-1.2, not 1.5-2.
Levers, not built: rotors of a gang set half a stroke apart (worst angles no longer coincide: toward the mean,
0.123), a brake or self-locking stage for long holds, stepping between phases. Owed: the unit solve taking a
'hold' duty point (speed 0) from this model.
