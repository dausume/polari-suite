# Object-tree sweep (ots): code that bypasses Polari objects

Started 2026-12-31 by pol-core, on the user's ask relayed by econ: most things should be Polari objects
(rows in the object tree) so they can be managed, moved and graphed; custom database access is prohibited.

**Rule (the user, 2026-11-26):** nothing custom is removed without a tested replacement that gives the
same answers; removing the old code is the user's call. Order: list, replace, prove, ask.

**Owners:** econ cleans maker_kits, mech_pulleys, mech_fasteners, jig_generation (kit_storage tables of
arms and sheet materials are already on econ's list). isle owns robot_mounts, controlspace, shelving.
pol-core does the rest and tells the owner what it finds in theirs.

Baseline: framework dev-holiday 556aa0e1. Plain text search; candidates, not verdicts.

## 1. Own SQL / cursors (outside polariDBmanagement and tests)

| File | What it does | First read |
|---|---|---|
| modules/mech/custom/bench_store.py | a second sqlite backend beside MechBenchDesign rows | candidate: keep the rows backend only |
| polariSubmersion/ledger.py | delta table + reads per class for submersible isles | core-level; needs a design look |
| polariApiServer/createClassAPI.py | `_dynamic_class_registry` table | core (the engine itself); probably rightful |
| polariApiServer/tileGeneratorAPI.py | reads .mbtiles files (sqlite is the file format) | probably rightful |
| modules/testing/custom/substrate_checks.py | live probes (`SELECT VERSION()`) of the DBs | probably rightful (a health check) |

## 1b. Modules writing to the DB themselves

The user, 2026-11-26, as econ noted it (not yet in this suite's records): "you should not be writing custom
ways to write to and from the db's polari has logic to orchestrate that across a network". Read as: a module
never calls `manager.db.saveInstanceInDB` / `deleteInstanceInDB` / `deleteRowsWhere` / `deleteTreeNode`
itself; it constructs the row with `manager=`, sets attributes, and calls
`polariApiServer.persist_debounce.schedule_persist(manager, reason=...)` once per operation (41 module files
already do). Inside the framework itself (seeding, restore, admission) these are the engine's own calls.

83 such calls in 26 modules (non-test). Largest: board 16 (13 files), scoring 10, pcb 6, then zones,
testing, techtree, resources, printing_suite, grpcbridge 4 each.

## 2. Hand-wired routes (`add_route`), outside the generated CRUDE APIs

320 routes in 150 module files across 66 modules. Largest:
scoring 50, aquaponics 38, cmod 35, nutrition 29, board 18, appstore 18, mathshapes 16, zones 9,
grpcbridge 8, microalgae 7; then testing, tanks, supplychain, pcb, electrodevice, biomining 5 each.
Core: modulesAPI 14, roleAPI 7, objectStorageAPI 7, tileGeneratorAPI 6, stateSpaceAPI 4.

The user, 2026-11-26 (as econ noted it): "you should not be writing custom apis either that is also handled
by polari the moment you put it into the object tree". So reads go to GET /<Class> and operations to
/executeSolutionStepped, and the old route stays until its replacement is proven and the user says it may go.

Each one is either (a) a row class + its generated API, (b) an AnalysisDefinition/SolutionDefinition
called through /executeSolutionStepped, or (c) rightful engine plumbing. Sort them into those three
module by module, starting with the largest.

## 3. Not searched yet

- module-level dicts/lists that hold data that belongs in rows
- JSON files written as stores. Hits so far: iso/custom/iso_autoinstall.py, iso/custom/iso_probe_kit.py,
  motors/custom/srm_operating_envelope.py, motors/custom/srm_torque_speed.py; shelving/custom/freecad/printed_*
  (isle's; may be export files, not stores)

## Next

1. Sort section 2 into (a)/(b)/(c), largest modules first; write the per-route replacement.
2. For each replacement: build it, prove the same answers with the module's selftests and a live call, then
   bring the removal to the user.
