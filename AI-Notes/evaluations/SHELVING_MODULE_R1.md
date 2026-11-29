# Shelving module: R1 (2026-11-29)

Dustin: "make a module for shelving specifically that stores that data". The new module `modules/shelving/` (id and
package `shelving`) keeps what mech's cubby and shelf-unit analyses return as rows. Before this, those results were
only returned, never stored. The framework branch is `econ/mech-app-20261126`, not committed.

## How it relates to mech

- It **requires mech** and uses it by name only. It runs mech's analyses through `call_analysis`
  (mech-parametric-assembly, mech-bom-cost, mech-panel-load-check, mech-panel-option-study,
  mech-panel-hybrid-ladder, mech-stowage-count), and it reads `MechAssembly` rows by class name.
- It imports nothing from mech, and mech imports nothing from it. The selftest checks both directions. mech's
  analyses run on a tree without shelving.
- Nothing in mech moved. The generators and checks stay in mech, and shelving stores and organises their results.

## Rows (one class per file in `objects/shelving/`)

Every row is keyed by a revision: a hash of the inputs and the result, as mech's `MechBeamStudy` does.

- Running again with the same inputs rewrites the same row, so nothing is duplicated.
- Changing an input, for example `floor_thickness_mm=4`, adds a new revision. The old rows stay.
- Nothing is ever deleted.

| row | what one row holds |
|---|---|
| ShelvingDesign | a cubby or shelf unit at one revision: generator, full parameters, corner option, outer size, the mech assembly it made, part / printed / bought counts, printed mass and volume |
| ShelvingInterior | per design (and per shelf space): entry opening, clear box, enclosed box, floor well, ceiling recess, volumes, and which bodies bound each face |
| ShelvingLoadCheck | one panel check: how the panel is held, material, condition, thickness, span, every check, the allowable per check, the governing check, the allowable load, grade, gaps and knobs |
| ShelvingOptionStudy | one option study of a panel: the masses the sag is reported at, the capability used, counts per tier, the best printed option, the as-generated allowable, and the mech beam-study row the ladder used |
| ShelvingOptionResult | one option or ladder step. Each row records its tier (printed / non-printed / hybrid), rank, what changed, allowable, governing check and what governs next, masses, non-printed count, cost (or the gap) and printed hours (or the gap). An option that cannot be evaluated is kept with status not-evaluated and its missing values named |
| ShelvingStowageResult | one item in one design: the item box and mass (marked as inputs), count, layers, orientation, whether it passes the opening, total mass, floor verdict and safe count |
| ShelvingCostResult | the cost of one design in one currency: printed, bought, consumed total, purchase total, grade, unpriced lines, the PriceCitation rows used with their dates, and print hours with the rate basis (or the gap) |

## Analyses (seeded in `shelving_seed.py`, each with a `shelving-run-*` solution)

- `shelving-design-record`: generate a design, or re-read an existing generated assembly, and store the design and
  interior rows.
- `shelving-load-study`: the panel check, the option study and the hybrid ladder, stored as the load-check, study and
  result rows.
- `shelving-stowage-record`: one item, stored as a stowage row.
- `shelving-cost-record`: one cost row per currency.
- `shelving-evaluate`: all of the above for one design, returning the row names.

Rows are written the way mech's analyses write theirs: `cls(manager=..., **fields)` or an update of the attributes,
then `schedule_persist`. There is no `manager.db.*` call.

## Registration

- `polariApiServer/feature_imports.py`: a `shelving` block.
- `polariApiServer/polariServer.py`: the 7 classes in `defClassList`, and the seed pairs gated on
  `_module_enabled('shelving')`.
- `moduleService/module_loading.py`: FEATURE_MODULES, and FEATURE_REQUIRES `shelving -> mech`.
- `moduleService/app_taxonomy.py`.
- `modules/polari-modules.json`.
- The module's own `polari-app.json`.

## Not done in this pass

- **No pages.** A page would list `ShelvingDesign` rows by design, newest revision first. For one revision it would
  show the interior, cost, stowage and load-check rows, and the option study as a table by tier and rank, with the
  not-evaluated options listed apart. CRUDE reads are enough for that.
- **For a ruling:**
  - whether the shelf-unit tiles should get a load-study default other than the first tile;
  - whether design ids should be chosen by the caller (as now) or derived from the generator parameters.
