# Physics gaps in assembly-step evaluation, and the engines that would fill them (2026-11-29)

Source: spike `~/mech-suite/AI-Notes/evaluations/RIGID_BODY_ENGINE_SPIKE_R1.md` (scripts and outputs are in
`~/opt/physics-spike/`). Dustin, 2026-11-29: "I would not disregard adding more physics engines if they fill gaps
we need, just record the pieces of physics they fill as gaps so we can plan to add those engines later."

**The allowed set today.** It is Polari-native code plus engines already integrated and bound through no-code:

- The 1-DOF `mech.custom.motion_engine`, run as the analysis `mech-motion-run`.
- `fastening.tightening_run`.
- `mech-joint-fastening`.
- `mech-assembly-reactions` (rigid statics, judged by rank).
- `mech-panel-load-check` (closed form).
- scikit-fem 2-D elasticity, run as `mech-beam-fem-cross-check` and through EngineModelTemplates.
- FreeCAD as a geometry relay (`mech-freecad-compare`). It is never used for FEM.
- Blender for rendering only (`mech-render-*`).

**What each row means.**

- Each row below is a piece of physics the allowed set cannot produce for an assembly step.
- "Measured" means a run made in this spike on econ (Intel N95, 4 cores, 7.6 GB RAM, no GPU).
- Sizes: S is under 3 days, M is 1–2 weeks, L is more than 2 weeks.
- Priority is for the shelf-unit / cubby goal.
- Integrating an engine always means four pieces:
  - an engine wrapper on the worker or `remote.py` path, so it runs outside the framework process;
  - one AnalysisDefinition plus its `mech-run-*` SolutionDefinition;
  - a `requires.engines` entry in the manifest;
  - a hand-computed selftest against the closed form.

## The gaps

