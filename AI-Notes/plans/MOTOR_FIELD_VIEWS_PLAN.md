# Motor field views: multiphysics-style visualisation of the axial-flux motors (arc mfv)

## Dustin's ask (2026-12-13)

"We will also want to be able to render visualizations of these motors fully via blender and export those to be
renderable via gltf in Polari. And in those we will want to be able to do isolation of different electric and magnetic
fields, and their magnitudes and vectors composing them and other useful views for intuiting about things happening
in the motor. Thermal and Force views will also be critical. We are going to want the capabilities to render like
most multiphysics engines do, and we want it to work well."

Also: "Hysteresis losses are something we want to account for." That is mrg-3h in MODEL_REGIMES_PLAN; it gives the
loss-density field below.

## 0. What exists (survey 2026-12-13): reuse, don't duplicate

| Piece | Where | State |
|---|---|---|
| Field result format | `materialsScience/field_results.py` (`polari-field-result/1`): VTU + manifest + `FieldResultSet` row, `validate()` on write and read, `region_id`, tolerance bands, AP level | Built. 2-D planar or axisymmetric only; the renderer revolves or extrudes, with a label |
| Exporters | `FIELD_EXPORTERS`: magnetostatic-2d (linear), axisym magnetostatic / elasticity / heat / current, planar current | **No key for the nonlinear planar engine the motors use** |
| EM derived loads | `materialsScience/em_derived_fields.py`: J×B, Joule density, Maxwell stress tensor, tractions | Axisymmetric only |
| Study glTF | `solenoid_study_export.py`: `study.glb` (glTF 2.0, a node per part with `partRef`, linear animation), checked against three.js r169 and Blender | Solenoid only |
| Field view rows | magnetics `FieldViewDefinition` / `FieldViewGroup` (B, H, E, J; vector-dispersion, threshold shapes, flux tubes; page /magnetics/fields) | Analytic sources; `fem-2d` is a declared source kind, not yet fed |
| SimSpace | Mesh3DDefinition with glTF upload, Material3D, Texture3D | The study glb is not stored there yet |
| Blender and browser | `mech/custom/blender/*`, `mech/custom/visualization/*` (budgets) | Geometry only: **no colour maps, streamlines or glyphs anywhere** |
| Ownership | `~/collab/CLAUDE-CODEX-WORK-SPLIT.md` | Codex owns rendering (Blender, animation, 3-D fields); Claude owns engines, rows and the contract output. Contract: `AI-Notes/designs/SIM_VISUALIZATION_CONTRACT.md`. MPE W15 "every field engine -> Codex/Blender" is open |

Planar NL engine today: with `include_field=True` it returns A_z per node, B per cell and the region per cell, plus
body forces from the Maxwell shell. It does not return H, mu, J, loss density, Maxwell stress or temperature. Only
`axial_flux_fem.py` asks for the field; `axf_srm.py` does not.

## 1. Rulings (judgement, adopted 2026-12-13)

**What is computed, and how it is shown**
- **D-mfv-1: every view is a computed field in a FieldResultSet, never drawn by hand.** Views are rows
  (FieldViewDefinition) that select a field, a component and a display mode.
- **D-mfv-2: isolation is by field and by component.** Each field is its own named array: B, H, A_z (flux lines),
  mu_r, J, E (from dA/dt in transients), loss densities (copper, eddy, hysteresis), T and force or stress. Vectors
  carry their components plus the magnitude, so a view can show |B|, B_axial alone or B_circumferential alone.
