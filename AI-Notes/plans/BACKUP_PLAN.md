# Backups - pol's plan (2026-11-18)

The verbs are `isle backup ...` (decision 1 in section 7: the isle CLI owns storage and the copy to disk; the
core has no `pol`). Built so far, source-tested only: `isle backup plan | create | list | verify | release-hold`
and the release-run step kind `backup` (section 6, "Built 2026-11-20"), `isle backup restore <id> --drill`
(section 6, "Built 2026-11-22") and `isle backup restore <id> --apply` for the data of Polari instances, with
`isle backup before list | drop | undo` (section 6, "Built 2026-11-22, afternoon"). None of it has run on a real
machine's data except `plan`. Not built: putting the isle's own two folders back, going back to the kept data
after a restore that succeeded, the fetch of other machines' device-backups, the items the isle CLI cannot name
by itself.

**The word (the user, 2026-11-20): "Jusst call it a device-backup instead of a set, there are a lot of things called
sets, it is too generic."** A device-backup is one backup of one machine taken at one time. The word "set" is not
used for it anywhere: not in this plan, not in a verb, not in a file name. Fourth in the user's order of work (RELEASE_RUN_PLAN.md, "Priority order"):
after the one-command release, the apt separation and storage. It is step st-5 of STORAGE_ROLES_PLAN.md and a
precondition of the operating-system overwrite (section E of the release plan: "a backup of the device's isle
state exists and was verified").

## 1. Rulings this plan is built on (the user)

| # | Ruling | Date |
|---|---|---|
| B1 | Backups are never encrypted and there is no knob for it. | 2026-11-12 |
| B2 | Local only, never cloud by default. | 2026-11-12 |
| B3 | Each backup belongs to the Polari instance responsible for the data, so that instance can restore it. | 2026-11-12 |
| B4 | The home is the removable 250 GB SSD. It holds releases and backups only, never Docker's store or live data. | 2026-11-12 |
| B5 | A removable disk is in mode `backup` (a full copy) or `export` (a fresh isle modelled on this one; no secrets, only module-defined data, names kept). | 2026-11-12 |
| B6 | Every step is an `isle` or `pol` verb; a plan is approved once and then runs. | 2026-11-14 |
| B7 | Do not duplicate what the engine already automates; no hand-wired routes. | 2026-11-18 |

This plan covers mode `backup`. Mode `export` needs a label on every data class (proposed 2026-11-13, not
ruled) and follows as its own step.

## 2. What exists and is reused (nothing of it is rebuilt)

| Piece | Where | Used for |
|---|---|---|
| Write gate with flush: `POST /api/quiesce`, `GET /api/quiesce/status`, `POST /api/quiesce/release` | engine, `polariApiServer/quiesce.py` | a still, fully written instance database while it is copied; reads keep working |
| Restore of an object tree from a database file | engine, `restoreFromDatabase` (the normal warm start) | a restore is "put the files back, start the instance" |
| Database dump inside one transaction, row counts before and after as the receipt | `pol swarm relocate` (the database mover) | MariaDB and Keycloak's database |
| Staged copy, check, swap, keep the previous generation, a journal file in the volume | same mover; the engine reports a left-over journal on `/api/health` | restore never writes over the only good copy |
| Restore drill: restore into a scratch database, compare counts, change nothing | `pol odoo restore-drill` | the proof that a device-backup can be restored |
| Volume archive before removal | `pol purge` | the plain file copy of a volume |
| Odoo dump and nightly timer | `pol odoo backup`, `backup-cron` | stays as it is; a device-backup calls it as one item |
| Journaled operation under a lock, with resume | `isle-cli/scripts/operations.py` | `create` and `restore` are operations, not loose scripts |
| Partition with the role `backup`, its marker and health | STORAGE_ROLES_PLAN.md (not built yet) | the target; until then the SSD is checked by its filesystem identifier |

## 3. What there is to back up (measured 2026-11-18, read-only)

| Machine | Polari instance data | Isle state | Not in a backup (proposed) |
|---|---|---|---|
| core | lean instance, one volume, 15 MB (sqlite) | settings and CA under `/etc/isle-mesh` (about 160 MB without the package store), state under `/var/lib/isle-mesh` (small without the two large folders) | package store 22 GB (public packages; a replica is on pol), release files 8.8 GB (they are releases, mirrored by the release run), operation journals 2.8 GB (decision 3) |
| pol | swarm instance: backend 162 MB, MariaDB 111 MB (Keycloak's database is in it), file store under 1 MB; the isle-deployed instance 10 MB; the forge 63 MB (stopped); volumes of a lean stack that is not running, 108 MB | settings 18 MB, state small | release files 4.4 GB, journals 1 GB, the package replica (a placed dataset) |
| econ | backend 109 MB, MariaDB 98 MB, file store under 1 MB; Odoo when it runs | settings under 1 MB, state small | release files 1.3 GB, journals 1 GB |

All three machines together are under 1 GB per round of device-backups without journals. The SSD has 217 GB free. Docker images are
never in a backup: they come from a release.

## 4. A device-backup

One folder per device-backup on its home: `device-backups/<device>/<id>/`. Inside: one file per item and
`device-backup.json`. The device name is read from the machine when it runs; no name is written into the code.

- `device-backup.json`: id, slot (`release` or `long-term`, section 4a), device name, instance names, time, release number and CLI versions, and for every item its
  kind, source, method, size, sha256 and receipt (row counts for a database). Names only, no addresses.
- Items and how each is taken:
  - instance database and data volume: gate up through the quiesce door, copy the volume, gate down. If the
    gate cannot be raised the item fails; nothing is copied from a moving database.
  - MariaDB, Keycloak's database: a dump inside one transaction, counts recorded.
  - file store, forge: archive of the volume.
  - isle state: archive of the listed folders, read as root.
  - Odoo: `pol odoo backup`, its receipt recorded.
- A device-backup is complete only when every item was re-read from the target and its sha256 matched. An
  incomplete one is marked so and never offered for restore.
- Files are owned by root, mode 0600. No secret appears in a file name.

## 4a. When one is made and how many are kept (the user, 2026-11-20)

Verbatim: "We only need 2 Backups, 7 is far too many. Only on a release or an update should we do a backup. One
Backup should be a longer term backup (weekly, so if we find a issue that carried through releases we can fall back
to something older) and then per-release so that if a release goes badly we can roll back easily."

- Two device-backups are kept per device, in two slots:
  - `release`: taken right before a release or an update changes the device. It is what a bad release rolls back to.
  - `long-term`: an older one, about a week old or more, for a fault that went unnoticed through several releases.
- A device-backup is made only as part of a release or an update. There is no timer and no nightly run.
- Pol's reading of "weekly" together with "only on a release or an update" (not ruled, said to the user): no
  timer makes the long-term one. When a release makes a new `release` device-backup and it is verified, the
  previous `release` one is not deleted if the `long-term` one is 7 days old or older (or absent): it becomes the
  new `long-term` one and the old `long-term` one is deleted. Otherwise the previous `release` one is deleted.
  So the long-term one is always older than the release one, and it moves forward at most once a week.
- Nothing is deleted before the new device-backup is complete, so three exist for a moment and two afterwards.
- `sudo isle backup create --yes` by hand stays possible for a test; it fills the `release` slot by the same rule.

## 5. Verbs

    isle backup plan [--json]             BUILT. read-only: what a device-backup of this machine would hold, sizes, its home and the free space
    sudo isle backup create --yes         BUILT. journaled: writes one device-backup, re-reads it, then applies the two-slot rule
    sudo isle backup list [--json]        BUILT. the device-backups of this machine, their slot, complete or not
    sudo isle backup verify <id>          BUILT. re-reads every file against device-backup.json
    sudo isle backup release-hold         BUILT. lowers a write gate that an interrupted device-backup left up
    sudo isle backup restore <id> --drill BUILT. unpacks into a scratch folder, compares with the archives, opens the databases, changes nothing
    sudo isle backup restore <id> --apply [--item <name>]...        BUILT. says what would be put back, changes nothing
    sudo isle backup restore <id> --apply --yes [--item <name>]...  BUILT for the data of Polari instances. journaled: unpack beside, stop, two renames, start, check; undone when the check fails
    sudo isle backup before list [--json]  BUILT. the data an instance had before a restore, kept beside its data
    sudo isle backup before drop <item> --yes   BUILT. removes it
    sudo isle backup before undo --yes     BUILT. puts a restore that did not finish back as it was

- `restore --apply` refuses a device-backup that is incomplete, one of another device, and one that has not
  passed a drill on this CLI version.
- A release-run step kind `backup` (BUILT, `{"verb": "backup"}`, no parameter): every packet that changes a
  device takes a device-backup of it first (the user, 2026-11-20: "Only on a release or an update"). This is also
  what the overwrite needs. If the device-backup is not complete, the run stops there and nothing after it starts.
  A runner older than this does not know the step, so the first packet that can carry it is the one after the
  release that installs this CLI.

## 6. Steps (each ships as a release-run packet)

| Step | What | Proof |
|---|---|---|
| bk-0 | The decisions in section 7 | the user's words |
| bk-1 | `pol backup plan` (read-only) | it lists on each machine what section 3 measured by hand |
| bk-2 | `create`, `list`, `verify` for one machine, target on the same machine (pol) | a complete device-backup on the target; a file changed by hand is caught by `verify`; the two-slot rule holds over three runs a week apart (clock injected) |
| bk-3 | `restore --drill`, then `restore --apply` on a test instance | one restore actually performed, counts equal |
| bk-4 | The other two machines (decision 2) | one complete device-backup per machine on the target |
| bk-5 | The release-run step kind | a release takes the device-backup itself before it changes a device, and stops if that fails |
| bk-6 | Mode `export` | a fresh isle set up from an export, names kept, no secret carried |

bk-1 needs no decision except where the verb lives (decision 1); it reads only.

### Built 2026-11-20: `isle backup` and the release-run step (bk-1, bk-2 and bk-5, for what the isle CLI can name)

State: **source-tested** on pol, isle CLI dev `6287d2a`. In no release, installed nowhere, no device-backup
has been written on any machine, no instance's write gate was raised (one read-only status question to pol's
own instance, over verified TLS).

- Where a device-backup lives (the user, 2026-11-20: "The device backup can live on the 500 GB HDD Internal"):
  on the partition this machine records with the role `backup`, in `device-backups/<device>/<id>/`. A machine
  that records no such partition keeps them in its state folder (`/var/lib/isle-mesh/device-backups/`). A
  recorded `backup` partition that is away, read-only or without its marker is a refusal, never a silent fall
  back to the state folder. More than one is a refusal too.
- To be said plainly about pol's internal disk: it is ONE partition today and that partition holds the package
  replica (a placed dataset). A role is per partition, so `backup` there needs its own partition; shrinking the
  existing one is the user's decision and their sudo steps. Until then pol's device-backups go to its state
  folder on the system disk (about 300 MB needed, 35 GB free). Pol also has no storage records yet (the roles
  verbs are not in the installed release).
- What one holds:
  - `/etc/isle-mesh` without `apt/repo` (the package store). The repository's signing-key folder and the CA key
    are in it (decision 4).
  - `/var/lib/isle-mesh` without `artifacts`, `operations` (decision 3) and the device-backups themselves.
  - the data volume of every Polari instance the isle CLI deployed on the machine: the isle's own instance on
    the core, and every instance record with the role `backend`. A running instance is copied only behind the
    engine's write gate (gate up, wait for the flush, copy, gate down); one that is not running is copied as it
    lies. A gate held for something else is not touched and the item fails.
  - Every other named Docker volume is listed under "not covered" in the plan and in `device-backup.json`.
- Not covered yet, and owed: MariaDB and Keycloak's database, the file store, the forge and Odoo (pol's swarm
  instance; nothing declares them to the isle CLI - Polari has to say what its data is, decision 1); the router's
  virtual machine on the core; the instance's runtime folder in the home folder; credential files in a checkout.
  So on pol a device-backup today holds the isle settings, the isle state and the isle-deployed instance (10 MB),
  not the swarm instance.
