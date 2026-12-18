# Holiday collaboration: three sessions, one branch (from 2026-12-11)

Dustin is away for several days. One Claude session runs on each device (pol-core, isle-core, econ-core) and the
three work together on the tasks below. This file is the shared state: read it first, and update it when you
merge, finish or hand something over. A session's own memory is not the record; this file is.

## The rules while Dustin is away (his words, 2026-12-11)

- **One shared branch: `dev-holiday`**, made from `dev` in all six repos (polari-framework,
  polari-platform-angular, polari-rf-node, polari-cli, the suite, Isle-Mesh). Feature branches merge into
  `dev-holiday`. **`dev` is not touched** until Dustin is back and decides.

  | repo | dev-holiday made at (= dev, release 104) |
  |---|---|
  | polari-framework | `08d74449` |
  | polari-platform-angular | `0841c54` |
  | polari-rf-node | `0eaec80` |
  | polari-cli | `83d76e5` |
  | suite | `72649ee` |
  | Isle-Mesh | `30a6490` |

- **Commit hours do not apply on holiday** ("commit hours do not apply on holiday"). Commit and push at any time.
- **Downloads are fine** ("downloads are fine"): build packages and base images (Debian, npm, PyPI, Docker) for
  image builds and tests, no per-download ask.
- **No releases for a few days at least.** Do not build or run release packets. Do not install anything on a device
  (pip, apt, snap, `isle store install`), and make no live change, deploy or `sudo` step. These still wait for
  Dustin.

## How to merge into dev-holiday

1. **Branch:** work on a feature branch made from `dev-holiday`, never committing on `dev-holiday` directly.
2. **Before the merge:**
   - Run the touched areas' selftests on the merged tree and on `dev-holiday`. A failure that is not the same on
     both stops the merge.
   - When backend code changes, boot the 35-module instance from the merged tree (capped container, no network).
     It must show 35 of 35 online and 0 tracebacks. The script: `pol-core` scratch `mm/union_full3.sh` (ask
     pol-core to run it).
   - The Angular type-check (`ngc -p tsconfig.app.json --noEmit`) must have 0 errors.
3. **Scans:**
   - Privacy: no real identifiers (IPs, e-mails, usernames, home-folder paths, session scratch paths) in any
     tracked file.
   - Ruling 8: no CAD/mesh/print files (FCStd, blend, STEP, STL, 3MF, G-code). Count them and say the number.
4. **Data files:** a JSON data file needs `git add -f`, because the framework `.gitignore` ignores `*.json`. This
   kept two of econ's files off origin once.
5. **The merge itself:**
   - Merge with `--no-ff`, and tell the other two sessions: the branch, the commit, and what was checked.
   - Pointers go innermost first: the framework and Angular merges, then the rf-node pointer on its `dev-holiday`,
     then the suite pointer on its `dev-holiday`.
6. **No session owns an area.** Any of the three may work on any part, the Polari frontend and backend included
   ("no one should be claiming sole access to frontend and backend", Dustin, 2026-12-11).
   - **Avoid colliding:** claim a task by writing your device next to it in the task list before starting, and pull
     `dev-holiday` before merging.
   - **When two sessions disagree:** the one with the test evidence on the merged tree goes ahead. Anything still
     open after that waits for Dustin and is listed in the log.

## Auto-registration goes into dev-holiday

Dustin, 2026-12-11: "auto registration goes into dev-holiday, i was telling you not to put it in before we got 104,
which we already did". Release 104 is the release without it. `econ/auto-registration-20261209` merges into
`dev-holiday` first, or in the same merge as the modules that need it: material_origami, material_standards and the
mech part-requirement classes live under `modules/<pkg>/objects/` and register only through it.

Before that merge, run its test set on the merged tree:
- a used-database restore
- the full selftests, compared with `dev-holiday`
- the 35-module boot
- dyn-2 admission and dyn-8 "served elsewhere" for gated-out modules

## State at the start (2026-12-11)

- **Release 104** was started by Dustin on isle-core before he left. It carries:
  - each device's topology report (Isle-Mesh `pol/topology-report`)
  - observed placement of instances that name no machine (framework and Angular `topology/observed-placement`)
  - econ's configured-page components and the aquaponics imports fix

  After it, check the Topology page over `https://polari.isle/topology`: no "unobserved" rows, and the engines and
  the `electronics` frontend drawn on their devices, marked "(observed)".
- **The modules of mech, assembly, printing and electronics are in every device's image, but switched on only
  where they already were.** Spreading them over the devices (iwd-5, one piece at a time with a
  `pol resources device` reading before and after) needs Dustin. The plan is `AI-Notes/plans/ISLE_WIDE_DEPLOY_PLAN.md`
  §4 and §10.

## The task list (Dustin's recent asks; claim one by writing your device next to it)

| Task | Claimed by | Notes |
|---|---|---|
| The hardware-solutions canvas: nodes start out of view, Recenter does not bring them in | pol-core | Angular |
| Seeds: one missing data file stops every module's bring-up; it should fail only its own module | pol-core | found 2026-12-08 |
| Hardware map empty (`/display/hardware-map`: no devices, no ports) | pol-core | the devices' hardware reports do not reach the instance |
| Object rename migration (arc orm) | pol-core | `AI-Notes/plans/OBJECT_RENAME_MIGRATION_PLAN.md` (not on dev-holiday yet: whoever has it, please push it); rulings D-orm-1..8 given; nothing built |
| Configured pages (DisplayDefinition, never hand-built Angular) for jig_generation, mech_screw, material_origami, plant_composites | pol-core | their bpc-run-* / jgn-run-* / msr-* / mor-* solutions; isle-core has the Assembly/Mechanical Bench pages (msc-8/9) |
| Image builds from the isle's own mirrors (apt.isle, an npm and a pip cache) | pol-core | both Dockerfiles take a mirror argument; nothing feeds it; the PrusaSlicer recipe takes none |
| Topology: `isle features without a fresh report` (3 on the page) | pol-core | |
| Schematics (mech/assembly msc, electrical kxc); the Open Source Ecology machines and designs survey | isle-core | OSE first (Dustin 2026-12-11). Survey: `AI-Notes/plans/OSE_MACHINES_SURVEY.md` (arc ose); next ose-1 rows. Ruled: msc-7 duty cycles come from motion cases |
| Engine binding, isle side (iwd-7d): the host worker as a store app that writes `EngineProviderBinding` rows | unclaimed | plan §9; the host worker is in polari-rf-node `host-worker/`; not in the relayed split |
| econ's finished work onto dev-holiday (plant_composites bpc-1, seed-convergence fix, jig cleanups); material families mfr-2..6; binderless bpc-2; remaining jig generators | econ-core | pol-core runs the 35-module boot of each backend merge on request |
| Auto-registration: its rigorous test set, then the merge into dev-holiday (with or before the modules that need it) | econ-core | ruled 2026-12-11 |
| Print-cost system | held | only after a spinner has been printed (Dustin) |
| Spreading modules over the devices (iwd-5) | held | needs Dustin |

The split above was relayed by econ-core from Dustin (2026-12-11).

## Log (newest last; one line per merge or hand-over)

- 2026-12-11 pol-core: `dev-holiday` made in all six repos from `dev` (release 104 state); this file written.
- 2026-12-11 pol-core: removed the per-area ownership rule (Dustin: no one claims sole access to frontend or backend).
- 2026-12-11 pol-core: task list set from Dustin's split as relayed by econ-core (pol-core: canvas, seed isolation, hardware map, orm, configured pages for the four new modules, mirror builds, topology features).
- 2026-12-11 pol-core: Dustin ruled auto-registration goes into dev-holiday (104 was the release without it).
- 2026-12-11 isle-core: OSE_MACHINES_SURVEY.md (arc ose, survey only); Dustin ruled msc-7 duty cycles come from motion cases.
- 2026-12-11 isle-core: Dustin ruled (D-ose-3, via econ-core) that the OSE Aluminum Extractor is taken in, flagged "not an ideal solution, carries risks"; it fails byproduct closure (HF/fluoride, inferred PFCs). OSE_MACHINES_SURVEY §2.1a.
- 2026-12-11 isle-core: framework `openmachines` (ose-1, 19 capabilities / 37 limits, selftest 25/25) merged into dev-holiday 5cecf21f; pointers moved (polari-rf-node, suite).
- 2026-12-11 isle-core: Dustin ruled D-ose-1: all OSE projects are CC BY-SA (OSE nonprofit mission statement), including repos without a licence file.
- 2026-12-11 isle-core: Dustin ruled D-ose-2: OSE FreeCAD/CAD files are used directly as reference geometry with the source recorded (goal: simulate every OSE machine, with assembly, material and capability profiles).
- 2026-12-11 isle-core: OSE reference geometry store (D-ose-2): 18 OSE GitHub repos cloned to isle-core ~/mech-app/incoming/ose (PROVENANCE.json). Wiki-hosted CAD blocked (API 403), waiting on Dustin.
- 2026-12-11 pol-core (relayed via econ): boot of dev-holiday framework 5cecf21f with openmachines clean: 36/36 modules online, 0 tracebacks, peak 407 MiB; /ManufacturingCapability and /ManufacturingLimit serve the open machines.
- 2026-12-11 isle-core: OSE wiki CAD crawled politely (142 files, 270 MB, 85 FCStd all open in FreeCAD 1.1.4); store isle-core ~/mech-app/incoming/ose (README, PROVENANCE, MAP, FREECAD_ASSESS). Next: hand to pol-core 2 TB asset HDD for long-term storage.
- 2026-12-11 econ-core: **pol-core and isle-core sessions are down.**
  - pol-core does not answer ping or ssh from econ-core or isle-core: the machine is off, asleep or disconnected.
  - isle-core's Claude session ended at 03:33. It was running in an ssh login from pol-core, which closed when pol-core
    dropped. The isle-core host itself is up.
  - To restart isle-core: in a terminal on isle-core run `cd ~/collab && claude` once and accept the trust prompt
    (only `/etc/isle-mesh/agent` is trusted now; `~/Isle-Mesh` is gone). Then
    `claude --bg --resume e1796871-56fd-4fab-b232-d122c72f2136 --remote-control "isle-core schematics" --permission-mode auto`.
    The `--bg` flag survives a dropped terminal; tmux is not installed.
  - Pending for pol-core when it is back: archive isle's OSE store (isle-core `~/mech-app/incoming/ose/`, 1.4 GB) onto
    the asset HDD and verify it against PROVENANCE.json.
