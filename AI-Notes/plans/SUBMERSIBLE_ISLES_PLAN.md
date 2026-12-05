# Submersible isles: run more isle than the hardware holds (sub)

**Status: PLAN ONLY, 2026-12-04.** Nothing built. Open decisions for the user are in section 9.

## 1. The ask (the user, 2026-12-04)

> "Submersible Modules" where we move the database tables and/or apps and function, logic, engines, associated with
> particular apps while still keeping them tied logically to the isle.

- Some apps are active at once. A simulation runs with one set of apps, gets results, and those results are known to
  relate to the rest of the isle because the app was *set as submersible*.
- Submersion is oriented around **plans**.
- There is **one main isle** and **any number of submersed isles** at any time.
- An engine must track **where the isles overlap**, across both their data models and their data.
- The **deltas between all isles** (main and every submersed one) are kept, because isles are swapped in any order.
  The **backlog of every change still to be applied, on every isle**, is always known.
- Purpose: a small community runs community-scale simulations on very limited hardware. One isle is surfaced at a
  time, the others are submerged with their deltas kept, and periodic switching gives the equivalent of a much
  larger isle. It takes longer, but it runs.

## 2. Words (S1-S6 ruled by the user 2026-12-04, section 9)

| Word | Meaning |
|---|---|
| **main isle** | The isle whose data is the shared truth. There is exactly one. |
| **submersed isle** | A named, plan-anchored variant of the isle: a set of submersible apps (and their modules, engines, logic, images) plus the data those apps own or touch. It is either *surfaced* (running, in memory) or *submerged* (stashed on a submersed-isle partition). |
| **submersible app** | An app or module marked as one that may be moved into a submersed isle. |
| **constant app** | An app or module that exists the same on every isle, surfaced or submerged, and stays through every swap and cycle. |
| **the mark** | With submersible isles enabled, **every** app and module must be marked either submersible or constant. An unmarked one blocks enabling (S5). |
| **surface / submerge** | Bring a submersed isle up (load its data, apply what it is owed, admit its modules) / stash it (quiesce, put its modules away, move its modules, images and data to its partition, free the memory). |
| **delta** | One recorded change to one row on one isle: which row, which fields, from what to what, at which version, and why (which run, plan or person). |
| **owed-to list** | Each delta's list of isles that could need it: every isle holding a module that maps to the delta's class. Derived from the object-to-module mapping, not guessed. |
| **submersion stack** | All deltas whose owed-to list is not yet empty. A delta leaves the stack only when every isle on its list has taken it in. |
| **cycle** | Surface every isle in turn, apply what each is owed, and empty the stack. |
| **overlap** | Rows, or classes of the data model, that two or more isles hold. |

A submersed isle is **not a new network and not a new trust domain** (S1, ruled yes). It runs on the same devices,
under the same root CA, with the same keys (the "backup = same isle" rule of 2026-12-03 applies, not the "fresh isle"
rule). It is a logical isle: an app set plus its data.

A submerged isle is **part of the isle, not a backup** (S2). It is stashed on reserved **submersed-isle partitions**,
kept entirely separate from the backup roles.

## 3. What exists to build on (checked 2026-12-04, not assumed)

