# Assembly step proofs, R1: the shelf unit and the cubby, built step by step in simulation (2026-11-29)

Status: **BUILT on the host, uncommitted** (framework `econ/mech-app-20261126`, HEAD 7a56a185c plus this work).
Dustin's rulings this answers (2026-11-29): simulation validation replaces the physical build; the assembly engine with
animation and real physics comes first; the target is "the step by step simulation of sub-assemblies making some kind
of sensible full assembly of the simulated shelving unit".

Everything below comes from runs on econ, unless it is marked **inferred**. "Proven" always means proven in
simulation on our own B-rep solids. It never means a physical build.

## 1. What was built, in plain words

From a generated assembly (its parts, poses and joints as rows), the engine does five things:
1. **Steps.** It writes an ordered list of steps, grouped into **sub-assemblies**. It finds the order by
   *assembly by disassembly*: it starts from the finished thing, takes away whatever can come out along a free
   direction, and reverses that list.
   - A unit it takes away can be one part, a **rung** (a member with the corner cubes on its ends) or a **planar
     frame** (all the members in one plane, their cubes, and the panels and brackets held only by them).
   - A unit that leaves as one piece becomes a sub-assembly. It is planned the same way, built in its own steps, and
     later moved in as one rigid body.
2. **Real geometry.** It builds every part variant once as a FreeCAD B-rep solid, from the same family and recipe
   parameters the rows hold, and caches it by revision. It reports mass, volume and centre of mass per part.
3. **A proof per step**, on the real solids:
   - the final pose does not overlap anything already there (B-rep `common()`);
   - the intended contacts, with their areas;
   - the exact **swept volume** of the insertion path, checked against everything already there (other directions
     are tried when the first is blocked);
   - mobility after the join (`dof_solver`), and the fit numbers (`fit_checks`).
4. **Physics along the proven path**, from Polari's own engines, woven as no-code solutions:
   - the push force against time for a slide (the 1-DOF ghost drive, `motion_engine`);
   - the seating impact on a compliant stop;
   - the torque, clamp and turns for screws (`mech-joint-fastening`, then `fastening.tightening_run` against time);
   - static stability of the partial build on the floor (support polygon of the real bottom faces, against the
     B-rep centre of mass).
   What no allowed engine can compute is recorded as a structured gap with its G-id (PHYSICS_ENGINE_GAPS.md).
5. **A motion script** (`assembly-motion/1`) for the animation builder, with the hierarchy, the proven paths, the
   proof per step and the simulated time histories. The animation builder's own validator accepts it.

## 2. The shelf unit (600 x 300 x 800, three levels, three-way cube corners)

Run: the dev driver on the generated unit `pa-shelf-unit@6bcd474fcb10` (generator `shelf-unit`, defaults,
`mid_joist_plate='shared'`, tiles and splits for the Prusa CORE One). Motion script:
`/tmp/claude-1000/-home-dausume/25cc2314-3f48-4e1c-81e6-8d3daa50155b/scratchpad/assembly/shelf-unit-three-way/motion.json`
(4.9 MB, 863 bodies, 335 steps, 37 sub-assemblies; the animation validator accepts it). Meshes are beside it.

**Geometry.** 27 variants, each built as one valid B-rep in 29 to 39 s cold. B-rep mass against the rows:
- beams -0.03 to -0.11 %; the T-nut +0.58 %; plates, brackets and tiles within 0.03 %;
- screws, nuts and washers had no mass in the rows; steel is assumed for them, provisional;
- B-rep total 10.94 kg.

Final-pose audit of the whole unit:
- 2434 box-touching pairs, 272 s.
- Once two generator pose conventions were corrected in the geometry (below), the only overlaps left are the cube
  screws' intended thread engagements (125.5 mm^3 each, equal to the formula).

The two pose corrections:
- the T-nut's shoulders must lie across the slot;
- the T-nut recipe's origin is the slot-lip underside, 2 mm in from the face where the row places it.

**The build, as the engine planned and proved it.** It is assembly by disassembly with the B-rep oracle, 113 oracle
calls, 47 s.
1. **Bottom level first, on the floor.** It starts from corner cube 0-00. Each rail, joist and post goes in **with its
   T-nuts pre-loaded on the bench**: 29 small "pre-load" sub-assemblies, each a member and its T-nuts slid in from an
   open end. Then come the joint plates, the joist pairs on their shared plates, the brackets, the tiles and their seam
   clamps, the middle level the same way, and the posts.
2. **The top level is built as one sub-assembly** (`frame-4`: the top ring, its joists and tiles, 118 bodies,
   1.47 kg). It is lowered onto the four post tops along -z over 826 mm. Lift 14.4 N; static margin after it is in
   83 mm.
3. **Three rungs** go in as units: a post with its cubes, or a rail with its cube.
4. **The back frame** goes in last (`frame-1`: posts 01 and 11, the back x-rails, 75 bodies, 1.95 kg, built from three
   rungs of its own). It slides in from the back along -y. Lift 19.1 N; margin 110.5 mm.
5. The last screws follow.

Sub-assemblies that are identical in their own frame share one hash and one proof. 19 distinct hashes cover the 37
sub-assemblies: for example the four end-joist pre-loads, and the eight middle joists in two shapes.

**Levels and grades** (final run, all 335 steps):

| outcome | steps |
|---|---|
| loads meet criteria (base and pre-load base steps) | 38 |
| an order is feasible (final pose fits, swept path clear, mobility and order proven; physics provisional or gapped) | 297 |
| final geometry does not fit / no clear path | **0** |
| grade valid / provisional / invalid | 38 / 154 / 143 |
| proofs computed / reused by input hash | 200 / 135 |
| finished unit | mobility **0** (`dof_solver`) |

The governing tile (tile-0-10, 4 mm PLA, four edges) allows 12.99 kg, governed by deflection; provisional
(`mech-panel-load-check panel=governing`). Self-weight reactions are **redundant** (910 degrees, `mech-assembly-reactions`):
a shared-reaction frame solver is needed (cft-8, in materialsScience).

**Why 143 steps are invalid: two real design findings.** Neither is an order problem.
1. **Thin captive nut: 118 screw steps fail `fit_checks`.**
   - Every M5 that goes into a sloped T-nut threads into its captive ISO 4035 thin nut, which is 2.7 mm high.
     `fit_checks`' engagement rule (1 x d = 5 mm, steel in steel) fails.
   - **Smallest fix (a design change):** an ISO 4032 regular nut (4.7 mm). The T-nut's nut pocket must grow from
     2.8 mm, so the recipe changes, and its slot fit must be re-probed.
2. **The unit stands on screw heads: 43 steps fail static stability** (steps 6 to 26, 74 to 98, 198 to 229, 284 to
   285, 309 to 310).
   - The bottom level's joist joint plates hang 6 mm below the corner cubes' floor plane. Their M5 button heads reach
     8.75 mm below it.
   - Early in the build, and again while the top frame and rungs are being added, the partial unit rests on a few
     screw heads. Its centre of mass is outside them (margins down to -279.5 mm).
   - Later steps are stable (margins up to 111 mm), because enough heads touch the floor to span the unit.
   - **Smallest fix (a design change):** feet of at least 9 mm under the four corner cubes. Or join the bottom level's
     joists without plates under the rails: a bracket in the rail's inner side slot, which the generator already uses
     where a rail has no bottom slot.

**Physics numbers** (the inputs each one used are in its check's and the `simulated` block's `inputs`):
- **Push along the proven path** (ghost drive, minimum-jerk at the 100 mm/s hand-speed knob row):
  - 0.0005 to 14.5 N over 143 slide and sub-assembly steps; the 14.5 N is the top frame lowered against its weight;
  - **friction is not computed** wherever a part rests: `material_view.interaction(pla, pla, friction)` holds no
    self value. Those 47 steps grade invalid on that input, and the push shown has no friction in it.
- **Seating impact: not computed.** The material vocabulary has no damping or loss property. The stop stiffness is
  derived (k = E A / L, E = 2.3 GPa printed-XY, cited) and shown.
- **Screws: torque and clamp not computed.** `mech-joint-fastening` is not-evaluated on every joint (mu_thread, tapped
  material, PLA strengths in condition, property class, tightening factor missing). The tightening history is the
  run-in kinematics at the 1 rev/s knob.
- **Stability:** support polygon of the real bottom faces and point contacts, against the B-rep centre of mass.

**Run time** (econ, 4 cores, shared with two other agents):

| run | total | geometry | order | steps |
|---|---|---|---|---|
| final | 1186 s | 30 s | 48 s | 859 s |
| previous identical-structure run, less contention | 676 s | | | 406 s |

- Per distinct step 0.5 to 6 s; a reused step about 0.01 s.
- The pairwise work is limited to box neighbours; sweeps are cached per body, direction and obstacle.
- Scaling: about 2 s per computed step, independent of part count beyond the neighbour count. The cubby (49 parts)
  takes 110 s, the shelf (863 parts) 676 to 1186 s.

## 3. The cube cubby (240 x 200 x 250, default parameters, 49 part instances)

Run: `mech.mech_step_proof_selftest`, section 7, plus the dev runs. Motion script:
`/tmp/claude-1000/-home-dausume/25cc2314-3f48-4e1c-81e6-8d3daa50155b/scratchpad/assembly/cubby-three-way/motion.json`
(meshes in `meshes/` beside it).

**Geometry.** There are 10 variants. Each one built as a single valid solid. B-rep mass against the rows' derived
mass:
- beams within -0.14 % (posts 94.36 g against 94.5 g; rails 103.17 / 80.24 g);
- the three-way cube 20.99 g, the same as the rows;
- the panels within 0.002 %;
- the screws had no mass in the rows (-1). Their B-rep mass is 7.33 g (M8 x 12), with steel assumed because the
  variant names no material: **provisional**.
- Build time 9 to 12 s cold; cached after that.

**Order and sub-assemblies (geometric disassembly).** 55 steps in 7 units:
- the main build;
- the back frame (posts 01 and 11, rails x-01 and x-11, the back panel, four cubes), built as one sub-assembly with
  three rungs of its own;
- two rungs that are joined into the main build directly.

Every step has a clear swept path. The back frame is built lying in its final orientation and slid in along -y as
one 717 g unit. Panels always go in before the member that closes their capture.

**Levels and grades.** These are from the selftest run, which recomputed every step from scratch.

