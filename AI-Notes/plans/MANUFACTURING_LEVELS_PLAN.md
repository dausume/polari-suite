# Manufacturing levels and profile forming (arc mfl)

Started 2026-12-13.

## Dustin's ask (2026-12-13)

Explore different levels of motors based on what manufacturing tools people have and can get:
- **Something anyone can do:** doctor blading.
- **The lowest-tech option:** a rough doctor blade made by grinding.

Make **profile forming and replication** a major research direction. It reaches beyond motor spools to battery
layers, microfluidic channels and other repetitive precision structures.

His ChatGPT notes give the method family:
- thread chasing;
- profiled doctor-blade forming;
- profile rolling and embossing;
- mold replication (precision only in the master).

They also give a qualitative comparison table, a roadmap, and proposed groove-tool designations G1000 … G10 named by
insulated wire diameter. The notes themselves call those "research designations, not standards".

## 0. Verified history and terms

Checked 2026-12-13 at the primary sources.

**The 1869 "doctor": VERIFIED.**
- Source: Egbert P. Watson, *A Manual of the Hand Lathe*, Philadelphia, 1869. Project Gutenberg #48179, public
  domain in the US.
- Watson, ch. "Chasing and Screw Cutting", fig. 19:

  > "Another tool, used in chasing heavy threads, is a doctor. This consists in having a fac-simile of the thread to
  > be cut on the back of the chaser, and in applying a short set screw behind, so that, as the iron is cut away, the
  > chaser may be followed up behind."

- He adds that such tools "are all inferior to those made by lathes with traversing mandrels".

**"Screw-cutting machines since 1483": PARTLY right.**
- Source: Edwin A. Battison, "Screw-Thread Cutting by the Master-Screw Method since 1480", Smithsonian *Contributions
  from the Museum of History and Technology* Paper 37, 1966. Gutenberg #31756; a US federal work, public domain.
- The 1483 date is a **drawing**, not a surviving machine: a master-screw lathe in *Das mittelalterliche Hausbuch*
  (Wolfegg).
- Battison notes errors in the drawing: opposite-hand threads, and a cutter suited to wood.
- Accurate phrasing: "the earliest known depiction (1483) of a master-screw thread-cutting lathe".

