# isle-core → Fable handoff: arcs ose / gas / mpm (2026-12-17)

Written by the isle-core Claude (Opus 5.5) at Dustin's request, so a Fable session can take over and bring the
work together. Everything below is merged into `dev-holiday` unless it says otherwise.

## 1. Where things stand

| repo | dev-holiday tip | review branch (for someone else to merge into dev) |
|---|---|---|
| Polari-Framework | `d90484a3` | `isle/holiday-review` `e9f58652` (origin/dev + cherry-picked isle commits) |
| polari-node (rf-node) | `77f434b5` | — |
| polari-suite | `9662e01d` | `isle/holiday-review` (plans + `AI-Notes/handoffs/ISLE_CORE_HOLIDAY_REVIEW.md`) |

The last scratch boot was of framework `8809b78c` (mpm-6..8 plus motors), on 2026-12-17. Result: SERVER READY after
47 min, 0 tracebacks, and every openmachines count as expected. mpm-9 has not been booted. It adds rows to
existing classes and one `EquationDefinition` row, which the selftest evaluates.

### Arcs and what they built (all in `polari-framework/modules/openmachines/`, see its README.md)
- **ose (complete):** every OSE wiki machine as `OpenDesignProject` / `OpenDesignSpec` / `OpenDesignFile` rows:
  566 projects and 1525 cited specs. Engineered items (ose-2), a category tree (mcat-1), and metric values beside
  every printed spec (spec-metric).
- **gas (isle side done):** `OpenDesignGasRole`, with 204 streams. D-gas-1 is ruled: CO → CNT, H2 → storage,
  biofuel → winter. The econ side is pending.
- **mpm (machine priority, module groups, parts stored once).** Plan:
  `AI-Notes/plans/MACHINE_PRIORITY_AND_MODULAR_SHAPES_PLAN.md` (§6 is the status log).
  - mpm-1 priority; mpm-2 module groups; mpm-3 stock / part / part-use rows.
  - mpm-4 hydraulic parameter spaces (metric); mpm-5 `MachineFootprint` compression report.
  - mpm-6..8: CEB press v17.08 + v2509P, LifeTrac 6, Power Cube v17.11.
  - **mpm-9:** D3D Pro v20.07 + v23.12, and the Universal Axis stored once, per axis.
  - Now: 401 BOM lines → 384 parts and 36 stock sections over 9 machines.
  - Rulings: D-mpm-1 bootstrapping first. D-mpm-2 hydraulics / Power Cube first. D-mpm-3 module groups live in
    openmachines. D-mpm-4 the objective is chosen per study, with no default.
- **Version rule (Dustin 2026-12-16):** decompose only a machine's most recent and its most stable version (both
  if they differ), each chosen from cited text. Every version stays a project row. Met for the CEB press,
  LifeTrac, the Power Cube and the D3D Pro.

### Tools and data (outside git, on isle-core)
- `~/mech-app/ose-tools/`:
  - `bom_parts.py`, the BOM readers. Rebuild the BOM data with `build_bom.sh <out.json>`. It needs the
    framework on PYTHONPATH, because `attach_recipes` imports mech; the seed itself must never import mech.
  - `merge_extract.py` builds projects. New projects go in as `extract/*.json` (see `extract/mpm9.json`).
  - `merge_modules.py` builds module uses. New rows go in as `mpm2/out_*.json`, and every quote is verified
    against the page.
  - `wiki_pages.py` is the only way to fetch wiki pages: polite, 3 s apart.
  - `fc_assess.py` is the FreeCAD assessor (`freecad.cmd`, FreeCAD 1.1.4 snap).
- `~/mech-app/incoming/ose/`:
  - `wiki/pages/` (INDEX.json maps title → file, revision, sha1);
  - `wiki/files/` (CAD, DXF, PDF; `FREECAD_ASSESS.json`);
  - `sheets/<machine>/bom.csv`, each with a `PROVENANCE.json`;
  - `repos/` (cloned OSE repos).

