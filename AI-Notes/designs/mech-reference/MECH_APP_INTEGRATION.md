# Mechanical Engineering App — integration status (econ, 2026-11-26)

Integration branch on econ (local, not pushed):
- framework `econ/mech-app-20261126` in `~/mech-app/framework` — isle's `codex/mech-assembly-app-20261126` (a18ac82b) + isle's uncommitted WIP (b8bb969e) + mechanical rows (9e5e5e93) + Bench on rows/analyses (58f4f79d) + one store for every reader, rows default (fbbc0c38) + parts library on rows (3efa9c63)
- frontend `econ/mech-app-ui-20261126` in `~/mech-app/frontend` — isle's `codex/mech-assembly-app-ui-20261126` (83b42b1) + isle WIP + econ render-mode UI 29bfe8b + Bench service on Polari doors (5f168f7d) + parts library screens on rows, generic row-action download (0c2b74c6)
- isle snapshot (bundles + WIP patches + sha256): isle-core `~/collab/mech-app-20261126-snapshot-for-econ/`, copied to econ `~/mech-app/incoming/`

## Rules being applied (Dustin, 2026-11-26)
- Functionality = treeObject rows; Python wrapped as AnalysisDefinition/SolutionDefinition rows is fine (it can be
  exposed as no-code later). Rebuild as no-code now only where it is easy from existing pieces; new functionality is
  Python in the object tree.
- No custom APIs: a class in the object tree gets its CRUDE API automatically.
- No custom DB read/write patterns: create rows with `manager=`, update through attributes, persist with
  `schedule_persist` (Polari orchestrates persistence/locks/journal across the network). No deletes where avoidable.
- Engines (external binding) only for what cannot live in Polari: CAD worker, FreeCAD, Blender.
- Pages/apps = no-code DisplayDefinition rows over generic components.
- **No custom functionality is removed until a tested replacement exists.** Superseded code is marked, kept, and
  only removed on Dustin's word.

## Custom-code inventory and replacement plan

| # | Custom piece | What it does | Replacement | State |
|---|---|---|---|---|
| 1 | `mechanical/mechanical_api.py` (6 GET doors) | /display/mechanical tables | 6 result row classes + `mech-run-app-refresh` / `mech-run-design-check` solutions; page tables are class tables | **DONE** — parity selftest (rows == door payloads); doors kept, marked superseded |
| 2 | `mech/custom/bench_store.py` (own SQLite) + `bench_api.py` (8 doors) | Bench designs, revisions, "used by", generated parts, compile/replay/inspect/fixture/cad | `MechBenchDesign` + `MechBenchGeneratedPart` rows; 7 `mech-run-bench-*` solutions + `mech-run-bench-import-sqlite`; Bench UI service uses only CRUDE + `/executeSolutionStepped` | **DONE (tested)** — whole Bench suite passes answered by the analyses alone; Karma 36/36 on isle; doors + SQLite kept and selectable (`POLARI_BENCH_STORE=sqlite`; default rows since fbbc0c38; move old designs with `mech-run-bench-import-sqlite`) until Dustin rules |
| 3 | `mech/category_api.py`, `implementation_api.py` (4 GET doors) | category + implementation pages read JSON packages from `POLARI_MECHANICAL_LIBRARY_DIR` / `POLARI_PART_IMPLEMENTATIONS_DIR` | 6 rows (`MechLibrarySource/Category/SourcePart/Definition`, `MechImplementationGroup`, `MechImplementation`) listed by `mech-run-library-refresh` with the same validating code; downloads `mech-run-library-definition` / `mech-run-library-asset` re-validate at download; no-code page `/display/mech-library`; Angular parts screens' services read rows + run the solutions | **DONE (tested)** — both door suites rerun unchanged answered by the analyses (library_rows_selftest 67/67); dropped entries set `listed='no'` (no delete), failed validation lists nothing; doors kept, marked superseded. Assets stay as pinned files (base64 through the solution); ImportedCadObject/MinIO not used — econ has no MinIO |
| 4 | `mech/parametric_api.py` (families / preview / generate) | CAD-worker relay for part generators | AnalysisDefinition rows over the same functions (relay ladder unchanged); generated files as ImportedCadObject rows | planned |
| 5 | Angular `part-implementations` (overview/category/part/generator) | parts library pages | `/display/mech-library` (class tables, scopes category/group, Download via generic `then_download`) | **page DONE**; the Angular screens still exist and now read rows (no door) — retiring them is Dustin's call |
| 6 | Angular `compact-part-editor` | parametric editor + live preview | door-form display kind over the `#4` analyses; 3-D preview stays a per-object detail component | planned, after #4 |
| 7 | Angular `assembly-bench` | interactive 3-D placement + mate picking | **stays a component** (no generic kind does interactive 3-D mating); its data now goes only through Polari doors (#2) | **data path DONE** |

## Verification so far (econ)
- 18/18 declared selftests of mech / mechanical / mathshapes / composition pass; mechanical_rows_selftest 6/6; mechanical_selftest OK (manifest conform OK)
- frontend: `tsc` app + spec clean; `ng build` (development) OK
- 38 undeclared test files fail on econ for environment reasons only (isle-only `*_ROOT` evidence dirs, bpy / FreeCAD / trimesh / pybullet not in econ's python, argv scripts) — not merge regressions
- Karma (isle-core scratch clone /tmp/econ-karma-20261126): 36/36 incl. 4 new Bench-service specs
- live (econ, lazy boot ~12 min + ~8 min module admission): mech-run-app-refresh via /executeSolutionStepped -> MechAppPiece (447 parts, 6 families, 4 motion cases) + MechAppEngine rows read back via generic CRUDE
- bench_rows_selftest 51/51; assembly_bench 11; mechanical 12; mechanical_rows 6; mech_analysis 25/25
- live end to end (econ, fbbc0c38): mech-run-bench-save -> MechBenchDesign rack r1 (and it SURVIVED a backend restart:
  the next save from revision 0 was refused 409) -> mech-run-app-refresh (1 design) -> mech-run-design-check ->
  CRUDE MechDesignSummary rack@r1 mobility 2 counted 2/2; 8 MechDesignCheck, 2 MechDesignStep (key, thread),
  3 MechDesignFreedom (panel ground) - identical to the hand-checked selftest values
- aquaponics system_selftest 12/13 is the same on the base commit (environmental-impact concept); pot_flow 8/8
- parts library (3efa9c63 / 0c2b74c6): library_rows_selftest 67/67 (categories + implementation door suites on the
  analyses); mechanical_categories 12, implementation_groups 14, bench_rows 51, visualization 22, mechanical 12,
  mechanical_rows 6, mech_analysis 25/25; manifest validate clean, conform 250 = base (same finding classes);
  tsc app + spec clean; Karma on isle: mech services/components + row-action 32/32, all dashboard specs 259/259
- live (econ, 2026-11-27, 3efa9c63, fixture packages from the selftests): mech-run-library-refresh -> 7 categories,
  3 source parts, 1 definition, 1 group / 3 implementations; CRUDE reads them (listed_under filled); definition
  download ok, wrong category 404; both FreeCAD assets download with matching sha256; DisplayDefinition mech-library
  seeded; Polari's debounced persist wrote the rows (25319 -> 25351 instances, 640 -> 645 classes)
- note: this boot listens on port 3000 (API), not 3911 as the 2026-11-26 run did