| Need | Already there | Where |
|---|---|---|
| Move a module's code out of and back into a running instance | `POST /modules/{m}/put-away` (rows freed, tables kept, 410 with a bring-back hint) and `POST /modules/{m}/admit` (1.5 s, no restart) | DYNAMIC_MODULES_PLAN.md, dyn-1..3 |
| Start an instance with only some modules | `POLARI_MODULES`, lazy boot with per-module phases, 503 for pending modules | MODULE_LAZY_BOOT_PLAN.md |
| Move a module's **data** between two instance databases | `polariDBmanagement/module_data_move.py`: WHOLE classes (the module's own) and SUBSET rows (named rows in shared classes), merged by row `name`, union not overwrite | framework |
| Several instances in one database | `POLARI_SHARED_OBJECT_DB=1`: an `_instance_id` column, composite keys, scoped loads and deletes | shared-object-db |
| One simulation at a time across the mesh; lock what it touches | `simulationLocks/`: object locks (id, name, range, class-wide selectors), run queue, leases, and the overlap advisor (finds two branches writing the same objects and suggests serialize, partition or clone-then-merge) | CROSS_INSTANCE_SIM_PLAN.md |
| Plans that are chosen, then run | islemesh `PlanStore` (revisioned plans, items, digests); the rule "choosing the plan is the approval and the run" | planned-actions-bulk-isle-app |
| A write gate for a consistent snapshot | the engine's `/api/quiesce`, used by `isle backup create` | BACKUP_PLAN.md |
| Where a parked isle can live, and how long a swap takes | `isle storage survey --isle` and `drive measure` (link ceilings, measured MB/s); IsleStorageDrive/Partition/Volume rows | Isle-Mesh `pol/storage-profile`, framework `pol/storage-profile-rows` (2026-12-04, not merged) |
| Results that can be re-run | the `reproduction` block (inputs by sha256, tool versions, knobs, seeds) | reproducible-initial-conditions |

### What does NOT exist, and blocks this

1. **No record of changes.** Every save is `REPLACE INTO` (sqlite_adapter.py:86, mariadb_adapter.py:131): the last
   write wins and nothing records what was there before. Deltas, backlogs and overlap cannot be computed from that.
   This is the centre of the work (section 5).
2. **No row identity across isles.** A treeObject `id` is a random 9-character string, unique only within one
   manager. `module_data_move` matches rows by `name` within a class, but not every class has unique names. Deltas
   need an identity that means the same row on every isle.
3. **No per-row version.** Without one, "this delta was made against version 4 and the row is now at version 6"
   cannot be stated, so a real conflict cannot be told from a harmless one.
4. **Restore has never run on a real device.** `isle backup restore --apply` is built and tested from source only,
   and Docker-volume restore is not built. Submerge and surface are a restore done on purpose, many times. Until a
   restore has been proven on a real instance, swapping is not safe to build on.

## 4. Are we ready? (assessment, 2026-12-04)

- **Ready to plan: yes.** The pieces in section 3 cover moving code, moving data, gating writes, locking and plans.
- **Ready to build the delta engine (sections 5 and 6): yes.** It is engine work. It can be tested entirely in
  selftests and needs no deployment and no device change.
- **Not ready to swap isles on the real devices.** Three things must be true first:
  1. A real restore on pol-core (the made-up-instance drill of BACKUP_PLAN.md), with the user's go and sudo.
  2. The storage branches of 2026-12-04 in a release, plus `drive measure --all` on each device, so swap times are
     known and not guessed.
  3. Memory headroom. pol-core has 16.7 GB and its swap is full; isle-core and econ-core have 8.1 GB each. A surfaced
     isle must fit in what is left after the isle itself. sub-0 measures this (section 7).

## 5. The delta ledger (the new engine)

### 5.1 Row identity
- Every row gets an `_isle_key`: the class, the row's natural key (its `name` where the class declares names unique,
  otherwise a key the class declares), and the isle where the row was born. It is stored as a column beside
  `_instance_id` and `_branch_path`, the same way the shared-DB columns are added (opt-in per class at first,
  byte-identical when off).
- A class with no stable key cannot be submersible. The ledger refuses it by name rather than guessing.

### 5.2 Row version and the change record
- Each row gets `_version` (an integer). `saveInstanceInDB` compares the version it read with the version stored;
  every save writes one **IsleDelta** record in the same database transaction:
  `isle, class, _isle_key, base version, new version, changed fields {field: [before, after]}, cause (run id | plan
  item | person), at`.
- Deltas are appended, never rewritten. They are small rows (the "small, separated objects" rule), and a field
  holding a large blob records its sha256, not the value.
