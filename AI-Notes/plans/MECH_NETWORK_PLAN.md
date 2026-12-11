# Mechanical networks: schematic + state-space view of mechanical systems (arc mns)

## 1. Rulings (Dustin 2026-12-08)

- "an equivalent of a circuit diagram or schematic view for our mechanical systems ... symbols for mechanical
  drives, electric motors, gantries acting like the mechanical circuits but needing different visualizations per
  gantry type ... abstractions that clearly relay the mechanical behavior itself as a state-space".
- Survey first (survey-before-mapping): nothing mechanical existed. The nearest are the magnetic circuits (magnetics:
  MagneticCircuitDefinition / FluxNodeDefinition) and the electronics schematics (pcb Symbol / SchematicNet,
  hwnocode schematic sheets).
- Recommendation taken ("go with your recommendations"):
  - rows typed by bond-graph role (I, C, R, Se, TF, GY, constraint, ground), so a network IS a state-space model;
  - drawn with kinematic-diagram style symbols (ISO 3952 / Modelica-library idiom);
  - generated from the gantry / drivetrain rows, never drawn by hand.
- "multiple reference plane views and each view should be from above, so we can split out the diagram into multiple
  levels, and we should be able to tell the angle they are at in the z-axis despite it being flat and/or shortened".

## 2. Built (mech module, uncommitted)

**Rows (`objects/mech_network`):**
- `MechNetworkElementKind`: 20 seeded `mech-el:*` kinds, each with a bond role, symbol key and domain, and the
  MechDriveKind it draws.
- `MechNetwork`.
- `MechNetworkLevel`: a horizontal reference band, z_min..z_max.
- `MechNetworkNode`: one velocity, a 3-D schematic position, and an axis (moves along / turns about).
- `MechNetworkElement`: node_a, node_b, params, basis.
- `MechSchematicView`: one SVG per network × level (derived).

**Engine `custom/mech_network.py`:**
- `build_network(drivetrain)`: the topology depends on the gantry layout.
  - **Single axis:** motor chain → linear-drive TF → compliance → carriage (mass, guide, friction, gravity if
    vertical).
  - **CoreXY:** two motors with vertical shafts below the belt plane, then a coupler with x = (a+b)/2 and
    y = (a−b)/2, then toolhead X and Y.
  - **Bridge:** two motors and screws, both compliances into one beam node above the screws.
- `state_space(network)`:
  - every node velocity is a linear map of the independent coordinates. Transformers and rigid links propagate it;
    a compliance with a known k starts a new coordinate.
  - M = Σ m JᵀJ, K = Σ k dᵀd, C = Σ c dᵀd.
  - A = [[0, I], [−M⁻¹K, −M⁻¹C]], B = [[0], [M⁻¹G]].
  - Gives the natural frequencies and the rigid-body mode count.
- `render_views(network)`: one SVG per level, seen from above (+z toward the viewer).
  - **Out of plane:** dashed, with the z-angle and the true length labelled (plan length too).
  - **End-on:** dot-in-circle (+z) or cross-in-circle (−z), with the angle.
  - **Between levels:** a pentagon off-level connector on each level, with the z-angle and the true length.
  - **Node axes:** an arrow, or an end-on mark, labelled "moves along / turns about ∠z".
  - A legend of the symbols used on that drawing.
- `network_from_drivetrain`, `all_networks`.

**Values:**
- Screw stiffness E A / L uses E from MechMaterialOption steel_carbon (200 GPa) and L = full travel.
- **TR8 root diameter:** ISO 2904 d3 = d − (P + 2 a_c), with a_c recalled, not checked against the standard.
- **Ball screw:** nominal d, so its stiffness is an upper bound.
- **Undetermined (gaps, never invented):**
  - belt stiffness (treated as rigid, so no belt resonance);
  - guide friction (undamped modes).
- The beam height in the bridge is a schematic value.

**Results (offline = selftest):**
- Lift: 1 DOF with no resonance; the rotor reflects 256× through 16:1.
- Z TR8x8: 559 Hz.
- Bridge: 299 Hz racking, 562 Hz in phase.
- CoreXY: 2 rigid modes; M_ab = 0.

