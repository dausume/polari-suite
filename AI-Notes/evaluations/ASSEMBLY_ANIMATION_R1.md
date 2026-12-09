# Assembly animation R1 (2026-11-29)

What it is: a generator that turns a motion script (`assembly-motion/1`, written by the step / proof engine) into
watchable H.264 videos of the assembly being built step by step, one video per node of the assembly tree, plus a
function that joins any selection of those videos into one. The videos replay the recorded motion; they say so on
screen. Proofs stay in the proof records (B-rep); meshes are display only.

Code: `modules/mech/custom/animation/` (framework, branch `econ/mech-app-20261126`, uncommitted).
Analyses (seeded by `mech/mech_animation_seed.py`, appended in `mech_motion_seed.mech_seed_pairs()`):
`mech-assembly-motion-validate`, `mech-assembly-animation-plan`, `mech-assembly-animation`,
`mech-assembly-video-aggregate`. Selftest: `PYTHONPATH=.:modules python3 -m mech.mech_animation_selftest`.

## What is produced

```
<out>/store/{meshes,assets,jobs,results}/   content-addressed, shared by every run and host
<out>/<assembly>@<rev12>/index.json          the tree (nodes, parents, children, copies, steps, DFS order)
<out>/<assembly>@<rev12>/node.json video.mp4 segments/ stills/      root node
<out>/<assembly>@<rev12>/children/<sub>/...                         one per sub-assembly, recursively
```

Each node video = title card (assembly, node, revision, script date, node grade, step counts, "replay" statement)
+ roll-call of its parts (grouped by variant with count, material, mass; child sub-assemblies as one piece "x N")
+ one segment per step + summary card. A sub-assembly's directory holds only its own build; its parent shows it
carried in as one piece. Segments are joined by stream copy (no re-encode), so any selection can be aggregated.

Per step the panel (the right 30% of the frame, never over the model) is a short, large-type card readable at
playback speed: the "REPLAY ... physics along the proven path" line, node name, step n of N, step title, the grade
banner in words, a symbol and colour (PROVEN / PROVISIONAL: unverified path / FAILED / NOT REACHED), ONE line with
the reason (the failing check with its value and limit, or the weakest physics input with its credibility), the
parts moved, at most three key physics numbers (3 significant figures, with units), a count of physics gaps, and
any speed-up or cut-away note. Every check, value, input and gap in full stays in `node.json` / `timeline.json`
(and the old dense panel is still available as setting `detail='full'`). Script-contract errors (e.g. a 7.2-turn
screw that ends at its start orientation) are kept in `node.json` (`script_errors`), not shown on screen. A failed
step flashes the part at its start pose and never moves it to the final pose.

The summary card is plain sentences: step counts by grade, failures grouped by reason with a count, the value
range and one example step, named physics gaps with the number of steps each, the script's grade for the
finished assembly, and the inputs graded invalid by their source. It continues on a second card rather than cut off.

## How to run

```
cd ~/mech-app/framework
PYTHONPATH=.:modules python3 -c "
from mech.custom.animation import analyses
print(analyses.assembly_animation(None, script='.../motion.json', out='/path/outside/repo', preset='standard', workers=2))"
# one video of any selection:
#   analyses.video_aggregate(None, index='<out>/<asm>@<rev>/index.json', out='x.mp4', states='failed')
```

Presets: `draft` (960x540, 12 fps, FXAA, CRF LOW=26, max 120 s per node), `standard` (1280x720, 15 fps, 8x AA,
CRF LOW=26, 180 s), `final` (1920x1080, 24 fps, 16x AA, CRF MEDIUM=23, 240 s). All x264 preset GOOD, no B-frames,
a keyframe at every segment start and every 10 s.

## Camera (automatic, with a checked guarantee)

Every step gets a focal shot (A); every node starts with a roll-call (B). No per-assembly tuning; the rule constants
are in `director.py` and printed into each `node.json`.

- **Focal shot (A).** Focal region = the moving parts' bounding boxes on every frame of the move, the clipped
  neighbourhood of the parts they meet (35% of their size around the end pose), grown to at least 3x the moving
  part and 25% of the placed scene, at most 8x the part (so a screw is shown where it goes). View direction: 48 candidates (azimuth every 30 deg,
  elevation 15/35/55 and -35 for parts driven upward); a candidate within 25 deg of the motion axis is excluded; each is scored by how many sampled
  surface points of the moving parts (5 times along the path) have a clear ray to the camera through the placed
  parts' display meshes (points inside a placed part's box, e.g. a screw in its hole, are not counted as hidden);
  ties go to the approach side of an insertion, then the previous shot, then a three-quarter front view. Below 70%
  visibility the blocking parts are cut away (hidden for that step, named on the panel). Distance: closed form, the
  smallest that keeps the focal box inside the safe area (84% of the half-frame).
- **Guarantee, tested on every rendered frame of the move and hold**: every moving part's box corners inside the
  safe area; focal region spans >= 30% of the frame; smallest moving part >= 12 px (a step that carries a large piece with small screws can fail this: the screws
  are then named and counted on the panel, and the shot is flagged); visibility >= 70% after any cut-away.
  A failing shot is widened once to the whole visible node and, if it still fails, is flagged on the panel
  ("FRAMING GUARANTEE NOT MET") and in `node.json`, not silently rendered.
