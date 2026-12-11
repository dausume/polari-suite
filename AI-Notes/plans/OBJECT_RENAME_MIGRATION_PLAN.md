# Object rename and data migration (arc orm) — PLAN

**Date:** 2026-12-09 · **Status:** plan only, nothing built; rulings D-orm-1..8 given 2026-12-09 (§0) · **Owner of rulings:** Dustin

**The ask (Dustin, 2026-12-09):** "implementing the capability to change names of existing polari objects and have it
stay coherent, it may be that to do that would require stockpiling those name change requests as jobs with everything
that entails to ensure all tables, apis, and references by other objects all stay coherent and get updated. I'd like a
plan on how we can make those class names as tree objects updatable. something we may need to do when transitioning old
custom polari code is have a flag in the object tree decorator for the name or field data migrations that need
performed. ObjectDataMigrationSpecs may be something new we need to specify? Although we have done something similar
with being able to migrate between databases and modules before so maybe not and maybe that is not the best home for
that functionality"

Why now: renames are deferred until a safe path exists (FACET_PREFIX_AUDIT §3, eit-0, msc plan §1). Decorator
auto-registration (2026-12-09, `polariApiServer/auto_registration.py`) makes the decorator the class's registration
point, so it is also the natural place to declare a rename.

## 0. Rulings (Dustin, 2026-12-09)

- **D-orm-1 Who presses go:** the recommendation - the dry run always runs automatically; apply runs automatically on a
  dev / single instance; on a shared isle node a person gives the go.
- **D-orm-2 Old names retire as soon as possible.** No long alias period: the alias lives only while the migration is
  in flight and until every node that shares the data has migrated; then the retire step runs. **The whole app is
  locked while a migration runs** ("to prevent unexpected behavior and changes from interfering"): an app-wide write
  gate, not only the two classes (§3 step 3).
- **D-orm-3 Deletion:** a field or reference explicitly declared deleted on the object may have its data deleted.
  Whole objects may be removed too, but **only when nothing references them**: the delete checks every reference
  first, refuses while any exists, and logs a warning saying why (which objects still reference it) (§3b).
- **D-orm-4 Splitting / merging classes:** a good idea, later (not in the first slices).
- **D-orm-5 Frontend class names go through the same system.** Configured pages are DisplayDefinition rows, so the
  migration job rewrites them like any stored row. The Angular code that still names classes itself (2026-12-09
  sweep: 6 files calling `/MealEntry`, `/TopologyDefinition`, `/MultiScaleSimulationProfile` and core definition
  classes directly; the no-code building-block models naming core classes) is reported as findings and moved onto
  configured rows over time, in line with "no custom Angular pages" - never patched by a separate frontend rename path.
- **D-orm-6** (from D-orm-3) references must be DECLARED so they can be checked: most references today are plain row
  names in `*_ref` fields that nothing marks as references.

## 1. What exists (survey 2026-12-09, framework `econ/mech-app-20261126` + origin/dev, both AI-Notes trees)

| Piece | Where | Covers | Does not cover |
|---|---|---|---|
| One hard-coded class rename (D-bss-1: HardwareSolution -> HardwareNoCodeSolution) | `modules/board/custom/solution_rename_converge.py`, called in `polariServer._seedSimSpace3D` (~3678) | copies rows by `name` from the old table (read straight from the DB), keeps ids, idempotent, never deletes | fields the new class lacks are DROPPED silently; no reference rewrite, no DisplayDefinition / route / frontend change; old table left as an orphan ("Skipping unknown table" at restore) |
| Column add | `managedDB._syncTableColumns` (managedDB.py:884) | new fields get ADD COLUMN | rename / drop: nothing. A renamed field leaves the old column NULL forever, values not carried |
| Type drift | `polariDataTyping/schema_stability.py` (LEARNING / STABILIZED / OOPS) | widens / coerces types | names; its profile is keyed by `subject_class`, so a class rename orphans it |
| Module / DB moves | `polariDBmanagement/module_data_move.py` (`isle polari module move`), `polariApiServer/quiesce.py`, dyn-2/3/4 admission | WHOLE / SUBSET table moves between DBs; merge by name, never overwrite, hot-WAL refusal, verify-before-drop, dry-run unless `--apply`; write gate + flush | the same class name on both sides only (no name mapping) |
| Code-file renames | `moduleService/standardize_layout.py` | plans and applies `git mv` + rewrites dotted imports | classes and data |
| Jobs | `simulationLocks` (lease, object_locks by class, sim_queue rows), origin/dev `batch_runner.py` (iwd-7e) | single writer, queued jobs as rows, resource-aware start | — |

