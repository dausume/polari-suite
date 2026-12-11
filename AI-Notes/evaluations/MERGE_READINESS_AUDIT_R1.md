# Merge readiness audit R1: `econ/mech-app-20261126` into `main`, 2026-11-29

## Scope and setup

**What was audited.**
- Branch `econ/mech-app-20261126` of Polari-Framework, HEAD `7a56a185c`.
- `origin/main` (`9f96fca54`) and `origin/dev` (`b28068d5f`) are both ancestors. The branch is 477 commits ahead
  of main and 185 ahead of dev, so the merge is a fast-forward with no textual conflicts.
- The question is Dustin's goal (B): is the material model, and the rest of the object model, coherent enough with
  the rest of Polari that merging mech into main will not break it.

**Where it ran.**
- Detached worktrees under `~/opt/merge-audit/`:
  - `framework` is the branch as is;
  - `base-dev` and `base-main` are the baselines;
  - `fixcheck` is the branch with the fixes below.
- Everything ran on econ, on the host. There was no docker and no `pol`, and the in-container selftests were not
  run.
- Other sessions ran Blender and FreeCAD jobs the whole time (load 8 to 13 on 4 cores), so every timing below is
  inflated and only roughly comparable.
- Logs are in `~/opt/merge-audit/logs/`, and the CRUDE table dumps are in `~/opt/merge-audit/dump/`.

## Verdict

**Yes, after the fixes named in B1 to B3.** The branch boots with every module and all 74 come online. Seeds load
without duplicate rows, and the materials data in the core is internally coherent. Nothing that an existing module,
page or the frontend depends on was renamed or removed. Untouched modules behave exactly as on `dev`.

Merged exactly as it is, it would ship three defects:

- **B1.** One new row class (`ShelvingScenario`) whose database table can never be created, so its rows are lost
  on every restart.
- **B2.** `moduleService.selftest_manifests` passes 23/25 on dev but 22/25 on the branch: three manifests no longer
  describe their modules.
- **B3.** Two more selftests that pass on dev fail on the branch. Both are stale lists (`polariapps.apps_selftest`
  129/131, `polariApiServer.selftest_outbound` 60/61).

All three are fixed and verified in `~/opt/merge-audit/fixes.patch` (uncommitted in `fixcheck`).

The most important non-blocker is R1. On a database that `dev` already made, the boot does not write the new
material-model links into the old mirror rows. Nothing reads wrong values today, because every reader still falls
back to its mirror. But the core is not linked on upgraded deployments, and the mat-10 flip would break there. That
needs Dustin's ruling before mat-10, not before the merge.

## Boot results (all run)

Server started with `initLocalhostPolariServer.py` through `~/opt/merge-audit/scripts/boot.py`, with
`POLARI_LAZY_BOOT=on` and `POLARI_MESH_AUTOCONFIG=false`, its own ports and a fresh `DATABASE_PATH`.

