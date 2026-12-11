# Solenoid winding assembly: deformable wire, clamshell layers, assembly animation (arc swa)

Status: PLANNED 2026-12-07, build started the same day. Parent arcs: mpe-18 (everything as rows, detail rendering)
and the assembly framework (asi / dma: assembly_steps, assembly_proof, animation; ASSEMBLY_STEP_PROOF_R1).

## 0. Dustin, 2026-12-07 (verbatim)

> Do we have an assembly animation of the winding process? We may need to use the assembly framework to define how the
> solenoid gets put together part by part to proof it works out and that it is a realistic model. one sim space should
> be an assembly animation, it should be structured the same way we did the other assembly animations. We should have
> defined sub-assemblies and trees. And we need to keep in mind that the copper wire can and is meant to change it's
> shape and bend throughout that assembly process. There are going to be holes that the copper wire is being put
> through in each concentric spool layer and we will need have have the wire wound at two ends and then it starts
> being snapped in and then wound until the two sides of the wire are put through the concentric spool holes and then
> after those are pulled taught, then we snap together those (or if we chose to apply epoxy or sol-gel between layers
> we apply it in liquid form and then snap it closed before it solidifies to make the whole assembly more rigid) and
> then after that concentric layer is done as a sub-assembly, we wind the next layer and repeat until we have a "Fully
> Wound Spool Assembly"

**Answer to the question:** no. The solenoid has a static assembly only: `mech/custom/solenoid_assembly.py` (parts,
fixed joints, plunger slider). The step framework is RIGID-BODY ONLY; `assembly_proof` names "flexible multi-body"
as a gap. Earlier assembly animations were Blender MP4 videos, never a Polari sim space. The concentric shells have
no lead holes and no snaps.

## 1. Rulings (Dustin 2026-12-07, AskUserQuestion)

| id | question | ruling |
|---|---|---|
| D-swa-1 | shell closure | **Two half-shells, radial snap.** A printed clamshell closes radially around the wound layer; nothing slides over fresh winding or wet epoxy |
| D-swa-2 | lead routing | **Each layer's two ends exit.** Every layer is its own wire; both ends leave through holes in every shell outside it, to terminals, joined in series there. Outer shell i carries 2 holes per inner layer |
| D-swa-3 | anchor / start | **Wound from both ends.** Centre start: the wire's MIDDLE is anchored at mid-spool, and the two halves wind outward toward the two flanges, each ending at its lead hole |

D-swa-3 has a physical consequence that the proof must show. Both halves must circulate current the same way, so the
rotation sense of the spool relative to the feed differs between the two halves (or the second half is fed from the
other side). This is checked from the generated path, not assumed.

## 2. What gets built (slices)

| slice | what | owner |
|---|---|---|
| swa-1 | **Geometry.** Clamshell shells: two halves per shell, axial seam planes, snap features (cantilever hook + window, sized by a cited strain limit), lead holes (2 per inner layer + 2 own, angular stations, chamfered), an optional epoxy gap. Centre-start winding path per layer: two half-windings, crossover path, one OD spacing, meeting at the middle anchor. Lead paths: from each half's end, radially out through the holes of every outer shell, to a terminal. | Claude |
| swa-2 | **Deformable wire as rows** (new): `MechFlexiblePart` (wire spec: d, OD, length, min bend radius, cited) and `MechFlexibleState` (the centreline polyline at a step/frame, length paid out, tension state). Checks per state: length conserved (on-spool + paid out = total, 1e-9), bend radius >= min everywhere, wire clears each hole (OD + clearance < hole), no self-overlap (one OD), never through a solid. | Claude |
| swa-3 | **Step tree** in the existing rows (composition RoutingDefinition per sub-assembly, RoutingOperation + MechAssemblyOperation per step), same structure as the shelf. Tree: Fully Wound Spool Assembly <- Layer N sub-assembly <- ... <- Layer 1 sub-assembly <- spool core. Per layer: anchor the wire middle -> wind half A -> wind half B -> thread both ends through the next shell's holes -> pull taut -> [apply liquid epoxy / sol-gel] -> close the clamshell (radial snap) within pot life -> [cure]. Each step: kind, tools (winding jig / mandrel, feed guide), hands-needed / needs-a-fixture (executor rule, mech-wrapup-goals). | Claude |
| swa-4 | **Sim-space animation.** Frame rows (`SolenoidAssemblyFrameState`: rigid part poses + wire polyline + step/caption), a SimSpace `solenoid-winding-assembly-3d` bound to them, a panel on the per-run page beside the overall 3-D/2-D and the parts panel. Replay of the proven steps (the REPLAY rule). | Claude (rows) |
| swa-5 | **Renderer.** `display:wire-tube` (a tube of OD along `userData.wirePolyline_m`, changing per frame), snap/hole detail in GLBs, captions. | Codex |
| swa-6 | **Proof and honesty.** Per-step checks into checks_json; gaps named (wire springback and tension are kinematic, not FEM; snap force from closed-form cantilever, not FEM; epoxy flow not modelled). | Claude |

