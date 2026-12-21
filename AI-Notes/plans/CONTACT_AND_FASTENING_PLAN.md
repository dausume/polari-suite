# Contact forces and fastening torque (cft) — sub-plan K of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

Status: **PLAN, building started 2026-11-28** (Dustin: "We should also build out the capability for simulating contact
forces and fastening torque"). Review R1 had left both as named gaps on an assembly step (R-4). This plan turns them
into checks.

Code anchors are in `~/mech-app/framework` at `6ca292fa6`, relative to `modules/`.

## 1. What exists

| thing | state | anchor |
|---|---|---|
| Tightening state on a joint | `MechJoint.preload_json` = `{torque_nm, clamp_n, basis}`. The field exists; only seeds write it and nothing computes or checks it. | `mech/objects/assembly/MechJoint.py:50-52` |
| Thread data | ISO 262 coarse pitch per size; screw variants carry `d`, `pitch`, `thread_length`. No property class (8.8, 12.9, A2-70), no proof load, no head bearing diameter check. | `mech/custom/catalog_import.py:140-163` |
| Thread engagement, clearance holes | Numbers only, no forces. | `mech/custom/fit_checks.py:117, 123, 400-517` |
| Friction pairs | `friction_json` on `MechMaterialOption`: `{counter_id: {mu_static, mu_kinetic, basis}}`, mostly textbook priors and plan knobs. | `mech/objects/material/MechMaterialOption.py:65-70` |
| Contact in motion | A `MechContact` row gives μ to the slide run. A joint limit is an inelastic hard stop (velocity → 0), with no stiffness and no impact force. Rotary runs refuse a contact row. | `mech/custom/motion_engine.py:13-14, 372`; `motion_runs.py:211-217, 386` |
| Reactions | One slide reports `normal`, `side_force`, `tip_moment_nm`. No assembly-wide joint reactions. | `mech/custom/motion_engine.py:290-291, 343-344` |
| FEM | scikit-fem 2-D elasticity. States "no contact". | `/materialsScience/engines/fem_engine.py:189, 236` |
| Geometry contact | One offline script checks a grub screw against an extrusion; its scope note says "no … preload". | `mech/custom/freecad/bracket_grub_contact.py:76` |
| Solvers on econ | numpy, scipy, scikit-fem are installed. Chrono, MuJoCo, PyBullet, trimesh, manifold3d and sfepy are not. | checked 2026-11-28 |

## 2. What "simulating" means here, in levels

Each level is useful by itself and has hand-checkable tests. The levels are ordered by value to the furniture proof
and by how sure the physics is. A result always says which level produced it.

**Fastening**

| level | answers | method |
|---|---|---|
| F1 torque ↔ preload | "Tighten to what torque, and what clamp force does that give?" | The standard metric-thread relation: T = F·(0.159·P + 0.577·μ_thread·d₂ + μ_head·D_m/2), with d₂ = d − 0.6495·P and D_m the mean head bearing diameter. The scatter of hand or tool tightening gives a minimum and a maximum preload. |
| F2 joint checks | "Does the joint survive that preload, and does the preload hold the load?" | Screw tension against proof stress (A_s = π/4·(d − 0.9382·P)²); thread stripping in the tapped part; crushing under the head; slip (μ·F_min against the shear load); separation (F_min against the external tension share, using screw and clamped-part stiffness). |
| F3 tightening run | "What does tightening look like over time?" | Torque against turn angle from snug: each turn advances one pitch and stretches the screw-and-part spring. This is the recorded motion a step animation replays, and it gives the number of turns. |
| F4 loss of preload | "Is it still tight next year?" | Embedding loss (a cited allowance) and, in plastic, creep relaxation. Creep data does not exist yet, so this grades invalid for `creep` until it does (dma-8). |

Printed plastic is the hard case, and the common one here: crushing under the head, thread stripping in a printed or
heat-set thread, and relaxation govern far below the screw's own strength. Heat-set insert pull-out and self-tapping
strip torque are measured values, not formulas. They are limit rows with a source, or a named gap.

**Contact**

| level | answers | method |
|---|---|---|
| C1 joint reactions | "How much force goes through each joint when the shelf is loaded?" | Free-body equilibrium of every part under gravity and the load case. Exact when the supports are statically determinate. Otherwise it needs part stiffness (C1b). |
| C1b shared reactions | The same, for redundant supports (a shelf on four brackets). | A 3-D frame model with beam stiffness. This is structural analysis, so it is an addition to materialsScience, not to mech (ruling of 2026-11-03). |
| C2 contact pressure | "Is the surface crushed where parts touch?" | Reaction ÷ real contact area, where the area is the touching faces of the B-rep solids (FreeCAD relay). Curved contacts (ball on race, roller on rail, pin in bore) use Hertz formulas. |
| C3 insertion force | "How hard do I push, and can a hand do it?" | Press fit: Lamé interference pressure × μ × area. Snap fit: cantilever deflection force and peak strain. Slide: μ·N. The fit's tolerance range gives a force range. It is compared with a capability limit (hand push, mallet, arbor press). |
| C4 stops and impacts | "What force hits the end stop when the drawer slams?" | A compliant stop in the motion engine (spring and damper in place of the instant stop). For no damping the peak is v·√(k·m). The existing hard stop stays the default. |
| C5 contact stress | "What is the stress in the slot lip under the T-nut?" | 2-D contact added to `fem_engine` (materialsScience), checked against the Hertz line-contact formula. |
| C6 bodies colliding over time | "Parts bouncing, sliding and settling under gravity, on real shapes." | A general multi-body contact engine. None is installed. See §5, K-3. |

## 3. Data this needs

| data | where it goes | state today |
|---|---|---|
| Screw property class and proof stress | on the fastener variant (`strength_class`), values from ISO 898-1 (steel) and ISO 3506-1 (stainless), cited | absent; unknown class → the check grades provisional and assumes nothing |
| Thread and head friction | friction rows per pair and lubrication state | priors only; uncited → provisional |
| Tightening scatter | a `force-torque` limit row on the tool's capability (torque driver range and accuracy; "hex key by hand" with a wide stated range) | absent; uses dma-3 limit rows |
| Compressive and shear strength of the clamped and tapped material, per printed condition | core material values | yield exists for metals; printed plastics are thin (dma-8) |
| Insert pull-out, self-tapping strip torque | limit rows with a source | absent → named gap |
| Hand force limits | a capability `hand-assembly` with cited ergonomic limits | absent |
| Stop stiffness | derived (Hertz or part stiffness) or a stated knob | absent |

The rule is the one materials coverage already uses: a missing value is a named gap, an uncited one makes the result
provisional, and nothing is filled in silently.

## 4. Slices

Each slice is rows + Python wrapped as an analysis + a hand-computed selftest. No custom API, no direct DB writes.

| slice | builds | needs | test |
|---|---|---|---|
| **cft-1** fastening engine (F1, F2, F3) | `mech/custom/fastening.py`: pure functions for torque ↔ preload, stress area, screw and frustum stiffness, the five joint checks, and the torque-angle run | nothing | M5 × 0.8, μ = 0.14 both, D_m stated: T for a stated F equals the hand sum of the three terms; A_s(M3) = 5.03 mm², A_s(M5) = 14.2 mm²; zero friction leaves only the pitch term F·P/2π; slip and separation margins by hand for one joint; the turn count equals engaged length ÷ pitch |
| **cft-2** fastening on joints | analysis `mech-joint-fastening`: reads a `MechJoint`, its fastener variants, the clamped stack and materials; writes the recommended torque and resulting clamp range into `preload_json`; grades with the coverage words; `strength_class` on fastener variants with cited table values | cft-1; dma-2, dma-3 for tool limits | a seeded corner joint gives a torque and names every provisional input; a joint with an unknown screw class grades provisional and says why; a printed part under an M5 head at the steel-rated torque fails "crushing under head", naming both numbers |
| **cft-3** insertion forces and Hertz (C2 formulas, C3) | `mech/custom/contact_forces.py`: press fit, snap fit, sliding insertion, Hertz sphere-on-flat and cylinder-on-flat | nothing | each against its textbook formula with the arithmetic in the check; zero interference gives zero force; the force range widens with the tolerance range |
| **cft-4** joint reactions (C1) | analysis `mech-assembly-reactions`: equilibrium of each part; refuses a redundant support set by name | dma-2 | a beam on two supports with a point load at a third of the span gives 2W/3 and W/3; a cantilever gives the wall force and moment; a four-bracket shelf refuses and names the redundancy |
| **cft-5** contact area and pressure (C2) | contact faces from the B-rep through the FreeCAD relay; mean pressure against the material's limit | cft-4; asi-2 relay | a 20 × 20 mm block on a plate reports 400 mm² and W/400; two parts 0.1 mm apart report no contact |
| **cft-6** compliant stops (C4) | optional stop stiffness and damping in `motion_engine`; peak stop force in the run summary | dma-7 landed | a mass m at speed v into a spring k peaks at v·√(k·m) within the step error; with no stiffness given the result is identical to today's (motion selftest stays 41/41) |
| **cft-7** step checks | the assembly-step proof (asi-2) gains two checks: insertion force within the step's tool capability, and fastening passes. The step sheet shows the torque, the tool and the turn count | cft-2, cft-3, asi-2 | a step whose press fit needs more than the hand limit fails naming the force and the limit; a step with a provisional torque is shown as provisional, not as proven |
| **cft-8** shared reactions (C1b) | a 3-D frame solver in materialsScience; `mech-assembly-reactions` uses it for redundant supports | cft-4; K-2 | a propped cantilever gives 5wL/8 and 3wL/8; the symmetric four-bracket shelf gives W/4 each |
| **cft-9** FEM contact (C5) | 2-D frictionless contact in `fem_engine` | K-2 | cylinder on flat matches the Hertz half-width and peak pressure within a stated tolerance at a stated mesh |
| **cft-10** engine spike (C6) | a written answer and one benchmark: Project Chrono on real part meshes | K-3 | a block sliding down a slope stops or slides according to μ against tan θ; a recorded yes or no |

Order: cft-1 and cft-3 now (they depend on nothing). cft-2 and cft-4 after dma-2 and dma-3. cft-6 after dma-7.
cft-5 and cft-7 with asi-2. cft-8 before pfp-3 (the spliced shelf is a redundant structure). cft-9 and cft-10 last.

**cft-8 built 2026-12-20 (isle-core, at Dustin's word "furniture assembly solving is critical").**
`materialsScience/engines/frame_engine.py` is a 3-D frame solver of our own (numpy): Euler-Bernoulli beams, rigid
offsets, and joints as exact Lagrange constraints on the axes each joint transmits in its own frame. Pynite was the
first choice; it cannot express a joint between two parts that releases axes in a tilted frame, nor an offset from a
member line to a joint face, so it is the independent check instead (agreement on three 3-D frames to ~1e-10). The
proofs gate every result: AWC Design Aid No. 6 Figures 1, 15, 23, 29 (18 printed values), the symmetric four-support
frame (W/4), a determinate frame unchanged by stiffness, and a rigid offset. Two refusals: rigid redundancy (the share
would depend on joint stiffness that no row holds) and mechanism. `mech-assembly-reactions` takes `stiffness_json`
(a members model or "rigid" per free body) and returns verdict `shared`. Selftests: materialsScience
`selftest_frame_engine` 29/29 with Pynite, mech `mech_shared_reactions_selftest` 29/29 (the shelf W/4; a front-edge
load against statics; the propped cantilever 3wl/8, 5wl/8, wl^2/8 through mech), cft-4 unchanged 42/42.
Next (cft-8b): build the stiffness model of the generated shelf unit from rows (extrusion sections, E in the printed
condition), so pfp-3's post loads become solved instead of the stated quarter share. Open for it: the torsion constant
J and shear modulus G of a slotted printed extrusion are not held.

**cft-8b built 2026-12-20 (isle-core, framework cca9dd86).** `mech.custom.shelf_frame` builds the shelf unit's
stiffness model from its rows. Posts, rails and joists are members, using the integrator section and the core E in
their printed condition. Cubes, brackets, plates, tiles and feet are rigid. The unit stands on the floor through the new
`supports_json`:

- bracket corner: the four posts;
- three-way: the corner feet;
- three-way without feet: refused, per asi-2.

The ruled 10 kg per shelf beam goes in as line loads. GJ is not held, so the frame is solved at both ends of a declared
bracket: G = E/2 with J = ixx + iyy, and that divided by 1000. The larger demand is used.

`mech-assembly-reactions` gained:

- `supports_json`;
- line loads (point_json `to`);
- `rest_as_contact`;
- `member_forces`;
- joint groups: load shared through rigid parts only is flagged not unique, with the group resultant given.

The frame engine now substitutes rigid links exactly, assembles sparse, and has `redundant='combine'`. It still
refuses when a ground joint is among the dependent ones.

Results (pfp-3 `shelf_checks` now uses them; the quarter rule is kept beside):

- bracket unit: 245.05 N per post, equal to the quarter rule by symmetry;
- three-way with feet: 164.38 N per post, against the quarter rule's 244.65 N, because the bottom level goes straight
  to the feet;
- floor friction the pinned frame needs: 0.20 to 0.92 across the GJ bracket (open check);
- post bending from frame action: open, no beam-column check.

Selftests:

- frame engine 33/33 with Pynite;
- shared reactions 42/42;
- reactions 42/42;
- shelf 45/45;
- `mech_shelf_frame_selftest` 18/18 (statics identities that hold whatever the stiffness).

Open: splices are continuous in the frame model. Fastening still takes the simple end reaction (cft-8c: feed it the
solved joint and group forces). Pattern loading is not run. No friction coefficient for a foot on a floor is held.

**cft-8c built 2026-12-21 (isle-core).** The fastening checks in `shelf_checks` now take the solved joint loads
(`shelf_frame.joint_loads`) instead of the end reaction R = w L / 2:

- Each joint's shear and tension are read in its own frame (z = the screw axis) and enveloped over the GJ bracket.
- For each fastened kind, two joints go to `mech-joint-fastening`: the one with the largest shear and the one with the
  largest tension. The kinds are bracket post leg, bracket rail leg, cube screw, plate and tile.
- A joint in a redundant group has no load of its own; a self-equilibrated part can be added to any split. Two things
  are fixed instead:
  - The frame engine now gives the resultant of a group's joints on one node, when every other joint on that node is
    unique. For example, a bracket's two post screws: the bracket's own equilibrium fixes it.
  - From that resultant comes a PROVEN LOWER BOUND: n joints adding up to F include one carrying at least |F| / n.
    Shear and tension get the same bound when the joints share an axis.
  - A check at a lower bound can fail for real; its pass proves nothing.
- The old "each screw carries at most the group resultant" note was wrong and has been removed.
- When the frame is not solved (three-way without feet), the old rule stays, labelled an ASSUMPTION.

Results:

- three-way with feet: 284 fastened joints, 220 solved and 64 with a group lower bound; none undetermined.
- largest solved screw loads:
  - plate: 261.7 N shear;
  - tile: 196.8 N shear;
  - plate seam: 108.1 N tension.

Every fastening grade is still invalid. The missing data:
- the clamped-part stack and hole;
- the instance materials;
- the steel/PLA friction;
- PLA strengths;
- the screw class (K-4).

Open:
- a bolt-group split (the elastic method), so screws in a group get their own loads;
- prying (joint bending to screw tension);
- the data above.

## 5. Decisions

Dustin said "go with your recommendations" on 2026-11-28, so these proceed as recommended unless he says otherwise.

| id | decision | recommendation |
|---|---|---|
| **K-1** | Do the new checks gate a step's "proven" grade? | Yes, from the slice that adds each one (cft-7). Until then the step shows the item as a named gap, as R-4 said. A provisional input gives a provisional step, never a silent pass. |
| **K-2** | Where do the frame solver (cft-8) and FEM contact (cft-9) live? | In materialsScience, with mech calling them by name, following the 2026-11-03 ruling that structural analysis stays there. |
| **K-3** | A general multi-body contact engine (C6)? | Spike it last. Project Chrono (BSD-3) is the candidate because it handles non-convex triangle meshes without hulls. It works on meshes, so under R-5 its forces are graded by mesh convergence and it never gives the "clear" verdict. MuJoCo and PyBullet need convex pieces, which the 2026-11-28 ruling forbids. It would run on the worker, not in the framework process. |
| **K-4** | Screws of unknown property class (kit hardware)? | Grade provisional and compute against the lowest class the standard allows for that product, stated on the result. |
| **K-5** | Hand-tightened screws with no torque tool? | Allowed, shown as "uncontrolled torque" with the wide scatter range, and a torque driver suggested as a capability that would tighten the range. |

## 6. Limits to state on every result

- F1 depends on friction more than on anything else. With priors for μ, the preload is known to roughly ±30 %; the
  result says so until friction is cited or measured.
- C1 treats parts as rigid. C2 gives a mean pressure, not a peak. Peaks need C5.
- C3 for printed parts depends on the printed dimension, so it is a range from the machine's tolerance rows.
- None of these is validated against a physical build until Dustin assembles the cubby (asi-4) and the measured
  torques and push forces are recorded beside the predictions.