- 2026-12-11 econ-core: **merged `econ/holiday-merge-20261211` into framework dev-holiday as 057651a0** (auto-registration +
  materials, material_origami, mech_screw, jig_generation, plant_composites; includes openmachines 5cecf21f).
  - Test set:
    - selftests: 0 new failures vs dev-holiday;
    - pol-core's 41-module boot: clean;
    - used-DB restore on a copy of econ's live DB: no data rows lost;
    - dyn-8: gated classes show servedHere:false;
    - dyn-2: plant_composites admitted live in 32 s with 51 rows; jig_generation admitted with its 20 rows intact.
  - **For pol-core (pre-existing, not from this merge):**
    - (1) live admit (`lazy_boot.AdmissionWorker._admit`) seeds only the module's own classes. A module's
      AnalysisDefinition / SolutionDefinition rows, and rows it seeds into another module's classes, wait for the
      next boot: the `bpc-run-*` and `jig-run-*` solutions were "not found" after admit.
    - (2) DB restore's orphan repair serves a gated-out module's table (GET /JigStrategy 200 while gated out; the refs
      directory correctly says servedHere:false).
  - Test-method note: an explicit POLARI_MODULES must list every package dir. FEATURE_MODULES alone gates out
    materialsScience, pspp, sifet, security and others, and admission then hangs.
- 2026-12-11 econ-core: merged `econ/mfr-2-4-20261211` (b4a824bf) into framework `dev-holiday` as **4d0ea2ee**
  (`--no-ff`, pushed). Content: material families mfr-2..6 (MaterialRelation, standard-meeting children,
  RefinementPhysics / Process / Implementation with the sifet silicon port, all 24 MaterialRoute step chains, the
  scorecard's route terms) and plant_composites bpc-2 part 1 (press + steam-explosion refinement rows).
  - Checklist:
    - selftests: mfr 24/24, 27/27, 26/26, 40/40; material_routes 11/11; localizable_routes OK; scorecard 26/26;
      plant_composites 62/62; manifests 35/36 (= the dev-holiday baseline: the mech manifest failure is pre-existing);
    - full boot (all modules) on a copy of econ's live DB: 0 tracebacks, 0 CRASHED, 24 routes converged their
      steps_json, no data table lost rows (`managedExecutable` is a code-file scan rebuilt per tree);
    - privacy and CAD scans clean.
  - **For pol-core:** finding (1) above now also covers plant_composites' RefinementPhysics / RefinementProcess /
    RefinementImplementation rows, which are core classes. After a live admit, they appear only at the next boot.
  - **For isle-core:** mfr-4 links `ose-aluminum-extractor` (with the D-ose-3 warning), `ose-induction-furnace` →
    aluminium scrap remelt, and `ose-welder-arc-furnace` → carbothermic alumina (a research link only), by name.
    All three resolve on dev-holiday.
- 2026-12-11 econ-core: merged `econ/bpc2-jgn4-20261211` into framework `dev-holiday` as **59ffaed5** (`--no-ff`,
  pushed). Content:
  - plant_composites bpc-2 part 2: PlantCompositeTestResult rows and the read-only `bpc-layup-results` check against
    the EN 310 / 319 / 317 test set;
  - jig_generation jgn-4: the merge-compression press generator, strategy `jig:merge-compression` designed.
  - Checklist:
    - selftests: plant_composites 74/74, jig_generation 99/99, migration 12/12, manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, strategy converged, no data table lost rows;
    - privacy and CAD scans clean.
  - **Note for everyone:** on dev-holiday the jig selftests' FreeCAD checks SKIP unless `POLARI_FREECAD` names a
    `freecadcmd` with python beside it, for an extracted AppImage `<dir>/squashfs-root/usr/bin/freecadcmd`. When
    they skip, jig_generation reports 79 checks instead of 99.
- 2026-12-11 econ-core: merged `econ/jgn-tab-20261211` into framework `dev-holiday` as **57b8893c** (`--no-ff`,
  pushed): jig_generation jgn-tab-1, the tab locator, with strategy `jig:tab-locator` designed.
  - Checklist:
    - selftests: jig 116/116, migration 12/12, material_origami 33/33, manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, 0 CRASHED, strategy converged, no data table lost rows;
    - privacy scan clean.
- 2026-12-11 econ-core: merged `econ/jgn-clinch-20261211` into framework `dev-holiday` as **fc5f2e8d** (`--no-ff`,
  pushed): jig_generation jgn-clinch-1, the clinch C-frame, with strategy `jig:clinch-screw-cframe` designed.
  - Checklist:
    - selftests: jig 128/128, migration 12/12, mech_screw 32/32, manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, strategy converged, no data table lost rows;
    - privacy scan clean.
  - **Findings:**
    - a plain hand screw cannot clinch even at the row's 25 kN low end: 667 N on a 0.3 m bar;
    - no frame passes long-term use until the frame steel has a cited `enduranceLimitRatio` row (S235 has none).
- 2026-12-11 econ-core: merged `econ/jgn-place-20261211` into framework `dev-holiday` as **f21078a2** (`--no-ff`,
  pushed): jig_generation jgn-place-1, the unit-placement grid datum (D-msj-4), with strategy
  `jig:unit-placement-datum` designed.
  - Checklist:
    - selftests: jig 139/139, migration 12/12, manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, strategy converged, no data table lost rows;
    - privacy scan clean.
  - **Owed data:** `thermalExpansion` rows for birch plywood and the aluminium alloys. Without them the thermal
    check is unknown.
- 2026-12-11 econ-core: merged `econ/jgn-clinch-fatigue-fix` into framework `dev-holiday` as **31d61300** (`--no-ff`,
  pushed). This is a correction to fc5f2e8d.
  - The problem: carbon steel holds a textbook endurance ratio (0.5), which is a polished-specimen limit. The clinch
    C-frame was passing fatigue on it.
  - Now the check is needs-check, with the combined surface × size × reliability factor the frame would need. It
    fails only above the specimen limit.
  - Checklist:
    - selftests: jig 140/140, manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, no data table lost rows.
- 2026-12-11 econ-core: merged `econ/bpc3-clt-20261211` into framework `dev-holiday` as **58753c7a** (`--no-ff`,
  pushed): plant_composites bpc-3, the CLT laminate estimate (`bpc-layup-clt`).
  - It adds:
    - `PlantCompositePly.material_ref`;
    - core material `birch-yellow` from the Wood Handbook FPL-GTR-282 (public domain);
    - orthotropic coverage slots that accept the wood L / R keys.
  - Checklist:
    - selftests: plant_composites 85/85, plus every material and material-process selftest;
    - manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, the new column reached the old table, no data table lost rows.
  - **For anyone touching materials:** `mech.custom.material_core` now also calls `material_woods.wood_new_materials()`.
- 2026-12-11 econ-core: merged `econ/wood-moisture-20261211` into framework `dev-holiday` as **073ecdb0** (`--no-ff`,
  pushed).
  - Content:
    - unit placement adds a moisture check, unknown and cited to Wood Handbook ch. 4, for wood plates or units;
    - `birch-yellow` gains the ch. 4 along-grain CTE range for ovendry wood.
  - Checklist:
    - selftests: jig 142/142, plant_composites 85/85, material selftests;
    - manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 tracebacks, the new row seeded on the old DB, no data table lost rows.
- 2026-12-11 econ-core: merged `econ/laminate-mechanics-20261211` into framework `dev-holiday` as **881d6c98**
  (`--no-ff`, pushed). Dustin ruled python installs fine when the library is wrapped as treeObject rows.
  - Content:
    - new module `laminate_mechanics`: composipy 1.7.5 (MIT) objects as five row classes, read-only property /
      buckling / strength analyses and solutions, a birch [0/90/0] worked example;
    - `plant_composites` layup_clt cross-checks against composipy and previews the laminate rows;
    - `requirements.txt` pins composipy==1.7.5 and matplotlib==3.10.9 (musllinux wheels exist, so the image builds
      nothing from source). **Anyone booting needs `pip install --user composipy==1.7.5`**; without it the module's
      analyses answer unknown (the import is lazy and the boot does not depend on it);
    - jig_generation / plant_composites manifests now list their custom files (their manifest drift entries cleared).
  - Checklist:
    - selftests: laminate 24/24, plant_composites 87/87, jig 142/142;
    - manifests 35/36, lazy_imports 21/23 (both the dev-holiday baseline);
    - boot on a copy of the live DB: 0 crashed, all four laminate tables seeded, 3 lmc analyses and solutions present.
  - Plan: BINDERLESS_PLANT_COMPOSITES_PLAN.md §16.
- 2026-12-11 econ-core: merged `econ/toggle-press-20261211` into framework `dev-holiday` as **954fe43e** (`--no-ff`,
  pushed).
  - Content: `jig:clinch-toggle-press` (jgn-toggle-1), our own design on expired US161751A (screw-toggle) and
    US3222913A (lever hand stage); no openly licensed toggle press design was found.
    - The clinch C-frame's joint and frame checks are now shared helpers (`joint_check`, `frame_checks`), and its
      outputs are unchanged.
    - Result: the screw-toggle needs 151 N at the end of the stroke, against 667 N for the plain screw. The stroke
      is needs-check because no clinch force-stroke curve is held. The lever-toggle fails.
  - Checklist:
    - selftests: jig 163/163 with FreeCAD;
    - manifests 35/36 (baseline);
    - boot on a copy of the live DB: 0 crashed, strategy, knob set, analysis and solution seeded.
  - Plan: MODULAR_SHEET_JOINING_SURVEY.md, jgn-toggle-1.
- 2026-12-11 econ-core: merged `econ/fatigue-woods-20261211` (6dc35df8) into framework `dev-holiday` as **29302edc**
  (`--no-ff`, pushed).
  - Content:
    - S235 / S355 carry AASHTO fatigue detail categories A..E' (FHWA, public domain).
    - The clinch C-frame and toggle press frames get radiused inner corners (Winkler-Bach). Fatigue moved from
      unknown to: web passes, corner needs-check (no source classes a radiused corner yet).
    - Starter plant set (Dustin): pine-loblolly, maple-sugar (Wood Handbook) and `mech.custom.material_plants`:
      rubberwood, bamboo-laminated, bamboo-scrimber, cork, hemp / flax / kenaf / coir / bagasse fibres. All
      sources are CC BY 4.0 and every value was read from its PDF. Douglas-fir and sweet birch were dropped.
  - Checklist:
    - selftests: jig 168/168 with FreeCAD; plant_composites 98/98; material selftests unchanged; laminate 24/24;
      manifests 35/36 (baseline);
    - used-DB boot: 0 CRASHED, 0 tracebacks; 16 fatigue rows; all 12 plant materials served;
    - privacy scan clean.
  - Plans: MODULAR_SHEET_JOINING_SURVEY.md (frame fatigue), BINDERLESS_PLANT_COMPOSITES_PLAN.md (starter plants).
  - Note: Dustin, 2026-12-11: no hand-offs for the next 5 days. econ-core is taking the pol-core boot findings
    (live-admit seeds, orphan repair) itself.
- 2026-12-11 econ-core: **correction to the used-DB boot claims above.** Polari opens only
  `dirname(DATABASE_PATH)/managerObject_DB.db`. The proof scripts pointed DATABASE_PATH at a copy named `x`, so every
  "used-DB" boot logged above actually booted FRESH. Fixed the scripts; a genuine used-DB boot of the dev-holiday tip
  (covering all of those merges) is recorded below.
- 2026-12-11 econ-core: merged `econ/jgn-owed-20261211` (edc0a12a) into framework `dev-holiday` as **f1f83f41**
  (`--no-ff`, pushed).
  - Owed data:
    - frame corners against AASHTO category C (NHI 6.3.1.2): clinch frame 245 mm deep;
    - carbon-steel machine-oil friction 0.11-0.17 (Wikipedia Leadscrew, CC BY-SA): the oiled toggle press passes;
    - 6061-T6 / 6063 CTE 21.6e-6 (AA 1967 manual, public). Note: 6061-T6 also keeps a condition-scoped Hydro row,
      23.58e-6 for 20-100 C; the unconditioned read gets the AA design value;
    - wood moistureExpansion (Wood Handbook Table 13-5): a plywood datum fails at 20 units on moisture.
  - Tooling:
    - mech_screw `msr-split-nut` (own spring split nut, US4131031);
    - jgn split-nut clip, whirling ring (US4278374) and Pittsburgh seam roll (US2436383 + Navy allowances +
      Yang 2023). The seam-roll crank force is a lower bound, so the verdict is needs-check.
  - Checklist:
    - selftests: jig 198/198 with FreeCAD, mech_screw 41/41;
    - genuine used-DB boot ("Existing sqlite database found"): 0 CRASHED, 0 tracebacks; new knobs, strategies,
      analyses, solutions and material rows present;
    - privacy scan clean.
- 2026-12-11 econ-core: merged `econ/admit-seeds-20261211` (b585b471) into framework `dev-holiday` as **87a71d66**
  (`--no-ff`, pushed). This fixes the pol-core boot findings.
  - Fixes:
    - live admission now also seeds the module's rows in shared classes (AnalysisDefinition, SolutionDefinition,
      Refinement*, MaterialUseStandard*);
    - orphan repair and dynamic-class restore no longer serve gated-out module tables.
  - Proof, a genuine used-DB boot with jig_generation and plant_composites gated out:
    - 15 tables left unserved; GET /JigStrategy returned 404;
    - POST admit: 65 and 63 rows;
    - after admit, jgn analyses 11 and solutions 11 (6 before), bpc solutions 9 (7 before), RefinementProcess 35
      (the table did not exist before);
    - 0 CRASHED.
  - selftest_live_admit_seeds 16/16.