| outcome | steps |
|---|---|
| loads meet criteria (base steps only) | 7 |
| an order is feasible (fit, path and order proven; physics provisional) | 43 |
| not reached: the final geometry does not fit | 5 |
| grade valid / provisional / invalid | 7 / 39 / 9 |

**Failures, both real design findings:**
1. **The side panels' corners run into the corner cubes.**
   - Each side panel (150 x 200 x 4) is let 5 mm into the slots on all four edges. Its four 5 x 5 mm corner squares
     therefore sit inside the four cubes: 99.5 mm^3 of B-rep overlap at each cube.
   - Steps that fail on it: main/009 and main/024 (the side panels), main/026 (cube-1-10), main/020 and main/051 (the
     rung and the back frame that carry cubes against them). A third of the cubes' overlaps land in steps that place
     the cube.
   - **Smallest fix (a design change, not made):** notch the side panels' corners 5 x 5 mm. Or capture them on the
     posts only, with the top and bottom edges resting on the y-rails, as the back panel already is (its height is
     H - 2P with no insert).
   - No order change helps, because the overlap is in the final pose.
2. **Two rung sub-assemblies do not stand on their own on the bench** (main/rung-2 and frame-1/rung-2: a rail with one
   cube on its end).
   - The cube's key toward the post sticks out 2.5 mm below the rail. The rung rests on that key tip, and its centre
     of mass is outside it (margin -65 mm and -100 mm).
   - It needs holding, or building on its side. The steps say so (`statically stable as it sits` fails); nothing is
     hidden.

**Physics numbers** (all provisional; why is listed under each):
- **Push to slide a part in (ghost drive):**
  - 0.02 to 1.8 N peak (rail onto a cube key 0.02 to 0.8 N; the back panel 1.80 N);
  - the inertia of a 100 mm/s minimum-jerk hand motion (knob), plus weight where the path is vertical;
  - **friction is not computed** where a part rests: no PLA-on-PLA self value is held. The step lists the
    interaction input as invalid; the spike's mu = 0.35 is a test input, not a ruling, and is not used.
- **Seating:**
  - an earlier run, with a contact-speed knob and zero damping, gave peaks of 14 to 103 N. The engine matched the
    closed form F_g + sqrt(F_g^2 + k m v^2) to -0.007 %, and halving dt changed the peak by 1e-4 %.
  - Under the 2026-11-29 materials ruling it is **no longer computed**: no damping property is held. Only the
    derived stop stiffness is shown.
- **Screws (24 x M8 x 12 into the PLA rail end taps):**
  - turns from first engagement = 9 mm / 1.25 = **7.2** (fit numbers);
  - **torque and clamp not computed**: `mech-joint-fastening` grades every joint not-evaluated because mu_thread,
    the tapped material, PLA compressive and shear strength in the right condition, the ISO 7380-1 property classes
    and a tightening factor are missing on the rows (G6, data);
  - the tightening history is the run-in kinematics only (angle and advance against time at 1 rev/s, knob).
- **Stability.** Every main-build step is statically stable, with a support margin of 14 to 94 mm. The bottom
  x-rails touch the floor, so the support polygon grows as the build grows.
- **Finished cubby:**
  - mobility **0** (`dof_solver`);
  - floor panel allowable 28.2 kg, governed by deflection (L/200 knob), provisional (`mech-panel-load-check`);
  - self-weight reactions (`mech-assembly-reactions`): see §5.
- **Hand push and lift limits:** none cited. The hand-assembly capability holds no ergonomic limit row, so every
  insertion force check is a named gap. No citable ergonomic source was fetched in this session.

**Run times** (econ, 4 cores, shared with other agents):
- whole proof 83 to 123 s, depending on machine load: geometry 10 to 14 s, order by B-rep disassembly 5 to 10 s
  (24 oracle calls), 55 steps 61 to 89 s (0.5 to 3 s each);
- re-run with unchanged inputs: 55 of 55 found by input hash, nothing recomputed.

## 4. Generality

No hand tuning; the same engine and settings as above.

**Bracket cubby** (`pa-cubby@98dbce585267`, 285 instances, brackets and T-nuts):
- 88 steps, 362 s (geometry 49 s, order 23 s); 66 computed, 22 reused.
- Mobility 0; floor panel allowable 27.2 kg; reactions redundant (228).
- What broke:
  - **T-nuts could not be slid into rail-y-11 once both its ends were closed.** That led to the T-nut pre-load rule
    (now general; the bracket cubby was not re-run after it).
  - **The thin captive nut** (42 screw steps, the same finding as the shelf).
  - **Early stability** (64 steps): the raised bottom ring means a lone post stands on its end. Hold it until the
    second post and rail are in.

**Open frame** (`furniture_frames.open_frame`, corner three-way, 400 x 300 x 350, 44 instances):
- 52 steps in 9 units, 170 s; mobility 0.
- What broke:
  - only stability, in its rung sub-assemblies (a cube resting on its key: 12 steps);
  - `mech-panel-load-check` refuses this assembly by name, because it has no panels.

## 5. Gaps, totalled

Per assembly, `final.gaps` in each script lists every gap with its G-id (PHYSICS_ENGINE_GAPS.md) where it matches
one, how it was handled, and the engine kind it needs.

| gap | shelf steps | cubby steps | handled as | needs |
|---|---|---|---|---|
| G6 screw torque, clamp, the five joint checks, and the torque history | 154 | 24 | named gap; run-in kinematics only | data (thread friction, tapped material, PLA strengths in condition, property class, tightening factor) |
| G3 tipping dynamics beyond the static margin | 144 | 31 | static support-polygon margin | rigid multi-body with floor contact |
| hand push / lift limit | 143 | 24 | named gap | a cited ergonomic limit row (candidate public-domain sources: NASA HIDH, FAA HFDS ch. 14; not fetched) |
| seating impact (damping) | 143 | 24 | not computed | a damping / loss property in the material vocabulary |
| G1 / G2 multi-contact settling, off-axis jamming | 106 | 24 | 1-DOF along the proven axis | contact dynamics on non-convex B-rep / meshes |
| friction PLA on PLA (self) | 47 | 8 | not computed | a self friction value in the core (data) |
| G5 sub-assembly flex while carried | 37 | 6 | rigid-body assumption | flexible multi-body / FEM (materialsScience) |
| G8 carried 6-DOF pose | 37 | 6 | 1-DOF straight path, lift = weight | 6-DOF inverse dynamics |

**Material properties the step physics reads, with their credibility as the coverage system grades them:**

| input | held where | credibility |
|---|---|---|
| PLA density 1240 kg/m^3 | core, textbook prior | provisional |
| steel density 7850 | core, textbook prior, assumed for unnamed fasteners | provisional |
| PLA youngsModulus printed-XY 2.3 GPa | core, cited Prusament datasheet | provisional here only because no part route states the build orientation |
| friction PLA on PLA | `material_view.interaction`, not held | invalid (gap) |
| damping | not in the vocabulary | invalid (gap) |
| hand speed 100 mm/s, driver speed 1 rev/s | new `hand-assembly` capability, two knob rows | provisional |
| push / lift limits | not seeded | gap |

Nothing was added to the material model: friction storage belongs to the materials agent's interaction work.

## 6. What is inferred, not run

- That a person could follow these orders. The orders are sensible by construction: connected at every stage,
  straight single-direction paths, sub-assemblies moved as one, stability checked. Nobody has followed one.
- That the side-panel notch fixes the cubby overlap: the fix was not built or proven.
- The physics magnitudes depend on stated knobs (hand speed, contact speed, stop damping 0). The pattern is meaningful;
  the absolute values are provisional.

## 7. R2: the design fixes as generator options, re-proven (2026-11-29)

Every option is off by default. With the options at their defaults the assemblies keep their names
(`pa-cubby@b4276d0b7b7c`, `pa-shelf-unit@6bcd474fcb10`), so the existing outputs are unchanged.

| fix | option | state |
|---|---|---|
| cubby side-panel corners | `cubby(side_panel_notch='yes')` | **done.** A new optional panel recipe parameter `corner_notch_mm` cuts an n x n notch through each corner. n = panel insert 5 + 0.5 mm clearance (stated knob) = 5.5. The closed-form volume drops by 4 n^2 t. The side panel goes from 120000 to 119516 mm^3, and the B-rep agrees. |
| shelf standing on screw heads | `shelf-unit(corner_feet='yes')` | **done.** Four printed feet, a drilled-plate recipe 30 x 30 x 11 with a 15.4 mm hole that keeps the cube's bottom screw access open. H = 6 (the plates hang that far under the cubes) + 2.75 (ISO 7380-1 M5 head height k, catalogue) + 2 (margin, stated knob), rounded up to 0.5 mm. Each foot RESTS under its cube (a `slider` joint with `limits.rest`): free to lift off along z by design, held sideways by friction only (a named gap). The final mobility check accepts exactly one lift-off per foot. In the order, the feet go in first and each cube is set on its foot. |
| thin captive nut | (none) | **not possible as asked; stopped.** ISO 4032 M5 is held and cited (fasteners-wb ISO4032def: m = 4.7, s = 8). But (a) m = 4.7 mm is itself under `fit_checks`' 1 x d = 5 mm rule, so even the full-height nut fails it; and (b) the sloped T-nut in the 8 mm slot offers 4.63 mm of pocket height while keeping its 0.8 mm walls (`flat_slot.nut_design`: pocket n in [3.18, 7.82]), and the ISO 4032 pocket needs 4.7 + 0.1 = 4.8 mm. What would work is a design decision: a larger slot or nut system, a heat-set insert, or a ruling on the engagement rule for this joint. |
| rung on its key | step attribute `bench_orientation` | **done.** When a sub-assembly step is unstable in its final orientation, the engine tries the other orientations (on a side first), re-proves each with the same support-polygon check, keeps the first stable one for that unit, and records `bench_orientation {down_in_assembly_frame, margin_mm, support, note}` on the step. Cubby: both rungs are built lying with -x / +x down, margin 14.0 and 14.4 mm. The sub-assembly is turned upright before it is fitted; that turn is not in the motion. |

**Cubby r2** (`pa-cubby@a1f9f19a1d18`,
`/tmp/claude-1000/-home-dausume/25cc2314-3f48-4e1c-81e6-8d3daa50155b/scratchpad/assembly/cubby-three-way-r2/motion.json`):

