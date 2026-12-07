# Electronics + mech + printing across the isle: deployment plan and fit check (iwd), 2026-12-07

**Status: PLAN ONLY.** Nothing in this file is deployed, installed or downloaded
without the user's go. The ask (2026-12-07): "devise a new plan to deploy across
the isle that incorporates all the work needed from mech and electronics and the
capabilities need to print and see if we are capable of fitting them all with the
resources we have".

This plan builds on `ELECTRONICS_DISTRIBUTION_PLAN.md` (ed; rulings D1 to D4),
`ELECTRONICS_APP_PLAN.md` (ea), `MECH_FREECAD_INTERCHANGE_PLAN.md` (mxc) and
`RELEASE_RUN_PLAN.md`. Where it differs from them it says so.

## 1. The verdict

**Yes, all three fit on the three devices.** Three conditions:

1. **One heavy job at a time per device.** A slice, an ESP build, a FreeCAD run and
   a KiCad export each take 1 to 3 GB for a short time. The workers cost almost
   nothing while idle (4 to 5 MB each, measured), so the question is only how many
   run at once.
2. **econ-core is the tight device.** Its free memory moved between 1.6 GB and
   4.3 GB within one morning, depending on the development work on it, and its swap
   is nearly full. Nothing new and heavy goes there.
3. **Three pieces do not exist yet**, so they cannot be installed: an image of the
   CAD worker, the printer app as a container, and the mech pages on the frontend's
   origin. They are work, not a resource problem.

## 2. The devices as measured (2026-12-07 about 08:00 local, read-only looks)

| | pol-core | isle-core | econ-core |
|---|---|---|---|
| Role | the bench: boards and the human | the core: network, CA, store, apt | the twins; econ's development |
| CPUs | 4 | 6 | 4 |
| Memory, total | 15.9 GB | 7.8 GB | 7.7 GB |
| Memory, available | 6.7 to 6.9 GB | 4.9 GB | 1.6 to 4.3 GB |
| Swap | 2 GB, full | 4 GB, 3.2 GB used | 2 GB, 1.8 GB used |
| Disk free where images live | 385 GB | 626 GB | 91 GB |
| KVM guests | no | yes (KVM and libvirt) | no (KVM without libvirt) |
| USB boards | yes | no | no |
| Images held today | 8 GB | 16 GB (10.6 GB reclaimable) | 27.6 GB (21 GB reclaimable) |

All three are on release 102.

What runs today:

- **pol-core:** the local node stack (backend 227 MB, Keycloak 575 MB, file store
  135 MB, MariaDB 112 MB, frontend, proxy), the bench instance `polari-pol`
  (249 MB, 16 electronics modules), the registry, the content host, the agent.
- **isle-core:** the core instance (470 MB), its frontend, the Electronics frontend,
  apt, two demo apps, the VLAN agent.
- **econ-core:** board-engines (4 MB idle, 512 MB cap), esp-engines (5 MB idle,
  2 GB cap), two twin doors, the agent.

## 3. The inventory

Sizes are measured unless marked "est." (an estimate, to be measured in the slice
that builds the piece).

### Electronics

| Piece | Isle app kind | Image | Memory idle / cap | Needs | State today |
|---|---|---|---|---|---|
| 13 modules + `hal` + the `electronics` app (ea-1) | modules in an instance | the backend image | in the instance | | modules live on `polari-pol`; the app is on dev and in no release |
| board-engines | mesh-app | 1.33 GB | 4 MB / 512 MB | | runs on econ-core |
| esp-engines | mesh-app | 3.98 GB | 5 MB / 2 GB | | runs on econ-core |
| scope-engines | mesh-app | none built | est. small / 256 MB | | store entry only; no image on any device |
| formal-engines | mesh-app | 594 MB | est. small / 1 GB | | image on isle-core, not running |
| pcb-engines | mesh-app | 1.23 GB | est. small / 1 GB | | image on isle-core, not running |
| bridge-engines | mesh-app | 506 MB | one JVM per hosted bridge / 1 GB | the USB boards | image on isle-core, not running; needs the device mapping (a gap noted in ed) |

Still open in the electronics plans: ea-2 (targets door), ea-3 (install across the
three devices), ea-4 (update and uninstall), ngspice in the installed image.

### Mech