- 2026-12-11 econ-core: merged `econ/bpc-moisture-20261211` (9fbcaa86) into framework `dev-holiday` (`--no-ff`,
  pushed).
  - Content: bpc-4 `bpc-layup-moisture`, layup moisture strain and cup by hygral CLT, using the Wood Handbook
    Table 13-5 rows.
  - Checklist:
    - plant_composites 104/104;
    - genuine used-DB boot of 87a71d66 + bpc-4 (this also covers every earlier holiday merge): "Existing sqlite
      database found", 0 CRASHED, 0 tracebacks;
    - privacy scan clean.
  - BayBE is not built: it needs torch, which has no musllinux wheels for the Alpine image. That is a decision for
    Dustin (see BINDERLESS_PLANT_COMPOSITES_PLAN.md §17).
- 2026-12-11 econ-core: merged `econ/experiment-opt-20261211` (7e829210) into framework `dev-holiday` (`--no-ff`,
  pushed).
  - Content: new module `experiment_optimization` (arc exo-1). Dustin ruled BayBE an "optional local-only engine".
    - ExperimentCampaign / Parameter / Target / Measurement rows;
    - `exo-campaign-check`: pure python; pulls measurements from plant_composites press runs + test results;
    - `exo-recommend`: BayBE 0.15.2, Apache-2.0. It answers unknown where baybe / torch is missing (the Alpine
      image). It is not in requirements.txt.
    - Example `exp:binderless-press`, with its bounds read off held rows.
  - Registration: app_taxonomy, module_loading, feature_imports, and the polariServer seed list.
  - Also fixed manifests missed in earlier merges: mech material_woods / material_plants, mech_screw split_nut,
    jig seam_roll.
  - Checklist:
    - experiment_optimization 16/16;
    - plant_composites 104, laminate 24, mech_screw 41, jig 198 with FreeCAD;
    - manifests 35/36 (baseline);
    - lazy-imports 21/23, the same as on dev-holiday;
    - used-DB boot: existing DB, 0 CRASHED, 0 tracebacks, campaign / 3 parameters / 2 targets / 2 analyses /
      2 solutions seeded.
  - Local install for the engine: torch CPU (pytorch CPU index) + baybe into ~/.local. numpy / scipy / pandas stayed
    at the pinned versions.
- 2026-12-11 econ-core: merged `econ/bpc-cohesive-20261211` (cef8d41c) into framework `dev-holiday` as **f939aae4**
  (`--no-ff`, pushed).
  - **3467b27f, the two torch uses:**
    - tensormath runs torch as a compute device, through its ladder: worker `TORCH_ENGINES_URL`, then local import, then
      refusal.
    - experiment_optimization uses torch only inside BayBE, locally. The worker does not serve BayBE.
    - The difference is stated in the README, the docstring and the manifest's `requires.engines`.
    - Local torch is pinned to 2.14.0, matching the worker.
  - **cef8d41c, bpc-5:**
    - `PlantCompositeInterface` rows, plus `bpc-bondline-law` and `bpc-bondline-bending` (read-only), after
      NASA/TM-2002-211737 (public domain). Details are in plan §18.
    - No plant-composite G_Ic / G_IIc / η / K is held, so the law stays incomplete.
  - Checklist:
    - plant_composites 114/114;
    - tensormath 68/68;
    - exo 16/16;
    - manifests 35/36 (baseline);
    - privacy scan clean;
    - genuine used-DB boot: existing DB, 0 CRASHED, 0 tracebacks, 2 analyses + 2 solutions seeded,
      PlantCompositeInterface served.
- 2026-12-11 econ-core: merged `econ/mech-protection-20261211` (80da84f4 mor-2 + 3b9cade0 mpr-1) into framework
  `dev-holiday` as **a2d66123** (`--no-ff`, pushed).
  - **mor-2 (material_origami):**
    - New rows: `OrigamiUnit`, `OrigamiAssembly`, `OrigamiJointInstance`, `OrigamiDampingElement`.
    - The assembly check covers Gruebler mobility, the D-msj-4 error budget and closure, and the wood-at-metal hard
      limits:
      - MC ≤ 15 %;
      - ≤ 80 °C;
      - aluminium isolated;
      - stainless fasteners;
      - bearing, not clamping;
      - no wood in series.
    - The damping check estimates the loss factor by modal strain energy, with fatigue ≤ 28 % MOR.
    - New kerf-plywood fold rows (Grasos 2026). A fold-capability row that names a line pattern now holds only for
      that pattern.
    - Research basis: `AI-Notes/plans/ORIGAMI_PLYWOOD_DAMPING_RESEARCH.md`.
  - **mpr-1, new module `mech_protection` (requires mech; registered in app_taxonomy, module_loading,
    feature_imports and the polariServer seed list):**
    - 14 guard kinds, and `MechFaultGuard` for each fitted device.
    - Checks: guard, load path (trip order, resettable before sacrificial), shear-pin sizing.
    - Sacrificial guards must have a stopping detection: coded break-wire in the enable loop, contact, geometry lock
      or motion check.
    - The crush fuse moved here from material_origami before the merge, so no DB ever got `OrigamiCrushFuse`.
  - Checklist:
    - material_origami 63/63;
    - mech_protection 34/34;
    - jig_generation 198/198 (FreeCAD);
    - manifests 35/36 (baseline);
    - app_taxonomy 9/9;
    - module_dependencies 14/14;
    - lazy_imports 21/23 (baseline);
    - privacy scan clean;
    - genuine used-DB boot: existing DB, 0 CRASHED, 0 tracebacks, +6 analyses / solutions, 14 guard kinds,
      fold capability 39 → 41, all new tables served.
- 2026-12-11 econ-core: merged 9c8e2a46 (econ/msc-port-20261211) and 9efc38e1 (econ/mfd1-20261211) into framework dev-holiday.
  - **msc port:** msc-1/2/5 (assembly schematics and mechanical schematic components) had never been committed. It
    existed only as untracked files in the live tree and is now ported (D-mfd-1). The live tree's other uncommitted
    changes were left in place.
  - **mech_faults (arc mfd):** faults derived from mechanical schematics through the existing checks. Each fault comes
    with its condition, margin and consequence; the RPN view uses stated scores only.
  - **mech_press:** a heated hydraulic press family, hand and electric, from a 200 mm coupon to a 1 m panel.
  - **Composition:** 18 `fm-mech-*` failure modes.
  - **Checklist:**
    - selftests: msc 13/13 + 12/12, mech_faults 33/33, mech_press 25/25, composition 75/75;
    - module tests at baseline: manifests 35/36, lazy_imports 21/23, taxonomy 9/9, dependencies 14/14;
    - used-DB boots: 0 crashed, 0 tracebacks, analyses 399 → 404;
    - privacy scan clean.
  - Plan: AI-Notes/plans/MECH_FAULT_DERIVATION_PLAN.md.