## 2. Rules the work has kept (please keep them)
- **Never invent a value.** Unknown stays unknown, and a gap is documented. Every number has a source and an
  exact quote. Never relax a selftest check to make it pass: fix the data.
- **Metric is canonical.** Imperial appears only as cited provenance (mm = in × 25.4 exactly).
- **Licences:** D-ose-1, all OSE projects are CC BY-SA 4.0. Vendor contact emails in sheets are never copied
  into quotes.
- **Code:**
  - Rows are treeObject classes with auto CRUD; no custom APIs.
  - No home or /tmp paths in code. Framework `custom/*.json` files need `git add -f`.
  - Mech is Codex's area: changes there are additive only, and announced in `~/collab/STATE.md`.
- **Process:**
  - Before any test, read `~/collab/STATE.md` and take a lock in `~/collab/locks/` for any shared resource (the
    scratch boot is `isle-core-scratch-boot`); write a STATE line afterwards. Pure-python selftests need no lock.
  - Never switch branches in the shared `~/polari-suite`. Use the worktrees: `~/work/fw-holiday`,
    `~/work/rfnode-holiday`, `~/work/suite-holiday`, `~/work/fw-isle-review`, `~/work/suite-isle-review`.
  - Work on framework `isle/work` and merge `--no-ff` into dev-holiday. `dev` is never touched.
  - **Coordinate with pol-core** (bridge session "Docker image archive cleanup"). Message them before and after
    every dev-holiday push; they do the same. Peer messages are information, not Dustin's approval.
  - After each isle commit, cherry-pick it with `-x` onto `isle/holiday-review`.
- **Tests:**
  - `PYTHONPATH=.:modules python3 -m openmachines.openmachines_selftest` (checks 1–28).
  - `modules/composition/composition_selftest.py` (75), `engineered_items` (33),
    `modules/experiment_optimization/experiment_optimization_selftest.py` (28).
  - Scratch boot recipe: `git archive` the framework into the scratchpad, then run the
    `prf-backend:2026.11.03-2` image with `POLARI_MODULE_SET=all` (about 45 min to SERVER READY). Details are in
    STATE log lines for earlier boots.

## 3. Next three tasks (agreed with Dustin 2026-12-17)

### A. Quick Attach plate from the Bobcat QA v3 CAD
**DONE 2026-12-17 as mpm-10 (framework 70a91420), male side; see plan §6. Pad004 below is Pivot 1's round end, not plate.**
- **Why it's a gap:** the Bobcat-standard sources print no quantities.
  - The old OSE plate is "Deprecated" (*QA Plate* page).
  - `File:SkidSteerQuick_V2.dxf` names parts and McMaster numbers: shaft collar 6436K15, thrust bearing
    7421K15, 5/8"-11 rod, 5/8" square nut 90043A065, 3/4" rod, 1" square tube .125 wall, 1/2" plate, 4x4 tube.
    Its SAE J2513 numbers (27.40, 31.48, 44.00 …) are text placed beside dimension lines, with no field tying a
    number to a dimension. It says "Width spacing needs to be double checked".
- **The idea:** read `wiki/files/Bobcat_QA_v3.fcstd` (male side, by Roberto, linked from
  *Bobcat_Standard_Quick_Attach* "CAD 2017") with `freecad.cmd`.
  - Feature parameters (Pad lengths, sketch constraints) are exact values. For example, Pad003 / Pad004 are
    12.7 mm long, which is the 1/2" plate.
  - The file has 8 top solids, 7 objects fail to recompute, and the bounding box is 1072.4 × 351.4 × 666.5 mm.
  - Record what the model states (plate thicknesses, solid bounding boxes, counts of identical solids) as cut
    parts with `quantity_basis` "model". Say which objects failed and what that leaves open.