- **Roll-call (B).** The node's parts laid out by variant (up to 5 copies shown, the count printed), child
  sub-assemblies as one piece; establishing view, then the camera moves to each group while the panel lists it.
  A variant already called in an earlier node gets a shorter dwell.
- **Wide still shot** for fast-forwarded steps (played at x2.5 or faster: repeats and nodes squeezed into their
  length limit): one camera per node framing the whole node and every fast step's moving parts at start and end. No
  cuts between fast steps, which is what keeps a fast-forwarded stretch small. Same guarantee except the 12 px
  minimum part size (fast parts are named and counted on the card); if the moving parts are under 70% visible from
  it, the step gets its own focal shot instead.
- Camera moves only between shots (smooth within the 0.6 s appear phase if the change is <= 60 deg and <= 3x zoom,
  else a cut) and in the roll-call; it holds still during every action, which is what keeps the files small.

## Blender 3.6 on this machine

Only `~/opt/blender-3.6.23-linux-x64/blender` is used (`/usr/bin/blender` 3.0.1 is not). Measured here, headless
(`-b --factory-startup`), on a 4-core machine that other jobs kept at load 10-12 throughout:

- Workbench, EEVEE and Cycles CPU all render headless (640x360 probe: 0.15 / 0.33 / 2.7 s per frame; EEVEE did not
  need Xvfb). Workbench is used: flat, noise-free, deterministic, and cheapest.
- The bundled ffmpeg writes H.264 MP4 (yuv420p) headless. No system ffmpeg / ffprobe exists, so MP4 checking and
  joining are done by a small pure-Python MP4 reader/remuxer (`mp4.py`: stream copy, moov first = faststart).
- What had to be worked around on 3.6: `bpy.ops.render.render(scene=X)` takes the frame number from the *context*
  scene, so the compositing scene must be the context scene (else every still was frame 1); the muxer writes the
  wall-clock date into the `©day` tag (patched to a fixed date so one job gives the same bytes on any host); the
  `btrt` bitrate box differs per segment (ignored when checking that segments share one encoding). STL is read with
  numpy inside the job, so neither `import_mesh.stl` (3.x only) nor `wm.stl_import` (4.x only) is needed.
- Determinism: the same job rendered twice in separate processes and directories ("two hosts") gives byte-identical
  frames and byte-identical segment files (selftest).

## Limits

- Rendering is Workbench (flat studio light, object colours, outline). Colours come from the core material's
  appearance section; materials without one (PLA, PETG today) get a named neutral display colour by role.
- The motion is the script's ideal path at constant speed (or the script's `simulated` samples when a step has them:
  `{"samples":[{"t_s","body","pos","rot"}], <other numeric keys shown as "Simulated ...">}`, a shape I chose; the
  contract does not define it yet).
- Rotation pivots are solved from the two poses; for whole turns the axis is taken through the body origin (the
  contract has no axis point). "Front" is taken as -Y (the contract has no front direction).
- No interactive viewer was built (lowest priority). Each node directory carries `timeline.json` (the exact keys the
  video was rendered from) for the existing three.js stack in `~/mech-app/frontend` (sim-space renderer and scrubber).
- pfp-6 page: needs a way to serve files from the output folder (pol-file-store or a static route), and a table of
  RenderSession / RenderRecordingJob rows per node (written by `mech-assembly-animation`) with the video link, grade
  and the shot guarantee results from `plan_json`.

## Render jobs and distribution

One job per segment (title card, roll-call, each step, summary card), described entirely by `job.json`
(`assembly-render-job/1`: size, fps, frame count, render and encode settings, meshes by sha256, bodies, palette,
per-frame camera and changed body states, overlay PNGs by sha256, stills, renderer sha256); job id = sha256 of the
spec. Inputs live in the content-addressed store; the result (`segment.mp4`, stills, `result.json` with file hashes
and timings) is verified against those hashes before it is accepted. A job already rendered anywhere is not
rendered again; a node whose ordered job ids are unchanged is not rebuilt.

`executor.py` defines the executor interface (`capabilities`, `dispatch`, `poll`, `fetch`, plus `verify` and the
retrying driver `run_jobs`) with one implementation, `LocalExecutor` (N Blender processes on this machine). A cluster
executor is a second implementation of the same calls. What the existing remote-engine paths lack for it:
`materialsScience/engines/remote.py` posts JSON to one msci worker and returns JSON (no files, no async poll);
`board/custom/engine_run.py` already carries input and output files (`files_b64`) through the engines ladder
(env knob, local binary, provider binding / topology) but has no Blender engine family, no file hashes, no retry or
queue. The missing pieces are: a `blender` engine family on that ladder (a worker with Blender 3.6+ and
`blender_job.py`), content-addressed file transfer (send `job.json` + the named meshes/assets, return `segment.mp4`,
stills and `result.json`), and an asynchronous poll. The hash checks and retries are already in `run_jobs`. No
transport was built and no other machine was touched; "two hosts" were simulated as separate work directories.

## Reuse of existing code

