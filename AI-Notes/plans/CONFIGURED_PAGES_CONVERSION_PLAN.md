# Bespoke Angular pages -> configured Polari pages (arc `cpc`)

Dustin 2026-12-08: "yes please convert the bespoke pages and expand capabilities as needed to make it possible" (after
the audit `AI-Notes/evaluations/FRONTEND_CUSTOM_PAGES_AUDIT.md`; earlier: custom Angular pages "were never meant to be
implemented, they should have been Polari native pages that were configured ... if it was adding on to the
capabilities of configuring pages that would ahve been fine").

## Ground rules

- A page = DisplayDefinition rows listed in the module manifest's `pages` (e.g. `mech.mech_library_page:SEED_...`),
  built with `polariApiServer/module_pages_seed` helpers (_page/_row/_tab/_table/_sapi/_component), served at
  `/display/<pageRoute>`. No routes in app-routing, no page-specific components.
- Anything a page cannot express becomes a GENERIC capability of the registered components (class-rows-table, cards,
  door-form, picker-button, steps, api-structured-panel, api-svg-panel, sim-space-viewer ...), usable by any page.
- Work on a fresh branch from the Angular origin dev: `~/mech-app/frontend-cfg`, branch
  `econ/configured-pages-20261208` from github `polari-platform-angular` dev 9cd34273. The bespoke pages never reached
  that dev; the old branch `econ/mech-app-ui-20261126` (isle-core) is NOT pushed and is superseded slice by slice.
- Done = the configured page shown working in a live Polari instance (backend :3000 + built frontend), not a harness.
- Codex-owned uncommitted pages (solenoid study, field review, viewer/renderer additions) are Codex's: handed over
  via the codex inbox, not edited here.

## Inventory (old branch -> target)

| bespoke page | backend today | target |
|---|---|---|
| /parts, /parts/categories/:id, /parts/implementations/:id | rows MechLibrary*, MechImplementation*; solutions mech-run-library-{refresh,definition,asset} | EXISTING configured `/display/mech-library` (merged on framework dev); needs capability A1 (then_download) on the frontend |
| /parts/generators/:family (example compare table + embedded editor) | MechImplementation recipes; /api/mech/parametric/* (legacy custom API) | tab on mech-library: implementations with recipe parameters as columns; editor -> slice C |
| /parts/customize (compact part editor) | /api/mech/parametric/{families,preview,generate} (custom API) | door-form over solutions wrapping the same analyses + sim-space/shape preview; backend gap: solutions |
| /assembly-bench, /parts/bench, /parts/table | MechBench* rows; solutions mech-run-bench-{parts,inspect,cad,fixture,compile,replay,save} | `/display/mech-bench` tabs: parts (solution-backed table, A3), inspect (structured panel from a solution, A3), fixture (door-form -> fixture, then_download CAD), designs (MechBenchDesign rows), replay (steps) |
| /aquaponics/pot-flow, /aquaponics/bottom-feed-design | aquaponics rows/doors; pot-flow page hosts the bespoke `pot-flow-study` component | configured tables/graphs over the pot-flow rows; bespoke components retired |
| /solenoid-study, /simspace-field-review (Codex, uncommitted) | SimulationRun / field results | Codex's (handover) |

## Capabilities (frontend, generic)

- A1 `then_download` on RowActionConfig: save `{filename, content_type, text | data_base64}` a solution returned
  (port of the generic half of old 0c2b74c6 + its spec). Used by mech-library and the bench CAD download.
- A2 api-svg-panel: CRUDE `/<Class>` rows carrying `svg_text` as selectable drawings + `focus` (mns-1/2; old branch
  uncommitted, mine). Used by `/display/mech-networks` (already on framework dev).
- A3 solution-backed data: a `dataSolution` input ({name, inputs}, `{scope:key}` templated) on class-rows-table /
  api-structured-panel, read from `/executeSolutionStepped` finalReturnValue (rows at `rows` or a pick path) - so a
  page can list what an analysis computes without a custom GET door.

- A4 `searchable` table: a search box over the rows read (every typed word must appear in a shown column)
- A5 `rowActions`: several buttons per row after `rowAction`
- A6 `percent` column format (0-1 fraction shown as %)

- A7 door-form `number` fields are sent as numbers (a dynamic `[type]` binding gave strings)
- fixes found live: solution panels resubmit when the single-writer policy queues them (sim_queue retry-as-start);
  `#pick` no longer hides a blank input; downloads attach the anchor and free the blob after 1 s (Firefox dropped them)
- boot seeding note: built-in modules seed from their seed pairs (feature_imports + polariServer), NOT the manifest
  `pages` list (that path is live admission only); existing analysis/solution rows follow code only for `_converge` fields

## Slices

| slice | what | state |
|---|---|---|
| cpc-1 | A1 + A2 ported; mech-library + mech-networks verified live | done 2026-12-08 (both pages load, no errors; downloads proven on the bench/pot-flow pages through the same runner) |
| cpc-2 | A3 + `/display/mech-bench` | VERIFIED LIVE 2026-12-08 (headless Firefox on :4200 + backend :3000: 517 parts, search, features/84 mates, fixture form -> generated screw -> FCMacro saved, design replay + compiled assembly). Built: `solution:` data path, A4 search, nested then_scope; bench compile/replay take `design_name`; page mech_bench_page.py (parts / fixture / designs). Not yet: placing parts and mates INTO a design (needs editing analyses) |
| cpc-3 | PART EDITOR: compact part editor (backend solutions + page) | - (needed, Dustin 2026-12-09) |
| cpc-4 | aquaponics pot-flow / bottom-feed | VERIFIED LIVE 2026-12-08 (rank 6 candidates, tiers, CAD + assembly files saved, bottom-feed wetting 8 samples; wick variants refused with the model's reason). Built: analyses custom/pot_flow_analyses.py + pot_flow_analysis_seed.py (aquaponics-run-pot-flow-*), `/display/pot-flow` tabs tower / wetting; A5 several row buttons, A6 `percent` format. Not yet: bottom-feed geometry knob editing (designer) |
| cpc-5 | Codex handover for solenoid/field pages | note sent 2026-12-08 (~/collab/codex-inbox/2026-12-08-claude-configured-pages.txt) |

## Benches are three separate things (Dustin 2026-12-09)

"Mechanical Bench Editing and Assembly Bench Editing and Electrical Bench Editing may need to be separate things. So Bench
Editing by itself is not descriptive enough. ... we do not have Mechanical or Assembly Benches yet. Part Editor we also need."

So `/display/mech-bench` is retitled "Mechanical parts and joins": it browses parts, joins, fixtures and saved join designs,
and it is NOT a bench. Never call a page just "bench"; name which one it is.

| Name | Exists? | Working meaning (proposed, to confirm) |
|---|---|---|
| Electrical Bench | yes: `/display/workbench` (board) | a named bench holding breadboards, dev/eval boards and instruments; a Mission is attempted on it |
| Mechanical Bench | no (cpc-6) | the same shape for mechanical work: a named bench holding the machines/tools (printers, CNC) and stock on hand (fasteners, extrusions, materials) that a build can use |
| Assembly Bench | no (cpc-7) | build ONE assembly: place parts, choose mates from the compatible joins, order the join steps, check (thread engagement, DOF), compile + replay, save revisions. Needs editing analyses (add part / add mate / remove / reorder) |
| Part Editor | no (cpc-3) | edit ONE part's parameters (parametric families, generated fixtures) with validation and CAD out; replaces the compact part editor and /api/mech/parametric/* |

The benches' schematics, components and force views are planned in MECH_ASSEMBLY_SCHEMATICS_PLAN.md (arc msc).
