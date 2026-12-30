# Solenoid refinement → impulse clock assembly and make process (arc srf)

Opened 2026-12-20. Follows [SOLENOID_WINDING_ASSEMBLY_PLAN.md](SOLENOID_WINDING_ASSEMBLY_PLAN.md) (arc swa) and
[SOLENOID_IMPULSE_CLOCK_PLAN.md](SOLENOID_IMPULSE_CLOCK_PLAN.md) (arc sic). Everything here is simulated or planned.
No hardware build is scheduled.

## 0. Dustin, 2026-12-20 (verbatim)

> what should we do next in terms of work, how are our electrical engines organized tight now and do we have which
> ones we want to prioritize development of into a specific assembly and make process. Maybe refining the solenoid
> from lessons learned shoumd be next step

> Right I think we do also need to account for making springs and what kind of spring or springs needs sourced or
> made for the solenoid to return back to the chamber.

## 1. Why the solenoid

It is the only electrical engine near a real assembly and make process: winding-assembly tree (swa), bore liner,
life model, prototype sheet with acceptance tests. Every rotary design (SRM, axial flux) is simulated at 1–3 % of a
same-frame NEMA stepper's torque, so none goes to a make process yet.

## 2. Lessons learned to carry in

1. PLA creep counts as failure. The PLA spool only passes with the brass bore liner, at 2.6 % duty and a 40 °C hot
   spot. The motor-family work (former limits per material, the spool-embedded insulation route, geopolymer formers)
   has not reached the solenoid.
2. Liner wear limits life: 66–232 h at 1 stroke/s; rough 165–580 days at 1 stroke/min. The wear coefficient is weakly
   sourced; plunger wear has no cited rate.
3. The strike carries >1000× a clock tick's energy: an overrun lock and the lowest reliable drive voltage are needed.
4. Open simulation gaps: force between 0 and 3 mm not converged; return spring assumed (20 N/m, 0.05 N); the solid
   pole's eddy time (17 ms) is a large part of the 38 ms seat, so the seat time is optimistic.
5. Solenoid seed rows insert by name only: `bore_liner` never reached a live DB, and a run labelled "liner" was a
   copy of the no-liner design. Fix with `_converge` (proven on an existing DB for MechPartFamily, 2026-12-20).
6. Two solenoid lines exist: materialsScience `viab-3spool` (+ brass liner) and the motors campaign
   `exp:solenoid-latch-pilot` (wire-bundle plunger, 1314 turns, prototype sheet). Check how much they share first.
7. No-code-literals rule: the solenoid code predates it (e.g. `campaign_solenoid.FIXED` holds the spring, wire,
   supply). Designs, knobs and limits become seeded rows.

## 3. Springs (Dustin 2026-12-20)

### 3.1 What exists (survey 2026-12-20, framework dev-holiday fdf7191b)

- No spring design code anywhere: no rate, stress, buckling, fatigue or coiling model.
- The solenoid's return spring is a fixed number: `motors/custom/campaign_solenoid.FIXED` spring 20 N/m, preload
  0.05 N; `solenoid_actuator` takes `spring_N_m` / `preload_N`; `solenoid_lifetime` reports the return element as a GAP.
- `mech_screw` split nut uses a bought spring as stated knobs ("no spring-steel rows held"); `jig_generation`'s
  split-nut clip reads it.
- `mech` material seed has one generic row: misc / spring, steel_carbon or stainless_a2_a4, note "music wire / 302".
- `materialsScience/wire_mechanics.springback` models copper wire springback on a mandrel; the same physics sizes a
  spring-coiling mandrel once spring-wire properties are rows.

### 3.2 Which springs the solenoid clock needs

| Spring | Job | Kind (first candidates) |
|---|---|---|
| Plunger return | push the plunger back out to the open stop after each pulse | helical compression (in the bore behind the plunger, or outside on the plunger tail); extension as a variant |
| Pawl spring | keep the drive pawl on the ratchet | wire or flat |
| Backstop click spring | keep the click in the teeth | flat leaf or wire |
| Overrun lock (if sprung) | hold the lock against the wheel | to decide in sic-2 |

### 3.3 What the return spring must satisfy

