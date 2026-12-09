# Crucible hoist and pour — pilot test case (cpt), sub-plan E of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** deferred; anchors corrected, design not re-sliced. GEARS_PLAN gr-6 covers planetary and worm together. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN, nothing built.**

The pilot, in his words:
- an aluminium crucible filled with wax is heated;
- reaching temperature is detected;
- it is lifted (a pulley, with a planetary gearbox to amplify lift);
- it is moved, and poured into a standard-size mold block with a standard opening, easily and repeatedly;
- every part is a math model, so crucibles and mold slots come in many sizes;
- an Arduino (already modelled) on a breadboard (already modelled) is mounted with tentative placements for sensors and
  actuators;
- firmware comes later.

## 1. What exists for it (survey, econ tree)

| subsystem | exists | gap |
|---|---|---|
| hoist requirement | **`motors/m2_lift`**: CrucibleHoistRequirement (2.0 kg crucible, drum r 15 mm, worm 30:1 η 0.4 self-locking, pulley 2:1, lift 0.02 m/s), `hoist_report`, `lift_proof` with 1.5 margin, product `m2-hoist-drive` with 24 h hold gate (`objects/m2_lift/_shared.py:12-84` seeds, `:91-204` hoist_report, `:205` lift_proof; `m2_product_seed.py:40, 163`) | uses a worm, not a planetary; no crucible geometry |
| planetary gearbox | `gears/custom/planetary.py` planetary_ratio (buildable flag), configurations; equation rows; involute geometry (`mathshapes/custom/gear_geometry.py`) | **no seeded planetary train**; `solve_train` refuses planetary chaining (`gear_kinematics.py:217-227`) |
| lift motion | mech 1-DOF engine: slider + gravity, reflected_inertia (`motion_engine.py`) | lift assembly not modelled |
| heating | materialsScience fem_plate_thermal / transient; waxprint auger_melt (lumped, Biot check, enthalpy) and WaxFeedstockDefinition (cp, latent heat, k, melt window); ThermalProcessingProfile (`materialsScience/thermal_windows.py:30`) wax windows (beeswax 62-64, carnauba 82-86 °C) | **no heater object, no temperature sensor model**, no crucible heat model |
| wax | MSM waxes, WaxFeedstock, MasterFeedstock pellets | wax properties not yet in core sections (mat-3) |
| casting | MoldDefinition (derive_mold, stock box), sprue strategies, simulate_fill, pour_loading_report, chains | **fill sim refuses wax** (geopolymer-slurry, water-test only); **no standard mold block, no standard pour opening, no crucible / ladle** |
| shapes | mathshapes hollow frustum with walls (`shape_geometry.py:180-232`, shell mesh from `:669`), pot from wall thickness (`shape_modify.py:301`), spool from a winding (`spool_geometry.py:48`; no drum) | no crucible family with spout / pivot; no slotted mold block family |
| frame | extrusion beams + fittings + corner cube; materials | — |
| electronics | Uno R3 geometry (pv_shapes.py), breadboard seeds; ULN2003 PartBoard (`board/custom/part_seed.py:56`); Voron heater / thermistor pins as reference | **no thermocouple amplifier, SSR / MOSFET heater driver or stepper driver rows**; no 3-D board placement (sub-plan B) |
| materials | aluminium 6061-T6 / 6063 / 6060 / 6105 in the core; waxes as MSM identities | wax thermal and density sections (mat-3 / 4); aluminium thermal values partly priors |

## 2. The machine (first concept; every dimension is a family parameter)

- **Frame.** Extrusion-beam gantry (e.g. 30-series lattice profiles) with corner cubes / joining plates; a heating
  station, a lift axis, a traverse axis and a pour station side by side.
- **Crucible** (family `crucible`): aluminium hollow frustum or cylinder with:
  - wall t;
  - base t;
  - pour spout (a V-lip at angle);
  - two trunnion pins on the tilt axis placed slightly above the full-load centre of mass, so it hangs upright
    (stability rule);
  - a lifting bail;
  - a thermocouple well or clamp boss.

  Parameters:
  - capacity → inner radius / height;
  - wax fill fraction;
  - material (core model);
  - wall from a hoop-stress and handling rule, plus a minimum printable / machinable wall.

  Derived: empty and full mass, centre of mass vs fill, pour-lip height, tilt angle to pour all of it.
- **Heating station:** a hot plate or band heater under / around the crucible; insulated base.
  - Heater as a new part kind: rated power, voltage, size, max temperature.
  - Sensing: a K-type thermocouple in the well, read by a MAX31855-class amplifier (a breakout on the protoboard: the
    bjc-2 case). Backup: a thermistor on the plate.
  - **Safety:** a bimetal thermal cutoff in series with the heater (independent of firmware), an over-temperature
    margin below the wax smoke point (ThermalProcessingProfile smoke ranges), and an SSR / MOSFET driver rated for the
    heater.
- **Hoist:** a drum or pulley lift through a planetary gearbox driven by a stepper.
  - **Key engineering point:** a planetary stage is NOT self-locking (the M2 worm is). The pilot needs one of:
    - a holding brake;
    - a worm + planetary combination;
    - the stepper's holding torque with a margin and a power-loss drop analysis.

    The hold requirement reuses M2's 24 h hold gate as the acceptance rule.
  - Sizing reuses `hoist_report` / `lift_proof` with the planetary ratio in place of (or after) the worm.