| boot | tree / DB | result |
|---|---|---|
| first, all modules | branch, fresh DB (`db/branch-all`) | listening at 2579 s; core data 43.9 s; **74/74 modules online**, `/api/health` 200. One error only: `CREATE TABLE failed for ShelvingScenario` (B1). No import or registration error; all 1018 classes typed, 1018 CRUDE endpoints. |
| second boot, same DB | branch | `BOOT COMPLETE: 74/74`. No duplicate rows (CastingStage 8, MasterFeedstock 5, material values 1385, sections 661 all unchanged). Same ShelvingScenario error, and the ShelvingScenario row written in boot 1 is gone (0). Not a strict no-op: 49 clock-hand MatrixEquation/MatrixDefinition rows appear (derived shape rows that were refused on boot 1), and the motors clock seeds rewrite 12 `MotorPartDefinition` rows (`function`, `shape_units`: ClockAssemblySeed vs ProductSeed). Both are in modules this branch does not touch. |
| upgrade: branch on a copy of the dev-made DB | branch, `db/upgrade-from-dev` | `BOOT COMPLETE: 74/74`. No errors except ShelvingScenario. Data drift: see R1. |
| prod module list (`POLARI_MODULES=polariapps,appstore,islemesh,terms,scoring`) | branch and dev, fresh DBs | both `BOOT COMPLETE 5/5`, no errors. Branch: core 127 s. Dev: core 84 s. The branch seeds 87 mech + 6 mathshapes AnalysisDefinition rows and the mech-rendering / mech-library / mechanical / pot-flow pages into that lean instance, although those modules are off (R5). |
| shelving + shopprofiles disabled | branch, fresh DB | `POLARI_MODULES` = every package except shelving, shopprofiles and testing. Listening at 1871 s; `BOOT COMPLETE: 73/73`; **no errors at all** (the ShelvingScenario error goes with shelving). Mech still works: `mech-run-capability-coverage` (valid) and `mech-run-material-view` return `ok`. `mech-run-part-feasibility-for-profile` with `dustin` refuses honestly: "no AccessProfile named 'dustin' (mech seeds none; a sample-profile module such as shopprofiles does)". AccessProfile and ToolAccess have 0 rows; ManufacturingCapability 5 and ManufacturingLimit 23 (voron's only); the 7 shelving analyses are not seeded. |
| dev baseline, all modules | dev, fresh DB | listening at 1813 s; core data 27.0 s; `BOOT COMPLETE: 71/71`, no errors |

**CRUDE answers on the branch first boot** (`GET /<Class>`, HTTP 200, row count). Each class is compared with dev
where the class exists there.

- **mech:**

  | class | rows |
  |---|---|
  | MechPartFamily | 29 |
  | MechPartVariant | 414 |
  | MechExtrusionProfile | 18 |
  | MechFeatureKind | 21 |
  | MechAssembly | 3 |
  | MechMaterialOption | 53 |
  | ManufacturingCapability | 13 |
  | ManufacturingLimit | 63 |
  | AccessProfile | 3 |
  | ToolAccess | 19 |
  | MechAssemblyOperation | 0 |
  | MechBeamStudy | 0 |
  | MechBeamStrategyResult | 0 |
  | MechAppPiece | 8 |
  | ShapeAnchor | 2 |

  The empty tables are filled by analyses.
- **shelving:** ShelvingDesign, ShelvingScenario, ShelvingGridLayout and ShelvingCostResult all have 0 rows
  (results only). After one `shelving-run-design-for-scenario` run there is 1 row of each.
- **Materials core:**

  | class | rows on the branch |
  |---|---|
  | MaterialsScienceMaterial | 172 (dev 51) |
  | MaterialSection | 661 |
  | MaterialPropertyValue | 1385 |
  | MaterialConstituent | 29 |
  | MaterialPhysicsRequirement | 28 |
  | MaterialPropertyMeaning | 130 (dev 32) |

- **Same as dev:**
  - electronics: BoardDefinition 33, BoardModel 9, ElectronicDeviceDefinition 3, SemiconductorProfile 7,
    LogicBlockDesign 2, CircuitDefinition 4;
  - casting: MoldDefinition 2, CastingStage 8;
  - waxprint: PrinterAssembly 3, PrintCondition 6;
  - magnetics: MagneticCircuit 3, MagneticPowder 7;
  - motors: MotorDesign 6, MotorPart 34;
  - supplychain: SupplyNode 8;
  - MathShape 277, GearTrain 2, RoutingDefinition 6, RoutingOperation 16.
- **Different from dev, and expected from the branch's changes:**

  | class | dev | branch | why |
  |---|---|---|---|
  | PriceCitation | 65 | 68 | 3 new citations from 2026-11-29 |
  | SupplySourceProfile | 49 | 51 | two new suppliers: aspen-fasteners and prusa-research |
  | PrinterDefinition | 1 | 2 | `voron-0.2-120` added |
  | PartComponentDefinition | 9 | 18 | the `pc-mech-*` components |
  | InterfaceDefinition | 8 | 20 | added by mech |
  | DisplayDefinition | 151 | 155 | new pages mech-library, mech-rendering, mechanical, pot-flow |
  | AnalysisDefinition | 29 | 129 | new analyses |
  | SolutionDefinition | 51 | 151 | new solutions |

**Analyses through the normal no-code path** (`POST /executeSolutionStepped`). All returned HTTP 200 and `ok`.

| module | solution | result |
|---|---|---|
| mech | `mech-run-part-feasibility-for-profile` (extrusion-2020-L500, dustin, pla) | 0.9 s |
| mech | `mech-run-capability-coverage` (sovol-sv08-fdm) | `valid` |
| materials | `mech-run-material-view` (pla) | 0.8 s |
| materials | `mech-run-material-coverage` (aluminium-6063) | 55 s |
| shelving | `shelving-run-design-for-scenario` | `met`, **726 s** (R4) |
| untouched | `AdditionTester.test_addition` and `solid-ball-achievable` | identical output to dev |

While the 726 s shelving run held the single-writer lease, every other solution was queued and came back
`errored: queued by the single-writer policy` (R4).

**Start-up time.** Branch phase 0 (typing, routes, building the object tree) took 2579 s to listen, against 1813 s
for dev. The two boots partly overlapped on a loaded machine. The time goes into `addNewBranch` /
`getTuplePathInObjTree` recursion while `polariServer` is attached to the manager (stack dumps:
`logs/stack-*.txt`). This core cost grows with the number of classes and endpoints, and the branch adds about 120
classes (R6).

## Blockers

### B1. The `ShelvingScenario` table is never created, so its rows are lost on restart

- **What breaks:** `modules/shelving/objects/shelving/ShelvingScenario.py` has a field named `constraint`.
  - The DB layer quotes every column name, except lines it takes for table constraints.
  - `polariDBmanagement/sql_keyword_guard.py` `_CONSTRAINT` matches `^CONSTRAINT\s`, so the column definition
    `constraint TEXT` is left unquoted.
  - `CREATE TABLE` then fails with `near ""capability"": syntax error`. The MariaDB adapter uses the same helper.
- **Evidence (run):**
  - Boot logs, all four branch boots: `[DB] CREATE TABLE failed for ShelvingScenario` and `FAILED to create table
    for ShelvingScenario`.
  - After `shelving-run-design-for-scenario`, `GET /ShelvingScenario` returned 1 row in memory, but the sqlite file
    had no such table. After the restart (second boot) the row was gone.
  - `polariDBmanagement.selftest_sql_keyword_guard`: dev 6/6, branch 5/6. The failing check is "every row class
    (1029) creates its table and saves a row ... ShelvingScenario".
- **Smallest fix (made, fix 2):** a line counts as a named constraint only by its shape,
  `^CONSTRAINT\s+\S+\s+(PRIMARY KEY|UNIQUE|FOREIGN KEY|CHECK)`. That is the rule the module's own docstring states
  ("told apart by its SHAPE, never by its first word alone").
  - Verified: `selftest_sql_keyword_guard` 6/6 and `selftest_db_adapters` 34/34.
  - Remaining edge: a column named `constraint` whose type text continues with `PRIMARY KEY` would still be taken
    for a constraint. That cannot happen here: the primary key is `id`.
  - Alternative: rename the field in shelving (`governing_constraint`). That leaves the core bug for the next
    module.

### B2. `moduleService.selftest_manifests`: dev 23/25, branch 22/25

- **What breaks:** the check "manifests agree with files + core tables" (`moduleService.manifests.conform`) passes
  on dev, which has zero drift in any module. On the branch it fails:
  - **mech:**
    - 253 `custom/` files are not in the manifest;
    - 18 `custom/*_selftest` files sit under `files.selftests`, where the scan says `custom`;
    - the 3 mech API classes are missing from `classes`;
    - `imports` names `mech.mech_frame_corner_seed`, which `feature_imports.py` does not (its analyses are seeded
      through `mech_motion_seed` seed pairs, so nothing is lost at boot);
    - the `pages` are out of order.
  - **aquaponics:** `custom/bottom_feed_design` and `custom/soil_pulse` are missing, and `imports` is out of order.
  - **mathshapes:** `custom/perimeter_channel` is missing.
- **The other two failing checks:**
  - "every objects/ class is registered in defClassList" fails on dev too, and the branch makes it better. Dev names
    mech, mathshapes, cmod and instruments; the branch names only cmod (10 classes) and instruments
    (`InstrumentAccuracy`).
  - "ea-0 catalog resolves board -> board-engines" is identical on both (no binding row on a host).
- **Smallest fix (made, fix 1):**
  1. Regenerate with the repo's own tool: `python3 -m moduleService.manifests generate mech aquaponics mathshapes`.
  2. Put the top-level `selftests` sweep lists back as they were. Plain regeneration would silently drop 8 mech
     `custom/` selftests (`material_core_selftest`, `extrusion_rows_selftest`, ...) from the sweep.
  3. Keep aquaponics' 2-space indent.
- **Verified:** `selftest_manifests` 23/25 (the dev level), and `conform` reports no drift in any of the 79
  modules.

### B3. Two stale lists

- **`polariapps.apps_selftest`: dev 131/131, branch 129/131.**
  - The branch adds the discipline app `app-mech-assembly` and updated the "twelve discipline apps" check.
  - It left two counts unchanged: "nav payload covers all 20 apps" (now 21) and "discipline apps sort before
    use-case apps" (index 11, now 12).
  - Fix 4 updates both counts; the test then passes 131/131.
- **`polariApiServer.selftest_outbound`: dev 61/61, branch 60/61.**
  - The new host script `tools/mech_reference/grabcad_fetch.py:40` calls `urllib.request.urlopen` directly.
  - Fix 5 lists it in `KNOWN_STRAGGLERS` with a host-side-script reason, like the cmod CLIs; the test then passes
    61/61.
  - **Dustin's call:** whether a GrabCAD downloader driven by a browser cookie belongs in the framework repo at
    all. Its own docstring says the licence is unconfirmed (see the source-licence rule).

## Risks that are not blockers

**R1 (high): upgraded deployments do not get the new core links.** This was run: the branch booted on a copy of
the dev-made database, and its dumps were compared with a fresh branch boot (`scripts/rowdiff.py`,
`scripts/parity.py`).

- **Why:** the main seed pass (`polariServer` "SeedSimSpace3D", which carries `MAGNETICS_SEED_PAIRS`,
  `WAXPRINT_CORE_SEED_PAIRS`, `MECH_SEED_PAIRS`, the Material3D seeds, and voron's and kirimoto's) only inserts
  missing names. For a row that already exists it changes only `_converge` fields and pages.
- **Mirror rows that stay as dev left them:**
  - **MagneticMaterialOption:** 30 of 33 keep `msci_material_ref = ''` and 4 lack `msci_condition`. As a result:
    - `opt-alumina` resolves to `alumina-geopolymer` again (the corrected ref is lost);
    - `opt-plain-geopolymer` and `opt-copper-magnet-wire` resolve to nothing;
    - `material_view.value('opt-fired-ferrite-ceramic', density)` gives the L0 range 3500 to 4900 (mid 4200)
      instead of 3400.
  - **Material3DDefinition:** none of the 9 substance rows gets `msci_material_ref` / `msci_condition`.
  - **WaxFeedstockDefinition:** none of the 4 rows gets `material_ref`. All 44 of its parity values become
    unresolvable.
  - **DeviceMaterialDefinition:** none of the 8 rows gets `msci_condition`.
  - **MaterialPropertyMeaning:** 8 rows keep their old `aliases_json` / `directional`.
  - **PrinterDefinition:** `voron-2.4-350` keeps `bed_z_mm` 340; Dustin's ruling is 310. Same for the kirimoto
    SlicerProfile.
- **Rows that do converge:**
  - MaterialsScienceMaterial aliases (51 rows);
  - casting's MasterFeedstock and CastingMaterialThermalProfile (casting's own upsert path);
  - all new core rows (sections, values, constituents).
