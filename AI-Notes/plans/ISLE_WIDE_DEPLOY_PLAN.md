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
| **iwd-1** the missing images | cad-engines with FreeCAD from the 1.1.4 AppImage: BUILT and tested on isle-core 2026-12-07 (section 8; it exists only on isle-core and is not installed; pybullet and the font still to decide; no Blender, ruling 5). Still to build: scope-engines; PrusaSlicer from its kept recipe | each build downloads: the user's go, per build |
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

**The reading is `pol resources` (built 2026-12-07 on the CLI branch
`pol/resources`, the user's go; not merged, not in a release yet).** The backend
already tracks resources in the `resources` module (a core module, always loaded):
each device's row carries its CPUs, memory and disk, each module and worker has a
cost row (`ModuleResourceProfile`), and there is a fit verdict. No command used
those doors. The verb adds no ledger of its own; it wraps them:

| Command | What it does |
|---|---|
| `pol resources device` | this device now: CPUs, memory, swap, the system disk and the containers' disk, memory per container. Local and read-only |
| `pol resources device --record <node>` | the same, and writes the reading onto the device's row. Swap and a container's share are shown but not recorded: the row has no field for them |
| `pol resources nodes` / `node <node>` | what is recorded for each device, and how old the reading is |
| `pol resources refresh <node>` | the backend observes the device itself |
| `pol resources profiles [<subject>]` | what each module or worker is said to cost |
| `pol resources measure <subject> [--url U]` | measures a worker (or a module's data) and writes the result onto its cost row |
| `pol resources fit <node> <module>[,<module>...]` | would these modules fit there: yes, tight or no |

One step of ruling 7 is then: `pol resources device`, add ONE piece,
`pol resources device` again, and `pol resources measure <the piece>` so the
measured cost sits on the piece's own row.

What the first live read showed (2026-12-07, read-only):
- The recorded reading for pol-core was a day old, isle-core had never been
  observed, and econ-core has no device row at all. The fit verdict can only be
  trusted after each device records a fresh reading.
- The printing and mech modules have **no cost row**. The fit verdict says so
  ("not counted") instead of guessing, so a "yes" for them means nothing yet.
  The measured 32-module figure of section 3 is the number to use until the rows
  exist. Owed: declared cost rows for the new modules (data, not code).
- pol-core's system disk has 12 GB free of 116 GB; the containers live on the
  other disk (384 GB free). The reading shows both, and records the containers'
  disk, because that is where a new piece lands.

## 6. The user's rulings (2026-12-07)

1. **The mech merge into dev: yes.** Done the same morning, together with the
   slicing branch (framework dev `bf689390`). No selftest that exists on dev
   changed its result; 34 mech selftests do not pass in today's backend image,
   each the same on econ's branch alone.
2. **The two Vorons: not for a while.** They do not plug in anywhere yet, so the
   printer container (iwd-2) is deferred and no device is sized for it.
3. **The printer app as a container sits beside the KVM form**, it does not
   replace it.
4. **FreeCAD in the CAD worker: the 1.1.4 AppImage** (the pinned version). The
   download got its own go the same day: `FreeCAD_1.1.4-Linux-x86_64-py311.AppImage`
   from FreeCAD's release page, 820,812,280 bytes, sha256 `f6dc6ba6...3434`
   (checked after the download and again inside the build).
5. **Blender stays on econ's host.** With it, a new need in the user's words: "we
   need to find ways to bind the normal install to polari so it can bind to the
   isle and act as the normal app at the same time". Section 9 is the first design.
6. **esp-engines stays on econ-core.** An ESP build on a busy day there is slow;
   that is accepted.
7. **One instance on pol-core with everything: maybe.** The condition: "add things
   incrementally and monitor resource usage". Section 5 has the order and the
   reading that goes with each step.

8. **One source, in Polari's own objects.** The user's words: "what we want is a
   polari with object data models that can generate those blender and freecad
   assets from a single source ... defined in our more streamlined and polari
   native format while still being translatable to the other open source apps we
   leverage". And on stored FreeCAD and Blender files: "that would cost money over
   time so no". So: a part or an assembly is defined once, as Polari rows. FreeCAD,
   Blender, STEP, STL and G-code files are made from the rows when they are needed,
   by the CAD worker and the slicers, and are not kept in a repository.

   What does not follow the rule today: the mech merge of this morning brought
   118 FreeCAD and STEP files (42.6 MB) into the backend repository, under
   `modules/mech/custom/reference/`. They are outputs of econ's scripts, kept as
   reference for the tests (10 selftests read that folder). Owed, not started and
   not decided: replace each stored file by a small fingerprint row (volume, box,
   face count, checksum) and make the file again inside the test.

   The user on these files, the same day: "Eventually I would like to be able to,
   after testing we properly generate equivalents, replace them all. For now we
   just want them to exist locally but not on github". So the end state is every
   stored file replaced by a generated one, each proven equal by a test first; until
   then the files stay on local disks and leave the hosted repository. How they
   leave: the user, 2026-12-07, "just start untracking" — the files stop being
   tracked from one commit on, the history is not rewritten, and every working
   copy keeps (or restores) its local files.

   Prepared (2026-12-07, branch `mech/untrack-reference-files` off backend dev,
   not merged): the 118 files leave the index, `.gitignore` keeps them out, and
   `modules/mech/custom/reference/restore-reference-files.sh` writes them back
   from history (checked: 118 files, the same blobs). A working copy LOSES the
   files when it moves across that commit (pull, merge, checkout) and gets them
   back by running the script once; that holds for econ's copy and this one.
   Check before the change: all 115 mech selftests in a plain image, with the
   files and without, gave the same exit code and last line per test (77 pass
   both ways; 38 do not pass there either way, for want of bpy, trimesh, FreeCAD
   or time, and so prove nothing). The hosted repository keeps the files in its
   history: the size already stored does not shrink, it only stops growing.

   First test run of the rule (2026-12-07, on pol-core, nothing deployed): a sphere
   and an involute gear defined as shape rows were meshed by Polari, written as STL,
   sliced by both slicers with the seeded rows (PrusaSlicer for the MK3S, Kiri:Moto
   for the Voron) and read back as data; four files, all usable. Not gone through:
   Polari's own export door, which needs the CAD worker. Missing for a planetary
   gear set made from rows: a ring (internal) gear, herringbone teeth, and a
   clearance knob.

   Those three were built the same day (the user: "go ahead and build those on a
   feature branch"), on the backend branch `mathshapes/planetary-gears`, as knobs of
   the existing gear shape row: `kind` internal, `helix_angle_deg` with
   `herringbone`, `fit_clearance`, `rotation_deg`, and `root_fillet_coeff` (the
   tooth root a rounded cutting rack leaves). `gears.custom.planetary_geometry`
   places a sun, the planets and the ring and states their shape rows; its
   `planetary_fit` measures the gap between the drawn teeth of every meshing pair.
   Measured: with no clearance the teeth touch within 2 micrometres and never
   overlap; with 0.2 mm clearance every pair shows 0.4 mm, as placed, at the
   bottom face of a herringbone set, and rolled on. A set of sun 18 / planets 18 /
   ring 54 (module 1.25, 79 mm across, 10 mm thick, herringbone) made from rows
   gave five closed bodies and sliced with both slicers (PrusaSlicer for the MK3S:
   50 layers, 6.7 m of filament, 138 minutes by the file; Kiri:Moto for the Voron:
   50 layers, 9.6 m, 96 minutes). No model file is in a repository.

   Two findings about gear rows that existed before: a gear with 42 teeth or more
   was drawn with its flank dipping below the root circle (corrected; gears with
   fewer teeth are unchanged to the last digit), and the plain drawn root leaves a
   corner that a mating tooth tip touches (0.05 to 0.08 mm at module 1.5). Existing
   rows keep the plain root; a row that sets `root_fillet_coeff` gets the generated
   one. Not printed yet: no part of this has been on a printer.

   The core fit (the user, 2026-12-07: "treat the center as something we need to
   fit a bit into, but in this case since it is a fidget spinner what we are
   fitting are actually ring sizes", with spinners for kids', women's and men's
   finger sizes). The centre of a gear set is where something goes in, and that
   thing decides the hole and so the smallest centre gear. Built on the same
   branch: `gears.custom.core_fit` resolves one spec (`finger-ring` by US ring
   size, ISO circumference or a measured diameter; `round-shaft`; `hex-bit` by
   width across flats; plus `ease_mm`, the room added to a printed hole, default
   none) to the bore of the centre gear, and `planetary_for_core_fit` picks the
   fewest centre-gear teeth that can be assembled, cohere, and keep a stated wall
   around the hole. The gear shape row gained a straight-sided bore
   (`bore_sides` + `bore_across_flats`, 6 = a hex bit) beside the round one. The
   US ring size is the jewellers' straight-line rule (inner diameter 11.63 mm +
   0.8128 mm per size). Which sizes count as kids', women's and men's is a
   retailers' statistic, not a standard, so it is not in the code: the caller
   names the size.

   First run: eleven sets from rows, US 1 / 2.5 / 4 (kids), 5 to 8 (women), 9 to
   12 (men) — these size picks are the agent's, to be confirmed. Tooth size
   module 1, planets 18 teeth x 3, 8 mm thick, herringbone 25 degrees, 0.2 mm
   clearance, 0.2 mm ease, 2 mm wall. The rule gave centre gears of 21 to 30
   teeth and sets 66 to 75 mm across; every set is five closed bodies and every
   meshing pair measures 0.400 to 0.401 mm. Open: where named core fits live as
   rows (their own table in gears, or mech's catalog); no chamfer on the finger
   hole yet; clearance, ease and wall are first values to tune after a print.

   Planet count and ring thickness (the user, 2026-12-07: "different numbers of
   gears and thickenesses of the outer gear"): both were already knobs
   (`n_planets`, `rim_thickness`). Twelve sets for US 7 from rows: 3, 4, 5 and 6
   planets x a ring 2, 4 and 7 mm thick. The rule picked a 27-tooth centre gear
   (ring 63) for 3, 5 and 6 planets and 26 (ring 62) for 4; 69 to 80 mm across;
   every set closed, every pair 0.400 to 0.401 mm. Not sliced yet.

   A texture on the outside of the ring (the user, same message: a surface "we
   could take and render onto the surface of the gear and then turn into a part
   of the print"): built as a RELIEF cut into the rim,
   `mathshapes.custom.gear_relief`, knobs on the ring's row (`rim_relief` knurl |
   flutes | heights, `rim_relief_depth`, `rim_relief_count`,
   `rim_relief_lean_deg`, `rim_relief_heights`, `rim_relief_step`); a set states
   it once as `ring_relief`. The rim stays the outermost surface, the cut must
   leave wall beyond the tooth roots (refused otherwise), and the volume the
   object states is the volume of the mesh. `heights` is the door for a height
   map made from a picture: rows of heights 0..1, one repeat around, wrapping
   without a seam. Proven with a grid made by a formula (scales); NO texture
   file has been downloaded. Selftest `mathshapes.gear_relief_selftest` 26/26.
   Licence position for a downloaded texture: CC0 (ambientCG, Poly Haven — both
   state CC0 on their own licence pages) needs nothing; CC BY-SA 4.0 may be
   adapted into this GPLv3 project with credit; CC BY-SA 3.0 (several
   OpenGameArt packs) is NOT covered by that one-way compatibility. A stored
   picture is an asset under ruling 8: it stays out of the repos; what the row
   keeps is the small grid of heights and the credit. Open: which look the
   user wants and their go for the download; whether a relief with steep
   overhangs (the scale edges) prints cleanly — not sliced, not printed.

   The user's pick (2026-12-07): "I would like a few, bark seems like a good
   one, I'd like to do 6 different varieties that are a mix of different sizes,
   textures, and gear. The sizes should start at the smallest and go up to the
   highest and be evenly spaced", then "maybe start at 4 for kids and go up to
   the hoghest". First mix, generated from rows (not sliced): US 4, 6, 8, 10,
   12, 14 (whole sizes; 14 as the top is the agent's reading, to be confirmed)
   with 3 / 4 / 5 / 3 / 6 / 4 planets, rings 3 to 6 mm thick, and bark, knurl,
   bark, scales, bark, flutes. The three barks are formula stand-ins until a
   real height map is approved for download. Built for that step:
   `mathshapes.custom.height_grid` (grey levels -> the grid; crop, turn, clip,
   invert, blend for the wrap; selftest 16/16); the picture is decoded by a
   scratch script and never stored in a repo. Candidates named to the user:
   Poly Haven (CC0) displacement maps `pine_bark`, `bark_willow`,
   `palm_tree_bark`, 1k PNG, 1.7 / 1.7 / 4.6 MB.

   Sliced (2026-12-07, pol-core, one capped container at a time, 52 slices, no
   refusal): the eleven ring-size sets, the twelve variants and the three
   textured sets, each for the MK3S (PrusaSlicer) and the Voron (Kiri:Moto).
   All 40 layers. Ring-size sets: 3.9 to 4.6 m of filament and 104 to 114 min
   on the MK3S, 5.0 to 5.8 m and 56 to 65 min on the Voron profile. Variants:
   4.0 m / 107 min (3 planets, 2 mm ring) up to 6.9 m / 170 min (6 planets,
   7 mm ring) on the MK3S. A relief costs almost nothing (knurl 4.50 m against
   4.64 m plain). Seen, not explained: Kiri:Moto states 93 to 115 min for the
   2 mm rings but 66 to 88 min for the 4 mm ones. The two slicers state
   different filament for the same part (about 30 % apart): the profiles
   differ, so the figures are not comparable across printers. None printed.

   Later the same day the user ruled "we should just make them all the largest
   size instead of varying them by ring size" and gave the go for the bark
   downloads ("yes do the downloads as needed"). The six are now all US 14
   (23.21 mm hole; "largest" read as the largest of the mix): 3 / 4 / 5 / 3 /
   6 / 4 planets, rings 3 / 4 / 4 / 6 / 4 / 5 mm, pine bark, knurl, willow
   bark, scales, palm bark, flutes. The three barks are strips of Poly Haven
   CC0 displacement maps (Pine Bark by Dimitrios Savva; Bark Willow by Dario
   Barresi and Dimitrios Savva; Palm Tree Bark by Dimitrios Savva and Rico
   Cilliers), size and md5 checked against the site's listing, turned into
   grids of 204 x 33, 138 x 33 and 84 x 33 heights (4, 6 and 10 repeats
   around, 1.0 / 1.2 / 1.0 mm deep, a blend closing each wrap). The pictures
   stay in scratch; a set's notes carry the credit, the file's sha256 and the
   knobs used. All six closed, 0.400..0.401 mm between flanks. Sliced with the
   formula barks: 4.7 to 6.4 m and 118 to 166 min on the MK3S, 5.9 to 8.6 m
   and 69 to 93 min on the Voron profile.
   Sliced again with the real barks (1, 3, 5): pine 4.67 m / 120 min, willow
   5.69 m / 150 min, palm 6.32 m / 171 min on the MK3S; 5.96 m / 80 min,
   7.50 m / 83 min, 8.53 m / 93 min on the Voron profile. All 40 layers, no
   refusal. The six together on the MK3S: about 33 m (about 100 g) and a
   little over 14 h. The owner asked for the files gathered for a USB stick:
   a folder on the Desktop of pol-core, outside every repo (six G-code per
   printer, six STL, a README with the settings and credits). NOT PRINTED:
   whether the bark's overhangs and the 0.4 mm gaps print cleanly is open.

   Print cost (the user, 2026-12-07; build AFTER the spinners): track what a
   print costs per machine in its own units (kWh, device print hours,
   supervisory hours, with how many machines one person can watch as a knob)
   and in money (electricity by source incl. own solar, filament by supplier
   or self-made). Rulings: machine repayment is its own account; replacement
   parts are learned per machine from part-specific wear/breakage events
   analysed against the forces and conditions the part sees, and a new
   machine's estimate comes from older machines per part. Exists already:
   supplychain `PriceCitation` (a PLA price is seeded), `mech-bom-cost`
   (materials only, print hours beside it), rate rows per
   `ManufacturingCapability`, `PrintJob` / `PrintOutcome`. Missing: an
   electricity price, power draw per machine, wear events, a per-print result.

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
- DONE 2026-12-07 on isle-core (built and tested there, NOT installed): the
  cad-engines image with FreeCAD 1.1.4, `polari/cad-engines:freecad-1.1.4`, recipe
  `polari-rf-node/cad-engines/Dockerfile.appimage`.

  | What | Measured |
  |---|---|
  | Image size | 3.6 GB (the AppImage unpacks to 3.1 GB; the cost row says 688 MB) |
  | Memory of the worker, idle (2 worker processes, FreeCAD loaded in each) | about 345 MB (the cost row says 300 MB) |
  | Memory after the test jobs | about 370 MB |
  | Time until the worker answers | 1 to 3 s; FreeCAD itself takes 8 to 9 s to load |
  | Test, in a throwaway container with no network and a 2 GB cap | STEP in, STL out and in, STEP out, FCStd out and in, IGES out and in: all passed |

  The test part was an extrusion-shaped bar made in the test (20 x 20 x 300 mm with
  four slots and a bore, 55 faces). It is small. Still owed: the memory on a real
  shelf assembly, and the cost row corrected to the measured numbers.

  Two faults in the worker's FreeCAD path were found by this test and fixed in
  `cad_service.py` (the path had never run, FreeCAD being off by default): a STEP
  or IGES import failed on every file (a compound has no centre of mass), and the
  FCStd and IGES exports wrote a BREP file under the other name.

  The image is large because the AppImage carries the whole desktop app (Qt, the
  solvers, the workbenches). Trimming it is possible and not done.
- The memory of one printer container set (iwd-2).
- The idle memory of scope, formal, pcb and bridge workers (iwd-5).

## 9. A normal install bound to the isle (iwd-7, design accepted 2026-12-07; 7a, 7b and 7e (FreeCAD) built on feature branches, 7c built and tried on isle-core but not committed; nothing merged, nothing live)

The user accepted the host-worker design below as what they meant by binding the
normal install. The slices are at the end of this section.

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
the isle's parts and assemblies, opens one, and sends changes back as changed
values of the Polari rows (ruling 8), not as a stored file. Polari stays the source
of truth (D-mxc-0); the add-on is a way in and out, not a second store.

**Open questions.**
- The host worker runs as the desktop user outside a container. What it may read
  and write must be one job folder, named in its store entry.
- Whether one host worker serves several tools or each tool gets its own entry.
- FreeCAD and Blender add-ons run Python inside the app: the add-on needs the
  isle's certificate authority and a sign-in, with TLS verified as everywhere.

### The slices

Each slice is small, ends in something that can be shown, and is a row or a store
entry before it is code. 7a, 7b, 7e (FreeCAD) and 7c are built (see the
as-built notes below); the others are not started.

| Slice | What it adds | Done when |
|---|---|---|
| **iwd-7a** the install as a row | A row class for an installed tool on a device (tool, device, program path, version, how it was found, last seen), with the engine's generated table and API. A `pol` verb that probes this device for the tools a manifest names (`kind: system` with a `probe`) and writes the rows | `pol` lists FreeCAD and Blender on econ-core with their real versions, and the list is rows, not a file |
| **iwd-7b** the code reads the row | The two places that carry a path under a home folder in the source (`mech/custom/animation/executor.py`, `mech/custom/assembly_geometry.py`) ask for the tool through one small lookup: the row first, then the knob, then the PATH. The paths leave the source | the mech selftests that use Blender or FreeCAD pass on econ-core with no path in the source, and say "not installed here" plainly on a device without the tool |
| **iwd-7c** the host worker | The job service of the CAD worker, made able to run on the host as the desktop's user: one job folder, one job at a time, the tool started with no window. Knobs: memory cap, priority, time limit. A job that would not fit is refused with the reason | a mesh job and a still render run on econ-core while the desktop app is open, and the desktop stays usable (a `pol resources device` reading before, during and after) |
| **iwd-7d** the store entry and the binding | The host worker as an app as data: a store entry of a kind that installs a user service instead of a container, installed with `isle store install`. The install writes the `EngineProviderBinding` rows for the tools it found. This needs a new install kind on the isle side, so it is specified here and built with the isle's owner | from pol-core, a Polari screen runs a FreeCAD job on econ-core through the binding, with no address typed anywhere |
| **iwd-7e** results name their install | A run keeps a reference to the install row that made it (tool and version) | a result opened a week later says which FreeCAD on which device produced it |
| **iwd-7f** the way back in (later) | The add-on inside FreeCAD and Blender: list the isle's parts and open one, made from the Polari rows at that moment. Ruling 8 decides the way back: a change comes back as changed values of the Polari object (a length, a hole size, a position), never as a stored file that becomes a second source. What the desktop app can express and the rows cannot is reported, not kept silently | a length changed in the desktop app shows up in Polari as a new revision of the row with the editor's name, and the file made again from the row matches |

Order: 7a and 7b first (they remove the paths written into the source and help
even on one device), then 7c, then 7d. 7e can follow any time after 7a. 7f waits
for a decision on sign-in from inside a desktop app.

The CAD worker container (iwd-1) and the host worker answer the same job calls,
so a screen does not care which one a device offers: the binding row decides.

### iwd-7a as built (2026-12-07, feature branches, not merged, not on any device)

Framework branch `resources/installed-tools`, CLI branch `pol/resources-tools`
(the CLI branch sits on `pol/resources`, so it needs that one merged first).

- **The row.** `NodeInstalledTool` in the core `resources` module: tool, node,
  program path, version, how it was found (`path`, `knob` or `stated`), state
  (`found` or `missing`), last seen, last checked. Named `<tool>@<node>`. A tool
  that was found and is gone keeps where and when it was last seen. No row is
  seeded: a row is a reading.
- **Where the look happens.** A backend in a container cannot see the programs of
  the device, so the look is in `pol`, on the device. The backend only says which
  programs the manifests name and keeps the reading.
- **No route written by hand.** Three analyses as `AnalysisDefinition` rows
  (`resources-tools-wanted`, `-record`, `-list`), each with a one-call
  `SolutionDefinition` (`resources-run-tools-...`), run through the generic
  `/executeSolutionStepped` door.
- **The verbs.** `pol resources tools` (look, print, write nothing),
  `pol resources tools --record <node>` (look and write the rows),
  `pol resources tools --recorded [<node>]` (the rows as they stand). Flags:
  `--module <module>`, `--path <tool>=<program>`, `--no-version`. Order of the
  look: a stated path, then the knob `POLARI_<TOOL>`, then the PATH.
- **Refusals.** An unknown `PolariNodeMachine` is refused; a reading with one bad
  entry writes nothing; one tool named with two different programs in the
  manifests is reported and not looked for.
- **No second ledger.** `MechAppEngine` is unchanged (what one app needs); this
  row is the fact about the device that 7b will make it read.

Tested: framework `resources.tools_selftest` 46/46 (stub manager, the three
solutions through the real solution engine); CLI `resources-selftest.sh` 124/124
(fake curl, fake programs); the real manifest list joined to the CLI reader and
the record analysis on pol-core with no server (27 tools named, 3 found on the
PATH there: docker, make, sta).

NOT tested: a backend started with the new class (the generated table and API,
the seed at start), and so the verb against a live backend. That needs the
branches merged and an instance started from them, both on the user's word.

**The purpose, in the user's words (2026-12-08):** "part of the purpose of binding
them is so we can use the engines across the whole isle while also enabling the
person or agent local to that device to be able to use it normally". So the row
of 7a is only the first half: it says which device has which program. The second
half is 7c and 7d: a device that has the program offers it to the whole isle (a
Polari on pol-core, which has neither, sends its FreeCAD job to isle-core or
econ-core and its Blender job to either), and the person or agent at that device
keeps opening the same program the ordinary way. The isle's jobs run with no
window, one at a time, under a memory cap and at low priority, in their own job
folder, and never touch the files or settings the local user has open.

**Where the two programs are (read on each device 2026-12-08, the user's
correction: Blender is on econ-core, FreeCAD is also on isle-core).**

| Device | Blender | FreeCAD |
|---|---|---|
| econ-core | two: 3.6.23 unpacked under `~/opt` (the one the mech code names) and an older 3.0.1 at `/usr/bin/blender`, which is the one the PATH gives | 1.1.4, the AppImage unpacked under `~/opt/freecad` (the one the mech code names); not on the PATH |
| isle-core | 4.0.2 at `/usr/bin/blender` (the Ubuntu package) | 1.1.4 as a snap: `/snap/bin/freecad` and `/snap/bin/freecad.cmd`; plus the AppImage file kept for the CAD worker build |
| pol-core | none | none |

What this means for the slices:

- The two paths written in the mech source exist on econ-core only. The programs
  themselves are on two devices, in three different versions of Blender.
- The manifest names FreeCAD's program `freecadcmd`. The snap calls it
  `freecad.cmd`, so the PATH look does not find it on isle-core. Today that is
  covered by `--path freecad=/snap/bin/freecad.cmd` or the knob `POLARI_FREECAD`.
  A manifest entry that may name more than one program name is the proper fix
  (7b).
- On econ-core the PATH gives the older Blender, not the one the mech code was
  written for. Which Blender a device offers must be a stated choice there
  (`--path` or `POLARI_BLENDER`), never whatever the PATH gives.
- An older Blender prints two warning lines before its version. The reader now
  takes the first line that carries a number like 3.0, not the first line.
- Results made with Blender 3.0, 3.6 and 4.0 will not always match, which makes
  7e (a result names its install) worth doing early.

`resources.profiles_selftest` is 30/31 on
dev before this work (its source scan reads only the top folder of a module and
so does not see row classes kept under `objects/`).

### iwd-7b as built (2026-12-08, feature branches, not merged, not on any device)

Framework branch `mech/tools-from-rows` (off `resources/installed-tools`), CLI
branch `pol/resources-tools`.

**One lookup.** `resources/custom/tool_lookup.py` answers "where is this program
on the device this process runs on". Code that starts a program asks it and
carries no path of its own. First hit wins:

1. a path the caller states (a stated path that is no program gives nothing; it
   is never replaced by another install);
2. the `NodeInstalledTool` row of this device (needs a manager, and counts only
   when the program is there in this process's own view, so a backend in a
   container does not take a host path it cannot start);
3. the knob `POLARI_<TOOL>`;
4. the PATH, under each program name the manifests give.

**Several program names.** A manifest's system engine may add `probe_also` to
its `probe`. The mechanical app's FreeCAD entry now reads `freecadcmd`, then
`freecad.cmd` (the snap's name on isle-core). The wanted list carries the names
as `probes`, and `pol resources tools` tries each on the PATH in order.

**The mech code.** No program path under a home folder is left in the source (a
selftest check keeps it so):

| File | Before | Now |
|---|---|---|
| `mech/custom/animation/executor.py`, `tree.py` | a Blender path under a home folder | `blender_path(explicit, manager)`; the executor and `run(...)` pass their manager |
| `mech/custom/assembly_geometry.py` | the path of FreeCAD's Python under a home folder | `freecad_python(manager)`: the knob `POLARI_FREECAD_PYTHON`, else the `python` beside the device's freecad program; found once per process |
| `mech/custom/assembly_motion.py`, `assembly_proof.py` | no manager passed | the three entry points pass their manager |
| `mech/custom/freecad_motion.py` | a `freecadcmd` path under a home folder | found when the command is written; the bare name where FreeCAD is not installed |
| `mech/custom/freecad/assembly_worker.py` | FreeCAD's lib folder under a home folder | read from the interpreter it runs under |
| `mech/custom/freecad/rotation_roundtrip_probe.py` | a home default for its knob | its knob, then `POLARI_FREECAD`, then the PATH |
| `mechanical/mechanical_api.py` | the PATH only | the same lookup, so the app's engine rows and the code agree |

**FreeCAD's Python.** The worker runs under FreeCAD's own interpreter. It sits
beside the real `freecadcmd` in an unpacked AppImage (econ-core) and in the CAD
worker image. A snap has none beside its command (isle-core), and neither has a
start script placed in front of the real program; both are said plainly, with
the knob that fixes it. The snap is the host worker's case (7c), not this
lookup's.

**Checked.**

- `resources.tool_lookup_selftest` 23/23, `mech.mech_tools_selftest` 25/25 (made-up
  programs in a temporary folder), `resources.tools_selftest` 46/46,
  `selftest_manifests` 34/34, CLI `resources-selftest` 128/128.
- On pol-core, which has neither program: `mech_animation` 76/76,
  `mech_assembly_steps` 47/47, `mech_motion` 41/41, both mechanical selftests;
  `mech_step_proof` skips with the new sentence.
- The real FreeCAD 1.1.4, in a throwaway CAD worker container on isle-core (no
  network, 2 GB, 2 CPUs, the working code sent on the pipe, nothing written to
  the device): without the knob the code says FreeCAD is not installed; with
  `POLARI_FREECAD` it finds the Python beside the program, starts the worker, and
  the worker finds FreeCAD's modules from its own interpreter. Then the whole
  `mech_step_proof_selftest` under FreeCAD's own Python: 29/29 in 128 s (the cube
  cubby step by step, the replay, the fastening jig; the three side-panel steps
  graded invalid are the finding that selftest keeps on purpose).

**Not checked.** No booted backend has run this, so the row step of the lookup is
proven with a stub manager only. No real Blender has been started through it (a
render needs econ-core, or isle-core's host Blender through 7c). econ-core has
not run its own selftests on this branch.

**What a device needs after a merge.** Code that runs without a manager (the
selftests) cannot read rows. On econ-core the PATH gives Blender 3.0.1, which the
render job refuses as older than 3.6, and nothing FreeCAD is on the PATH. So
econ-core needs `POLARI_BLENDER` and `POLARI_FREECAD` set (the real `freecadcmd`
of the unpacked AppImage, not the start script in front of it), and rows recorded
with `pol resources tools --record <node> --path blender=<program> --path
freecad=<program>` for the backend. econ has been told (information only).

**Found on the way.**

- The CAD worker image's plain `python3` has no numpy, and part of the mech code
  needs it. FreeCAD's own Python has it. The job service in the image must run
  mech code under FreeCAD's Python, or the image gains numpy (iwd-1).
- A render result already names the Blender version that made it, and a render
  job already refuses a Blender older than 3.6. FreeCAD results do not name
  their FreeCAD. That is what is left of 7e.
- Regenerating the mechanical manifest would drop its hand-set system engines,
  and `probe_also` with them (they are not in the engine map). Two selftests
  catch it if it happens; the regeneration itself is still owed.
- Left for econ: a session scratch path of another machine in three files under
  `modules/mech`, and the review scripts with collab paths.

### iwd-7e as built for FreeCAD (2026-12-08, feature branch, not merged, not on any device)

Framework branch `mech/results-name-install` (off `mech/tools-from-rows`).

**An answer names the FreeCAD of its run.** The answers of
`mech-assembly-geometry` and `mech-assembly-step-proof` carry `engine`: the
version the running worker itself reports (asked once per process, not read
from a row), the interpreter and program used, how they were found (row, knob
or PATH), and the name of the device's `NodeInstalledTool` row when the row
found them.

**A stored step keeps the FreeCAD that computed it.** A run reuses steps proven
earlier, and those may come from another FreeCAD. So each stored step record
(`MechAssemblyRun`) keeps `freecad` and `freecad_row` in the
`engine_versions_json` it already had. No row class changed. Nothing that is
hashed changed, so earlier records are still found and reused; they carry no
`freecad` key, which reads as "not recorded".

**Blender.** Nothing to add: a render result already carries the Blender
version, and a render job refuses a Blender older than 3.6.

**Checked.** `mech.mech_tools_selftest` 31/31 and `mech_assembly_steps` 47/47 on
pol-core (no FreeCAD). Through the real FreeCAD 1.1.4 in a throwaway CAD worker
container on isle-core (no network, 2 GB, 2 CPUs, nothing written to the
device): `mech_step_proof_selftest` 34/34 in 143 s; all 52 stored records name
1.1.4; the re-run still reuses 56 of 56 steps.

**Not checked.** The row case (`found_by` = row) with a real backend; only a
stub manager and the knob case have run.

**Ruled (the user, 2026-12-08), on reuse across versions:** "we can schedule
recompute jobs that are done lazily, we should be careful that if they fail we
do not overwrite". As built for FreeCAD: the next note. The Blender half (a
finished render is reused whatever Blender made it) is econ's code and is
unchanged.

### iwd-7e, lazy recompute as built for FreeCAD (2026-12-08, not committed, not merged, not deployed)

**What it does.** A stored step proof made by another FreeCAD than the one of
the device (or naming none) is still reused, at once, as before. The answer
says how many steps came from another FreeCAD and puts ONE recompute for that
proof session on the backend's batch-job queue (`simulationLocks`; no second
ledger), at a lower priority than a run somebody asks for. Nothing is
recomputed inside the request that noticed it; the batch-job runner (next
note) starts it when the device has room.

**What a recompute may write** (the reading of "if they fail we do not
overwrite"; the second and third lines are a reading, the user's to correct):

- It never changes or deletes a stored record. Its result is a new
  `MechAssemblyRun` row beside the old one, named
  `asm-proof:<hash>@freecad-<version>`, whose `engine_versions_json.recompute_of`
  names the old row. A row of that name already stored is never rewritten.
- A step whose recompute raises writes no record. The old one stays served.
- A recompute that finishes with a worse grade (invalid < provisional < valid)
  is written beside but held (`engine_versions_json.held` says why) and is
  never served. The old record stays served and the answer names the row that
  disagrees. There is no door yet to accept a held row.

**Served for a set of inputs.** The record made by the FreeCAD of now when one
is stored, else the latest by another. Back on the older FreeCAD, its own
record is served again.

**Knobs** (environment; not part of the input hash):

| knob | default | meaning |
|---|---|---|
| `POLARI_MECH_STALE_PROOFS` | `schedule` | `keep` = reuse and schedule nothing |
| `POLARI_MECH_RECOMPUTE_TRIES` | `3` | failed queue entries for one session under one FreeCAD version after which no further one is queued; a newer FreeCAD is a new reason |

**Where.** Framework branch `mech/lazy-recompute` (off
`mech/results-name-install`): `modules/mech/custom/proof_recompute.py` (new),
`assembly_proof.py` (`find_record`, `step_record`, `prove_assembly`),
`simulationLocks/sim_queue.py` (`enqueue_entry`: queue without starting),
`simulationLocks/runner.py` (the pump dispatches kind `mech-proof-recompute`).
CLI branch `pol/batch-jobs` (off dev): `pol batch-jobs list | run-next |
cancel <job> | promote <job>` over the queue's existing doors.

**Found on the way, fixed on this branch.** A stored record only named its
FreeCAD when the worker's version had been asked for before the proof ran. The
selftest did that; the path through the analysis call asked afterwards, so its
first records in a fresh process would have named none. `prove_assembly` now
asks at the start.

**Checked.**

- Stand-ins for FreeCAD, real records, queue and pump, on pol-core: 30/30
  (`mech_proof_recompute_selftest`): one step failing, one worse, one agreeing;
  three failed tries then none; a waiting recompute does not jump a run.
- Real FreeCAD 1.1.4 in the CAD worker image on isle-core (capped throwaway
  container): `mech_step_proof_selftest` 40/40. Its section 7b marks the 52
  stored records as made by another FreeCAD: the proof reuses 56 of 56 and
  computes 0, queues one entry, the pump writes 52 rows beside in 41.4 s (0
  held, 0 failed), every older row is unchanged byte for byte, each recompute
  agrees with its old row (grade, level, every check verdict), and the next
  proof queues nothing.
- The queue's own selftest still 40/40; `pol batch-jobs` selftest 37/37 (fake
  curl).

**Not checked.** A booted backend with a real manager (rows persisted, the
generated-object locks during a pump); the pump door over HTTP with this kind;
`pol batch-jobs` against a live backend.

**Owed.** A door to accept a held row. The same rule for Blender renders
(econ).

### The batch-job queue and its runner (2026-12-08, not committed, not merged, not deployed)

**Ruled (the user, 2026-12-08):** "name it something like batch-job queue or
something more obvious, and no do not wait until someone runs it, more like
based in when there are available resources if we can do resource based
batching".

**The name.** A batch job is work scheduled to run later instead of inside the
request that noticed it. The queue is the one the backend has kept since
xsim-2 (`SimulationQueueEntry` rows, one run at a time behind the lease). What
people see is now "batch-job queue": the verb `pol batch-jobs`, its help, the
answers of a proof, this plan. The stored class, its table and the doors
(`/api/simulation-queue`) keep their first name (ruled 2026-12-08: leave it).

**The runner** (`simulationLocks/batch_runner.py`, started with the backend,
one daemon thread). One look every `POLARI_BATCH_TICK_S` seconds:

1. Nothing waits, a run holds the lease, or the backend is quiesced for a
   move: nothing is started.
2. The first waiting entry is of a kind that starts through its own door
   (`msim-run`, `solution`), or of a kind `POLARI_BATCH_KINDS` leaves out: it
   is left alone, and nothing behind it starts before it. Every other kind,
   a simulation somebody queued included, starts by itself (ruled 2026-12-08:
   yes).
3. What the job needs: the `min_ram_mb` of its engine's resource profile row
   (`ModuleResourceProfile`, resources module; declared until measured). For
   kind `mech-proof-recompute` that is subject `prf-cad-engines`. No row: the
   knob figure, named "assumed" in the report.
4. What the device has now: the reading the resources module already takes
   (`resources.custom.node_resources.local_node_specs`: memory available, CPU
   in use). No new ledger, no new reading.
5. It fits when memory available minus the need leaves
   `POLARI_BATCH_KEEP_FREE_MIB` and the CPU in use is at or under
   `POLARI_BATCH_MAX_CPU_PCT`. A reading that is not known does not fit.
6. A job that fits is run through the same pump the door uses; then the device
   is read again for the next one. One at a time, at most
   `POLARI_BATCH_PER_TICK` per look.

A job that does not fit stays queued. The last look (what ran, or why the
first job has not started, with the figures) rides on the existing door
`GET /api/simulation-queue` as `batchRunner`, and `pol batch-jobs list` prints
it. No new door.

| knob | default | meaning |
|---|---|---|
| `POLARI_BATCH_JOBS` | `resources` | `off` = jobs wait for `pol batch-jobs run-next` |
| `POLARI_BATCH_KINDS` | `*` | every kind the pump can start; or a comma list of kinds |
| `POLARI_BATCH_TICK_S` | `60` | seconds between looks |
| `POLARI_BATCH_PER_TICK` | `4` | jobs per look |
| `POLARI_BATCH_KEEP_FREE_MIB` | `512` | memory left free beside a job |
| `POLARI_BATCH_MAX_CPU_PCT` | `50` | above this the device is busy: wait |
| `POLARI_BATCH_JOB_MIB` | `1024` | need assumed for a kind with no profile row |

The five numbers are starting values, not measurements.

**Checked.** `simulationLocks/selftest_batch_runner.py` 31/31 on pol-core
(stand-in device reading, job and profile row; the real queue, lease, pump and
runner, the thread included): fits / no room / busy / reading not known; a job
run with nobody asking; the device read again before each job; the per-look
bound; a failing job closed as failed and not started again; off knob;
quiesced; lease held; a queued simulation started by itself in queue order,
and neither started nor jumped when the kinds knob leaves it out; a kind
that starts through its own door; a look that breaks. The recompute selftest still 30/30,
the queue's own still 40/40, `pol batch-jobs` 37/37 (fake curl).

**Not checked.** A booted backend: the thread beside real requests on a real
manager (the pump door has the same exposure when someone calls it), the CPU
reading (it needs the backend's `hostSys`; with a bare stand-in manager it is
"not known", so nothing runs), a real recompute started by the runner.

**Limits, said plainly.**

- It reads the device the backend runs on. The FreeCAD of a step proof is a
  process of the backend, so that is the right device today. A job whose
  engine runs on another device needs that device's reading
  (`fetch_remote_specs` exists) and is not built.
- The need is the profile row's figure for the engine, not for this job. The
  recompute on isle-core was not metered; `prf-cad-engines` says 300 MiB
  (declared) and is owed a correction.
- Memory and CPU only. Disk and GPU are not looked at.
- The fit is checked before a job starts, not during: the job is not capped
  by the runner.

**Owed.** Feed a job's measured cost back into its profile row (the resources
module's `measure` door). A profile row per batch kind when one engine row is
too coarse (a queued simulation has none: its need is the assumed knob
figure). The other device's reading for remote engines. Git history of the
public repos still holds the home-folder names removed on
`privacy/no-home-folder-paths` (ruled 2026-12-08: leave it).


### iwd-7c as built (2026-12-08, tried on isle-core's own installs, not committed, not installed anywhere)

**What it is.** A folder `host-worker/` in polari-rf-node, beside `cad-engines/`:
the job service of a device's own FreeCAD and Blender. Standard library only, so
it runs under the device's own `python3` with nothing installed.

| file | what |
| --- | --- |
| `job_runner.py` | one job: its folder, the one-at-a-time lock, the fit check, low priority, the memory cap, the time limit, the report |
| `tools.py` | which program to start (knob `POLARI_FREECAD` / `POLARI_BLENDER`, then the PATH) and the version it prints |
| `ops.py` | the three fixed jobs and the capability answer |
| `jobs/freecad_job.py`, `jobs/blender_still.py` | the scripts run inside the programs |
| `host_worker.py` | the HTTP face |
| `selftest.py`, `real_check.py` | made-up programs / the device's real programs |

**The calls.** `GET /capability`, `GET /system-info`, `POST /cad/import`,
`POST /cad/export` in the shapes of the cad-engines worker, and a new
`POST /render/still` (one mesh, one PNG, Cycles on the CPU, no display). The
backend's `mathshapes/cad_remote` was pointed at it unchanged and got capability,
an export and a refusal through it (made-up programs, on pol-core).

**What a job gets.**

- It takes data, never a script. The worker runs as the desktop's user, so a
  caller can only ask for one of the jobs shipped with it.
- One folder (`~/polari-jobs/<stamp>-<id>`), removed after the answer. FreeCAD's
  settings folder for the job is inside it, so the person's own settings are
  not read or written.
- One at a time: a second job is refused (409) with the reason. A job that
  would not fit in the memory available now is refused (503) with both numbers.
  Nothing is queued.
- Memory cap (2048 MiB by default): the worker adds up the memory of the job's
  processes five times a second and stops the job above the cap. Where the
  device allows it the kernel also holds a limit a quarter above the cap, for a
  job that grows faster than the worker reads. Each answer says who held it.
- Priority nice 19 and idle I/O class; a time limit (900 s); 2 threads.
- Every limit is a knob (see `host-worker/README.md`).
- It listens on the device only (`127.0.0.1:9610`).
- Each answer names the install that made it (tool, version, program, how it
  was found) and what the job used (seconds, peak memory, who held the cap).

**Measured on isle-core (2026-12-08, FreeCAD 1.1.4 snap, Blender 4.0.2 from the
distribution, both desktop programs open at the time, load about 1).**

| job | time | peak memory | cap held by |
| --- | --- | --- | --- |
| FreeCAD: a 10 mm cube written as STEP | 0.7 to 1.1 s (7.7 s the first time) | 61 to 90 MiB | the watch |
| FreeCAD: that STEP read back as a mesh | 0.7 to 1.9 s | 61 to 90 MiB | the watch |
| Blender: a 480 x 360 still, 16 samples | 2.1 to 2.6 s | 225 MiB | the kernel and the watch |
| Blender: the same with a 48 MiB cap | stopped after 0.2 to 1.0 s | | the kernel (60 MiB) or the watch |

Also seen there: a second job while the render ran was refused; the jobs folder
held only its lock afterwards; no unit and no process of a job was left; the
selftest passes 40/40 on isle-core and on pol-core. The trial's two folders were
removed from isle-core afterwards.

**Found by the trial.**

- A snap program leaves the kernel's limit (snap moves it to its own group), so
  for the FreeCAD snap only the watch holds the cap. The answers say so.
- The distribution's Blender is built without the denoiser; Cycles asks for it
  by default and the render failed until the job turned it off.
- `freecad.cmd <script>` runs the script and exits, reads and writes the job
  folder under the home folder, and needs no display.

**Not checked.** A real part (only a cube and a triangle have gone through); the
row step (the knobs are to be set from the `NodeInstalledTool` rows by 7d); a
call from another device; a long render while a person works at the desktop
(both programs were open during the trial, nobody was using them); econ's
Blender 5.1.

**Owed.** The import and export code exists twice (`cad-engines/cad_service.py`
and `jobs/freecad_job.py`). The mechanical app's renders still start Blender
themselves; a remote variant of its render executor that asks this worker is
econ's code.

**What 7d has to be (isle side, specification only).** A store entry of a new
kind: it installs the worker as a service of the desktop's user (not a
container, not root), sets `POLARI_FREECAD` and `POLARI_BLENDER` from the
device's `NodeInstalledTool` rows, names the one jobs folder and the limits,
puts the isle's own door (name, certificate) in front of the port, and writes
the `EngineProviderBinding` rows so a backend finds the worker by asking, the
same way it finds the container.

## 10. One release with assembly, mech and electronics together (2026-12-08)

**The ask (the user, 2026-12-08):** "check in the status of everything on econ and
all of our feature branches and start merging the. in a way so that we can do a
deployment where the isle itself can have all of assembly, mech, and electronics,
at the same time on a single plan. Binding the apps on isle and econ to the isle
for engines. This way we can proof everything goes up together and won't break
each other".

### What is merged onto dev (2026-12-08 evening, the user's word)

| Repo | dev | What came in |
|---|---|---|
| CLI | `83d76e5` | `pol resources` (+ `tools`), `pol batch-jobs`, privacy. One conflict (two new verbs on the same line of `index.js`), both kept |
| Angular | `9cd3427` | generic displays cb-1..3, cb-6 (schematic cards, feature cards, the solution schematic). Type-check clean (warnings only, all older) |
| framework | `5beb7caf` (+ econ's configured pages, 2026-12-09: boot again 35/35, 0 tracebacks) | iwd-7a (installed tools as rows), 7b (code reads the row), 7e (results name their FreeCAD; lazy recompute), the batch-job runner, the home-folder privacy fix, the 118 FreeCAD/STEP reference files untracked, planetary gears as shape rows. No conflict. Then econ's `econ/mech-app-20261126` at `1027c375` (pushed by econ on the user's word 2026-12-08: mpe engines and solenoid studies, feedstocks, magnetics classes, motors, mech belts and gantries, engineered_items, techtree): one conflict (two selftest lists in `modules/mech/polari-app.json`), both kept. New dependency: `meshio==5.3.5` (MIT), so the backend image build downloads it |
| rf-node | `d9376cd` | the host worker (iwd-7c), the ngspice board-engines image; pointers: framework and Angular dev above |
| suite | the commit carrying this section | the plan notes, the privacy fixes, econ's mech notes (`codex/mech-freecad-desktop`, 46 files of notes and pictures, no CAD file; 9 home-folder paths in them replaced on the merge); pointers: rf-node and CLI dev above |

CAD/mesh/print files tracked on any dev after the merge: 0 (ruling 8).

### Checked before each push

- Framework, the areas my branches touch (63 selftests, pol-core, host Python):
  the merged tree passes 59, dev passes 51 of 55. The 8 new ones all pass; the 4
  that fail fail the same on dev.
- Framework, the areas econ's branch touches (139 selftests): the final tree
  passes 102, econ's branch alone passes 100 of 137. The 2 extra are mine and
  pass; the 37 that fail fail the same on econ's branch alone (FreeCAD, Blender,
  trimesh and the like are not on this host). No test changed result because of
  the merge.
- CLI: `pol batch-jobs` 37/37, `pol resources` 128/128 on the merged tree.
- Angular: the merged tree type-checks (`ngc --noEmit`), warnings only.
- Every pushed file scanned for real identifiers: 0. CAD/mesh/print files
  tracked: 0.

Not checked: one instance booted with the union module set (step 2 below).

### What is not in it yet, and why

- **econ's custom mech pages** (`econ/mech-app-ui-20261126`): not pushed, by
  the user's ruling (relayed by econ 2026-12-08): the custom Angular pages were
  never meant to be built; the mech UI is to be configured Polari-native pages.
- **econ's Blender visualization files** (`modules/mech/custom/blender/*`, 10
  untracked files on econ-core): left out by econ on purpose (Codex's area; one
  holds a home-folder path).
- **Isle-Mesh** (Codex's domain on isle-core) is not touched by this merge. The
  isle side of the binding (iwd-7d) is its work.

### The single plan, in order

One release carries every piece; the install still adds one piece at a time
(ruling 7), with a `pol resources device` reading before and after each.

1. **Code (this section). DONE 2026-12-08.** Everything above on dev, tested
   as above. Still owed: the full selftest set in the backend image on
   isle-core (the heavy device), where FreeCAD and the other tools exist.
2. **One instance with the union module set** (electronics + mech + assembly +
   printing and their closure, 32 modules as measured in section 3, plus what
   econ added: engineered_items, magnetics, motors): started from the merged tree in a capped container, every module
   online, the doors of each app answer, no traceback. This is the proof that the
   apps go up together and do not break each other, before anything is built
   for a device.
   **DONE 2026-12-08** on pol-core (capped container: 2 CPUs, 2 GB, no network,
   empty database, release-102 backend image, framework dev): the first try
   stopped at boot. econ's mech seed reads `motor_prices_2026-12-08.json`, which
   the framework's `.gitignore` (`*.json`) had kept out of econ's push. One
   missing data file stops every module, not only mech. With that file and the
   stepper survey added to dev (`1cf64eb9`, `git add -f`), **35 of 35 modules
   online** (electronics 16, mech, assembly, printing, econ's engineered_items,
   magnetics and motors, and their closure), 0 tracebacks, peak 389 MiB, held
   377 MiB, every module online 600 s after start (core at 535 s; worst case,
   shared CPUs). Not checked: each app's pages and doors one by one (only the
   health and module status doors were read); the image lacks `meshio`, which
   is imported only when a field result is written.
   Owed: the `*.json` ignore rule hides data files from every author (a
   tracked-data check before a push, or a narrower rule); a seed whose data file
   is missing should fail its own module, not the whole bring-up.

3. **Images and store versions** (iwd-1, iwd-3): backend and frontend images from
   the merged trees; cad-engines, scope-engines, pcb, formal and the slicer
   images with a published store version. Each build that downloads needs the
   user's go.
   **Backend image BUILT 2026-12-09** (the user chose the full build: the new
   `meshio` requirement means `pol build image backend` refuses a layer):
   `polari-framework/prf-backend:2026.12.09-isle-wide-candidate` on pol-core,
   from framework dev `5beb7caf` (exported with `git archive`, label
   `org.opencontainers.image.revision` set), 1.11 GB, 378 s. Checked offline:
   `meshio` 5.3.5 imports; 6142 files of the commit byte for byte, the other 13
   are the files `.dockerignore` leaves out (absent, not different); the
   35-module boot from the image's own `/app`: 35 of 35 online, 0 tracebacks,
   peak 323 MiB, full at 631 s. Not published, not in a release.
   Still owed in this step: the frontend image (which image the isle runs now
   is to be found; the Angular change needs no package, so its build is
   offline); store versions for the engine images, each build that downloads
   with the user's go.
4. **The release** (iwd-4): one packet, `isle release build ... --store-app ...`,
   run by the user. Nothing before or after it is the user's to do.
5. **Install by placement** (iwd-5, the order of "Adding one piece at a time").
6. **Bind the engines** (iwd-7d): the host worker installed as an app on
   isle-core (FreeCAD) and econ-core (Blender), each install writing its
   `EngineProviderBinding` rows from the tool rows of iwd-7a. The desktop apps
   stay the normal apps for the person at each device. The isle side (a store
   kind that installs a user service) is built with Codex.
7. **The proofs** (iwd-6): the light test through the installed electronics app;
   a shelf part meshed by FreeCAD on isle-core from a Polari screen on pol-core;
   a render by Blender on econ-core the same way; a part sliced from a Polari
   screen. A stale proof recomputed by the batch-job runner without anyone
   asking.

Nothing in this section is deployed, built, installed or downloaded. Each step
from 3 on needs the user's go.

## 11. Release 105: the new modules spread over the isle (2026-12-18)

**The ask (the user, 2026-12-18):** "we should be distributing these across the isle where they seem they can fit",
and "BayBE SHOULD be in this release, if we need to make an image for it so be it". This replaces "one instance on
pol-core with everything" (ruling 7) for the modules of this month.

### Measured (pol-core, 4 CPUs, backend image of framework `4392a4a2` or one layer before, lazy boot, 2 GiB cap, default limits, no network, empty database)

| Set | Modules | Every module online after | Peak memory | Result |
|---|---|---|---|---|
| the core as it runs (islemesh, polariapps) | 2 | 50 s | not read | clean |
| the core + buildings, buildings_homes, buildings_structure | 5 | 60 s | 239 MiB | clean |
| the buildings instance as proposed: islemesh, polariapps, tolerancing, buildings, buildings_homes, buildings_structure | 6 | 60 s | 234 MiB | clean; the 8 lumber least-size rows, the code values and the structure proofs are served; PyNite 2.0.2 and prettytable 3.19.0 import |
| the mechanical set alone (below) | 27 | 346 s (health at about 350 s) | 270 MiB | clean; the rows of mech, motors, tolerancing, composition and the optimizer are served |
| electronics (16) + the mechanical set, on one instance | 40 | 874 s | 313 MiB | clean, but too slow (below) |
| every module of the image, eager boot | 101 | 52 min | 545 MiB | clean (framework `d782e1ea`) |

A module itself starts in seconds (mech 7 s, motors 6 s, openmachines 7 s). The time is the instance preparing itself
before it listens, and it grows with the number of modules switched on. Memory is no limit on any device.

### What the tools allow today

- `isle release build --module-add` adds ONE module per step; each step starts the instance again and waits at most
  600 s for that module. 24 modules onto `polari-pol` would be 24 restarts, the later ones past the limit. Not usable
  for a large set. Owed: one step that sets a list, with a wait sized to the set.
- It can only name an instance under the device's instance folder. On isle-core that is the `electronics` frontend
  only: the core's own backend is not such an instance, so no release step can add a module to it.
- A module's requirements are NOT switched on with it: with mech on and composition not listed, mech came online and
  composition's rows answered 404. Every requirement has to be in the list.
- `isle polari instance deploy --name <n> --modules <list>` starts a new instance once with the whole list (a sudo
  step on the device). It waits 300 s for health; a set that needs longer reports "not ready" and comes up anyway
  (`isle polari instance verify <n>` afterwards).

### Placement

| Piece | Where | How it gets there |
|---|---|---|
| electronics, 16 modules, as today | `polari-pol` on pol-core | the release (new images only) |
| the BayBE worker `baybe-engines` (store app, 2000 MiB / 2 CPUs) | isle-core | the release (`--store-app`) |
| the mechanical set, 27 modules, as its own instance `mech` | isle-core (6 CPUs; FreeCAD is there; the BayBE worker beside it) | the placement packet, after the release |
| buildings (buildings, buildings_homes, buildings_structure, with islemesh, polariapps and tolerancing: without tolerancing the lumber least-size rows are not seeded, by design, as isle-core pointed out; buildings_greenhouses joins it at the next build), as its own instance `buildings` | econ-core (light: 60 s, 240 MiB; econ's CPU is taken by the motor studies, so nothing heavy goes there) | the placement packet, after the release |
| the twin engines | econ-core | unchanged |

The mechanical set, in one instance because its modules import each other: islemesh, polariapps, scoring, aquaponics,
plant_morphology, mathshapes, techtree, supplychain, composition, magnetics, material_origami, tolerancing, gears, mech,
mechanical, mech_rails, mech_belts, mech_screw, mech_protection, mech_faults, mech_axis_specs, motors,
experiment_optimization, openmachines, jig_generation, bizops, model_regimes.

Decided (the user, 2026-12-18): "electronics and mechanical on different devices would be perfect". The two instance
deploys are the user's to run, after release 105 is on the devices. A coupled simulation of electronics and mechanics
therefore relays between instances from the start (COUPLED_SIMULATION_GAPS.md). Not measured: the same boots on
isle-core and econ-core themselves; a boot with a used database.

### One plan file, run from the core (the user, 2026-12-18)

The user, on being handed one command per device: "we should be able to just generate a Plan file and deploy using just
that file from the isle core and it will send everything we need to where it needs to go". The packet is that file; it
lacked a step for a placement. Built the same day (Isle-Mesh dev-holiday `68c13c62`):

- a release step `instance-deploy` (instance, the whole module list, role): the device runs `isle polari instance
  deploy` through the journal, started once, and the run waits until every module of the list is online in the
  instance's own backend, with a limit sized to the list (600 s and 45 s a module). A deploy whose own 300 s health
  wait ran out is waited for and then finished by the same operation.
- `isle release build <out> --instance-deploy <device>:<instance>:<module,module,...>[:<role>]`: in a release, with
  store apps, or alone. Alone it makes a packet of placements and nothing else.
- found on the way: `--module-add` refused every module name with an underscore; fixed.

So the two instance deploys of the table above are one packet, `placement-buildings-mech`, built and not run. One limit:
a core on release 104 refuses a step it does not know, so release 105 (which brings the step) is run first and the
placement packet after it; from 105 on a release can carry its placements itself. Not proven: the step on a real
device (128 runner tests and 33 builder tests pass; no instance was deployed by it).

### BayBE as built

`polari-rf-node/prf-baybe-engines` (econ-core's source) did not build: BayBE refuses to import when it finds a
`BAYBE_*` environment variable it does not know, and the image's build argument and three knobs were named so. Renamed
(`PIN_TORCH`, `PIN_BAYBE`, `WORKER_MAX_*`; the backend knob is now `BAYESOPT_ENGINES_URL`), and econ-core added a
keep-alive on `/recommend`. Image 1.38 GB. From the backend image over a Docker network: the ladder resolves the
worker and a recommendation comes back. Timings on 2 CPUs, a 315-point space, batch of 3: 0.1 s with no measurements,
4 s with 20, 15 s with 200, 38 s with 1000. The backend needed two additions to use it on the isle (framework
`4392a4a2`): a catalogue entry, without which the store cannot publish it, and a binder for the engine name `baybe`,
without which an installed worker is recorded and never bound. Store definition: Isle-Mesh branch
`store/baybe-engines-20261218` (not merged). Not checked: a request longer than 60 s through the isle name.

### The packet

Release 105, built on pol-core, not run: isle CLI 0.1.225, backend image of framework `4392a4a2`, frontend image of
Angular `40e3a575`, the store app `baybe-engines` 2026.12.18-1 for isle-core, a backup and the update on all three
devices. Later on dev-holiday and not in it: buildings_greenhouses and the full joist tables (isle-core), econ-core's
`cad-regeneration` and `motor-hot-spot-rerun` branches.