| Piece | Isle app kind | Image | Memory idle / cap | Needs | State today |
|---|---|---|---|---|---|
| `mech`, `mechanical`, `shelving`, `shopprofiles` + `composition`, `mathshapes` | modules in an instance | the backend image | in the instance | | merged with dev on the branch `dev-mech-merge`; not on dev |
| the mech pages | part of the frontend image | | | | econ's pages branch is not on the frontend's origin |
| cad-engines (trimesh, FreeCAD optional) | mesh-app | none built; est. 0.5 GB without FreeCAD, 1.5 to 2 GB with | est. small / 1 GB | | store entry says "not installable: no published version"; no image on any device |
| FreeCAD | inside the CAD worker | | bursts, est. 1 to 2 GB | version 1.1.x is the pin in mxc | on econ's and isle-core's hosts only |
| Blender (`bpy`), `pybullet`, a DejaVu font | inside the CAD worker or the backend image | | | | Blender on econ's host only; the other two in no image |

Facts that place it: the nine heavy mech and shelving selftests pass on isle-core
in 24 minutes together and run past a 15 minute limit each in a 2-CPU container
on pol-core. Mech compute belongs on isle-core.

34 of the mech selftests do not pass in today's backend image because of what the
last two rows list. They give the same result on econ's branch alone.

### Printing

| Piece | Isle app kind | Image | Memory idle / cap | Needs | State today |
|---|---|---|---|---|---|
| `printing_suite`, `kirimoto`, `voron`, `printcam`, `hwmap`, `hardwareapps`, `suiteapps` | modules in an instance | the backend image | in the instance | | on dev; the slicing code is on the branch `dev-slicers` (on top of `dev-mech-merge`), tested, not on dev |
| Kiri:Moto, the web slicer | mesh-app `kirimoto` | 2.13 GB | 43 MB idle (measured) | | image on pol-core; store entry says "not installable: no published version" |
| Kiri:Moto runner, one container per slice | an image, started on demand | 2.43 GB | 0 idle / 3 GB cap; the test gear sliced in 9 s inside 2 GB | no network | image on pol-core only |
| PrusaSlicer, one container per slice | an image, started on demand | 1.23 GB | 0 idle; the test gear sliced inside 1 GB | no network | image on pol-core only, not built from the kept recipe |
| the printer app: Klipper + Moonraker + Mainsail | hardware-app `voron-printer` | none | est. 0.3 GB per printer | the printer board's USB port | the store entry is a KVM guest with no guest image; the user chose a container (2026-12-06); the container form is not built |
| the print camera | hardware-extension-app `printcam` | | est. small | a USB camera | extends the KVM guest today; needs the container form too |

Printing at the makerspace needs none of the last two rows: a sliced file on a
card is enough, and that works today on pol-core.

### The instance that holds the modules

One instance with all of it (32 modules: electronics, mech, printing and their
closure) was started in a capped container on pol-core on 2026-12-07 (2 CPUs,
2 GB cap, no network, a new empty database, the tree of framework dev `bf689390`).

| Reading | Value |
|---|---|
| all 32 modules online | yes, no error in the log |
| memory once everything is online | 400 MB in total: 245 MB program memory, 128 MB file cache |
| highest memory during the start | 419 MB |
| time until the server answers | about 8 minutes (455 s) |
| time until every module is online | about 8.5 minutes (505 s); the modules themselves take 50 s |

For comparison, the live `polari-pol` backend with its 16 modules holds 249 MB. So
the 16 added modules cost about 150 MB, far below the 1.2 GB this plan sets aside
for everything new on pol-core. Two limits of the reading: the database was empty
(a used one holds more rows in memory), and the start was on 2 of the 4 CPUs with
other work running, so the 8 minutes is a worst case, not a typical one.

## 4. Placement

```
pol-core   = the bench and the print shop: the instance `polari-pol` with the electronics,
             mech and printing modules; bridge-engines (the USB boards); the Kiri:Moto page;
             the two slicer runners; the printer containers, if the printers plug in here
isle-core  = the core and the heavy compute: the core instance; pcb-engines; formal-engines;
             cad-engines with FreeCAD
econ-core  = the twins, as today: board-engines, esp-engines; plus scope-engines
```