**Analyses:** `mech-network-from-drivetrain`, `mech-network-all`, `mech-network-state-space`,
`mech-network-render` (+ `mech-run-*`, upserted by the `[MclSolutionSeed]` pass).

**Page:** `/display/mech-networks`.
- The SVG panel reads the CRUDE `/MechSchematicView`.
- Tables: networks, levels, nodes, elements, drivetrains (Build all), element kinds.

**Frontend:** an additive change to `api-svg-panel`. It accepts a CRUDE body whose rows carry `svg_text`, one
selectable drawing per row, inlined. No custom door.

**Selftest:** `mech_network_selftest` 21/21.

## 2b. Filters and behaviour views (mns-2, Dustin 2026-12-08)

Ruling: "filter to different kinds of mechanical parts and different kinds of views that show visualizations
focusing on different kinds of behaviors in the mechanism".

**Behaviour views:** 7 `MechSchematicViewKind` rows; every network × level × view is one MechSchematicView.
- **Structure.**
- **Motion:** distance per motor rev, compliances taken as rigid.
- **Force flow:** effort carried at the motor's lowest-speed pull-out torque, after each η; line weight scales with it.
- **Inertia:** reflected to the motor shaft, as a share of the total.
- **Stiffness and modes:** k values, frequencies, lowest mode-shape arrows.
- **Losses and loads:** η per transformer and the chain product, friction, gravity, mass.
- **Value basis:** colour by the weakest basis.

**Part filter:** 11 `MechNetworkPartGroup` rows plus the 20 element kinds.
- Every drawn element is a `<g class="mel k-<kind> p-<group>...">`.
- The SVG's own `<style>` dims the rest when `data-focus` names a group (`mech-part:<g>`) or a kind (`mech-el:<k>`).
- api-svg-panel's new `focus` input sets `data-focus` from the page scope `part`.
- Both selector tables write that one scope, so the last pick wins.

**Page:** view / part-group / part-kind selectors, then the drawing (`/MechSchematicView?pick_key=<network>|<view>`).

**Core bug found, worked around, NOT fixed (shared core):**
- `objectTreeManagerDecorators.dictAttributeRequirementsForQuery` resets `eliminatedInstances = []` (a list) after
  each attribute (three places).
- A CRUDE GET with two field filters raises "list indices must be integers" and `_applyFieldFilter` falls back to
  UNFILTERED rows.
- One-line fix: `= {}`.
- Workaround here: the single field `pick_key`.

Live (backend20): Build all made 6 networks, 25 nodes, 59 elements and 84 drawings; frequencies match the selftest.
Selftest 32/32.

