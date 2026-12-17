# isle-core holiday work: review branch (Open Source Ecology machines, gas, arc mpm)

Written 2026-12-16 by the isle-core Claude so someone else can review and merge the isle-core holiday work
without taking the rest of dev-holiday (econ / pol-core work). Nothing here has been merged into `dev`.

## Branches

| repo | branch | base | content |
|---|---|---|---|
| Polari-Framework | `isle/holiday-review` | origin/dev 08d74449 | the 23 isle-core commits from dev-holiday (through mpm-8), cherry-picked in order (`-x` records each original sha) |
| polari-suite | `isle/holiday-review` | origin/dev | the three isle-core plan docs plus this note |
| polari-rf-node | none | | the framework pointer is set when the framework branch is merged |

On the framework branch, `modules/openmachines` is byte-identical to dev-holiday 2b28eb4a.

## What the framework branch adds

- **`modules/openmachines` (new module).** Every machine on the OSE wiki as rows:
  - 565 projects, 1525 specs (each with a metric value), 1046 files;
  - OSE machines as EngineeredItems;
  - gas and fuel streams (arc gas, D-gas-1);
  - a machine priority (D-mpm-1, bootstrapping);
  - shared module groups (D-mpm-2, Power Cube and hydraulics);
  - BOMs as shared stock sections and parts;
  - a category tree (D-mpm-3);
  - hydraulic parameter spaces with metric equations (D-mpm-4, objective chosen per study);
  - a compression report (MachineFootprint);
  - BOMs for LifeTrac v25 and LifeTrac 6, Power Cube VII and v17.11, CEB press v17.08 and v2509P (mpm-6 first used the 2011 BOM; mpm-6b replaces it under the version rule: most recent + most stable versions only).
  - Every number is cited.
- **`modules/mech`, additive only.** The `angle-section` parametric family is appended after `tslot-nut-sloped`. Nothing above it changes.
- **Small edits:**
  - `engineered_items/custom/item_view.py`: a qualified match keeps names that contain ':'.
  - Module registration in `moduleService/app_taxonomy.py`, `moduleService/module_loading.py`, `modules/polari-modules.json`, `polariApiServer/feature_imports.py` and `polariApiServer/polariServer.py`.

## Dependency: merge econ's experiment_optimization first

The openmachines selftest (check 21) builds ExperimentCampaign / Parameter / Target rows for a hydraulic study.
`openmachines_hydraulics.study_rows` builds them on request; they are not seeded. The module `modules/experiment_optimization` is not on dev.
It came in with econ's merge `ca21fd08` (econ/experiment-opt-20261211, commit 7e829210, arc exo-1).

- **Merge order:** econ's experiment_optimization first, then `isle/holiday-review`.
- **Without it:** checks 1 to 21 (Power Cube) pass, then the selftest stops at the import. The check was not relaxed.
- **materialsScience:** the selftest already treats it as optional (a `try` around the refinement-route rows).

## The one conflict, resolved

Commit `13c5f7e0` (mech angle-section) conflicted in `modules/mech/custom/parametric_parts_selftest.py`.
The family-list test there has a different shape on dev (HTTP-route test) than on dev-holiday (seeded-analysis test).

- **Kept:** dev's test as it is.
- **Changed:** `'angle-section'` added to its family set, and the comment updated to "= 11".

## Checked on `isle/holiday-review`

Host selftests, pure Python, no shared resource. `experiment_optimization` was copied from dev-holiday onto PYTHONPATH (scratch copy only, not committed).

| selftest | result |
|---|---|
| openmachines | ALL PASS |
| engineered_items | 33/33 |
| composition | 75/75 |
| mech parametric_parts (unittest) | OK |
| mech_furniture | 56/56 |
| mech_bracket_frame | 70/70 |

**Not done on this branch:** a scratch container boot. dev-holiday boots clean with this code (STATE rows of 2026-12-16 for mpm-4, spec-metric, mpm-5: SERVER READY, 0 tracebacks). Boot it again after merging onto dev + exo-1.

## Plans (suite)

- `AI-Notes/plans/OSE_MACHINES_SURVEY.md`: the OSE survey, waves 1 to 4 and ose-2/4.
- `AI-Notes/plans/GAS_HANDLING_PLAN.md`: arc gas. D-gas-1 is ruled; the econ side is still pending.
- `AI-Notes/plans/MACHINE_PRIORITY_AND_MODULAR_SHAPES_PLAN.md`: arc mpm, D-mpm-1..4, mpm-1..5 and mcat-1.

These link to some econ plans (e.g. MATERIAL_FAMILIES_AND_REFINEMENT_PLAN.md, MECH_AXIS_SPECS_PLAN.md) that are only on dev-holiday.
The links are references only. The isle-core rows in HOLIDAY_COLLABORATION_HANDOFF.md are not copied: that file is shared with econ and pol-core and stays on dev-holiday.
