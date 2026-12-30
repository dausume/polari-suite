# Geartrain + motor (+ gang) pairing plan (arc gmp)

Started 2026-12-23. Status: PLAN; nothing built.

## Asks (Dustin, 2026-12-23)
- "check expired patents we can use too, pull in samples as generatable cad"
- "design a way to customize pairing geartrains to motor(s) to optimize for very specific speed and torque as an
  end result while accounting for ganging"
- "starting with the simpler versions and designing strategies for compressing those simple combinations into
  complex combinations"
- Context: "low cost and abundant material motors ... compete with high performance ... every trick in the book";
  motors are optimized first (srx-6 searches), then modulated by gangs and reducers; mechanical output power
  (W, Wh) is the raw potential a geartrain converts (srx6/search/power.py).

## Reuse (survey 2026-12-23; do not duplicate)
- gears: GearType/Gear/GearMesh/GearTrain/ShaftNode rows; gear_kinematics.solve_train (shaft graph: speed, torque
  through the efficiency chain, backlash, centre distance); planetary.py (ratio, assembly rules), planetary_geometry
  (sun/planet/ring placement, herringbone, fit); gear_motor.motor_driven_train; 8 gear types with literature
  efficiency bands (gr-1). Plan GEARS_PLAN.md: gr-2 strength screen (Lewis / contact) NOT built.
- mathshapes/custom/gear_geometry.py: pure-Python involute (external, internal, profile shift, helix, herringbone)
  -> meshes; mathshapes/cad_remote.py -> FreeCAD/OCC container. No STEP export of gears yet.
- mech: MechDriveKind reducer catalogue (spur, planetary, cycloidal, strain-wave, worm, belt, capstan) with one
  bench reference (How To Mechatronics 9CDH4NMT_Pc: printed planetary 16:1 78-95 %, cycloidal 15:1 60-66 % failed
  ~2 h, GT2 belt 16:1 95-97 % tensioned); MechAxisDriveTrain + mech_drivetrain.drivetrain_check (stages, k motors,
  reflected inertia, back-drive, endurance refusal); belt_drive / belt_search / belt_motor; mech_belts tables.
- mech_axis_specs: drive_size (motor x gang<=4 x distributed x ratio for lift routes), lift_capability (0.9 gang
  derate, UNTESTED), eq-mech-ganged-torque.
- motors: MotorGangDefinition + motor_gangs.evaluate (stack cooling loss, per-unit driver limit; shared shaft,
  clocking, unit variation NOT modelled).
- Open sources on disk: mech-app/incoming/drives (FreeCAD Gears GPL-3.0: involute, cycloid, bevel, worm, timing
  generators; Faze4 CERN-OHL-S cycloidal disc STEP; IJA MIT).
- Conflict to keep as two rows, never merged: cycloidal gear-type band 0.85-0.95 (literature) vs printed bench
  60-66 %.

## Sources
### Expired US patents (all filed before June 1995: 17 years from grant; Google lists each Expired). Found by a
research pass 2026-12-23 from Google Patents OCR; every number below must be re-read from the patent text
(pdftotext, own download dir) before it enters a row.
| category | patent | what | stated ratio / efficiency |
|---|---|---|---|
| strain wave | US2906143 Musser 1959 | elliptical wave generator, flexspline, ring +2 teeth | 200/198 -> 100:1; 10:1 to 1e6:1; efficiency no figure |
| strain wave | US2943513 Musser 1960 | dual (cupless / pancake) strain wave | 69-96 % at 100:1 "depending on workmanship and lubrication"; 80 % at 400:1 |
| strain wave | US3789700 Cotreau, Jacobs 1974 | roller-planetary wave generator | none |
| cycloidal | US1867492 L. Braren 1932 | eccentric disc + rollers, prolate trochoid ring | none stated |
| cycloidal | US4050331 R. Braren 1977 | widened-engagement cycloid cam | qualitative |
| two-ring planetary | US3081648 Duer (GM) 1963 | 9/31/72 fixed + 73 output ring, floating carrier, molded nylon | ~648:1; no efficiency |
| two-ring planetary | US3705522 Ogawa (GM) 1972 | 55 fixed / 57 output ring, eccentric planets | 28.5:1 |
| two-ring planetary | US3792629 Applebury 1974 | different circular pitches | 1:1 to >100000:1 |
| torque summing | US3168665 Holper 1965 | 4 motors, own trains, pinions on one output gear; clutch pinion so a failed motor does not jam | no figures |
| torque summing | US3479909 Fritsch 1969 | epicyclic splitter, 2/4 pinions on one bull gear | 12:1 example (text inconsistent) |
| torque summing | US4489625 White 1984 | split torque, balance beam for helical loads | ~100:1 |
| traction | US3216285 Nasvytis (TRW) 1965 | stepped-roller planetary friction drive | 8.33:1 example; hardened steel - NOT printable |
| cable | US4903536 Salisbury, Townsend (MIT) 1990 | pretensioned cable over stepped pulleys | >=10:1; ~96 % worst case, up to ~98 %; no backlash |
| compact / nutating | US3640154 Massie 1972 | inclined skew axle, face gears, coaxial | car example 1.8:1, 3.2:1 |
| compact / nutating | US3306134 Winiarski 1967 | wobble gear 101/100 | 100:1 |
No expired patent teaches choosing a ratio for a target speed and torque (textbook: w_out = w_m / i, T_out = n T_m i eta).