- How it is written: one gzip tar per item, read as root straight from the folder (no helper container, no image
  to pull), sha256 taken while it is written; `device-backup.json` is written first as incomplete and marked
  complete only after every file was read back and its size and sha256 matched. Folders 0700, files 0600. The
  first item that fails stops it: it stays incomplete, exit 1, nothing older is touched.
- The two-slot rule (section 4a) runs only after that: the previous `release` one becomes `long-term` or is
  deleted. An incomplete one left by an interrupted run is removed by the next `create`; one whose record cannot
  be read is left alone and shown as damaged.
- It is a journaled operation (`operations.py`, one lock, one device-backup at a time, `sudo isle operation
  retry <id>` resumes). The write gate is held under the operation's id, so a retry takes its own hold back.
- Free space: refused unless the home has twice what is copied plus 256 MiB.
- Files (isle CLI): `device_backup.py`, `device_backup_items.py`, `backup.sh`, `test-device-backup.py` (33
  tests: temporary folders, a made-up machine and a made-up write gate; real `tar` only), and small changes in
  `operations.py`, `release_run.py`, `storage_migrate.py` (the verified POST can take the same route as the GET),
  `index.js`, `test-operations.py`, `test-release-run.py`.
- A fault the tests caught before anything ran for real: the first version would have put the device-backups
  folder into the state archive it was writing. Every left-out path is now excluded whether or not it existed
  when the listing was made.