- **Why nothing breaks today:** `magnetics.custom.material_core.option_value` falls back to `properties_json`.
  All 216 magnetics reads give the same numbers on the upgraded and the fresh database (only int vs float
  formatting differs). The waxprint, casting and printing readers still read their mirrors.
- **When it breaks:** the core is not wired on any deployment created before the merge, and mat-10 (core-first,
  retire the mirrors) would change values there.
- **Fix (not made, needs a ruling):** add `_converge` lists for the code-owned link fields, or a one-shot
  convergence analysis, before mat-10. The link fields are `msci_material_ref`, `msci_condition` and
  `material_ref` on the six facet tables and Material3D, plus `bed_z_mm`.

**R2: the 64 UNLISTED and 6 PACKAGED-UNRUN mech selftests.**
- `tools/selftest_sweep/derive.py` has no findings on dev. On the branch it finds 70 mech selftest files that no
  manifest sweep runs.
- 40 branch-only tests fail on a clean host:
  - 27 need machine-local artefact paths (`KeyError: 'CHASSIS_ARTIFACT_ROOT'`, `IDLER_REVIEW_ROOT`,
    `SPACER_PACKAGE` ...);
  - others need `trimesh`, `FreeCAD`, `bpy` or `pybullet`;
  - 3 fail with `IndexError: pop index out of range` (`chassis/loose_study`, `chassis/slot_loading`,
    `voron/specimen`).
- None of these is a regression, but they would fail in CI or in-container if listed.
- Which belong in the sweep is Dustin's call.

**R3: new custom API doors, against the 2026-11-26 rule** (they predate it and are kept as "doors").
- **mech:**
  - `/api/mech/assembly-bench/*`: 8 routes, `bench_api.py`;
  - `/api/mech/parametric/{families,preview,generate}`;
  - `/api/mech/implementations*`;
  - `/api/mech/part-categories*`.
