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

## Update, later on 2026-11-29

**New row: `ShelvingScenario`.** It is a reusable requirement, not a design. It holds:

- kind and size (outer size, or the interior wanted: recorded, but the search uses the outer size)
- levels, the target load per level, and the load kind (only a uniform load is checked)
- items to stow, with counts
- the corner preference
- the constraint: "all printed", "hybrid allowed" or "any"
- the machine and the access profile

**New analysis: `shelving-design-for-scenario`.** It is a fixed, ordered list, not an optimiser:

1. **All printed:** as generated, then ribs, then four-edge capture, then 1 joist, then 2 joists.
2. **Hybrid:** only the governing element is swapped. When the panel governs, it becomes a bought sheet, tried in a
   fixed order. When the rails govern, it says no generator option swaps a rail.
3. **Non-printed:** named. No generator option makes the frame non-printed.

Each candidate is generated and checked. The first one that meets the target, has no invalid joint and stows the
items is recorded with the existing rows: the design, its interior, its cost with print hours, and a load check. The
search itself is kept as a `ShelvingOptionStudy`, with one `ShelvingOptionResult` per candidate saying why it failed.
When nothing meets the target, it says so and records the best one found.

A shelf unit's level is rated as the weakest tile times the tiles on a level, because a uniform load shares out by
area. The search does not check the shelf beams (mech-shelf-unit-check does), the rails' strength, or creep, and it
says so.

Results: the cubby scenarios are in CUBBY_COST_AND_STOWAGE_R1.md. The shelf unit (600 x 300 x 800, three-way) at
10 kg per level is met by the tiles as generated: the governing tile allows 12.99 kg and a level has 6 tiles, so
77.9 kg per level by the tiles alone. The shelf beams are not part of that figure (they were checked at 10 kg per beam
in TEST_SHELVING_R1). Printing the whole unit at 8 g/h: 51.76 days (51.60 days with the shared mid plate, the default
since the later update).

**Support options on the shelf unit** (the same parameters as the cubby):

- **Ribs (3 x 4 x 10 in every tile, bracket corners):** generated with 0 invalid joints. The corner tile rises from
  13.5 kg to 52.9 kg, taken as the ribbed one-way strip because that bound is higher than the plain four-edge plate.
- **`support_joists=1`:** one more joist under each tile column. The tile check reads it (sub-spans 52.5 + 52.5) and
  the corner tile rises to 24.9 kg. But the two joint plates that meet under the mid rail from either side overlap,
  so 9 joints come out invalid and are named. **The existing seam joists' plates have the same overlap.** The
  generator never looked for overlaps before, and the new collision check only runs on the support joists. This needs
  a decision (see below).

**The ruling asked for in R1 is now applied.** A shelf unit's load study defaults to the governing tile, the one with
the lowest allowable load (`mech-panel-load-check` with `panel='governing'`), not the first tile.

**The shelf-tile check was wrong, and is fixed.** It used to report 1324.89 kg for a 4 mm tile. A rail running
perpendicular to a tile edge, such as the mid rail or an end joist, was read as supporting that edge as well, so both
clear spans came out 0 mm. Now a support only holds the edges across its long direction. The tile is held on four
edges, 135 x 105 mm clear:

- A corner tile allows 13.5 kg.
- A middle-column tile (150 mm clear between the seam joists) allows 13.0 kg. That tile governs.
- Both values were checked by hand against the Timoshenko plate table.

**Option results now store printed hours** and how they were found (`hours_basis_json`, a new column). These use the
stated 8 g/h default, because no device rate is held.

**Registration:**

- `ShelvingScenario` in `feature_imports`, `defClassList` and the manifest.
- `shelving_scenario_seed.py`, appended to the shelving seed pairs.

**Ruled and done** (Dustin: "yes"): the end plates under a mid rail are now one shared plate (`mid_joist_plate`,
default `'shared'`). Every joist is now checked for overlaps, so the old layout (`'separate'`) shows its 6 invalid
joints. With `support_joists=1` there are now 0 invalid joints, where there were 9. See TEST_SHELVING_R1.md, update.
