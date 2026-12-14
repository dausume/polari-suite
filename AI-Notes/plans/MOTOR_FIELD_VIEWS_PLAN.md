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
- **D-mfv-7: ownership follows the work split.** Claude builds the engines, exporters, rows and study export.
  Rendering (Blender, Polari three.js colour maps, glyphs, streamlines) is Codex's, against
  SIM_VISUALIZATION_CONTRACT. The no-hand-off window until about 2026-12-16 means the data side is built first;
  Dustin decides whether Claude starts rendering before then.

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