| Piece | Where | Why |
|---|---|---|
| the modules of all three areas | `polari-pol` on pol-core | D3 already puts the electronics set there; one object tree for the bench, so a board, a part and a print can refer to each other; pol-core has the most memory |
| bridge-engines | pol-core | D4: where the boards are plugged in |
| Kiri:Moto page and both slicer runners | pol-core | the images are here; a slice needs up to 3 GB for seconds and pol-core has it |
| printer containers and camera | the device the printers plug into (the user's call; pol-core recommended) | a container needs the printer board's USB port on its own device |
| cad-engines (with FreeCAD) | isle-core | 6 CPUs, 626 GB disk, the heavy mech selftests are proven there |
| pcb-engines, formal-engines | isle-core | the images are already there |
| board-engines, esp-engines | econ-core | as today |
| scope-engines | econ-core | 256 MB cap; the twins it serves are there |

**Differs from ed:** ed put formal-engines on econ-core. This plan puts it on
isle-core, because econ-core's free memory fell to 1.6 GB this morning and the
image is already on isle-core. D4 allows it ("econ or isle depending on resources").

### The memory sum

| Device | Available now | New, always on | Largest single job | Left in the worst case |
|---|---|---|---|---|
| pol-core | 6.7 GB | est. 1.2 GB (the larger instance, the Kiri:Moto page, one bridge, two printer containers) | 3 GB (one slice at the cap) | about 2.5 GB |
| isle-core | 4.9 GB | under 0.1 GB (three idle workers) | 2 GB (one FreeCAD run; the cap must be raised from 1 GB) | about 2.8 GB |
| econ-core | 1.6 to 4.3 GB | under 0.1 GB (scope) | 2 GB (one ESP build) | about 2.2 GB on a quiet day; **short by about 0.5 GB on a busy one** |

Disk is no limit anywhere: the new images come to about 6 GB on pol-core (already
there), est. 2 GB on isle-core and under 1 GB on econ-core.

**The one place it does not fit:** an ESP build on econ-core while the development
work there is heavy. Ruled 2026-12-07 (ruling 6): esp-engines stays on econ-core
and such a build is allowed to be slow. Moving it to isle-core (an image of it is
already there) remains the way out if that stops being acceptable.

## 5. The work before anything can be installed

Each row is a slice. A row is done only when it is tested. Nothing is rolled live
without the user's go, and a release needs no steps around it.

| Slice | What | Needs |
|---|---|---|
| **iwd-0** the code on dev | DONE 2026-12-07 for the backend: the mech merge and the slicing branch are on the framework's dev (`bf689390`, the user's word). Still open: econ's pages branch onto the frontend's origin, then merged | econ pushes the pages; the user's word for that merge |
| **iwd-1** the missing images | cad-engines with FreeCAD from the 1.1.4 AppImage (ruling 4; pybullet and the font still to decide; no Blender, ruling 5); scope-engines; PrusaSlicer from its kept recipe | each build downloads: the user's go, per build |
| **iwd-2** the printer app as a container | DEFERRED (ruling 2: the Vorons do not plug in for a while). When it is taken up: Klipper + Moonraker + Mainsail in containers, one set per printer, the board's USB port mapped in; a "no printer" mode for tests; the camera the same way; the `voron-printer` and `printcam` rows gain this form beside the KVM one (ruling 3) | which printers, which boards, where they plug in; downloads |
| **iwd-3** store entries with a published version | cad-engines, kirimoto, scope, formal, pcb and bridge are in the store but cannot be installed until a version is published (`isle store build`, `isle store publish`); the two slicer runner images need an entry of their own; the store has no `electronics` entry yet (ea-3) | iwd-1, iwd-2 |
| **iwd-4** one release | the backend and frontend images from the merged trees, the store apps, and the command-line tools, in one packet (`isle release build ... --store-app ...`) | iwd-0 to iwd-3 |
| **iwd-5** install by placement, one piece at a time | `isle store install <name>` on the device of section 4; the modules into `polari-pol`. Ruling 7: pieces are added one at a time and the device's memory is read before and after each (see "Adding one piece at a time" below) | the release; the user runs each step |
| **iwd-6** the proofs | electronics: the light test through the installed app. Mech: a shelf part meshed by the CAD worker from a Polari screen. Printing: a part sliced from a Polari screen, the file read back as data; then a print on a Voron | iwd-5 |
| **iwd-7** a normal install bound to the isle | Blender and FreeCAD as they are installed on a device, usable by Polari and the isle while they stay the normal desktop app (ruling 5; section 9) | a design the user accepts; no download |

Order by the user's priorities: the fidget spinner needs none of this (slice on
pol-core, print at the makerspace). The shelf test needs iwd-0 and the CAD worker
of iwd-1. Printing on the Vorons needs iwd-2.

### Adding one piece at a time (ruling 7)

The order, smallest and most useful first. One piece, then a reading, then the
next. A piece that leaves a device with less than 1.5 GB available is stopped and
the plan is revised before anything else is added.

1. pol-core: the printing modules into `polari-pol` (the slicer images are already
   there, so slicing from a Polari screen works after this one step).
2. pol-core: the Kiri:Moto page (43 MB idle, measured).
3. isle-core: cad-engines.
4. pol-core: the mech modules into `polari-pol`.
5. econ-core: scope-engines.
6. isle-core: pcb-engines, then formal-engines.

There is no `isle` or `pol` verb today that reports a device's memory and each
container's share. One is owed before step 1 (every step is a command): a read-only
verb that prints available memory, swap and memory per container for a device, and
writes the reading where the `ModuleResourceProfile` rows can pick it up, so the
measured cost of a piece sits beside the piece as data.

