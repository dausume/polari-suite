# Assembly video and merge wrap-up: handoff (2026-11-30)

Stopping point agreed with Dustin after shelf run r13. Read this first; details are in the write-ups it points to.

## The two goals

- **A.** A watchable, physics-grounded, step-by-step assembly video of the shelf unit built from sub-assemblies.
  Purpose (Dustin): the steps must be feasible for a person to follow by hand, and grounded enough to hand over to
  robotics later. Every step is judged for an executor: what is held by what, how many hands, what needs a fixture.
- **B.** The mech branch can merge to main without breaking it.

## Where things are

| What | Where |
|---|---|
| Code (uncommitted) | `~/mech-app/framework`, branch `econ/mech-app-20261126` (pushed HEAD `7a56a185c`) |
| Write-ups (uncommitted) | `~/mech-suite`, branch `codex/mech-freecad-desktop` (pushed HEAD `623dae5`) |
| r13 motion script, meshes, check data | `~/opt/assembly-runs/shelf-unit-three-way-r13/`, `~/opt/assembly-runs/r13check/` |
| Videos kept (r9, r10b, r13) and r13 stills | `~/opt/assembly-runs/videos/` |
| Step engine write-up | `AI-Notes/evaluations/ASSEMBLY_STEP_PROOF_R1.md` (§13–§18 cover r8–r13) |
| Renderer write-up | `AI-Notes/evaluations/ASSEMBLY_ANIMATION_R1.md` |
| Merge audit | `AI-Notes/evaluations/MERGE_READINESS_AUDIT_R1.md`; patches in `~/opt/merge-audit/` |
| Jig research, physics gaps | `AI-Notes/plans/JIG_STRATEGIES_R1.md`, `AI-Notes/plans/PHYSICS_ENGINE_GAPS.md` |

Earlier runs (r3–r12b) lived in a session-temporary folder and are not kept. They can be regenerated from the code.

## State of goal A at r13

- 838 steps: 38 valid, 800 provisional, 0 invalid. Replay on the solid model: 1961 pairs, 0 failed.
- Tree: main (feet, posts, joins between levels) plus bench sub-assemblies frame-3 (bottom), frame-2, frame-1.
- Sub-assemblies are built resting on a bench plane, turned by lift / rotate / lower, carried into the parent. Nothing
  goes below the plane (the script writer refuses otherwise).
- The standing unit is never lifted; under-side work is done on the bench first (general planner rule).
- Jigs: one solid body each, rigid plate with straight fences and screw-head holes (10.5 mm), fit step before and remove
  step after the served step. No snap arms by default.
- Fasteners: generated M5 nut (7.5 across flats, 5.0 high), screws cut to x12.2 / x13.2 / x14.2, rebuilt T-nut. Rail
  and printed parts unchanged. Equivalent assembly `pa-shelf-unit@f8d1e55c0ac2~fv1`.
- Executor data per step: holds, hands needed (0 steps over two hands), needs-a-fixture list.
- Selftests: `mech_assembly_steps_selftest` 47/47, `mech_step_proof_selftest` 29/29, `mech_animation_selftest` 89/89,
  `mech_fastening_selftest` 49/49.

## Known faults in r13 (fix next)

1. Riser blocks pass through parts in 8 steps (up to 18.4 mm); list in `r13check/overlap.json`. The riser placement
   check missed them; the renderer's mesh test found them.
2. Playback too fast outside turns (x11–x21); a seven-phase carry takes 0.68 s.
3. 101 shots hide the bench to look from below (30–40 mm riser gap too low to see into).
4. 12 riser steps fail the framing check.
5. `held_by` (103 hand-held jig fits) and `executor.holds` (36 by hand) disagree: the 67 bench go/no-go jigs are missing
   from `executor`.
6. Phase names on cards are generic ("phase 1").

## Open items (not faults; unfinished)

- Fixtures to replace hand-held jigs: 36 fastening jigs on downward/side faces, 67 bench go/no-go checks. 16 bracket
  joins have no jig.
- The jig does not hold or verify the nut while the screw is driven (gap G8).
- Not proven: carry paths, turn sweeps, captive nut staying in its pocket during turns.
- Thread engagement passes at zero margin (5.0 against 5.0); no tolerance data held.
- Missing human push/lift limits (most provisional grades); fastening data (G6).
- Unsourced stated settings: thread formulas' standards, 0.5 mm floor allowance, 0.8 mm pocket wall, fence 1.6 x 3.0 mm,
  riser kit sizes, hands per operation, PLA x FDM minimum thread 5 mm (Dustin's estimate).
- Nut-height window is stored on the search result and generated nut, not per joint.
- Snap-fit jigs: contract designed (flex motion), not used.
- Modelling choice awaiting Dustin: in a stack of printed parts the largest minimum thread governs.

## Goal B

- All four audit fixes are applied in the working tree (manifests regenerated for mech, aquaponics, mathshapes with
  selftest lists kept). `moduleService.selftest_manifests` 23/25, the dev level.
- Three new mech selftests are deliberately not in the sweep list (animation, bullet, rotary: need Blender/pybullet).
- Awaiting Dustin's rulings: existing databases not getting the new material links (converge vs re-seed), rename of
  mech's `materials` page, about 25 custom API doors, two direct DB writes, undeclared module dependencies,
  `tools/mech_reference/grabcad_fetch.py` (recommended: remove), 46 MB of reference STEP files, sweep membership.
- No live boot or in-container selftest run has been done by the agents (none was attempted; this was not a restriction from Dustin, see the standing rules).

## Standing rules (unchanged)

- Commit and push only when Dustin asks; author "Dustin Etts" with the agent as Co-Authored-By only.
- Never relax an engineering check to get a passing result; change the parts or fasteners.
- Polari write rules: rows and Python seeded as analyses/solutions, no custom APIs, no direct DB access, nothing
  removed without a tested replacement. Structural FEM stays in materialsScience.
- B-rep is the proof; mesh is a pre-filter only.
- Never invent values, sources or URLs; name gaps. Only open-source, commercial-use licences; no pulled designs.
- Agents: do not handle things on the isle directly. The isle automates container handling and docker swarm, so do
  not conflict with it (leave `isle-*` containers, swarm services and their images to the isle's own tooling). Docker
  is otherwise allowed. (Corrected 2026-11-30: an earlier "no docker/`pol`" wording here was an agent's, not Dustin's.)
- Agents: no `pgrep` wait loops, do not touch `dev-mech` / `mech-central`.