| # | missing physics | step kinds that hit it | handled today | candidate engine(s), licence | verified in the spike | integration in Polari terms | size | prio |
|---|---|---|---|---|---|---|---|---|
| G1 | **Multi-contact settling of non-convex parts.** A part released into a slot or onto a key finds its rest pose; several contacts act at once. | rest/stability of a placed part; panel capture; sub-assembly set down | Named gap. The B-rep path proof gives the pose, and a 1-DOF stop gives one contact. | **MuJoCo 4.0.1** (Apache-2.0): native mesh SDF (`geom type="sdf" mesh=`). **PyChrono 10.0.0** (BSD-3): NSC, triangle mesh, sphere-swept radius. | Groove test (8 mm block in a 10 mm U-groove; correct rest 14 mm, hull rest 24 mm). MuJoCo SDF: 13.93 mm, correct. MuJoCo plain mesh: 23.89 mm (hull, wrong). Chrono NSC with r = 0.05–0.1 mm, dynamic and fixed channel: 14.15–14.3 mm, correct. Chrono with r = 0: the block fell through. Chrono settle Fz = mg to 0.0 %. | MuJoCo wrapper: pip wheel, about 100 MB, no root. Analysis `mech-step-settle`: meshes from the FreeCAD export, output = poses and a settle verdict, mesh-graded. Selftest: the groove test plus the settle test. | M | medium (the video can use the proven pose meanwhile) |
| G2 | **Off-axis jamming or wedging during an insertion.** A beam approaching the key at an angle; two-point contact and the wedge angle. | slide-insert (beam onto key, panel into slot) | Cannot be expressed. The 1-DOF run is on-axis by construction. A closed-form jamming diagram (the drawer rule L/D against μ) is not built either. | The same engines as G1 (MuJoCo SDF, Chrono). The closed-form jam/wedge check (Whitney's peg-in-hole diagram) is Polari-native work. | Not run: time-boxed. Chrono's slot push gave 4.43 N against μN = 3.5 N (+27 %, std 2.15 N) at dt 1e-4, which shows that mesh-mesh sliding forces are noisy without tuning. | Do the closed-form jam check first, in `contact_forces` (S). An engine run would be an analysis over a perturbed approach angle. | S (closed form) / M (engine) | medium |
| G3 | **Tipping dynamics of a partial build.** The frame standing on its feet: tipping angle, overturning force, and what happens once it tips. | rest/stability; carry/set-down; loaded check | No support-polygon or overturning code exists. `mech-assembly-reactions` grounds the frame at one cube, not on floor contacts, and it refuses the closed frame as redundant (126 redundant degrees). | Quasi-static tipping margin: Polari-native (S). Dynamic tipping: MuJoCo or Chrono. | Glue arithmetic only: tip angle = atan((b/2)/h_com). | Native first: an analysis `mech-tip-margin` (support polygon from the floor-contact features, COM from the part B-reps). | S (native) / M (dynamic) | **high** (the "does it stand" claim) |
| G4 | **Impact between two free bodies with restitution.** Not a body hitting a stop on its own DOF. | carry/set-down onto another part; a dropped part | One body on its DOF hits a compliant Kelvin-Voigt stop (cft-6), for example set-down onto the floor. | MuJoCo or Chrono SMC. Chrono SMC at the real PLA E (3.5 GPa) needs dt of about 1e-6 s. | Polari's compliant stop matched v√(km) to −0.0015 % at dt 1e-4 and −0.00006 % at dt 1e-5. A Chrono SMC Hertz run at E 3.5 GPa with dt 1e-5 sent the block flying; with dt 1e-6 it took 4.9 s of wall time per 0.05 s simulated. | Low value for furniture assembly; leave it as a gap. | M | low |
| G5 | **Flexible-body contact.** Panel sag in the slot under load; a slot lip deflecting; snap-in. | panel capture; loaded check | Closed form in `mech-panel-load-check` (28 kg floor: deflection 0.720 mm against L/200 = 0.725 mm, passes at 0.993 utilisation). The cantilever closed form is in `contact_forces.snap_fit_cantilever`. | Contact added to scikit-fem (cft-9, materialsScience, ruling K-2). sfepy (BSD-3) is named for the remote msci worker, but that worker's source is not in this checkout. | scikit-fem plane elasticity ran through `call_analysis` inside the woven solution (180 × 30 mm PLA cantilever, 137.3 N: tip 52.25 mm at 8640 elements against Timoshenko 52.74 mm, −0.9 %). | cft-9 as already planned. A plate-bending element is also missing: today's FEM is plane 2-D only. | M–L | medium |
| G6 | **Thread-level contact.** Thread flank stresses, stripping in printed PLA, heat-set insert pull-out. | screw-fasten | `tightening_run` covers torque and preload against angle (3.610 N·m at 1000 N, matching the closed form exactly). Thread strip is a closed-form check and is blocked because the tapped material is missing. | None worth integrating. These values are measured (limit rows with a source), as the plan says. | — | Data rows (a strength_class, PLA shear and compressive strength per condition, insert pull-out), not an engine. | S (data) | **high** (fastening is graded invalid today) |
| G7 | **Creep relaxation of preload in PLA.** | screw-fasten; loaded check (long term) | Named gap (F4, dma-8). | No engine: it needs creep data, then a closed-form Norton/Findley model. | — | Data plus a closed-form relaxation in `fastening` (F4). | M (data) | medium |
| G8 | **Coupled multi-DOF rigid-body motion along a non-straight path.** A part carried by hand and rotated while it moves. | carry sub-assembly | Kinematic only (animation `timeline.py`). Required force uses the 1-DOF ghost drive along a straight path: lifting the cubby 50 mm, the ghost drive gave the peak lift force m(g + a). | A 6-DOF free body under a prescribed pose (inverse dynamics, F = m a, M = I α + ω × Iω) is a small Polari-native addition. MuJoCo and Chrono have it too. | — | Native: `mech-pose-inverse-dynamics` over the step's keyframes. | S | medium |
| G9 | **Chaining step runs into one physical timeline.** | every step | `run_polari` always starts at rest at the lower limit; `integrate()` accepts q0/v0 but no analysis passes them. The analyses chain inside a SolutionDefinition, but each run is separate. | Native. | Woven solution run (see the evaluation, §5). | Optional q0/v0 on `MechMotionCase`, plus a `step-timeline` builder that writes the per-step `simulated` block. | S | **high** |

## Not candidates for the contact gaps

| engine | licence | what the spike found |
|---|---|---|
| PyBullet 3.25 (conda-forge) | zlib | A static concave mesh works (`GEOM_FORCE_CONCAVE_TRIMESH`, rest 13.99 mm). A DYNAMIC concave mesh does not: the channel fell through the ground to −4.56 m. The default dynamic mesh behaves as its hull. So it cannot represent our moving non-convex parts. |
| Blender 3.6.23 rigid body (Bullet) | GPL-2-or-later | Groove test: rest on the floor when the channel is passive and the margin is 0.1 mm (14.1 / 14.2 mm). With the default margin at metre scale the block fell through. Active mesh against active mesh at metre scale with a 0.1 mm margin: fell through. In millimetre scene units both active-mesh runs came to rest on the groove floor (14.01 / 14.04 mm relative to the channel). It reports poses only: no contact forces in the Python API. Ruled out as the physics engine (Dustin: "rendering on blender primarily"). |
| PyChrono conda build | BSD-3 for Chrono itself | It drags in the NVIDIA CUDA runtime (NVIDIA EULA) and Intel MKL (Intel Simplified Software Licence), both proprietary but redistributable. The install is 5.5 GB and the machine has 6 GB free. A source build without the CUDA and MKL modules would avoid both. |

## Planned jig gaps G10 to G21 (2026-11-30, from JIG_STRATEGIES_R1.md; text only, planned items)

These come from the jig strategy research. They are used by id in the assembly steps' `gaps` from shelf r5 on. None
of them is built.

| id | gap | kind | size | priority |
|---|---|---|---|---|
| **G10** | Go/no-go seat-check proof: enumerate fault states per nut (shifted beyond the accept band, missing, wrong slot, reversed, inverted), place each, sweep the jig to its seat, require interference for every fault except those named undetectable; report the accept band. | native, geometry (existing worker ops) | S-M | **high** |
| **G11** | Locating-error stack for a located body: datum play, feature clearances, size variation of printed parts over the distance to the datum, thread lead-in capture; worst case and RSS. Needs a print-tolerance row for the PLA process (basis: a measured or cited IT grade). | native closed form + data | S + data | **high** |
| **G12** | Thermal mismatch term; PLA linear expansion coefficient not held. | data | S | low (jig and beam are both PLA) |
| **G13** | Thread-share torque on the nut and its reaction on the slot walls (couple over the nut's bearing length, wall pressure), and whether the nut's turn within its clearance loads the jig. | native closed form on `fastening` outputs + cft-5 | S | medium (blocked on G6 data) |
| **G14** | Driver axial push at thread start; hand push and grip limits. | data (public-domain ergonomic source to fetch; none fetched) | S | **high** (already a named gap on 143 steps) |
| **G15** | Sideways force of a screw tip or chamfered finger on a lead-in under axial push (inclined-plane statics with friction), and the sticking condition. | native closed form | S | medium |
| **G16** | Clamp requirement roll-up per jig (sum the disturbing loads per unconstrained direction, apply a stated factor) and clamp supply (snap-hook release force, friction clip, wedge self-lock, temporary screw preload). | native, over existing functions | S | **high** (needed to grade the primary jig) |
| **G17** | Jig stiffness and contact stress wired to jig bodies: finger deflection against the accept band; saddle give against the seat-check stand-off. | native, over existing functions | S | medium |
| **G18** | Wear of printed locating faces over n uses (Archard); K and H for printed PLA. | closed form + data | S + data | low |
| **G19** | Nut drop under the driver's push: with the nut on the slot floor, does the screw reach the thread, and is the stem still held by finger or peg? | native, geometry | S | **high** |
| **G20** | First-order form-closure test for a held body from its B-rep contact normals (rank / positive-span test on unilateral contact wrenches), with nuts and tools counted as bodies. | native | M | medium (the 0.5 mm sweep stands in for it) |
| **G21** | Holding force of a magnet on a captive steel nut through a PLA wall. | data or bought-part datasheet | S | low |
