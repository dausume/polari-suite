# MuJoCo integration plan (isle-core, 2026-12-21)

Assigned to isle-core by econ on Dustin's behalf (2026-12-21). pol-core keeps deployments and econ keeps motor and
engine categorisation. **Status: a plan only. Nothing is built.** The rulings it needs are listed in §6.

## 1. Why, and what it fills

The allowed set already gives "physics along the proven path" (RIGID_BODY_ENGINE_SPIKE_R1 §1). MuJoCo would fill the
gaps in PHYSICS_ENGINE_GAPS.md that need free multi-body contact:

| gap | what MuJoCo adds | shelving use | order |
|---|---|---|---|
| G1 settling | rest pose of a non-convex part released onto a key or into a slot (native mesh SDF) | panel capture; a shelf set on its rails; sub-assembly set down | first |
| G3 dynamic tipping | what happens after the tip angle is passed | the shelf unit pushed at the top | after the native `mech-tip-margin` (S, not built) |
| G2 jamming | off-axis insertion, two-point contact | beam onto key; panel into slot | after the closed-form jam check in `contact_forces` |
| G8 carried 6-DOF | inverse dynamics on a keyframed pose | carrying a sub-assembly | native first (S); MuJoCo only as a cross-check |
| G4 impact | free body onto free body | dropped part | stays a gap (low value) |
| W13 | contact forces → FEM loads | contact loads on members | after G1, through `MechLoadCase` like cft-8b |

Robot arms (SO-ARM-101/102, openarm MJCF) are a second track, after the worker exists. Their sources are on econ and
are not fetched; each licence must be re-read first.

## 2. Evidence carried from the spike (econ, 2026-11-29; R1 §8)