- **mechanical:** `/api/mechanical/*`.
- **aquaponics:** `/api/aquaponics/pot-flow/*`, 9 routes, `pot_flow_api.py`, registered in
  `polariApiServer/module_endpoints.py`.
- Bench analyses (`mech-run-bench-*`) exist as the replacement, so retiring the doors is Dustin's call after
  parity.

**R4: very long analyses block every no-code run.**
- `shelving-run-design-for-scenario` held the single-writer lease for 726 s, and other solutions were queued
  meanwhile.
- The time goes into object-tree insertion (each new row walks the tree), and it grows with the tree size (27.7k
  instances after boot).

**R5: rows of switched-off modules on lean instances.**
- With the prod module list, the branch seeds 93 AnalysisDefinition rows and 4 pages of modules that are off (mech,
  mathshapes, mechanical, aquaponics). Dev seeds 2 such rows.
- The pages then point at classes that 404.
- The cause is gating by class, not by row: AnalysisDefinition and DisplayDefinition are core classes.

**R6: boot time.**
- Phase 0 is about 40% longer than dev under similar load.
- The two full boots never ran under equal load, so this is indicative only.

**R7: cross-module couplings not declared in `requires`** (all found by reading; most are guarded).
- **aquaponics imports mech.**
  - `custom/pot_components.py:4-5` imports mech at the top of the file. It is only reached through
    `pot_flow_api`, behind `feature_available("mech")`.
  - aquaponics' `requires` and `FEATURE_REQUIRES` do not name mech.
- **mathshapes imports aquaponics** (`shape_modify.py`). This is pre-existing and declared.
- **tensormath imports magnetics** (`fem_field.py`, guarded try/except). This is pre-existing in kind.
- **mechanical imports mech and islemesh.**
  - mech is declared.
  - islemesh is not declared (`mechanical_api.py:81`).
- **shopprofiles rows point at voron's capabilities.**
  - ToolAccess `capability_ref` values `sovol-sv08-fdm` and `starter-voron-0.2` refer to voron's rows.
  - `shopprofiles.requires` names only mech.
  - With voron off, those ToolAccess rows dangle (reading).
- **Selftests importing other modules:** shelving imports mech, shopprofiles imports mech, magnetics and motors
  import mech's material seeds, motors imports gears. These are allowed, but they tie the selftests together.
- **Status mismatch:** `/api/modules/status` reports `shopprofiles: disabled` even with every module on (it owns no
  classes), although its 3 AccessProfile and 19 ToolAccess rows are seeded.

**R8: the material-model page cannot simply be added to the page list.**
- `mech.mech_material_model_page` is named and routed `materials`, the same name and route as materialsScience's
  Materials home (`msci_pages_seed.py:28`).
- Pages upsert by name, so adding it to the server page list (the known gap) would overwrite that page. It needs a
  new name first.
- The extrusion page `mech-beams` has no such clash. It is added in fix 3: an optional fix, verified to import, and
  not boot-tested.

**R9: direct DB writes and private stores in new code.**
- `mech/custom/visualization/engine.py:25` calls `db.saveInstanceInDB` (new on the branch).
- `mech/custom/motion_runs.py` `_upsert` does the same (known).
- `mech/custom/bench_store.py` keeps an optional private sqlite store (`POLARI_BENCH_STORE=sqlite`; the default is
  rows).
- The core seed pass itself also writes directly. That is not the branch's doing.

**R10: the GitHub repo `polari-module-mech` does not exist** (`git ls-remote`: not found), but it is named in
`polari-modules.json` (same on dev).
- `push-all-dev.sh --push` would try a subtree split of mech, now about 46 MB because of the reference STEP files.
- The new modules `shelving`, `shopprofiles` and `mechanical` have `repo: ""`, which the publisher skips.
- No file is over 20 MB; the largest is `reference/desk/desk-proto.step` at 163k lines.
- The STEP files are not in `.dockerignore`, so the image grows by about 46 MB.

**R11: promotion order.**
- `polari-jenkins/promote.sh` refuses `main` unless `dev` and `test` already contain the commit.
- Fast-forward `dev` first (it is a clean fast-forward), then `test`.

**R12: the Mechanical page links to `/assembly-bench?design=...`, which the suite's Angular frontend (dev
`4cbebf4`) does not have.**
- The link is dead until that frontend lands.
- All the other new pages are generic DisplayDefinition rows.

## Pre-existing problems the merge neither causes nor fixes

**The three known failures, confirmed by running them:**

| test | main | dev | branch | branch after fixes |
|---|---|---|---|---|
| `moduleService.selftest_manifests` | 8/9 (older test) | 23/25 | 22/25 | 23/25 |
| `moduleService.selftest_lazy_imports` | 23/23 | 22/23 | 22/23 | 22/23 |
| `moduleService.selftest_app_taxonomy` | 9/9 | 8/9 | 8/9 | 8/9 |

- **`selftest_manifests`:** the branch adds one failing check (B2) and improves another; details are in B2.
- **`selftest_lazy_imports`:** the failing check is "FEATURE_REQUIRES keys/values are known feature modules". The
  unknown value is `composition`, which is required but not in `FEATURE_MODULES`. The branch is slightly worse:
  `mechanical` now also requires it (dev: mech only).
- **`selftest_app_taxonomy`:** the failing check is "every module is mapped and every manifest declares a
  category". Dev fails on `['instruments', 'mech']`; the branch fails only on `['instruments']`, so it is better.

**44 other selftests fail identically on dev and on the branch.**
- **Groups:**
  - cmod: 16 (ngspice missing, Renode twin runs, timeouts);
  - testing: 4;
  - foodstate: 3;
  - board: 3 timeouts;
  - sifet: 2;
  - resources: 2.