| run | valid | provisional | invalid |
|---|---|---|---|
| before | 7 | 39 | 9 |
| r2 | 7 | 48 | **0** |

- Every step reaches "an order is feasible" or better; mobility 0.
- What stays provisional are the data gaps: no PLA self-friction, no damping, no hand push limit, G6 fastening data.
- 388 s, run under `nice` on a loaded machine.

**Shelf r2** (`pa-shelf-unit@f8d1e55c0ac2`, corner_feet='yes', 867 bodies,
`/tmp/claude-1000/-home-dausume/25cc2314-3f48-4e1c-81e6-8d3daa50155b/scratchpad/assembly/shelf-unit-three-way-r2/motion.json`):

| run | steps | valid | provisional | invalid |
|---|---|---|---|---|
| before | 335 | 38 | 154 | 143 |
| r2 | 339 | 38 | 183 | 118 |

- **Stability failures: 43 before, 0 now.** Support margins run from 1.4 to 150 mm. The build starts foot-00, cube-0-00,
  then the other feet, and the bottom ring stands on its feet from the first steps. Final mobility 4 = the four
  feet's designed lift-off (check passes).
- **The 118 invalid steps are all the thin captive nut** (`fit_checks` 2.7 mm against 5 mm), which has no fix within
  this slot (above).
- 20 sub-assembly steps now carry a `bench_orientation`.
- 956 s (geometry 15 s, order 45 s, 209 steps computed, 130 reused).

## 8. R3: stated poses, nut location, locating jigs (2026-11-29)

**A. The script states every pose.**
- A step that places a body without a motion now carries `placements: [{body, pose}]`, in the same frame as the motion
  poses. Every base step has them; a base-unit step restates its finished child's bodies.
- **Staging rule:** a motion starts on its proven straight path, the moved set's own extent along it + 10 mm back from
  the seat. A bench sub-assembly is built at that start, beside where it goes. Before, it sat at the end of the
  whole-assembly exit travel, which is how 826 mm leaked in. The rail-x-00 pre-load now stages 550 mm away: the
  rail's own 540 mm + 10 mm, along its axis.