### Open papers (licence-checked; see SRM_RADIAL_AND_HYBRID_PLAN.md)
Cusimano & Casolo 2021 Machines 9(8) 159 (CC BY 4.0, re-verify): feasibility per transmission; Urs et al. 2022
arXiv 2202.12365 (CC BY): ratio-invariant motor metrics; Sim & Ramos 2022 arXiv 2203.00644 (CC BY): cooperative
actuation; Annaz 2025 (CC BY): torque- vs velocity-summed lanes; Krantz et al. 1992 NASA TM-105884 (US Gov):
split-torque load sharing. NOT usable: Meoni & Carricato 2018 (CC BY-NC-ND), Meoni thesis (CC BY-NC-ND).

## Method (proposed)
Target = (output speed w_t, output torque T_t, duty continuous | intermittent, optional inertia / backlash /
size limits). Candidate = (motor design from the srx searches, gang count + layout, reducer topology + ratio
split). Feasible when, at the motor speed w_m = i w_t on the motor's continuous curve,
  n_eff(n, layout) * T_m(w_m) * i * eta(topology, load) >= T_t,  and every stage is inside its stated range.
Rank: parts count, then mass, then loss (W), then cost tier; every candidate stays a row with its status.
Raw potential check first: if n * P_peak * eta_best < T_t w_t, no ratio can work (power gate, from power.py).

## Phases (small pieces, one at a time)
- gmp-1 source rows: each expired patent as a cited source row (number, dates, expiry basis, quotes re-read from
  the text); new MechDriveKind rows: two-ring compound planetary, cable reducer, wobble / nutating, multi-pinion
  bull gear (torque summing). Efficiency only as each source states it; no value -> unknown.
- gmp-2 simple pairing: one motor design, gang n in {1, 2, 4, 6, 8} on a common shaft (motor_gangs.evaluate),
  ONE stage (belt, spur, planetary), ratio continuous inside the stage's range. Reuses mech_drivetrain stages and the
  motor power curves. Output: feasible rows ranked, plus the reason each infeasible one fails.
- gmp-3 two stages: any pair of kinds, ratio split searched (equal split as the start).
- gmp-4 gang layouts: common-shaft stack vs n pinions on one bull gear (Holper / Fritsch: the bull gear IS the
  first stage, shared) vs separate reducers summed by a differential (velocity summing, Annaz). Load-sharing error
  and the untested 0.9 derate become explicit inputs with their basis.
- gmp-5 compression rules (simple -> compact; each keeps the ratio, states what it removes and what it costs, and is
  accepted only if a row-valued threshold says the trade pays):
  C1 two parallel spur stages -> compound gear on a shared shaft (fewer shafts / bearings)
  C2 compound train -> reverted (coaxial in/out)
  C3 two planetary stages -> one two-ring compound planetary (Duer / Ogawa): one stage, high ratio, efficiency open
  C4 n motors each with a first stage -> n pinions on one bull gear (Holper / White): shared final stage
  C5 two belt stages -> stepped cable drum (Salisbury): fewer parts, stated 96-98 %
  C6 very high ratio -> cycloidal (Braren) or strain wave (Musser) single stage
- gmp-6 generatable CAD samples (parametric generators reused by >= 2 designs, rule reusable-generated-geometry):
  two-ring compound planetary (extend planetary_geometry: two rings, shared planets, profile shift), cycloidal disc
  (Braren trochoid, pure math), stepped cable drum, multi-pinion bull-gear layout; meshes now, STEP via the CAD
  container later. FreeCAD Gears (GPL-3.0, on disk) is a reference for the cycloid and bevel profiles.
- gmp-7 strength screen (GEARS gr-2: Lewis bending, contact) before any reducer torque rating is trusted.
- gmp-8 review: each simplified pairing result gets an on-demand replay through the detailed model
  (gear_kinematics + motor drive sim), rule simplified-vs-detailed-review.

## Proposed rulings (adopt-by-judgement per D-judgement rule; record if changed)
- D-gmp-1 MechDriveKind stays the reducer catalogue; GearTrain rows are the detailed geometry behind it.
- D-gmp-2 a patent's efficiency or ratio enters a row only as quoted from its text; otherwise unknown.
- D-gmp-3 ganging is one concept across motors (MotorGangDefinition) and axes (gang count): gmp-4 links them; the
  0.9 derate is replaced by a stated load-sharing model or kept as an unverified knob with its basis.
- D-gmp-4 compression is a transform between rows (simple row -> compact row with a link), never an overwrite: both
  stay, each with its status.