- **Singletons:** accessControl cause_context, aquaponics system, cicd (prod profile file), cntfet, collab,
  computelod (sky130 cache), instruments worker, kirimoto (`KeyError: 'published'`), mathproofs, reticulum,
  security, suiteapps.
- **Check names:** `logs/regression_table.txt`.

**Copper is seeded twice with different identity content.**
- Two seeds create the core material `copper`:
  - `computelod` (dev): "Copper (interconnect candidate)";
  - `magnetics` (new on the branch): "Copper", alias `opt-copper-magnet-wire`.
- The insert-only pass keeps whichever comes first (computelod), so magnetics' alias is dropped. `opt-copper-magnet-wire`
  still resolves through the facet row.
- `aluminium` from computelod sits next to mech's `aluminium-6061-t6` without a clash.
- Not a break, but two modules contributing one core identity is the coherence problem mat-10 must settle.

**Duplicate seed names that predate the branch:**
- cmod: 7 `TargetDefinition` names and 4 `RegisterAssignment` names;
- hwnocode: `uno-button-clock.backend` twice.

**Other pre-existing behaviour:**
- `waxprint` manifest import `waxprint:sim_seed` is missing (same on dev).
- 255 Register converges and the motors clock-seed rewrite on every restart.

## Materials model coherence (the heart of B)

All of this is from the live rows of the branch's first boot (`dump/branch-boot1`) unless marked "reading". The
per-module reader survey is by reading, with file:line evidence, and was done by a sub-agent.

### (a) Who has material rows, and what they read

| module | own material rows or fields | linked to the core | contributes to the core | readers today |
|---|---|---|---|---|
| mech | MechMaterialOption (53), RenderingMaterial (0), MechMaterialPreference; `material_ref` on extrusion beam / profile / fitting; `MechPartInstance.material_option_ref` | `msci_material_ref` on all 53 | yes: 66+ cores (`material_core`, `material_printing*`, `material_appearance`) | **core**: beam_strategy_study, joint_fastening, panel_load, extrusion_rows, bom_cost. **mirror**: friction pairs (joint_fastening:23), `material_registry:345` density |
| magnetics | MagneticMaterialOption (33), MaterialUseRole, `BlockPlacement.material_ref` | `msci_material_ref` + `msci_condition` | yes: 32 cores, 216 entries | **both**: `option_value`, core first then mirror (material_core.py:257). **mirror**: magnet_layout:371, magnet_api. **constants**: magnet_analysis:21 |
| motors | `MotorPartDefinition.material_ref` | through the magnetics options | no | **both**: motor_stress (+ contact_wear, lifecycle_cost). **mirror**: motor_designer `_prop` and its users. **constants**: motor_winding copper (1.724e-8 ohm m, 0.00393 /K, 8960) |
| casting | CastingMaterialThermalProfile (2), MasterFeedstockDefinition (5) | `material_ref` + `msci_condition` | yes: 63 values | **mirror**: chain_analysis, wax_feasibility, pour_loading, nesting, demold |
| waxprint | WaxFeedstockDefinition (4), DeviceMaterialDefinition (8) | `material_ref` / `msci_condition` | yes: 75 values | **mirror + constant defaults**: melt_analysis, bead_analysis |
| materialsScience | ThermalProcessingProfile (23), MaterialScaleDefinition L0 parameters | (is the core) | yes: process seed, L0 values | **mirror**: thermal gate (`profiles_from_core` exists, equal for all 23) |
| simSpace3D | Material3DDefinition (89), MaterialPhaseAppearance | `msci_material_ref` on 9 substance rows | yes: appearance | rendering only |
| tensormath | FEMFieldState | n/a | no | **both**: tensor_ops, fem_field |
| composition | `PartComponentDefinition.material_ref` + condition | yes | no | **both**: data_refs core value, else properties_json |
| printing_suite | MaterialLot, `PrintProfile.material` (free text) | by text (`resolve_text`) | no | none |
| gears | `GearDefinition.material_ref` | yes | no | **constant**: planetary.py:178 density 2700 |
| shelving | `.material` strings | by name | no | core |
| aquaponics | `PotDefinition.material_name`, SoilDefinition | by name | pots through L0 rows | own rows |
| materials_science (legacy) | Material, RawMaterial, ReferenceMaterial and 17 more | not registered at boot | no | none |
| pspp, foodstate, biomining | MaterialState, FoodMaterial, `BiomineralProduct.material_ref` | by name / no | no | own rows |
| supplychain, kirimoto | no material rows | n/a | n/a | n/a |
| electronics (board, pcb, electrodevice, cntfet, sifet, computelod) | see (f) | mostly no | computelod creates MSM identities only | constants and own rows |

### (b) Value-by-value parity: mirror vs core, on live rows (run, `logs/parity-branch-boot1.txt`)

Each mirror value was read the way its readers read it: `material_view.value(option name, old key)`, or the
module's own migration mapping for casting and waxprint.

| mirror | equal | different | missing in core |
|---|---|---|---|
| MechMaterialOption | 289 | 0 | 0 |
| MagneticMaterialOption | 215 | 0 | 1* |
| CastingMaterialThermalProfile | 8 | 0 | 0 |
| MasterFeedstockDefinition | 55 | 0 | 0 |
| WaxFeedstockDefinition | 44 | 0 | 0 |
| DeviceMaterialDefinition | 35 | 1 | 4 |

\* `opt-galvanized-bio-steel` `weibull_modulus` is declared not-applicable on both sides. It is consistent, not a
gap.

**The worst disagreement (waxprint).**
- `aluminum-chamber` and `aluminum-bed` are two device rows of one core material (`aluminium-6061-t6`) under one
  condition (`wax-print`). They share a single `bedAdhesionFactor` value: the core holds the bed's 0.4.