- **D-mfv-3: display modes as multiphysics tools have them.**
  - Colour map (scalar or magnitude), with a stated unit and range.
  - Vector glyphs (sampled, scaled).
  - Streamlines or flux lines (A_z contours in 2-D).
  - Iso-surfaces or threshold bands.
  - Region isolation (show one part's cells).
  - Deformed shape (forces).
  - Time or position animation.
  - Probes or line plots (a field along a line), as GraphDefinitions.

**Honesty in the views**
- **D-mfv-4: a 2-D section shown in 3-D says so.** The SRM and PM solves are an unrolled ring at the mean radius.
  The 3-D view wraps x -> theta = x / r_m and extrudes radially over the tooth length, and every frame is labelled
  "2-D section at the mean radius, wrapped; radial variation not solved". The same rule already exists for
  axisymmetric revolves.
- **D-mfv-5: the geometry glTF and the fields are separate files.** One study glb per design or variant (a node per
  part with `partRef` and `region_id`, as the solenoid study), plus VTU field files per step. The renderer binds them
  through `region_id`. This mirrors the solenoid study format and does not invent a second one.
- **D-mfv-6: values are never rounded away for display.** The manifest carries the solver, the AP level, tolerance
  bands and validity. A view inherits the model's gaps: for example, a hysteresis map for an uncited grade is shown
  as unknown, not zero.

**Ownership**
- **D-mfv-7 (revised 2026-12-13): Claude renders too.** Dustin: "it does not need to be codex's side ... Blender as
  an engine is wired up in a way you can render via code". Blender runs headless (`blender -b --python`), found by
  `resources.custom.tool_lookup.program_for('blender')` (row, then POLARI_BLENDER, then PATH). The renderer needs
  Blender 3.2+ (colour attributes); econ's PATH Blender is 3.0.1, so POLARI_BLENDER must name ~/opt 3.6.23 or a
  NodeInstalledTool row must say it. Codex's shared-file etiquette still applies.

## 2. Slices

- **mfv-1: nonlinear planar exporter.**
  - A `fem.magnetostatic-2d-nl` key in FIELD_EXPORTERS, with `owner_cell` mapped to `region_id`.
  - Cell arrays: B (x, y and magnitude), H = nu(B) B from the region's B-H curve, mu_r, and J in coil cells (N I /
    area, with sign).
  - Node array: A_z.
  - Region names come from the motor section builder (tooth, segment, back disc, coil side, air).
- **mfv-2: motor field studies.**
  - The SRM and PM cards (and variant runs) solve with `include_field` at the aligned, unaligned and rated points
    and write FieldResultSet rows through `field_results`.
  - Frame `unrolled-ring` with r_m, r_i, r_o and the number of poles in the manifest.
- **mfv-3: loss and force fields.**
  - Per-cell loss density: eddy (classical, sheet t), hysteresis (mrg-3h), and copper (J^2 rho in coil cells).
  - The 2-D Maxwell stress tensor on air cells next to steel, and the body-force vectors per part.
  - A planar port of the axisymmetric `em_derived_fields`.
- **mfv-4: thermal field.**
  - A planar heat engine (scikit-fem, as the axisymmetric one) on the same section.
  - Sources from mfv-3; convective and finned boundaries from the axf_thermal network (h, fin efficiency).
  - The network stays the card's rating; the field must agree with the network's hot spot within a stated tolerance
    (a cross-check, as mpe does between solvers).
- **mfv-5: intermediate rotor positions.**
  - An anti-periodic boundary (one pole pitch, A(x + p) = -A(x)) in the planar engine, so any rotor angle solves.
  - This gives the true torque-vs-angle curve (replacing the trapezoid in mrg-3b), the animation frames, and the
    force and ripple views.
- **mfv-6: geometry study glTF.**
  - `axf_study_export`: parts (stator discs, teeth or plate, coils, rotor segments or magnets, fins, potting volume)
    as glTF nodes with `partRef` and `region_id`, a rotor angle animation, and `study.json` in the solenoid
    format.
  - Stored as a SimSpace Mesh3DDefinition.
- **mfv-7: view rows.**
  - FieldViewDefinition rows per motor: |B| colour map; B vectors; flux lines; H; mu_r and saturation highlight; J;
    each loss density; T; force arrows; Maxwell stress; and torque vs angle.
  - Grouped in a FieldViewGroup per design and variant.
  - Line probes through the gap and the tooth as GraphDefinitions.
- **mfv-8: rendering.** Blender and Polari three.js: colour maps, glyphs, streamlines, iso-bands, region isolation,
  animation. This is Codex's side (D-mfv-7) against the contract, with the browser budgets from
  `mech/custom/visualization`.

**Order:** mfv-1 -> 2 -> 3 (after mrg-3h) -> 6 -> 7 -> 5 -> 4 -> 8. The data and rows come first, so that whoever
renders has real fields to bind.

## 3. Open

- Transient E fields (dA/dt, eddy currents in solid parts) need the transient eddy engine (mrg-3, an mpe gap).
- The 3-D field near the coil end turns and the radial fringing would need a 3-D solve: out of scope for now; the
  views label it.


## mfv-1/2/8 built (2026-12-13)

