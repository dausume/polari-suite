# Custom endpoint classes vs no-code equivalents — audit (2026-12-09, econ)

**Why:** Dustin 2026-12-09: "We should not be having custom api and pages being defined via custom code if at all
possible, were those already remediated in our prior work? Can the code be removed if it has proven to be replaced by
polari objectTree and nocode equivalents already?" The frontend half was done (FRONTEND_CUSTOM_PAGES_AUDIT.md,
arc cpc); this is the backend half: the hand-written `class XxxAPI(treeObject)` doors and hand-coded page classes
(the ~150 found when auto-registration briefly took them as rows, framework `econ/mech-app-20261126`).

**Method:** two read-only surveys (modules a-l, m-z): routes, function, no-code equivalent (an AnalysisDefinition
whose `callable_ref` is the same function, or a configured page over rows that give the same result), callers
(frontend/src + frontend-cfg/src incl. services, python incl. page `_sapi` / `data_path`), last commit. Spot-check
correction: the first pass called the 12 aquaponics doors "dead", but the generic sim-space services
(`water-slice-geometry-library`, `plant-skeleton-geometry-library`) and the registered `pot-geometry-editor` component
call `/api/aquaponics/pots/...` and `/plantings/...` through runtime-built URLs. Treat every "no callers" below as
"no caller found", to be re-checked before any removal.

## Totals (155 class rows; AppsAPI / CoverageAPI exist in two modules each)

| Verdict | Count | Classes |
|---|---|---|
| Replaced, no callers — removable | 2 (REMOVED 2026-12-09) | mech `MechanicalCategoriesAPI` (category_api.py), `PartImplementationsAPI` (implementation_api.py): MechLibrary* / MechImplementation* rows + `mech-run-library-{refresh,definition,asset}` + `/display/mech-library`; `library_rows_selftest` proves parity; docstrings already say "SUPERSEDED 2026-11-27, kept until Dustin rules" |
| Replaced, but its own configured page still reads it | 4 (pages moved + doors REMOVED 2026-12-09) | nutrition `TodayAPI`, `CookNowAPI`, `ShoptripAPI`, `WeekReviewAPI` — the analyses exist (`today-person-day`, `cooknow-sheet`, `mealplan-shoptrip-checklist`, `mealplan-week-review` ...); the pages must read through them (solution-backed data, cpc capability A3) before the doors go |
| Partial | 4 | cicd `CicdAPI` (row tables cover runs / verdicts / results); nutrition `MealPlanningAPI` (7 of 46 handlers covered); waxprint `WaxPrintAPI` (optimize), `WaxPrintSimAPI` (evaluate) |
| Infra (no no-code form expected) | 37 | app store / apps / access (AppStoreAPI, AppsAPI x2, 4 appstore download pages), security, terms, authority, admission, node resources, resource profiles, suiteapps, installer (BoardInstallerAPI), board maintenance, collab (realtime), grpc bridges x4, mqtt, reticulum, vpn, isle guestnet / relay / islemesh, iso, hwmap ingest, file streaming (CadImportAPI, VideoAPI), test coverage x2 |
| Not replaced | 108 | everything else, e.g. board (14), cmod (21), cntfet, climate, electrodevice, pcb (5), magnetics, motors, scoring, techtree, mathshapes, aquaponics (12) |

## The structural finding

Most configured pages are CALLERS of these doors: their `_sapi(...)` / `data_path` items fetch `/api/<module>/...`.
So a module having a `/display/...` page does not mean its door was replaced — usually the page is a skin over the
door. The no-code path needs the door's function as an AnalysisDefinition and the page reading the solution
(the cpc A3 `dataSolution` capability, already built in the Angular generic components) instead of the route.

Also: the cmod "no-code" drawings (`mission_nocode`, `bench_topology_nocode`, `purpose_nocode`) are served BY their
doors, and the GraphCompilerDefinition rows `hwdigital-logic` / `circuit-netlist` are reachable only through
`LogicDesignAPI` / `CircuitRowsAPI` — a generic "invoke a compiler row" analysis would make those two the easiest
conversions.

## No caller found (convert-then-delete candidates, nothing replaces them yet)

