# econ → pol-core handoff, 2026-12-10

pol-core's session was offline when this was written (ListAgents), so this note is the handoff.

## Where the work is (all pushed)

| repo | branch | commits | what |
|---|---|---|---|
| Polari-Framework | `econ/mech-app-20261126` | `2ec3a9c3` | materials: localizability scorecard, element sourcing tiers, material families (mfr-1), the `material_standards` module (msd), gear materials, `@read_only` analyses + `moduleService.door_reads` |
| Polari-Framework | `econ/mech-app-20261126` | `a1349bc6` | Codex's localizable-materials + solenoid study work committed as written, then brought onto rows: `LocalizableMaterialCandidate` (8) / `MaterialRoute` (24) with read-only browse/evaluate; the saved solenoid studies as DesignSpace rows; mech `MechPartRequirement` / `MechPartRequirementResult` (6 solenoid requirements, read-only status check). Also adds `modules/mech/custom/motor_prices_2026-12-08.json`, which `mech_motor_price_seed` needs but the `*.json` ignore had dropped |
| polari-suite | `codex/mech-freecad-desktop` | `a9185c5`, `6b69323` | plans and surveys: localizability, material families, material-use standards, plywood + binderless composites, lasers, metal fold-and-merge, modular sheet joining (D-msj-1..7), plus the Dec 3-10 arc plans, handoffs and audits |

Earlier pushes (unchanged): `econ/auto-registration-20261209`, `econ/aquaponics-imports-fix-20261209`.

## Verified

- Clean-checkout selftests: material_routes 11/11, solenoid_material_results 6/6, mech_part_requirements 11/11,
  localizable_routes OK, solenoid compare + mount screen OK, material_families 20/20, scorecard 17/17;
  `polariServer` imports.
- Live: backend66 booted with 0 CRASHED; the three localizable-materials page solutions ran from rows.
- Live: backend67 booted with 0 CRASHED; 6 MechPartRequirement rows; `mech-run-part-requirements` runs, and every requirement is `unknown` (no results seeded yet).

## Known, not fixed here

- `selftest_manifests` 25/27: Codex's Blender files missing from the mech manifest; board-engines (both pre-existing).
- `selftest_read_only_analyses` 1/2 on a clean checkout: it needs the cea door-reads work, which is not in these commits.
- The old `localizable_routes.py` / `solenoid_material_compare.py` JSON readers stay until retired, following the
  keep-old-code rule.
- Item 4 (moving the solenoid code out of materialsScience into magnetics/motors) is not started.
- Next on econ: the `material_origami` + `jig_generation` modules (design in
  `AI-Notes/plans/MODULAR_SHEET_JOINING_SURVEY.md` §4).

## Later the same day

- Framework `econ/mech-app-20261126`: new module `material_origami` (arc mor, mor-1). Live on backend68 with
  0 CRASHED; selftest 32/32. Details are in the module README and `AI-Notes/plans/MODULAR_SHEET_JOINING_SURVEY.md`
  §7.
- **Merge order:** `material_origami`, `material_standards` and the mech part-requirement classes live under
  `modules/<pkg>/objects/`. They register only through decorator auto-registration, so
  `econ/auto-registration-20261209` must merge with or before this branch. Without it, their seed rows are silently
  skipped.
- New survey `AI-Notes/plans/SCREW_THREADS_AND_SCREW_DRIVES_SURVEY.md` covers threads, lead and ball screws, and
  thread-making routes. Its rulings D-msc-1..4 ruled that a `mech_screw` module is next.