- Prior art to reuse: the run-tagged outputs and the "orphaned-by-run" quarantine of simulationLocks, and the
  per-class freeze counters of schema stabilization (a stabilized class is cheap to diff).

### 5.3 The owed-to list and the submersion stack (S3)
- When a delta is written, its **owed-to list** is filled: every isle (main or submersed, other than the one that
  made it) holding a module that maps to the delta's class. The mapping comes from the module manifests (classes,
  WHOLE and SUBSET) that `module_data_move` already reads. Constant apps are on every isle, so a delta to a constant
  app's row is owed to all of them.
- **Every change is kept**, however many there are to the same row. Nothing is collapsed or dropped while any isle
  still owes it.
- When an isle is surfaced, it takes in every delta that names it, in the order the deltas were made, and is struck
  from each delta's list. A delta with an empty list leaves the stack.
- **The backlog of isle X** is therefore simply every delta in the stack that names X. The stack as a whole is "all
  changes that still need doing across all isles", always known, after any number of swaps in any order.

### 5.4 The cycle command, and knowing when to run it
- `isle submersion cycle` (it runs as a chosen plan): surfaces each isle in turn, applies what it is owed, submerges
  it again, and ends with the main isle surfaced and the stack empty. It may be stopped and resumed: progress is the
  stack itself.
- **Cycle-due detection:** the stack's size (row count, bytes, and the memory it takes when loaded) is measured
  continuously. Past a threshold (a knob, with a suggested default from sub-0's measurements), a cycle is offered as a
  planned action in the Isle App. Also shown: the oldest delta's age, and which isle owes the most.

### 5.5 Overlap
- **Data-model overlap** (cheap, known before any run): the classes two isles' app sets both hold. It fills the
  owed-to lists.
- **Data overlap** (after runs): rows with deltas from two or more isles. They are applied in the order made; every
  change is kept until all isles have them (S3).
- **Why this stays coherent:** only one isle is surfaced at a time, and a surfacing isle takes in everything it is
  owed **before** its apps run. So every change is made on the latest version of its row, and two isles can never
  have changed the same row from the same starting point. The row version enforces it: a save against an old
  version is refused, never silently applied. No merge rules are needed for correctness.
- The overlap advisor already does this analysis for simulation branches (selectors, "cannot prove disjoint" when a
  reference is dynamic). The ledger reuses its selector vocabulary, so a run's lock manifest, its advisor findings
  and its deltas all name rows the same way.

## 6. Submerge and surface (the swap)

A dedicated **isle-switch engine** does the swap. A swap is a plan item, chosen once (choosing the plan is the
approval). The engine works out what to move by comparing the two isles' plans and module sets.

1. **Quiesce** the surfaced isle's apps (`/api/quiesce`). Constant apps keep running.
2. **Submerge** it:
   - its submersible modules are put away (`put-away`; tables kept);
   - its modules, their images and its data are stashed on its **submersed-isle partition** (section 7, sub-4);
   - memory is freed.
3. **Surface** the next isle (S4):
   - from its stashed database, load **only the overlapping rows** (classes it shares with what is surfaced, per the
     module comparison) **plus the objects that reference those rows**. Rows only it holds are loaded when its own
     modules need them (lazy boot);
   - apply every delta in the stack that names it, in order, and strike it from their lists;
   - load its images and admit its modules (`admit`).
4. **Run.** Its simulations run under the existing one-simulation-at-a-time lock. Every result is tagged with the
   isle and the reproduction block, so a result can always be traced to the exact state it was computed from: the
   user's "tied logically to the isle". Every save writes a delta with its owed-to list.
5. **Next swap or cycle.** Its deltas stay in the stack until every isle that could need them has taken them in.

Swap time is predicted before it is offered: the bytes to move divided by the measured MB/s of the submersed-isle
partition (IsleStorageDrive rows), plus image load and module boot times from the lazy-boot history. "It will just
take longer" becomes a number shown in the plan, not a surprise.

## 7. Steps (each its own branch; plan first, then build in order)

| Step | What | Needs devices? |
|---|---|---|
| **sub-0** | Measure: memory and boot time per module and per app set (lazy-boot records already hold boot times), size of each module's data (per-class row counts and bytes in today's SQLite). It answers "how much isle fits surfaced at once". | Reads only |
| **sub-1** | Row identity `_isle_key` + `_version`, opt-in per class; selftests on SQLite and MariaDB adapters | No |
| **sub-2** | IsleDelta ledger written in the save transaction; the owed-to list from the object-to-module mapping; the submersion stack and per-isle backlog; selftests: any order of swaps ends with the same rows and an empty stack | No |
| **sub-3** | The mark: every app and module submersible or constant; enabling submersible isles refused while any is unmarked; overlap from manifests; reuse of overlap_advisor selectors | No |
| **sub-4** | A `submersed-isle` storage role, never on a partition that holds a backup role; `isle` verbs to stash and fetch an isle's modules, images and data; swap-time prediction from drive measurements | Yes (sudo, the user) |
| **sub-5** | The isle-switch engine, custom code in the core (S6): the isles and what each names (replacing `POLARI_ISLE_SETS`; how the Isle App reads them is S7); surface loads overlapping rows plus referencing objects; submerge and surface as plan items | No (selftests) |
| **sub-6** | `isle submersion cycle` and cycle-due detection (stack size and memory past a knob, offered as a planned action) | No (selftests) |
| **sub-7** | First real swap: one small submersible app on pol-core, made-up data, after the restore drill has passed | Yes, the user's go |
| **sub-8** | Isle App view: the main isle, each submersed isle, the stack and what each isle owes, cycle due, predicted swap time | No |