- **mfv-1:** exporter `fem.magnetostatic-2d-nl`, with `unrolled_ring_frame` and `WRAP_LABEL`.
- **mfv-2:** `srm_field_study` and the analysis motors-axf-srm-field-study.
- **mfv-8 (first renderer):**
  - Code: motors/custom/axf_field_render.py (prep) and custom/blender/axf_field_scene_bpy.py (self-contained bpy).
  - Analysis: motors-axf-field-render. It writes MotorFieldRender rows (one per asset) and a FieldViewGroup.
  - **View:** a cutaway at r_mean. The parts are drawn r_inner..r_mean, so the solved section is the cut face. The
    stills cut a 140 deg window facing the excited tooth and draw the rest of the motor whole.
  - **Layers:** |B|, B axial, B circumferential, |H| (log), mu_r (log), J_z, regions, flux lines (A_z contours, as
    ribbons) and B arrows (cones, length sqrt|B|).
  - **Assets (revised 2026-12-13, Dustin: "store things as gltf with textures applied"):** ONE glTF binary per field
    result (field_views.glb). Each layer is a sheet node with an EMBEDDED TEXTURE rasterised from the solved cells
    (0.08 mm texels, crisp region edges). The part sets, flux-line ribbons and B arrows are nodes of the same file.
    A viewer toggles nodes and may drop textures when other features take rendering priority.
  - **Size:** about 3.6 MB with 7 layers; a composed view is at most about 27k triangles plus one 2043 x 538 texture.
  - **Checks:** three.js r169 GLTFLoader (isle frontend copy) parses the file. Every texture decodes at its stated
    size, and the extras carry field, unit, range (numeric), colour map, scale, texture size, the wrap label and the
    source manifest hash. Shown in a browser: not yet; no headless browser here.
  - **The earlier "browser contract rejects textures" was wrong:** that rule belongs to the mech LOD preview loader
    (budgeted_glb.mjs), not to Polari. A textured view through that loader needs a textured profile there (open).
  - **Rows:** MotorFieldRender, one per viewable node (glb_node), all naming the one glb. FieldViewDefinition
    (magnetics) has no asset fields and coerces unknown display modes.
- **Next:**
  - mfv-3: loss and force maps (eddy, hysteresis, copper densities; Maxwell stress; force arrows).
  - mfv-5: intermediate rotor angles (animation, torque vs angle).
  - mfv-4: thermal field.
  - A Polari page config that loads the layers. It is to be configured, not a custom Angular page; check what the
    3-D scene panel accepts.
  - PM motor sections on the same path.

## mfv-9: recorded field videos as batched backend jobs (2026-12-13)

**Dustin:**
- Comprehensive stills and videos render on the backend "with much higher evaluated limits ... as a recorded video
  ... with the highest grade textures it can handle ... based on whatever the maximum cluster resources of the isle
  are". On the real isle, econ, pol and isle are clusterable.
- "a kind of batched job".
- "give estimate on how long videos should take based on requirements".
- "look at the simpler three js views that can real time render on the browser budget, and then be able to pick and
  choose higher budget options to render and check if it is viable with those options chosen before we run it".

**Two tiers:**
- **Realtime:** the textured field_views.glb (mfv-8) in three.js, within the browser budget.
- **Recorded:** Blender videos at a chosen quality.

**Recorded presets** (each field overridable):

| Preset | Engine | Resolution | Texel | Samples |
|---|---|---|---|---|
| preview | Workbench | 540p | 0.08 mm | 8 |
| standard | EEVEE | 720p | 0.04 mm | 32 |
| final | EEVEE | 1080p, 30 fps | 0.03 mm | 64 |
| max | Cycles CPU, denoised | 4K | 0.02 mm | 96 |

**Rendering:**
- A video is one orbit shot per layer around the excited tooth, cut at r_mean.
- Parts get steel and copper materials; the field sheet is emissive so the colour map reads true.
- A per-layer overlay carries the title, colour bar and the wrap label.

**Reused, not rebuilt:**
- The batch machinery of mech/custom/animation (`run_jobs`: content-addressed jobs, verify, retries, reuse of
  rendered segments; `mp4.concat` to join segments). LocalExecutor gained an additive `script=` so other job
  scripts keep the same contract.
- The render rows of mech visualization: RenderBenchmark, RenderAssessment (statuses feasible-on-measured-device /
  not-recommended / unassessed) and RenderRecordingJob. The 30-frame minimum benchmark rule is kept.

**Code:**
- motors/custom/axf_field_video.py (plan_video, benchmark_video, assess_video, render_video) and
  custom/blender/axf_field_video_bpy.py (the job script).
- Analyses: motors-axf-field-video-plan (plan + benchmark + assess, renders nothing else) and
  motors-axf-field-video-render (refuses unless THIS configuration is assessed feasible).

**Estimates:**
- Measured seconds per frame + encode + per-job overhead.
- Bounds: serial vs ideal parallel. Workbench and EEVEE share one graphics context, so the parallel speed-up is not
  assumed.
- A per-engine calibration factor from completed runs on the device: after 1 run, a 540p Workbench estimate was 9.0 s
  against 10.4 s actual.
- RAM-limited worker count (with headroom), disk, and a time allowance.