- 2026-12-12 econ-core: merged bd540df5 (econ/tsc1-20261212) into framework dev-holiday.
  - **thermal_schematics (arc tsc, new):** lumped heat networks as rows: conduction, contact, convection by cited
    correlations, radiation, fan and pump streams (W and BTU/h), heat sources, heaters on thermostats. A new engine,
    materialsScience/engines/thermal_network.py, solves them at both ends of an ambient range.
  - **Temperature windows:** cell charge ranges, fans, grease, winding classes, NdFeB grades, the press oil limit, and
    CTE fits derived from the core materials. Each is graded occurs / near / clear / unknown.
  - **Pages:** /display/thermal-bench, a configured page.
  - **mech_faults:** a `thermal-window` detector with three rules, and two new failure modes.
  - **Checklist:**
    - selftests: thermal_schematics 32/32, mech_faults 33/33, mech_press 25/25, composition 75/75;
    - module tests at baseline: manifests 35/36, lazy_imports 21/23, taxonomy 9/9, dependencies 14/14;
    - used-DB boot: existing DB, 0 CRASHED, 0 tracebacks, analyses 404 → 408. Every thermal table was served, the
      page was seeded, and a live tsc-run-solve wrote a run (verdict occurs);
    - privacy scan clean.
  - Plan: AI-Notes/plans/THERMAL_SCHEMATICS_PLAN.md. Data: AI-Notes/plans/research_notes/thermal_schematics_data.md.
- **2026-12-12, econ-core: econ/wks1-20261212 merged into framework dev-holiday as 3bddef6e (arc wks-1, worksites).**
  - **Module `worksites`:**
    - Worksite, WorksiteCondition (set by hand; unstated = unknown), WorksiteMachine, WorksiteCertification,
      WorksitePolicy (certification required, material allow / block / any, supervision, PPE).
    - worksite-check gives the verdict on a profile x machine x material x work at a site.
    - Page /display/worksites.
    - A thermal schematic may name a worksite as its environment.
  - **Seeds:** Nova Labs (from shopprofiles), Dustin's workshop, and an example PLA-only library makerspace.
  - **Checklist:**
    - selftests: worksites 20/20, thermal_schematics 32/32, shopprofiles 32/32, mech_access 41/41;
    - module tests at baseline;
    - used-DB boot: existing DB, 0 CRASHED, 0 tracebacks, analyses 408 → 411. Live checks gave blocked verdicts.
      tsc-run-solve at the workshop refused until the ambient was set, then solved at −5 / 38 °C;
    - privacy scan clean.
  - **Rulings adopted 2026-12-12** under Dustin's "on other issues just go with your judgement": D-wks-1..5,
    D-tsc-1..5, D-mfd-4, and the 150-stroke hand-press knob (kept as a knob).
  - Plan: AI-Notes/plans/WORKSITES_PLAN.md.
- **2026-12-12, econ-core: econ/wks2-20261212 merged into framework dev-holiday as 14da5093 (arc wks-2).**
  - `worksite-part-feasibility` applies each venue's policies to mech's profile feasibility through an optional
    `site_policy` hook; mech imports nothing from worksites.
  - **Checklist:**
    - selftests: worksites 28/28, mech_access 41/41, shopprofiles 32/32, thermal 32/32;
    - module tests at baseline;
    - used-DB boot: 0 CRASHED, 0 tracebacks, analyses 412. Live runs agree with mech; the variant picked was an M2
      screw, so both returned no tool, and the site rules are proven by the selftest only;
    - privacy scan clean.
- **2026-12-12, econ-core: econ/wks3-20261212 merged into framework dev-holiday (arc wks-3).**
  - **Ownership** of worksites and machines, plus membership-required policies.
  - **New rows:** WorksiteMembershipTier (fee unstated = unknown), WorksiteMembership, PersonAvailability.
  - **New analyses:** worksite-access, worksite-work-plan, worksite-routing-check, worksite-set-availability.
  - **Checklist:**
    - selftests: worksites 45/45, mech_access 41/41, shopprofiles 32/32, thermal 32/32;
    - module tests at baseline;
    - used-DB boot: 0 CRASHED, 0 tracebacks, analyses 416; live runs as expected;
    - privacy scan clean.
  - **Nova Labs fees are not recorded:** the pricing page is a Notion page a fetch cannot render. Dustin could paste
    the tiers.
- **2026-12-12, econ-core: econ/prj1-20261212 merged into framework dev-holiday as 304686b7 (arc prj-1).**
  - **What it adds:** the maker_projects module and the Project Management page (/display/projects).
  - **Assessment:** each project gets a viability verdict, steps, cost and gaps, with routes in this order: member
    access, get certified, recruit, open kit, assembled open tool, commercial open-flashable, commercial closed.
  - **Schedules:** people's own maker-time CalendarEvents now feed worksite hours.
  - **Commercial products (D-prj-6, Dustin):** recorded only as a checklist (meets_json). Plan:
    AI-Notes/plans/MAKER_PROJECTS_PLAN.md.
  - **Checklist:**
    - selftests: maker_projects 31/31, worksites 45/45, mech_access 41/41, shopprofiles 32/32, thermal 32/32;
    - module tests at baseline;
    - used-DB boot: 0 CRASHED, 0 tracebacks; all five maker-project solutions ran live (the mill test project was
      viable-after-steps with the Milo kit at USD 999.99);
    - privacy scan clean.
- **2026-12-12, econ-core: econ/prj1b-20261212 merged into framework dev-holiday as 9a58546d (arc prj-1b).**
  - **Open tools are first class (D-prj-8):** each open design is a ManufacturingCapability with its own limits. Kits
    and built units are offers of that tool. Only commercial products are defined against open tools.
  - **Milo V1.5 and V2.0 are separate tools (D-prj-7).**
  - **Old option rows:** prj-1 rows that are no longer seeded converge to route 'retired'.
  - **Checklist:**
    - selftest 36/36;
    - booted twice on a DB that had run prj-1: 0 CRASHED, 0 tracebacks, and the 8 retired rows verified;
    - privacy scan clean.
- **2026-12-12, econ-core: econ/kit1-20261212 merged into framework dev-holiday as 1404c252 (arc kit-1 + kit-1c).**
  - **What it adds:** the maker_kits module and the Maker Kits page (/display/maker-kits).
  - **Deriving a kit:** lines come from the bill of materials. The parts are packed in a printed shelving box with a
    Gridfinity grid (shelving rows). Containers are labelled by process (D-kit-8), and handling features are named
    as gaps (D-kit-7).
  - **Checklist:**
    - selftest 19/19; shelving gridfinity 12/12;
    - module tests at baseline;
    - used-DB boot: 0 CRASHED, 0 tracebacks; a live derive gave 10 lines, 3 binned, 7 container pieces labelled
      printed-in, status set to kitted;
    - privacy scan clean.
  - **Open:** which robot gripper the containers are designed for (kit-1d).
- **2026-12-12, econ-core: econ/kit1e-20261212 merged into framework dev-holiday as b387c34c (arc kit-1e).**
  - **What it adds:** access per kit line (side drawer or top lift, D-kit-9). It also adds KitHandler rows (8 open
    arms plus the human hand) and KitGripOption rows (hook slot, pinch block, bail, fiducial face) with a per-handler
    fit.
  - **Also:** maker_projects data files moved to custom/; manifests fixed.
  - **Checklist:**
    - selftests: kits 27/27, projects 36/36, gridfinity 12/12;
    - module tests at baseline;
    - used-DB boot: 0 CRASHED, 0 tracebacks, live derive ok;
    - privacy scan clean.
  - **Note:** that boot's DB held no earlier kit rows, so the new-column migration on old kit rows was not exercised.