- These are pol's choices, not rulings, and can be changed: gzip tar as the format; twice the size as the free
  space rule; stop at the first failed item; the state folder as the home of a machine with no `backup` partition.

### Built 2026-11-22: `isle backup restore <id> --drill` (the first half of bk-3)

State: **source-tested** on pol, isle CLI dev `b3c8c71`, for release 92. Installed nowhere. No drill has run on a
real device-backup: the three machines hold their first device-backups from release 91, and the CLI installed
there does not have this verb.

- What it shows: that a device-backup can be unpacked whole, with what the archives hold. It is not a restore.
  Nothing is put back, no instance is stopped and no write gate is raised.
- The steps, in this order:
  1. Root only, and under the same lock as `create`: a drill and a device-backup never run at the same time.
  2. A device-backup that is incomplete, damaged or of another device is not drilled.
  3. Every file is read again against `device-backup.json` (what `verify` does). A file that no longer matches
     stops it before anything is unpacked.
  4. Each archive is read from start to end without unpacking: every entry with its size, sha256, permissions
     and owner. An entry that would be written outside its folder stops it before anything is unpacked.
  5. Free space: the bytes of all regular files plus 256 MiB must be free beside the device-backup.
  6. Each archive is unpacked by `tar` with its owners and permissions into `drill-<id>/<item>/`, beside the
     device-backup (folder mode 0700). A folder left there by an interrupted drill is removed first; anything
     else in that place (a link, a file) is refused and left alone.
  7. Every unpacked entry is compared with what step 4 read: missing, another kind, other bytes, a link that
     points elsewhere, two names that are no longer one file, other permissions, another owner, and anything
     unpacked that the archive does not hold.
  8. In the data of a Polari instance every SQLite database is found by its first bytes (not by its name),
     opened read-only, checked whole by SQLite (`PRAGMA integrity_check`), and the rows of each table are counted.
  9. The scratch folder is removed whether the drill passed or not. If it cannot be removed, the last line says so.