Where a class NAME is baked in (what a rename must reach): the table name; the CRUDE route `/Class`;
`objectTypingDict`; seed-pair tuples; `feature_imports.py`; manifest `classes` / `imports`; ~270 `className` /
`class_name` keys in DisplayDefinitions (125 files); `/Class?...` data paths; ~112 `*_class` field values
(`target_class`, `subject_class`, ...); `_branch_path` JSON and `CLASS-<Type>-REFERENCE` tuples in stored rows;
`SchemaStabilityProfile.subject_class`; origin/dev `polariSubmersion` delta ledger; the frontend (172 .ts files mention
`className` / `apiName`, mostly generic). Most row-to-row references hold only the ROW name (`assembly_ref='asm-x'`)
and survive a class rename untouched.

## 2. Answer to "where does this live"

- **The declaration lives on the class, in the decorator** — the code is the truth about what a class is called now
  and what it used to be called, and it travels with its module and version:

  ```python
  class MechAssemblySchematic(treeObject,
                              polari_renamed_from=('AssemblySchematic',),              # class names it replaces
                              polari_field_renames={'root_node_ref': 'mech_root_ref'}, # old field -> new field
                              polari_retired_fields=('legacy_blob',)):                 # kept in a residue, not dropped
  ```
  Field retypes name a converter (`polari_field_converters={'mass': 'mech.custom.units:g_to_kg'}`), never inline code.
- **What the server does with a declaration is rows** (no custom API, per the standing rule):
  - `ObjectMigrationSpec` — one row per declared change, DERIVED from the decorators at boot (read-only; a person sees
    "what this code wants to migrate" on a configured page). This is the "ObjectDataMigrationSpecs" idea, but as a
    mirror of the decorator, not a second place to author it, so the two cannot drift.
  - `ObjectMigrationJob` — one row per (spec, instance database): state `planned -> queued -> running -> verified ->
    aliased -> retired` (or `refused` / `failed`), the dry-run report, counts, the verification, who approved.
    Runs through the existing single-writer queue (`sim_queue` / batch runner), so it is "stockpiled as a job" with the
    lease, object locks on both classes, quiesce, persist flush and restart reconciliation that already exist.
  - `ObjectClassAlias` — old name -> new name, persisted; what routes, typing, `polariRefs` and peers resolve through.
- **Not in module_data_move**: that tool answers *where* rows live; this answers *what they are called*. Different
  axis, same safety pieces — the job reuses quiesce, verify-before-drop, dry-run-by-default and merge-by-name, by
  import, not by copying.

## 3. What one class-rename job does (per instance database)

1. **Plan (dry run, automatic at boot when a declaration is new):** count rows in the old table; find every
   class-qualified reference to the old name (stored `_branch_path` / `CLASS-Old-REFERENCE` / `*_class` values in every
   table; DisplayDefinition / AnalysisDefinition / SolutionDefinition JSON; stability profile; submersion ledger); list
   static code places still using the old name (manifests, feature_imports, seeds, frontend) as findings. Collisions
   (the new name already has rows with the same `name` but different content) are REFUSED, never merged blindly.
2. **Queue** — waits for the lease; on a shared isle node, needs a person's go (the job row's `approved_by`).
3. **Lock the whole app** (D-orm-2): an app-wide write gate - every CRUDE write, solution run and seed answers 503
   with the reason and the job's progress; the job queue and batch runner pause; background writers (persist debounce,
   converge loops) flush and hold. Reads keep answering from the pre-migration state. The gate opens only when the job
   is verified, failed or rolled back; a restart mid-job comes back gated and reconciles the job first.
4. **Copy** rows old -> new table, ids kept, field renames applied, converters run; any value the new class has no
   field for goes to the row's `_migration_residue` JSON column — never dropped silently (fixes the D-bss-1 gap).