- **Don't** adopt LifeTrac v25's `BOBCAT_QA_*` values (`lifetrac_v25_params.scad`). They are rounded (1168 mm is
  labelled 46" = 1168.4 mm), cite no source, and contradict the v3 CAD and V2's 48" spacing.
- **Users already quoted:** 11 rows in `module_uses.json`. The `lifetrac-iv` row is its quick attach **wheel
  plates** (variant says so).

### B. CAD bodies (FCStd) as part geometry
**Started 2026-12-17 as mpm-12 (framework cb24a200); see MACHINE_PRIORITY plan §6. Other machines' bodies remain.**
- `FREECAD_ASSESS.json` already holds, per wiki FCStd file: opens / recomputes, invalid shapes, solid count,
  volume and bounding box.
- `MachinePart.geometry_id` exists, but only LifeTrac v25 rows (from its generated BOM) fill it.
- **Goal:** link parts to the store's CAD bodies where a file is unambiguously that part, and measure the
  footprint (mpm-5) with real geometry.
- The universal-axis v20.07 printed parts have FCStd and STL on *Universal_Axis_v20.07_3D_CAD* (Simplified motor
  side, Simplified carriage side, Simplified Idler Side, Carriage closure), and vcs-library
  `collections/gvcs/upstream/ose-wiki/` has bounding boxes in `geometry-inspection.json`.
- The three per-axis printed parts (`ose:universal-axis`: Axis Motor Side, Axis Idler Side, Carriage Closure) are
  the natural first case, but **naming alone is not proof** they are the same body. Cite a page that ties them.
- Licence note on those files: "site_license: CreativeCommons by-sa4.0 / embedded_license: All rights
  reserved". D-ose-1 covers OSE, but say so where they are used.

### C. Seed Eco-Home 4 BOM (habitat)
- *Microhouse Genealogy* (rev 313952, "Newest on Top") lists Seed Eco-Home 7 as the most recent.
- Seed 4 is the stable one: "Seed 4 is OSE's first Production Model… House was sold in 2026".
- Seed 4's BOM link page is *Seed_Eco-Home_4_BOM* (rev 307303):
  - "Final" sheet `1gdLj8JvYkAdIkUwGFVTFmwaP_HZ9aqMLucWQEEtCTTk`, gid 974819817;
  - master BOM `1GqRsHKrpSahzMiWSgLGvGiv0XvfEQAaoPbE6rJ1ipnY`, gid 677330386.
- Fetch the CSV exports (`export?format=csv&gid=…`), 3 s apart, and write a `PROVENANCE.json` for each.
- **Seed 7:** its page exists but is not cached, and it is not a project yet. Check it for a BOM. If it is
  missing, add the project through `extract/*.json` the way mpm-9 added D3D Pro v23.12.
- **Lumber and sheet goods:** the parts model has no wood families yet. Either add stock families with a clear
  gap (like `section-as-printed`), or ask Dustin before adding mech families.

## 4. Bringing it together: open threads
- **Review branch:** `isle/holiday-review` needs econ's `experiment_optimization` (merge ca21fd08 / 7e829210)
  merged into dev first. Then it can be merged by someone else; gh isn't installed here, so no PR is open.
- **Data defects found by the 2026-12-17 survey** (not yet fixed; fix through `extract/` + `merge_extract.py`):
  - d3d-v19.11's URL points to D3D_Pro;
  - d3d-v19.04, d3d-v19.02 and d3d-mega point to the genealogy page;
  - trencher-2's page is about LifeTrac on Power Cubes;
  - universal-axis-2in's URL is truncated ("2\");
  - sawmill-prototype-1's URL is its BOM page.
- **Other multi-version machines:** the backhoe, sawmill, trencher, ironworker, torch table and filament maker
  have no version named stable and no complete BOM for their newest version. Leave them, or ask Dustin.
- **Econ side of gas (D-gas-1)** and the pol-core store archive (raw CAD to pol-core's 2 TB HDD) are still open.