sub-0 to sub-3 can start now. sub-4 waits for the storage release, sub-7 for a proven restore.

### Built (source-tested)
- **sub-1 + sub-2, 2026-12-04**: framework branch `pol/sub-ledger` (`06be3a35`, off dev `45584688`). Merged into dev on 2026-12-05 (`db8fd111`).
  `polariDBmanagement/isle_ledger.py` plus hooks in both managedDB write paths; `selftest_isle_ledger.py` 37 checks
  (real SQLite, every surfacing order of three isles); the existing DB selftests unchanged and passing.
  Shapes settled while building:
  - Row key: `base/<id>` for a row that existed before submersion (every isle holds it under the same id),
    `<isle>/<id>` for a row born later. Classes without an `id` are refused by name.
  - Deltas are written into the surfaced isle's **own** database (`polari_isle_delta`), because only there can they
    share the row's transaction. `Stack.harvest` moves them to the stack (`polari_isle_stack`, one database for the
    whole isle) at submerge; a crash in between doubles nothing.
  - The whole-tree flush (DELETE + REPLACE per class) is diffed against the stored rows, so an unchanged row records
    nothing and a dropped row is a deletion.
  - For a tracked class the schema-stability retry is off: it would write the row without its delta.
  - Not yet: the guard that refuses saves on an isle that still owes changes (part of the switch engine, sub-5);
    the shared-DB scope path is written but not yet exercised by a test; MariaDB not run.
  - The delta and stack tables are the core's own tables (like `polari_persist_state`), not row classes: a delta
    cannot be a row saved through the ledger it feeds. Settled by S6.