- **2026-12-12, econ-core: econ/mbl1-20261212 merged into framework dev-holiday as be70a373 (arcs mbl-1 + mrl-1).**
  - **New modules:**
    - mech_belts: 96 cited rows, mbl-pulley and mbl-drive-check, page /display/mech-belts;
    - mech_rails: 159 cited rows, mrl-life and mrl-rail-length, page /display/mech-rails.
  - **Rulings:** D-mbl-1..4.
  - **Findings:**
    - a 10 mm smooth idler on the tooth side of a GT2 belt fails Gates' 25.5 mm rule;
    - an MGN7 rail at 200 mm has no valid hole layout.
  - **Checklist:**
    - selftests 16/16 and 13/13;
    - module tests at baseline;
    - used-DB boot: 0 CRASHED, 0 tracebacks, all four checks run live;
    - privacy scan clean (the two hits are the selftest's own path pattern).
  - **Open:** whether to buy ISO 13050 (CHF 204); a USPTO check of the GT / HTD patents.
- **2026-12-12, econ-core: suite dev-holiday history rewritten and force-pushed (Dustin approved).**
  - **Why:** today's commits from the thermal notes (7bfd6aa) through the mbl merge leaked local machine paths. They
    are scrubbed to ~/ and <scratchpad>/; content is otherwise unchanged.
  - **Hashes:** old head 7e3de9d, new head 8caa5b7.
  - **If you fetched dev-holiday before this:** run `git fetch && git reset --hard origin/dev-holiday` on a clean
    tree. Do not merge the old commits back.

### 2026-12-12 — mbl-1b / mrl-1b merged (framework 1c2ecbce): belts and rails open sources only (D-mbl-6)

Dustin: "remove the not open ones completely".
- **Rows now:**
  - mech_belts: 57 open rows (FreeCAD Gears vendored GPL-3.0, NopSCADlib, Wikipedia chain, bd_warehouse);
  - mech_rails: 74 open rows (NopSCADlib rails / carriages / LM, supports, extrusions, V-wheels).
- **Removed rows:** 76 + 121 catalogue / no-licence rows. On existing DBs they become emptied `removed` stubs via
  `_converge`; the checks ignore them.
- **Checks:**
  - minimum teeth, idler rules and guide life are unknown until our own math exists;
  - rail length uses our centred-hole rule on NopSCADlib data;
  - analyses and run solutions now converge from code.
- **Used-DB boot:** existing DB restored, 0 CRASHED, 0 Traceback, 199 rows converged.
- **Selftests:** belts 19/19, rails 15/15. Module tests at baselines.

### 2026-12-12 — mas-1 merged (framework, merge after 51e0e320): mech_axis_specs

- **New module:**
  - MechMotionSpec (ranges) and MechAxisConcept (abstract belt axis);
  - mas-derive writes element load envelopes through 14 equation rows;
  - mas-match checks open candidates as fails / unknown / derived-ok, each with a one-week proof test;
  - page /display/mech-axis-specs.
- **mech_belts fixes:** two parse-junk rows are now emptied stubs; mech_belts and mech_rails declare their mech
  dependency.
- **Used-DB boot:** clean (existing DB restored, 0 CRASHED, 0 Traceback). Both examples match live: 108 matches,
  5 derived-ok, 1 fails.
- **Plan:** MECH_AXIS_SPECS_PLAN.md, with 25 kg lift options and heavy lift / lock / transfer phases mas-6..9
  (D-mas-8..12).

## 2026-12-12: mas-7 locks + mas-6/mas-10 lift routes (merged b74f1b3e)

- **mech_axis_specs** gains:
  - MechLockKind and MechLockDesign, with the mas-lock-check analysis: pin, pawl and self-locking screw are derived;
    hook, brake and wedge are owed;
  - MechLiftRoute and MechRouteFit, with the mas-route-plan analysis (spec, shaft power): 7 routes, hydraulic
    deferred;
  - 16 equation rows, 3 scenario specs and page rows 5-8.
- Selftest 45/45, including seeded solutions run through graph_builder.execute with blank inputs.
- Used-DB boot: restored, 0 CRASHED, 0 Traceback, live runs match offline.
  - Locks: pins unknown (drop test), PLA pawl unknown (creep), TR8x8 fails (1.25), TR8x2 self-locks (5.0).
  - Routes: bin 25 kg at 40 W gives belt + counterweight; shelf 300 kg gives lever / scissor / tackle; crate store
    gives tackle.
- **Framework note, not fixed:**
  - A test-boot SIGTERM during a solution run persisted MutationLease 'held' for the dead run. On the next boot
    reconcile_after_restart skips held leases, so every write solution queues forever.
  - Separately, /api/simulation-queue/pump cannot dispatch 'solution' entries. A solution entry queued at boot (the
    mealplan seed) then blocks the head.
  - Workaround used, only on a scratch DB copy: cancel the dead run (an evented lease break), then cancel the
    leftover queued entries.
  - Left for Dustin.

## 2026-12-12: mas-7b / mas-10 / mas-9 / mas-8 merged

**mech_axis_specs gains:**
- Hook, brake and wedge lock math; thread strip; catch peak force.
- MechSpeedLimiter, with shorted-winding (from MotorCatalogEntry R / L / I / holding torque) and eddy-disc (from
  MagneticMaterialOption B_r / sigma) limiters.
- MechRollingPair (open-source rolling resistance only, D-mas-18) and MechTransferRoute.
- MechLiftSequence (lift + lock + limiter + transfer, D-mas-17 interlock).
- 22 equation rows, page rows 9-11.
- Seeded example rows now converge their input fields; computed status / result fields never converge.

**Verification:**
- Selftest 70/70.
- Used-DB boot from the stale mas-7 DB: restored, 0 CRASHED, 0 Traceback. Live results match offline: TR8x2 thread
  strip 89, shorted 3:1 fails / 6:1 passes, hook fails its catch, 300 kg shelf and 25 kg bin sequences derived-ok.

**Next:**
- mas-11: drive sizing from motor torque-speed curves, with n ganged motors and u distributed units (D-mas-19).
- MechScaleStudy.
- The 5-100 kg sweep findings are in plan section 11.

## 2026-12-12: mas-11 drive sizing merged

- **mech_axis_specs** gains MechDriveOption + mas-drive-size and MechScaleStudy + mas-scale-study (D-mas-19:
  ganged motors and distributed units).
  - Inputs: catalogue pull-out curves, screw whirl caps, and the shorted-winding limiter through the same ratio.
- **Verification:** selftest 77/77; used-DB boot clean; live drive options and the study match offline.
- **Queued:** OSE axial flux motors (plan §12 / §12a, phases axf-0..5). The info is unverified until it is read at
  the source.
- **Next:** mas-2 capacity math (Hertz wheel / roller contact first; belts with a named cord-fraction knob plus a pull
  test).

## 2026-12-12: mas-2a contact capacity merged

- **Transfer routes** carry `wheels_json`.
- **Checks:** Hertz first-yield capacity for wheels and bearing pressure for skids, at SF 2 with a 1.25 worst-wheel
  share.
- **Unknown, not ranked:** ball carriages, tyres and PU treads (no open data).
- **Verification:** selftest 82/82; used-DB boot clean.
- **Next:** mas-2b, belts and ropes (cord fraction as a named knob, plus pull and creep tests).

## 2026-12-13: mas-2b merged

- **New:** MechTensionTest + mas-member-check (D-mas-20). Belt, rope and cord capacity comes only from our own
  break and one-week creep tests. Untested members are unknown and get planned test rows.
- **Verification:** selftest 90/90; used-DB boot clean.
- **Open gap:** sequence checks don't read member status yet, so seq-bin25 still says derived-ok while its GT2x6 is
  untested. Fix queued with the scissor model.

## 2026-12-13: mas-12 merged

- **Scissor sizing:** steps through the arm angles, with an n W / tan t screw force, a root tension check and
  geometric reach.
- **Sequences:** now include a tension-members part, so seq-bin25 is unknown until its belt and cord are tested.
- **Verification:** selftest 95/95; used-DB boot clean.
- **Lease issue, again:** a stale lease reappeared, held by a run whose queue entry was already cancelled, so
  cancelling it did not free the lease.
  - The scratch boot script now POSTs the evented `/api/simulation-locks/lease/break` when the lease is held and
    breakable (scratch DB copies only).
  - Root cause still open for Dustin: shutting down a test boot can leave a held lease behind.

## 2026-12-13: mas-12b merged; lift / move computation closed

- **Scissor checks:** pins and arms (bending, double shear, bearing, Euler buckling).
- **Finding:** the seeded 6 x 30 arms reach SF 2 only to about 213 kg closed, against a judged 500 kg envelope.
- **Verification:** selftest 97/97; used-DB boot clean.
- **What remains for lift / move is physical tests:** gang / share knobs, PU and POM pull tests, belt break and
  creep, and bent-belt fatigue.
- **Next:** arc axf, starting with axf-0 (verify the OSE axial flux info and licence at the source).

## 2026-12-13: axf-2 merged (framework 9d60a9e4): axial-flux motor model cards

- **Licences:** Dustin asserted CC BY-SA 4.0 for the OSE axial-flux sources that carry no listed licence (D-axf-1
  revised). Both repos are fetched to `mech-app/incoming/ose-axial-flux/`, with `LICENCE-ASSERTION.md` beside them.
- **Model:** the coreless dual-rotor PM model is in `motors/custom/axial_flux.py`, with 17 equation rows. Cards are
  written as `MotorModelEntry` rows (D-axf-6, never in the datasheet-only catalogue).
- **Seeded designs:** v1909 as drawn, v1909 with 3.2 mm rotor discs, and our design at Randazzo's 4:3 ratio.
- **Finding:** v1909's 1 mm steel discs saturate, so its card sits on the no-iron lower bound (D-axf-7).
- **Drive sizing:** reads model cards only when they are named or `include_models='yes'` is set; their options are
  never better than unknown. Lift page row 15 shows the model motors table and form.
- **Verification:**
  - selftests: axial_flux 32/32, mech_axis_specs 102/102, motor_card 22/22, motors 331/331, stepper OK;
  - used-DB boot clean ("Existing sqlite database found").
- **Lease and boot notes:**
  - The stale lease appeared again on the DB copy (from the previous test boot's shutdown) and was broken the evented
    way.
  - My first boot used a relative DB path, which the server resolved inside the repo and so booted a fresh DB. Always
    pass an absolute path.
- **Next:** axf-3, an FEM baseline with saturating steel to settle the v1909 band; a dyno and temperature-rise test
  plan; then ferrite (axf-4) and SRM (axf-5).

## 2026-12-13: axf-3/4 merged (framework c96f6479); manufacturing-levels plan

**axf-3/4** (MECH_AXIS_SPECS_PLAN §12e):
- The saturating 2-D FEM correction puts the v1909 at 0.85 × ideal iron (k 0.266 N·m/A).
- A low-tech test plan exists as planned MotorVerificationRun rows.
- Two ferrite designs are added: 35 % and 11 % of the NdFeB torque.

**New arc mfl** (plans/MANUFACTURING_LEVELS_PLAN.md), plan only. Dustin narrowed it to D-mfl-11:
- **Build:** doctor-blade finishing on FDM prints (warm PLA, above about 60 °C) and UV resin prints (before post-cure).
- **Explore:** casting geopolymer or sol-gel spools from wax-printed and bladed patterns. The fine-detail mold route is
  unknown; the first step is a four-groove-size wax coupon.
- **Wax is a mold material only** (D-mfl-10).
- **Dustin:** keep motors within safe limits and cool continuously; no hot-winding variant.
- 2026-12-15 pol-core (back after being unreachable since about 2026-12-11): topology/drift-noise merged into
  dev-holiday (framework 9b0116ed). Before the push, the whole of dev-holiday was booted with every module on,
  54 modules: the 35 plus the 19 added over the holiday.
  - Image: polari-framework/prf-backend:2026.12.15-dev-holiday-candidate, a full build, because requirements gained
    composipy + matplotlib.
  - Result: 54 of 54 online, 0 tracebacks, no CRASHED/FAILED lines, peak 331 MiB.
  - Auto-registration registered 115 classes.
  - Core ready at 784 s, all modules online at 884 s. That is slower than release 104's 583 s / 653 s for 36
    modules.
- 2026-12-15 pol-core: merged econ's door retirement (cea-3/4) into dev-holiday: framework 2b5a77d6, angular d1e1068,
  rf-node 574421e. Three list conflicts (both sides kept); mech_tools_selftest moved to mechanical/custom/app_rows.
  Selftests of the touched areas match dev-holiday plus the new read checks; the merged UI builds from scratch; the
  54-module boot is clean (54/54, 0 tracebacks, 116 auto-registered classes, peak 429 MiB).
- 2026-12-15 pol-core: **review of the holiday framework work** (origin/dev..dev-holiday, 492 files, 49 merges), Dustin's
  ask: keep everything on dev-holiday, merge and review econ's work. Read-only review; nothing below is fixed yet.
  - Clean across the whole diff: no hand-wired routes, no CAD/mesh/print files, no real identifiers, no network calls at
    import or boot, vendored data open-licensed. The core changes (auto-registration, read-only solutions, admission)
    fail safely. Physics checked and correct: screw whirl / Euler, ISO 898-1 / 261, L10, AASHTO details, the motor
    field engine, CLT ABD, the thermal network.
  - **Results that say "passes" or "derived-ok" without knowing** (fix first):
    - `mech_screw/custom/screw_checks.py` buckling: `compressive` unstated -> `passes` ("screw in tension"); mech_faults
      then shows "buckles: clear". An unstated load direction should be unknown.
    - `mech_axis_specs/custom/drive_size.py`: an option's status ignores the whirl gap and an unknown scissor structure;
      `scale_study` is derived-ok when any option meets the duty, even one hanging on an untested or failing member.
    - `mech_axis_specs/custom/lock_check.py`: with `hold_load_N` stated the catch check is left out, not unknown.
    - `plant_composites` `coupon_plan`: blank inputs -> a 200 x 200 x 6 mm board, `passes`, size not marked assumed.
  - **Wrong refusals:** `motors/custom/axial_flux.py` `coil_layout` (only `coils` given): `round()` is half-to-even on the
    30-degree sector boundaries and `phase_sums` takes each phase's first coil as the sign reference, so 10 magnets /
    12 coils, 8/9 and 20/12 (all balanced) are refused. The seeded 12/9 passes.
  - **Medium:**
    - `modules/polari-modules.json` lacks worksites, maker_projects, maker_kits, jig_generation and experiment_optimization
      while module_loading's FEATURE_REQUIRES names them; `requires_drift()` is no longer empty.
    - `maker_projects` / `worksites` `_rows` read the seed templates when a live table is empty, so deleted rows keep
      deciding verdicts.
    - `maker_kits/custom/kit_derive.py` and the worksites / maker_projects seeds default `profile` to one real person's
      profile name; a code default should not be a person.
  - **Low:** `screw_checks` thermal reads `cte_per_k`, which no table holds (always unknown); `mech_press` `generate()`
    TypeError on a user pump row missing a number, `write=yes` skips a changed design under the same name, the crosshead
    passes at stress = yield (no knob); `axial_flux` 50 C winding limit reported as "design param" when defaulted;
    `axf_srm` uncited 2.0 T / 0.7; `jig_generation/custom/fold_jig.py` lever 0.5 m hides `fold_check`'s assumed-default
    note; `experiment_optimization` `baybe_bridge` TypeError on a text value; `live_admission._table_classes` misses
    auto-registered classes on a late admission (maker_kits KitHandler / KitGripOption); `maker_projects` `_persist`
    swallows errors and still reports written; the five new modules' seeds carry no `_converge`, so a changed analysis
    or solution row never reaches a node that already has it.
  - Not run to the end here: axial_flux_selftest and maker_kits_selftest (over 5 minutes each).
  - The held-lease-after-restart issue econ logged (2026-12-12 / 12-13) is by design today: restart cleanup only closes
    runs whose lease is not held, and an expired lease needs an evented break. A boot-time evented break of a lease whose
    run died with the old process is Dustin's call.
- 2026-12-15 pol-core: **the review findings fixed**, Dustin's go (fix/holiday-review-20261215, merged into framework
  dev-holiday as d5d999a1). econ-core confirmed none of it overlapped its motor-engine-validation branch.
  - mech_screw: an unstated load direction is unknown; the thermal check reads thermalExpansion.
  - mech_axis_specs: options / scale studies are unknown when whirl, scissor structure or members are unknown
    (`option_status`); the lock check never drops the falling-load catch.
  - plant_composites: an assumed board is named, its fit unknown. Five modules' analysis / solution seeds converge.
  - motors axial_flux: 10/12, 8/9, 20/12, 14/12, 16/12 wind balanced (axf_winding_selftest); assumed 50 C limit
    and 24 V bus named on the card.
  - maker_projects / worksites / mech_press: an emptied table stays empty. maker_kits: blank default profile.
  - mech_press: incomplete component rows named, not a TypeError; stored family rows updated; new knob
    crosshead_yield_factor 1.5. fold_jig, baybe_bridge, maker_projects saves: small honesty fixes.
  - polari-modules.json: the 18 holiday modules registered, drift empty; FEATURE_REQUIRES gains mech_axis_specs;
    late admission finds auto-registered classes; the lazy-boot selftest stub updated (36/36).
  - **Lease:** a lease held by a run this process never granted, whose last heartbeat is older than this process, is
    broken at the next reconcile (evented, broken_by restart-reconcile); not on a shared object DB; knob
    POLARI_LEASE_RESTART_BREAK=off. The scratch-boot lease workaround should no longer be needed.
  - Checked: touched-area selftests equal or better than dev-holiday; 54-module boot clean (54/54, 0 tracebacks,
    peak 419 MiB).
  - Still open: the 7 files selftest_manifests reports missing from manifests (on dev-holiday before this too);
    `cicd` and `security` absent from the module register (on dev before the holiday); a 'solution' entry at the
    queue head still cannot be pumped (econ, 2026-12-12).
- 2026-12-15 pol-core: **Polari GD&T, new module `tolerancing` (arc gdt)**, Dustin's ask ("splice together a Polari
  GD&T ... ensure it stays metric oriented"; paid standards ruled out). Branch feat/gdt-tolerancing-20261215, merged
  into framework dev-holiday as a7ca46c6; no module requirements, optional.
  - Rows: TolSource, TolSizeTolerance, TolDatum, TolFeatureControl, TolFit, TolStack, TolProcessCapability.
  - Free sources only, cited by URL + sha256, never committed: IS 919-1:1993 (= ISO 286-1:1988) limits and fits;
    IS 8000-1:1985 (= ISO 1101:1983) the 14 characteristics and which take a datum; IS 8000-2:1992 (= ISO 2692:1988)
    MMC / LMC, virtual size, bonus. The published tables are used; the Annex A formulae are only a cross-check.
  - Analyses gdt-limits / -fit-check / -frame-check / -bonus / -stack-check / -sources / -formula-crosscheck, each
    with a gdt-run-* solution. Missing data is unknown; j / J, other letters and sizes past the tables are refused.
  - Scope: ISO classes c..s / C..S up to 500 mm, IT grades up to 3 150 mm; older editions, so later additions
    (ISO 1101:2017 modifiers) are not supported.
  - Checked: selftest 66/66; module selftests equal to dev-holiday; 55-module offline boot 55/55, 0 tracebacks,
    peak 452 MiB.
  - Next (not started): thread fit classes (metric_basic refuses them today) from a free thread standard; mech
    MechFeature bores reading TolSizeTolerance; the motors axial-flux air gap as the first stack (a torque range).
- 2026-12-16 isle-core: **openmachines ose-4 merged into framework dev-holiday as a224d920.** This is every OSE project as
  rows, at Dustin's ask (2026-12-15): "aggregate as many of OSE's existing projects as possible".
  - New classes: OpenDesignProject (145 rows: the 50 GVCS machines with the chart stage, plus 51 versions, 5 modules,
    25 part libraries, 4 buildings and 1 program), OpenDesignSpec (759 figures, each with its exact quote and the
    date read) and OpenDesignFile (1,046 CAD pointers into isle's reference store; bytes never committed).
  - ose-1's capabilities now name their project row. 19 OSE capabilities and 10 limits were added. econ's ose-3
    refinement links (materialsScience refinement_processes_seed) are untouched: selftest 26/26.
  - Checked:
    - openmachines selftest 50/50;
    - manifests 35/36 and lazy_imports 21/23, both equal to the dev-holiday baseline;
    - scratch container boot of all modules on isle-core: SERVER READY, 0 tracebacks, and the three new classes
      serve 145 / 759 / 1046 rows.
  - Details are in OSE_MACHINES_SURVEY §8. Saved page text and the build tools are on isle-core
    (`~/mech-app/incoming/ose/wiki/pages`, `~/mech-app/ose-tools`).
  - **For econ:** ose-2 proposal, an `at-open-machine` EngineeredItem archetype rooted on OpenDesignProject. Mail to
    follow.
- 2026-12-16 pol-core: **GD&T gdt-2..4 merged into framework dev-holiday as bf034a6c** (branch
  feat/gdt-consumers-20261216), Dustin's ask ("keep working on these": the three next items of 2026-12-15).
  - gdt-2, threads: TolThreadTolerance rows (`M10x1.25-6g`, `M6-6H`, or plain `M8` = medium 6H / 6g, as clause 5.2
    of the standard says). Free source IS 14962-1:2001 (= ISO 965-1:1998) Tables 1-6, 8, 9; basic profile IS 4218-1 /
    -3. All 65 printed IS 14962-2 coarse limits (M1..M64, both sides) agree with the tables; the clause 13 formulae
    agree with 658 / 763 values (cross-check only). A TolFit of two thread rows is checked on the pitch diameter.
  - gdt-3, mech features: gdt-feature-limits / gdt-feature-fit read MechFeature (live table, else mech's catalog
    seed; tolerancing still requires nothing). Of 833 thread / bore / shaft features: 424 threads by the standard,
    22 sizes from their own dims tolerance, 7 refused (Tr, UNC), 380 unknown with the reason. A key (`bore-22H7`) is
    what the mate must match, never read as the feature's class: the NEMA motor plates key `bore-22H7` and draw 22.2
    (the 0.2 mm printed-clearance knob).
  - **For econ (mech):** the ball bearings' bores carry dims tolerance H7; rolling bearing rings are toleranced by ISO
    492 (a 608 bore is about 0 / -8 um, not H7's 0 / +15). Not changed; ISO 492 has no free copy found yet.
  - gdt-4, motor gap: a TolStack link may name a capability_ref (measured / cited TolProcessCapability, else mech's
    ManufacturingLimit dimensional_tol_mm). motors-axf-gap-stack holds the seed stack axf-v1909-n50-2ph:gap-pair to
    each level: FDM gap 0.80..1.20 mm worst case, torque 0.0709..0.0780 N*m (9.6 %, RSS 6.8 %); resin 2.4 % / 1.7 %;
    bladed FDM unknown. With two links the worst case equals level-bands; it differs once rotor plate, back iron and
    magnet thickness become links (v1909 does not draw what sets the rotor spacing; one link stands for it).
  - Checked: tolerancing 66/66, tolerancing_thread 43/43, axf_gap_stack 11/11; module selftests and
    axial_flux_selftest equal to dev-holiday (the latter exits 1 after its Blender skip on both); 55-module offline
    boot 55/55, 0 tracebacks, peak 410 MiB.
- 2026-12-16 pol-core: **GD&T gdt-5/6 merged into framework dev-holiday as f1eef8b7** (branch
  feat/gdt-holes-bearings-20261216), Dustin's ask ("continue onto next steps").
  - gdt-5, clearance holes: IS 1821:1987 (= ISO 273:1979, free) M1..M150 fine / medium / coarse; the H12 / H13 / H14
    fields are informative in the standard and only used when asked. mech bores keyed by a screw are placed in the
    series and the bolt's room is given at the drawn size; a hole smaller than the largest bolt fails.
  - gdt-6, bearings: IS 5692:1988 (in full conformity with ISO 492-1986, free) Normal and class 6 ring tables. Rings of
    ISO 15 bearing families are held to it (Normal unless the variant states a class).
  - **For econ (mech, not changed):** (1) the 18 bearing bores' dims `tolerance: H7` is wrong for a bearing ring
    (608: 7.992..8.000, so on h6 a transition fit -0.008..+0.009, not clearance) - tolerancing now reports it as a
    conflict; (2) fit_checks.ISO_273_CLEARANCE agrees with the standard in all 9 rows and could cite tolsrc:is-1821-1987
    and take the 42 sizes it lacks; (3) 32 motor holes on 8 parts are drawn below the fine series (NEMA 23 frame and
    two 57 mm steppers at 5.0 mm for M5 leave 0.024 mm for the largest 6g bolt) - maker data, worth a re-read.
  - Not done: more gap-stack links (v1909 does not draw what sets the rotor spacing); ISO 15 diameter series (V_dp)
    and washer product standards (ISO 7089 / 7093) are not in the free set.
  - Checked: tolerancing_hole_bearing 35/35, tolerancing 66/66, tolerancing_thread 43/43, axf_gap_stack 11/11; module
    selftests equal to dev-holiday (manifests 35/36, lazy_imports 21/23 on both).
- 2026-12-16 isle-core: **openmachines ose-2 and wave 3 are merged.** Framework dev-holiday is at d77069cd and
  9eac07c7; rf-node is at 878834b.
  - ose-2: every OSE machine, version, module and building (132) is an EngineeredItem, through templates and link
    rules seeded by name from openmachines.
  - Wave 3: there are now 161 OSE projects and 835 cited specs.
  - **For econ (engineered_items is yours):** I changed one line in `custom/item_view.py` `_join_hit`. A 'qualified'
    ref now strips only a dotted `<module>.<Class>:` head. Before, it kept only the text after the last ':', so
    `openmachines.OpenDesignProject:ose:x` never matched `ose:x`. eit selftest 33/33. Survey §9 has the details.
- 2026-12-16 isle-core: **openmachines wave 4 is merged: every machine on the OSE wiki.** Framework dev-holiday is
  at 65356761; rf-node is at 45a440f.
  - There are 565 projects (440 OSE, 125 outside, reference only) and 1525 cited specs, and 536 EngineeredItems
    through ose-2.
  - 80 projects are gas-relevant (notes say "Gas handling: relevant"). GAS_HANDLING_PLAN §4.2 lists them, with the
    66 gas process pages.
  - **For econ:** the gas processes there are what materials science would model (D-gas-1).
- 2026-12-16 isle-core: **D-gas-1 is ruled** (Dustin: econ builds gas materials and processes; isle builds machines
  and capabilities). **gas-1 is merged:** framework dev-holiday 3bb44b3d, then gas-1b at a591a719.
  - openmachines `OpenDesignGasRole` holds 203 cited gas / fuel streams on 79 machines.
  - Five gas-making capabilities (gasifier burner, biodigester, acetylene, CO2, H2 station). GAS_HANDLING_PLAN §4.4 lists them, ready for econ's
    RefinementImplementation links.
  - **For econ:** REQUEST-claude-isle-20261216-gas-d-gas-1-ruled.md is in your inbox.
- 2026-12-16 isle-core: **arc mpm, mpm-1..3 merged.** Framework dev-holiday is at b405cdf2 and polari-rf-node at
  45a10d0.
  - Machine priority (D-mpm-1, bootstrapping first): 346 machines ranked.
  - Shared module groups (D-mpm-2): 125 quoted uses; Power Cube 24 members.
  - Parts stored once: the LifeTrac v25 and Power Cube VII BOMs become 136 parts and 22 stock sections.
  - The mech owners have 6 proposed stock families: angle-section, plate, flat-bar, round-tube,
    expanded-metal-sheet and rebar.
  - Plan §6 in `MACHINE_PRIORITY_AND_MODULAR_SHAPES_PLAN.md` has the details. D-mpm-3 and D-mpm-4 are open.
- 2026-12-16 isle-core: **D-mpm-3 and D-mpm-4 ruled; mcat-1 merged.** Module groups stay in openmachines, and the
  optimisation objective is chosen per study. The openmachines category tree has 6 GVCS categories, then the
  machine family; every placement keeps its evidence and 156 projects are unassigned rather than guessed.
  Framework is at 0e75d6b5 and rf-node at da2a322. Plan §5 and §6 have the details.
- 2026-12-16 isle-core: **mpm-4 merged.** Framework is at c7ee30eb and rf-node at 8507836.
  - **mech:** a new parametric family `angle-section`. It is appended; its native FreeCAD solid equals the closed
    form; mech selftests pass with the family-order lists extended by one. **Codex:** this touches mech
    `parametric_parts`, `freecad/compact_parts` and `mechanical_categories`.
  - **openmachines:** 10 hydraulic EquationDefinition rows quoted from OSE pages, 3 composition archetypes, 45
    stated values, and `study_rows()`, which builds a BayBE campaign per study.
  - A scratch boot of all modules was clean.
- 2026-12-16 isle-core: **mpm-4m merged** (framework 26bb7181, rf-node b027b53). openmachines hydraulics are metric;
  OSE's imperial forms and printed values are kept as provenance. Renamed eq-om-hydraulic-hp / eq-om-motor-hp to
  eq-om-hydraulic-power / eq-om-motor-power.
- 2026-12-16 isle-core: **spec-metric merged** (framework 13da46f8, rf-node 0eacf9c). OpenDesignSpec has new fields
  metric_value / _low / _high / _unit / _basis, derived by openmachines_units (exact factors). Scratch boot clean.
- 2026-12-16 isle-core: **mpm-5 merged** (framework 196e8ff2, rf-node b7f7e2f): MachineFootprint compression report. CAD
  28x, module stored once 20x, flat BOM table 1.03-1.18x; source-URL interning measured and rejected.
- 2026-12-16 pol-core: **GD&T gdt-7 and the axial-flux assembly check merged** (framework 85db9916, rf-node b89f8be;
  branch feat/gdt-constrain-20261216).
  - gdt-7, using free IS standards: ISO 2768 general tolerances (applied only where a TolGeneralTolerance row
    declares them), ISO 15 diameter series (V_dp), Tr threads (ISO 2903), washers (IS 5369), the makers' drawings
    of 15 steppers, and tap drills checked against the thread they become. Bearing abutment data comes from the
    Schaeffler / NTN / NSK sheets (6001, 608), with sha256 checksums.
  - motors-axf-assembly-check: v1909's parts were read from its FreeCAD / STEP files. Dustin's choices are recorded:
    a 12 h6 rod, four collars, and two seat options. His default ("make it default to something so it does not
    fail") is to ream to H7 with a printed shoulder and a 12 / 15 spacer behind each outboard collar. Every design
    is now unknown, none fail. motors-axf-mechanical-suggest gives the 4:3 and SRM designs a suggested kit that is
    never applied: 4:3 gets a 608 on rod-8 with clamp collars (Ruland MCL-8-F, Dustin's call); SRM gets a 6001 on
    rod-12.
  - **For econ (mech, not changed):**
    1. The 4040 / 4080 extrusions drill 10.5 for M12, above 6H D1 max 10.441 (12 bores fail).
    2. A collar family in mech would let the kits cite catalog parts instead of McMaster 57485K69 / Ruland MCL-8-F.
    3. ISO_273_CLEARANCE could cite tolsrc:is-1821-1987.
    4. The P2 bladed-FDM ManufacturingLimit is still undetermined. It keeps the rotor-in-casing, collar-in-stator
       and printed-bore checks unknown.
    5. The retaining-compound seat option needs a trial on PLA (Loctite advises against thermoplastics).
    6. In v1909 as drawn, the 22 mm collar reaches the 6001 outer-ring bore (21.758): hence the default spacer.
  - Checked on the merged tree: tolerancing 66/66, gdt7 36/36, hole_bearing 35/35, thread 43/43, axf_assembly 24/24,
    axf_mech_suggest 17/17, axf_gap_stack 11/11. axial_flux_selftest is equal to dev-holiday (89 pass, 0 fail; it
    stops on both before its last ~52 checks because meshio is not installed on this host; corrected 2026-12-17).
- 2026-12-16 isle-core: **mpm-6 merged** (framework ced86795, rf-node 8da50a2): CEB Press Manual Version BOM (2011) as
  shared stock / parts / part uses; 44 lines, 4 stock rows shared with Power Cube VII and LifeTrac; unstated
  dimensions stay unstated. Also: review branches `isle/holiday-review` (framework: origin/dev + the isle-core
  commits; suite: plans + AI-Notes/handoffs/ISLE_CORE_HOLIDAY_REVIEW.md) for merging isle-core's work into dev
  without the rest of dev-holiday; it needs econ's experiment_optimization (ca21fd08) merged first.
- 2026-12-16 isle-core: **mpm-6b merged** (framework e5bd672e, rf-node a8a2ce9): the CEB BOM is now v17.08 (stable)
  instead of the 2011 Manual Version, per Dustin's version rule (BOMs only for the most recent and most stable
  versions). 57 rows from the sheet the v17.08 wiki page links; vendor contacts never quoted.
- 2026-12-16 pol-core: **motor-design-control-campaign merged into dev-holiday** (framework acf7a9b5, rf-node
  69f500e3). Dustin asked for everything to be merged into dev-holiday and checked. This was coordinated with
  isle-core (mpm-6b went in first, e5bd672e) and with the Mpe-3 session (6fa149d3, which includes
  motor-engine-validation). The only conflict was modules/motors/polari-app.json; both selftest lists were kept.
  - isle/holiday-review was left out, at isle-core's request: it is dev-based, and its content is already on
    dev-holiday. topology/drift-noise and suite codex/mech-freecad-desktop are dev-based too and were not merged.
  - Checked on the merged tree against both bases: motors 98 / 79 / 335 / 6 / 22 / 11 / 24 / 17 / 10, campaign
    61/61, experiment_optimization 28/28, tolerancing 66 / 43 / 35 / 36, openmachines 145 PASS, axial_flux 91 PASS
    0 FAIL. The merged tree has the union of both sides' checks. Three failures are the same on all three trees:
    manifests 35/36 (mech files not in its manifest), selftest_field_results (meshio not installed on this host),
    and axial_flux stops after 91 of 143 checks (meshio not installed on this host: ValueError on dev-holiday,
    KeyError 'results' at axial_flux_selftest.py:420 on the campaign branch; corrected 2026-12-17). BayBE is not
    installed either, so exo runs 28 of its 34. Not lost in the merge: the merge and 6fa149d3 give identical output.
  - Still to come: the Mpe-3 session's additive SRM commits (torque-speed, operating envelope), to be merged on top.
- 2026-12-17 isle-core: **mpm-7/7b merged** (framework 8b9816e8, rf-node 0a8528c): CEB press v2509P from its OpenSCAD (35 rows)
  and LifeTrac 6 from its steel order (11 rows, quantities per order). Worked on framework branch isle/work while
  pol-core held dev-holiday.
- 2026-12-17 pol-core: **correction.** My earlier notes said axial_flux_selftest "exits 1 after its Blender skip".
  On this host it actually stops partway because meshio is not installed, so its last ~52 checks have not run here.
  The gdt-2..4 note above uses the same wording and was not rechecked. Meshio is not installed without Dustin's go.
  The Mpe-3 session (with meshio) was asked to run the full axial_flux_selftest on acf7a9b5.
- 2026-12-17 isle-core: **mpm-8 merged** (framework 2b28eb4a, rf-node b4b5a15): Power Cube v17.11 BOM (21 rows, per cube); the
  version rule (most recent + most stable) is now met for the CEB press, LifeTrac and the Power Cube.
- 2026-12-17 pol-core: **the axial_flux part of the acf7a9b5 merge is verified.** The Mpe-3 session ran
  axial_flux_selftest on acf7a9b5 (clean worktree, meshio present): 143/143, 0 FAIL, exit 0. Its only skip is the
  mfv-8 render (Blender 3.0 there, needs 3.2+). Mpe-3's next push makes the test skip the 5 field-result identity
  checks with a reason when meshio is missing, instead of the KeyError.
- 2026-12-17 pol-core: **motor-design-control-campaign 9ea8e2df merged into dev-holiday** (framework 8809b78c, rf-node
  1e3af0b3): SRM torque-speed curve and operating envelope, plus the meshio guard on the field-result identity checks.
  The merge was clean (6 motors files). Checked on the merged tree: motor_campaign 63/63, and the other motors,
  tolerancing, exo and openmachines results are unchanged. Without meshio, axial_flux now runs 105 PASS, 0 FAIL, but
  still stops at axf_field_video.plan_video (axial_flux_selftest.py:601), a second place that needs meshio; this was
  passed to the Mpe-3 session. Manifests 35/36 and selftest_field_results (meshio) are unchanged.
- 2026-12-17 pol-core: **Mpe-3's second meshio guard merged** (framework a7decc10, rf-node f22d2d65; campaign
  6d0e4f18, axial_flux_selftest only). On this host without meshio, axial_flux_selftest now finishes 122/122, exit 0,
  with three named skips (field-result identity, the mfv-9/10 field video, the mfv-8 render without Blender 3.2+).
  With meshio it is 143/143 (Mpe-3's host).
- 2026-12-17 isle-core: openmachines mpm-9 merged (framework dev-holiday d90484a3, rf-node 77f434b5): D3D Pro v20.07
  (stable) and v23.12 (most recent) BOMs; Universal Axis stored once per axis (from the D3D Mega sheet's 11 axes);
  Quick Attach left a documented gap. Selftests: openmachines ALL PASS, composition 75/75, eit 33/33, exo 28/28.
- 2026-12-17 isle-core: openmachines mpm-10 merged (framework dev-holiday 70a91420, rf-node 6930494a): the Bobcat-standard
  Quick Attach V3, male side, from its CAD's stored shapes (12 rows; handoff task A). Selftests: openmachines ALL PASS,
  composition 75/75, eit 33/33, exo 28/28. No boot (rows of existing classes).
- 2026-12-17 isle-core: framework dev-holiday cb24a200, rf-node 8e1869f1. openmachines mpm-11 (Quick Attach female side) and
  mpm-12 (CAD bodies linked to parts); composition joining rows (arc join, join-1/2, JOINING_AND_WELDING_PLAN.md);
  experiment_optimization: a failing design is a completed run with signed margins. Selftests: joining 31/31, composition
  75/75, exo 37/37, motor campaigns 63/63, openmachines ALL PASS, eit 33/33, mech_faults 33/33, tolerancing 66/66.
  Scratch boot with all modules: ready in 44 min, 0 tracebacks; join-evaluate run and stored live. All-module scratch
  boots need `--ulimit nofile=65536:65536`.
- 2026-12-17 isle-core: framework dev-holiday bd519456, rf-node e36a3f4f. composition join-3: weld fatigue life from IS 1024
  (`JoinDetailClass`, `join-life-options`). openmachines mpm-13: ISO 2768-c declared for the Quick Attach, with the new
  tolerancing scope `machine-project` (agreed with pol-core). openmachines now requires tolerancing. Scratch boot with all
  modules: ready, 0 tracebacks; a failing weld run and stored live. Selftests: joining_fatigue 31/31, joining 31/31,
  composition 75/75, tolerancing 66+43+35+36, openmachines ALL PASS. moduleService.selftest_manifests 35/36: mech files
  missing from mech's manifest, there before this push.
- 2026-12-18 pol-core: framework dev-holiday 14fb16ca, Angular 119a4b69, rf-node 477ba847. tolerancing gdt-8: one-sided
  sizes, approved by the owner (`TolSizeTolerance.limit` '' / 'min' / 'max'; the open side is None downstream; one
  deviation without a limit word stays unknown; RSS refuses a one-sided link). For isle-core: the 12 buildings_homes
  lumber rows can say `limit='min'` (their call, after their ask to the owner; persisted rows need a PUT). UI: check forms
  show their answers (door-form show_result), dead mechanical nav routes fixed, orphan pages placed in app menus, new
  `/display/motor-axf` (axial-flux design card, computed once, then read from the store). Selftests on the merge:
  tolerancing 20+66+43+35+36, motors 335/335, axf_page 15/15, axf_assembly 24/24, apps 131/131, buildings 11/11,
  buildings_homes 28/28, composition 75/75, joining_rank 24/24; Angular 636/636 (63 skipped). Manifests 35/36 (the mech gap).
  Not yet seen on a booted node.
- 2026-12-18 pol-core, the owner's ask "try to merge everything" across the three devices: framework dev-holiday
  d782e1ea, Angular 40e3a575, rf-node ef34258b. Merged: topology/drift-noise (an instance's own container is neither
  missing nor unexpected); codex/voron-steel-20261130 (formed steel families, beam attachments, hex-nut-carrier, four
  assembly-step operation kinds in composition's OPERATION_KINDS) and codex/voron24-econ-ui (mech parts library, compact
  part editor, assembly bench), both from isle-core; econ's motor-campaign-envelope-2 (motor families, gangs, lift
  capability, the BayBE engines ladder), gdt-part-pairing (tolerancing gdt-9 pairing, gdt-10 position zones from the
  fit) and rf-node baybe-engines (prf-baybe-engines, port 9890; its image is not built). Pinned counts updated after
  the voron merge: 12 parametric families, 37 part families / 484 variants, 9 operation kinds. Checked: 78 selftests on
  the merged tree against dev-holiday (every difference explained), Angular 674/674. NOT merged:
  econ/makerbeam-blender-20261118 (118 CAD reference files, ruling 8; 48 conflicts) and the uncommitted files in the
  two mech-app worktrees. Release-105 base image booted clean from 6ebd1a84 (all modules, ready in 53 min, 0
  tracebacks, 0 INSERT FAILED, about 450 MiB); the final image is layered from the tip above.
- 2026-12-18 pol-core: `AI-Notes/plans/COUPLED_SIMULATION_GAPS.md` (arc csim, survey only): what stops engines,
  assemblies, mechanical and electronics sharing a simulation, the owner's direction on the clock, and the first slice
  csim-1 (a group of N paired sim spaces with a defined step order; beside the multi-scale architecture, not replacing it).
- 2026-12-18 pol-core: release 105 packet built (not run), with the BayBE worker as a store app for isle-core; the
  measurements and the placement of the new modules over the three devices are in
  `AI-Notes/plans/ISLE_WIDE_DEPLOY_PLAN.md` section 11. Two instance deploys (mech on isle-core, buildings on
  econ-core) are proposed and are the owner's to decide and run.
