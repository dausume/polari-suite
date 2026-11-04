# CX-035 — FreeCAD desktop findings (in progress)

Task MECH-FREECAD-20261103. Branch `codex/mech-freecad-desktop` in framework and suite.
Evidence recorded on 2026-11-04 with FreeCAD 1.1.4, revision 20260928,
commit 4fd3bf320d9566a27e60069fc8387448aaa3a094. A–G are not yet accepted.

## A. Relay verification

Framework `modules/mech/custom/reference/relay/REFERENCE.json` records seven
fresh-document formula probes. `relay-restore/REFERENCE.json` records the
joint-reference repair and a save/reopen/rerun check. Their companion scripts
are in `custom/freecad/`; invoke with `CX035_OUT` or `CX035_RESTORE_OUT` set to
an output directory. The original econ reference is preserved.

- **Simulation properties:** the native `CommandCreateSimulation.Simulation`
  and `Motion` constructors were invoked in the GUI executable using Qt's
  offscreen platform. The dump is `~/collab/mech-freecad/gui-properties.json`;
  the reproducer is `gui-properties.FCMacro` alongside it. This is not a
  desktop observation. Solver-facing property types match the property-built
  relay; native objects additionally have Python proxies, `LockDynamic`
  property status, and different defaults (end 1 s, step .01 s, playback 30 fps).
  The relay's objects are not identical to GUI-native objects.
- **Frames:** 100*time over 3 s at .1 s output gives 32 frames. Frame 0 is the
  pre-motion placement; frames 1–31 correspond to 0–3 s. Local FreeCAD source
  `Mod/Assembly/CommandCreateSimulation.py`, `onFrameChanged` (lines 925–930),
  displays `val * cTimeStepOutput`, an off-by-one relative to these measurements.
  GUI-visible confirmation and a screenshot are still pending.
- **Limits:** `EnableLengthMax=True`, `LengthMax=250 mm` still produces
  z=300.0000000000001 mm at 3 s. Distance remains 0 mm. This persists after
  repairing the references and reopening the saved model, so the missing
  enable flag and the invalid reference do not explain this result. It is
  not yet established whether upstream intends limits to constrain Motion.
- **Formula language:** 100*time, 50*sin(time), and 10*time+20*time^2 generate
  32 frames each. min(100*time,250), max(time,0), arctan(time), and exp(time)
  return zero frames with generateSimulation return code 0 in these probes.
  The native editor's `setupHelpSection` (lines 534–595) advertises polynomial,
  sine, exponential and arctangent examples. Its help is not a reliable list
  of supported functions in this binary; parser/source investigation remains.
- **Persistence defect repaired:** the original relay used one subelement in
  each joint reference. `UtilsAssembly.isRefValid(ref, 2)` rejects both;
  `findPlacement` returns identity and overwrites the intended connector
  placements on recompute. Restoration also prints an invalid-reference
  warning in `JointObject.migrationScript4`. The repaired helper supplies the
  selected face twice (element and center) and explicitly detaches identity
  connector frames, preserving the effective measured motion. Save/reopen
  retains valid references and reproduces 32 frames and 300 mm. The original
  1.5 s CSV is byte-identical after this repair. All 194 required mech checks
  and manifest conformity pass.

The shell environment cannot connect to display :1 (`xdpyinfo` fails); normal
FreeCAD GUI launch aborts with an XCB platform error. Qt offscreen runs but
cannot create a GL context. Desktop tool access works; the desktop launcher
search currently finds an older 1.0.0 AppImage, not the pinned installation.
No desktop screenshot is being claimed as model validation.

## B–F. Remaining work

Fixtures, six-axis comparison matrix, workbench geometry, desk model/lists,
and the MathShapes thread probe remain open. The square-pad headless probe
is recorded below; its desktop observation remains open. No catalogue numbers have been corrected.
The existing mfx-3 rows have an unparameterized drawer box and a 2×2 baseplate
stand-in although assembly parameters describe 3×2. These gaps must be made
explicit in the generator, rather than silently inventing row dimensions.

## G. Proposed decisions

- **D-astra-1 (recommend):** export explicitly defined connector frames and
  valid paired subelement references; require save/reopen/re-solve as an
  interchange gate (plan section 3 / mxc-3). Numeric agreement in a live
  document alone failed to expose the original reference defect.
- **D-astra-2 (recommend):** preserve native Simulation/Motion proxy metadata
  or report its absence as a GUI-editability gap (plan section 3.6 / mxc-3).
  Solver-property equivalence alone does not prove editor equivalence.

Further decisions and the corrected-row list will be added with fixture evidence.

## Subsequent verified increments

- **Composition seed repair (58ab29cc):** the combined manifest seed path
  previously omitted all fixture composition nodes/components/interfaces.
  It now derives the splice from the same assembly instances and joints,
  including node-mfx-3. Regression checks resolve every reference and verify
  BOM quantities 11 / 2 / 5 and the slider interface's five removed axes.
  This fixes the missing BOM rows; it does not supply drawer geometry.
- **MathShapes square pad (600147e1):** `custom/freecad/mathshapes_pad.py`
  exports the real seed manager's `ms-offset-result` and `ms-offset-sample`
  analyses, then builds native sketches and PartDesign Pads. The seed has
  side 1 cm, whereas handoff F requests side 2 cm: a separate probe row
  explicitly overrides that knob. The original row is preserved in INPUT.json.
  Length conversion is 10 mm/cm. Added volume: Polari 2000 mm³, FreeCAD
  2000.0000000000018 mm³. The N=72 sampled total differs from the analytic
  FreeCAD total by about 0.244%, attributable to the cylinder sampling.
  Spreadsheet side 20 → 10 mm changes added volume to 500 mm³; STEP
  re-import changes volume by less than 2e-12 mm³. Evidence is under
  `custom/reference/mathshapes-pad/` (INPUT, COMPARE, REFERENCE, REPRODUCTION,
  FCStd and STEP). All 198 mech checks and 53 anchor checks pass.
- **Reproducibility limitation:** OpenCASCADE writes the current time in
  STEP's FILE_NAME header. The pad exporter replaces only that timestamp
  with 2000-01-01T00:00:00; DATA entities are unchanged. Two runs, including
  a clean FreeCAD user/system profile, produce identical normalized STEP
  and comparison JSON. Raw STEP hashes are retained in REPRODUCTION.json.
  This does not establish raw GUI-export SHA equality or FCStd byte equality.
- **Current environment:** the desktop session is locked. The shell cannot
  resolve github.com, so the approved Fasteners/Gridfinity workbenches have
  not been installed. Web source inspection works, but is not evidence of a
  locally runnable workbench. Work that does not require those dependencies
  continues headless.

**D-astra-3 (recommend):** make STEP reproducibility compare timestamp-normalized
files, while preserving raw hashes. Keep geometry and DATA entity equality as
hard gates; do not equate metadata-normalized equality with GUI acceptance.