BiomineAPI, CastingAPI, FoodStateAPI, CompositionAPI, FpgaRegisterMapAPI, CatomConfigAPI, TemplateAPI,
ElectroDeviceAPI, CircuitStatesAPI, MeshAssetsAPI; probe/smoke-only: LogicDesignAPI, CircuitRowsAPI,
AquaponicTowerAPI, NutritionFoodAPI. Re-check runtime-built URLs before acting (see the aquaponics correction).

## Order proposed

1. Remove the 2 replaced mech doors (+ their door selftests; `library_rows_selftest` stays as the proof) — on Dustin's go.
2. Nutrition: move the 4 meal-plan pages onto solution-backed data, prove live, then remove the 4 doors.
3. Convert by owner, one module at a time, each door -> AnalysisDefinitions + its page onto solutions, prove live,
   then remove: owners are pol-core (board, cmod, cntfet, electrodevice, pcb ... electronics), Codex (visualization),
   econ (mech, magnetics, motors, aquaponics, mathshapes). Not during the isle-wide release.
4. Infra doors stay; revisit only if a no-code form becomes natural.

## Progress (2026-12-09)

1. **Done.** `category_api.py` and `implementation_api.py` are deleted. Their registration in `mech_endpoints.py` and their manifest entries are gone.
   - Their selftests now run against the rows through `custom/library_rows_client.LibraryClient`, which was moved out of `library_rows_selftest`:
     - `library_rows_selftest`: 67 OK
     - `mechanical_categories_selftest`: 12 OK
     - `implementation_groups_selftest`: 14 OK