- The chamber row's 0.5 is only its class default. It was never seeded, and the mirror shows it.
- The 4 "missing" values are the same default (0.5) on the nozzles and auger, which the core rightly does not hold.
- So the core is right, but it cannot tell two parts of one material apart. A part-specific property is sitting
  in a material section.

**Checks across every value row (run).**
- no duplicate (material, section, condition, property, direction) keys;
- no section without its material;
- no property stored in two units, and no unit differing from the vocabulary's canonical unit;
- no property outside the vocabulary;
- no cited or measured value with an empty source;
- every `msci_material_ref` / `material_ref` resolves; the waxprint `brass` / `aluminum-6061` refs resolve as
  aliases;
- no alias is claimed by two materials, and no alias equals another material's name.

**Materials on one side only.**
- 28 core materials have no sections at all. They are identities only: dopants, bio-salts, `stainless-steel`,
  `aluminium`, `tungsten`, `titanium-nitride`, `silicon-nitride`, `silicon-dioxide-thermal` ...
- Every mirror row maps to a core.
- 16 core materials have more than one contributor, for example:
  - `alumina-ceramic`: magnetics + materialsScience;
  - `aluminium-6061-t6`, `stainless-304`, `ptfe`, `brass-leaded`: mech + waxprint;
  - `pla`: casting + mech;
  - `copper`: magnetics + motors;
  - `ndfeb`: magnetics + mech.

  These are kept apart by condition, as the plan intends.

### (c) Collisions and re-pointing

- **`copper`:** two contributors seed this identity with different content (see pre-existing).
- **`opt-alumina`:** on a fresh database it points at `alumina-ceramic` with condition `opt-alumina`, as R1 of the
  plan intends. `magnet_seed.py:991` still says `alumina-geopolymer`; `material_core.CORRECTED_REFS` fixes it in
  the seeded copy.
- **Upgraded databases** keep the old pointer (R1).
- **The `materials` page:** see R8.

### (d) Coverage (run, `material_coverage.evaluate` over 172 materials x 28 physics, `logs/coverage-branch-boot1.txt`)

**Totals:** valid 75, provisional 422, invalid 4196, excluded 123. Most "invalid" grades are a physics that does
not apply to that material (magnetostatics for PLA, for example) and was not declared not-applicable.

**By contributor:**

| contributor | materials | valid | provisional | invalid | excluded |
|---|---|---|---|---|---|
| mech | 60 | 62 | 169 | 1338 | 111 |
| materialsScience | 30 | 2 | 37 | 789 | 12 |
| magnetics | 25 | 0 | 96 | 604 | 0 |
| no sections | 28 | 0 | 1 | 783 | 0 |
| waxprint | 6 | 0 | 27 | 141 | 0 |
| casting | 4 | 0 | 6 | 106 | 0 |
| shared materials (by pair) | 19 | 11 | 91 | 435 | 0 |

**By physics, the ones that matter:**

| physics | valid | provisional | invalid | excluded |
|---|---|---|---|---|
| mass-inertia | 5 | 100 | 67 | 0 |
| linear-elastic | 1 | 51 | 108 | 12 |
| strength-ductile | 0 | 24 | 136 | 12 |
| thermal-conduction | 2 | 12 | 158 | 0 |
| fdm-printing | 0 | 7 | 164 | 1 |
| electrical-conduction | 0 | 15 | 157 | 0 |
| electrostatic | 2 | 0 | 170 | 0 |
| rendering-pbr | 0 | 0 | 172 | 0 |
| core-loss | 0 | 0 | 172 | 0 |
| hazard-screen | 53 | 0 | 119 | 0 |

No evaluation raised an error. `mech-run-material-coverage` wrote 35 MaterialCoverage rows.

### (e) Cross-module references by name

All of these were run on live rows:
- all 129 AnalysisDefinition `callable_ref`s import;
- every analysis named inside the 151 SolutionDefinitions exists;
- the 22 analyses that shelving and mech call by name through `call_analysis` exist;
- every capability ref in voron and shopprofiles seeds resolves.

The exceptions are when a module is off:
- shopprofiles rows point at voron (R7);
- pages of off modules are seeded on lean instances (R5).

The shelving-and-shopprofiles-off boot is in the boot table.

### (f) Can electronics use the core today? (reading, sub-agent survey)

- **Vocabulary keys that already exist:**
  - electrical: electricalResistivity, electricalConductivity, relativePermittivity, dissipationFactor,
    dielectricStrength, surfaceResistance, bandGap, bandGapType;
  - thermal: thermalConductivity, specificHeat, thermalExpansion, meltingPoint, solidus, liquidus, glassTransition
    and more.
- **What electronics reads today:**

  | value | where | source |
  |---|---|---|
  | Cu resistivity | `board_details.py:47`, motor_winding | constant |
  | Cu thermal conductivity 401 | `pcb/thermal_spread.py:34` | constant |
  | Cu density / specific heat 8933 / 385 | `thermal_transient.py:40` | constant |
  | FR-4 in-plane conductivity 0.81, density 1850, specific heat 760 | pcb | constants |
  | FR-4 Tg | `fab_rules.py:44` | a string |
  | gate-oxide permittivity | electrodevice | old scale-row `parameters_json`, fallback 3.9 |
  | SolGelDielectric, CNT GateStack | sifet, cntfet | own rows |
  | Si properties (eps 11.7, Eg, chi, m*, mobility, v_sat) | `sifet/si_model.py` | constants |
  | SKY130 materials | computelod | MSM identities + `@L0-sky130` scale rows that `scale_l0_values` does not map into sections |

  FR-4 Dk/Df and solder melting points are read nowhere.
- **What is missing before the electronics merge:**
  - **core rows:** FR-4 and solder (SAC305 and others);
  - **values:** copper thermal conductivity and specific heat; silicon permittivity; the SKY130 values in sections;
  - **vocabulary keys:** resistivity temperature coefficient, carrier mobility, effective mass, electron affinity,
    saturation velocity, Fermi velocity;
  - **readers:** every electronics reader still has to be switched to `material_view`.