**Open:**
- **The cluster executor** (same five calls as LocalExecutor) is not built. Jobs run on this device only. Other isle
  devices are listed in the assessment as needing a Blender 3.2+ NodeInstalledTool row and a benchmark there; there
  is no extrapolation across devices.
- **GPU rendering** (Cycles on GPU) is not configured.
- **Rotor-angle animation** waits on mfv-5.

**Delivery rule (D-mfv-8, Dustin 2026-12-13):** "for browser real time limit breaking we just store them as
playbackable videos instead of gltf".
- Each composed view is checked against the browser realtime profile: triangles, draw calls, glb download, and GPU
  bytes (a geometry estimate plus the RGBA8 texture). The profile values mirror browser_budget.mjs (low 80k / 100 /
  8 MiB / 32 MiB).
- **Within the profile:** `realtime-gltf`, stored as the textured glb.
- **Over it:** `playback-video`. No glTF is kept; the view is rendered by mfv-9 and played back.
- MotorFieldRender.delivery records the outcome.
- Example: at 0.08 mm texels all 14 views are realtime (6.7 MiB GPU each). At 0.02 mm all 14 exceed the GPU budget
  (70 MiB), so the glb is not kept.

**View-grid playback (D-mfv-9, Dustin 2026-12-13):** "let's make View-Grid Playback the 3rd option that is more dense
than just choosing one camera to view from for doing playbacks".

**Delivery tiers:**
1. **realtime glTF**
2. **fixed-camera video** (orbit: chosen angles at chosen times)
3. **view-grid playback** (navigable)

**How a view-grid works:**
- Per layer there is one full 360° ring per elevation (default 10 / 30 / 55°), one frame per az_step (default 5°, must
  divide 360).
- At every view the cut window turns to face the camera.
- **One H.264 file per ring, with short GOPs** (4 frames) for fast drag-seeking.
- **A `polari-view-grid/1` manifest** maps (layer, elevation, azimuth) to (file, frame). Azimuth zero = the excited
  tooth, counter-clockwise seen from +z; seek time = (i + 0.5) / fps.
- The player cost is one video frame, whatever the render cost.
- The same plan → benchmark → assess → render flow applies. The benchmark keeps the short GOP, so bytes per frame are
  measured honestly.

**Considered and set aside:**
- 360°/VR equirectangular video: look-around only, wasteful for an object.
- Gaussian splats: training needs a CUDA GPU; revisit if a GPU node joins the isle.
- RGB-D / multi-plane images: small parallax only.

**Measured on this device** (4 CPUs, EEVEE standard 720p):
- 1.38 s per frame, 540 MiB peak per job.
- A 36 s, 864-frame orbit video took 1049 s with 3 workers. The bounds were 1280 s serial and 430 s ideal parallel:
  EEVEE jobs contend, so the result sits near serial, and calibration absorbs that.
- `final` (1080p EEVEE, 64 samples, 0.03 mm texels): 6.2 s per frame, 623 MiB.

**The player** (three.js video texture or a plain video element, scrubbing by drag) is a Polari-native page config.
It is owed, and is not a custom Angular page.

## mfv-10 / mfv-11: readable machine views, electric views, one camera rig (2026-12-13)

**Dustin:**
- "I cannot tell what is the stator or rotor and where the wire coils are or where the cores are supposed to be";
  wants simplified views that make materials and coiling obvious.
- "a texture can be put on the wire coils that approximates what a wire coil should look like even if it is
  unrealistic".
- Wants at least one view with labels pointing to the parts.
- "we need electric views in addition to the magnetic views".
- For fixed-camera playback, "all the same cameras being generated from code ... but we ensure that only one camera
  viewpoint becomes the camera being rendered from at any instance".

**Built:**
- **The machine is carried with the result.** `srm_field_study` writes `manifest.machine`: every tooth of both
  stators with its phase / polarity / energised state, the rotor poles at this position, coil window, turns, layers,
  wire size, and material descriptions. The 2-D solve carries phase A only; the other phases' coils are the design's
  coils, drawn and labelled "drawn, not solved" (D-mfv-10).
- **Materials view.** Stator steel, rotor steel (same steel, tinted apart), and coils as rounded loops wound round
  every tooth. A wire tile texture draws stripes at the real turns per layer, larger than life by design. Phase tags
  are red / green / blue. A legend overlay explains it all.
- **Labelled view.** Stators opened axially (0.6 × coil height) with billboard labels and leader lines:
  - upper / lower stator with the steel grade;
  - stator tooth;
  - phase A coil, energised (A, turns);
  - phase B / C coils, off;
  - rotor pole (hub not modelled);
  - air gap (true value + how far it was opened up).

  Labels are balanced left / right, wrapped, and never overlap.