2. **Pages moved; doors NOT yet removed.**
   - The Today, Cook now, Shopping trip and Weekly review panels now read `solution:mealplan-run-*` (`nutrition/mealplan_read_seed.py`: DirectInvocation -> AnalysisCall -> ReturnValue).
   - New solutions: `mealplan-run-{today-person-day, cooknow-sheet, speed-refinement, shoptrip-checklist, week-review, week-review-section}`.
   - Speed refinement reuses calendar_seed's existing `mealplan-speed-refinement` analysis (mlg-1).
   - New analysis:
     - `mealplan-week-review-section` (the door's `?section=` filter, now `weekreview_analysis.week_review_section`; the door calls the same function).
   - Every panel is checked by the shared `mealplan_read_seed.panel_problems` in the today, cooknow, shoptrip and weekreview selftests. Those four pass, and so does `mealplan_pages_selftest` (7/7).
   - **Proven live** on backend49:
     - all four pages render real data;
     - the queue shows every `mealplan-run-*` solution `done` (cooknow-sheet 5, week-review-section 5, week-review 3, speed-refinement 2, shoptrip-checklist 2, today-person-day 1);
     - the backend log has zero GETs to the four doors.
   - **Callers re-checked:**
     - no frontend (mech-app or suite) or other module calls them;
     - the three forms link their own solutions (`today-mark-done-form`, `cooknow-step-done`, shoptrip bought).
   - **Still referencing the doors:** `polariApiServer/module_endpoints.py:129-132` (registration), each feature's selftest (route checks; `today_selftest` imports `run_mark_done` from `today_api`), and `mealplan_pages_seed.py:1263`. That last one is the MealPlanningAPI `/speed-refinement` route, not one of these four doors.
3. **Doors removed (Dustin: "keep going").**
   - `today_api.py`, `cooknow_api.py`, `shoptrip_api.py` and `weekreview_api.py` are deleted, with their `module_endpoints.py` loop and manifest entries.
   - The helper file was renamed `mealplan_read_seed.py` to satisfy conform's concept postfix.
   - The selftests now drive the same no-code paths the page uses:
     - `today_selftest` holds the `run_mark_done` harness that runs the seeded form solution;
     - `shoptrip_selftest` runs `mealplan-run-shoptrip-checklist` and the `mealplan-shoptrip-bought` solution through the engine.
   - Results:
     - today, cooknow (37/37), shoptrip and weekreview pass;
     - `mealplan_pages` 7/7;
     - manifests 25/27 (the 2 failures are the pre-existing Codex blender files and ea-0).
4. **Follow-up found after step 1: stale links.** The library views still built `download_url` from the deleted door paths, in `custom/library_rows.py` (definitions, assets) and `custom/mechanical_categories.py`.
   - The page's Download buttons were unaffected: they already run `mech-run-library-*` through `then_download`.
   - The payload links were dead, though. They now read `solution:mech-run-library-definition?category=..&definition=..` and `solution:mech-run-library-asset?group=..&implementation=..`.
   - `LibraryClient` follows those links, and the three library suites pass again (67, 12, 14).
5. **Verified live (backend51):** the four meal-plan doors 404, all four pages render, and the boot is clean. `/api/mealplanning/speed-refinement` still answers because it belongs to MealPlanningAPI (a partial door, not one of these four).

## Step 3 started: mech + mechanical doors (2026-12-09, Dustin: "start on the remaining endpoints")

All mech and mechanical endpoint code is now gone. Neither module has an `endpoints` hook any more, and `module_endpoints.py` lost `construct_mech_endpoints` and `construct_mechanical_endpoints`.

| Door | Replaced by | Tests now |
|---|---|---|
| `AssemblyBenchAPI` (mech/bench_api.py) | the `mech-bench-*` analyses + `mech-run-bench-*` solutions + MechBenchDesign rows (already built); `save_design` moved to `custom/bench_analyses` (`parametric_assembly` uses it) | `AssemblyBenchTest` runs on the analyses by default through `custom/bench_client.AnalysisClient` (moved out of bench_rows_selftest); the door-on-sqlite and door-on-rows variants are gone; the SQLite store keeps its script-parity + migration tests |
| `MechanicalAppAPI` (mechanical/mechanical_api.py, mechanical_endpoints.py) | MechApp* / MechDesign* rows written by `custom/app_engine`; the payload functions moved, unchanged, to `custom/app_rows` | `custom/app_client.AppClient` answers the old calls from the same functions; `mechanical_rows_selftest` still proves rows == those answers |
| `ParametricPartsAPI` (mech/parametric_api.py, mech_endpoints.py) | new analyses `mech-parametric-{families,preview,generate}` (`custom/analyses.py`, keeping the door's 64 KiB / object checks and its 400 / 502 / 503 statuses) + `mech-run-parametric-*` solutions | `parametric_parts_selftest` (seeded + answers + bad payloads → 400); `cad_generation_selftest` (503 no worker, 400 bad recipe, 502 bad worker output) |

**Other changes**
- The unmerged UI branch (`~/mech-app/frontend`, econ/mech-app-ui) had one caller: `compact-part.service.ts`. It now runs the `mech-run-parametric-*` solutions, the same pattern as its Bench service. Its methods and shapes are unchanged, and the app and spec type-checks are clean.
- `mech_analysis_selftest` now expects 12 analyses / 12 solutions (9 engines + 3 parametric) and names the three new ones.

**Results**
- Passing: assembly_bench 11, bench_rows 14, parametric_parts 10, cad_generation 3, library_rows 67, categories 12, implementations 14, mechanical_rows 6, pot_flow 8, mech_analysis 25/25.
- `mechanical_selftest` 11/12. Its `test_requires_closure` failure was already at HEAD: mech requires scoring + motors, but mechanical's requires don't list them.
- manifests 25/27 (same two pre-existing failures).

## Backend-first conversions (Dustin 2026-12-09: "backend first")

Each door's handlers become analysis functions plus seeded `AnalysisDefinition` and solution rows. The door stays, as one-line wrappers over the same functions, until its frontend callers move to `solution:` reads; then it can be deleted. Refusals come back as `ok: False` with `http_status`, which the door moves back onto the response, so its payloads don't change. Parity is proved live: the HEAD door's answers are captured from a running node and compared with the converted door's after a restart.

- **magnetics (cea-3)**
  - Code: `custom/magnetics_read.py` (18 reads; `/promotion` and `/promotion/{option}` share one) and `magnetics_read_seed.py` (`magnetics-read-*` / `magnetics-run-read-*`, appended to MAGNETICS_SEED_PAIRS).
  - Tests: `magnetics_read_selftest` 11/11, including one solution run through the real engine and the door's refusal shape. The six existing magnetics suites pass unchanged.
  - **Live parity: 50/50 requests identical**, statuses included.
  - Pre-existing, not fixed: `/parity/<each demo>` answers 409, and `/parity/nope` crashes with a 500 (`parity_run` raises on an unknown circuit).
  - Door callers left: `magnetics.service.ts`, `clock-scene.component.ts`.
- **motors (cea-4)**
  - Code: `custom/motors_read.py` holds all 63 handler bodies (62 routes; `/verify` has GET and POST), **lifted verbatim** by a checked transform. A small request/response stand-in replaces falcon, query keys arrive as `**params`, and the POST body as `payload`.
  - Rows: `motors_read_seed.py` (`motors-read-*` / `motors-run-read-*`, appended to MOTORS_SEED_PAIRS). `motors-read-verify-record` is the one write.
  - Tests: `motors_read_selftest` 8/8, including a guard that no lifted read shadows an engine it imports. The 8 existing motors suites pass.
  - **Live parity: 184/184 requests identical**, statuses included. The first run differed on 4 `clock-sim` requests because the lifted `clock_sim` shadowed the engine `clock_sim` and called itself. The engine import is now aliased, and the selftest guard covers it.
  - Pre-existing, not fixed: 7 cross-rung requests crash with a 500: `m1-axis` and `m1-positioning-proof` with an M2 design; `m2-rotation`, `pull-out`, `back-emf`, `hoist` and `lift-proof` with the M0 clock.
  - Door callers left:
    - `motors.service.ts` (14 calls);
    - `bench_campaign.py`'s operator instructions (`POST /api/motors/verify/...`), which should name `motors-run-read-verify-record` when the door goes.
  - No configured page reads `/api/magnetics` or `/api/motors`.
- **aquaponics (cea-5)**
  - Code: 13 doors, 48 handlers; 46 **lifted verbatim** into `custom/<door>_read.py` by the same checked transform, generalised for class helpers (`_rows`, `_loop`, pot-flow's `answer`/`assembly`/`error`) and module-level functions the handlers used (`hardware`, `_not_found_or_bad`, which moved; the doors re-import them so old import paths hold). Shared stand-in: `custom/read_shim.py`, which handles `get_param`, `content_length`, and the POST body as bytes or a dict. Pot-flow's door passes `req.media` deferred, so falcon still answers its own 400/415 at the moment the handler reads the body. That case was caught by the parity run.
  - Rows: `aquaponics_read_seed.py` (`aquaponics-read-<door>-<handler>` / `aquaponics-run-read-*`, appended to AQUAPONICS_SEED_PAIRS).
  - Not lifted: pot-flow's 2 CAD download handlers, which stay native in the door; cpc-4's `aquaponics-pot-flow-cad` already serves the file as a row.
  - Writes, as before: planting advance, compost-loop simulate, pot-flow save-to-bench.
  - Tests: `aquaponics_read_selftest` 12/12. 17 existing suites pass. `pot_flow_selftest`'s feature-gate patch now targets `custom.pot_flow_read`, where `hardware()` lives. `system_selftest` stays 12/13: the scoring-engine failure "environmental-impact concept scores both systems" also fails on HEAD.
  - **Live parity: 207/207 requests identical**, statuses included. That is every read-only route with real rows, `nope`, query variants, and good, empty and malformed POST bodies. The 3 writes were left out of the capture.
  - Pre-existing, not fixed: 5 non-numeric query values crash with a 500: `drains?water_level_mm=x`, `water-batches/*/active?elapsedDays=x`.
  - Door callers left:
    - `bottom-feed-designer`, `pot-flow-study` and `pot-geometry-editor` components;
    - SimSpace's `plant-skeleton-` and `water-slice-geometry-library` services. These are Codex's area, like mathshapes.

## Frontend: services onto the read solutions (2026-12-10, Dustin: "start on them, we will need to be able to test that those work through a frontend regression test")

- **Services** (UI branch `econ/mech-app-ui-20261126`)
  - `MotorsService` and `MagneticsService` run `motors-run-read-*` / `magnetics-run-read-*` through `/executeSolutionStepped`, via a shared `services/solution-read.ts` (`runRead`, `queryInputs`). The contract is unchanged: a refusal resolves as the door's refusal body and never throws.
  - `clock-scene.component` no longer calls `/api/motors` itself. It uses the new `MotorsService.sequence()` and `clockScene()`.
  - No component changes otherwise; `tsc` is clean for both app and spec.
- **Regression test**, one case list (`services/door-retirement.cases.ts`, 47 cases) in two runners:
  - `door-retirement.integration.spec.ts`: Karma fullstack, self-skips otherwise. Runs in the Chrome test image (`docker-compose.test.yml`, `TEST_MODE=fullstack`).
  - `scripts/test-door-retirement.ts`: Node, no browser. It runs the real service code against a live backend.
  - Each case checks the contract: resolves, answer vs refusal, key fields, and no `http_status`/`_analysis` leak. While a door still answers it also checks parity with the door; once the door is gone that part reports "door retired" instead of failing, so the same test guards the deletion.
  - `solution-read.spec.ts` (4 unit specs, isolation mode).
- **What the regression found**, fixed in the backend:
  1. A solution passes an omitted input as `None`, and the reads took that as a value, so query defaults were lost. Example: clock-view with no design answered "no MotorDesignDefinition named None". The new `moduleService/door_reads.absent_none` wraps every read in the three modules.
  2. Ten reads missed query keys in their rows, because the seed generator's regex missed multi-line and helper-wrapped reads; a solution passes only declared params. Examples: clock-sim `alternating`; m1-sequence, m2-rotation and m1-positioning-proof `steps`/`load`/`direction`; distributed-traction's five keys; light-field ppfd `intensityWm2`. Fixed, and `door_reads.undeclared` (an AST scan) is now a check in all three `*_read_selftest`.
  3. The read seeds went through the insert-only seed pass, so fixes never reached a live node. A `DoorReadSeed` upsert pass in `polariServer` now converges them; backend59 updated exactly the 10 corrected rows.
- **Result on backend59:** 47/47 regression cases pass, with door parity on all 47. Backend door parity re-run with the wrapped reads: magnetics 50/50, motors 184/184, aquaponics 207/207.

## Doors retired + read-only lease bypass (2026-12-10, Dustin: "push up another branch… don't leave back-end work that we've revised with front-end equivalents lingering")
- **Deleted:** `modules/magnetics/magnet_api.py` and `modules/motors/motor_api.py`, with their `module_endpoints` constructors and manifest `endpoints`/`files.api`/classes. On a live node, `/api/motors/*` and `/api/magnetics/*` answer 404. The regression passes 47/47, with "door retired" on all 47. Aquaponics door parity is still 207/207; those doors stay (5 frontend callers: 3 components + 2 Codex SimSpace services).
- **Queue finding:** every solution run took the single-writer lease, reads included. A page loading several read panels at once (clock-views, fields) had all but one refused as "not at the queue head". The refused solution entries stayed at the head, where nothing restarts them (the pump only starts endpoint kinds), and every later solution run on the node then failed behind them. Six stuck entries were cancelled via `POST /api/simulation-queue/{name}/cancel`.
- **Ruling (Dustin 2026-12-10): pure reads run without the lease.**
  - `@read_only` in `polariNoCode.analysis_calls` is a declaration in code, so no row edit can unlock it.
  - `read_only_solution()` is true only for a DirectInvocation / AnalysisCall / ReturnValue graph whose every analysis resolves to a declared callable; anything else keeps the lease.
  - The writing reads keep the lease: motors `verify_record`; aquaponics `post_advance`, `post_bench`, `post/get_impact` (system_impact saves), `post_simulate`.
  - `moduleService.selftest_read_only_analyses` scans all 145 declarations transitively for persistence and finds 0 problems.
  - Live check: 16 parallel reads all completed while the queue stayed empty, and the four motor/magnetics pages show data with 0 door calls.
- **Branches:**
  - Backend `econ/door-retirement-20261210` (Polari-Framework), 3 commits: door work; lease bypass; the two never-committed cited mech JSON files (`git add -f`), whose absence failed ~30 mech suites on a clean checkout.
  - Frontend `econ/door-retirement-ui-20261210` (polari-platform-angular, off dev), 1 commit.
- **Suites on the branch:** remaining failures are identical at HEAD (`mechanical_selftest` test_requires_closure, `aquaponics.system_selftest` 12/13, `mech_solenoid` 17/18, `mech_bullet` errors=2, `m1_selftest` stub-manager INSERT). The three mech selftests that counted 9 analyses were updated to 12 (the 3 mech-parametric reads).