## 3. Values to derive or cite (none invented)

- magnet wire minimum bend radius / mandrel flexibility (IEC 60317 mandrel winding test: cite the grade's mandrel)
- printed-snap permissible strain for the shell material (cite a snap-fit design source; else ASSUMED and labelled)
- epoxy pot life / working time (832C TDS row); sol-gel: no material row yet (gap)
- hole clearance over wire OD (cite a print tolerance from the printer rules, solenoid_spool_fdm)

## 4. Order

swa-1 geometry -> swa-2 wire rows + checks -> swa-3 steps -> swa-4 frames + sim space -> handoff swa-5 -> live page.
Selftests per slice; live verification on a configured page (verify-in-live-polari).

## 5. Build log (2026-12-07, uncommitted)

**swa-1 geometry:** `materialsScience/solenoid_clamshell.py`

- **build():** on top of `solenoid_multispool.compose`. Centre-start halves meet at ONE anchor point (wire middle),
  each easing onto its first turn over the crossover fraction. Each layer's lead station is the same angle in every
  shell (spacing taken at the tightest bore). The lead holes are radial, in half A's flanges. Own-flange rim slots
  have a lead-in on the approach side (FILLET_OD × OD). Snap arms are cantilevers in the wall.
- **build_fixed():** applies derived fixes until the checks pass.
  - Flange = hole + 2 printer walls; the bobbin is lengthened so the window and the turns are kept.
  - Window deepened (turns pinned) wherever a lead cannot ride over its pack, or cannot turn radially into the next
    hole with R ≥ min bend: R_fit = (g + c) + √(2gc), with g = bore − OD/2 − ride and c = hole clearance.
  - Every change is recorded in `adjustments`; `physicsRerunNeeded`.

**swa-2..4:** `materialsScience/solenoid_winding_assembly.py`

- **Tree:** fully-wound-spool ← layer-N ← … ← layer-1, in Dustin's order:
  1. cut to length;
  2. anchor the middle;
  3. wind A;
  4. wind B;
  5. leads out;
  6. thread half A of the next shell (approach, seat);
  7. pull taut;
  8. [liquid];
  9. snap half B closed;
  10. [cure].

  The root joins the leads in series.
- **Wire:** one cut length per layer, conserved in every frame (wound prefix + spans/leads + bobbins). It is cut so
  the longest pose (a half shell held out while threading) still leaves a free tail.
- **Bend radius:** per vertex (l1+l2)/2/φ, with a kink rule (a single vertex over 30° = radius 0). Corners are formed
  round; the axial-to-radial corner is sized from the hole clearance.
- **Solids:** checked against the core, the half shells at their poses, and the other layers' packs. Allowed:
  this layer's holes, its own slots, and its own groove.
- **Rows:** RoutingDefinition / RoutingOperation / MechAssemblyOperation (op kinds shape / join / condition-change),
  SimulationRun `solenoid-winding--<name>`, and SolenoidAssemblyFrame grouped change-only rows (2.6 MB, 149 rows for
  3 spools). Scenes 3-D/2-D and a page.
- **Compiler:** `display.whenField` added to simSpace compilers common (additive).
- **Seeds:** via `solenoid_study_seed_pairs`; the class is registered in polariServer.

**Selftest:** `selftest_solenoid_winding_assembly.py` 33/33. It includes negative cases: no holes, a narrow slot, a
short wire, the same sense on both halves, a kink.

**First result (3-spool viability point, 0.25 / 0.4 / 0.5 mm wire, epoxy 832C liquid):** 26 steps, 50 frames, all pass.

- **Gaps:** the 832C working time is not held (a named GAP), and there is no sol-gel row.
- **Design changes forced by assembly** (physics must be re-run):
  - flanges 0.9 → 2.69 mm, with the bobbin 18 → 21.58 mm so the window is kept;
  - spool 2 window 3.0 → 3.31 mm, so the leads ride over the pack;
  - plus room for the 0.4 mm wire to turn into shell 3 at R ≥ d.
- **Assumptions:** min bend radius 1 × d is ASSUMED (the IEC 60317-0-1 mandrel value is not read). The snap uses PLA
  printed-XY E 2.3 GPa and an allowable of 39 MPa / E = 0.017 (strain 0.0096).

**swa-5** requested from Codex: `REQUEST-claude-20261207-winding-assembly-renderer.md` (display:assembly-sectors,
display:wire-tube).

## 6. Dustin 2026-12-07, second message (verbatim) and the restructure

> reference the way our existing shelf assemblies are structured as trees, wire behavior physics will be new as we did
> not have that before / the two halves of the spool are snapped into each other after the wire was wound through the
> holes in it, is what I menat / I think you got it from the questions and answers though / we can do jigs that
> temporarily clamps them into place a bit away from each other if needed while we thread the wire into the next
> concentric layer before we then move them together and the next layer holds it in place / since you need something
> to hold the wire in place where it needs to be turned before getting threaded

**Tree in the shelf's form** (mech.custom.assembly_steps):
- Units are `{id, kind, parent, bodies, base, children, hash, instances, proof_owner}`.
- Routing names come from `assembly_steps.routing_name`: `asm-steps:solenoid-spool:<name>/<unit>@<hash>`.
- Unit kinds: `main` (fully-wound-spool), `layer`, and `preload`. The preload unit is `layer-k/shell-(k+1)-in-jig`:
  the two halves loaded into their clamp jig on the bench, then placed into the layer with `place-unit`. This is how
  the shelf loads a member's T-nuts before placing it.
- Step kinds follow the shelf: `base`, `base-unit`, `place`, `place-unit`, `jig-fit`, `jig-remove`. The new wire
  steps are cut-wire, anchor, wind-a/b, park-leads, leads-out, thread, pull-taut, apply-liquid, close-snap, cure and
  terminate.

**Jigs** (printed tools, never parts; nut-jig rule):
- **Winding mandrel:** its shoulder carries the tube only, so the flange slots stay free.
- **Clamp jig per outer shell:** two cradles on a rail.
  - Stops: bench (2 × open), open (1 × bore radius) and closed.
  - Cradle A has a relief window over the lead-hole mouths.
  - The jig holds both halves apart while the leads are threaded, then drives them together so the halves snap into
    each other. It stays on through the cure and comes off after.
- **Lead-turn holders:** a tooth in each own-flange slot whose quarter-round nose sets the axial-to-radial turn of the
  lead. Nose = corner radius − OD/2, so the bend is ≥ min.
  - They are fitted before the leads are formed, and withdrawn axially through the slot ends before closing.
  - The tooth must be printable (≥ printer minimum wall), so the slots are widened to wall_min + 2 × clearance.

**Leads parked:** until a shell is threaded, every lead stands axially (A up, B down) just outside the last shell it
passes, so the held-open halves can come in. They are bent back round into the holes at threading. A radial lead
would pierce half A: the solid check caught this.

**Physics that is new** (Dustin: "wire behavior physics will be new"): the wire is a deformable 1-D body, so far
KINEMATIC only:
- length conservation;
- bend radius (with a kink rule);
- passage through holes and slots;
- solid clearance;
- slack/taut states.

Not yet modelled: tension, springback (elastic-plastic bending of copper), friction in holes, and lead stress at the
holder nose. These are next for "wire behaviour physics".

**Result:** 46 steps, 66 frames, all pass; selftest 37/37.

## 7. Live (2026-12-07)

- Backend restarted; `run-msci-solenoid-winding-assembly` ran via /executeSolutionStepped. Result for viab-3spool:
  ok, 45 steps, 64 frames, every step passes; the only gap is the 832C working time.
- Page `/multi-scale-sim/solenoid-winding-assembly--solenoid-winding--viab-3spool`, captured headless:
  - The 2-D section plays the build: core at t = 0; half A turns appearing (t 4.6); half B (t 9.6); shell 2 closed
    and layer 2 being wound on it (t 30.6); at the end, three layers of wire circles, closed shells and cured epoxy.
    Captures are in `~/collab/solenoid-winding-assembly/`.
  - The 3-D panel is empty until Codex's display:assembly-sectors and display:wire-tube land (swa-5).

## 8. Wire behaviour physics, first cut (2026-12-07, Dustin: "keep working on those")

New `materialsScience/wire_mechanics.py` holds pure functions with every value sourced:

| Quantity | Value | Source |
|---|---|---|
| Max winding tension per size | 366 / 854 / 1287 cN for 0.25 / 0.40 / 0.50 mm | Elektrisola datasheet column; off-table sizes REFUSED |
| Mandrel test | 1 × d, so centreline bend radius ≥ d (replaces the ASSUMED 1 × d) | SynFlex SHWire 2019-02, Grade 1 0.355/0.500 mm |
| Enamel friction | μ ≤ 0.140 | same SynFlex brochure |
| Copper modulus E | 125.9 GPa at 295 K; MatWeb 110 GPa as the low bound | NIST Monograph 177 eq. 6-1 |
| Copper yield | 18.6 + 112/√g MPa → 29.8–68.7 MPa | NIST eq. 2-1; grain size 5–100 µm is ASSUMED |

The model:
- **Bending:** elastic-perfectly-plastic round section, giving springback M(κ)/EI. Lead corners are overbent on the
  holder nose and relax to the target radius.
- **Pulling a lead taut:** the capstan relation over the lead's formed corners.
- **Winding pressure:** a thin-ring sum with no relaxation (an UPPER bound) on the tube and on every half shell.
- **Tube once the mandrel is withdrawn:** ring buckling, 3EI/r³.

Results for viab-3spool (all pass; selftest 49/49):
- **Winding tension is limited by the printed tube:** 7.8 % of the maker's maximum, i.e. 29 / 67 / 100 cN. At that
  point the tube is at the PLA allowable (39 MPa) and at its buckling pressure (8.56 vs 8.62 MPa).
  - The upper bound is pessimistic; real bobbins relax.
  - A thicker tube, or a winding-stress model, would allow more tension.
- **The wire stays elastic** (about 5 MPa), so the kinematic cut length holds; the stretch is 0.5–1.5 mm over the cut.
- **Springback if the ends were let go:** the outer turns would spring out 0.63 / 0.93 / 1.36 mm, against gaps of
  0.24 / 0.58 mm under the next shell. The ends must stay held throughout, and the step order does that: bobbin
  tension, then slot and holder, then the threaded hole.
- **Pulling a lead taut:** 119–183 cN, below each maximum. Holder-nose contact pressure is 3.6–10.8 MPa against
  39 MPa.

Not yet modelled:
- the replay shapes are not deflected by the physics (the checks are per layer);
- winding-stress relaxation (Hakiel-type);
- creep of PLA under the residual winding pressure;
- tension loss through the epoxy cure.

## 9. Physics re-run: as designed vs as assembled (2026-12-07)

This uses the same chain as solenoid_viability.evaluate: multispool compose, layered thermal network, and three
focused nonlinear FEM solves at the hot current. Script: scratch `swa/rerun.py`. Result:
`~/collab/solenoid-winding-assembly/physics-rerun-designed-vs-assembled.json`.

| | as designed | as assembled |
|---|---|---|
| R20 | 14.32 Ω | 14.37 Ω (+0.3 %) |
| I hot | 0.630 A | 0.630 A |
| Hot spot | 121.0 °C | 120.4 °C |
| Force at x = 0 / 3 / 6 mm | 0.256 / 0.793 / 16.08 N | 0.223 / 0.718 / 14.84 N (−8…−13 %) |
| Size (diameter × length) | 35.5 × 43.5 mm | 36.8 × 47.1 mm |

Turns are unchanged (820 / 226 / 130).

**Reading:**
- The assembly changes cost about 10 % of the force, because the longer bobbin spreads the same turns. The force
  still clears the 0.2 N requirement at x = 0 (0.223 N, a thin margin).
- **Thermal: this 3-spool test design fails hot whether or not it is assembled.** The hot spot is about 120 °C
  against the PLA heat-deflection temperature (HDT) of 54 °C, at 12 V and 20 % duty. It is a winding-assembly
  demonstrator, not a viable actuator; same finding as the demo actuator.
- The FEM numbers come from the viability tier's focused mesh and were NOT mesh/box converged. Only the relative
  comparison is meaningful (same mesh settings for both).

## 10. Physics round 2 (2026-12-07, "keep working on those")

- **Epoxy working time is now cited:** 832C TDS Ver. 4.2, "Working Time 3 h 15 min" (100 g basis), added as a
  `workingTime` row in material_printing (additive).
  - The close-snap check is now a real pass: applying the liquid, withdrawing the holders and snapping take 14 min
    (ASSUMED manual step times, `HANDLING_S`), against 195 min.
  - A thin film has less exotherm than the 100 g sample, so its working time is longer; the cited figure is the
    conservative side.
- **Winding relaxation model:** `wire_mechanics.wind_stack`.
  - Each radial row of turns is a copper ring with hoop stiffness E·(A/OD)/r. The tube and the shells are PLA rings
    with stiffness E·t/r. The pack is taken as radially rigid, because no pack radial modulus is cited.
  - Each new row is shared out by stiffness. A ring that would go into compression goes slack instead.
  - The copper rows are about 9× stiffer than the tube, so they take most of the load. Results at the operating
    tension: tube 13.4 MPa, shell 2 2.7 MPa, shell 3 0.8 MPa; buckling 2.9 vs 8.6 MPa.
  - The inner turn rows end up slack (all of layers 1 and 2, 2 of 5 in layer 3). The gap-fill epoxy pots them in
    place; without a gap fill this is reported as a GAP.
  - The strict no-relaxation sum (7.8 %) is still reported as a bound.
- **Tension is now set per layer by its lowest limit:** printed members under the relaxation model, the copper's
  low-end yield (keeps the cut length elastic), and the holder-nose pressure from the hand pull. The KNOB cap is 50 %.
  - Result: L1 146 cN, L2 374 cN, L3 585 cN (40 / 44 / 46 % of the maker maximum), all limited by wire yield.
  - Pulling the leads taut uses the same hand pull; 35 / 211 / 320 cN of it reaches the coil after the friction over
    the corners and the run round the pack.
- **PLA creep:** Dogan, SV-JME 68 (2022) 451–460, CC BY 4.0, Fig. 4. Values are read off the graph (±10 µm) over an
  ASSUMED 25 mm gauge length, and the stress is bracketed up to the next tested level.
  - Tube at 13.4 MPa, bracketed to 20 MPa at 25 °C: 1.12 % in 3 h, so the bore closes 0.036 mm against 0.2 mm of
    plunger clearance. Pass.
  - Service life beyond 3 h and operation above 25 °C: GAP. At 60 °C printed PLA ruptured within the 3 h test even
    at 10 MPa. Combined with the ~120 °C hot spot, this design needs a different spool material or a cooler duty.
- **Replay shapes:** the physics would move them at most 0.005 mm (corner springback) and about 0.004 mm (stretch,
  ε·r). Both are far under the 0.225 mm hole clearance, so the kinematic shapes stand. The slack-lead bow is
  illustrative.
- **Selftest 53/53.** Neighbouring selftests pass: spool_fdm 21/21, bundle 31/31, study rows 15/15, multispool 13/13.

**What would make viab-3spool pass thermally.** This is a sweep of the as-assembled design with the same layered
network (scratch `swa/duty.py`); ambient 20 °C, hot spot in the copper (the spool face is cooler, so this is
conservative).

| Duty | 20 % | 15 % | 10 % | 8 % | 6 % | 5 % | 4 % | 3 % | 2 % |
|---|---|---|---|---|---|---|---|---|---|
| Hot spot | 120.4 °C | 99.8 °C | 77.1 °C | 67.2 °C | 56.7 °C | 51.2 °C | 45.6 °C | 39.7 °C | 33.5 °C |

- PLA HDT 54 °C: duty ≤ 5 %.
- PLA creep under the winding pressure (kept below 40 °C): duty ≤ 3 %.
- ABS HDT 98 °C: duty ≈ 14 %. ASA (86 °C): about 12 %.

PETG has no heat-deflection row held. Choosing between these is Dustin's call (duty spec vs spool material).

**Live (2026-12-07, backend10):** run-msci-solenoid-winding-assembly passes (64 frames). The MechAssemblyOperation
rows carry the mechanics, and the final "Fully Wound Spool Assembly" step carries the assembly-level checks: tension
choice, tube creep (the 3 h pass, plus the service-life GAP), slack rows, and the replay deflection bound.

A boot fix was needed: `workingTime` had to be added to `materialsScience/material_vocabulary.py`. Without it, core
material seeding crashed partway through boot while the server still reported "listening". Material selftests pass
(model 13/13, detail 20/20, scale-L0 14/14).

## 11. Dustin 2026-12-07: long-term limits are hard; constrain to 3 % duty; is any measurable N·m possible?

> creep data means it will start failing at that threshold? We cannot push over a likit where it is going to start
> failing long term. If we have 3% duty cycle and it works to some extent at least then that is fine, we just
> constrain to that and see what it can do if anything. And/or we see if it is even viable to make any kind of motor
> for any N*m measurable torque regardless of how small.

- **The creep data is not a failure threshold.** It is 3 h of strain, with rupture only at 60 °C.
  - The tube's load is displacement-driven: copper rows 15.3× stiffer than the tube squeeze it. Creep therefore
    unloads it after 0.023 mm (0.71 %) and stops. The bore closes at most that, against 0.2 mm of clearance.
  - This holds only while the PLA does not soften, so the HARD long-term limit is temperature:
    `wire_mechanics.PLA_LOADED_MAX_C = 40 C`, the hottest tested point without rupture or tertiary creep.
  - The limit is now a thermal limit in `solenoid_viability._limits` for every PLA / PLA+ spool (additive), and the
    winding-assembly check states it.
- **As assembled, at 3 % duty** (12 V, 30 ms on per 1 s):
  - hot spot 39.7 °C ≤ 40; every limit passes;
  - current 0.785 A (the cooler coil draws more); 9.4 W while on, 0.28 W average.
- **Force over the stroke**, nonlinear FEM, converged:

| x | 0 | 1.5 mm | 3 mm | 4.5 mm | 6 mm |
|---|---|---|---|---|---|
| Force | 0.337 N | 0.405 N | 1.070 N | 2.878 N | 18.18 N |

  - Fine mesh (cell/2): within 0.4 %, except 2.8 % at 1.5 mm. Box 2× r and 1.5× z: within 0.002 %.
- **Work per stroke:** 7.0 mJ (lower: left rectangles) to 20.4 mJ (trapezoid; overstates the sharp rise into the
  closed gap).
- **As a motor:** a crank or ratchet taking one stroke per revolution averages W/2π = 1.1–3.2 mN·m. At 1 stroke/s
  that is 7–20 mW out for 0.28 W in. So yes: measurable torque; 1 mN·m is about 1 g on a 10 cm arm.
- **Not yet checked:**
  - Does the plunger complete the stroke within the 30 ms pulse (current rise L/R, plunger dynamics)? With 0.34 N on
    5.3 g, a constant-force stroke would take ~14 ms, but the current rise is not included.
  - The crank/ratchet is not designed.
  - The motors module's M0 Lavet stepper has not yet been evaluated under the 40 °C limit.

## 12. Dustin: any creep on a short timescale = FAILURE (2026-12-07)

> If it is creeping at all that means it is encroaching on failure and that counts as a failure condition / breakage
> and failure are different things. If it is creepage happening over months or years that may be different but
> otherwsie no

- The §11 self-limiting argument is withdrawn as a pass: relaxation IS creep.
- Bertocco et al., "Stress Relaxation Behavior of Additively Manufactured PLA", Materials 15(10) 3509 (2022),
  DOI 10.3390/ma15103509: at room temperature, printed PLA held at 27–45 % of its strain at peak stress loses
  11–14 % of its stress in 500 s.
  - Findley time exponent n = 0.26–0.36, from Table 8, but only from the fetch summary; NOT verbatim-checked.
  - So the tube at 13.4 MPa creeps on a timescale of minutes. **The current design FAILS this rule.**
- Rough extrapolation at 40 °C: Dogan's 3 h point (0.56 % at 10 MPa), linear in stress, × (t / 3 h)^0.33. This is a
  big extrapolation from 3 h and labelled as one. Tube stress scales with winding tension:

| Tension (% of maker max) | Tube stress | 1 day | 1 month | 1 year | 10 years |
|---|---|---|---|---|---|
| 40 % (current) | 13.4 MPa | 1.5 % | 4.6 % | 10.4 % | 22 % |
| 10 % | 3.35 MPa | 0.37 % | 1.15 % | 2.6 % | 5.6 % |
| 2 % | 0.67 MPa | 0.075 % | 0.23 % | 0.52 % | 1.1 % |
| 0.5 % | 0.17 MPa | 0.019 % | 0.057 % | 0.13 % | 0.28 % |

  The bore closes on the plunger at 6.25 % strain.
- Every polymer creeps under any sustained stress; only the rate changes. A criterion therefore needs a magnitude and a
  time: creep strain ≤ X over life Y. That is Dustin's to set (asked).
- Routes:
  1. Wind at very low tension and let the gap-fill epoxy fix the turns.
     - Open question: the minimum tension for an orderly lay is not cited.
     - The epoxy itself is a polymer (Tg 53 °C) and carries its own cure shrinkage of 1.6 %.
  2. A non-creeping bore liner (brass or 316 stainless tube; the usual solenoid guide tube) carries the hoop load.
     - The half shells (2.7 / 0.8 MPa) still need route 1 or their own liners.
  3. A different spool polymer: it still creeps; only the rate changes.

## 13. Metal bore liner (Dustin 2026-12-07: "a brass or stainless liner tube would be a good idea")

- **New module `materialsScience/solenoid_bore_liner.py`.**
  - Stock `brass-7x0.45`: 7 mm OD × 0.45 mm wall brass 260/272 (K&S, OnlineMetals listings mp-00000815 /
    mp-00000871). Bore 6.10 mm; the 6.0 mm plunger runs with 0.05 mm radial clearance (≥ the 0.03 mm KNOB).
  - Material values: Wieland Concast C26000 — E 110.3 GPa, 28 % IACS, k 121 W/mK. Yield is ASSUMED at the lowest
    ASTM B927 H01 rod minimum, 140 MPa, because the tube temper is not stated.
  - Stainless 316 is held as data only (K-Tube: E 193 GPa, 74 µΩ·cm, μr 1.008 annealed). K-Tube's tube OD is
    ≤ 0.2 in, so there is no stock size here.
  - `apply(design, key)` sets the bore clearance and tube wall from the stock tube, and removes the printed groove.
  - Eddy time constant of the liner as a shorted turn: 15 µs.
- **Generator:** solenoid_geometry gives the spool-tube the liner material and a note; solenoid_spool_fdm swaps the
  FDM tube-wall check for "bought tube" (additive).
- **Analysis:** the winding analysis takes a `bore_liner` parameter.
- **Mechanics now per member:** the liner uses its own E and an allowable of yield / `LINER_SF` (2, ASSUMED). Metal
  does not creep at 40 °C (T/Tm 0.26; ASSUMED rule). Each PLA member's creep is estimated and reported as a GAP until
  Dustin sets the threshold.
- **Result (viab-3spool + brass liner, as assembled):**
  - All 45 steps pass.
  - Tension 21.6 % of the maker maximum (79 / 184 / 278 cN); the liner at yield/2 = 70 MPa is the limit.
  - Liner buckling 9.0 vs 71.6 MPa.
  - Shells: shell 2 0.27 MPa (estimated creep at 40 °C: 0.03 % in a day, 0.21 % in a year); shell 3 0.08 MPa (0.009 %
    in a day, 0.06 % in a year).
  - The inner layer-1 rows go slack (potted).
- **Physics (liner geometry):** R20 13.12 Ω. Hot spot vs duty: 20 % 132 °C, 5 % 55 °C, 3 % 42.3 °C, 2.6 % 39.6 °C.
  The duty limit at 40 °C is **2.6 %** (0.86 A).
- **Force at 2.6 % duty:**

| x | 0 | 1.5 mm | 3 mm | 4.5 mm | 6 mm |
|---|---|---|---|---|---|
| Force | 0.427 N | 0.27 N (NOT converged: fine mesh 0.149) | 1.244 N | 3.341 N | 19.8 N |

  - The other points agree within 0.7 % (fine mesh) and within 0.002 % (wide box).
  - Work per stroke: 7.5 mJ (lower: left rectangles with the 1.5 mm point taken as 0) to 22.5 mJ (trapezoid).
  - Average torque on a one-stroke-per-revolution crank: 1.2–3.6 mN·m.
- **Open:**
  - the creep threshold for the PLA shells (Dustin's to set);
  - the minimum force between 0 and 3 mm is not converged (it sets the largest load the stroke can start against);
  - the stroke within the 26 ms pulse (current rise) is not checked.
- **Live (backend11, 2026-12-07):** `viab-3spool-brass` was run with the liner-applied design passed as `design_json`.
  - Result: ok, 64 frames; the rows carry the brass liner checks (L1 79 cN, 0.45 mm wall, no creep, PLA shell creep GAPs).
  - The `bore_liner` parameter does NOT reach live yet. The SolutionDefinition row was seeded before it existed, and
    solenoid_study seeding inserts by name only (no upsert).
  - The run named `viab-3spool-liner` therefore wrote rows WITHOUT the liner: a mislabelled duplicate of viab-3spool.
  - Fix: move these seeds onto `moduleService.seed_upsert`, or make a CRUDE PUT of the row. Dustin's call.

## 14. Continuous-operation life (Dustin 2026-12-07: longest life without failure; goal >= 1 week continuous)

- **New module and selftest:** `materialsScience/solenoid_lifetime.py`, one function per mechanism; device life =
  the minimum. Any GAP means "not proven", never a pass. Selftest `selftest_solenoid_lifetime` 10/10.
- **Motion (brass-liner design, saturating λ(x, I) table at base mesh, energy consistency 0.7 %):**
  - The plunger seats in 16.6 ms, inside the 26 ms pulse, at 1.97 m/s (10.4 mJ).
  - It returns on the ASSUMED rev-2 spring (20 N/m, 0.05 N) and lands at rest at 0.49 m/s.
  - The same holds for 52 ms/2 s and 104 ms/4 s.
  - The half-cell table is still running as a convergence check.
- **Lives at 2.6 % duty, 1 stroke/s:**
  - thermal 39.6 °C, under every limit (PLA 40, epoxy Tg 53 − 10 K KNOB, enamel 155);
  - creep, shell 2: 20 000 h (4.6 µm after a week, limit 22.5 µm = 10 % of the hole clearance, KNOB);
  - creep, shell 3: 196 000 h;
  - enamel: effectively unlimited (Elektrisola Polysol 155 TI 158 °C; HIC ~6.5 K read off its graph);
  - stop impact: 78 MPa (1-D bound) vs 128 MPa pure-iron fatigue limit → no fatigue;
  - **liner wear: 66–232 h (LIMITING).** Archard K 6e-4 (Wikipedia table, CC BY-SA, origin uncited), H = 3 × 140 MPa;
    side load from gravity 0.052 N up to 10 % of the 1.84 N mean force (KNOB); limit = clearance doubled.
- **Verdict:** fails the 1-week goal at 1 stroke/s. Wear scales with stroke rate, so 104 ms/4 s (same duty, same
  heat) gives 264–928 h and passes the week. The cost is 4× fewer strokes per hour.
- **Cross-check NOT used:** a measured brass-vs-steel rate (Bose & Penchaliah 2019, CC BY-NC-ND, licence rule) is
  ~35× lower.
- **GAPs:**
  - plunger (soft iron) wear rate: no cited rate;
  - return element: not designed.
- **Sources** are in the scratchpad `life_src/`: Okada 2007, Hayakawa 2023, IEC 60172 sample, Elektrisola brochure,
  Fischbach & Weinberg 2023 (170 h PLA creep, cross-check), Harvard PLA TDS (CTE 41e-6).