- **New `joins` field:** per step, `[[body, partner(, declared clearance mm)], ...]`.
- **Script replay check** (`assembly_motion.replay_contacts`, in `mech_step_proof_selftest`): it replays the script
  in the renderer's frame. At the end of each step, every joined pair's B-reps must touch or be within the declared
  clearance: 0.5 mm stated, or a captured panel's (slot opening - thickness) / 2.
  - Results: cubby r3 74 pairs, shelf r3 1859 pairs, 0 failures.
  - A tampered copy (one step's end poses lifted 50 mm) fails at that step.
- **Finding:** the 4 mm cubby panels sit in the 8 mm slots with **2.0 mm** a side. The capture joints' notes say 0.2
  mm, which is true only of the 7.6 mm floor.

**B. Slide-in nut location.** Every T-nut insertion step now checks that the nut's thread axis is on its screw's axis
at the end pose (limits 0.2 mm and 0.5 degrees, stated). All 37 shelf insertion steps pass, with offset 0. Each step
also says honestly that the nuts are free along the slot until held:
- the joint oracle gives +/- the slot axis; `dof_solver` does not count fasteners as bodies;
- such a step is capped at **"approximately placed (free along the slot until held)"**;
- every following screw step (118) states what holds its nut: turning is stopped by the slot; along the slot, friction
  only.

Drop-in nuts are not present here. The sloped T-nut is wider than the 8 mm opening both ways, so it is slide-in only;
the drop-then-turn step pair is not built (nothing to prove it on).

**C. Locating jigs (`custom/assembly_jigs.py`, on by default, `jigs=False` for none).**
- One printed slot comb per member face carrying slide-in T-nuts: a spine on the face, a lip hooked over the start end
  face (datum), and teeth in the slot opening between the nut stems. It is built as MathShape boxes through the
  existing interpreter, in the member's own frame.
- All dimensions are stated knobs: clearance 0.3, spine 3, lip 10 x 3, tooth depth 1.8, end margin 5 mm.
- Shelf r3 has **67 jigs in 19 distinct designs** (identical members share a design by hash).
- Each jig gets three optional steps: jig-fit, jig-hold (by hand: lip and teeth, a clearance fit, no fastener) and
  jig-remove, each proven like any other step. The jig-fit check: each nut swept 0.5 mm each way meets the jig, so
  the slot DOF is removed. 67 of 67 pass.
- The jig is withdrawn on the bench before its member goes in: its lip covers the end face that seats on the corner
  part, and its spine covers the face the mating parts seat on. **So it locates the nuts, but it does not hold them
  while the screws are driven.** After it is withdrawn, friction holds them.
- A jig that stays in during fastening needs a different form: one that registers away from the end face and leaves
  the mating footprint open. Not built.
- Example: rail-x-00's jig is fitted at `main/preload-rail-x-00/007`, held at `/008`, withdrawn at `/009`.

**Grades r3:**

| assembly | steps | valid | provisional | invalid |
|---|---|---|---|---|
| shelf | 540 | 105 | 317 | 118 (the thin captive nut only) |
| cubby | 55 | 7 | 48 | 0 |

## 9. R4: nuts held while their screws are driven (2026-11-29)

Dustin's requirement: "a jig part that is used temporarily to ensure alignment when performing screwing is
necessary". The bench comb (R3) stays as the positioning aid. A **fastening-time holder** is added: through-hole
**locating pins** (`assembly_jigs.pin_bodies`).

**Forms considered, per joint type (plates under rails and joists, bracket legs, tiles, seam clamps):**
- **In-slot spacer comb: not used.** Once the member is installed its slot ends are closed (cube keys, brackets,
  neighbouring members). After the screws it would be trapped between fastened nuts, a permanent product part rather
  than a tool.
- **Clip off the end face: not used.** The mating part covers the slot opening exactly over the nuts, so nothing can
  reach a nut stem at fastening time.
- **Through-hole pin: used for every T-nut joint.** Every one has a hole on the screw axis: the mating bore, or the
  washer d1 plus the seam gap. A printed pin (collar plus shank) goes through it into the T-nut's own stem hole.
  - Shank: the smallest hole it passes - 2 x 0.15 mm (5.2 mm, or 5.0 mm through a 5.3 washer).
  - Tip: 0.3 mm above the captive nut; it never enters the thread.
  - Collar: 3 mm high, on the mating face. All are stated knobs.

**Counts (shelf r4):** 236 pins in 4 distinct designs, in 118 pin groups.

| joint type | pins |
|---|---|
| joint plates | 124 |
| bracket legs | 64 |
| seam clamps (through washer and seam) | 24 |
| tiles | 24 |

The 67 bench combs (19 designs) are kept.

**Step pattern per join:** pin all its nuts (jig-fit) → leave the pins in (jig-hold: collars on the part, a clearance
fit, gravity) → for each screw: pull its pin (jig-remove), then drive that screw while the join's other nuts stay
pinned. All of these are `optional`, and each is proven:
- swept path along the screw axis;
- no interference with the member, nuts, mating part or screws;
- replay contact: the pin in its T-nut stem hole.

**Held during fastening, proven by B-rep** (each nut swept 0.5 mm each way along the slot meets its holder):
- **236 / 236 screw steps pass.** The nut being driven into is held by its own screw's shank in the T-nut stem hole;
  every nut still to come is held by its pin; the ones already fastened are held by their screws. The holder is named
  in the check.
- 118 / 118 pin-fit steps pass.

**Example:** `main/034` pins plate-end-0-0f's two nuts. `main/036` pulls the pin for screw h0. `main/037` drives
screw h0 with `tnut-plate-end-0-0f-h0 by screw-plate-end-0-0f-h0; tnut-plate-end-0-0f-h1 by pin-screw-plate-end-0-0f-h1`
held. `main/038` pulls the second pin.

**Not solvable / remaining:**
- No T-nut joint lacked a fastening-time form.
- Between the bench comb coming off and the join's pins going in, while the member is being installed, the nuts ride
  on friction. This is stated on the insertion step.
- Pins are held in by their collars (gravity plus clearance), not fastened.

**Grades r4 (shelf, 1130 steps):**

| valid | provisional | invalid |
|---|---|---|
| 223 | 671 | 236 |

All 236 invalid steps are the thin captive nut (fit_checks), now counted per screw step. The replay checked 2095
pairs, 0 failed. Run time 1046 s.

**Also:** the generator's capture note now states the real side play, (opening - thickness) / 2. That is 2.0 mm for
the 4 mm panels in the 8 mm slots; the stated 0.2 mm design play is kept beside it. Text only; geometry unchanged.

## 10. R5: jigs fitted the step before and removed the step after (2026-11-30)

Dustin's rulings (2026-11-30): "a jig is always put on before the step it is used for and removed the step after".
The beam jig "does not fit all the way into the beam if the nuts are not slotted in correctly". It is placed straight on
from the side, never slid along the beam.

**Script structure.** Script steps are ordinary steps. A jig step has `operation_kind` jig-fit or jig-remove,
`optional: true`, and `serves_step: <id>`. The served step lists `jigs: [body ids]`. Internal proof steps are folded
into script steps. Each internal step keeps its MechAssemblyRun record. A folded step lists them in `internal_steps`,
and every check carries `from_step`.

- **T-nut loading:**
  1. slide the nuts (the served step);
  2. fit the beam jig; its seat is the go / no-go check;
  3. remove the beam jig.

  The fit comes after the slide: a gauge cannot seat before the nuts are in, and teeth placed first would block the
  slide. When one member has three faces, its three jigs are each fitted and removed after the one slide step.
- **Fastening a join:**
  1. fit every locating pin of the join (jig-fit, optional);
  2. ONE served step drives the join's set of screws.

  Inside the served step, each pin is pulled just before its own screw. Each motion has an integer `phase` (pull 0,
  drive 1, pull 2, ...), and `phases: [{phase, kind, optional, name, step_ref}]` lists them; the pulls are optional.
  The animation timeline already reads both (`timeline.step_phases`). There is no after-step: every pin leaves inside
  the served step, because a pin cannot stay where its screw goes. No jig outlives the step it serves.

**Strategy registry** (`assembly_jigs.REGISTRY`, `select_fastening`). Each entry has its stage, what it is, its datums,
its applicability test, its proof checklist and its physics (DOF removed, what resists torque, what resists axial push).
The selector order at fastening is:
1. beam-saddle with fingers (S1a);
2. beam-saddle pin-plate (S1b, not built);
3. through-hole pin;
4. first-screw-then-free (not built);
5. friction.

At loading, the entry is the beam jig (go / no-go). Each served step records `jig_selection`: what was tried, the
verdicts, the choice and why, the physics, the locating error and the clamp.

**S1a by B-rep probe.** At each stem end of each nut, a finger-sized box (1 mm along the slot, the opening - 2 x 0.3
wide, the lip deep) is swept 40 mm out of the slot along the face normal.

| joint type | joins | stem ends blocked | blocked by |
|---|---|---|---|
| plate-end | 22 | 4 / 4 | its plate |
| plate-mid | 12 | 4 / 4 | its plate |
| plate-join | 7 | 4 / 4 | its plate |
| plate-seam | 17 | 4 / 4 | its plate |
| tile | 5 | 4 / 4 | the tile |
| seam clamp | 12 | 4 / 4 | the tile |
| bracket | 16 | 3 / 4 | the bracket |
| bracket-join | 15 | 3 / 4 | the bracket |

So a one-step saddle is infeasible on every one of the 106 joins: the mating part covers the slot opening over the nut
stems. All 106 fall back to through-hole pins (236 pins). No join is left on friction.

**Proof counts (shelf r5):**
- Beam jig go: 67 / 67 seat with every nut at its station: no interference, and the lip is in contact with the start
  end face.
- No-go, a nut displaced 0.5 mm (clearance 0.3 + 0.2) each way: 392 / 392 cases interfere at the seated pose. The
  check takes up to 4 nuts per jig.
- No-go, a missing nut: NOT detected. A tooth-gap gauge seats with the nut absent. This is stated on all 67 fits as G10.
- No-go, a nut turned end for end: not a case, because the T-nut is symmetric.
- Detection threshold: 0.3 mm each side (the tooth clearance knob, the same in all 19 designs). That is coarser than
  the 0.2 mm nut-on-axis tolerance and the screw's 0.25 mm radial freedom. A nut can be off by 0.2 to 0.3 mm and still
  pass the gauge.
- Held while driving: 236 / 236 screws, with every nut of the join held 0.5 mm each way; pin fits 118 / 118; nut
  coaxiality 37 / 37.
- Pin locating error (stated-knob arithmetic, G11): the 2 x 0.15 mm stack exceeds the screw's radial freedom.
  - It exceeds by 0.05 mm on 94 joins (hole 5.5, d 5).
  - It exceeds by 0.15 mm on 12 seam clamps (washer 5.3).
  - The thread lead-in is not modelled.

**Clamp.** Beam jig: hand-held on the bench with the slot face up. No clamp is built (G16). Pins: no clamp; the collars
rest on the part (gravity, a clearance fit). Temporary screws: 0, so there are no unfasten steps.

**Not closed.** The nuts ride on friction while the member is carried in. The beam jig comes off before the member is
installed, and the pins go in only after it. A fastening-time saddle that would close this gap is infeasible here (see
the table).

**New gap ids.** G10 to G21 are added to PHYSICS_ENGINE_GAPS.md as planned items.

| gap | steps carrying it |
|---|---|
| G16 clamp | 630 |
| G11 locating error | 346 |
| G19 nut drop under axial push | 212 |
| G2 pin jamming / finger wedging (depth 1.8 / width 7.4 = 0.24 vs mu, no PLA value) | 212 |
| G10 missing nut | 134 |

The G19 B-rep drop check itself is not run: a named gap.

**Counts (shelf r5):**
- 567 script steps (1130 internal); r4 had 1130 script steps.
- 303 tool bodies: 67 beam jigs in 19 designs (one per distinct beam hash and face), and 236 pins in 4 designs.
- Script grades: 38 valid / 423 provisional / 106 invalid. Internal grades are unchanged at 223 / 671 / 236.
- The 106 invalid steps are the joins with the thin captive nut.
- Replay: 2095 pairs, 0 failed. Run time 791 s.

## 11. R6: the pin-plate saddle (S1b), clamped, go / no-go, fitted before and removed after (2026-11-30)

**What changed** (`assembly_jigs.saddle_candidates`, `choose_saddles`, `_try_clamp`; `assembly_proof.saddle_checks`,
`snap_check`, `nut_drop_check`; `jigs='saddle'` is now the default).

There is one printed saddle per join (member + mating part). It is placed straight on along the face normal over the
mating part, which is already positioned.
- **Plate:** sits on the head-seat plane. Each screw has a bore of dk + 2 x 0.5 = 10.5 mm, so a head and its key pass
  and the saddle lifts off over the driven heads.
- **Pegs** (depth-step, one per screw, carried in the bores): each peg passes the mating hole (and the washer) into the
  T-nut stem hole and rests on the captive nut.
  - The collar stands 1 mm proud of the plate. With no nut the peg sinks until the collar is flush: that detects a
    missing nut.
  - Clearance is 0.1 mm radial per hole, so the stack is 0.2 mm.
- **Clamp** (research order, built and proven by B-rep):
  1. snap arms over the beam edges (hooks 3 mm under the far face, gap 0.2 mm);
  2. snap teeth into the side slots: a barb behind the 45 degree lip, from the slot rows;
  3. U-clip, wedge key, band, first screw, temporary screw: not built (named);
  4. hand-held (named).

  The arms are routed outside the mating part where it overhangs the beam. They are tried at the middle and at either
  end of the plate.
- **Choice:** each join's options are tried against what is present at that join's fit step, so the plan is made twice.
- **Steps:**
  1. washers first;
  2. fit the saddle and its pegs (`jig-fit`, optional, `serves_step`);
  3. drive the set of screws, each right after pulling its peg (per-motion `phase`, as in r5);
  4. remove the saddle (`jig-remove`, optional, `serves_step`). In all 102 cases it comes immediately after the served
     step.

**Split of the 118 joins (r6 groups joins per mating part):**

| strategy | joins | detail |
|---|---|---|
| S1b saddle | 102 | plate-end 24, plate-mid 12, plate-join 8, plate-seam 18, tile 12, seam clamp 12, bracket 8, bracket-join 8 |
| loose pins | 16 | 8 brackets (downward face), 8 bracket-joins |
| first-screw-then-free | 0 | not needed |
| friction | 0 | |

The 16 loose-pin joins fall back for the same reason: the saddle plate meets the bracket's upright leg (27 mm3). Even
the trimmed plate fails, because a peg collar meets the bracket's other-leg screw (1.07 mm3), which is already driven.

**Clamp per join:**
- Snap: 36. Side-slot teeth 20; over-edge hooks 16.
- Hand-held: 66, named on each step.
  - Downward faces: 36 (plate-end 16, plate-mid 12, plate-seam 6, plate-join 2). Here the arms meet the rail under the
    joist end or the tiles on top. **These lack the real clamp the ruling requires.**
  - Upward: 24 (tiles and seam clamps). Side: 6.
- Temporary screws: 0, so there are no unfasten steps.

**Datum:**
- 15 saddles locate on the beam side face (arm A: the one fixed stop).
- 21 locate on the pegs only, because the mating part overhangs the beam.
- 66 are plate-only, also on the pegs.

**Designs:** 37 saddle designs, 4 peg designs, 1 loose-pin design, 67 bench jigs (19 designs). There are 477 tool
bodies.

**Proofs (B-rep):**
- **Go:** 102 / 102. The plate bears, every peg (204) bottoms on its nut, and the datum is in contact where there is one.
- **No-go:** 408 / 408 cases block seating. Each nut is displaced past the threshold + 0.05 mm each way, with its peg
  moved the same way by its upper clearance.
- **Control:** at the threshold - 0.05 mm the peg seats.
- **Missing nut:** 204 / 204 pegs, captive nut missing and whole T-nut missing.
  - The peg sinks 0.95 mm free, checked at 1/3, 2/3 and the full sink. With the nut there it cannot sink 0.05 mm.
  - A missing washer is not detected.
- **Hooks / teeth:** 36 / 36 clear at the clamped pose and engage when lifted 0.25 mm.
- **Snap arms** (`contact_forces.snap_fit_cantilever`, core PLA E 3.5 GPa provisional, allowable strain =
  yieldStrength / E = 0.0171): root strain 0.0063 to 0.0107, all pass; spreading force 3.9 to 4.7 N. The push-on force
  W is not used (mu not held).
- **Held while driving:** 236 / 236, with every not-yet-fastened nut held by its peg or pin.
- **G19 nut drop (now run on all 236 screws):** each T-nut can drop 0.28 mm to the slot floor. The screw then still
  reaches the nut with 2.42 to 3.42 mm to spare. The dropped T-nut is still held along the slot by the screw shank.

**Thresholds achieved:**

| joins | detection threshold | screw radial freedom | needed tolerance (nut on axis) | verdict |
|---|---|---|---|---|
| 90 | 0.2 mm (0.1 + 0.1) | 0.25 mm | 0.2 mm | within both |
| 12 seam clamps | 0.3 mm | 0.15 mm | 0.2 mm | over |

The seam clamps miss because the washer d1 of 5.3 mm limits the upper peg diameter, while the T-nut stem hole is 5.5 mm.
The washer floats on the seam, so the real constraint is weaker than this arithmetic says. These are stated knobs only:
a 0.1 mm radial clearance is at the IT11 to IT12 edge of what calibrated desktop FDM reaches (JIG_STRATEGIES_R1), and
PLA print tolerance is not held (G11).

**Loading stage and the carried gap:**
- The bench beam jig stays at loading (fit after the slide; the step text says why).
- On the 102 saddle joins it is now redundant as a proof: the saddle re-checks every nut at fastening. It is still
  useful as a setting aid. On the 16 loose-pin joins it is the only check.
- **The carried-on-friction gap is detected, not prevented.** A nut that moved more than 0.2 mm while the member was
  carried stops its peg, so the saddle will not seat. Correcting it means lifting the mating part.

**Counts (shelf r6):**
- 693 script steps (1232 internal).
- Script grades: 38 valid / 537 provisional / 118 invalid. All 118 invalid steps are the thin captive nut, counted
  per served step.
- Internal grades: 223 / 773 / 236.
- Replay: 2269 pairs, 0 failed. Run time 1327 s.

## 12. R7: the remaining holes (2026-11-30)

r7 only fills the holes left in r6. The before/after counts are unchanged: what r7 adds is a proven or stated reason
for each remaining case.

| | r6 | r7 |
|---|---|---|
| hand-held saddles | 66 (36 downward) | 66 (36 downward) |
| loose-pin joins | 16 | 16 |
| over-threshold joins | 12 | 12 |

**Clamps.**
- **New form built and tried: a U-clip over the mating part's overhanging edges** (hooks under the mating part).
  - It fits geometrically on 18 tries, but the B-rep accepts none of them.
  - On those 18 the arm strain is 0.068 against the allowable 0.0171 (`snap_fit_cantilever`, short arms with a 3 mm
    hook), so it is rejected.
  - On the others the clip meets the next joist.
- **Every snap form is now also strain-checked before it is accepted.** Snap forms now also prove their straight-on
  path along the face normal.
- **The remaining forms carry stated reasons** on each hand-held step:
  - **Band / strap:** needs the same envelope as the over-edge arms, which the B-rep found blocked.
  - **Wedge key:** needs a free slot plus a link to it; the side-slot tooth is that link, and it was blocked.
  - **First screw as clamp:** with the 4 mm plate under its head the product screw falls short of the nut. For M5x14
    over a 10.30 mm nut-top depth that is 0.30 mm short.
  - **Temporary screw:** no free nut station or thread under the saddle, and no longer screw length in the rows.
- Each hand-held design names its first B-rep blocker. Examples: the rail under the joist end (plate-end), or tiles and
  the next joist.

**Brackets.**
- A relieved peg collar (0.25 mm over the bore) removes the 1.07 mm3 collar clash.
- But the saddle's straight-on path, now proven at choice time, is blocked by the bracket's own leg (256 mm3) and its
  other-leg screws (about 100 mm3 each). So the 16 joins stay on loose pins.
- r6 did not check this path at choice time. r7 does, which confirms the fallback rather than hiding a trapped saddle.

**Seam clamps.**
- A peg located on the T-nut stem hole only gives a stem clearance of 0.2 mm against the screw's 0.25 mm freedom in the
  stem hole. That is within, and the washer floats, so the washer is not a datum.
- But the peg must pass the 5.3 mm washer bore, so the peg can still follow a displaced nut by 0.1 mm in it.
- The B-rep no-go fails at a 0.25 mm displacement (12 / 12 tried in a trial run). So the gauge threshold stays 0.3 mm,
  over the 0.2 mm tolerance and the 0.15 mm washer-bore freedom.
- The stem-only figures are recorded on the peg design (`stem_only`).
- To close it the washer would have to go on after the peg, or the washer bore would have to be larger: a design change,
  not a jig change.

**Selftest.** `mech_step_proof_selftest` §9 is new: a small shelf (300 x 200 x 300, 2 levels) with pin joins.
- 20 / 20 saddles are chosen.
- One saddle passes fit with go, no-go and missing-nut checks, then the screw with G19, then the withdrawal step that
  comes right after.
- 26/26 checks passed.

**Counts (shelf r7):**
- 693 script steps.
- Script grades: 38 / 537 / 118, the same as r6.
- Replay: 2269 pairs, 0 failed. Run time 1980 s.

## 13. R8: one solid jig with screw-head holes; the thread rule as a tool x material junction (2026-11-30)

### Jigs

Dustin's correction after the r6 video: "the jig holes are not appropriately sized"; a jig is one solid part; it is
attached "at external surface references like the overhangs of parts".

**What changed (`jigs='solid'` is the default):**
- No pegs or pins anywhere: zero pin or peg bodies.
- The pin-plate saddle and the loose pins stay in the registry as non-default entries.
- Every fastening jig has a hole at each screw station from the moment it is fitted. The hole is the head dk (9.5) +
  2 x 0.5 = 10.5 mm. The head seats on the mating part inside the hole.

**Forms, tried in order per join:**
1. **Beam jig** (the end lip + spine Dustin liked): registered on the beam end face. A side tab on the beam side face
   is tried first, then without it. Both ends are tried.
2. **Plate jig:** rests on the mating part around the heads. It "can just not attach".

The proven r6 clamps (snap arms, side-slot teeth) are tried on the chosen jig. Choice is made against what is present
when the join's screws are driven (its washers included). The jig must also come straight on along the face normal.

**Bench jig:** the go / no-go comb at loading now also carries the screw-head holes (Dustin: "just missing the holes").

**Counts (shelf r8):**

| | count |
|---|---|
| joins with a solid jig | 102 of 118 |
| beam jig | 29 joins, 21 designs |
| plate jig | 73 joins, 28 designs |
| bench beam jigs | 67 (19 designs), with holes |
| joins with no jig | 16 |

The 16 joins with no jig are bracket / bracket-join: every option's straight-on path is blocked by the bracket and its
already-driven other-leg screw. Their screws are driven with no jig, named.

**Clamped, resting or hand-held:**
- Clamped: 36 (side-slot teeth 20, snap arms 16).
- Resting on an upward or side face: 30.
- Hand-held, named: 36, all on downward faces where it would fall.

**Proofs (B-rep):**
- Seat on its references: 102 / 102.
- Screw holes: 204 / 204 screws at their driven pose have zero interference with the jig, head and shank.
- Driver (each screw's approach sweep) clear: 204 / 204.
- Fit path clear: 169 / 169 jig-fit steps (102 solid jigs + 67 bench jigs).
- Lift-off over the driven heads: 169 / 169 jig-remove steps.
- Hooks: 36 / 36. Snap strain: 36 / 36.
- Bench go: 67 / 67. Bench no-go: 67 / 67.

**What is and is not proven about the nuts at fastening:**
- The solid jig guides each screw head to within 0.5 mm radially of its station, relative to the jig's references
  (stated-knob arithmetic, G11). The screw axis itself is set by the mating hole.
- **The jig does NOT hold or verify the nut.** On all 102 served steps that is stated as a gap: "nut position at
  fastening (G8)".
- The nut position rests on the bench go / no-go check plus friction during the carry.
- No solid-jig feature can verify the nut without occupying the screw hole or reaching through the slot beside the
  mating part, which r5 found covered on every join.
- G19 (nut drop under the driver): 204 / 204 pass.

### Thread rule

**Engagement:**
- Dustin reversed the relaxation ("if the threading size is wrong just change out the screws"), so the 1 x d engagement
  rule is the default again (`NUT_RULE = 'engagement-1d'`).
- The nut-strength rule is a non-default option.
- So the 118 served screw steps stay invalid on the thin nut's 2.7 mm against 5 mm.

**Minimum thread** (Dustin: "a manufacturing tool and material junction based property"):
- **Home:** the existing ManufacturingLimit row. It already carries `material_scope` and `condition_scope`, so no new
  class is needed.
- **New rows:**
  - a process-class capability `process:fdm-print`;
  - the limit `min_thread_d_mm` = 5 mm for material pla, basis knob, source "owner's stated estimate, Dustin
    2026-11-30", provisional.
- **Reader:** `capability_coverage.junction_limit`, in this order:
  1. machine x material (from the part's route);
  2. process class x material;
  3. a named gap.
- There is no material-only fallback, and no material-only property was added to the vocabulary.
- **What the check needs:** only the minimum nominal diameter. The engagement length comes from fit_checks' factor x d.

**Governing material (a modelling choice, flagged for Dustin):** the largest minimum among the printed parts the screw
passes or its nut bears in (T-nut, mating part). Metal catalogue parts are skipped.
- Here every joint type is PLA / FDM: 5 mm, resolved through the process class because no part has a route naming its
  machine.

**Selftests:**
- Changing the row 5 -> 6 changes the M5 verdict.
- petg is a named gap.

### Fastener variants

The new analysis is `mech-fastener-variants` (`custom/fastener_variants.py`). It searches every held nut row (ISO 4035
and ISO 4032, single and two stacked) and every ISO 7380-1 length, using the existing T-nut generator check
(`flat_slot.nut_design`).

**Nothing passes in the current 8 mm slot (depth 9):**
- ISO 4035 M5: 2.7 mm, too short.
- ISO 4032 M5: 4.7 mm, too short, and its pocket does not fit (4.63 mm window).
- Two stacked thin M5 nuts (5.4 mm): no room in the pocket.
- M6 and M8: 1 x d not reached, and the pocket does not fit.

**Nut-height window** (Dustin: min / max / optimum / strict; excess allowed in free slot space):

| slot depth | min | max | result |
|---|---|---|---|
| 9 | — | 5.33 mm (WRONG, see the second correction: 4.52 under the T-nut pocket rule) | empty on every station |
| 10.5 | 5.0 mm | 6.83 mm | the nut fits, but the profile is NOT valid (see the correction below) |

- **At depth 9:** a 5 mm nut would fit, protruding below the walled pocket into the slot channel. But no held screw
  length reaches 5 mm into it with its tip at least 0.5 mm off the slot floor. Below the nut top the tips reach 4.82
  (tiles t 4 with x12, plates t 6 with x14) and 3.82 (t 5 with x12). So the window is empty on every station: the first
  obstruction is the screw reach against the slot floor.

**CORRECTION (r9 check, 2026-11-30).** The earlier text said depth 10.5 is "the smallest step that works". That was
wrong.
- The r8 search checked only the nut generator, not the profile's own rule. `extrusion_lattice.check`, rule
  `slot-fits`, requires slot depth + 1.5 <= pitch / 2 - bore / 2 = 15 - 3.4 = 11.6, so the slot can be at most
  **10.1 mm** deep.
- At 10.5 both 30-4-sloped and 30-2-flat fail it, with 4 errors each.
- The variant search now runs that check on every slot depth it proposes (`fastener_variants.profile_ok`).

**Section, by the existing `section_properties` (profile only, not the load check):**

| profile | slot depth | area (mm2) | Ixx (mm4) |
|---|---|---|---|
| 30-4-sloped | 9 | 430.5 | 38180 |
| 30-4-sloped | 10.0 | 368.4 (-14 %) | 36239 (-5 %) |
| 30-4-sloped | 10.5 | 335.9 | 35305 |
| 30-2-flat | 9 | 462.3 | 38350 |
| 30-2-flat | 10.0 | 400.3 | 36409 |
| 30-2-flat | 10.5 | 367.8 | 35475 |

The 5.0 mm nut is custom, a non-catalogue design value awaiting a sourced part. No held standard M5 nut is taller
(ISO 4032 4.7, ISO 4035 2.7), so "file down a taller standard nut" is not available. ISO 4033 / DIN 6334 rows not held:
a data gap.

**SECOND CORRECTION (2026-11-30).** The 5.33 mm maximum came from letting the nut stand below the walled pocket.
That breaks the T-nut generator's own rule (`parametric_parts._sloped_nut_check`: a 0.8 mm wall at the pocket top
and bottom). Under that rule a standard-width M5 pocket (8.2 across flats) is at most 4.62 mm deep at depth 9, so a
nut of at most 4.52 mm: still empty.

The searches now run that check (`fastener_variants.max_pocket`, `generated_search`). §14 is the fix Dustin ruled
(generated fasteners).

**The four options, for Dustin to choose (nothing applied; r8 stands with the 118 screw steps invalid on thread
engagement):**
1. **Slot depth 10.0 + an ISO 7093 M5 washer (h 1, held) under the head on tiles and plates + the custom 5.0 mm nut.**
   - It passes `slot-fits` with 0.1 mm to spare. The nut window at depth 10 is min 5.0 / max 6.33.
   - By arithmetic every station gets a tip at depth 9 and engagement 5.82: tiles and brackets/clamps M5x14, plates
     M5x16.
   - It adds 248 washers. Not proven by B-rep.
2. **Keep depth 9 and change the corner-cube interface** (a smaller core bore, so not the M8 end tap): a different
   joint design.
3. **Source a non-catalogue screw length** (e.g. M5x12.5 / x14.5) or a taller standard nut: a data gap, none held.
4. **Keep r8 as is.**

### Counts (shelf r8)

- 677 script steps: 169 jig-fit, 169 jig-remove.
- Script grades: 38 valid / 521 provisional / 118 invalid. All 118 invalid steps are thread engagement.
- Replay: 2033 pairs, 0 failed. Run time 1346 s.

### 13b. R8b: one body per jig (2026-11-30)

**Fault in r8.** The 36 clamped jigs were three bodies each: the jig plus two separate hooks. In the render, the hook
moved separately from the jig. That contradicts the "one solid part" ruling. The r8 report's claim that every jig was
one solid part was wrong for those 36.

**Fix:**
- The snap arms and their hooks / side-slot teeth are FUSED into the jig's one B-rep. In the script that is one body,
  one mesh and one motion per jig step.
- An arms-only solid (no hooks) is kept as a proof-only shape, never a script body. The straight-on fit and lift-off
  paths are swept with it, because the hooks pass the edge by the arms flexing. That flex is the calculated
  snap_fit_cantilever check (strain, force) and is not animated.
- Hook engagement is checked on the one solid: it clears at the clamped pose and meets the held part when lifted
  0.25 mm.

**Shelf r8b:**
- 169 tool bodies, 0 hook bodies; every jig-fit and jig-remove step moves exactly one body with one motion.
- Clamped 36 (side-slot teeth 20, snap arms 16), resting 30, hand-held 36. Same split as r8.
- Proofs:

| check | result |
|---|---|
| screw holes | 204 / 204 |
| driver | 204 / 204 |
| seat | 102 / 102 |
| integral hooks | 36 / 36 |
| snap strain | 36 / 36 |
| fit paths | 169 / 169 |
| lift-off | 169 / 169 |
| G19 | 204 / 204 |

- Grades 38 / 521 / 118, as r8. Replay 1961 pairs, 0 failed.

**Selftest added:** `mech_step_proof_selftest` §9 now fails if any jig is more than one tool body (a shared
`saddle_group` or a separate hook) or if a jig step moves more than one body.

## 14. R9: the thread fixed by generated fasteners, rail and printed parts unchanged (2026-11-30)

Dustin: "we should be capable of autogenerating new custom heights and threads as needed".

### What existed, reused

- **Thread math (`custom/fastening.py`):**
  - `pitch_diameter`: d2 = d - 0.6495 P.
  - `tensile_stress_area`: As = pi/4 (d - 0.9382 P)^2.
  - `thread_strip_area`.

  Their basis strings name ISO 68-1 / ISO 898-1 / Machinery's Handbook. The standards themselves are not held as
  sources.
- **B-rep builders:** `nut-hex`, `screw-iso7380`.
- **Catalogue rows** with thread / face features.

### What was added

- **`custom/fastener_generator.py`** (analysis `mech-fastener-generate`). It makes a nut or screw row by COPYING a held
  template (its thread, pitch, head form and features) and changing only the generated dimension.
  - Families: `gen-nut-hex` / `gen-screw-button`. No standard designation is claimed.
  - Provisional, with notes `equivalent_of`, `fastener_spec`, `how_obtained` and the thread math.
  - A pitch for a size not held would be a data gap. This build uses only the held M5x0.8.
- **`fastener_variants.generated_search` + `apply_generated`.** The search runs every existing rule before anything is
  built:

| rule | what it checks | result |
|---|---|---|
| R1 | `parametric_parts._sloped_nut_check` (T-nut pocket wall 0.8 mm top and bottom, floor, lip) | pass |
| R2 | `flat_slot.fit` (T-nut body in the slot) | pass |
| R3 | `extrusion_lattice.check` (rail, depth 9, unchanged) | pass |
| R4 | tip <= 9 - `FLOOR_ALLOWANCE_MM` 0.5 (named; an UNSOURCED design default, formerly a literal in `nut_design`) | pass |
| R5 | `fit_checks.thread_engagement` (1 x d, steel) | pass |
| R6 | the nut's own wall around the thread > 0 | 1.25 mm; no sourced minimum held: a gap |

- **The window maximum** now obeys R1 (`max_pocket`). The near misses: across-flats 8.0 is refused by R1 (pocket wall
  at depth 8.6, then the floor clearance) for every height 5.0 to 5.5.

### Chosen (the engine's choice)

**Nut:** generated M5x0.8 hex, across-flats 7.5 (narrower than the standard 8), height 5.0.
- Window: min 5.0 = 1 x d, max 5.0 at this pocket, optimum = the minimum, not strict.
- Custom-made, non-catalogue, `equivalent_of` iso4035-M5. Thread wall 1.25 mm.

**T-nut:** re-made through mech-part-from-source with a 7.7 x 5.1 pocket, top 2.94, length 10.5 (was 11.5).

**Screws:** tip 8.2 mm (the middle of [7.94, 8.5]), all generated. Each is cut from the next longer held ISO 7380-1:

| station | screw | made from |
|---|---|---|
| tiles (t 4) | M5x12.2 | x14 |
| brackets, clamps (t 5) | M5x13.2 | x14 |
| plates (t 6) | M5x14.2 | x16 |

### Margins (every station class, identical)

- **Engagement:** 5.0 mm, margin 0.0 over 1 x d. The nut height IS the engagement, at the minimum.
- **Floor:** clearance 0.8 mm, 0.3 over the 0.5 allowance.
- The screw runs 0.26 mm past the nut.
- **Tolerance data not held** (nut height, screw length after cutting, part thickness, printed T-nut pocket): a named
  gap. With a 0.0 engagement margin, any shortfall of nut height fails 1 x d. A taller generated nut (the next
  candidate) would need a deeper pocket, which R1 refuses at this across-flats. This is flagged for Dustin.

### Same reference locations, proven

`apply_generated` copies all 867 instances and 312 joints into `pa-shelf-unit@f8d1e55c0ac2~fv1`, the EQUIVALENT
assembly. It compares every placement, joint origin and feature reference with the original: 0 differences. Only the
T-nut, captive nut and screw variants are swapped. The original assembly and every existing row are unchanged.

### Proof (shelf r9)

- 677 steps. Grades 38 valid / 639 provisional / **0 invalid**: the 118 screw steps now pass fit_checks' 1 x d
  engagement on their merits.
- Replay: 1961 pairs, 0 failed.
- Jigs (heads unchanged, so the holes stay 10.5): one body each, 169 tools.

| check | result |
|---|---|
| screw holes | 204 / 204 |
| driver | 204 / 204 |
| seat | 102 / 102 |
| fit paths | 169 / 169 |
| lift-off | 169 / 169 |
| integral hooks / snap strain | 36 / 36 |
| bench go / no-go | 67 / 67 |
| G19 (drop 0.28 mm, reach 4.88 mm) | 204 / 204 |

- Clamped 36, resting 30, hand-held 36. The 16 bracket joins have no jig.

**Provisional causes, grouped:**

| cause | steps |
|---|---|
| insertion force within the hand limit (no hand push limit row) | 485 |
| the fastening five-check (joint_fastening data) | 154 |
| what holds the nut while a screw is driven / the nut at fastening (G8) | 118 / 102 |
| nut verification by the solid jig | 102 |
| missing nut not detected by the bench gauge (G10) | 67 |
| stays put before fastening | 54 |
| nut held at its station | 37 |

### BOM change

| part | before | after |
|---|---|---|
| captive nut | 236 x ISO 4035 M5 (2.7) | 236 generated nuts (s 7.5, m 5.0, custom-made) |
| screws | ISO 7380-1 x12 / x14 | 24 x M5x12.2, 88 x M5x13.2, 124 x M5x14.2 (each cut from a held longer screw) |
| T-nut | gen-tslot-nut-sloped@6cbe… | 236 x gen-tslot-nut-sloped@9b669d… |
| washers | 24 | 24 (unchanged) |
| cube screws | 24 x M8x12 | 24 x M8x12 (unchanged) |

No printed mating part, beam or jig design changed, apart from the bench jig, which follows the T-nut length by hash.

### Unbuilt alternative: spot-face

Keep standard screw lengths, so the screws stay purchasable, and cut a 0.4 mm spot-face (counterbore under the head) at
each station of the printed mating parts:
- tiles t 4 with M5x12 and plates t 6 with M5x14 both give a tip of 8.4;
- thickness-5 stations would need M5x12 with a 1.4 mm spot-face, or M5x14 with a 0.6 mm boss.

That still needs the generated narrow nut, because the 5 mm height does not fit a standard-width pocket (R1). It changes
the printed parts, so it was not built.

## 15. R10: rigid jigs with straight fences, whole-solid sweeps (2026-11-30)

Dustin, on the r9 video: "the flanges for gripping seem a bit unrealistically long ... phasing through other parts
instead of flexing ... switch to straight alignment edges instead".

**Cause:** since r8b the fit and lift-off sweep of a clamped jig used an arms-only sub-solid. The hooks were "passed
by calculated flex", so the single rigid rendered body ran through the part.

### Changes

- **Default jig form is rigid:** a flat plate with the screw-head holes plus straight fences (an end lip, a side tab)
  bearing on external reference faces.
  - No hooks, undercuts, snap arms or side-slot teeth.
  - `JIG_CLAMPS = False`.
- **Fence rule** (`assembly_jigs.FENCE`, stated knobs, unsourced):
  - thickness = 2 x the printed wall `NUT_WALL_MM` 0.8 = **1.6 mm** (four 0.4 mm nozzle widths);
  - engage = **3.0 mm** down its reference face, enough to register and no more.
- **Resulting sizes:**
  - beam-jig end lip 1.6 thick x 3.0 deep across the beam width;
  - side tab 1.6 thick x 3.0 deep x 10 long;
  - the bench comb's lip follows the same rule: 1.6 x 3.0, was 3 x 10.
- **Hard rule, in proof and selftest:** the WHOLE rendered solid sweeps its fit and lift-off paths with zero
  interference against everything present. The sub-solid path is removed. A jig that carries a sub-solid
  (`rigid_variant`) is refused.
- **How a rigid jig stays put while the screws are driven** (`assembly_proof.retention_check`), tried in this order:
  1. gravity: its face is up;
  2. re-oriented: a bench sub-assembly turned face-up, stability re-proven;
  3. fence: gravity bears into a lip or tab, the driver's side load not computed (G15);
  4. hand-held, named.
- **Snap-fit:** kept in the registry as a non-default option. Its contract is designed but not used:
  - arm length and thickness from snap_fit_cantilever with a stated proportion limit;
  - deflection >= the undercut it passes;
  - the whole solid swept except a stated flex region, which the script carries as a `kind: 'flex'` motion
    (body, region, deflection, axis, phase) for the renderer to show.

### Shelf r10

Same generated fasteners and the same equivalent assembly `~fv1` as r9.

- 677 steps; grades 38 valid / 639 provisional / 0 invalid. Replay 1961 pairs, 0 failed.
- **Jigs:** 102 rigid (beam jig 29 in 17 designs, plate jig 73 in 20 designs), plus 67 bench combs. The 16 bracket
  joins have no jig. 169 tool bodies, one body each.
- **Whole-solid sweeps:** fit 169 / 169 and lift-off 169 / 169, solid jigs and combs alike. Bench go 67 / 67, no-go
  67 / 67.
- **Other proofs:** screw holes 102 / 102 jigs (204 screws), driver 102 / 102, seat 102 / 102, G19 204 / 204.
- **How held:**

| held by | beam jig | plate jig | total |
|---|---|---|---|
| gravity | 2 | 22 | 24 |
| re-oriented on the bench | 20 | 9 | 29 |
| fence | 0 | 0 | 0 |
| hand-held (named) | 7 | 42 | 49 |
| no jig (brackets) | | | 16 joins |

- **Not carried into the script:** the re-orientation is proven in the step's check (bench down direction, stability
  margin). The served fastening step's `bench_orientation` is not yet set from it, so the renderer does not turn those
  sub-assemblies.

### 15b. R10b: the bench turns made visible (2026-11-30)

`assembly_motion.add_bench_turns` post-processes r10 into r10b. No re-proof was needed: geometry is unchanged except
for rigid rotations.

**For every jig join held "turned"** (proven in its jig-fit check: stability at the bench down direction):
- A **turn-over step** before the fit (`operation_kind: 'bench-turn'`): `rotate` motions of every body of the
  sub-assembly present then, about their centre.
- The fit, screw and remove steps carry their motions in the turned frame, plus
  `bench_orientation = {down_in_assembly_frame, turned_by_step, turn_axis, turn_angle_deg}`.
- A **turn-back step** right after the jig-remove.
- Consecutive turned joins of one sub-assembly with the same down direction share a turn.

**Turn-step checks:**
- Stability proven at the turned orientation; turn-back: the original orientation.
- Loose pre-slotted T-nuts: held by the slot lips when gravity is across the slot; along the slot it is friction only,
  a named gap.
- The captive nut in its pocket when turned: a named gap.
- The swing itself (swept volume not computed): a named gap.

**Main assembly:** the main assembly is never turned. Its downward / side jigs stay hand-held, named.

**Every jig-fit step** carries a plain `held_by`: gravity / turned / fence / hand-held. A bench comb is hand-held.

**Shelf r10b:**
- 731 steps (r10's 677 + 54 turn steps): 27 turn-over + 27 turn-back for 29 turned joins.
- Turn checks: stability 27 / 27 over and 27 / 27 back. Loose T-nuts held by the lips 26 / 27; 1 has gravity along its
  slot (a named gap).
- Replay: 1961 pairs, 0 failed.
- `held_by`: gravity 24, turned 29, fence 0, hand-held 116 (49 solid jigs + 67 bench combs).

### 15c. R10c: turns rest on the bench, one orientation model, screw orientations fixed (2026-11-30)

These are the renderer's findings on r10b, fixed in the generator.

**1. Bench plane.**
- Each turn rests the sub-assembly on the horizontal plane through its lowest point as built (STL vertices). The
  turned pose is rotated about the bodies' centre, then raised or lowered so its lowest point lies on that plane.
- The stability proof takes its support at the lowest points along the proven down direction, so it is the proof of
  exactly this resting pose.
- The turn-back is the exact inverse, so later steps keep their poses.
- Its lowest point is back on the plane in 35 / 40 turns. In 5 the screws driven meanwhile reach lower, by up to
  6 mm: named gaps.
- Sub-assemblies are still built in place at assembly height (frame-1's plane is about 817 mm up), not on a modelled
  bench. Building every sub-assembly on one bench plane throughout means changing the staging offsets: a larger
  change, recommended, not done.

**2. One orientation model.**
- r10 already carried 121 stability-chosen `bench_orientation`s (sub-assemblies stable only lying on a side) that the
  renderer never showed. These are now turns too.
- Required down, per step:
  - the jig face up, for a turned join's fit, screw and remove steps;
  - else the stability-chosen side;
  - else the built orientation.
- A change of required down is a turn back to the built orientation, then a turn over: quarter or half turns about
  horizontal axes.
- `check_orientation_consistency` recomputes the down direction from the turn motions for every step; it is run on
  every generated script and in the selftest.
- r10c: 104 steps carry `bench_orientation` (jig face up 87, stability 17). All lie inside their turn intervals; 0
  inconsistencies.

**3. One source of truth for the clamp.** `jig_selection.clamp` is set from `held_by`: 169 / 169 agree.

**4. Turn steps** name their `subassembly` (80 / 80).

**5. Screw rotation-mismatch (260 errors since r9).**
- r9's generated lengths made the screw's turns (engagement / pitch) fractional, for example 6.25. The script's screw
  motions had the same start and end orientation, so they did not match the turns.
- Fix in `motions_for`: the start orientation is the final one turned back by the motion's own angle.
- The renderer's own check gives r10b 260 errors and r10c 0.

**6. Stability proof fix.**
- r10 counted a temporary jig as a support of the work (for example "support: jig-joist-0-01-yp").
- Tools are now excluded from stability. r10c is re-proven with that: 677 proof steps, 38 / 639 / 0.

**Shelf r10c:**
- 757 steps (677 + 80 turn steps: 40 over, 40 back); grades 38 valid / 719 provisional / 0 invalid.
- Replay: 1961 pairs, 0 failed.
- `held_by`: gravity 24, turned 29, hand-held 116.
- Turn checks:

| check | result |
|---|---|
| stability on the bench | 40 / 40 |
| on the plane, turned | 40 / 40 |
| on the plane, back | 35 / 40 |
| loose T-nuts held by the lips | 28 / 40 (12 friction-only gaps) |
| captive nut in pocket | gap 40 |
| swing sweep | gap 80 |

## 16. R11: every sub-assembly built resting on one bench plane (2026-11-30)

`assembly_motion.add_bench_frames` post-processes the re-proven r10c-equivalent script. The proof run is unchanged,
so proof hashes and reuse are unaffected.

### The bench model

**Plane:** `bench.plane_z = -11.0`, the floor plane the main assembly stands on (its lowest point: the feet's
underside). Every sub-assembly rests on that one plane, in its own slot (`bench.slots`).
- The 37 slots are laid in a row along +x beyond the assembly, spaced by each sub-assembly's largest extent + 100 mm.
- The far slots end about 12 m out; a compact bench layout would be a follow-up.

**Frames:** per orientation interval, a rotation (the built orientation, a jig face up, a stability side, or a bench
jig's slot face up) plus a translation. The translation puts the work's centroid on its slot and its lowest point
(STL vertices) on the plane. A frame is set at the sub-assembly's first step and re-set at every turn, with the
bodies it owns then.

**Turns:**
- Quarter or half turns about horizontal axes, pivoting so the work stays on the plane.
- A turn straight from one side to another passes its built orientation in hand: one step with phase 0 back and
  phase 1 over (`bench_turn.via_back`).
- If the built orientation is not stable when a turned interval ends, the work stays on its side (13 steps "kept
  turned"). Each kept step re-checks its stability after the step; all stable.

**Stability, for these real poses:** support from the vertices on the plane; centre of mass from mass_g /
com_part_mm; tools excluded. This is an independent recomputation from the meshes, not the worker's footprint (one
method per pose).

**Handover:** whenever a body's current pose differs from where its next motion starts (a bring-in into the parent,
or a sub-assembly that is a parent's base), motions are prepended, all inside the bring-in step:
1. turn back on its own bench (if turned);
2. turn to the parent's orientation;
3. a straight carry to the start of the proven insertion segment;
4. then the step's own proven motions.

The poses chain exactly: the renderer's own check reports 0 script errors. The carry path itself is not proven: a
named gap on the 37 bring-in steps.

### Shelf r11

- 795 steps: 677 proof steps + 118 bench turns (87 over, of which 22 via the built orientation, and 31 back).
- Grades 38 valid / 757 provisional / 0 invalid. Replay 1961 pairs, 0 failed. Orientation consistency: 0 problems.
- **Bench turns:** stable on the plane 118 / 118, lowest point on the plane 118 / 118.
  - Loose T-nuts held by the lips 108 / 118 (10 friction-only gaps).
  - Captive nut in pocket and the swing sweep: named gaps.
- **`bench_orientation`:** 215 steps (bench jig slot face up 98, jig face up 87, stability side 17, kept turned 13).
  All lie inside their turn intervals.
- **Not stable in any orientation:** none of the sub-assemblies at their turn and seat poses.
- **Named conflict, 33 steps where the work dips below the bench plane:**
  - 31 are a hand-held plate jig UNDER the work on a downward face, 1.47 mm below. The work would have to stand on the
    jig, and turning it face-up was not stable at that moment.
  - 2 are parts reaching 6.0 and 8.5 mm below (plate-seam-2-00 and its screw) while frame-1 is kept on its side.
  - Each step carries a "the work rests on the bench plane" gap.

## 17. R12: the bench is a solid (2026-11-30)

The renderer's mesh-level check on r11 found bodies below the bench during motions:
- turns rotating about a centre with no lift (median 63 mm, worst 168 mm into the bench);
- carries dipping up to 63.6 mm;
- jig and screw approaches starting under the plane.

**Hard rule** (`assembly_motion.below_plane_report`, enforced by `add_bench_frames_r12`, which refuses to write
`motion.json` and leaves `motion.REFUSED.json`): at every sampled instant of every motion, and at every static pose
between steps, no body's mesh is below the bench plane, within 0.1 mm.
- Samples are taken at the renderer's own path keys (`timeline.Path`) plus 12 points per motion.
- **r12: 0 instants below the plane.**

**How it is met** (`enforce_bench`):
- **Turns:** lift / rotate / lower phases. Each is lifted by what its sampled sweep needs + 2 mm (179 turn motions
  lifted). The rotate keeps the proven turn.
- **Carries (37):** up until the carried group is 20 mm above everything present, across, then down onto the proven
  insertion start.
- **Access from below** (a jig, screw or part approaching under the plane, or a part of the resting work under it):
  the work is lifted for those steps, in order:
  1. onto RISERS: stated box tool bodies under its support points, height = the need + 2 mm. A riser is kept only where
     no sampled moving vertex enters it, and the centre of mass must lie inside the support over the kept risers.
  2. else hand-supported, named.

  The work is set down again when a step no longer needs it and setting down puts nothing under the plane. A lifted
  parent that receives a carried sub-assembly stays lifted; the carry ends on the lifted insertion start.
- **Main assembly:** the same rule against the floor plane z = -11.0.

**Counts (shelf r12):**
- 1123 steps; grades 38 valid / 1085 provisional / 0 invalid.
- 118 bench turns (87 over, 22 of them via the built orientation, 31 back).
- 153 riser fits and 153 removals (813 riser blocks). 10 hand-support lifts and 12 set-downs.
- Steps carried out on risers: 336; hand-supported (named): 305.
- r11's 33 named dips, plus the three the renderer found (`main/frame-1/558`, `559` and `main/frame-1/rung-1/733`),
  are all covered by the rule: 0 below.
- No tool remains: the top-level `final_view` lists the 867 product bodies on the floor plane and
  `tools_remaining: []`.
- **Compact bench:** cells of one size (largest sub-assembly + 100 mm) in a 3 x 4 grid beside the assembly (+x),
  reused once a sub-assembly has left its cell. Only 2 cells are needed at once.
- **Titles** are short ("Turn frame-2 over so the jig face is up", "Lift frame-2 onto risers"). Vectors live in
  `bench_turn` / `bench_orientation`.
- **The renderer's own check:** 0 chain breaks and 0 end-not-final.
  - 3 "turn-without-motion" remain. These are lift / lower steps of one sub-assembly right after a step of ANOTHER
    sub-assembly turned differently. The renderer compares orientations between consecutive steps regardless of
    sub-assembly. This is a renderer-side comparison (it should compare per sub-assembly), reported to the renderer.

**New contract fields:**
- step `operation_kind` `riser-fit` / `riser-remove` / `hand-support` / `set-down`;
- step `bench_support: {lifted_mm, on, risers}`;
- riser tool bodies with variant `riser:<w>x<d>x<h>` and an ASCII STL mesh;
- motion tags `carry` and `handover_turn`;
- top-level `final_view: {bodies, tools_remaining, stands_on, note}`.

**Selftest:** a synthetic long box turned about its centre is caught below the plane; after `enforce_bench` it has
lift / rotate / lower phases and nothing is below.

### 17b. R12b: one riser set per span, from a reusable kit (2026-11-30)

`enforce_bench_spans` replaces r12's per-step lifts.
- **One lift per span.** A span runs per work (a sub-assembly or the main assembly) and orientation, from the first
  step that needs room below until the work is turned, carried away, or the build ends.
  - Riser height = the most any step of the span needs + 2 mm, rounded up to the kit heights.
  - Block positions are kept only where no moving body of ANY step of the span enters them.
  - The centre of mass must lie inside the support over the kept blocks.
- **The kit.** Stated sizes (unsourced knobs):
  - sides 20 / 40 / 60 / 80 / 120 / 160 / 240 mm; a longer side is tiled with 240 mm blocks;
  - heights 5 / 10 / 20 / 30 / 40 / 60 / 80 / 100 / 150 / 200 mm.

  Blocks are physical tool bodies, reused across sub-assemblies (same ids). They are parked in a row on the floor
  beside the bench, carried up / across / down to beside the work, slid under it, and carried back.
- **Touching is resting.** A step whose motions only touch the plane (lowest point at the plane, within 0.1 mm) does not
  need a lift. In r12 the tolerance made the main assembly "need" 0.1 mm on most of its steps.
- **A work that cannot be set down** (a part of it would go under the plane) is turned straight off its risers; the
  blocks are put away after the turn.

**Shelf r12b:**
- 816 steps (r12: 1123); grades 38 valid / 778 provisional / 0 invalid.
- Below-plane instants 0; renderer script errors 0; replay 1961 / 0; orientation consistency 0; `final_view` tools
  remaining 0.
- **Spans: 11.** 9 on risers (122 steps, frame-1 and frame-2) and 2 hand-supported (180 steps).
- **The whole build needs 42 blocks in 4 sizes:** 36 x 20x20x30, 2 x 20x20x40, 3 x 240x40x40, 1 x 40x120x40. r12 used
  813 single-use blocks.
- **Hand-supported, reason "no clear riser position"** (every block under the support is entered by some moving body
  of the span):
  - the MAIN assembly: 179 steps;
  - frame-1/rung-1: 1 step.

  The retry with a sideways turn was not attempted: the orientation search lives in the frame pass, a follow-up.

**Main assembly underside access (item 3).** It is real.
- The main stands on its 11 mm feet, so the undersides of the bottom rails and joists are 11 mm above the floor.
- 59 main steps reach under it, needing 13 to 29 mm:
  - the plate jigs (13 mm);
  - screws driven up from below (24.3 mm);
  - bottom joists / joist-end parts inserted from below (22 to 29 mm).
- They are handled by lifting the main 40 mm by hand (named) for its whole span from `main/034`. Blocks under the feet
  are entered by the corner plates' approaches.
- The better fix is an order change, recommended: join the bottom-level undersides while that frame is a bench
  sub-assembly turned over, before it stands on its feet.

## 18. R13: approach-from-below work moved onto the bench; who holds what (2026-11-30)

Dustin's purpose: the steps must be feasible by hand AND, later, by robotics.

### 1. Sequence rule in the planner (general)

`assembly_steps.disassemble`: when the scope is the main assembly and the horizontal planar frame holding its base
carries joins approached from BELOW (a screw driven upward), that frame is kept whole. It is taken off last, so it
goes on first, as a bench sub-assembly (it can be turned there), and is then set onto its feet. With no feet it is the
base unit.

**The new tree** (shelf; 31 one-member preload units not listed):

| unit | contents |
|---|---|
| main | feet, posts, joins between levels |
| main/frame-3 (new) | the bottom level, 37 bodies, with rung-1 |
| main/frame-2 | the middle level, 29 bodies |
| main/frame-1 | the top level, 33 bodies, with rungs 1-3 |

**The main assembly is never lifted** once on its feet: under-access steps on main went from 59 to 0.

### 2. The sideways retry

The 3 spans left hand-supported after the regroup:
- frame-3, 27 steps;
- frame-3, 8 steps;
- frame-1/rung-1, 1 step.

Each was retried with the access face turned sideways (down = +-x, +-y) and the whole build re-checked.
- **Chosen:** down = -x for all three. 0 hand-supported spans, every turn stable.
- One turn-over the frame pass wanted (`main/frame-1/666`, jig face up) is not stable (margin -2.9 mm). It is refused:
  never turn onto a face the work cannot stand on. That jig is hand-held, named.

### 3. Who holds what (`annotate_holds`)

Every step carries an executor block:

```
executor: {operation, holds: [{body or group, by}],
           hands: {operation, holding, total, feasible_one_person, basis},
           needs_fixture}
```

- **`by`** is one of gravity / fence / riser / jig / fastened / slot / hand.
- **Hands per operation** are stated settings, UNSOURCED (no human limit rows: G14):

| operation | hands |
|---|---|
| drive screw, place, slide, place / remove jig | 1 |
| turn, carry, lift or set down the work | 2 |

- **Rule:** more than 2 hands in total means "not feasible for one person" (two can do it). The step stays provisional
  with that named reason, never invalid.
- **Before (r12b) / after (r13):**
  - steps over 2 hands: 44 -> **0**;
  - by-hand holds: 229 -> 36;
  - needs a fixture: r12b work supported 180 + jig held on a face 49 -> r13 jig held on a downward / side face 36.

### 4. Shelf r13 (full B-rep re-proof)

- 838 steps; grades 38 valid / 800 provisional / 0 invalid.
- Below-plane instants 0; renderer script errors 0; replay 1961 / 0; orientation consistency 0; tools remaining 0.
- **Risers:** 9 spans (138 steps), all on kit blocks. Hand-supported: 0.
- **Kit:** 46 blocks in 5 sizes (36 x 20x20x30, 4 x 40x40x40, 2 x 20x20x40, 3 x 240x40x40, 1 x 40x120x40). Each kit
  body carries `size_basis` "stated setting, unsourced".
- **Jig held_by:** r12b 116 / 29 / 24 -> r13 103 / 42 / 24 (hand-held / turned / gravity).
  - The 103 hand-held are 67 bench combs (held while they check the nuts) and 36 fastening jigs.