**Terms:**
- **Doctor blade (coating):** "The blades that flatten and thin the cast surface are called doctor blades."
  ([Tape casting](https://en.wikipedia.org/wiki/Tape_casting), CC BY-SA 4.0.)
- **Thread rolling:** "processes for forming, rather than cutting, screw threads … Forming and rolling produce no
  swarf." ([Threading (manufacturing)](https://en.wikipedia.org/wiki/Threading_(manufacturing)), CC BY-SA 4.0.)
- **Chasers:** Watson 1869; F. D. Jones, *Turning and Boring*, 1914 (Gutenberg #34030, public domain).

**ChatGPT's comparison table** is qualitative. Its precision and rate columns are hypotheses until rows of measured
limits exist.

## 1. What exists (survey 2026-12-13; reuse, don't duplicate)

| Need | Existing piece | Use |
|---|---|---|
| Routes and process chains | composition `RoutingDefinition` / `RoutingOperation` (R-1); `capability_rung_ref` names a ManufacturingCapability (R-2) | One routing per level for each part |
| Tools and machines | mech `ManufacturingCapability` + `ManufacturingLimit` (one row per limit, R-7; basis cited / measured / derived / knob / undetermined) | Every forming tool is a capability with its limits |
| Availability | mech `ToolAccess` / `AccessProfile`, scenarios now → … → after-making-tools; worksites `WorksiteMachine` (machine_class `hand-tools` exists) | Which level a person or site reaches |
| Level row templates | plant_composites `PlantCompositeLevel` (L0–L6, gate, equipment, validated); pspp `LadderRung` (order, prerequisite, unlocks) | Shape of the level row |
| Grooved spools | materialsScience `solenoid_spool_fdm` (helical groove, pitch = wire pitch, depth 0.25 OD, FDM printability); composition `fill_models.groove_viability` (grooves beat scramble only while the wall < ~14 % of the wire diameter) | FDM is one level; the fill model judges every level |
| Groove-forming step | composition `op-layer-form` "mould a grooved shell", tagged only `T2` | Becomes one route per level |
| Hand / machine routes | jig_generation (thread-making family: 4 strategies, each hand + machine); seam-roll pass set (a hand-cranked roll former); D-plw-12 (every step has a hand+jig and a machine+jig route) | The pattern for chasers, rollers and scraper sleds |
| Master → replicate | casting `MoldDefinition`, `MasterFeedstockDefinition` (accessibility_tier), `MoldNestingChain`; waxprint `MoldLifecycleRecord` (casts per mold) | Master-once, replicate-many |
| Thread geometry | mech_screw `MechThreadForm` / `MechThreadSize` | The groove profile is its sibling |
| Ladders | motors M0–M3 (design rung), T0–T3 tolerance tiers (only in plans; scale_goals has T0–T4, which is inconsistent), wire rungs W0–W3 (`simple_first.py`: tooling gates, difficulty, what each rung buys); techtree has THERMAL and DRAWING strains, **no forming strain** | Levels sit beside these; they don't replace them |

**What does not exist:**
- **Rows and capabilities**
  - no manufacturing-level row;
  - no hand-forming capabilities (scraper or doctor blade, chaser, lap, hand winder, profile roller);
  - no techtree forming strain.
- **Geometry and routes**
  - no groove-profile row independent of FDM;
  - no alternative spool routes;
  - no tolerance-in / tolerance-out chain (ORL §2.3 is unbuilt).
- **Replication and fabrication**
  - no master-tool replication for spools;
  - no microfabrication capability.

## 2. Rulings (judgement, adopted 2026-12-13)

**Levels and tools**
- **D-mfl-1: a manufacturing level is a row** (`ManufacturingLevel`).
  - It is ordered. It names its required capabilities (ManufacturingCapability refs), its gate (what proves you are
    there), what it unlocks, and a validated flag.
  - It is a different axis from the tolerance tier: the level is the tools you have; the tier is the accuracy a part
    needs or reaches.
  - The level of a part is the lowest level whose capabilities cover every operation on one of its routes.
- **D-mfl-2: every forming method is a `ManufacturingCapability` with `ManufacturingLimit` rows.**
  - Limits include the smallest pitch, groove depth range, pitch error, layer thickness and rate.
  - Hand tools are included.
  - A limit's basis stays `undetermined` until measured. ChatGPT's precision column is not a basis.

**Grooves and routes**
- **D-mfl-3: the winding groove profile is its own row** (`WindingGrooveProfile`), a sibling of MechThreadForm.
  - Fields: wire OD, pitch, depth, profile shape (round, vee, flat), and helical or concentric.
  - The FDM spool generator and the new routes all read it.
  - G-designations (G1000 = 1.00 mm insulated wire …) are profile names, recorded as proposed, not standards.
- **D-mfl-4: a part's making routes are RoutingDefinitions, one per level.**
  - Their operations name capabilities.
  - Each step has a hand+jig and a machine+jig variant (D-plw-12), with jigs generated as in jig_generation.

**Masters and the lowest level**
- **D-mfl-5: master once, replicate many.**
  - A route may consume a master tool (blade, comb, roller or mold) made at a higher level.
  - The master's own route and wear life (parts per master) are rows.
  - A community without the master's level can still run the replication level when a master is shipped to it
    (procure kind, R-3).
- **D-mfl-6: the lowest level (L0) is a hand-ground profiled scraper (doctor blade) drawn over a workable layer.**
  - The surface is a flat plate or a turning mandrel.
  - Tools: a file or grinding stone, a flat reference (glass), a straightedge, and the layer material (clay,
    geopolymer paste, wax, warmed thermoplastic sheet).
  - The blade is ground against a printed or drawn profile template, which a generator makes.

**Judging and housing**
- **D-mfl-7: grooved and grooveless are judged by the existing fill model.**
  - Thin doctor-bladed sheets, one per layer, aim at FDM's wall penalty: groove_viability needs a wall below about
    14 % of the wire diameter.
  - The model says when a groove pays and when scramble winding on a plain former wins.
- **D-mfl-8: a new module, `profile_forming`, holds the work.**
  - It holds the level rows, groove profiles, forming tools (blade, sled, master; trimmed by D-mfl-9), the
    forming-process models and the spool routes.
  - Its capabilities and limits stay in mech's tables, and its routes in composition's.
  - It is general, not motor-only, so battery layers and microfluidic channels can join later.

## 3. Scope (Dustin 2026-12-13): the critical methods only

Dustin: "I do not know if I want ALL of those manufacturing methods, just the critical ones that happen to already
overlap with tools we were making already."

**D-mfl-9:** the arc keeps only three levels. Each reuses tooling we already generate.

| Level | Method | Reuses |
|---|---|---|
| L0 hand | Hand-ground doctor blade or profile scraper drawn over a workable layer (flat plate or hand-turned mandrel); hand winding | jig_generation's grinding templates (the centre gauge / pitch comb used to grind a single-point tool): the blade profile is one more template from the same generator; flat glass and the T1 lapping method |
| L1 printed | FDM grooved spools; printed guides and sleds for the L0 blade | `solenoid_spool_fdm` (exists); the jig generators (hand + machine routes, D-plw-12) |
| L2 replicate | Cast grooved formers from a master (wax → geopolymer → fired clay) | casting `MoldDefinition` / `MoldNestingChain`, waxprint `MoldLifecycleRecord`; the master is made at L1 (FDM) or with the existing lathe threading tooling |

**Out of scope** (recorded so they are not re-proposed):
- **Levels:** resin printing, CNC and microfabrication.
- **Methods:** embossing, thread-rolling dies and standalone chasers or mechanically guided chasing machines (history kept
  in §0 for reference only).
- **Groove sizes:** G-designations below the printable and hand-formable range (G100 and finer).
- **Rolling:** profile rolling stays a note. The hand-cranked seam-roll former exists, so a groove pass set could be
  added later if a need appears, but it is not in scope.

**D-mfl-1 to D-mfl-8 shrink to fit:**
- `ManufacturingLevel` rows: L0, L1 and L2 only.
- `FormingTool` rows: blade, sled and master only.
- Grooves: the G-designations kept are G1000, G750, G500 and G250.

## 4. Slices (revised)

- **mfl-1: rows and the level resolver**
  - L0–L2 rows; WindingGrooveProfile G1000 … G250; the blade, sled and master as FormingTool rows.
  - Hand capabilities as ManufacturingCapability rows with limits `undetermined`.
- **mfl-2: the L0 doctor-blade model and generators**
  - Blade profile → groove geometry, with material recovery and drying or firing shrinkage.
  - Layer thickness from the blade gap.
  - The blade-grinding template from the jig_generation template generator, and the printed sled.
- **mfl-3: spool routes L0 / L1 / L2**
  - For the axf coil former and the solenoid spools.
  - Fill judged by `fill_models` (D-mfl-7), feeding turns into the axf card.
- **mfl-4: the master → cast replication link**
  - A grooved former as a casting part; master wear life from MoldLifecycleRecord.

**Physical tests** (hand-level only):
- pitch over 10 grooves with calipers or a flatbed scan;
- depth with a depth gauge or a cut section;
- layer thickness with a micrometer.

## 5. Layer materials (Dustin 2026-12-13)

**D-mfl-10:**
- **Wax is only a mold material** (L2 masters and molds). It is never a doctor-bladed layer or a spool.
- **Warmed PLA is the first L0 material, used to refine FDM below its own resolution.**
  - Print the spool or sheet near-net at L1, with the groove slightly undersize or oversize.
  - Warm the surface above PLA's glass transition, about 60 °C (heat gun or warm-water bath).
  - Draw the hand-ground profiled blade along it on the printed sled or guide. This sizes the groove pitch and depth
    and wipes out the layer stair-steps.
  - Cold, the same blade scrapes, which removes material. Warm, it forms material instead.
  - So L0 is a refining step on an L1 part, not a separate route. The route is print → warm → blade.
- Geopolymer paste stays a later candidate, for formers that must run hot.

**What to model (mfl-2):**
- the blade gap → groove geometry, with PLA spring-back after warm forming;
- how far below FDM the pitch error and wall thickness can go. Thinner walls are what make grooves pay in the fill
  model (wall under about 14 % of the wire diameter);
- the forming temperature window.

**Constraint:** warm-formed PLA still carries the PLA rules, a 40 °C loaded maximum and creep counted as failure. Any
residual stress left by forming has to be checked against the winding tension before the spool counts as usable.

## 6. Scope revised again (Dustin 2026-12-13): D-mfl-11

Dustin: "stick to adding doctor-blading on top of FDM and UV resin printing for now. Exploring feasibility of casting
geopolymer or sol-gel using wax 3D printed and doctor-bladed spools as well, i am unsure how we would do such a fine
detail mold."

**D-mfl-11 replaces the D-mfl-9 level table.** It has two parts, a build part and an exploration part.

### Build: doctor-blade finishing on printed parts

The same profiled blade on a printed sled is used in both routes.

| Route | Base | Doctor-blade step |
|---|---|---|
| FDM + blade | FDM spool printed near-net (solenoid_spool_fdm) | Warm the PLA above about 60 °C and form the groove pitch, depth and wall (D-mfl-10) |
| Resin + blade | UV resin (LCD/SLA) spool printed near-net (the resin capability already exists in shopprofiles) | Before final post-cure, while the part is still partly cured: scrape or form the groove; then post-cure |

**What stays dropped:** hand-only levels with no printer, CNC, microfabrication, rolling and chasers.

### Explore (feasibility only): cast geopolymer or sol-gel spools from wax patterns

**The pattern.** A wax spool is printed (the waxprint module) and its groove is refined with the doctor blade. Wax
blades well, and that is consistent with D-mfl-10: here the wax is a mold material.

**Candidate mold routes** (all to be checked; none built):
1. **Lost-wax negative.** Print and blade a wax *sleeve* carrying the inverse groove. Cast geopolymer inside it and
   cure at room temperature. Then melt the wax out at about 60–90 °C, so there is no demolding of the helical undercut.
   - Single use, one wax sleeve per spool.
   - The geopolymer must reach handling strength before the melt-out heat.
2. **Positive master → reusable negative.** A wax or resin positive spool is cast into a flexible or geopolymer
   negative. The spool is then unscrewed from the negative or peeled out.
   - Reusable, so it fits master-once (D-mfl-5).
   - The open question is a flexible mold material that meets the source rules.
3. **Resin-printed negative.** Fine resin detail, demolded by unscrewing or burned out (castable resin).
4. **Sol-gel as a coating, not a casting.** Dip-coat or doctor-blade a thin sol-gel insulating layer onto a printed
   spool.
   - Sol-gel replicates very fine detail.
   - But it shrinks heavily and cracks in thick sections, so thin layers suit it better than solid casts. This is
     literature knowledge still to be sourced.

**Questions that decide feasibility** (all unknown until sourced or measured):
- **Filling:** geopolymer slurry particle size against groove size, and wetting, vibration or vacuum filling of grooves
  around 0.25–1 mm.
- **Wax under cure:** geopolymer cure temperature against wax softening, and whether a room-temperature cure is
  possible.
- **Shrinkage:**
  - geopolymer and sol-gel shrinkage on drying and firing;
  - whether pitch is held over the spool length;
  - cracking at thin groove walls.
- **Wax pattern detail:** the finest wax-print detail, and how far the blade improves it.
- **Mold life:** how many casts a reusable negative survives (casting / waxprint MoldLifecycleRecord).

**First experiment:** a coupon, not a spool. A short grooved strip in four groove sizes (G1000, G750, G500, G250),
printed in wax and bladed. Cast it with route 1, then measure pitch, depth and wall with calipers or a flatbed scan.
That says which groove sizes a cast route can hold before any spool is designed.

## 7. Levels as ruled (Dustin 2026-12-13): D-mfl-12

D-mfl-12 replaces D-mfl-11's table.

Dustin: "We have FDM and UV resin only layers, and then doctor blading of FDM and UV resin if feasible (for UV resin it
may not make sense, they have roughly similar resolution). And then taking doctor bladed wax composites and using them
for sol-gel or epoxy with a vacuum pump and pressure insertion in a way that hopefully does not break it and has fine
resolution."

| Level | Route | Status |
|---|---|---|
| P1 printed | FDM spool, as printed | Exists (solenoid_spool_fdm) |
| P1 printed | UV resin spool, as printed | Capability exists; spool route to add |
| P2 bladed | FDM + warm doctor blade (D-mfl-10) | Build |
| P2 bladed | UV resin + blade | **Only if a test shows a gain.** A hand blade is probably no finer than resin's own resolution, so this is expected to add nothing |
| P3 cast | Doctor-bladed **wax-composite** pattern or mold → sol-gel or epoxy cast, vacuum-degassed and pressure-infiltrated | Explore (feasibility) |

### P3: points the exploration must settle

**The wax composite.**
- Wax with a filler, which makes it stiffer, lowers shrinkage and lets it blade cleanly.
- Fillers and fractions come from sources still to be found.
- Wax is a mold material only (D-mfl-10).

**Vacuum, then pressure.**
1. Degas the resin or sol under vacuum.
2. Pour over the mold under vacuum.
3. Release to air or put it in a pressure pot, so the liquid is pushed into the fine grooves.

**Does pressure break the mold?**
- If the mold is fully wetted and surrounded, the pressure acts on all sides equally and loads the wax lightly.
- Risk comes from:
  - trapped air pockets, which give a pressure difference across a thin groove wall;
  - a mold that is not supported on every side.
- So degas first, and support the mold all round, for example in a filled or rigid holder.

**Heat.**
- Epoxy cure is exothermic and wax softens at about 50–60 °C.
- Use a slow, low-exotherm epoxy, thin sections, or a cooled bath. Check the peak temperature against the wax
  softening point.

**Solvents.**
- Sol-gel sols are usually alcohol-based. Paraffin-type waxes swell in hydrocarbon solvents.
- The sol chemistry has to be checked against the wax.
- Sol-gel shrinkage and cracking still limit it to thin layers or coatings.

**Release.**
- Melt the wax out (lost wax) or peel it.
- Epoxy has a glass-transition limit, so a melt-out must stay below it. That limit also fits the "keep it cool" motor
  rule.

**Dependency: a vacuum pump.** The project has no openly licensed vacuum pump yet; see the vacuum-pump note. Pressure
infiltration alone, with no vacuum, is a fallback to test.

**First experiment** (replaces the D-mfl-11 coupon):
- a doctor-bladed wax-composite strip with four groove sizes, G1000–G250;
- cast in epoxy two ways: vacuum + pressure, and pressure only;
- measured for pitch, depth and wall, any mold damage, and the wax peak temperature during cure.

## 8. Open

- Battery layers and microfluidic channels are out of this arc.