**Page seeding (OPEN, Dustin 2026-12-08: "most likely you are just doing something wrong"):** the manifest `pages`
entry did not produce a live DisplayDefinition on backend20/21 (mech-beams is missing too). My workaround (adding
the page to polariServer's seed list) was REVERTED; only the manifest entry remains. The live row was created
through the CRUDE POST door. Find the intended registration path before relying on it.

**Two-field CRUDE filter bug: leave for now (Dustin 2026-12-08: "I'm going to want that handled delicately").**
It is only noted here; the `pick_key` workaround stays.

**Live (backend21):** the combined `pick_key` filter returns exactly the 2 level drawings for a network + view.
Visual check of the page NOT done: the desktop has no screen attached (0x0), and the headless SVG-to-PNG converter
install was refused.

## 2c. Time-domain simulation (mns-3, Dustin 2026-12-08 "the simulation itself")

`mech/custom/mech_network_sim.py`; row class `MechNetworkSimRun` (move, summary, decimated series, verdict, gaps,
svg_text plot); analyses `mech-network-simulate` / `-simulate-all`; page rows 2-3 (plot panel + runs table);
selftest `mech_network_sim_selftest` 16/16.

- Mechanics: the network state space M q'' + C q' + K q = G T + f_gravity.
- Motor: hybrid-stepper torque-angle law T = T_avail(|w|) sin(N_r (theta_cmd - theta)), N_r = 90/step angle,
  T_avail = pull-out curve (holding torque at 0, 0 past the last published point, flagged as a gap).
  Damping acts on SLIP (w - w_cmd), c = 2 zeta sqrt(N_r T_hold J); zeta = 0.05 KNOB (no datasheet value).
  (Damping on absolute rotor speed was tried first and wrongly made the planetary lift stall: reflected drag.)
- Command: trapezoid of the target load; motor angles from the RELAXED network (q_free = -K_ff^-1 K_fm theta),
  pseudo-inverse over all loads. (Rigid node maps were tried first: on the bridge they drove one screw only.)
- RK4, dt = 1/(40 f_max), f_max over modes, each motor's own torque-stiffness frequency and its electrical
  cycle N_r x rev/s at peak speed. Pre-roll >= 4 decay time constants so gravity has settled.
- Lost sync: following error > 2 full steps. Settle tolerance: one full step of load travel.
- Joules per move: motor work integral |T w|, copper 2 I^2 R x move time (holding power reported separately),
  potential m g dz.

Default move (50 mm at 80 % of the mgt-2 usable speed, the drivetrain's target acceleration): all six follow.

Live run (backend22, 6 MechNetworkSimRun rows):

| network | speed, accel | max following error (full steps) | motor work J | copper heat during move J | m g dz J |
|---|---|---|---|---|---|
| corexy-x-ms17hd6 | 960 mm/s, 10 m/s2 | 0.36 / 0.36 | 0.73 | 2.94 | 0 |
| z-tr8-4118m | 96 mm/s, 0.5 | 0.12 | 1.47 | 6.18 | 1.47 |
| bridge-y-st5918 | 300 mm/s, 2 | 0.38 / 0.38 | 5.03 | 12.96 | 0 |
| lift-direct | 50 mm/s, 1 | 0.67 | 2.50 | 10.92 | 2.45 |
| lift-planetary16 | 60 mm/s, 1 | 0.18 | 2.49 | 9.29 | 2.45 |
| lift-cycloidal15 | 43 mm/s, 1 | 0.13 | 2.47 | 12.63 | 2.45 (still refused on endurance by mgt-2) |

Copper heat dominates every move: the chopper holds rated current whether or not the motor works.
Hand checks: held lift settles at asin(0.3121/0.63)/50 = 0.330 full steps (sim 0.330); command gains 157.08 /
2513.3 / 628.3 rad per metre; lift-direct at 400 mm/s, 5 m/s2 loses steps.

Gaps: belts rigid (no belt stiffness) so the belt networks show no resonance; guide friction 0; driver current
rise / back-EMF not modelled (the pull-out curve stands in); microstepping not modelled (full-step sine law).

## 2d. Part math models (arc mpm, Dustin 2026-12-08)

"we should be trying to derive ways to convert them into adjustable math models for the simpler manufacturable parts
so that they can be reused in multiple contexts as math definitions." Same ruling as mag-20.

`mech/mech_physics_equations_seed.py`: 18 `EquationDefinition` rows `eq-mech-*` (LaTeX + symbol meanings + basis)
and 5 `PartArchetypeDefinition` rows (at-leadscrew, at-pulley, at-belt, at-linear-rail, at-stepper-motor; the first
four were already named by MechPartFamily.archetype_ref but did not exist). `mech_eq` / `mech_eq_fn` read the LIVE row
first (edit takes effect without a deploy) and compile it once for hot loops. The drivetrain check, gantry travel,
network screw stiffness and the simulation's stepper law now all evaluate these rows; outputs equal the earlier
inline code to 3e-13. Selftest `mech_physics_equations_selftest` 33/33, including: editing the live efficiency row
halves the drivetrain force; editing the stiffness row doubles the network spring.

Open:
- ballscrew-sfu points at at-leadscrew (sliding model) but rolls: needs at-ball-screw (eta 0.90 knob today).
- 24 of 30 mech families still have no math model: at-screw (4), at-t-nut (3), at-nut, at-washer, at-bracket (2
  each), at-extrusion, at-bearing, at-linear-bearing, at-drawer-slide (1 each), gridfinity bins (5), 2 blank.
  Next most reusable: at-extrusion (EI bending/deflection, shelves + gantry beams), at-screw / at-nut (preload from
  torque, thread stripping), at-bearing (L10 life).
- belt specific stiffness and rail friction / load ratings still not held (stated as gaps on the archetypes).

## 2e. Motor casing frames (Dustin 2026-12-08: "do we have Nema motor sizes we still need to account for" ...
"NEMA series is a standardized electric motor bracketing format and not a motor itself ... categorize electric
motors by their bracketing/casing")

Three layers, kept apart:
- mount standard: `MechMotorMountStandard` rows (mech/objects/mech_motor_mount): NEMA ICS 16 (geometry held,
  coverage partial), NEMA MG 1, IEC 60072, de facto DC can / RC outrunner / micro gearmotor / RC servo (listed, no
  dims invented). frames_json is filled from the family at seed time.
- frame size: family `motor-frame-nema` (catalog_import.import_motor_frames, archetype at-motor-frame), ONE variant
  per frame (NEMA8, 11, 14, 16, 17, 23, 34), face geometry only: face, pilot (male bore-<d>H7), usual shaft (male
  bore-<d>H7, length per motor), 4 holes (tapped female thread NEMA 8-17; through `bore` socket keyed by the screw on
  23/34). NopSCADlib tuples of one frame must share a face (checked) and are kept as example_bodies.
- motor: MotorCatalogEntry gained mount_standard + mount_frame (seed _converge onto live rows); nema_frame kept;
  motor_kind is the separate axis.
Sources: NopSCADlib stepper_motors.scad / stepper_motor.scad vendored at the pinned commit (GPL-3.0-or-later); NEMA 11
and 34 from datasheets; survey of all 31 motors' mount dims read off the drawings:
`modules/mech/custom/stepper_mount_dims.json`. Correction: NopSCADlib NEMA23 thread_d 3 -> through 5.0 for M5.
Disagreements kept on the rows (frame_note): NEMA 14 pitch 25.91 vs 29; HT17-275 4-40 UNC; PKP268 8 mm shaft;
ST8918 14 mm shaft; NEMA 8 shaft length; HT34-505 no drawing.
Selftests: mech_motor_frame_selftest 23/23, catalogue 64/64, analysis 25/25, equations 33/33, motor_card 22/22.

All sizes (Dustin: "go ahead with both, I want to account for all sizes"):
- Frames held: NEMA 6, 8, 11, 14, 16, 17, 23, 24, 34, 42 (10). NEMA 6 / 24 / 42 from datasheets (Lin 206-12-01;
  Nanotec ST6018 + Oriental PV267 + Anaheim 24Y508S; Nanotec ST11018 + Anaheim 42N214S). NEMA 24 = a 60 mm body on
  the NEMA 23 bolt pattern (M4 through holes). NEMA 42: 109.86 sq, 55.52 pilot, 89 pitch, 8.33 holes (M8 tight).
  NEMA 52: NOT held (only reseller listings, no acceptable datasheet) - stated on the standard row.
- Motor catalogue 31 -> 38 (motors.motor_catalog_data.CATALOG_FRAMES_2026_12_08). MOONS MS16HR (Size 16) is a ROUND
  39 mm body: mount_standard 'round-flange stepper (de facto)', mount_frame ROUND39; standard row
  mech-motor-mount:round-flange-stepper. The square NEMA 16 face has no catalogued motor with a curve (MS16HS has no
  curve; moonsindustries.com refuses automated access).
- GAP: NEMA 6 M1.6 holes - no M1.6 screw in the catalogue (VARIANT_THREADS starts at M2).
- Prices: mech/mech_motor_price_seed.py from mech/custom/motor_prices_2026-12-08.json -> 11 SupplySourceProfile +
  66 PriceCitation rows (57 hobby / low-cost industrial points over NEMA 6-42 + ROUND36, 9 catalogued motors). item_ref
  'cat:...' or 'motor:<frame>:<vendor>:<model>'; 3 is_estimate (inferred NZD, contradictory VXB page, LDO kit priced
  per kit). Still unpriced: Lin 4118M-01 / 5718M-05P, AMP HT08-221 / HT11-013, Haydon Kerk M43H40, Trinamic QSH8618,
  MOONS MS17HD6P4200 (Mouser / Farnell / Newark / Arrow timed out; DigiKey US, StepperOnline, RS UK refused).
- Selftests: mech_motor_frame_selftest 29/29, mech_motor_price_selftest 8/8, catalogue 64/64, analysis 25/25.

Steps 2-5 (Dustin 2026-12-08 "restart and move on"), all catalogue / seed rows, selftests green:
- Step 2 per-motor bodies: family motor-body-stepper, 37 variants (HT34-505 skipped: no drawing). Each has its own
  shaft (dia, length from the face, round / D-flat depth+length / keyway; inch figures converted; depth derived from
  "X across flat" where only that is printed), its own holes (thread key incl. M2.6x0.45 and #4-40UNC; through holes
  name the largest screw they clear) and frame_ref + frame_deviations. Found: Oriental PKP235 bolt pitch 29 (drawing
  p21: 29 +/-0.2), not NEMA 14's 26 - it does not fit a NEMA 14 plate; AMP HT17 #4-40 UNC holes; PKP268 / ST6018 8 mm
  and ST8918 14 mm shafts; QSH5718 / PKP268 flats flagged by the survey. Pilots within 0.05 mm key to the frame
  (NEMA 34 pilot now 73.025 = 2.875 in). Source row hand:stepper-survey.
- Step 3 plates: family motor-plate-nema (archetype at-motor-plate; eq rows eq-mech-motor-plate-pilot-bore / -side,
  eq-mech-screw-length-max-blind / -min-engaged). Knobs: t = max(5, d), pilot +0.2, margin 2d, bottom gap 0.5,
  counterbore to >= 3 mm. Engagement k READ from fit_checks THREAD_ENGAGEMENT_FACTOR[aluminium] = 2 d.
  >>> FINDING FOR DUSTIN: no NEMA motor's tapped holes meet the 2 d aluminium rule (M3: 3.8-4.5 mm deep, 6 needed;
  best achievable 3.0 mm). Plates take the most engagement the hole allows and say ENGAGEMENT SHORT; not relaxed.
  Needs a ruling (maker-designed hole = accepted?) or a pull-out citation.
  Through-flange frames (23/24/34/42): screw length not chosen - flange thickness not surveyed (gap).
- Step 4 couplings: family shaft-coupling from NopSCADlib shaft_couplings.scad (SC_5x8_rigid, SC_6x8_flex; vendored
  at 00ec289, archetype at-shaft-coupling). Shafts no coupling takes: 4 (5 motors), 6.35 (7), 12.7 (3), 14 (1),
  19.05 (2) - gap, listed on the family.
- Step 5 assemblies: mech/mech_motor_assembly_seed.py, mma-nema<n> for 6 8 11 14 17 23 24 34 42 (+ composition
  rows). fit_checks + dof_solver: 8/11/14/17 clean (mobility 0 / 1 / 1 / 1 = the rotor); 6/23/24/34/42 FLOATING
  (no screw chosen) - honest. Gap in fit_checks: check_fastened_joint does not judge a screw into a BODY's blind
  tapped hole (only screw+nut / integrated grub); the plate row carries that verdict for now.
- Counts: catalogue 24 sources / 29 families / 462 variants / 1726 features; physics eq 22, archetypes 8.
- Selftests: motor_frame 47/47, motor_assembly 8/8, motor_price 8/8, catalog 64/64, analysis 25/25,
  physics_equations 37/37, assembly 96/96, furniture 56/56.

## 3. Open

- Electrical side of the motor gyrator → link to the motor card / magnetic circuit (one graph coil → rotor →
  carriage).
- Belt stiffness (needs an open GT2 EA source), guide friction / damping, reducer stiffness and backlash.
- Networks for whole gantries (all axes at once), not one drivetrain at a time.
- Interactive drawing (Codex owns visualization): the SVG is the first, row-backed version.
- Time-domain simulation of x' = A x + B u with the pull-out curve as the torque limit.