- The result is kept as `drill.json` in the device-backup's folder (mode 0600): passed or not, per item the
  counts, up to 100 lines of what was wrong, the tables and row counts of every database, the CLI versions, and
  the sha256 of each archive it was run on. `isle backup list` shows `drill: passed | failed | none | unreadable`.
  A record made on other archives than the ones the device-backup names now counts as `none`.
- The row counts are what `restore --apply` is to compare against after it has started the instance again
  (bk-3's proof: "counts equal"). That comparison is not built.
- What the drill does NOT show: that the engine starts on the unpacked data (no instance is started), and
  anything about data the device-backup does not hold (the list of "not covered" items above is unchanged).
- Files (isle CLI): `device_backup_drill.py` (new: reading an archive, comparing, opening databases; it changes
  nothing itself), `device_backup.py` (the verb, the record, the column in `list`), `backup.sh`, `index.js`,
  `README.md`, `test-device-backup-drill.py` (30 tests: the made-up machine of `test-device-backup.py`,
  temporary folders, real `tar` and real SQLite files; no network, no real disk).
- Deliberate breaks of the two code files: 57. The tests noticed 56 at first. The one they missed (a database that
  opens and can be counted but fails SQLite's own check was reported as whole) got a test of its own and is noticed now.
- These are pol's choices, not rulings, and can be changed: the scratch folder beside the device-backup (so it
  is on the `backup` partition where there is one); keeping the result as a file in the device-backup's folder;
  `--apply` asking for a passed drill "on this CLI version" is in section 5 and the record carries the versions
  for it; only SQLite databases are opened (MariaDB and the others are not in a device-backup yet).
- Next (the second half of bk-3): `restore --apply`. It changes a live machine (stops an instance, swaps its
  data), so its design goes to the user before it is built for anything but a made-up machine.

### Accepted 2026-11-22: `isle backup restore <id> --apply` (the second half of bk-3)

The user accepted this on 2026-11-22 (their words are under the questions below). What was built from it, and
where the build differs, is in "Built 2026-11-22, afternoon" right after the questions.

- What it is for (the user, 2026-11-20): "per-release so that if a release goes badly we can roll back easily".
  A device-backup holds data, not programs. So `--apply` puts data back; going back to the earlier programs is a
  release (the packet of the release before). The two together are a rollback.
- The verb: `sudo isle backup restore <id> --apply --yes [--item <name>]`. A journaled operation under the
  device-backup lock, like `create`.
- Refused before anything is touched: an incomplete or damaged device-backup; one of another device; one with no
  passed drill of these archives on this CLI version (section 5); too little room for a second copy of the data.
- For the data of one Polari instance, in this order:
  1. unpack into a new folder beside the live data, on the same filesystem (the drill's unpacking and comparing);
  2. stop the instance's container;
  3. rename the live data aside as `before-<id>` and the new folder into its place (two renames, no copy);
  4. start the container and wait for its health answer;
  5. compare the row counts with those in `drill.json`.
  If step 4 or 5 fails, the two renames are undone and the container is started on the data it had. The folder
  `before-<id>` is kept until the next `--apply` or until a person removes it with a verb of its own.
- For the isle's own two folders (settings and state): the same two renames, with every isle service of the
  machine stopped first. This is the part with the most ways to go wrong: the state folder records which release
  is installed, and after a rollback of data alone it would name the older one while the newer programs run.

**Answered 2026-11-22.** The user, to a list that had these questions as one of its points: "yes to adding them to offline package, for ithers just go with your recommendations".
So the recommendation of each question stands: (1) only the instances' data by default, the isle's own two
folders only when named with `--item`; (2) a release run never calls `--apply` by itself; (3) the first real
`--apply` is on a made-up instance on pol, with the user's go and sudo; (4) the counts are read from the database
file opened read-only, as the drill reads them, and nothing is added to the engine by hand.

The questions as they were put (pol's recommendation first):
1. Which items by default? Recommendation: only the instances' data. The isle's own folders only when named with
   `--item`, because of the last point above.
2. May a release run call `--apply` by itself when a later step fails? Recommendation: no. A person types it; the
   failed run says which device-backup it took and prints the command.
3. Where is the first real `--apply` tried? Recommendation: on a made-up instance on pol (a second instance with
   no real data, deployed for this and removed after), never first on the core. That needs the user's go and
   their sudo.
4. How are the counts read after the start (step 5)? Open: by opening the database file read-only while the
   instance runs, or by asking the engine. Asking the engine is right only if it already has such an answer;
   nothing is added to the engine by hand for this.

### Built 2026-11-22, afternoon: `isle backup restore <id> --apply` for the data of Polari instances

State: **source-tested only**. In no staged packet (release 92 was built before it), installed nowhere, run on no
real instance and against no real Docker. Isle CLI branch `pol/backup-apply` (`5383564`), new file
`isle-cli/scripts/device_backup_apply.py`, tests `scripts/test-device-backup-apply.py`.

- The verbs are in section 5. Without `--yes` it says which instances it would put back, how large the data is
  and which containers it would stop and start, and changes nothing. With `--yes` it runs through the operation
  journal (`operations.py`), under the same lock as `create` and the drill, so none of the three runs beside
  another. `sudo isle operation retry <id>` continues one that stopped.
- Refused before anything is touched: not root; `--yes` outside the journal; no such device-backup; incomplete,
  damaged, of another device; a file that no longer matches its record; no passed drill of these archives, or one
  made with another isle CLI version than the machine runs now; an item the device-backup does not hold; an item
  named twice; one of the isle's own two folders; an instance that is not deployed now; an instance that uses
  another volume than the one in the device-backup; data that is not the plain `_data` folder of a local Docker
  volume on the filesystem of its parent; Docker not saying which containers use the volume; a container on the
  volume that is neither running nor stopped (paused, restarting); a running instance whose record names no
  address for the health question; too little room for a second copy plus the 256 MiB kept free.
- One instance, in the order of the accepted text: (1) unpack into `restore-<id>-<operation>` beside `_data` and
  compare every entry with the archive, as the drill does; (2) stop every running container that uses the volume,
  not only the backend; (3) rename `_data` to `before-<id>-<operation>` and the new folder to `_data`; (4) start
  the containers that were stopped, last stopped first, and ask `<api>/api/health` over verified TLS until it
  answers or five minutes are up; (5) open the databases of the live data read-only and compare with the tables
  the drill read.
- What step 5 treats as a failure: a database that is gone or not whole, a table that is gone, a table that held
  rows and holds none. A count that only moved is told and does not fail, because a started instance writes.
  This is pol's reading of "compare the row counts": equal counts cannot be asked of a running instance.
- Undo, when 1 to 5 fails: stop the containers, the two renames back, remove the unpacked folder, start the
  containers, ask for the health answer. The result line says which of these it reached. If a container does not
  start on the data it had, the run stops and says so; the record stays and the next run starts there.
- An instance that was not running is put back by the two renames and compared with its archive; nothing is
  started and no database of it is opened.
- Several instances: one after the other. The first that cannot be put back ends the run; the ones before it stay
  put back, and the run says which. A retry of the same operation leaves those as they are.
- While one instance is being put back, a record of it is in the state folder (`restore-apply/<item>.json`),
  written before each step and removed when the instance is put back or undone. A record that is still there
  means the restore was interrupted: `before undo --yes` puts that instance back as it was, and so does the next
  `--apply --yes` before it does anything else. `--apply` without `--yes` then only says that. A record that
  cannot be read stops everything and names the volume to look at.
- `before-<id>-<operation>` holds the data the instance had. It stays until the next restore of that instance has
  succeeded or `before drop <item> --yes` removes it. It is inside the volume's folder beside `_data`, so a later
  device-backup does not hold it, and it takes the room of one more copy.
- A restore raises no write gate: the containers are stopped while the data is swapped.

Where the build differs from the accepted text, said plainly:
- The isle's own two folders are **not** put back, also not when named with `--item`; naming one is a refusal
  that says so. The accepted answer was "only when named"; the part that stops every isle service is not built.
- There is no verb that goes back to the `before-` data after a restore that succeeded. A person who wants that
  today has no command for it; it is the next small piece.
- `before undo --yes` is new: without it the only way to put an interrupted restore back was to start another.

Tested (34 tests; 48 deliberate breaks of the code, each noticed by a test - one of them, the record written
before the stop, only after a test was added for it): a made-up device in temporary
folders, real `tar` and SQLite, a table in place of `docker ps | stop | start`, an object in place of the health
answer. Not seen, and not claimed:
- any real instance; any real stop, start or rename. One thing was looked at on pol's Docker (27.3.1) without
  changing anything: `docker ps --all --filter volume=<name>` lists a container only for the whole volume name
  (the name without its first or last letter lists none) and prints the two fields the code reads. One thing
  rests on reading how Docker works, not on a run: that Docker leaves extra folders beside `_data` in a volume's
  folder alone and removes them with the volume.
- a machine that restarts in the middle. The record and the undo are tested by an error
  raised at four points (after the unpacking, after the stop, between the two renames, after the start); a
  container with a restart policy that Docker starts by itself after a reboot is covered by the undo stopping
  it first, in the test only.
- the first real run: on a made-up instance on pol, with the user's go and their sudo (answer 3 above).

### Done ahead of bk-0 (2026-11-18): `pol backup plan`

Overtaken by `isle backup plan` above for the isle's own data. It still lists Polari's other volumes, which is
what Polari will have to declare to the isle CLI.

Source-tested on pol; on the pol CLI's dev since 2026-11-20 (pushed); in no release, installed nowhere.

- `pol backup plan [--target <mount point>] [--table]` - read-only, no sudo. Lists the named Docker volumes it
  has a rule for (instance data, MariaDB, file store, forge, Odoo) with size, the running containers that use
  each, and how each would be taken (a volume nobody runs on is a plain copy); the isle's settings and state
  folders; what is left out and why, with sizes; a volume with no rule under "Not covered", never dropped
  silently; the total; and whether the named target could take it (a folder, its own mount point, not the
  system filesystem, free space at least twice the device-backup). `ready` is true only when all of that holds.
- `create`, `list`, `verify`, `restore` answer "not built yet" and change nothing.
- Files: `scripts/backup.sh`, `scripts/lib/backup_plan.py`, `scripts/test-backup-plan.py` (20 tests, fixtures
  only; 17 of 17 deliberate breaks caught), one line in `index.js`.
- Read on the three machines (on the core and econ from the source file, nothing installed there):

  | Machine | In the device-backup | Left out |
  |---|---|---|
  | core | instance data 15 MB (in use), settings 169 MB, state under 1 MB | package store 22.9 GB, release files 9.4 GB, journals 2.9 GB |
  | pol | 7 volumes, 453 MB together, settings 19 MB, state under 1 MB | release files 4.7 GB, journals 1.0 GB |
  | econ | backend 109 MB and MariaDB 98 MB (neither in use: that instance is not running), file store, settings and state under 1 MB | release files 1.4 GB, journals 1.0 GB |

  With `--target` set to the SSD's mount point on pol: usable. Sizes of the isle folders are incomplete without
  root (one to three entries per machine cannot be read), and the verb says so.
- Not seen by the listing yet, to be added before `create`: the router's virtual machine on the core (its
  definition and its disk image), the instance's runtime folder on the core (compose file and runtime config in
  the home folder), and credential and certificate files that live in a suite checkout and not in a volume.
- Found on the way, bearing on decision 1: `pol` refuses to start without a suite checkout beside it. The core
  has neither `pol` nor a checkout.

## 7. Decisions - the user's answers, 2026-11-20

1. Where the code lives. The user (verbatim): "I think isle should be responsible for storage since it has to link
   to hardware, polari just needs to be capable of being aware of it since planning goes through polari as well as
   isle." Pol's reading, left to pol: the target partition, its checks and the copy to disk are `isle` verbs;
   Polari says what its data is and holds its database still while it is copied. `pol backup plan` as built keeps
   the listing of Polari's data; its target check moves to the isle CLI.
2. How the other machines' backups reach the backup disk (left to pol): each machine writes its own locally and
   the machine that holds the backup partition fetches it over the isle. The transport is still to be chosen.
3. Operation journals: OUT (the user: "B3 Out"). The package store, release files and Docker images stay out too.
4. The CA key (left to pol): it stays in a full copy.
5. How many are kept: two per device (the user, 2026-11-20). Section 4a.
6. When one is made: only on a release or an update (the user, 2026-11-20). Section 4a.

New from the same message, changing section 1 (B4): the 233 GB SSD is first of all the isle template medium (a
completely new isle, new names and new security, set up from the SSD with no network; offline updates). "We
should be capable of transforming it into a backup as well". So mode `export` is the main mode and bk-6 moves
up. Full text in STORAGE_ROLES_PLAN.md section 7, item 4.

Where routine device-backups live - answered (the user, 2026-11-20 evening, verbatim): "The device backup can
live on the 500 GB HDD Internal. Container Images can be held by the 2 TB HDD." So the role `backup` goes on
pol's internal disk and the role `registry` on the 2 TB dock disk. What that needs on the internal disk is said
under "Built 2026-11-20" in section 6.

## Drill rehearsal on the newer electronics and mech work, 2026-12-06 (pol)

The user's ask: the restore drill "should be based on more recent mech and electronics work". The real drill on
pol-core reads the deployed instance, which does not carry that work (no deploys). So the drill was first
rehearsed on a made-up device whose instance database is a real one from that work.

- The database: a throwaway instance (no network, removed afterwards) booted from the framework branch `dev-ea-1`
  merged, in a scratch copy only, with econ's `econ/mech-app-20261126`; 27 modules, 27 of 27 online; copied out
  with SQLite's own backup once its row counts stopped changing. 13.3 MiB, 613 tables, 14 758 rows, integrity ok.
- The device: the made-up one of `test-device-backup.py` (temporary folders, a table for Docker). The code that
  makes the device-backup, unpacks it and compares it is the isle CLI's own (`device_backup.py`,
  `device_backup_drill.py`); tar and SQLite are real. No real disk, no root, no real instance.
- Result: `create` wrote and re-read four items; the drill passed; the unpacked database has the same 613 tables
  and the same count in each as the one it was made from. By group: electronics 7 206 rows (board 4 017, cmod
  2 164, scoring 545, …; 182 of 344 tables hold rows), mech 2 562 rows (mech 2 213, mathshapes 267, composition
  69, mechanical 8, voron 5; 47 of 94 tables hold rows), other 4 990.
- Two things made to go wrong, both refused with exit 1: the unpacked database damaged on the way ("NOT what the
  archive holds … the database is not whole"), and one byte of the kept archive changed ("DOES NOT MATCH its
  record. Nothing was unpacked.").
- What this does not show: the real verbs with root on a real disk, a real Docker volume, and that an engine
  starts on the unpacked data. The real drill is still owed and is the user's to run on pol-core:
  `sudo isle backup create --yes`, `sudo isle backup list`, `sudo isle backup restore <id> --drill`
  (all three are in the CLI installed there now). `create` pauses the containers of every named Docker volume
  while it copies them.
