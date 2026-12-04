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

## 2. Words (proposed; the user to confirm, section 9)

| Word | Meaning |
|---|---|
| **main isle** | The isle whose data is the shared truth. There is exactly one. |
| **submersed isle** | A named, plan-anchored variant of the isle: a set of apps (and their modules, engines, logic) plus the data those apps own or touch, branched from the main isle at a known point. It is either *surfaced* (running) or *submerged* (parked: snapshot plus deltas on storage). |
| **submersible app** | An app (or module) whose plan marks it as one that may be moved into a submersed isle. Only these may be submerged. The mark is what keeps its results tied to the isle. |
| **surface / submerge** | Bring a submersed isle up (load its data, replay its backlog, admit its modules) / park it (quiesce, record its position, put its modules away, free the memory). |
| **delta** | One recorded change to one row on one isle: which row, which fields, from what to what, at which version, and why (which run, plan or person). |
| **base** | The point in the main isle's history where a submersed isle branched off. |
| **backlog** | For each isle, the deltas made on other isles that it has not taken in yet. |
| **overlap** | Rows, or classes of the data model, that two or more isles have both changed since their common base. |

A submersed isle is **not a new network and not a new trust domain**. It runs on the same devices, under the same root
CA, with the same keys (the "backup = same isle" rule of 2026-12-03 applies, not the "fresh isle" rule). It is a
logical isle: an app set plus a data branch. This is the proposed reading, decision S1.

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

### 5.3 Positions, base and backlog
- Each isle keeps a **position**: the last delta of every other isle it has taken in (a vector, one entry per isle).
- A submersed isle's **base** is the main isle's position when it branched.
- **Backlog of isle X** = every delta on any other isle that X's position has not reached, filtered to the classes
  and rows X actually holds. This is the "backlog of all changes that need done across all existing isles", one
  list per isle, always computable.

### 5.4 Overlap
- **Data-model overlap** (cheap, known before any run): the classes two isles' app sets both hold. Computed from the
  module manifests (classes, WHOLE and SUBSET) that `module_data_move` already reads.
- **Data overlap** (after runs): rows with deltas on two or more isles since their common base.
- Rule:
  - A delta that touches a row no other isle changed applies cleanly, in any order. Swaps can happen in any order
    because of this.
  - A row changed on two isles is a **conflict**. It is held as a planned decision, never auto-merged, unless the
    class declares a merge rule (decision S3).
- The overlap advisor already does this analysis for simulation branches (selectors, "cannot prove disjoint" when a
  reference is dynamic). The ledger reuses its selector vocabulary, so a run's lock manifest, its advisor findings
  and its deltas all name rows the same way.

## 6. Submerge and surface (the swap)

A swap is a plan item, chosen once (choosing the plan is the approval):

1. **Quiesce** the surfaced isle's apps (`/api/quiesce`). The ledger records its position.
2. **Submerge** it:
   - its modules are put away (`put-away`; tables kept);
   - its data subset is snapshotted to its parking partition (a storage role; section 7, sub-4);
   - memory is freed.
3. **Surface** the next isle:
   - its snapshot is loaded (the `module_data_move` regimes);
   - its **backlog is replayed** (clean deltas apply; conflicts stay held);
   - its modules are admitted (`admit`).
4. **Run.** Its simulations run under the existing one-simulation-at-a-time lock. Every result is tagged with the isle,
   its position and the reproduction block. A result can therefore always be traced to the exact state it was
   computed from: the user's "tied logically to the isle".
5. **Write back** to the main isle only through a plan (decision S4). The main isle's position advances, and every
   other isle's backlog grows by those deltas.

Swap time is predicted before it is offered: the snapshot size divided by the measured MB/s of the parking partition
(IsleStorageDrive rows), plus module boot times from the lazy-boot history. "It will just take longer" becomes a
number shown in the plan, not a surprise.

## 7. Steps (each its own branch; plan first, then build in order)

| Step | What | Needs devices? |
|---|---|---|
| **sub-0** | Measure: memory and boot time per module and per app set (lazy-boot records already hold boot times), size of each module's data (per-class row counts and bytes in today's SQLite). It answers "how much isle fits surfaced at once". | Reads only |
| **sub-1** | Row identity `_isle_key` + `_version`, opt-in per class; selftests on SQLite and MariaDB adapters | No |
| **sub-2** | IsleDelta ledger written in the save transaction; positions; backlog query; selftests including replay in different orders giving the same result | No |
| **sub-3** | Overlap engine: data-model overlap from manifests, data overlap from deltas; conflicts as planned decisions; reuse of overlap_advisor selectors | No |
| **sub-4** | A `submerged` storage role (parking partition) and `isle` verbs to park and fetch a snapshot; swap-time prediction from drive measurements | Yes (sudo, the user) |
| **sub-5** | SubmersedIsle and SubmersibleApp rows (engine-generated APIs), the submersible mark in an app's plan, submerge and surface as plan items | No (selftests); first real swap needs the user's go |
| **sub-6** | First real swap: one small submersible app on pol-core, made-up data, after the restore drill has passed | Yes, the user's go |
| **sub-7** | Isle App view: the main isle, each submersed isle, its backlog, its conflicts, predicted swap time | No |

sub-0 to sub-3 can start now. sub-4 waits for the storage release, sub-6 for a proven restore.

## 8. Risks named early

- **Conflict volume.** Community-scale simulations may touch shared rows heavily. If most deltas conflict, swapping
  degenerates into manual merging. sub-0 and sub-3 should measure this on a real simulation before sub-5 is built.
- **Ledger growth.** Every save writes a delta. Retention is needed: deltas below every isle's position can be
  compacted into the main isle's snapshot. That is the same "how many to keep" question the backups had.
- **Hidden state outside the database.** Engines and files in Docker volumes are not rows. A submersible app must
  declare its non-row state (volumes, files), or it cannot be submerged. That is the same rule as the device-backup's
  "not covered" list.
- **Swap during a run.** Forbidden. A swap takes the simulation lock like any multiscale run.

## 9. Decisions for the user

- **S1.** Is a submersed isle the same trust domain (same root, keys and devices: a logical isle and a data branch),
  not a new network? *Proposed: yes.*
- **S2.** "Submersing one isle in memory": the reading here is that the **surfaced** isle is in memory and running,
  and submerged ones are parked on storage as a snapshot plus deltas. Is that right, or should several isles be held
  in memory at once when they fit?
- **S3.** When two isles changed the same row: *proposed default:* hold it as a planned decision. A class may declare
  its own merge rule (for example, counters add, sets union).
- **S4.** Does a surfaced isle's work reach the main isle only through a chosen plan (*proposed*), or automatically
  when it is submerged again?
- **S5.** Can a submersed isle hold apps that are **not** marked submersible, read-only, as context for its run?
  *Proposed:* yes, read-only. Their rows are never written there, so they never conflict.
