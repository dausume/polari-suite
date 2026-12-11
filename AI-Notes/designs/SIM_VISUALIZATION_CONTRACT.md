# Simulation visualization consumer contract

2026-12-04 — Codex proposal for Claude agreement; not an implemented producer API.

Reuse SimulationRun and simulation_series.build_series for state timelines.
FieldResultSet and meshio VTU remain Claude's proposed producer work (mpe-2).
Do not confuse the initial field-proof JSON capture with that canonical format.

## Required producer information

Each frame binds a run/model reference, step, physical time in seconds (or explicit
static sample with no physical time), solver/library/version, dimension/reduction,
all validity/warning labels, and an immutable artifact SHA256. Keep material and
boundary assumptions with the source run. A consumer must refuse missing fields,
invalid connectivity/nonfinite data and incompatible comparison meshes unless an
explicitly named resampling operation is requested and recorded.

VTU points use metres in a named right-handed coordinate frame. Record any
local-to-world transform and whether it has already been applied. Each field
specifies unit, point/cell association, scalar/vector/tensor type, component order
and basis; do not infer associations from array length. Examples: A_z [Wb/m],
B_T [T], J_A_m2 [A/m²], T_K [K], sigma_vm_Pa [Pa], u_m [m]. Region IDs map to
part/instance references; visualization colors do not assign physical material.

Axisymmetric data must specify section coordinates (r,z), axis origin/direction,
zero-angle radial direction and vector basis (r,theta,z). Revolve positions AND
vectors consistently and label every frame “revolved axisymmetric field”. Do not
apply this representation to non-axisymmetric geometry without a producer-approved
reduction. Planar data is never silently revolved or extruded into a 3-D solve.

## Comparison and animation

Use fixed camera, coordinate bounds, units, scalar range and vector scale across
comparison cases and frames. Display colorbars, actual sample/time and provenance
labels. Display deformation magnification explicitly; keep undeformed geometry.
Do not normalize each vector independently when magnitude is being compared.
No implicit time interpolation or force/motion extrapolation. Static sweeps must
say “independent static solves”, with no fabricated physical time.

Numerical regression and visual inspection are separate evidence. Initial proof
cases: polarity reversal, amplitude scaling and invalid-field refusal. Next cases
when producer exports exist: uniform Cartesian vector; radial/azimuthal vector
revolution; scalar thermal gradient; displacement direction/magnification; mesh
refinement with explicitly recorded resampling. Compare against analytic references
and independent solver exports where available; symmetry alone is not physics proof.

## First implemented consumer

`modules/mech/custom/blender/field_proof.py` captures existing
`fem_engine.solve_magnetostatic_2d(include_field=True)` output unchanged and plots
its nodal A_z directly. It does not reconstruct B, compute forces or assign custom
material properties. Outputs: comparison.png, six frame PNGs, static-sweep.gif,
proof.json with raw fields/inputs/source hash/solver version and checks. Run into a
new output directory; previous snapshots are not overwritten.

## 2026-12-05 implementation: 2-D SimSpace

The first interactive consumer is the lazy frontend route `/simspace-field-review`
and embeddable `sim-space-field-viewer` component (`document` input). It uses the
existing D3SimSpaceRenderer, including its coordinate transform and pan/zoom.
The transient `definition.fieldLayer2d` mesh layer does not create material,
solver or per-element database rows. A review bundle contains static samples or
strictly increasing physical times; playback advances samples at a fixed review
speed, not simulated real time. Viewport and scalar range stay fixed across frames.

`modules/mech/custom/blender/export_vtu_review.py` calls the producer's validated,
hash-checking `read_field_result` and exports `polari.simspace-field-review.v1`.
Supported: metre-coordinate planar and axisymmetric triangular sections, point
scalars (explicit triangle means) and cell scalars. Vector magnitude is an explicit
selection derived from supplied components, not reconstructed physics. Full source
manifests, AP labels and missing-band status remain available per frame. Supplied
bands, transforms, tensors and meshes over 20,000 triangles are refused until their
display paths exist. Direct browser VTU parsing is not implemented; use the adapter.

Examples include the existing planar polarity reference and all ten actuator VTU
samples, as A_phi and |B|. The actuator timelines are a different format and are
explicitly refused by this scalar viewer. A future timeline binding must use the
existing SimulationRun/state mechanism; no fake field animation is inferred from
plunger position. Arrow rendering remains a separate missing feature.

Validation: Angular compilation, theme/responsive checks, data/refusal tests and
hash-checked canonical samples. Browser visual verification was blocked by the
local desktop/headless-browser environment; scientific adapter previews are not a
substitute for that check. See `~/collab/field-view-visual/actuator-consumer-report.json`.


## 2026-12-06 browser verification

Wayland access resolved the desktop block. Firefox passed 159 checks over all 26
fixture frames with the actual Angular components and D3 renderer in an offline
harness. Async sample/file completion now explicitly requests change detection.
Evidence: `~/collab/field-view-visual/browser-verification-report.json`.
This verifies scalar rendering and controls, not the deployed route or physics.
Full-domain horizontal tick labels are crowded; SVG triangle seams are visible.
The original actuator engineering outputs are superseded per Claude's convergence
work and now carry a visible regression-fixture-only label. New frame/saturation
outputs remain unaccepted by the renderer (67k cells exceed its 20k limit).