5. **Rewrite references** to the old class name in stored rows and definition JSON (exact token match, the same
   boundary rule as the schematic's J1-vs-J10 check), re-key the stability profile and ledger entries.
6. **Verify** — row counts and id sets equal; every rewritten reference resolves; the new CRUDE route returns the rows;
   a page using the class renders. A failed verify rolls the job back (the old table was never touched).
7. **Alias, briefly** — the old table is renamed `Old__retired_<date>` (read-only); `ObjectClassAlias` makes the old
   route and typing key answer from the new class only while some node sharing the data has not migrated yet (on a
   single instance: not at all past verify).
8. **Retire as soon as possible** (D-orm-2) — right after verify on a single instance, or once every sharing node
   reports migrated: drop the alias and the retired table. Under D-orm-1 the retire on a shared node needs the same go
   as the apply.

**Trap found 2026-12-09 (econ, the stray-table cleanup):** a table with no class is not inert. At boot
`createClassAPI._repairOrphanedDynamicClasses` enrols every orphaned table in `_dynamic_class_registry`, and
`restoreDynamicClasses` then serves it as a dynamic class with a CRUDE route. So a retired table (step 7) or an old
table left behind (as `solution_rename_converge` does today) comes back as a live class on the next boot. The
migration job must register its retired tables as known-retired (skipped by the repair), and dropping a table must also
remove its `_dynamic_class_registry` entry.

### 3b. Deleting fields, references and whole objects (D-orm-3, D-orm-6)

- **Declared references.** The decorator declares which fields point at which class:
  `polari_references={'assembly_ref': 'MechAssembly', 'fastener_refs_json': ('MechPartInstance', 'json-list')}`.
  `conform` declares them automatically from the `*_ref` / `*_refs_json` naming where exactly one class matches
  (D-orm-8); ambiguous or unmatched fields are reported, and the selftest fails a `*_ref` field left undeclared. From these the server keeps a reverse index (referrer rows per target row),
  rebuilt at boot and kept current on write - the persisted "referenced by" the survey found missing (today only the
  in-memory `objectReferencesDict`).
- **Deleting a field or reference:** declared on the class (`polari_deleted_fields=(...)`); the migration job deletes
  that column's data - explicitly declared deletions only, everything else still goes to residue.
- **Deleting a whole object (a row):** CRUDE delete and any engine delete first ask the reverse index. While any row
  references the target, the delete is REFUSED (409) and a warning is logged naming the referrers
  (`[DeleteRefused] MechAssembly asm-x: referenced by MechPartInstance x4 (beam, br, ...), MechJoint x2`). This
  generalises the existing multi-inheritance `cascade == 'prevent'` refusal in `polariCRUDE.on_delete` to every
  declared reference. No cascade or nullify unless the class declares it.
- **Deleting a whole class:** a migration job too: refused while any other class's rows reference its rows; then its
  rows, table, route and typing go, with the same warning when refused.


Field rename = steps 1-6 inside one table (add column, copy, verify; old column kept as retired, dropped only in a
retire job; SQLite ≥ 3.35 has DROP COLUMN). Field drop = residue first, drop only at retire.

## 4. Across an isle

Each node has its own database, so each runs its own job when the module version carrying the declaration is admitted
there (boot or dyn-2 live admission). The manifest gains `migrations` (derived from the decorators by `conform`, like
`classes`), so a release / store version says "installing this runs these migrations" and pol's release check can show
it (iwd releases). `ObjectClassAlias` rows travel with the module so a node on the old version and a node on the new
one still resolve each other's references (`polariRefs` resolver reads the alias). Rows moved later by
`module_data_move` between nodes on different versions go through the alias.

## 5. Transitioning old custom Polari code

The same decorator settings are how old custom code joins: a legacy class that becomes a proper `objects/` row class
declares `polari_renamed_from` (its old table) and its field renames; the first boot plans the job, and the data
follows. legacyDynamicModule packages (materials_science, agro_forestry) are the first candidates after the facet
renames.

## 6. Slices

| Slice | What | Proof |
|---|---|---|
| orm-0 | this survey + plan | — (done) |
| orm-1 | decorator settings parsed and recorded (like `polari_register`); `ObjectMigrationSpec` rows derived at boot; the dry-run planner as an AnalysisDefinition (`object-migration-plan`) reporting every touch point; configured page `/display/object-migrations` | selftest on stand-in classes; plan of D-bss-1 matches what solution_rename_converge did |
| orm-2 | the app-wide migration lock (D-orm-2) and the generic class-rename job (steps 2-7) with residue, run through the queue; D-bss-1 re-expressed as a declaration and its converger retired only after parity | copy of a used DB: before / after row + reference equality; restart mid-job reconciles to failed + untouched |
| orm-3 | reference rewriting in stored rows and definition JSON; stability profile + ledger re-key | every reference resolves after; nothing else changed (diff of all other tables empty) |
| orm-4 | `ObjectClassAlias`: old route + typing key answer read-only from the new class | an old page / script works unchanged |
| orm-5 | field rename / retype / retire; declared field / reference deletion | a renamed field keeps every value; a declared deletion removes only that column |
| orm-5b | declared references (`polari_references`), the reverse index, reference-checked row delete with the logged warning, class delete job | deleting a referenced row is refused and names its referrers; an unreferenced one deletes |
| orm-6 | manifest `migrations`, conform + selftest_manifests check, release visibility, per-node run on admission | 2-instance proof on different module versions |
| orm-7 | retire step as soon as possible (D-orm-2) | single instance: no alias left after verify |
| orm-9 | class split / merge (D-orm-4, later) | — |
| orm-8 | first real use: the deferred facet-prefix renames (eit-0c), one module at a time, owners asked | — |

## 7. Questions answered 2026-12-09 — see §0 (D-orm-1..6)

- **D-orm-7 Reads during the lock:** reads keep working (from the pre-migration state); only writes are gated.
- **D-orm-8 Reference declarations:** `conform` declares the obvious ones automatically (a `*_ref` / `*_refs_json`
  field where exactly one class matches); only ambiguous or unmatched fields are reported for a person.