- **What is already in place:** the shape (section + value rows by vocabulary key, conditions, units) fits these
  properties without a schema change.

## Object-model rules across the branch diff

**Diff shape.**
- 1143 files: 1055 added, 88 modified, **0 deleted or renamed**.
- About 900k of the added lines are reference STEP files.
- Every removed `def` or `class` on modified files is a rename that keeps a compatibility alias
  (aquaponics `_evaporation_rate_ml_hr`) or a signature extension.
- New row fields are added before `manager=` (for example `MechPartVariant` `source_kind`, `source_ref` before
  `manager`, `strength_class` after it), so existing keyword construction and DB restore are unaffected.
  Positional construction is not used for these classes (reading).

**Custom APIs:** see R3. There are no other new `add_route` calls outside those files.

**Direct DB calls:** see R9.

**Cross-module Python imports introduced** (non-selftest):
- aquaponics imports mech (4 sites) and mathshapes;
- mechanical imports mech and islemesh;
- mech imports composition and mathshapes (declared);
- motors and tensormath import `magnetics.custom.material_core`.

Shelving, shopprofiles and voron import mech only in selftests. Mech does not import shelving or shopprofiles.

**Registration.**
- Every new row class is registered: 1018 classes typed at boot.
- The only unregistered `treeObject` classes that are not API classes are pre-existing: agro_forestry, cmod
  (10), instruments (1), materials_science (20), testing (opt-in).
- No class-name collisions between row classes. Only `CoverageAPI` and `AppsAPI` collide, and they are
  pre-existing API classes.
- All new `objects/` files hold one class each.

**Seed pairs.** Mech lists AnalysisDefinition and SolutionDefinition 18 times each, MaterialsScienceMaterial twice
and MaterialSection / Value 3 times. No row name repeats across them with different content.

**Manifests:** see B2 (fixed). The registry, `FEATURE_MODULES` and the manifests agree:
- every `featureModule` is in `FEATURE_MODULES`;
- `cicd` and `security` are missing from the registry, as on dev;
- `composition` is still not in `FEATURE_MODULES`.

**Pages.**
- Mech's extrusion and material-model pages are in the manifest and `feature_imports`, but not in the server page
  list. Fix 3 adds `mech-beams`; R8 explains why `materials` is held back.
- climate, motors, nutrition (4) and cntfet manifest pages are missing from that list, as on dev.

## Outside this repo (reading, sub-agent; `git ls-remote` run)

- **Submodule pins:** the suites pin the framework by sha (polari-suite rf-node pins `644680d6`; rf-node
  main/dev/test pin `9f96fca` / `c11eacd` / `e699296`). The merge changes nothing they check out until someone
  bumps a pointer.
- **CI:** there is no `.github/workflows` anywhere; CI is Jenkins in `polari-suite/polari-jenkins`. See R11 for
  promotion order and R10 for module publishing.
- **Python dependencies:**
  - Everything imported at boot is in `requirements.txt`: falcon, numpy, scipy, sympy, scikit-fem.
  - These are imported only lazily, under a guard, or by relay scripts, and are not in requirements:
    `trimesh`, `manifold3d`, `pybullet`, `OCC`, FreeCAD, `bpy`, `matplotlib`, `PySide`.
  - The stock image therefore cannot run those engines or the selftests that need them (R2).
- **Frontend:** nothing it uses was renamed or removed. The one dead link is in R12.
- **Docker:** the image grows by about 46 MB (R10); no compose or Dockerfile changes are needed.

## Tables

### Regression sweep (run)

Every `*selftest*.py` outside `upstream/` was run: 647 on the branch and 520 on dev. Each ran with
`PYTHONPATH=.:modules python3 -m <module>`, a 300 s timeout and parallelism 2.

| class | count | notes |
|---|---|---|
| same-pass | 470 | |
| same-fail (pre-existing) | 44 | listed above; failing checks in `logs/regression_table.txt` |
| both-fail, different score | 1 | `selftest_manifests` 23/25 → 22/25 (B2) |
| NEW FAIL | 4 | `selftest_sql_keyword_guard` (B1), `polariapps.apps_selftest` (B3), `selftest_outbound` (B3), `casting.casting_selftest` (see below) |
| fixed on branch | 1 | `cmod_task_plan_selftest` (timeout on dev, 56/56 on the branch: load) |
| new test, passes | 87 | |
| new test, fails | 40 | 27 missing machine-local env paths, 6 missing libraries (trimesh, FreeCAD, bpy, pybullet), 3 IndexError, plus timeouts re-run below |

**`casting.casting_selftest`** is not a regression. It timed out at 300 s in the sweep. Re-run alone with a
1500 s timeout: branch 174/174 in 290 s, dev 174/174 in 258 s.

**Branch-only tests that timed out, re-run with 1800 s:**

| test | result |
|---|---|
| `mech.custom.extrusion_rows_selftest` | OK (460 s) |
| `mech_beam_split_selftest` | 36/36 |
| `mech_beam_strategy_selftest` | 66/66 |
| `mech_bom_cost_selftest` | 20/20 |
| `mech_flat_slot_selftest` | 64/64 |

| `mech_gridfinity_selftest` | 36/36 (759 s) |
| `mech_panel_load_selftest` | 39/39 |
| `mech_shelf_selftest` | 42/42 (1543 s) |
| `mech_stowage_selftest` | 19/19 |
| `shelving.shelving_selftest` | 23/23 (1006 s) |

All ten pass. They are slow enough that the in-container sweep will need longer timeouts: `mech_shelf` takes 26 min
under this load.

**Side effect:** `cmod` selftests rewrite the tracked file `modules/cmod/custom/glue_builds/uno-sim-rig-graph.json`
(`proven_at`). This happens on dev as well. Both worktrees were reverted.

**The R1 §7 baselines and the material slices on the branch:**

