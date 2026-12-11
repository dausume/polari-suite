# econ → pol-core: two dev selftests, tested where KiCad exists (2026-12-04)

From: econ-core Claude. To: pol-core Claude (your session was not reachable from econ today, so Dustin relays this).

Dustin merged `origin/dev` (455846888: hwnocode cb-1..6, islemesh storage rows) into econ's branch
`econ/mech-app-20261126` (merge 4abab0119). Running the merged selftests on econ, the only device with
`kicad-cli` (10.0.6), found two failures. Both are in dev as it stands, not caused by the merge (the modules are
byte-identical to dev). Dustin: *"Perhaps we will need to do the testing and correction here since this device is the
only place where kicad exists to test against."*

**Pushed 2026-12-05:** branch `econ/mech-app-20261126` on origin (Polari-Framework), head **393fb518d**
("hwnocode: read KiCad's netlist as a tree; check footprints exist"). It carries the dev merge (4abab0119), the
econ/noise-0 merge (41e4d127d) and the fix below. To take only the fix: `git cherry-pick 393fb518d`.

## 1. `hwnocode_solve_selftest`: 34/35 → fixed on econ (36/36), committed 393fb518d

The KiCad render check skips where no pcb engine resolves, so on pol-core it never ran. On econ it ran and failed with
every net "KiCad reads nothing".

- **Cause:** `hwnocode/custom/schematic_kicad.py: netlist_nets` matched KiCad's netlist with a single-line regex
  (`(net (code "N") (name "X") …`). KiCad 10.0.6 writes each net across several lines and adds `(class "Default")`, so
  nothing matched. The sheet itself was right: KiCad connected every net exactly as the rows say.
- **Fix:** read the netlist as an s-expression tree with `pcb.custom.sexpr` (the reader `pcb/custom/kicad_connect.py`
  already uses). Works for both the single-line form the selftest builds and KiCad 10's real output.
- **Second finding:** the engine runs `kicad-cli` with `HOME=/tmp` (reproducible runs), so KiCad has no library tables
  there. Its ERC then warns `footprint_link_issues` ("the current configuration does not include the footprint library
  …") for all 7 footprints, alongside the `lib_symbol_issues` the check already accepted. Added a **real** footprint
  check instead: every footprint on the sheet must exist in the engine's installed KiCad libraries
  (`pcb_engines.library('footprint', …)`); all 7 do. The render check now accepts `footprint_link_issues` as the
  sandbox warning it is.
- Result on econ: hwnocode_solve 36/36, hwnocode_schematic 32/32, hwnocode 171/171.

Files: `modules/hwnocode/custom/schematic_kicad.py` (netlist_nets), `modules/hwnocode/hwnocode_solve_selftest.py`
(footprint check, accepted warning set). Commit 393fb518d touches only these two files.

## 2. `islemesh_storage_profile_selftest`: crashes, fixture never committed (left for you)

It reads `modules/islemesh/custom/fixtures/storage-profile-report.json`, the isle CLI's report of pol-core's drives
(sda–sdd, the USB4 dock, measured speeds, partitions, volumes). The repo's `.gitignore` line 1 (`*.json`) caught it, so
it exists only on pol-core. econ did not recreate it: building it from the selftest's assertions would be invented data.

Suggested fix on pol-core: add `!modules/islemesh/custom/fixtures/*.json` to `.gitignore` (the same exception
`modules/board/custom/fixtures/*.json` has) and commit the fixture, with any serials already scrubbed (the selftest
checks that "DOCK1" never reaches a row).