- **Electric fields** (`axf_srm._electric`, new field-result arrays) — models, labelled:
  - `V_wind_V`: winding potential at the turn-on edge (the worst insulation stress in normal running). Full bus
    across the phase, 4 coils in series, equal volts per turn, layer winding alternating. Winding order assumed.
    0.073 V per turn, at most 1.76 V between adjacent layers.
  - `E_wire_z_V_m`: E along the wire = ρ(T_max) I / A_wire (DC: uniform), signed like J.
  - `p_cu_W_m3`: copper loss density smeared over the window.

  They are drawn two ways:
  - as section textures (glTF tier, neutral outside the winding);
  - on the 3-D phase A coils in videos: the potential turn by turn (0 → 24 V along the series chain), E with chevrons
    showing the current direction round each loop, and the loss.
  - Induced E (−∂A/∂t, the eddy driver in the steel) is owed with mfv-5 rotor angles.
- **Camera rig (D-mfv-11).** One rig of camera nodes defined in code: azimuth 0.25° steps from the excited tooth,
  elevation 1° steps.
  - View-grids visit whole rings of it.
  - Fixed-camera videos follow a director path (keyframes, eased, snapped to rig nodes), so every video frame names
    the rig camera it came from (`camera_track` in the result) and maps onto view-grid frames.
  - Only the nodes a segment visits are instantiated in Blender (every object is evaluated every frame, so idle
    cameras are not free). Exactly one is the active camera per frame.
- **Realtime glb** gains `machine/` nodes: the wire-textured coils on every tooth (about 6k triangles), plus label
  empties for the viewer. This is within the low browser profile.
- **Colour fix:** vertex colours are converted sRGB → linear, which also corrects the B-arrow colours.

## mfv-12: the SRM spinning up in time (2026-12-15)

Dustin 2026-12-15: animate the rotor turning in time steps, phases switching, until top speed and / or torque, with
the gearbox abstracted as an external load on the rotor. Then: "SimpleFOC does not apply to that engine since it is
not a FOC compatible engine since it is reluctance switching based."

**D-mfv-12 (adopted):** the SRM is driven as an SRM: phases switched by rotor angle (turn-on / turn-off angles from
the card's waveform table per speed), asymmetric half bridge (+V build, -V demagnetise), average current regulation
(chopping ripple not resolved), speed PI capped at the card's continuous-safe current for the speed (motors stay
cool). SimpleFOC patterns (sine PWM / SVPWM / FOC) belong to the PM designs: a separate controller later.

**D-mfv-13 (adopted):** a spin-up has thousands of 30 deg strokes, so the video shows strokes with a fixed number of
frames each: the first strokes and the settled strokes in full, the run-up sampled evenly in time, every skip marked,
and the panel states the time scale of each frame.

Built (fw econ/mrg3-20261213 969f60a1, merged dev-holiday 0ed37c62):
- `motors/custom/axf_srm_transient.py`: per-phase psi on the card FluxModel, phi_k = theta - k 60 deg, torque from
  co-energy, iron loss as drag, load = (T_out + c_out w/G)/(G eta), J = J_rotor + J_out/G^2; adaptive dt
  (<= 0.25 deg, <= 20 us); stops when the speed settles (command / torque-limit), stalls, or time limit. Energy
  balance ~ -2e-4. MotorTransientRun row + compressed .npz series. Analysis motors-axf-srm-transient.
- `motors/custom/axf_spinup_video.py`: rotor at the simulated angle, coils glow with phase current, current-direction
  chevrons while a phase conducts, per-frame matplotlib panel (speed over the run with cursor, phase currents
  oscilloscope over 3 strokes, torque, time scale). Same plan -> benchmark -> assess -> render pipeline. Analysis
  motors-axf-spinup-video.
- Result, axf-srm-6s4r-lam05-mild at 24 V: free spin settles 68.3 rev/s at ~3.7 s (iron drag limits it below the
  72.9 rev/s table top); with 5:1 gearbox (90 %), 0.05 N m and 2e-4 kg m^2 at the output it settles 46.6 rev/s motor
  (9.3 rev/s output) at ~5.0 s. Firing order C B A for +theta (rotor turns against the stator order).
- Gaps: idealised overlap (no fringing; intermediate-angle FEM = mfv-5), no chopping ripple / switch losses, hub
  inertia assumed, bearing friction unknown (0, knob), copper at the card's hot value throughout.

Next: PM controller (SimpleFOC-style) when a PM design has a card; per-angle fields in the spin-up once mfv-5 exists.