- **Force window:** at every plunger position the magnetic pull must exceed spring + load + friction with margin.
  The weakest pull is at the open end (0.27–0.43 N; the 1.5 mm point is not converged, 0.149 N on the fine mesh), so
  closing the 0–3 mm force gap comes before sizing the spring.
- **Return:** the preload must return the plunger against friction and gravity in the mounting orientation, well
  inside the pulse period; the return landing (0.49 m/s with the assumed spring) sets the open-stop impact.
- **Fatigue:** 10 080 strokes/week, 525 600/year at 1 stroke/min; 31.5 M/year at 1 stroke/s. Design for unlimited
  life (stress range under the wire's endurance limit), not a finite count.
- **Magnetics:** a carbon-steel spring in or near the gap is pulled and carries flux. Non-magnetic wire (phosphor
  bronze; 302/304 stainless, weakly magnetic once cold-worked) or a spring outside the magnetic circuit; the FEM
  checks the chosen placement.
- **Buckling and solid height** for a compression spring in the bore; diameter clearances to bore and plunger.
- **Temperature:** spring at the hot spot temperature for its material's relaxation limit (cited).

### 3.4 Make or source (every route is a row; keep all variants)

| Route | Notes |
|---|---|
| Bought commodity wire, coiled by us | music wire, stainless 302, phosphor bronze; coiled on a mandrel in a printed coiling jig, pitch set by a threaded guide (the same thread tooling as jig_generation); ends cut/closed; stress-relief bake at a cited temperature and time; mandrel size from springback |
| Bought finished spring | commodity part, as fasteners are; spec rows only, sizes from open maker data |
| Printed polymer spring | expected REFUSED: a sustained preload creeps (creep = failure rule). Kept as a rejected row with the reason |
| No spring: gravity return | vertical mount only; orientation becomes a design condition |
| Magnet return | needs a permanent magnet (rare-material rules); variant row, likely refused or commercial-only |

### 3.5 Where it lives

A reusable spring capability, not solenoid-only: module `mech_springs` (mech prefix naming), rows for spring kinds,
spring wire materials (G, E, tensile strength vs diameter, endurance, relaxation temperature, magnetic class), the
make routes and their jig, and analyses: design a spring for a force window; check a given spring. Users: the
solenoid return, the clock's pawl and click, and later the split nut's bought spring.

### 3.6 Data risk

The usual spring-wire standards (ASTM A228 / A313 / B159, EN 10270) are paid, so they cannot be the source
(source licence rule). Open sources must be found first: open maker datasheets, open textbooks, NIST or other
public-domain data. Any property without an open source stays unknown.

## 3b. Task-driven parameter search, material interchange and refinement (Dustin 2026-12-20)

> And in terms of materials refinement and interchanges and variation in design parameters. We will want to search a
> parameter space when optimizing a solenoid to a particular task.

### What exists (survey 2026-12-20)

- **Search machinery:** `experiment_optimization` design campaigns (design space, BayBE bridge/engine, param roles
  design / condition / numeric, D-mdc-1..3; BayBE feasible-only, simulation never makes "compatible"). Adapters plug
  in by NAME/VERSION/gates/screen/refine.
- **The solenoid adapter is narrow:** `campaign_solenoid` (`sol-1`, `exp:solenoid-latch-pilot`) searches 16
  categorical points: 2 geometries × 2 plunger recipes × 2 yoke recipes × 2 pulses. Wire 0.2 mm, winding process,
  12 V supply, spring, enamel class and envelope are fixed literals (`FIXED`), and the geometries are two named dicts
  over `solenoid_geometry.DESIGNS`.
- **Material per part role:** `motors/custom/material_recipe` (plunger, pole, yoke tube, plates, former, potting,
  winding insulation…): process state stated (as-drawn / annealed…), lamination law per flux direction, every
  property with a status, availability local-stock / local-make / commercial-order / unavailable, `qualify()` →
  qualified / screening / not-local.
- **Interchange:** `MaterialRelation` kinds refines-to, recycles-to, **substitutes-for** (role-scoped, with limits),
  by-product-of, downgrades-to; `MaterialRoute.steps_json` refinement chains; the localizability scorecard's route
  terms (shown, unscored).
- **Family gates:** `motor_families` cited former / potting limits per material; refuses, never derates.
- **No solenoid task row:** the campaign's "task" is its condition corners (external load, supply sag, ambient).

### What to build

1. **A solenoid task row** (reuse a spec class if one fits, e.g. MotorGoalSpec / the mech_axis_specs load-range
   specs; decide in step 1): required force over the stroke (or a load curve), stroke, stroke rate and pulse budget,
   life target, ambient range, supply, envelope, mounting orientation, family (temperature limit).
2. **The parameter space as rows, not literals:**
   - continuous: plunger radius, window depth, coil length, stroke, wire gauge (turns from the winding fit, never
     free), pulse on-time / period, supply voltage, spring rate and preload;
   - categorical, drawn from rows: plunger / pole / yoke recipes, former material, potting, insulation route (coated
     vs spool-embedded), bore liner stock, spring route and wire material, winding process;
   - each material choice is a recipe for a part role; its candidates come from the recipes plus `substitutes-for`
     relations in that role, so adding a material or a substitution row widens the search with no code change.
3. **Material refinement in the search:** the process state (e.g. annealed vs as-drawn low-carbon steel changes the
   B–H curve) is a choice; each material carries its refinement route and availability, so a result says how the
   material is made locally (or that it is not-local). Localizability shows next to performance.
4. **Search flow:** gates (family limits, envelope, winding fit, spring force window) → cheap screen (saturating
   tables) → BayBE over the feasible set → FEM refine of the finalists. Several objectives from the task (margin over
   the required force, energy per actuation, life, hot spot, mass / cost, localizability): report the trade-off front,
   keep every evaluated design as a row with its status (keep all variants).
5. **Two tasks through the same search** (reusable-geometry rule): the impulse-clock tick and one other (e.g. the
   latch), to show the generator and search are not tied to one design.

## 4. Order (proposed)

1. Consolidate the two solenoid lines into one row-based design path; seed fix (`_converge`). Define the solenoid task
   row and turn the adapter's fixed literals and named geometries into the parameter space of §3b.
2. Physics gaps: converge the 0–3 mm force; former material and insulation route as design choices (family gates);
   open source for plunger wear. Material choices from recipes + substitutes-for; refinement state as a choice.
3. Springs: `mech_springs` rows + design/check analyses; size the return spring against the converged force window;
   make-or-source rows; coiling jig. Spring rate / preload / material join the search space.
3b. Task search: run the clock-tick task and a second task through the full search; trade-off front as rows.
4. Impulse clock sic-1..3: ratchet, pawl, click, overrun lock and motion-work rows (with their springs), per-tick
   model and drive voltage, timekeeping proof.
5. Life at 1 stroke/min (sic-4) incl. spring fatigue and relaxation.
6. Make process: winding-assembly and clock-assembly trees as assembly rows, spring coiling and printed jigs as tool
   steps, FreeCAD/STEP, build sheet with acceptance tests, a live page.

## 5. Status

- 2026-12-20: plan written; not started. Awaiting Dustin's go-ahead.

## 6. Scope extended: SRMs, axial AND radial (Dustin 2026-12-20)

> Something I think we should be prioritizing is the solenoids as well as the Switched Repuctance Motors. But we
> should try and have both Axial and Radial SRMs. I believe we only have one currently. Are there any designs
> available for the other?

Survey (framework dev-holiday fdf7191b):
- **Axial SRM (current, mature):** `axf_srm` 6/4 double-stator, kind axial-flux-reluctance. Saturating planar FEM
  unrolled at the mean radius, flux maps, transient + waveform, timing replay, thermal network + time constants,
  operating envelope, families MPSRS / hot-100, campaigns `exp:srm-6-4-pilot` and `-hot100`.
- **Radial SRM (exists, older):** `reluctance-6s4p-m1`, ladder rung M1 (mag-5, Sept–Nov 2026), topology
  radial-reluctance 6 slots / 4 poles, cast geopolymer-ferrite stator and rotor (mu ~2, "honestly feeble"), 300 turns
  AWG 26, 3-phase SimpleFOC drive; product rows `m1-axis-drive` (wax printer axis, 98:1 reduction because the bare
  motor is ~65x short), composition, scene, views, sequencing. Evaluated only by `motor_designer` (first-harmonic
  co-energy calibrated by the lumped reluctance network; linear, no dynamics). NOT in the FEM / winding_process /
  material_recipe / families / thermal / campaign machinery the axial SRM now has.
- `reluctance-m2` is also radial (6/4) but it is a ferrite-PM rotor, not an SRM.

Proposed: bring the radial SRM onto the same footing as the axial one: a radial SRM model writing a MotorModelEntry
card (2-D FEM of the r–θ cross-section is the natural planar case for the existing nonlinear planar engine), the
same winding / recipe / family / thermal / envelope chain, and a radial campaign adapter; keep M1's cast-geopolymer
variant as a row next to laminated-steel variants. Then axial vs radial at the same task, rpm and envelope, and both
against NEMA (torque at the same rpm).

## 7. Naming and the foundational difference: reluctance vs permanent magnet (Dustin 2026-12-20)

> Right that should be a PMM or Permanent Magnet Motor, or is there another better term to distinguish between the
> two? I think ferrite/geopolymer and other permanent magnet motors may also be useful long term but most are more
> difficult to make materials despite being abundant. I think exploring them is also valuable but we should account
> for the foundational design difference

- The taxonomy already exists as `MotorKindDefinition` rows (motors/objects/motor_card/_shared.py), with axes: force
  principle (reluctance / permanent-magnet / lorentz / induction / magnetostrictive), flux direction (radial / axial),
  motion, output, commutation, rotor form. Kinds include switched-reluctance (radial), axial-flux-reluctance,
  pm-synchronous (radial), axial-flux-pm.
- **Bug found:** `TOPOLOGY_KIND` (a code literal) maps topology `radial-reluctance` → kind switched-reluctance, and
  `ferrite-pm-m2` (sintered hexaferrite magnet rotor) carries topology radial-reluctance, so its card is classed as
  an SRM. Fix: a motor_kind per design row (rows, not the literal), M2 → pm-synchronous.
- Proposed naming (standard terms): **SRM** = switched reluctance (doubly salient, no magnets), radial or axial;
  **PM motor / PMSM** (sinusoidal drive) or BLDC (trapezoidal); **AFPM** = axial-flux PM. Hybrids named as such:
  PM-assisted synchronous reluctance (PMa-SynRM: ferrite magnets in a reluctance rotor, the usual rare-earth-free
  use of ferrite), hybrid stepper. "PMM" is not a common term.
- "Ferrite" is ambiguous and must be split by role: SOFT ferrite / soft composite (flux carrier; M1's cast
  geopolymer-ferrite stator, mu ~2) vs HARD ferrite (Sr/Ba hexaferrite magnet; M2 rotor, AFPM ferrite variant).
- The foundational difference (force principle) decides: which parts exist (magnet slot + magnetiser vs soft iron
  only), which physics (magnet model + demagnetisation at temperature vs saturating soft iron under switched
  current), the drive (asymmetric half-bridge pulses vs 3-phase inverter / FOC), behaviour (PM: back-EMF braking,
  detent, unpowered holding; SRM: none), and the make route (sintered hard ferrite needs fine powder, a ~1200 C kiln
  and a magnetising fixture; bonded ferrite is weak: 11 % of NdFeB torque vs 35 % sintered in axf-4).
- Priority: SRMs (radial + axial) and the solenoid first; PM motors (ferrite PMSM, AFPM, PMa-SynRM) kept as a later
  family, compared at the same task, with the magnet's make route and localizability shown.

## 8. Categories by force principle + open bases downloaded first (Dustin 2026-12-21)

Dustin: "lets have PM vs SRM vs PMa-SynRM vs whatever the coil-only like Lavet and Solenoids would be called, and then
idk if other categories make sense too at that level and then axial vs radial as categories inside those. We should
include the different materials and parts and reference open source or expired patents for each of them to use as a
base and be downloaded first." Then: "after doing categorization we go back to optimizing the solenoid with a
parameter space as we discussed".

- "Coil-only" is not a principle: the **solenoid is reluctance** (iron plunger pulled to shorten the gap, the SRM in a
  straight line) and the **Lavet is permanent magnet** (two-pole magnet rotor). Top level = force principle.
- Built (framework branch `motor-families-taxonomy`, commit 3cf7793b, local, not pushed):
  - `MotorForcePrincipleDefinition` rows: reluctance (now), permanent-magnet (later), hybrid-pm-reluctance = PM-assisted
    reluctance (later), lorentz / induction / piezo / electrostatic / magnetostrictive (reference). Each row: magnet
    needed, parts, physics model, drive, unpowered behaviour, make route, priority + reason.
  - Kinds per principle split by flux path. Reluctance: plunger solenoid (axial), SRM (radial), axial SRM, SynRM, axial
    SynRM, VR stepper, linear SRM. PM: PMSM/BLDC, AFPM, Lavet, can-stack (claw-pole), transverse-flux, moving-magnet
    linear. Hybrid: PMa-SynRM, axial PMa-SynRM, hybrid stepper, flux-switching PM, polarised latching solenoid.
    Lorentz: brushed DC, disc brushed DC, voice coil, homopolar. Induction: radial, axial, linear.
  - Each design row names its `motor_kind` (converged); M2 = pm-synchronous; TOPOLOGY_KIND literal removed.
  - `MotorBaseSource` rows (210): basis open-licence / expired-patent / public-domain, licence read or patent dates,
    local_path, what it gives, materials. Downloads: `~/mech-app/incoming/motor-bases/{reluctance, permanent-magnet,
    hybrid-lorentz-induction, materials-parts}/` (~2.7 GB), each with SOURCES.md incl. rejections.
- Key bases for the now-priority work:
  - solenoid: autosolenoid (MIT, FEMM plunger model), US3743898 (steel-remanence latch), US4217567, US3890587;
  - springs: odop-spring (MIT spring maths + optimiser), NBS Circular 101 (music-wire strength), NBS RP531
    (temperature coefficient of moduli), coiler patents US2119002 / US3402584;
  - radial SRM: quick-machine (GPL-3 revival; licence of the original rests on its README), pyleecan (Apache-2.0),
    US3956678 (Byrne), US4253053, US5545938, outer rotor US3775626; axial SRM: MDPI double-rotor (CC BY), US5925965;
    drive: srm-controller-leaf (GPL-3, KiCad), US4684867.
- Notes: FEMM is Aladdin Free Public Licence (no commercial redistribution) → FEMM-based sources are geometry/method
  references only; Polari FEM stays the solver. Nine patent expiries unread (Google Patents 503) are flagged for the
  owed status re-check (D-msj-1). Gaps: open spring coiler, potting recipe, iron-filled resin, geopolymer-iron soft
  core paper, open magnetiser, can-stack / transverse-flux hardware, axial PMa-SynRM patent.
- Next (per Dustin): back to the solenoid parameter-space search (§3b), step 1.

## 9. Step 1 built (2026-12-21, commit 529dcc7d on branch motor-families-taxonomy, local)

- `SolenoidTaskDefinition` rows (motors/solenoid_task_data.py): `sol-task:latch-pilot` (sol-1 conditions) and
  `sol-task:clock-minute-tick` (6 mm, 1/min, 26 ms pulse knob, 525 600 strokes/yr target, 1 week hard bar; load
  1.9 mN hand estimate with based_on, upper corner 0.02 N knob until sic-2; return force not stated).
- Adapter `motors.custom.campaign_solenoid_task` (sol-2): design = continuous geometry / pulse / spring + a recipe per
  part (candidates = recipes whose stack holds the part's flux); task gates (pulse ceiling, return force, envelope
  r / length) + sol-1 gates; physics = sol-1 chain with task values. Reproduces the sol-1 control (winding, eddy
  taus, screen solve to 1e-9).
- `design_space.run_campaign` calls an adapter's `resolve_fixed(manager, fixed)`: the live task row is versioned
  into every result.
- Campaigns per task: `exp:sol-task-<task>-materials` (5 x 5 x 5 x 2 = 250 recipe combinations at the reference
  geometry) and `-geometry` (plunger r 2.5-4 mm x window 3.5-5.5 mm x pulse half-full ceiling, 2-level grid, then
  space fill + BayBE). Conditions from the task row (8 corners).
- Still owed in step 1-2: substitutes-for (MaterialRelation) feeding role candidates (recipes are still a code dict,
  not rows); coil length, wire gauge, spring rate / preload widen in steps 2-3; recipe → material link for
  localizability.