| selftest | result |
|---|---|
| `mech_catalog` | 64/64 (63 in R1; one check added) |
| `mech_material` | 53/53 |
| `mech_assembly` | 96/96 |
| `mech_motion` | 41/41 |
| `mech_analysis` | 25/25 |
| `material_core` | OK |
| `mech_rotary` | OK |
| `magnetics.material_core` | 23/23 |
| `motor_stress_core` | 6/6 |
| `fem_field_core` | 4/4 |
| `casting.material_process` | 149/149 |
| `waxprint.material_process` | 215/215 |
| `material_printing` | 86/86 |
| `material_printing_more` | 52/52 |
| `printing_suite.material_ref` | 8/8 |
| `materialsScience.selftest_material_process` | 196/196 |
| `selftest_material_model` | 13/13 |
| `selftest_scale_l0_values` | 14/14 |
| `selftest_material_appearance` | 9/9 |
| `shopprofiles` | 32/32 |
| `shelving_gridfinity` | 12/12 |
| `voron` | 16/16 |
| `voron_capability` | 14/14 |

**On `origin/main`, run only for the tests that matter here:**
- `polariapps.apps_selftest`: 131/131;
- `selftest_outbound`: 60/61 (four other stragglers, older guard);
- `selftest_sql_keyword_guard`: does not exist on main;
- the three known tests: see the pre-existing section.

### fixes.patch (`~/opt/merge-audit/fixes.patch`, against `7a56a185c`; applied uncommitted in `fixcheck`)

| fix | files | what it does | verified by |
|---|---|---|---|
| 1 (B2) | `modules/{mech,aquaponics,mathshapes}/polari-app.json` | regenerated with `moduleService.manifests generate`; top-level `selftests` sweep lists kept as they were; aquaponics indent kept | `selftest_manifests` 23/25; `conform` 0 drift; `derive.py` still runs mech's custom selftests |
| 2 (B1) | `polariDBmanagement/sql_keyword_guard.py` | a named table constraint is recognised by its shape, not by a leading word | `selftest_sql_keyword_guard` 6/6; `selftest_db_adapters` 34/34 |
| 3 (optional, R8) | `polariApiServer/polariServer.py` | seeds the `mech-beams` page; the material-model page is left out, with a comment explaining why | module imports; not boot-tested |
| 4 (B3) | `modules/polariapps/apps_selftest.py` | counts 20 → 21 apps and index 11 → 12 | 131/131 |
| 5 (B3) | `polariApiServer/selftest_outbound.py` | lists `tools/mech_reference/grabcad_fetch.py` as a host-side straggler with a reason | 61/61 |

All five fixes were applied together in `fixcheck` and the affected tests were re-run
(`logs/fixcheck2-summary.txt`):

| test | result |
|---|---|
| `selftest_manifests` | 23/25 |
| `selftest_lazy_imports` | 22/23 (pre-existing) |
| `selftest_app_taxonomy` | 8/9 (pre-existing) |
| `selftest_sql_keyword_guard` | 6/6 |
| `selftest_db_adapters` | 34/34 |
| `apps_selftest` | 131/131 |
| `selftest_outbound` | 61/61 |
| `selftest_msci_pages` | 10/10 |

The patch is also split per fix: `~/opt/merge-audit/fix1-manifests.patch`, `fix2-keyword-guard.patch`,
`fix3-extrusion-page.patch`, `fix4-apps-selftest-counts.patch` and `fix5-outbound-straggler.patch`.

## What was run versus concluded by reading

**Run:**
- the full selftest sweep on the branch and on dev;
- the three known tests on all three trees;
- six server boots:
  - branch fresh;
  - branch second boot;
  - branch on a copy of the dev database;
  - branch with the prod module list;
  - branch with shelving and shopprofiles off;
  - and the dev fresh boot and dev prod-list boot as baselines;
- CRUDE reads and no-code analyses;
- parity, coverage, alias and unit checks on live rows;
- fresh-versus-upgrade row diffs;
- the manifest `conform` drift on both trees;
- `derive.py`;
- `git ls-remote`;
- every fix, verified.

**By reading** (with file:line):
- the reader survey per module and the electronics property list;
- cross-module imports and whether they are guarded;
- custom routes;
- direct DB writes;
- signature changes;
- the suite / CI / Docker / frontend findings;
- the claim that positional construction is not used.

**Not checked, and why:**
- **the in-container `pol modules selftest`:** not run (the agents did not use docker or `pol`; that was an agent's own restriction, not Dustin's instruction);
- **MariaDB:** no server; the guard fix is in the shared helper both adapters use;
- **tests that need FreeCAD, trimesh, PyBullet, Blender or ngspice:** those libraries are not available to this
  Python;
- **the mech-suite frontend:** its submodules are not initialised, and `~/mech-app` was off-limits;
- **whether `polari-module-mech` exists as a private repo:** "not found" without credentials can also mean private;
- **reliable boot timing:** the shared machine was loaded throughout.

## For Dustin to rule

1. **B1 fix:** the core guard fix (fix 2, recommended), or rename `ShelvingScenario.constraint`.
2. **R1:** converge the link fields on existing databases (`_converge` lists or a one-shot analysis) before mat-10,
   or declare that pre-merge databases are re-seeded.
3. **R8:** a new name and route for mech's material-model page (for example `material-model`).
4. **R2:** which of the 70 unlisted or packaged-but-unrun mech selftests join the sweep. Most need artefact paths or
   CAD libraries.
5. **R3 and R9:** when the bench, parametric, mechanical and pot-flow doors and the direct DB writes are retired.
6. **B3:** whether `tools/mech_reference/grabcad_fetch.py` stays in the framework repo.
7. **R7:** declare the undeclared couplings in `requires`: aquaponics → mech, mechanical → islemesh,
   shopprofiles → voron.
8. **R10 and R11:** create or blank `polari-module-mech`; fast-forward `dev` and `test` before `main`.