- MuJoCo 4.0.1: Apache-2.0 (read from the wheel's LICENSE). pip wheel of about 100 MB; runs headless; no GPU.
- Groove test (8 mm block in a 10 mm U-groove; floor rest 14 mm, convex-hull rest 24 mm):
  - plain `mesh` geom: 23.89 mm (the hull: wrong);
  - native `type="sdf" mesh=`: 13.93 mm (static) and 13.92 mm (both SDF): correct.
- So CONTACT_AND_FASTENING_PLAN K-3's "MuJoCo needs convex pieces" is out of date. The SDF route uses the real
  non-convex mesh, so it does not break the convex-hull ruling (subject to R-c).
- The spike scripts (`nonconvex_mujoco.py`) are on econ only. They are evidence, not code to copy unread.

## 3. Shape in Polari (no custom APIs, no Angular pages)

**mj-1 the worker `prf-mujoco-engines`** (polari-rf-node, beside prf-baybe-engines):
- `python:3.12-slim-bookworm` (glibc; the Alpine framework image does not carry it) + `mujoco==4.0.1` pinned, falcon,
  gunicorn. `GET /capability`, `GET /system-info`, `POST /settle` (later `/tip`, `/jam`).
- One fixed call per route; no arbitrary code and no arbitrary MJCF from the caller: the worker builds the MJCF
  itself from plain JSON (bodies, mesh bytes or mesh hashes, poses, joints, contact parameters). Sizes capped.
- The keep-alive stream from prf-baybe-engines (one space per interval) for runs over 60 s.
- `LICENSES.md` per wheel, read from the installed dist-info.

**mj-2 the seam `mech/custom/mujoco_engine.py`** (framework), the same ladder as `baybe_engine.py`:
1. `MUJOCO_ENGINES_URL` set → that worker, always (a declared worker never falls back);
2. `import mujoco` works → this process (host or scratch container);
3. the isle binding `mujoco`, then the topology's provider `mech.engines`;
4. otherwise a refusal naming the knob, the image and the provider module.
`mujoco_solve.py` is shared byte-for-byte between framework and worker (CONTRACT 1), as `baybe_solve.py` is.

**mj-3 the scene builder `mech/custom/mjcf_scene.py`** (pure, no mujoco import):
- Meshes: the per-variant STL that `assembly_motion` already writes (`meshes/<key>.stl`, FreeCAD tessellation of the
  B-rep), in mm, converted to m on the way in. Mass, COM and inertia from the B-rep (FreeCAD), never from the mesh.
- Each body: a free joint, or welded to the ground when the step says it is held. Joints from Polari joint rows
  (asi-2 / shelf_frame's joint list) become MJCF `weld`/`connect` equalities only when a step needs them held.
- Contact: geom `type="sdf"` from the mesh for every non-convex part; friction from the `MechContact` μ pair, or a
  refusal when the pair is missing (missing is unknown, never 0). Solver parameters (timestep, `solref`, `solimp`,
  margin) are stated knobs on the result, each with its basis.

**mj-4 the analysis `mech-step-settle`** (AnalysisDefinition + `mech-run-step-settle` SolutionDefinition, treeObject
wrapper, `requires.engines` entry in the manifest):
- In: an assembly, a step, the released body, its start pose, a load basis.
- Out: the rest pose, the settle verdict (`seated | rests-elsewhere | falls | not-settled`), contact normal forces at
  rest, and their sum against m g. Graded by mesh convergence (three tessellations) and timestep convergence.
- R-5 holds: mesh-based, it can say "settles" or "force needed", never "clear".
- It writes the optional `poses` block of the step's `simulated` record (R1 §7).

**mj-5 tipping and jamming** (`mech-step-tip`, `mech-step-jam`), each only after its native closed form exists and
agrees on the shared cases.

## 4. Gate (an engine must reproduce published examples before use)

Run in a scratch container first, then in the worker image, before any analysis uses it:
1. MuJoCo's own published model tests that ship with the wheel or repository (to be read and named before running).
2. Block on an incline: stays when tan θ < μ, slides with a = g (sin θ − μ cos θ) when tan θ > μ (closed form).
3. Box resting on a plane: sum of contact normal forces = m g to a stated tolerance.
4. The groove test, rebuilt from its description (rest 14 mm; the hull gives 24 mm), plain mesh against SDF.
5. Tipping of a box on a floor pushed at height h: the closed-form push b m g / (2 h) at the tip.
6. A real part: the cube key with a beam lowered onto it, rest pose against the B-rep path proof's pose.
Every number on the selftest is closed form or from the B-rep proof; MuJoCo's output is checked against them.

## 5. Order and size

| id | work | size | depends on |
|---|---|---|---|
| mj-0 | gate cases 1–5 in a scratch container (pip mujoco 4.0.1 inside it, never on the host) | S | — |
| mj-1 | worker image + service + LICENSES.md + keep-alive test | S | mj-0 |
| mj-2 | engine seam + ladder + refusal tests | S | mj-1 |
| mj-3 | MJCF scene builder from motion.json meshes + B-rep mass properties | M | — |
| mj-4 | `mech-step-settle` + selftest (gate 4 and 6) | M | mj-2, mj-3 |
| mj-5 | `mech-tip-margin` native (G3 static) then `mech-step-tip` | S + S | mj-4 |
| mj-6 | jam check closed form, then `mech-step-jam` | S + M | mj-4 |
| mj-7 | robot-arm MJCF import (URDF → MJCF) | M | mj-2, R-g |

## 6. Rulings and inputs needed from Dustin

- **R-c** (from R1): may MuJoCo's native mesh SDF be the representation of non-convex parts?
- **R-e**: priority against shelving. My proposal: mj-0 to mj-4 serve shelving directly (settling of a shelf or
  panel). Robot arms (mj-7) wait.
- **R-f**: the sample that connects MuJoCo with the FreeCAD API that Dustin mentioned: its link. FreeCAD stays
  geometry, assembly, kinematics, BOM and STEP only (his ruling); structural FEM stays in materialsScience.
- **R-g**: may the robot-arm sources on econ (`~/mech-app/incoming/robot-arms`) be copied to this machine, item by
  item after each licence is read?
- PLA-on-PLA μ is still absent (R1 R-b). Until a cited pair exists, settle runs that need it are refused or graded
  provisional with a stated test input.
