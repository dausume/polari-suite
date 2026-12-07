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
closure) was started in a capped container on pol-core on 2026-12-07. It takes
many minutes to start on 2 CPUs. Memory while starting: about 460 MB, of which
about 150 MB is file cache. See section 8 for the finished measurement.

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
work there is heavy. Two ways out, the user's call: accept that such a build is
slow, or move esp-engines to isle-core (an image of it is already there).

## 5. The work before anything can be installed

Each row is a slice. A row is done only when it is tested. Nothing is rolled live
without the user's go, and a release needs no steps around it.

| Slice | What | Needs |
|---|---|---|
| **iwd-0** the code on dev | the mech merge (`dev-mech-merge`, pushed, waits for the user's word); the slicing branch (`dev-slicers`, pushed, waits the same way); econ's pages branch onto the frontend's origin, then merged | the user's word for each merge into dev; econ pushes the pages |
| **iwd-1** the missing images | cad-engines with FreeCAD (and a decision on Blender, pybullet, the font); scope-engines; PrusaSlicer from its kept recipe | each build downloads: the user's go, per build |
| **iwd-2** the printer app as a container | Klipper + Moonraker + Mainsail in containers, one set per printer, the board's USB port mapped in; a "no printer" mode for tests; the camera the same way; the `voron-printer` and `printcam` rows gain this form beside the KVM one | which printers, which boards, where they plug in; downloads |
| **iwd-3** store entries with a published version | cad-engines, kirimoto, scope, formal, pcb and bridge are in the store but cannot be installed until a version is published (`isle store build`, `isle store publish`); the two slicer runner images need an entry of their own; the store has no `electronics` entry yet (ea-3) | iwd-1, iwd-2 |
| **iwd-4** one release | the backend and frontend images from the merged trees, the store apps, and the command-line tools, in one packet (`isle release build ... --store-app ...`) | iwd-0 to iwd-3 |
| **iwd-5** install by placement | `isle store install <name>` on the device of section 4; the modules into `polari-pol` | the release; the user runs each step |
| **iwd-6** the proofs | electronics: the light test through the installed app. Mech: a shelf part meshed by the CAD worker from a Polari screen. Printing: a part sliced from a Polari screen, the file read back as data; then a print on a Voron | iwd-5 |

Order by the user's priorities: the fidget spinner needs none of this (slice on
pol-core, print at the makerspace). The shelf test needs iwd-0 and the CAD worker
of iwd-1. Printing on the Vorons needs iwd-2.

## 6. Decisions that are the user's

1. **The mech merge into dev.** It is on `dev-mech-merge`. No selftest that exists
   on dev changes its result; 34 mech selftests do not pass in today's image, each
   the same on econ's branch alone.
2. **Where the two Vorons plug in**, and the second Voron's model and board.
3. **The printer app as a container**: beside the KVM form, or instead of it.
4. **FreeCAD in the CAD worker**: the Debian package (simple; not the 1.1.x of the
   pin) or the 1.1.4 AppImage (820 MB download; the pinned version).
5. **Blender**: into the CAD worker (a large addition), or mech animations stay on
   econ's host for now.
6. **esp-engines**: stays on econ-core, or moves to isle-core.
7. **One instance on pol-core with everything**, or one instance per app.
8. **Old images**: 10.6 GB on isle-core and 21 GB on econ-core can be reclaimed.
   Not needed for the fit.

## 7. What this plan does not do

- It does not turn submersion on, set an isle name, or change any release that ran.
- It does not put the makerspace's printers into Polari as printers: they are
  slicer profiles only.
- It does not revive the silicon workers (D1).

## 8. Measurements still to add

- The memory of the 32-module instance once fully started, and how long the start
  takes on 2 CPUs.
- The size of the cad-engines image with FreeCAD, and FreeCAD's memory on a shelf
  part (iwd-1).
- The memory of one printer container set (iwd-2).
- The idle memory of scope, formal, pcb and bridge workers (iwd-5).