| Capability | Existing code | Decision |
|---|---|---|
| Blender as an external engine (subprocess, JSON job, JSON result, hash cache) | `visualization/blender_worker.py` | pattern followed (`executor.py`, `blender_job.py`); the class itself is bound to `derive_display_level.py` and package `model.json` |
| Staged assembly scenes, keyed visibility, Workbench | `blender/staged_assembly_demo.py`, `build_stages.py` | not reused: bound to the Voron package / stage contracts, fixed orthographic camera; its Workbench choice kept |
| H.264 encoding in Blender 3.6 | `render_slot_loading.py`, `build_loose.py`, `prescribed_rail_demo.py` | settings reused, extended (no B-frames, GOP, threads, fixed date) |
| STL import | `build_scenes.import_beam`, `build_chassis.mesh` (operator, version split) | replaced by a numpy reader inside the job (same on 3.6 and 4.x, hash checked) |
| Captions / labels | `display_labels.label`, `engineering_display.caption` (text in the 3-D scene) | not used: a panel beside the view never covers the model and needs no fonts on render hosts |
| Display LOD | `derive_display_level.py` (Blender decimate, package-bound) | new numpy vertex-clustering LOD (`meshes.cluster_decimate`, error <= 7.2% of the part's longest side) chosen per segment when a part stays under 48 px |
| Recording driver contract | `visualization/engine.py execute_recording` | not used: per-frame begin/advance/render callbacks behind a benchmark gate; rendering is batched per segment. Its rows are reused |
| Rows | `RenderSourceModel`, `RenderSession`, `RenderRecordingJob`, `RenderPartAsset` | reused, no new classes |
| Rigid merging flags | `RenderAggregationPolicy` rigid-material, `RenderPartAsset.transform_group/visibility_group/grouping_certified` | set from the script's finished sub-assemblies |
| Rigid groups | `dof_solver` | not used here: the script already names sub-assemblies; `dof_solver` needs the assembly rows |
| Screw kinematics | `chassis/process.screw_motion` | same rule (advance = turns x pitch, right-hand positive), taken from the script's numbers |
| Video conversion / VideoAsset | `modules/video` | not used: needs a system ffmpeg, absent here |
| Interactive 3-D | `~/mech-app/frontend` three.js sim-space renderer + scrubber | not wired; each node writes `timeline.json` for it |

## Keeping render time and file size down

- Instancing: one Blender mesh per variant (or LOD level), shared by every body using it; a job loads only the
  meshes of the bodies visible in its segment.
- LOD: a body that stays under 48 px across in a segment uses a vertex-clustered display mesh (12 cells on its
  longest side; every vertex moves at most 7.2% of that side). Full display mesh otherwise (focal shots).
- Frame economy: a 3-D frame identical to the previous one (holds, cards, static roll-call dwell) is not rendered
  again; only the moving bodies' states are sent per frame. Repeated identical steps play at 4x (the panel says so);
  a node longer than its preset limit (180 s standard) is played faster as a whole, and says so.
- Short steps share a segment: every segment starts with a full keyframe (about 80-100 KB at 720p with the panel),
  which dominated 1-second steps (first shelf run: 251 one-step segments = 26 MB of a 28 MB main video). Steps
  shorter than 3 s are grouped up to 10 s / 24 steps per segment; the panel still changes per step. Aggregating a
  selection takes a whole group when any of its steps is selected and lists the other steps as `extra_steps`.
- Identical sub-assemblies (same `hash` in the script) are rendered once: the first one built gets the video, the
  others are listed under `same_as` in `index.json` and appear in their parent's roll-call as "N x sub-assembly".
- Encoding: x264 'GOOD' at CRF 26 (LOW). Measured on one cubby step / the roll-call: CRF 23 82 KB / 816 KB,
  CRF 26 46 KB / 529 KB, CRF 29 35 KB / 382 KB; x264 'REALTIME' was 2.5x larger and no faster. A still camera
  during each action is what makes steps cheap; the roll-call (moving camera) is the most expensive segment.
- Parallel jobs: fixture at 1280x720/24, 1 / 2 / 3 workers: 156 / 96 / 87 s wall (1.6x / 1.8x), 535 MiB peak per
  worker, on 4 cores already at load 10-12 from other work.

## Contract notes (assembly-motion/1)

Missing or ambiguous, handled as stated (not silently extended):
- No axis point for `rotate` / `screw`: the pivot is solved from the two poses; for whole turns it is taken through
  the body origin.
- No "front" direction (only up/down): -Y is taken as the front for the default three-quarter view.
- `subassemblies[].instances`: whether the list includes the sub-assembly itself is not stated; copies are counted
  as 1 + the other ids.
- `simulated`: the shape now written by the step engine (`t_s`, `s`, `peak`, `label`, `grade`, `settle`, `gaps`,
  `provisional_inputs`, ...) is used as: `t_s` / `s` drive the body's progress along the proven path; label, grade,
  peaks, settle verdict and provisional inputs are printed; sample arrays are not printed.
- Physics inputs (`inputs` on checks / `simulated` / proof, each with `credibility` = valid / provisional / invalid
  and `basis` = cited / knob / derived ...): the weakest per step is printed ("Weakest input: mu_thread
  (mech-joint-fastening), invalid (knob)"): lowest credibility first, then weakest basis (measured > vendor > cited >
  derived > estimated > knob > prior > stand-in > undetermined); the summary card lists every input with its level
  and how many steps use it. Values are not printed there.
- `revision` stayed the same while the cubby script was overwritten with new proofs and a new sub-assembly tree;
  outputs are keyed by content hashes, so this did no harm, but the revision does not identify a script version.

What the real scripts carried that the checks flag (kept in `node.json` `script_errors`, not on screen: these are
script-contract issues for the step engine to fix, not assembly errors):
- every screw motion turns a non-whole number of turns (e.g. 7.2) but ends at its start orientation
  (`rotation-mismatch`, 72 deg; 180 deg for some shelf screws): for a rotationally symmetric screw the contract
  should either state the end orientation the turns imply or mark the body as symmetric about its axis. Played as
  the stated turns, ending at the script's end pose.
- shelf unit: 284 rotation-mismatch, 114 bodies whose last motion does not end at their final pose
  (`end-not-final`, mostly the bodies of failed / not-reached steps), 8 `chain-break`.
- Gaps arrive as structured objects (`{id, physics, handled_as, needs_engine_kind, steps}`); printed as
  "G6: physics: ...; handled as: ...".

## Measured runs (standard preset after the watchability pass: 1280x720, 20 fps, compact card, wide still camera
## for fast-forwarded steps; 3 workers, niced, on 4 cores already at load 10-16 from other work)

| | cubby r2 (49 bodies, 55 steps, 0 invalid) | shelf unit r1 final script (863 bodies, 335 steps) |
|---|---|---|
| nodes rendered / identical sub-assemblies reused | 7 / 0 | 20 / 18 (19 distinct hashes) |
| render jobs | 76 | 173 |
| planning + render wall time | 460 s (render 446 s) | 1190 s (render 1064 s) |
| whole-assembly video | 6 min 48 s, **4.74 MB** (target 5 MB), 93 kbps | 18 min 42 s, **15.8 MB** (target 25 MB), 112 kbps |
| largest node | main 3 min 28 s | main 4 min 38 s, 6.6 MB (was 22.2 MB) |
| shots meeting the framing guarantee | 55 of 55 | 277 of 299 (170 of them wide still shots); 22 flagged |

Before this pass (24 fps, dense panel, a focal cut on every step) the same scripts gave 8.0 MB and 37.2 MB. What
did it: the compact card (fewer, larger glyphs; the cubby fell from 8.0 to 5.1 MB at 24 fps), 20 fps (5.1 to 4.7 MB),
and the wide still camera for fast-forwarded steps (the shelf main node from 22.2 to 6.6 MB). CRF stays 26: a
frame decoded back from the cubby video shows the card text sharp at 720p, so there was no need to go to CRF 29.

Shelf r2 (867 bodies, 339 steps; not rendered, pending the nut-check ruling): planned against the shelf store in
1 min 44 s: 163 jobs, of which 13 are already rendered (r2 changes timings and grades through most of the script,
so most segments differ); 23,289 of 24,457 frames to render, about 17-20 min on this machine with 3 workers.

Cost model fitted on the earlier shelf jobs (359 jobs, 23k frames): 3-D render s = 0.92 + unique frames x (0.215 +
0.78 x million triangles in view); encode s = 0.48 + 0.163 x frames; plus about 1 s Blender start per job. A job
carries only the bodies in view, so render time grows with what is on screen. An assembly 5x the shelf unit would
be about 5x the job-seconds: roughly 1.5 h here with 3 workers (estimate). The draft preset (960x540, 12 fps,
FXAA) is about 3x faster.

## Contract notes (assembly-motion/1)

Missing or ambiguous, handled as stated (not silently extended):
- No axis point for `rotate` / `screw`: the pivot is solved from the two poses; for whole turns it is taken through
  the body origin.
- No "front" direction (only up/down): -Y is taken as the front for the default three-quarter view.
- `subassemblies[].instances`: whether the list includes the sub-assembly itself is not stated; copies are counted
  as 1 + the other ids.
- `simulated`: the shape now written by the step engine (`t_s`, `s`, `peak`, `label`, `grade`, `settle`, `gaps`,
  `provisional_inputs`, ...) is used as: `t_s` / `s` drive the body's progress along the proven path; label, grade,
  peaks, settle verdict and provisional inputs are printed; sample arrays are not printed.
- Physics inputs (`inputs` on checks / `simulated` / proof, each with `credibility` = valid / provisional / invalid
  and `basis` = cited / knob / derived ...): the weakest per step is printed ("Weakest input: mu_thread
  (mech-joint-fastening), invalid (knob)"): lowest credibility first, then weakest basis (measured > vendor > cited >
  derived > estimated > knob > prior > stand-in > undetermined); the summary card lists every input with its level
  and how many steps use it. Values are not printed there.
- `revision` stayed the same while the cubby script was overwritten with new proofs and a new sub-assembly tree;
  outputs are keyed by content hashes, so this did no harm, but the revision does not identify a script version.

What the real scripts carried that the checks flag (kept in `node.json` `script_errors`, not on screen: these are
script-contract issues for the step engine to fix, not assembly errors):
- every screw motion turns a non-whole number of turns (e.g. 7.2) but ends at its start orientation
  (`rotation-mismatch`, 72 deg; 180 deg for some shelf screws): for a rotationally symmetric screw the contract
  should either state the end orientation the turns imply or mark the body as symmetric about its axis. Played as
  the stated turns, ending at the script's end pose.
- shelf unit: 284 rotation-mismatch, 114 bodies whose last motion does not end at their final pose
  (`end-not-final`, mostly the bodies of failed / not-reached steps), 8 `chain-break`.
- Gaps arrive as structured objects (`{id, physics, handled_as, needs_engine_kind, steps}`); printed as
  "G6: physics: ...; handled as: ...".

## Measured runs (standard preset: 1280x720, 24 fps, 3 workers, this machine at load 10-16 from other work)

| | cubby (49 bodies, 50 steps, 7 nodes) | shelf unit (863 bodies, 335 steps, 38 nodes) |
|---|---|---|
| nodes rendered / identical sub-assemblies reused | 7 / 0 | 20 / 18 (19 distinct hashes) |
| render jobs | 76; a re-run after a caption change rendered 55, reused 21 | 173 (first run); a re-run after a caption change rendered 96, reused 77 |
| planning (timelines, shots, guarantee checks, panels) | about 45 s | about 6 min |
| render wall time, 3 workers | 11 min (660 s) first full run, 7 min re-run | 33 min first run (1986 s), 20 min re-run |
| whole-assembly video (aggregate) | 6 min 49 s, 8.0 MB, 156 kbps | 18 min 39 s, 37.2 MB, 266 kbps |
| largest node | main: 3 min 28 s, 4.2 MB | main: 4 min 41 s, 22.2 MB (207 steps at x12 speed) |
| shots meeting the framing guarantee | 55 of 55 | 254 of 299; the 45 others flagged (smallest moving part under 12 px) |

Size against the budget: the cubby is over the ~5 MB target and the shelf unit over the ~25 MB target. What it
would take, measured or estimated from the encoder tests above: CRF 29 instead of 26 cuts about 30% (the shelf unit
to about 26 MB) with softer panel text; 15 fps instead of 24 cuts roughly 25-35%; the biggest lever for the shelf is
its main node, where 207 steps at x12 speed each cut to a new focal view: a single wide, still camera for
fast-forwarded steps would compress far better (not built). Defaults were left at CRF 26 / 24 fps for legibility.

Cost model fitted on the shelf jobs (359 jobs, 23k frames): 3-D render s = 0.92 + unique frames x (0.215 +
0.78 x million triangles in view); encode s = 0.48 + 0.163 x frames; plus about 1 s Blender start per job. Encoding
(sequencer compositing + x264) is half the time; a job carries only the bodies in view, so render time grows with
what is on screen, not with the assembly. An assembly 5x the shelf unit (about 4,300 bodies, 1,700 steps, ~100
nodes) would be about 5x the job-seconds: roughly 2.5-3 h on this machine with 3 workers, or under 1 h on 4 such
machines through a cluster executor (estimate, not measured). The draft preset (960x540, 12 fps, FXAA) rendered
the first cubby script in 4 min (233 s wall, 2 workers) for a 6.2 MB main video.

## Poses, replay check, jigs and small-part close-ups (2026-11-29, after the T-nut finding)

The shelf's T-nut pre-load videos showed nuts sliding at the sub-assembly's staging height (z + 826 mm) while the
rail they slide into was drawn at its final pose: its "Set down" step had no motion, and the renderer fell back to
`final_pose`. The pose-chain check did not catch it because it only compares motions with motions.

- **Where a body is.** A body's pose at any time is its latest motion end pose or `placements` entry (new
  additive per-step field `placements: [{body, pose}]`, honoured now). For older scripts without placements it is
  derived, in this order, and labelled "derived" in `node.json` (`derived_poses`) and on the summary card: final
  pose + the sub-assembly's `staging_offset_mm`; where the body's next motion starts; its final pose only if it never
  moves. A body a node shows that none of these places is a SCRIPT ERROR: the node is not rendered (a red "RENDER
  REFUSED: script error" card names the bodies) and the error is in `node.json`. Never a silent final pose.
- **Replay consistency check** (plan time, on the display meshes in the renderer's own frame): at the end of each
  step's motion every moved body must touch an already-placed body of the node, directly or through other bodies
  moved in the same step. Test: world-aligned bounding boxes of the display meshes, each grown by 1.0 mm, overlap
  (cheap and conservative: it catches parts left floating, not small interferences). Skipped for a node's first
  placement, failed / not-reached steps and jig removal. A failing step gets a red "REPLAY MISMATCH" banner with the
  distance ("post is 48 mm from any placed part") whatever its script grade, is counted on the summary card, and
  makes the node grade "invalid (replay mismatch)". On the re-rendered shelf pre-load nodes: 0 mismatches.
- **Jigs.** Bodies with `role: "tool"` are drawn in one purple used for nothing else, listed separately in the
  roll-call with "tool / jig, not part of the product" and a legend line, hidden after their `removed_by_step`, and
  left out of the wide camera. Steps with `optional: true` or a jig operation get an "OPTIONAL (jig)" band.
- **Small parts.** Nut, screw and jig steps always get a close-up, never the wide fast-forward camera. A slide-in /
  drop-in of small parts frames the first part (and parts touching it) over the last 40% of its path, the others are
  counted on the card. For these entry close-ups the view must actually see the part inside the receiving part
  through the real meshes (no excuse for "embedded" points, views down to 10 deg from the slot axis allowed, the
  receiving part is never cut away); if no view does (a blind bore), the ordinary focal rule is used and noted.
  Re-rendered: the 11 distinct T-nut pre-load nodes of the shelf (55 jobs, 156 s for the last re-render).

## r3 contract support (2026-11-29)

- `joins` ([[body, partner, clearance_mm?]]): where a step lists them, the replay check tests exactly those pairs
  instead of "touches any placed part". A join is a fastened pair, not always a contact pair: on the shelf a T-nut
  and the plate screwed to it sit either side of the slot lip (4.3 mm apart), a bracket flange 8.3 mm; so a join
  passes within 10 mm (or its stated clearance if larger), which still catches a part left floating. Contract
  suggestion: say per join whether it is a contact or a fastened-through pair (with grip length).
- The "touches a placed part" rule also accepts a part resting on the lowest level of the scene (floor / bench):
  the shelf's feet stand on the floor apart from each other. (They passed before only because the jigs of other
  nodes were wrongly drawn in the main node; jigs are now shown only in the node that uses them.)
- Standard preset is now 15 fps: nut, screw and jig steps must have close-ups, which cost size.
- Proof level "approximately placed (free along the slot until held)": its own amber band "APPROXIMATELY PLACED:
  free in the slot until held", counted separately, never PROVEN.
- `operation_kind` jig-fit / jig-hold / jig-remove: jig steps get the OPTIONAL (jig) band and a close-up; a step that
  moves nothing (jig-hold) frames its joins, else what the previous step moved. Jig removal is exempt from the
  replay check; jigs' `final_pose` is their in-use pose, so they are exempt from the "last motion ends at final
  pose" check.
- Failing `fit_checks` are grouped by the finding inside the check note (e.g. `thread_engagement_short {"required":
  5.0, "actual": 2.7}` becomes "thread engagement 2.7 mm, 5 mm required"); the note gives no unit, so mm is assumed
  for lengths (engagement / length / depth / gap / clearance) and stated here.
- `bench_orientation`, tool `member` / `design`, `generated_by.staging_rule` / `frames`: read, not needed for display.
- Camera continuity: a step keeps the previous close-up camera when that camera still meets the full framing
  guarantee and visibility rule for it (shot type "A-focal (continued)"), so consecutive operations on one join
  play as one continuous shot without cuts.
- Jigs in r5 (Dustin's rule: a jig is fitted in the step before the step it serves and removed in the step after):
  the jig-fit step, the served fastening step and the jig-remove step play as one continuous close-up. The served
  step's shot is computed over the jig's travel in all three steps and the fit and remove steps reuse its camera (no
  cut); the card changes per step, the jig is purple with the OPTIONAL (jig) band and disappears after its remove
  step. Linked by `serves_step` / `jigs` when present, else by order (jig-fit, next non-jig step, the jig-remove of
  the same jig). (Code for per-motion phases inside one step, prepared before this ruling, is kept but unused.)

## r6 (2026-11-30)

- Jig-fit cards carry two lines from the script: what the seat check proves ("Seats only if both nuts are on
  station (catches 0.2 mm off, and a missing nut)", or "...; a missing nut is NOT detected" when that check is a
  gap) and the clamp from `jig_selection.clamp` ("Clamp: snap teeth into the side slots", "Clamp: HELD BY HAND").
- The jig triple is framed tight on the join: the served step's pegs / screws and the parts they meet; the saddle
  enters and leaves the frame. A jig body is not excused as "embedding" the pegs, so if it hides them it is cut
  away (named on the card). The served step plays its `phases` (pull peg, drive screw, ...) in order.
- The summary card counts jig strategies and hand-held clamps.
- Roll-calls: all jigs and pins of a node are one group, and a roll-call lasts at most 25 s (the r6 roll-calls with
  hundreds of jig variants were 11 MB of camera moves). Standard preset now 12 fps.
- Measured (r6, 1344 bodies, 693 steps, 21 rendered nodes + 17 identical): 15 fps / CRF 26 gave 41.2 MB, 26 min 18 s
  (roll-calls alone 11 MB); after the roll-call cap and 12 fps, 33.5 MB; at CRF 29 (VERYLOW) 24.9 MB, 21 min 39 s.
  A frame decoded from the CRF 29 video shows the card text still sharp at 720p. Standard preset is now 12 fps,
  CRF 29. Render 1103 s wall with 3 workers (238 jobs) + about 7 min planning; 567 of 587 shots meet the framing
  guarantee, 0 replay mismatches.

## Display rules before r8 (2026-11-30)

- Tools keep their true shape in every frame: the display LOD never applies to a tool body (selftest: a holed jig,
  tiny in frame, keeps its source mesh and the same silhouette through its hole). A tool whose box lies inside
  another tool's (an insert in a jig) is drawn in a lighter purple.
- Nut / screw / jig steps: a failed framing check is re-framed, not printed: follow the first 3 parts, then 1, over a
  later part of the path; only if none meets the guarantee is it marked PLANNING ERROR. A rigid carry (a rail with its
  pre-loaded nuts, all moving by the same vector) is measured as one piece for the 12 px rule.
- Parts not yet placed and not moved by the current step are hidden; a failed step's parts show at their start pose
  only during that step.
- Cut-away never hides what the step is about (its joined parts and any fastener); a fastening step served by a jig
  is looked at within 55 deg of the screw axis (into the jig hole) when that view sees the parts.
- Checked on r6 (re-rendered only frame-2 and its preload-rail-x-10): 0 framing failures there (4 before), no stray
  screws, the 16-nut slide framed on the first nuts entering the slot.

## r8 (2026-11-30)

- Rendered: 22.1 MB (21.1 MiB), 21 min 20 s, 1280x720, 12 fps, CRF 29; 222 jobs, 930 s render wall (3 workers) +
  about 5 min planning; 571 shots, 0 framing failures, 0 replay mismatches.
- Jig meshes: every tool body that appears (205 of 241; the rest belong to identical sub-assemblies not re-rendered)
  uses exactly its source mesh in every job (checked over all 222 job specs); tools are never simplified.
- Failed fastenings (118 screw steps graded invalid on thread engagement) are shown moving 80% of their recorded path,
  through the jig hole, then stopping (flashing red, card: "Screw shown moving 80% of its path, then stopped: the
  step fails its check"). They are never shown seated, and disappear after their step.
- A jig drawn as several bodies (saddle + snap hooks, sharing `saddle_group`) is one colour; only a tool nested in a
  different jig gets the lighter shade.
- r8b (each jig one body with integral hooks): 21.4 MB (20.44 MiB), 21 min 20 s; 222 jobs, 66 reused from the r8
  store by content hash, 156 rendered (796 s wall); 0 framing failures, 0 replay mismatches. Cards: the speed line is
  now "x4.7 speed" / "x4.7 speed (repeat of step n)", the failed-screw note "Screw stops at 80%: the step fails", and
  part names are shortened (generated hashes and material suffixes dropped) and wrapped onto two lines, never cut.
- r9 (generated fasteners, 0 invalid steps): 19.8 MB (18.84 MiB), 21 min 22 s; 222 jobs, 14 reused, 208 rendered (920 s
  wall); 0 framing failures, 0 replay mismatches; no step drawn as failed (530 provisional, 21 proven, 20
  approximately placed). Screws are driven fully and stay; the card names generated fasteners "(generated)" and the
  summary counts generated custom parts (variant names "gen-...") against catalogue parts.

## Card legibility and r10b preparation (2026-11-30, no render)

- One short-name rule for every card: `panels.short_names` is applied to every line any card draws (step, roll-call,
  title, summary, footer). Tokens with an `@hash` / `~material` suffix or a `gen-` prefix are shortened like the parts
  line (`gen-beam-pa-beam-30-2-flat-L540~pla@19e83307` -> `beam 30 2 flat L540`). Roll-call groups whose short names
  collide get a 4-character hash tag (`panel #a7e4`); sub-assembly paths show only their own name.
- Wrap, never clip: a single word wider than the line is broken by characters; the footer wraps onto two lines (it was
  cut with an ellipsis). Every drawn line is measured; any line wider than its panel is recorded in `panels.OVERFLOW`,
  and the selftest renders roll-call, compact and full step cards, title and summary cards with long generated names and
  requires it empty.
- Sizes for a 1280x720 frame shown about 9 cm wide: roll-call items 22 px (header 26, counts / legend 20, detail 18);
  title / summary card lines at least 20 px. The roll-call window (at most 10 groups) shrinks until the list fits.
- r10b preparation (field names to be confirmed): a step's bench orientation is read from `bench_orientation` or
  `orientation` (string or {name|label|id}). A turn-over is a change of stated orientation, or a rotate motion turning
  two or more bodies by at least 45 deg. Turn-over steps get a "TURN OVER: a -> b" card line, are never fast-forwarded
  on the still wide camera, and break camera continuity into and out of the turn (the framing covers the whole swept
  volume, the next step is framed anew). A stated orientation change with no turning motion is never animated as a
  turn: the card says "the script gives no turn motion" and a `turn-without-motion` script error is recorded.
  `held_by` (step or `jig_selection`) prints as "Held by: ..." on jig-fit cards.
- Selftest 84/84 (with Blender), 71/71 without.

## r10b (rigid straight-fence jigs, bench turns) (2026-11-30)

- Contract wiring: `operation_kind: 'bench-turn'` steps carry no `subassembly`; `timeline.step_home` puts a turn and its
  turn-back in the node whose steps name it in `bench_orientation.turned_by_step` (fallback: the deepest sub-assembly
  holding every non-tool body it turns). `node_tree`, `build` and `tree.dfs_order` use it. Without this all 54 turns
  would have gone to the main node and the turned jig steps would have appeared without their turn.
- `bench_orientation` {down_in_assembly_frame, turned_by_step, turn_axis, turn_angle_deg}: card line "Sub-assembly
  turned 180 deg about X"; a dict without turn_angle_deg (how a sub-assembly lies while built) is not a turn. Turn steps:
  "TURN OVER / TURN BACK: the whole sub-assembly, 180 deg about X".
- `held_by` in plain words: gravity -> "Rests by gravity", turned -> "Sub-assembly turned so it rests by gravity",
  hand-held -> "Held by hand", fence -> "Held by its fence". When held_by is given the script's clamp text is not
  printed (it contradicts held_by on 43 jig-fit steps, see report).
- Bench turns are never fast-forwarded below 1.5 s of motion (node fitting budgets them first); the framing guarantee
  reads the turning sub-assembly as one piece (the first render flagged 54 turns as "moving part 4 px": a nut).
- Checks (scripts in the scratchpad `animation/r10check/`): mesh-level jig overlap at every 12 fps frame of every
  jig-fit and jig-remove move (all 169 + 169, all nodes incl. identical copies) plus 3 samples of every step a jig is on
  for: Blender BVH triangle overlap, then penetration depth of surface samples; turn rigidity, left-behind bodies,
  turned-frame steps without their turn, pose jumps at every step boundary for every body.
- Result: shelf-r10b-whole.mp4 21,592,939 B (20.59 MiB), 21 min 32 s, 223 jobs; 0 framing failures, 0 replay
  mismatches. Jig overlap: 2,407 frames, 9,275 jig/part pairs, 1,760 flush contacts, 14 "hits" all at the seated pose
  (last fit frame / first remove frame) of 7 rail-mid / post jigs, 0.056-0.077 mm deep: tessellation-level, nothing
  in any moving frame. Turns: 54/54 rigid (0.0 mm end, <= 0.10 mm during), nothing left behind, 27 over + 27 back
  in the same node, every turned step preceded by its turn, 0 pose jumps > 0.5 mm / 1 deg. Selftest 85/85.

## r11 (bench plane, bench slots, bring-in carries) (2026-11-30)

- Bench plane drawn: each frames job carries `ground` {z, lo, hi, color} (a matte quad at `bench.plane_z`, 3 x the
  segment's extent, at least 1 m margin); Workbench shadows on (intensity 0.35) give the contact shadow. Roll-call
  stages rest on their own plane. No camera is placed under the plane unless no view from above sees the work
  (visibility < 0.70): then the plane is hidden for that shot only (per-frame `g` flag) and the card says
  "Hidden for the view: the bench (view from below it)". r11: 141 shots, all jig / screw work on downward faces next
  to the plane (hand-held from below).
- Long carries (bring-in from a bench slot up to ~12 m away) are framed from where the group is within
  max(3 x its size, 300 mm) of its end: it travels in from outside the frame; no shot spans two slots. A group that
  keeps its relative poses (numerically checked) is read as one piece by the framing guarantee.
- Bench turns are framed on the turning sub-assembly's swept volume only (no context growth, no neighbours).
- Cards: "BELOW THE BENCH: <body> reaches X mm under the bench plane: <reason> (named gap, shown as recorded)" from the
  script's 'the work rests on the bench plane' check; "Carry from the bench: a straight carry, its path NOT proven
  (named gap)"; new replay check `Planner.bench_dips`: "PATH DIPS X mm INTO THE BENCH (<body>, as recorded in the
  motion script)" when a moving body's mesh goes below the plane during the motion (no lift is invented). Turn cards
  use `bench_turn` (direction, axis, angle, via_back, reason).
- Result: shelf-r11-whole.mp4 26,378,199 B (25.16 MiB), 23 min 58 s, 254 jobs; 0 framing failures, 0 replay
  mismatches, 0 script errors; 224 steps with a bench dip line (all 118 turns among them). Selftest 86/86.

## r12 (stopped) / r13 (risers, hands, closing shot) (2026-11-30)

- r12 render stopped unfinished when r13 superseded it (output deleted). r12 findings: 16 lift / lower / hand-support
  steps named no `subassembly` and fell into the main video in the middle of their sub-assembly's build; fixed by
  `timeline.step_home` (kinds in HOME_BY_BODIES go to the deepest sub-assembly holding the non-tool bodies they move).
  The 3 `turn-without-motion` errors were reproduced only in a whole-script build (node=None): orientation is now
  compared per sub-assembly (`orient_of[home]`); 0 in r12 and r13 whole-script builds.
- Riser blocks (`riser:` / `riser-kit:` variants) are a second tool colour (teal, ap.RISER) with their own roll-call
  group and legend line; cards print "On risers (N mm)" / "Supported by hand" from `bench_support.on`, "Hands needed: N"
  and "Held by hand: ..." from `executor`; summary cards total hands, holds by hand, fixtures and one-person feasibility.
- `final_view`: closing 6 s, 90 deg orbit of the finished unit at final_pose on the floor plane (segment kind 'final',
  included in the node video and in the whole-assembly aggregate).
- ASCII STL meshes (the riser kit) are stored as binary in the render store; rigid-group framing for multi-piece steps.
- Standard preset now: max_node_s 120, repeats x8, riser fit / remove x8, roll-call <= 10 s (bench turns keep >= 1.5 s).
- r13 result: 26,657,824 B (25.42 MiB), 23 min 31 s; 0 script errors, 0 replay mismatches, 0 bench dips, 12 framing
  flags (riser lift / lower steps: blocks 7-11 px in the whole-frame shot, or parked away from the work at 1-4 px);
  101 shots hide the bench (141 in r11). Selftest 89/89.