- **Traverse:** a carriage on a beam (belt GT2 or lead screw TR8, both in the mech catalogue) moving the hanging crucible
  from the heating station to the pour station.
  - Sway / settle check with the 1-DOF engine (pendulum on a moving support: a later slice).
- **Tilt-pour:** a second small actuator (servo or stepper + gear) rotates the crucible about its trunnions at the pour
  station; or a fixed tipping cam that engages the bail as the carriage arrives (purely mechanical, repeatable).
  - Tilt torque = full-load weight × (CoM offset from the trunnion axis) over the pour angle range (a family-derived curve).
- **Mold block** (family `mold-block`): a standard block (outer size from a size ladder) with:
  - one or more slots / cavities;
  - a **standard pour opening** (funnel cone + sprue diameter, top face, at a fixed position relative to two locating
    features);
  - vents;
  - locating pins / pockets so it registers in a **mold nest** at the pour station;
  - a parting plane, for removal.

  The cavity comes from casting.MoldDefinition (part shape → derived mold). The standard opening is a sprue strategy
  (`top-gate-default`) with fixed dimensions per ladder size.
  - Repeatability: the nest fixes the opening's position, so the crucible's pour lip trajectory lands on the funnel
    every time. A tolerance stack check combines carriage repeatability, nest locating, and lip-to-funnel offset.
- **Electronics** (tentative placements, no firmware):
  - Uno R3 on a breadboard (or protoboard) on a carrier plate on a frame beam, away from the heat zone;
  - thermocouple amplifier breakout;
  - SSR / MOSFET heater driver;
  - two stepper drivers (hoist, traverse) + tilt servo / stepper driver;
  - limit switches (hoist top / bottom, traverse ends);
  - optional load cell on the hoist line (fill and pour completion);
  - a power supply.

  Wiring routed along slot runs with clips; heater and thermocouple leads with high-temperature insulation near the
  heat zone (sub-plan D).

## 3. Physics runs (each gated by material coverage)

1. Crucible heat-up time and wax melt (lumped first, using waxprint auger_melt's enthalpy method; plate transient FEM
   for the base).
   - Needs: aluminium thermal-transient (valid / provisional) and wax density / cp / latent heat / k (mat-3 migration of
     WaxFeedstock values).
2. Hoist torque chain, holding, and the motor-in-step proof (reuse `hoist_report` / `lift_proof`).
   - Needs: planetary chaining in `solve_train` (gr-6), or a manual ratio until then.
3. Lift and traverse dynamics (1-DOF engine): reflected inertia, accelerations that keep wax from sloshing (a
   surface-tilt limit, later).
4. Tilt torque curve and pour rate vs angle (geometry-derived), then **wax fill** of the mold cavity: extend
   `casting.simulate_fill` with a wax pour material (it refuses metals; wax is a liquid like its slurry cases).
5. Frame and crucible structural checks (linear-elastic FEM, materials graded), and a thermal stress check for the
   crucible wall (thermoelastic coverage).

## 4. Slices

- **cpt-0** Concept assembly skeleton: frame beams, station placeholders, Uno + breadboard tentative placement (needs
  emm-1), a test MechAssembly with named stations.
- **cpt-1** `crucible` family (MathShape + Matrix, native check). Derived CoM, mass and tilt curve. Sizes ladder.
  Aluminium from the core.
- **cpt-2** `mold-block` family with the standard pour opening + nest locating features; a cavity via
  casting.MoldDefinition; a size ladder.
- **cpt-3** hoist: a seeded planetary train (gears) + drum; the hold strategy decision; hoist_report / lift_proof with
  the new ratio; brake or worm option.
- **cpt-4** heater + thermocouple + driver part rows (embedded), sensor mounts (emm-3), safety cutoff; a heat-up run.
- **cpt-5** traverse + tilt mechanism; pour geometry; tolerance stack to the funnel.
- **cpt-6** wax fill simulation (casting extension) and the full cycle walkthrough (heat → detect → lift → move →
  pour → return).
- **cpt-7** wiring harness for the pilot (wrh-1..3) and the build walkthrough.
- **cpt-8 (later)** firmware: hwnocode solution over the pilot's pins; twin; hardware.

## 5. Decisions for Dustin

- **D-cpt-1** Hold strategy for the planetary hoist:
  - (a) a brake;
  - (b) worm + planetary;
  - (c) stepper hold + drop analysis.

  Recommended (b) or (a): M2 already proves the worm path.
- **D-cpt-2** Tilt by a second actuator vs a passive tipping cam at the pour station. Recommended: the cam first
  (repeatable, no extra driver), with an actuator as the alternative.
- **D-cpt-3** Heater kind: hot plate under the crucible vs a band heater. Recommended: a hot plate first (simpler
  mounting, wax visible).
- **D-cpt-4** Standard mold block ladder: sizes and opening dimensions (funnel top Ø, sprue Ø, position).
  Recommended: block outer sizes on the extrusion pitch (e.g. 60 / 90 / 120 mm) so nests mount on the same beams.
- **D-cpt-5** First crucible capacity and wax (e.g. 250–500 ml, carnauba-rich or MVW blend); this sets the load the hoist
  is sized for (M2 assumed 2.0 kg).