- **sub-3, 2026-12-04**: framework branch `pol/sub-marks` (`62d16277`, off `pol/sub-ledger`; merged into dev on 2026-12-05, `db8fd111`) and
  polari-cli `pol/sub-marks` (`17fcf3a`). Following S6 the ledger moved into a core package, **`polariSubmersion/`**
  (`ledger.py`, `marks.py`), listed in the core packages. `selftest_marks.py` 43 checks on made-up modules, through
  the real save path; `selftest_ledger.py` 38.
  - The mark is `app.submersion` in a module's `polari-app.json`: `submersible` or `constant`. It is hand-set, kept
    through a manifest regeneration, and validated.
  - What blocks turning submersion on: any unmarked module; a module the core requires marked submersible; a
    constant module requiring a submersible one.
  - An isle holds the submersible modules it names, the submersible modules those require, and every constant
    module. The isles holding a class are the owed-to list of a change to it. A class no module claims is the
    core's and is owed to every isle. A class only one isle holds is not followed at all.
  - The tracked classes and owed-to lists can no longer be named by hand (`POLARI_ISLE_TRACKED` and
    `POLARI_ISLE_OWED` are gone). Until the isle rows of sub-5, the isles and what each names come from
    `POLARI_ISLE_SETS` (JSON, `main` required).
  - An isle that is named but not fully marked saves nothing and says why.
  - Overlap of two isles is given in the overlap advisor's write-item words (class-wide until a run narrows it).
  - Commands: `pol modules submersion list | check | constant <module>... | submersible <module>... | unmark <module>... | sets [<json>]`
    (shortened 2026-12-05 at the user's word: the mark, then the list of modules; no `mark` word in between).
  - **All 75 real modules are unmarked** (2026-12-04). Marking them is the user's choice, not derived.
  - Not yet: isle apps (the Docker apps of Isle-Mesh) carry no mark; core classes without an `id` column would be
    refused on save once submersion is on, and sub-0 must list them from a real database first.

## 8. Risks named early

- **Overlap volume.** Community-scale simulations may touch shared rows heavily. Then most deltas are owed to most
  isles, and every swap carries a large catch-up. sub-0 and sub-3 should measure this on a real simulation before
  sub-5 is built.
- **Constant apps cost memory everywhere.** They stay surfaced through every swap, so they eat into the room each
  submersed isle has. sub-0 measures them first.
- **Stack growth.** Every save writes a delta, and the stack only shrinks when isles are surfaced. Cycle-due
  detection (5.4) is the answer; sub-0 sets its default from real numbers.
- **Hidden state outside the database.** Engines and files in Docker volumes are not rows. A submersible app must
  declare its non-row state (volumes, files), or it cannot be submerged. That is the same rule as the device-backup's
  "not covered" list.
- **Swap during a run.** Forbidden. A swap takes the simulation lock like any multiscale run.

## 9. Decisions for the user

Ruled by the user, 2026-12-04:

- **S1. Same trust domain: yes.**
- **S2.** Submerged isles have their modules, apps, images and related data stashed on reserved **submersed-isle
  partitions**, entirely separate from backups. They are part of the isle itself, not a backup.
- **S3.** When isles change the same row, every change is kept until every app that could need it (from the
  object-to-module mapping, and so every submersed isle) has had it applied. A **cycle** command goes through all isles
  and empties the stack, so the isle stays coherent however many changes and swaps happen. Cycle-due is detected from
  how much memory the stack takes.
- **S4.** On a switch, load from the target isle's database only the overlapping rows and the objects that reference
  them. A dedicated isle-switch engine does the switch, using the plan and module comparisons.
- **S5.** Yes, but an app that is not submersible must be **constant**: the same on every isle, kept through every
  cycle. With submersible isles enabled, every app and module must be marked submersible or constant.
- **S6.** (the user, 2026-12-04, verbatim: "since this is critical core functionality we should define this as
  custom code in the core of polari") Submersible isles are **custom code in the core of Polari**: the ledger, the
  stack, the marks, and the switch engine and cycle still to come. They are not a module and not generated rows.
  Home: `polari-framework/polariSubmersion/`. This is the stated exception to "no hand-wired code, use the engine's
  generated tables and APIs", which stays the rule for app and module work.

Open:

- **S7.** How the Isle App reads the isles, the stack and what each isle owes (sub-5, sub-8): through a door the
  core itself provides (custom, like the rest of S6), or through engine-generated row classes that the core fills.