## 6. The user's rulings (2026-12-07)

1. **The mech merge into dev: yes.** Done the same morning, together with the
   slicing branch (framework dev `bf689390`). No selftest that exists on dev
   changed its result; 34 mech selftests do not pass in today's backend image,
   each the same on econ's branch alone.
2. **The two Vorons: not for a while.** They do not plug in anywhere yet, so the
   printer container (iwd-2) is deferred and no device is sized for it.
3. **The printer app as a container sits beside the KVM form**, it does not
   replace it.
4. **FreeCAD in the CAD worker: the 1.1.4 AppImage** (the pinned version; an
   820 MB download that still needs its own go when the image is built).
5. **Blender stays on econ's host.** With it, a new need in the user's words: "we
   need to find ways to bind the normal install to polari so it can bind to the
   isle and act as the normal app at the same time". Section 9 is the first design.
6. **esp-engines stays on econ-core.** An ESP build on a busy day there is slow;
   that is accepted.
7. **One instance on pol-core with everything: maybe.** The condition: "add things
   incrementally and monitor resource usage". Section 5 has the order and the
   reading that goes with each step.

Still open: **old images** (10.6 GB on isle-core and 21 GB on econ-core can be
reclaimed; not needed for the fit).

## 7. What this plan does not do

- It does not turn submersion on, set an isle name, or change any release that ran.
- It does not put the makerspace's printers into Polari as printers: they are
  slicer profiles only.
- It does not revive the silicon workers (D1).

## 8. Measurements still to add

- DONE (section 3): the memory of the 32-module instance once fully started, and
  how long the start takes on 2 CPUs. Still owed: the same reading with a used
  database, and why the 455 s before the server answers is so long.
- The size of the cad-engines image with FreeCAD, and FreeCAD's memory on a shelf
  part (iwd-1).
- The memory of one printer container set (iwd-2).
- The idle memory of scope, formal, pcb and bridge workers (iwd-5).

## 9. A normal install bound to the isle (iwd-7, first design, nothing built)

**The need.** Blender and FreeCAD are installed on a device the ordinary way and
are used there as desktop apps. Polari should be able to use the same install for
its own jobs, from any device of the isle, without a second copy in a container
and without getting in the way of the person at the desktop.

**What exists today.**
- A module's manifest can already name such a tool: `requires.engines[]` with
  `kind: system` and a `probe` (the mech app names `freecad` and `blender` so).
- The code finds the tool by a path under the home folder written into the source
  (`mech/custom/animation/executor.py`, `mech/custom/assembly_geometry.py`), by the
  `POLARI_BLENDER` knob, or on the PATH. That only works for a process on the
  same device, run as the same user.
- A worker in a container is bound to its users by an `EngineProviderBinding` row
  (engine name, URL, the isle app it came from). Nothing writes such a row for a
  tool installed on the host.

**The design, in four pieces.**
1. **The install as a row.** One row per tool per device: tool, device, path of
   the program, version, how it was found, when it was last seen. It replaces the
   paths written into the source. Small, separate, and referenced by the runs
   that used it, so a result names the exact install that made it.
2. **A host worker, as an app as data.** The same small job service the CAD worker
   container runs, started on the host as the desktop's own user instead of in a
   container. It starts the installed tool without a window for each job
   (`freecadcmd`, `blender -b`). The desktop app and a job are separate processes
   of the same install, so the person keeps working while a job runs. It is a store
   entry and is installed with `isle store install`, never wired by hand.
3. **The binding.** Installing the host worker writes the `EngineProviderBinding`
   row (`freecad` or `blender`, the worker's isle address), the same way a
   container worker is bound. Every instance in the isle then reaches the tool
   through the row; no instance needs to be on that device.
4. **Limits as knobs.** One job at a time, a memory cap and a lowest-priority
   setting on the job, so a render cannot push the desktop into swap. A job that
   would not fit is refused with the reason, not queued silently.

**The other direction (later).** "Act as the normal app" also means the desktop
app can open what Polari holds: an add-on inside FreeCAD and Blender that lists
the isle's parts and assemblies, opens one, and sends a changed file back as a new
revision. Polari stays the source of truth (D-mxc-0); the add-on is a way in and
out, not a second store.

**Open questions.**
- The host worker runs as the desktop user outside a container. What it may read
  and write must be one job folder, named in its store entry.
- Whether one host worker serves several tools or each tool gets its own entry.
- FreeCAD and Blender add-ons run Python inside the app: the add-on needs the
  isle's certificate authority and a sign-in, with TLS verified as everywhere.
