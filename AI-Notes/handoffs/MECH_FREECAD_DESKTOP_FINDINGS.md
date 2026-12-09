# CX-035 — FreeCAD desktop findings (in progress)

Task MECH-FREECAD-20261103. Branch `codex/mech-freecad-desktop` in framework and suite.
Evidence recorded on 2026-11-04–05 with FreeCAD 1.1.4, revision 20260928,
commit 4fd3bf320d9566a27e60069fc8387448aaa3a094. A–G are not yet accepted.

## Current acceptance checkpoint

The chronological notes below retain earlier measurements and superseded gaps.
This table is the current scope assessment; green headless checks do not imply
that the desktop handoff has been accepted.

| Part | Current evidence | Remaining requirement |
|---|---|---|
| A — relay | Native task/editor/playback, save/reopen, frame offset, ignored enabled limits and formula evidence recorded; headless kinematics reproduce | Native Python proxy restoration fails headlessly; limitation recorded, not hidden |
| B — fixtures | Three canonical native models and STEP; fresh builds, GUI exports and headless reopening of GUI saves have identical raw STEP hashes; all 515 saved identities resolve and survive reopen | Specified solved-rank DOF report unavailable in pinned build |
| C — six comparisons | Six rows for each fixture; BOM and prescribed motion match; all three workbench volume gates pass; separate derived shell load; actual threaded-bracket negative control | Baseline fits diverge; DOF remains unverified; aggregate mass is explicitly different-scope |
| D — Gridfinity | Five sizes match fresh headless builds, native GUI generation and regenerated GUI saves in properties, geometry and raw STEP bytes; combined seven-part STEP also matches | Constants/style differences and absent lid generator are documented; no remaining STEP-byte gap for these outputs |
| E — desk | Parametric model; dimensioned CUT/PRINT/PANEL/HARDWARE lists; five GUI/reopened-headless cases with exact STEP and four CSV lists; 14 CSV and seven rotation refusal controls; 16 angle-bracket sets and 32 M4 stacks | Candidate differs from requested hidden brackets. Mounting/process limits remain documented; no new fabrication-certification gate is imposed |
| F — MathShapes | Native Pad task and Fasteners tap/cut commands verified; fresh builds, GUI exports and regenerated GUI saves match raw STEP bytes; pad agreement retained | Thread profile/discretization divergence remains explained; field is not silently relabeled ISO-conforming |
| G — findings | Proposed fields/decisions, corrected-row history, plan updates and blocked handoff report recorded | Await the native solver-report and hardware/profile decisions below |

Current data is under framework `modules/mech/custom/reference/`: `comparison`,
`fixture-identity`, `threaded-bracket-negative`, `gridfinity`, `desk`, and
`mathshapes`. The audited primary REFERENCE file hashes all match their artifacts.
Neither A–C nor A–G is declared complete. The physical desktop remains locked,
but native GUI work now runs on a private Xvfb display. That lock is not a current
work blocker. Required STEP byte gates now pass. Solver-report and hardware decisions remain
D-astra-9/10/11 below; D-astra-3 retains the reproducibility history.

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
  now established from pinned source that upstream deliberately omits limits
  during Motion (`motions.empty()` guard); see the source audit below.
- **Formula language:** 100*time, 50*sin(time), and 10*time+20*time^2 generate
  32 frames each. min(100*time,250), max(time,0), arctan(time), and exp(time)
  return zero frames with generateSimulation return code 0 in these probes.
  The native editor's `setupHelpSection` (lines 534–595) advertises polynomial,
  sine, exponential and arctangent examples. Its help is not a reliable list
  of usable motion functions in this binary; the pinned source and expanded
  runtime investigation below distinguish syntax from missing derivatives.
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

## B–F. Initial scope (subsequent progress recorded below)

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

## MathShapes thread probe (67fc95b6)

A native Part::Helix → Part::Sweep → Part::Common model now reproduces the
actual rectangular helical band in `demo-m5-internal-thread`, over 40 mm.
The saved tree includes the row and anchor identities. Model, STEP, input,
comparison, provenance and clean-profile reproduction evidence are under
`custom/reference/mathshapes-thread/`; `reference/mathshapes/COMPARE.json`
indexes both probes.

- Pitch measured at successive helix y=0 crossings: 0.8000000000000007 mm
  versus seed 0.8 mm.
- Minor diameter from the swept solid's planar section: 4.1339608894861435 mm
  versus seed 4.134 mm. Major diameter: 5.000028190466811 versus 5 mm.
- Removed volume: FreeCAD 124.26293553902039 mm³; analytic rectangular band
  124.25068059986003 mm³ (0.00986% difference).
- Polari `ms-offset-sample`: N=48 gives 111.1111 mm³, N=64 gives 132.8125,
  N=80 gives 135.0. These diverge by 10.58%, 6.88%, 8.64%. At N=80 the
  whole-cylinder grid has 0.25×0.25×0.5 mm cells, versus a groove only 0.4 mm
  wide axially and 0.433 mm deep radially. This is undersampling, not a
  converged volume estimate; the verdicts remain `diverges`.
- The seed defines rectangular flanks with a 50% axial duty cycle. Matching
  its M5 pitch and diameters does **not** validate an ISO 68-1 flank profile.
  No claim is made that this model is a standards-compliant threaded part.
- Clean-profile normalized STEP and comparison JSON are byte-identical.
  STEP re-import volume differs by 1.18e-6 mm³; desktop observation is pending.

**D-astra-4 (recommend):** retain the current generic rectangular helical-band
example, but label its profile explicitly and add a distinct standards-profile
row before advertising ISO thread geometry (plan section 8.5). Sampling should
use feature-scale bounds and refinement or a specialized integral; increasing
whole-parent N within the current cap of 80 does not resolve this groove.

## mfx-1 native model: initial geometry evidence

`custom/freecad/mfx1.py` builds 11 native part trees, one parameter spreadsheet,
Assembly joints, and a native Assembly BOM. Outputs and inputs are under
`custom/reference/mfx-1/`. The 2020 extrusion is reconstructed from the open
NopSCADlib cross-section; SOURCE.json records attribution and the limitation
that the geometry-source revision was not pinned during web inspection.
Screw threads are cosmetic and finishing chamfers/fillets remain simplified.
This is a partial fixture, not accepted workbench-equivalent geometry.

- The extrusion is one valid solid, bounding box 20×20×300 mm. Changing the
  length spreadsheet cell to 350 mm regenerates that length.
- Assembly.solve returns 0 and preserves all initial row placements. No
  exposed remaining-DOF API was found; this return value is not a DOF report.
- The native BOM, mapped through each part's PolariVariant, equals the
  composition node: one beam, two brackets, four T-nuts, four screws.
- Geometric distance from beam to bracket-1 is 40.0122 mm and to bracket-2
  240.0021 mm. The extrusion's axis is Z, but the seed places brackets along
  X. Two screw/T-nut pairs also overlap by about 76.1023 mm³ with the seeded
  rotations. Polari's fit analysis reports no conflicts because it tests
  feature compatibility rather than world-space solids.
- Normalized STEP and comparison JSON reproduce with a clean profile. STEP
  re-import preserves the sum of part volumes. Desktop inspection, exact
  upstream part comparison and remaining-DOF verification remain open.

**D-astra-5 (recommend):** define and validate each catalogue generator's
local coordinate frame against MechFeature origins/axes, then transform those
frames through each instance placement before declaring an assembly fitted
(plan section 3.2 / mxc-3). The current fixed-joint graph can solve with parts
physically separated. Preserve this negative fixture evidence when revising
placements; do not silently reinterpret the existing row axes.

## mfx-2 native model: initial seating evidence (f58ec91f)

`custom/freecad/mfx2.py` builds the bin and skeleton baseplate using fully
constrained native rounded sketches, ruled base-profile lofts and booleans.
`native_profiles.py` leaves no Python proxy dependency in saved documents.
All shapes are valid single solids; dimensions are 83.5×83.5×42 mm for the
bin body and 84×84×4.75 mm for the plate. The 0.8 / 1.8 / 2.15 mm base
profile comes from the vendored standard.scad. Clearance 0.25 mm per side
is explicitly a knob. Bin magnet/screw cuts use catalogue features.

The fixture remains partial: the stacking lip is not generated, and the
4.75-mm skeleton plate does not have a floor to support its listed magnet
sockets. No floor thickness is supplied by that variant. Workbench comparison
must resolve the intended baseplate form before calling it equivalent.

Four native fixed joints use the actual catalogue magnet feature origins:
plate socket z=4.75 mm and bin socket z=0. The solver returns 0 and places
the bin at z=4.75 mm, leaving a 2.2627416998 mm minimum separation between
the reconstructed shapes (zero interference). This is not seated geometry.
Polari's compatibility check does not detect this world-space gap.

The native BOM matches one plate plus one bin. Changing the Height cell
42 → 49 mm regenerates the bin body. A clean-profile run produces identical
normalized STEP and comparison JSON. `reference/mfx-2/` carries the model,
STEP, inputs, measurements, provenance and reproduction record. Remaining
DOF reporting, GUI validation, lip geometry and plate magnet support remain
open; no acceptance claim is made.

**D-astra-6 (recommend):** distinguish skeleton, magnetic and screw-mount
baseplate variants and define the mating datum separately from the pocket's
entry face (plan section 3.2 / mxc-1). Joint frames built directly from the
current magnet feature origins do not establish physical seating.

## mfx-3 and the motion/negative controls (4d9d45b3)

`custom/freecad/mfx3.py` builds a native 2040 extrusion, two slide envelopes,
a drawer shell and the copied native mfx-2 baseplate tree. All five are valid
single solids. The combined document has one spreadsheet and native assembly
joints. The BOM equals the composition node. Evidence is in `reference/mfx-3/`.
The slide's internal raceway geometry is not in its catalogue row, so no mass
or detailed collision inference is made from its solid envelope.

Drawer parameters are explicit: wall 3 mm (handoff knob), width 90 mm (84-mm
plate plus two walls), height 45 mm (knob from the slide envelope), depth
300 mm (assembly parameter). The chosen local frame is width X, height Y,
depth/travel Z. This does not resolve the seed's placement/frame inconsistencies,
and no physically fitted cassette is claimed. Pairwise gaps and overlaps are
recorded. Blank feature references use explicit joint connector frames, not
invented face mates. Native remaining-DOF reporting is still unverified.

Shell volume is 177768 mm³. The `pla` material row supplies density 1240 kg/m³
(textbook prior), giving a derived 0.22043232 kg shell mass. Polari's 1.2 kg
knob includes box/front/baseplate; its loaded resultant is 2.64 kg. The shell
measurement has different scope, so it does not overwrite that aggregate load.

`compare_fixture_motion.py` runs `mech-motion-run` then `mech-freecad-compare`
through named AnalysisDefinitions on the real seed set in an offline manager.
Each formula compares 16 samples (plus a separately recorded pre-motion frame):

- `100*time`: maximum absolute error 2.842170943040401e-14 mm.
- `50*sin(time)`: 7.105427357601002e-15 mm.
- `10*time+20*time^2`: 1.4210854715202004e-14 mm.

All pass the 1e-9 mm requirement. Force/friction cases explicitly carry
`no-freecad-form`; Polari results are preserved alongside the reason.
Clean-profile runs reproduce normalized STEP, geometry comparison JSON and
all three raw CSVs byte-for-byte.

The local negative fit control uses the actual mfx-1 bracket solid, isolating
its clearance hole from that fixture's existing world-placement errors.
A 4-mm shaft has zero interference; a 5-mm shaft has 17.534013997848025 mm³
interference in the 4.5-mm clearance hole. Substituting only screw-1's Polari
variant to M5x10 produces three fit conflicts. Both sides catch this control;
see `reference/mfx-1/negative/COMBINED.json` for the measurements and scope.

## E progress — editable desk layout (2026-11-04)

`custom/freecad/desk_proto.py` now generates a native-feature desk with a single
Spreadsheet and the bundled Draft arrays (no custom document proxy). The reference
is `custom/reference/desk/`, including `DESK_PARAMETERS.md`, model, STEP, cut and
print CSVs, and measured parameter-edit comparisons. This is a **partial layout
prototype**, not E acceptance or a fabrication design.

The default 1200 × 600 × 750 frame has twelve 2020 members totaling 9808 mm. The
cut-list sum is asserted against the actual native profile lengths. W=1400 changes
both sums to 10608 mm. Grid 2×3→3×2 changes plate dimensions 84×126→126×84 mm.
Three→two cassette rows changes the plate solids and print quantities to two.
Selecting the runner changes its envelope width 12.7→6 mm and its demand to six;
it does **not** establish a captured, load-bearing runner design. Selecting 6-mm
plywood changes shell thickness and removes shells from the PLA print demand.
All five changes are restored and the default report is checked for equality.

Missing work is explicit in COMPARE and the parameter contract: 2040 selection,
frame brackets/T-nuts, modeled bins, cassette fastenings, slide/runner internals,
complete panel/bin lists, validation of coupled size constraints, physical fits,
and GUI verification. Top material currently changes specification only. CSVs
are regenerated by the export function after a sheet edit; they are not live
files updated automatically by the GUI. No MechSystemDefinition has been seeded
from this incomplete contract.

The existing catalogue/assembly/motion/analysis selftests remain 54/82/37/25
passing and manifest conformance remains clean after adding the script.

The desk model also reopened in a fresh profile and regenerated W=1400 / GridX=3
correctly (cut sum 10608 mm, plate width 126 mm). A second clean-profile build
matched the normalized STEP, both CSVs and COMPARE byte-for-byte; hashes and
normalization scope are in `desk/REPRODUCTION.json`. Framework commit `10a780c2`.

## D and C geometry — actual Gridfinity workbench (2026-11-04)

The GitHub connector provided a working source-download path despite shell DNS
failure. Stu142's LGPL-2.1 workbench is now installed in the user profile at
`~/.local/share/FreeCAD/v1-1/Mod/Gridfinity`, pinned to commit
`6caeb02812bf3b389110c205c6fd48638353e957` / version 0.12.4. All 34 runtime source,
icon, package and licence files retain exact upstream bytes and verified Git blob
hashes. `reference/gridfinity/SOURCE.json` carries the hashes and licence source.
The screen was rechecked and remains locked; no GUI acceptance is claimed.

`custom/freecad/gridfinity_workbench.py` generated the requested 1×1×3, 2×2×6,
3×2×6 bins and 2×2, 3×2 plain baseplates, plus a magnetic baseplate and a
catalogue-configured bin for controlled comparison. Every part is a valid single
solid. All seven save/reopen with their actual workbench proxies. STEP reimports
as seven valid solids (total volume differs from source by 0.0000135 mm³).
A second clean-profile build matched normalized STEP and COMPARE byte-for-byte.

Measured differences, alongside all matching constants in COMPARE:

- Workbench wall 1 mm vs Gridfinity-rebuilt/catalogue 0.95 mm.
- Default magnet diameter 6.2 vs 6.5 mm; both socket depths 2.4 mm. Catalogue 2 mm
  refers to the magnet thickness, not the socket depth.
- Bin nominal heights 21/42 mm match the catalogue. Actual workbench bounding-box
  heights are 25/46 mm because its stacking lip extends another 4 mm.
- Plain plate uses a distinct 0.7/1.8/1.75 mating profile, total 4.25 mm, vs the
  catalogue's 4.75-mm bin-profile-derived thin plate. Magnetic plate is 7.05 mm.
- Missing 3×2 plain plate measures 126×84×4.25 mm, volume 7580.533256951724 mm³.
  These are derived measurements for that particular workbench generator.
- No lid class/command exists at this pinned commit. The hand-derived catalogue
  lid therefore remains unverified; substituting a bin base would not prove it.

Applying catalogue wall/magnet/screw settings to the workbench gives a 2×2×6 bin
volume of 55955.40509970549 mm³. Our native mfx-2 bin is 52636.665993 mm³,
**5.931% lower**, outside C's 1% gate. The native probe lacks the stacking lip and
complete workbench topology. This comparison does not justify overwriting a
correctly imported wall or hole dimension. **Corrected catalogue rows: none.**
The importer needs explicit generator/profile choices rather than an undifferentiated
“Gridfinity” geometry promise. D's numerical measurements are now present; GUI
verification and C's geometry equivalence remain open.

**D-astra-7 (recommend, plan §§3/5 and mxc-3/5):** carry `generator_ref`,
`profile_style`, `nominal_height_mm`, and derived `envelope_height_mm` separately.
Preserve source-specific wall/magnet defaults as parameters. Select a plain,
magnetic or screw-mount plate explicitly before deriving dimensions/features;
do not apply the workbench's plain-plate thickness to all existing variants.

## C screw geometry — actual Fasteners workbench (2026-11-04)

The approved Fasteners WB is installed at
`~/.local/share/FreeCAD/v1-1/Mod/Fasteners`, pinned to the catalogue's own revision
`fddd07af422b7d3a69098b32333711c5eeae184c`. All 495 installed runtime Python,
CSV, SVG, UI, package and licence files were retrieved through the GitHub
connector and verified against Git blob hashes. No upstream code changed;
`reference/fasteners/SOURCE.json` records file hashes and the root GPL-2.0 licence.

`custom/freecad/fasteners_workbench.py` constructs the actual `FSScrewObject`
proxy for ISO4762 M4×10 with Thread off/on. Both are valid single solids and
save/reopen correctly. STEP and comparison JSON match byte-for-byte in a second
clean-profile run (timestamp normalization only). The manifest remains conformant.

| M4×10 representation | Volume mm³ | Native probe relative error |
|---|---:|---:|
| Native parameter-driven smooth probe | 263.3835152277397 | — |
| Workbench, Thread=False | 257.81868909865705 | +2.1584% |
| Workbench, Thread=True | 234.04911574913376 | +12.5334% |

C's 1% volume gate is not met. The native probe lacks head rounding, shank fillet
and chamfers, and its thread is cosmetic. Both use the catalogue's 3.06-mm socket
width. The dimension table is recorded alongside the imported dimensions;
**corrected catalogue rows: none**. Missing model geometry is not a reason to
change valid imported dimensions.

The ordinary OpenCascade bounding box is conservative for these curved shapes:
head width reports about 7.5767 mm. `optimalBoundingBox()` instead gives the
actual 7×7×14-mm envelope (threaded axial bound has 1e-7 mm tolerance). Reporting
the ordinary bound as a head-diameter mismatch would falsely blame the catalogue.
Both measurements are preserved in COMPARE, with the distinction explicit.

**D-astra-8 (recommend, plan §§5/8):** include bounding-box method and tolerance
in geometry comparison evidence. Keep `thread_representation` explicit
(cosmetic vs modelled) and compare equivalent generator detail levels before
using volume differences to propose catalogue corrections.

## A and B/C solver gates — pinned source audit (2026-11-04)

`reference/motion-grammar/SOURCE_AUDIT.md` and SOURCE.json trace the installed
FreeCAD commit `4fd3bf320d9566a27e60069fc8387448aaa3a094` to its OndselSolver
gitlink `30e9b64e8bf881d438d4b88834f9ba3674865418`. Source URLs, hashes and
licence locations are recorded. This is source evidence, not desktop observation.
The 18-case runtime probe repeats identically on a clean profile.

**LengthMax resolved:** `AssemblyObject.cpp:1366–1421` builds limits only if
`motions.empty()`, explicitly omitting them during simulation to avoid clashes.
Thus the measured 300-mm travel on a 0–250-mm joint is intentional in this path,
not an unchecked enable flag. Frame updates write part placements and redraw
joints; Distance is not a trajectory readout.

**Formula grammar resolved more precisely:** the parser recognizes abs,
asin/arcsin, arctan, cos, sin, spline, integral, rampstep, piecewise, functions,
transitions, numeric constants/pi and arithmetic. This is not a runtime support
promise. exp/min/max/sqrt/tan have no parser branch. ArcTan/ArcSine do evaluate
constants but inherit an unimplemented derivative method. Runtime confirms
arctan(0)/asin(0) work and their time-dependent counterparts fail. Ordinary
arithmetic, powers, sine and cosine pass. Every failed probe still returns native
0 with no frames. `ASMTAssembly::runKINEMATIC` silently catches
SimulationStoppingError, allowing FreeCAD to return 0. The relay's explicit
empty-frame rejection remains required; no upstream message was sent.

**DOF gate cannot be proved through the pinned solver report:** the private
`lastDoF` is initialized and assigned `numberOfComponents()*6` before solve,
with no post-solve assignment. Its C++ getter feeds the GUI status text but is
not exposed by the Python interface. The GUI task source explicitly notes that
the application is not reporting solver status yet; its selection actions are
commented out. Ondsel's FreeCAD callback hooks are also commented out. Therefore
neither solve return 0 nor this GUI status supplies the requested solved-rank
0/0/1 evidence. Null DOF values in the fixture references remain honest. A
perturbation experiment or independent Jacobian rank would be additional
analysis, not the specified FreeCAD report.

**D-astra-9 (recommend, plan §4 mxc-3 acceptance):** explicitly distinguish
`solver_status`, `remaining_dof_reported`, and `mobility_count`. For this pinned
build mark the solver-report gate unavailable, or authorize a separately named
geometric rank method; do not pass it using the GUI's placeholder count. Keep
upstream diagnostics/error propagation as a proposed follow-up, not an automatic
change to FreeCAD or a message sent on Dustin's behalf.

## C screw geometry gap closed; STEP byte gate still open (2026-11-04)

`custom/freecad/native_screws.py` replaces mfx-1's simplified screw with a fully
constrained native Sketcher profile, Part revolution, and prism/cone socket
booleans. The catalogue's existing dimensions drive head rounding, shank fillet,
end/head chamfers and drilled socket. Source attribution is in mfx-1/SOURCE;
no workbench proxy or imported solid is needed to edit the saved screw.

The regenerated smooth native screw volume is **257.8186891004943 mm³** vs
Fasteners WB **257.81868909865705 mm³**, relative error **7.126e-12**, comfortably
inside C's 1% gate. Both envelopes are 7×7×14 mm. All four screws save/reopen and
regenerate correctly after spreadsheet shank length 10→12 mm, producing valid
16-mm-high solids with fully constrained sketches. The threaded WB comparison
still differs by 10.1558%, because this native representation remains cosmetic-
threaded; equivalence to modeled threads is not claimed. Catalogue corrections
remain none. Negative M5 shaft/hole interference was regenerated and still passes.

The improved sketch/Boolean geometry introduces tiny nondeterministic STEP
residue: near-zero circle coordinates vary around 1e-16 mm, direction components
around 1e-32. Native COMPARE repeats byte-for-byte, but mfx-1 STEP does not.
`REBUILD_DIFF.txt` and `REPRODUCTION.json` preserve this failure. No additional
coordinate rounding was used to claim success. Thus the smooth-screw geometry
comparison now passes while the full fixture byte-reproduction gate is open.
The separate workbench STEP/COMPARE still repeat exactly. All 198 required mech
checks and manifest conformance pass after this increment.

## E increment — actual bins and checked print quantities (2026-11-04)

The desk now includes actual 1×1 `SimpleStorageBin` objects from the pinned
Gridfinity WB, arrayed across GridX/GridY and cassette rows. HeightUnits controls
the bin height; wall, magnet diameter/depth, and screw diameter/depth come from
exported catalogue rows. Screw pockets are recorded by those rows as
`counterbore` features (Ø3 × 7); the generator reads that feature kind explicitly.
The model uses the approved WB proxy plus the bundled Draft array, not a new
project-specific document proxy. The workbench install is now a documented
reopen/edit dependency, with its source manifest hash recorded in desk/REFERENCE.

Default model and PRINT_LIST both contain 18 bins. A 1×2 grid gives six; two
cassette rows give twelve. Three height units give a 25-mm envelope including
the WB lip; six units give 46 mm. All seven edit scenarios pass checks that
modeled bin solids equal print quantity, bin/plate and bin/shell intersection
volumes are ≤1e-7 mm³ (measured zero), and vertical bin-to-next-row clearance is
nonnegative (about 23.75 mm in these cases). Those are narrow geometry checks;
frame, slide/runner and mounting fits remain unfinished.

The saved model reopens with its workbench dependency and handles a combined
GridX=1, GridY=2, CassetteRows=2, HeightUnits=3 edit: four valid bins and CSV
quantity four. A second clean-profile build matches normalized STEP, COMPARE,
CUT_LIST and PRINT_LIST byte-for-byte. All 198 mech checks and manifest conformity
remain green. Desk contract/reproduction docs are updated. Remaining E work
includes the 2040 selector, brackets/T-nuts and actual mounting details, resolved
slides/runners, complete panel lists, coupled design validation, and GUI review.

## E increment — native 2020/2040 frame selector (2026-11-04)

FrameFamily now selects all twelve frame members between catalogue 2020 and
2040 cross sections. Each of three cut lengths has two hidden native profile
templates; App::Link.LinkedObject expressions choose the actual geometry.
No custom proxy or script rerun is needed to switch the saved model. Profile
labels in CUT_LIST use the same sheet expression. Both profiles use 20 mm along
the legs' desk-width direction; 2040 uses 40 mm along desk depth. Cross-rail cut
length is D−2*FrameDepth, and upper rails align with the leg tops according to
their vertical section dimensions.

The default 2020 frame has 9808 mm of profile; 2040 has 9648 mm. Both sums are
checked against the selected native geometry. Both preserve the requested
1200×600×732-mm frame envelope beneath the 18-mm top. All eight spreadsheet
edit scenarios pass; the earlier bin clearance and quantity checks remain.

After save/reopen, combined FrameFamily=2040 and W=1400 edits select twelve
20×40-mm profiles, update every cut-list label, preserve a 1400×600×732-mm frame,
and produce the geometry-matched cut total 10448 mm. Clean-profile STEP,
COMPARE, CUT_LIST and PRINT_LIST are byte-identical. All 198 mech checks and
manifest conformance pass. The parameter contract now includes this selector;
hardware, runner/slide details, full panel lists, remaining coupled validation,
and GUI review still prevent full E acceptance.

## Desk export validation checkpoint (2026-11-04, CX-035)

The explicit manufacturing-list export now validates finite inputs, documented
ranges, integer counts, selectors and fixed catalogue dimensions. Coupled checks
cover cassette width/height, slide and drawer depth, bin-to-next-floor clearance,
wall width and adjacent plate-pocket mouths. BaseClearance is limited to 0.25 mm
per side for the 0.5-mm cell gap. Final manufacturing shapes must be non-null and
valid; positive print quantities must match their modeled solid counts.

The saved-model integration probe rejects six bad parameter combinations, a null
manufacturing shape and a deliberately mismatched print quantity. Both existing
CSVs remain byte-identical after each refusal, and restoring the model permits
an identical valid export. Evidence: `custom/reference/desk/VALIDATION.json`;
reproduction script: `custom/freecad/desk_validation_probe.py`. Spreadsheet edits
alone do not run export validation. These dimensional checks do not certify loads,
fastenings, runner capture or all physical assembly fits.

The eight valid build/edit scenarios still pass. Separate clean-profile rebuilds
produce identical STEP, COMPARE and both list files. All 198 mech self-checks and
manifest conformance pass. Hardware, detailed slides/runners, full panel lists,
physical fit verification and GUI review remain open; E is still partial.

## mfx-2 screw-pocket correction (2026-11-04, CX-035)

The native bin generator filtered feature kind `screw`, but catalogue screw
pockets have kind `counterbore`; it omitted all 16. It now generates all 16
counterbores and 16 magnet pockets using row origins, diameters, depths and
inward depth opposite the outward socket axis. Feature identity is retained on
each cylinder. Checks prove every tool intersects uncut material, every resulting
pocket has residual material below 1e-7 mm³, and no catalogue pocket is missing.
The corrected bin is one valid solid, 83.5×83.5×42 mm, volume
52116.41825002987 mm³. Added screw cuts remove 520.247743 mm³, consistent with
16 cylinders of diameter 3 and extra depth 7−2.4 mm beyond the magnet recesses.

The actual Gridfinity Workbench catalogue-configured comparison now explicitly
uses screw depth 7 mm from the fixture rows, instead of its 6-mm default. Its
volume is 55842.30776417622 mm³. The corrected native bin is 6.672% smaller;
the 1% volume gate still fails. The native model's absent stacking lip and
incomplete workbench profile/fillets remain known differences. This supersedes
the earlier 5.931% comparison; it does not justify changing catalogue dimensions.

Both native and actual-workbench runs reproduce timestamp-normalized STEP and
COMPARE bytes in independent clean profiles. Native BOM, height edit, constrained
sketches and pocket checks pass; actual-workbench save/reopen checks pass. All
198 mech checks and manifest conformance pass. No GUI acceptance is claimed.

## Desk panel-blank list checkpoint (2026-11-04, CX-035)

The explicit exporter now also writes PANEL_LIST.csv from native box dimensions
and current spreadsheet selections. It lists the desktop in birch plywood or
MDF, two cassette sides, and five plywood panels per drawer when BoxMaterial=1.
Cassette-side birch plywood is an explicit prototype material choice; its
thickness remains the CassetteMargin knob. Drawer fronts remain printed for
both shell choices. Panel layouts use a full-footprint bottom, full-depth sides
above it, and ends between the sides; no kerf, grain or joinery allowance is added.

Default panel blanks are a 1200×600×18-mm desktop and two 300×209.25×10-mm
cassette sides. Plywood drawers produce three 97×139×6-mm bottoms, six
139×46.75×6-mm sides and six 85×46.75×6-mm ends. Their total 619686 mm³
matches the three native shell solids; export refuses a volume mismatch. The
MDF edit updates the desktop material entry. Nine independent parameter-edit
scenarios pass, followed by exact restoration of the default report.

Independent clean-profile builds have identical STEP, COMPARE, CUT_LIST,
PRINT_LIST and PANEL_LIST bytes. The saved-model negative/recovery probe now
preserves all three CSVs through all eight refused exports. All 198 mech checks
and manifest conformance pass. A fresh desktop screenshot is still black; no
GUI acceptance is claimed. Hardware and detailed slide/runner/joint design
remain required before E acceptance or a fabrication-ready list.

## Pinned inner-bracket source audit (2026-11-04, CX-035)

Pinned NopSCADlib geometry files now accompany the tuple files under the existing
upstream directory, with URLs, hashes and licensing. The source contradicts the
current inner-bracket interpretation: two stepped T-shaped legs, tapped holes
and grub screws, rather than a flat L plate with clearance holes and separate
T-nuts. Both catalogue hole origins also use offset_a, while source offsets differ
and are measured from leg ends before placement transforms. See the detailed
`custom/reference/mfx-1/BRACKET_SOURCE_AUDIT.md`.

**D-astra-10 (recommend, mxc-1/2/3/5):** retain the cited NopSCADlib inner-bracket
identity and correct the importer, native geometry and fixture fasteners/frames
together. A clearance-hole/M5 negative control should remain explicitly separate
from this threaded part. The current local collision result is valid for the
approximate control but does not verify the upstream bracket; BOM equality to
Polari rows does not resolve that physical mismatch. Do not propagate the current
flat-L approximation into the desk hardware. This audit narrows the correction
required; bracket and desk-hardware acceptance remain open.

## Native source-derived inner-bracket bodies (2026-11-04, CX-035)

`native_brackets.py` and `bracket_probe.py` now reconstruct the pinned source's
stepped/chamfered T-shaped legs, connecting blocks and placement transforms as
fully constrained spreadsheet-driven sketches, native extrusions and booleans.
The probe reads pinned tuple data and screw tap radii; no document proxy is needed.
The 20-series body is 25×26×10 mm and 1610.2819316056582 mm³; 40-series is
31×38×18.6 mm and 6228.340780556084 mm³. Each is one valid solid. The pilot
holes are 3.3 and 5 mm, respectively, not the former clearance-hole approximation.

Per-leg volume removal matches pi*r²*thickness within 1e-7 mm³. Source-derived
hole-axis probes contain zero residual material. Increasing size_x by 2 mm
regenerates the corresponding envelope by 2 mm; restoring and reopening preserve
volumes. Independent clean-profile STEP and COMPARE bytes match. Evidence and
editable models are under `custom/reference/inner-brackets`. All 198 mech checks
and manifest conformance pass.

This is a pre-tap body reconstruction, without modelled helical threads or grub
screws. Independent OpenSCAD/workbench volume equivalence and GUI checks remain
unproven. Catalogue feature frames, fixture fasteners/placements and desk hardware
still need coordinated integration; the old mfx-1 model is not silently replaced.

## Inner-bracket catalogue correction (2026-11-04, CX-035)

`catalog_import.py` now regenerates correct thread/female hole features for the
pinned inner brackets, including pilot diameters, inward entry frames and actual
leg lengths/axes. It records the integrated-grub fastening mode and native
cross-section dimensions. Generated seed rows were changed through the importer,
not hand-edited. Fit parameter normalization no longer invents nominal+0.5-mm
clearance holes for this threaded part. Existing separate screw/nut stacks are
explicitly rejected as the wrong fastening mode.

Named catalogue-analysis snapshots for both sizes are preserved in CATALOGUE.json
and reproduced by `export_fixture_rows --inner-brackets`. Their hole cylinders
coincide in full volume with independently source-derived native pilot cylinders,
with zero remaining material. Native STEP and COMPARE still repeat exactly.
The new catalogue test accepts M4 grub/thread pairing and rejects M5 in that M4
thread. All 199 checks pass (55 catalogue, 82 assembly, 37 motion, 25 analysis),
including assertions that the legacy mfx-1 now exposes four real fastening
conflicts. Analysis `ok` means the call executed, not that its conflicts vanish.

This corrects source rows, not the legacy fixture itself: mfx-1 integration,
direct grub engagement, physical placement and desk hardware remain open. The
historic native mfx-1 artifact is not evidence for these corrected rows. The
parts catalogue companion now documents the changed fields and current gap.

## Direct grub-fastener checking (2026-11-04, CX-035)

The fit checker no longer silently skips integrated bracket threads when the
joint has a screw but no separate nut. Catalogue slot riders explicitly name
their `fastener_feature`; the checker resolves that same-body female thread,
checks the ISO 4026 mechanism and thread key, then uses the bracket's material
row for engagement. Unknown materials remain unassessed warnings. Missing or
invalid hole mappings are conflicts, rather than an arbitrary first-hole choice.
Separate screw/nut stacks remain rejected for these integrated legs.

Seven new real-catalogue controls cover matching M4 in steel, M5 into M4,
headed-screw misuse, aluminium engagement shortfall, unknown material, missing
mapping and the threaded body appearing on either joint side. Aluminium has at
most 4.7 mm available versus the existing 2*d=8-mm advisory requirement; steel's
1*d=4-mm control passes. Available engagement is only the upper bound
min(screw length, threaded leg depth); seating/contact still needs geometry.
No default material or threshold was changed to make the bracket pass.

All 206 mech checks pass (55 catalogue, 89 assembly, 37 motion, 25 analysis), as
does manifest conformance. The regenerated named-analysis snapshot still agrees
with the native pilot frames, and clean-profile STEP/COMPARE repeat exactly.
The original mfx-1 remains a legacy clamp fixture with four reported conflicts;
its physical replacement and desk hardware integration are not yet complete.

## mfx-1 native bracket integration (2026-11-04, CX-035)

mfx1.py now uses the source-derived native bracket helper and current catalogue
rows. Each bracket is a valid 25×26×10-mm body, volume 1610.2819316056582 mm³.
The actual saved fixture reopens, edits both bracket lengths from 26 to 28 mm,
and restores their volumes; all sketches remain fully constrained. Its native
11-part BOM still equals the Polari fixture rows. COMPARE now includes the four
Polari fastening-mode conflicts, alongside world-space gaps/intersections. Those
rows remain an unaccepted legacy cap-screw/T-nut layout, not a corrected physical
corner assembly.

The old M4/M5 clearance control is now a separately saved native 10×10×4.7-mm
coupon with a 4.5-mm hole. M4 clears; M5 intersects by 17.534013997848028 mm³.
Its dimensions/clearance are explicit control knobs. It is not labeled as the
current inner-bracket solid or evidence of cross-engine equivalence for the
threaded bracket. The earlier combined record is superseded and remains in git
history; the current combined record distinguishes coupon geometry from the
actual fixture's fastening conflicts.

COMPARE repeats byte-for-byte. Strict STEP byte equality still fails on the
previous native-screw numerical residue (~1e-16-mm positions/~1e-32 directions);
the diff is preserved and geometry text is not rounded. All 206 mech checks and
manifest conformance pass. Physical fixture repair, grub seating, independent
volume equivalence, strict STEP reproducibility and GUI gates remain open.

## mfx-1 strict STEP reproducibility correction (2026-11-04, CX-035)

The native smooth-screw builder now represents its profile with analytic native
cylinders, cones and toroidal fillets instead of a solved sketch. Socket geometry
is unchanged. The prior sketch implementation is retained as a comparison
reference. No exported geometry text is rounded or masked.

The two constructions have zero directional Boolean difference at M4×10 and
M4×12. Volumes are 257.81868910049417 and 282.95143032921266 mm³; envelopes are
7×7×14 and 7×7×16 mm. Save/reopen and an L=14 edit produce height 18 mm. Relative
volume error against the pinned actual smooth Fasteners WB part is 7.13e-12.
Evidence and reproduction script are under `custom/reference/screw-reproduction`
and `custom/freecad/screw_reproduction_probe.py`.

Both dedicated clean-profile probes have identical STEP/COMPARE bytes. Three
complete mfx-1 clean-profile builds also match byte-for-byte, with only STEP
FILE_NAME timestamps normalized. This closes the observed strict STEP byte gate
for this pinned runtime/M4 fixture; the previous numerical diff is explicitly
historical. All 206 mech checks and manifest conformance pass. Threaded-detail,
physical fixture fastening, independent bracket equivalence and GUI acceptance
remain separate open requirements.

## Drawer-fixture travel fit comparison (2026-11-04, CX-035)

`custom/freecad/mfx3_fit_probe.py` reopens the saved mfx-3 model and uses native
Assembly Motion to sample 0–250 mm travel at 10-mm increments. All ten part
pairs are measured at each of 26 positions. Three native-solid pairs overlap
at every position: baseplate/cabinet (~108.167713 mm³), baseplate/drawer shell
(~98.655000 mm³), and cabinet/drawer shell (5685.561439 mm³ closed,
1259.938007 mm³ at 250 mm). Two additional overlaps involve the right slide's
simplified envelope and are classified separately. Five pairs have no measured
overlap. Results, CSV, hashes and repeat evidence are in `reference/mfx-3/fit`.

The named Polari assembly fit analysis still reports zero conflicts. The six-row
matrix therefore now marks mfx-3 fit **diverges**, supported by non-slide native
solids rather than envelope overlap alone. This supports D-astra-5: local part
frames and explicit mates need definition before the fixture can be physically
accepted. Blank seed mates and the drawer generator's dimensional/frame knobs
remain visible; no existing placements or source dimensions were silently moved.

Two isolated user-profile runs reproduce COMPARE and all 260 pair samples
byte-for-byte. The matrix checks the measurement hash and its saved-model hash.
All 206 module checks and manifest conformance pass. This is sampled motion,
not continuous swept-volume, remaining-DOF or GUI evidence. The source model
and its established three-formula motion comparison are unchanged.

## Native Gridfinity lip and isolated volume comparison (2026-11-04, CX-035)

mfx-2 now includes a native spreadsheet-driven lip built from concentric rounded
Sketcher sections, lofts and booleans. It follows the sharp catalogue polygon:
0.7-mm lower chamfer, 1.8-mm vertical section, 1.9-mm upper chamfer, 2.6-mm radial
depth and 1.2-mm support. Its 0.6-mm finishing fillet remains explicitly missing.
The bin is a valid single solid, 83.5×83.5×46.4 mm, including the 4.4-mm lip
above the 42-mm nominal body. Editing nominal height to 49 gives 53.4 mm overall.
All 32 pocket checks, native BOM and constrained-sketch checks still pass.

The actual workbench comparison now isolates the lip by toggling only that
property. Without lips, WB volume is 52307.04427430077 mm³ versus native
52116.41825002987 mm³ (0.364% difference). Adding the lips gives native
55364.574476782545 mm³ versus WB 55842.30776417622 mm³, a 0.856% difference.
This passes the 1% volume-only gate for the bin. It does not establish complete
shape equivalence: the WB's 0.4-mm top ledge reduces its top chamfer to 1.5 mm
and total lip rise to 4.0 mm, while the catalogue polygon rises 4.4 mm. Both
values and their source distinction are recorded, without silently changing rows.

Independent clean-profile native and actual-workbench STEP/COMPARE files repeat
exactly. Actual WB save/reopen checks pass. All 206 mech checks and manifest
conformance pass. Lip finishing, plate magnet support, physical fixture seating,
GUI verification and the other C acceptance rows remain open.

## Six-row fixture matrices (2026-11-04, CX-035)

`custom/reference/comparison/mfx-{1,2,3}/COMPARE.json` now supplies the six
explicit C rows per fixture: FreeCAD and Polari values, tolerance, verdict,
reason and hashed evidence. `custom/freecad/comparison_matrix.py` rebuilds them
from measured artifacts and current named static analyses. It verifies source
comparison/CSV hashes and records that current variant snapshots equal all three
measured inputs. Two runs produce identical matrix bytes; manifest conformance
passes. These fill the reporting structure without claiming acceptance.

BOMs match for all three. The three mfx-3 prescribed-motion formulas match over
16 frames each; force cases explicitly have no FreeCAD form. Required solved-rank
DOF remains unavailable, mfx-1/2 fit discrepancies remain visible, mfx-3 envelope
fit remains unresolved, and the extrusion workbench counterpart is missing.
Mass is explicitly different-scope: 0.22043232-kg derived PLA shell versus
2.64-kg loaded resultant, including the 1.2-kg aggregate box/front/baseplate knob.
Static fixtures have no declared load or motion counterpart. No unverified row
is converted to a passing value merely to complete the table.

Corrected catalogue rows to date (all through catalog_import.py + regeneration;
source evidence in framework `custom/reference/inner-brackets/REFERENCE.json`):

| Rows | Correction |
|---|---|
| MechPartFamily bracket-inner; variants bracket-inner-20/40 | integrated-grub mechanism, actual T-section dimensions and threaded depth; removed clearance-hole interpretation |
| bracket-inner-20:hole:0 / hole:1 | thread/female M4×0.7, 3.3-mm pilot; entry origins (13.5,−0.8,0) / (−0.8,13.5,0), inward axes −Y / −X |
| bracket-inner-40:hole:0 / hole:1 | thread/female M6×1, 5-mm pilot; entry origins (10.4,−2.1,0) / (−2.1,14.4,0), inward axes −Y / −X |
| bracket-inner-20/40:leg:0 / leg:1 | source-derived perpendicular rider frames and lengths, explicit corresponding fastener_feature mappings |

Those feature frames/pilots are derived from pinned source and verified against
native geometry. Gridfinity source differences have not been silently corrected
to workbench defaults; the matrix records their distinct generators and profiles.

## Inner-bracket profile compatibility (2026-11-04, CX-035)

The pinned NopSCADlib `tests/extrusion_brackets.scad` corner example now supplies
the relative placements for three native fit controls. Its default E2020t
profile gives zero measured bracket overlap with either member. Substituting
the catalogue E2020 gives 16.8000 and 15.2026 mm³ overlap. Adapting the bracket
offset for E2020's 2-mm lip instead of E2020t's 1.8 mm still gives 9.9201 and
12.8384 mm³. The profiles also differ in spar thickness and channel geometry.
The two beams do not overlap in any case.

**D-astra-11 — recommendation:** require exact profile compatibility evidence for
integrated inner brackets; `slot-B6/20` alone is insufficient. Preserve E2020t
as a distinct source identity if added to the catalogue. Do not silently replace
the current E2020 row or desk members to obtain a clear fit. These controls are
native source-derived geometry, not independent OpenSCAD/workbench equivalence;
the extrusion helper omits recess and corner-hole details. No screw preload,
capacity or solved Assembly DOF is established.

Evidence is in framework `custom/reference/bracket-slot-fit`: editable FCStd,
nine-solid STEP, measurements, source hashes and reproduction record. All nine
bodies are valid; STEP reimport and saved-model volume checks pass. Two clean
profile STEP/COMPARE outputs are byte-identical. Updated six-row comparison
matrices repeat exactly and carry these controls. All 206 module checks and
manifest conformance pass. Physical fixture/desk hardware and GUI acceptance
remain open.

## Desk solid-pair fit evidence (2026-11-04, CX-035)

`custom/freecad/desk_fit_probe.py` reopens the saved desk and checks all pairs
of final solids, including pairs within arrays. Disjoint bounding boxes are
excluded; other pairs use native BRep common volume at a 1e-7 mm³ threshold.
The default, 2040 frame and runner-envelope cases each contain 48 solids and
1128 pairs; a combined width-1400/2040/3×2-grid/plywood/two-row edit has 37 solids
and 666 pairs. All four show zero measured overlaps. Lowering the desktop 1 mm
detects eight collisions: four legs (~191.915 mm³ each), two upper long rails
(~15742.124 mm³ each) and two upper cross rails (~7599.646 mm³ each). Restoring
the expression exactly recovers the default result.

Two isolated user-profile runs give identical COMPARE bytes. Input model,
script, pinned workbench source and result hashes are recorded under framework
`custom/reference/desk/fit`. All 206 module checks and manifest conformance pass.
The saved model is unchanged. This closes the static pairwise-overlap check
for these current layouts, not the missing bracket/T-nut mountings, bearing
internals, captured runners, swept motion, solver DOF or fabrication acceptance.
The desktop screenshot remains black; GUI verification is still unavailable.

## Actual metric thread counterpart and combined F report (2026-11-04, CX-035)

The pinned Fasteners workbench now generates its actual threaded M5 `ScrewTap`
over 40 mm. A native Boolean subtracts the minor bore, measuring the groove alone
on the same scope as the anchored-offset field. Groove volume is 107.903981 mm³;
the existing native rectangular seed-field sweep is 124.262936 mm³. Polari's
N=48/64/80 samples give 111.111111/132.812500/135.000000 mm³, or
2.9722%/23.0840%/25.1112% error against the workbench groove. All exceed 2%.
The reasons are distinct: rectangular versus sloping/rounded profiles, and
coarse whole-parent grid sampling. This supports D-astra-4; no seed is relabeled
as ISO geometry or changed to force agreement.

Measured minor diameter is 4.133973 mm versus seed 4.134 mm; 47 geometric pitch
intervals measure 0.799998818–0.799998836 mm versus 0.8 mm. The workbench's
rounded cutter tip reaches 5.057803 mm versus the seed's 5 mm major diameter,
as expected from its pinned CreateInnerThreadCutter implementation. This is
the workbench geometry, not an ISO gauge certification. Both dimensional values,
tolerances and verdicts are in the combined report.

The updated `custom/reference/mathshapes/COMPARE.json` supplies the requested two-probe
deliverable, linking and checking hashes for the pad, rectangular-thread and
actual-workbench measurements. Pad delta remains 2000 mm³; the side-2-cm probe
override remains explicit. Native workbench FCStd, STEP, source manifest and
reproduction evidence are in `reference/mathshapes-iso-thread`. Two isolated
profile runs give identical STEP/COMPARE bytes. Saved-model volume is preserved.
STEP reimport is valid, with 0.011944 mm³ (0.011069%) volume change, explicitly
reported under a separate 0.1% round-trip verification knob; it is not exact
volume equality. All 206 module checks and manifest conformance pass.

Desktop access was rechecked: waking the screen shows a password prompt, not
FreeCAD. Evidence is outside the repositories at
`~/collab/mech-freecad/shots/cx035-locked-20261104T155356Z.png`. No password was
entered. GUI equivalence remains unverified.

## Native runner capture prototype (2026-11-04, CX-035)

`native_runner.py` and `runner_capture_probe.py` now provide an editable T-shaped
rider against the actual E2020 native profile, as the next input to desk runner
integration. The rail keeps the seeded E2020 geometry. The rider uses an
8×1-mm head, a 5-mm stem through the 6-mm slot, and a 14×2.5-mm outer shoe,
with 0.5-mm face/lateral clearances. These are explicit design knobs; the
133-mm rider length is derived from the default drawer depth.

At 0/125/250-mm travel the measured gap is 0.5 mm with zero overlap. Outward,
inward and lateral 1-mm displacements give 133/532/133 mm³ interference. The
outward control at 250-mm travel still gives 50 mm³ interference, corresponding
to the remaining 50-mm rail engagement. Reducing clearance to 0.25 mm changes
the measured gap to 0.25 mm without overlap; restoration recovers the baseline.
Evidence is in framework `custom/reference/runner-capture`.

Both solids are valid, STEP reimports as two valid solids, saved-model volume
is preserved, and two isolated-profile STEP/COMPARE outputs are byte-identical.
All 206 module checks and manifest conformance pass. This establishes the
prototype's selected geometric controls, not load capacity or an end stop.
Desk integration, fastening, friction, UHMWPE process and GUI acceptance remain
open; the existing desk model has not yet been substituted with this geometry.

## Source-distinct E2020t catalogue choice (2026-11-04, CX-035)

The importer now seeds E2020t at L300/L500 as distinct variants, following the
existing D-astra-11 recommendation. Its 6.2-mm slot opening, 11-mm channel,
1.8-mm lip, 1.5-mm spar, 7.8-mm central square, 5-mm central bore and 7.2×0.5-mm
face recess come from the pinned source tuple. The extrusion family adds a
source_profile axis, so E2020t and E2020 remain distinguishable despite the same
rounded B6/20 lookup key. The desk and all fixtures retain their current choices.

Audit against framework a353baaf confirms all 401 existing variant dimensions
and all 1277 existing feature rows are unchanged. The only existing variant
change is the explicit source_profile axis on the 16 extrusion rows. Two new
variants and 16 features bring totals to 403/1293. Regeneration is byte-identical;
all 209 module checks and manifest conformance pass. The named-analysis snapshot
and source/baseline hashes are in `custom/reference/extrusion-profiles`.

Comparison matrices now distinguish full snapshot metadata from geometry inputs.
mfx-1/3 report the axis_values_json change explicitly; all three fixtures retain
matching dimensions and feature rows. Historical inputs are preserved. Adding
the catalogue choice is not physical fit acceptance: native E2020t recess detail,
exact-profile mating constraints and desk hardware selection remain to be done.

The alternate GUI path was checked too: Xvfb is absent, apt download fails DNS
resolution, and xdpyinfo cannot open the shell's display :1. The connected
desktop remains password-locked. No system package or desktop configuration
was changed; GUI evidence remains unavailable.

## Desk runner integration (2026-11-04, CX-035)

The desk SlideFamily selector now switches between the bearing-envelope array
and actual mirrored native E2020 rail/T-rider pairs. Each cassette row gets two
300-mm rails and two drawer-depth riders. RunnerWidth is now derived as rail
width + clearance + shoe thickness (23 mm by default); RunnerHeight is the
20-mm rail section. The former 6×8-mm runner envelope is superseded. The rail
profile stays E2020 even when the desk frame selector is 2040. Parameter domains
and design-knob bases are explicit in the updated DESK_PARAMETERS.md.

Default three-row runner selection gives six rails and six riders, adding
1800 mm to the 9808-mm frame cut total: 11608 mm across 18 members. The combined
2040/plywood/3×2/two-row edit gives 10848 mm across 16 members. Both mirrored
riders show 0.5-mm gaps with zero overlap; editing RunnerClearance to 0.25 mm
gives 0.25-mm gaps. Positive cut/print quantities are checked against actual
solid counts, and runner cut lengths against the oriented native rails.

Saved-model selection and export are covered by desk_validation_probe.py,
including invalid dimensions and quantities that must preserve existing CSVs.
The expanded pairwise fit probe covers all solids in five layouts, including
the runner and combined runner cases. Manufacturing attachments, axial end
stops, bearing raceways, friction, UHMWPE processing and GUI acceptance remain
open; this closes the former envelope-only runner geometry gap, not those
remaining requirements.

Integration verification: two isolated-profile builds have identical STEP,
COMPARE and all three CSV files. The default bearing STEP and frame cut list
also retain their preceding hashes. Reopening and selecting runners gives
18 cut members, 12 rail/rider solids and the expected two 0.5-mm gaps. Twelve
invalid-export controls preserve existing CSVs, including negative rider print
quantity and mismatched rail cut quantity. All five full-model fit cases have
zero measured overlap (runner: 54 solids/1431 pairs; combined runner: 41 solids/
820 pairs). The deliberate lowered-desktop control still detects eight
collisions; restoration recovers the baseline. Fit reports repeat exactly.
All 206 module checks and manifest conformance pass.


### E2020t native face recess checkpoint

The optional native extrusion recess now follows the pinned source's four
face cuts. Catalogue L300/L500 remove 600/1000 mm³ within 1e-6 mm³; a half-depth
control removes 300 mm³ and restoration recovers the baseline. Existing E2020
and E2040 measured volumes remain unchanged. The bracket comparison includes
these recesses: E2020t remains clear, while both E2020 controls still interfere.
No desk profile has been substituted. Native/reopened solids and STEP imports
are valid; both probes repeat STEP/COMPARE bytes exactly with isolated profiles.
All 209 module checks pass. Independent extrusion workbench comparison, GUI
acceptance and hardware attachment remain open. Evidence is under framework
`modules/mech/custom/reference/extrusion-profiles/native/` and `bracket-slot-fit/`.


### Exact source-profile requirement in assembly checks

Inner-bracket slot features now carry `mate_axes.source_profile`, generated
from the pinned bracket tuple: E2020t / E4040t. A generic fit-check function
checks these cited axis requirements against the opposing instance's variant;
key/role catalogue lookup remains unchanged. A different identity fails the
source requirement, and absent identity is unassessed with a warning. This is
not a claim that every unlisted profile physically interferes, nor that a
matching identity establishes placement or load capacity.

The named mfx-1 fit analysis now exposes eight conflicts: four source-profile
mismatches and four existing fastening-mode conflicts. Tests cover both joint
orientations, missing identity, the 40-series distinction, and selecting the
matching 20-series profile clearing only the profile failures. Original fixture
and desk selections remain intact. Comparison matrices retain historical
measured inputs and report the current constraint-bearing feature-row changes.

Verification: all 216 module checks pass; manifest conforms. The three updated
comparison matrices repeat byte-for-byte. Missing-profile assembly controls
produce warnings, and no acceptance gate is relaxed.


### Inner-bracket grub contact checkpoint

Actual pinned Fasteners WB ISO4026 M4×6 screws now seat against the native
E2020t core at the source-derived 6.1-mm depth. Both tips have gap below 1e-7 mm
and zero measured penetration. A 1-mm over-insertion produces 9.473865 mm³
penetration per screw; withdrawal produces a 1-mm gap. Spreadsheet restoration
recovers the baseline. Smooth screw/pilot overlap is separately reported and
is not misclassified as physical thread interference. Five-solid STEP import,
saved-model volume restoration and two isolated-profile STEP/COMPARE repeats
pass. Evidence: `custom/reference/bracket-grub-contact/`. Manifest conforms.
This verifies seating geometry only: preload, capacity, GUI acceptance and desk
hardware remain open. The current desk still requests E2020/2040, so this
E2020t reference corner is not silently substituted into it.


### Derived shell mass retained as a Polari load case

`MechLoadCase:mfx-3-shell-derived` now carries the 0.22043232-kg shell with
basis `derived`, reference path/hash, volume formula and the PLA density prior.
The original 1.2-kg aggregate and 2.64-kg loaded cases remain unchanged. The
subtracted-solid centroid is (-150, 0, 13.747873633) mm in the load frame; a
new FreeCAD probe verifies both mass (1e-12 kg tolerance) and mapped centroid
(1e-7 mm tolerance) against the saved native solid. Two isolated reports repeat
exactly. Evidence: `custom/reference/mfx-3/shell-load/`; the six-row matrix
includes this shell-only match alongside the existing different-scope aggregate
comparison. All 220 module checks and manifest conformance pass. Desktop access
was rechecked and remains at the lock screen; no GUI acceptance is claimed.


### Independent extrusion workbench comparator found and measured

The bundled BIM `ArchProfile._ProfileTSLOT` provides the independent generator
missing from the earlier matrices. Its default 20×20 preset is a different
profile: at L300, 50594.130993728 mm³ versus native E2020 57574.375814769 mm³
(13.7966% relative difference). Mapping the catalogue dimensions into the BIM
proxy gives 57831.898018692 mm³: 0.4453% difference, passing the required 1%
volume gate. All tight bounding boxes are 20×20×300 mm.

The remaining 257.522203923-mm³ delta equals the four missing R1 outside
corner fillets, `4*(1-pi/4)*f²*L`, within 1e-7 mm³. BIM source leaves those
fillets as a TODO; changing FilletRadius and TnutSlotDepth has no geometric
effect in this revision. These are generator-detail differences, not bad
catalogue dimensions. No catalogue row is changed. Evidence, source hashes,
valid two-solid STEP import, save/reopen and exact isolated-profile repeats
are in `custom/reference/extrusion-workbench/`.

All three selected independent workbench volume checks now pass, and the
six-row matrices report geometry `match` with detail limitations explicit.
Matrix generation repeats byte-for-byte and manifest conforms. This closes
the previously missing headless extrusion comparator; GUI equivalence,
solved-rank DOF and physical fixture fits remain open.


### Persisted identity audit and full fixture rebuild repairs

A new audit resolves every saved PolariRow/Variant/Feature against its fixture
input and compares the values after FreeCAD reopen/recompute. It found eight
mfx-1 helper constraints naming nonexistent synthetic MechJoint rows; these now
reference their owning joint and separately carry PolariFastener. Nine copied
support objects in mfx-3 still named assembly mfx-2; they now name the owning
mfx-3-drawer-cassette assembly. All 515 objects (255/131/129) now resolve and
preserve the three fields in the Polari property group. Two isolated audit
reports repeat exactly (`custom/reference/fixture-identity/`).

Full mfx-3 rebuilding also caught an integration regression after optional
extrusion recess support: the caller forwarded zero-valued recess fields as
cutter expressions. It now supplies those options only for positive source
recess dimensions. Two full builds pass. mfx-1 and mfx-3 retain their previous
STEP bytes; mfx-3 also retains all three motion CSVs and geometry report bytes.
mfx-1's report now includes the current eight fit conflicts. Repeated travel-fit
measurements are unchanged; only the input-model hash changes. Derived shell
mass/centroid and independent extrusion reference dependencies were refreshed.
All 220 module checks and manifest conformance pass; matrices repeat exactly.
These repairs establish persisted identity validity, not GUI equivalence,
solved-rank DOF or accepted physical fixtures.


### Actual threaded-bracket M5 negative control

The C2 negative control now uses the actual source-derived M4 inner bracket and
actual pinned WB ISO4026 M4×6/M5×6 screws. Named `mech-pairing` accepts the M4
thread identity and refuses M5x0.8 against M4x0.7; the separate M4 aluminium
engagement knob still fails 4.7 versus 8 mm. FreeCAD generates valid solids for
both and detects nominal screw/pre-tap-pilot overlap for both (18.725070313 vs
51.912069707 mm³). Thus raw geometric interference cannot distinguish correct
thread engagement from the wrong thread key in this representation. This is
the requested report of what each system catches, not a claimed thread-flank
solver. The old clearance coupon remains a separately named historical control.

Evidence: `custom/reference/threaded-bracket-negative/`, including actual named
analysis inputs, saved M5 model/reopen, five valid STEP solids and exact isolated
STEP/COMPARE repeats. The mfx-1 matrix now embeds this actual-bracket control;
all three matrices repeat exactly and manifest conforms. Baseline fixture fits,
GUI and solved-rank DOF gates remain unaccepted.


### Desk angle-bracket hardware candidate, not a hidden-bracket substitution

The separate cited E20_corner_bracket is now modeled with its two slotted
flanges and triangular gussets, two source-derived M4 sliding T-nuts, and actual
WB ISO4762 M4×8 / ISO7089 M4 fasteners. Two profile controls each contain nine
valid solids and 36 measured pairs. On the specified desk E2020 profile, each
sliding T-nut overlaps by 5.168888861 mm³. With source-default E2020t, those
interferences disappear. Both cases retain 0.001428901 mm³ washer/screw-neck
interference per side; no tolerance was relaxed to hide it. All other pairs
have overlap below 1e-7 mm³. These assemblies are candidates, not accepted
fabrication designs or replacements for the requested hidden brackets.

Evidence: `custom/reference/corner-hardware/`, with two native models, valid
nine-solid STEP imports, save/reopen volume preservation, source/licence hashes
and two exact isolated-profile STEP/COMPARE repeats per case. Manifest conforms.
The results extend D-astra-11's exact-profile concern to the cited M4 sliding
T-nut. The desk's current profiles remain unchanged; selection of a compatible
fastening system, detailed washer seating and capacity remain open.


### E2020 candidate clears with cited hammer nuts and explicit washer finishing

The source M4 hammer nut (5.5-mm length, 4.5-mm total height, 3.25-mm tab)
clears E2020 where the longer sliding nut interferes. Its opposite stem corner
reliefs include the pinned source's fillet definition and 1/128-mm CSG epsilon;
the utility files are stored verbatim with verified Git blobs and GPL provenance.
With unchanged ISO7089 M4 washers, only the two washer/screw overlaps remain.
A separately labeled prototype washer, machined from that blank to a 4.5-mm
bore, removes both: all 36 pairs are below the 1e-7-mm³ overlap tolerance.
The bore is a declared machining knob, not an ISO7089 default or catalogue edit.

On reopening, changing the bore spreadsheet cell back to 4.3 mm restores the
overlap; returning to 4.5 mm clears it. Both new nine-solid cases preserve saved
volumes, import valid STEP solids and repeat STEP/COMPARE exactly. Evidence is
`custom/reference/corner-hardware/e2020-hammer{,-relieved}/`, with the combined
four-case report alongside. Manifest conforms. This establishes a local nominal
fit candidate; preload, capacity, insertion access and desk-wide fit are open.

**D-astra-12 — recommendation (plan §4 mxc-5):** use the catalogue's separate
angle bracket with cited M4 hammer nuts as the next E2020 desk mounting candidate;
carry the 4.5-mm washer-bore machining operation explicitly in its hardware list.
Keep its part identity distinct from the incompatible hidden inner bracket.
Do not rename it or silently substitute E2020t to satisfy a fit check. Validate
both frame selectors and full desk interference before calling E complete.

### CX-035 continuation: source angle-bracket catalogue frames

Corrected `bracket-corner-20/40` in the importer and regenerated catalogue:
positive-XY gusseted angle geometry, Z-centred width, outer X/Y seating faces,
inner-flange entry points (2,19.5,0)/(19.5,2,0), axes -X/-Y. Source screws.scad
provides 4.4/8.4 mm capsule diameters and extrusion_bracket.scad provides 3 mm
travel. Nominal thread lookup keys remain M4/M8; they no longer masquerade as
physical bore diameters. Removed the fit adapter's unsupported +0.5 mm clearance
fallback; missing physical clearance stays unknown.

Named-analysis hardware snapshot and native FreeCAD frame probe are under
`reference/corner-hardware/CATALOGUE_INPUT.json` and `feature-frames/`.
Both source-sized brackets pass 12 clearance samples and reject all 12 oversize
controls. Extended rays along the old hole:0 orientation intersect gussets
(57.7071/251.3081 mm³); the corrected axes clear. Saved solids reopen valid.
225 Polari checks pass (63 catalogue, 96 assembly, 41 motion, 25 analysis), and
manifest conformance passes. Current fixture matrices were refreshed; this
correction changes no existing fixture geometry or acceptance verdict.

This makes the candidate usable by catalogue identity; the desk still needs
hardware integration and a full fit rerun. D-astra-12 remains the recommendation,
with the 4.5 mm washer operation explicitly separate from ISO7089 catalogue data.

### CX-035 continuation: desk frame hardware candidate integrated

Added 16 seven-solid angle-bracket sets to the native desk: 16 catalogue
bracket-corner-20, 32 hammer M4 nuts, 32 ISO4762 M4×8 screws, and 32 ISO7089 M4
blanks with the separately documented 4.5 mm bore operation. Catalogue rows
come through named AnalysisDefinition calls. Source-derived native bracket/nut
features and pinned Fasteners proxies remain editable; expressions place the
sets at all rail ends and follow width/depth/height and the 2020/2040 selector.
HARDWARE_LIST carries quantities and the washer operation; the exporter rejects
quantities inconsistent with modeled seven-solid sets.

All five full solid-pair cases clear at 1e-7 mm³: default and 2040 each 160 solids /
12720 pairs; runner 166 / 13695; combined runner 153 / 11628; combined bearing
149 / 11026. Lowering the desktop by 1 mm detects eight overlaps; restoration
recovers the baseline. Thirteen invalid-export controls preserve existing CSVs.
STEP roundtrip retains 160 valid solids with maximum sorted per-solid volume
error 1.845e-6 mm³ against 1e-5 tolerance. Clean-profile STEP, COMPARE and all
four manufacturing CSVs repeat exactly. 225 Polari checks and conformance pass.

This advances D-astra-12's alternative candidate. It does not satisfy the literal
hidden-inner-bracket requirement or resolve the cited E2020/inner-bracket mismatch.
No preload, strength, tool/insertion access, racking or fabrication acceptance is
claimed. Desktop/cassette attachment, runner stops and bearing internals remain
unresolved; GUI acceptance remains blocked by the locked desktop.

## Handoff requirement audit — 2026-11-04, after frame-hardware integration

This audit uses the original handoff §2 acceptance text. The preceding turn made
progress (desk hardware, repeatable exports and full fit evidence). The goal is
not complete. Desktop wake on this audit again showed the lock screen; no FreeCAD
GUI observation or GUI-saved STEP comparison can be claimed.

| Requirement | Evidence inspected | Disposition |
|---|---|---|
| A(a), native versus property-built Simulation | relay/property dumps and source audit described in A | Solver properties compared; actual editor equivalence remains unverified |
| A(b), frame indexing | relay-restore REFERENCE before/after restoration and original CSV | Headless timing established; GUI animation observation missing |
| A(c), LengthMax and Distance | relay-restore REFERENCE; motion-grammar SOURCE_AUDIT | Runtime and source explain ignored limits; no fabricated GUI observation |
| A(d), grammar | motion-grammar runtime/source artifacts | Supported/unsupported functions documented, including derivative failures |
| B, three row-driven native models, spreadsheets and joints | mfx-1/2/3 scripts, FCStd, STEP and REFERENCE; fixture-identity | Present; all 515 identities resolve and survive reopen |
| B, STEP reimport/rebuild | fixture COMPARE/REPRODUCTION and native geometry records | Headless results recorded; GUI-saved STEP equality missing |
| B, solved remaining DOF 0/0/1 | pinned Assembly source and D-astra-9 | Unavailable as specified; solve success and mobility counts are not substitutes |
| C1, DOF comparison | comparison/mfx-1/2/3 | Rows present with null FreeCAD solved rank and explicit limitation |
| C2, baseline fit and deliberate M5/M4 failure | comparison plus threaded-bracket-negative | Conflicts/divergences named; actual negative control measured, no false all-clear |
| C3, three prescribed formulas | mfx-3 motion CSVs and comparison | All three agree within 1e-9 mm; force cases explicitly no-freecad-form |
| C4, shell mass versus aggregate load | mfx-3/shell-load and comparison | Derived shell case agrees; original 1.2/2.64 kg aggregate remains separate scope |
| C5, native BOM versus composition | three fixture COMPARE files and comparison | Part quantities match |
| C6, screw/extrusion/bin workbench geometry | fasteners, extrusion-workbench, gridfinity and comparison | All selected volume differences below 1%; differing shape details remain named |
| C, corrected rows through importer | catalogue history and selftests | Source geometry fields corrected through regeneration, with records in findings |
| D, bins/plates and every requested constant | gridfinity COMPARE/REFERENCE/REPRODUCTION | Required sizes measured; differences named; no unsupported lid generator invented |
| E, parameter contract and model/list edits | desk DESK_PARAMETERS, COMPARE, VALIDATION, REPRODUCTION | Eleven edit scenarios, cut sums and four CSVs verified; 13 invalid-export controls |
| E, literal extrusions + hidden inner brackets + T-nuts | bracket-slot-fit, bracket-grub-contact, corner-hardware, D-astra-10/11/12 | Not met: cited hidden bracket is a tapped grub-screw component and conflicts with selected profile/stack. Angle candidate is explicitly a different part |
| E, slide-family selector | desk and runner-capture | Both requested choices selectable; native runner capture measured; bearing slide uses catalogue envelope |
| F, exactly two bridge comparisons | mathshapes COMPARE/REFERENCE | Pad within 2%; thread divergence quantified and explained by profile/discretization; no acceptance redefinition |
| G, findings, proposed fields, corrected numbers and decisions | this findings file and plan sections 2/4 | Present and updated; no external decision assumed |
| Loop, pinned engine and source provenance | selected primary REFERENCE/SOURCE files | FreeCAD 1.1.4/revision recorded; primary artifact hashes verified in this audit |
| Loop, tests and manifest | latest 63/96/41/25 checks; manifest conform | 225 pass; conformance ok |
| Loop, replies after A–C and at end | handoff §3.6 | Pending; neither milestone has been declared accepted |

Do not expand the remaining task into a fabrication certification programme:
strength, preload, insertion access, additional fastenings and end-stop design
are disclosed limitations, not additional acceptance gates invented here. The
literal hidden-bracket selection still requires resolution, and the desktop and
solved-rank gates remain genuine blockers. Recommendations already recorded in
D-astra-9/10/11/12 identify the required decisions without making them for Dustin.

End-of-run disposition: the remaining lock-screen/GUI, solved-rank and literal
hardware gates have persisted across the last three goal turns. Independent
headless implementation and evidence corrections are now exhausted for this
handoff; changing the requested components or accepting a substitute rank
method requires the recorded decision. No active build/test process remains.
The goal is blocked, not achieved. An end-of-run report is being placed in the
authorized local `~/collab/codex-outbox/` channel under CX-035; delivery to another
session is not inferred from creating the file.

This audit also repaired the corner-feature probe's REFERENCE contract: the
script now emits FreeCAD runtime, date, machine, helper/script hashes, and
resolvable per-file paths. Canonical and clean-profile comparison bytes repeat
exactly; both new reference manifests resolve and verify. No geometry conclusion
changed.


## Native GUI continuation — isolated display, 2026-11-05 UTC

The physical desktop remains locked, but a private Xvfb display now runs the
actual FreeCAD 1.1.4 GUI with Qt xcb. This changes the next action: native task
panels can be exercised and rendered without changing the user's desktop.
Framework commits 829d8201/b8aa2651 add `freecad/gui_relay_probe.py` and
`reference/gui-relay/` (screenshot, native FCStd, REFERENCE, reproduction notes).
The native Simulation command is activated, its task-panel settings edited,
Generate clicked, and the frame slider moved. Motion creation currently uses
the panel method, so Add-motion editor and animated playback remain unverified.

At frames 0/1/2/31, native positions are 20/0/10/300 mm and agree with the
property-built helper within 1e-9 mm. Frame 31 visibly reads 3.10 s while solver
time is 3.0 s. Enabled LengthMax 250 mm is exceeded; Distance remains 0 mm.
The native object has a Python Proxy and LockDynamic settings; the helper lacks
those and defaults to 10 fps rather than native 30 fps. They are not identical.
The direct helper comparison ran in the GUI interpreter; independent headless
restoration of this newly GUI-created file remains the next verification.

All 225 Polari checks and manifest conformance pass. Script/helper/artifact
hashes were verified. The prior blanket GUI blocker is narrowed by this actual
rendered evidence; fixture GUI STEP export, animated playback and editor checks
remain open. Solved-rank and literal hidden-bracket decisions remain unresolved.
No overall acceptance or completion is claimed.


### Native editor, playback and independent restore — 2026-11-05 UTC

Framework 26f16bd8 extends the isolated native GUI evidence. The Add Motion
button opens the actual editor; entering `100*time`, Help and OK creates the
Motion. The rendered help documents linear, quadratic, harmonic, exponential,
smooth-step, square-impulse and ramp-top-impulse examples; labels/tooltips are
retained alongside the screenshot in `reference/gui-editor/`. Runtime grammar
limits remain as measured previously; help examples alone do not prove support.

Native Play Forward emits observed frame changes and Stop halts the timer.
Observed positions match (frame−1)×10 mm to less than 1e-9 mm. Both the initial
native task-panel file and editor-created file were then opened by FreeCADCmd
with GuiUp=0, without proxy replacement or document writes. Each generates 32
frames and exactly reproduces its recorded GUI positions (maximum error 0 mm).
See `reference/gui-relay-restore/` and `gui-editor-restore/`.

The headless restoration is nevertheless degraded: importing the native
CommandCreateSimulation module raises NameError for QtCore in the task-panel
class definition, leaving both Simulation and Motion proxies None. Persisted
properties still drive the C++ solver. Kinematics passes and proxy restoration
fails are separate verdicts; process exit 0 is not treated as full restoration.
This is a concrete ingest/coverage gap, not a reason to replace the saved objects
silently. Proposed field for plan §3.6: retained object proxy-restoration status
and import diagnostics alongside geometry/kinematic coverage.

This resolves the outstanding editor/playback observations and independently
reproduces GUI-created motion headlessly. It does not prove physical-desktop
operation, GUI STEP equivalence, solved-rank availability or the literal bracket
selection. All 225 checks and manifest conformance pass; source/artifact hashes
verified. The full handoff remains incomplete.


### Native fixture export baseline — 2026-11-05 UTC

Framework cb91badf corrects the recent screenshot-storage mistake: current-tree
screenshots have been removed from Git and regenerated under the handoff's
`~/collab/mech-freecad/shots/gui-relay/` and `gui-editor/` paths. References retain
absolute paths and hashes. GUI probes and independent restoration were rerun;
kinematic results and failed proxy restoration are unchanged. Older commits
still contain the inadvertently committed screenshots; history was not rewritten.

Framework 47962a65 then exercises actual Std_Export dialogs for all three fixture
files, selecting their instance App::Parts and STEP with colors, with Export
invisible objects disabled. `reference/gui-step/` is explicitly a failing
baseline, not new canonical STEP geometry. GUI exports contain 0/0/0 solids
versus headless 11/2/5, with null GUI volumes; raw and timestamp-normalized hashes
both differ. Screenshots are in `~/collab/mech-freecad/shots/gui-step/`.

The selected parts open hidden. GUI recomputation also exposes 12/4/4 joint
object errors: redrawJointPlacements is called on an int view-provider proxy.
This contradicts native GUI readiness, despite valid headless shapes. Source
FCStd documents were not modified. Native initialization/visibility and joint
view-provider setup need repair, followed by a new GUI export comparison. The
225 passing checks and manifest do not cover these GUI failures. Do not claim
B accepted or substitute exporting construction history for finished parts.


### Native GUI initialization persists — 2026-11-05 UTC

Framework 286b7e34 adds `native_gui.prepare(doc)`: native JointObject view
providers are attached before being published as Proxy; finished-part visibility
is derived from the feature graph, with ambiguous terminal solids refused. No
geometry, joint references or custom saved proxy types are substituted. Native
GUI-finished files and exports are in `reference/gui-step-prepared/`.

A separate GUI process and fresh config reopened those saved files with no repair
helper and exported them through the same native dialog. All three retain their
native view providers and finished visibility, with zero invalid joint objects.
STEP exports now contain 11/2/5 solids with aggregate volume relative error below
2e-14. Screenshots remain external under shots/gui-step-prepared and
shots/gui-step-reopened. The explicit GUI finishing stage is not yet integrated
into the canonical headless fixture generation pipeline; those originals remain
unchanged. See the saved copies rather than claiming the originals repaired.

Independent FreeCADCmd checks expose another failure in BOTH original headless
and GUI exports: mfx-1 solids 7–10, the four screws, fail `isValid()` and `check()`
reports Self-intersecting wire / Unorientable shape. Native builder validity and
aggregate volume checks had missed this STEP serialization/import defect.
mfx-2 and mfx-3 exported solids are valid. Evidence is in gui-step-validity.

Raw and timestamp-normalized GUI/headless STEP bytes still differ. Therefore B
is not accepted: remaining work includes screw STEP validity, common export
serialization, and generation-pipeline integration, in addition to the previously
recorded solved-rank limitation. All 225 checks and manifest conformance pass;
these passing checks do not erase the explicit STEP failures.


### Screw STEP geometry repaired — 2026-11-05 UTC

Framework a9baa0f9 isolates the failure to the rounded head torus. Local/world
placement, refinement, writer precisions and Shape.fix tolerances did not repair
the old export. Native screw volume was 257.818689100494 mm³, but STEP reimport
was invalid and measured 241.743999540297 mm³: aggregate fixture volume had hidden
a 16.07468956 mm³ loss per screw. `reference/screw-step/` retains the controls.

Changing the torus meridian from -180..0 to -90..90 degrees preserves the native
exterior exactly by Boolean symmetric-difference volume (0 mm³) and preserves
native volume. Imported STEP is valid with 5.30325e-8 mm³ volume difference.
A different valid alternative, 0..180 degrees, changed the exterior by 2.58170
mm³ and was rejected. Catalogue dimensions/rows did not change.

The analytic screw helper now uses the equivalent outer meridian. mfx1.py also
requires valid STEP solids and per-part relative volume error below 0.1%, so an
aggregate-only comparison cannot hide this failure again. Two clean-profile
canonical builds yield identical normalized STEP/COMPARE bytes. All 11 STEP
solids validate; maximum per-part relative volume error is 2.05697e-10.

Actual native GUI exports after preparation (`reference/gui-step-fixed/`) now
validate for all three fixtures with 11/2/5 solids and aggregate relative volume
error below 2e-14 versus current headless files. Canonical identity audit, screw
reproduction, extrusion/WB evidence dependencies and six-row matrices were
refreshed. All 225 checks and manifest conformance pass; artifact hashes verified.

Exact GUI/headless STEP hashes still differ, including after timestamp-only
normalization: GUI uses the colored assembly exporter and current headless
scripts flatten finished shapes through Part.export. That serialization gate,
native GUI finishing integration, solved-rank reporting and the literal hardware
decision remain open. Historical failure directories are retained explicitly;
they describe prior artifacts, not the repaired current mfx-1 export.


### Headless builders now emit native GUI state — 2026-11-05 UTC

Framework af83de9d integrates the GUI-state fix into mfx1/2/3 rather than requiring
an interactive repair pass. Their common save path adds native GuiDocument.xml
visibility, native JointObject view-provider encodings and a bounds-derived camera
while FreeCADCmd remains GuiUp=0. The schema and null proxy-state encoding come
from pinned 1.1.4 GUI-produced documents. No geometry or custom saved Python proxy
class is substituted. Existing GUI metadata is refused rather than overwritten.

The archive audit preserves every pre-existing ZIP member byte-for-byte and checks
that a repeated metadata write refuses and preserves the whole archive hash.
Current canonical fixtures were rebuilt on fresh profiles. STEP and COMPARE bytes
remain equal to the preceding headless builds. A separate fresh GUI process opened
these exact canonical files without calling any repair helper: all three export
valid 11/2/5-solid STEP models, no invalid joint objects and no GUI metadata read
errors. Evidence is in gui-state-audit and gui-integrated-build; screenshots remain
external. This resolves the canonical GUI-initialization integration gap.

Model hashes changed because GUI metadata is now embedded. The derived-shell
provenance test correctly failed until its reference pin and probe input were
refreshed; no mass, density or geometry changed. Identity, drawer-fit and shell
measurements, comparison dependencies, all 225 checks and manifest now pass.

The exact GUI/headless STEP byte gate remains open. An exploratory use of the same
Import exporter showed that headless output still omits GUI styles and changes
some floating-point direction serialization; this is not accepted as equality.
No styling or coordinates were stripped to manufacture a passing comparison.


### Desk GUI/headless Spreadsheet edit parity — 2026-11-05 UTC

Framework 2a33fa23 extends the common native GUI metadata save path to the desk's
ManufacturingFinal objects. The prior canonical file opened with finished objects
hidden; the rebuilt canonical file opens with all 35 final objects visible.
Independent GUI and FreeCADCmd runs edit actual Spreadsheet cells and export all
four existing CSV lists. This is programmatic Spreadsheet.set in a native GUI
process, not simulated human typing. External screenshots and their hashes are
recorded under desk-gui-edits; no screenshots enter the repository.

Five cases (default, width 1400 mm, grid 3×2, runner, restored) have identical GUI
and headless CSV bytes, parameters, drawer dimensions and solid counts. Grid
swaps the default 2×3 layout: drawer dimensions change from 91×133 to 133×91 mm,
while cell counts and current list quantities remain equal. Geometry-derived cut
lengths independently equal the CSV sums: 9808/10608/9808/11608/9808 mm. Solids
are 160 except runner 166. No invalid objects or hidden final objects were found.

Evidence: reference/desk-gui-edits/COMPARE.json, desk-headless-edits/REFERENCE.json,
desk/GUI_METADATA_REBUILD.json and the four-document gui-state-audit. The rebuild
preserves prior STEP, eleven-scenario COMPARE and CSV bytes. Prior full fit/refusal
suites remain historical and were not rerun. Refreshed STEP_CHECK confirms 160
valid solids with maximum sorted per-solid volume error 1.845e-6 mm³, below 1e-5.
All 225 mech checks and manifest conformance pass; current provenance hashes were
checked against the scripts/model and external screenshots.

This closes the desk visibility and tested Spreadsheet edit/list parity gap.
It does not close exact GUI/headless STEP bytes, native solver rank reporting,
the literal hidden-inner-bracket choice, or missing manufacturing details.
At that increment the print list had quantities/materials only; the dimensioned-export increment below addresses that limitation.
No fabrication or strength acceptance is claimed.


### STEP export-path isolation — 2026-11-05 UTC

Framework 70686148 records reference/flat-step-parity. The same Part.export
geometry-only procedure runs in fresh GUI and FreeCADCmd profiles after opening
and recomputing the canonical fixtures. Every selected part is its unique finished
feature transformed by the instance placement. All three raw STEP pairs differ;
all three pairs match after replacing only FILE_NAME timestamps. Both runtimes
produce valid 11/2/5-solid models. Files, input models, versions and probe hashes
are recorded; comparison verifies actual artifact hashes before equality checks.

This narrows the discrepancy to export/rebuild paths rather than GUI runtime
alone. It is not a replacement for native colored Std_Export evidence or proof
of fresh-builder versus GUI-saved STEP equality. Reopened exports also differ
from builder exports (observed tiny coordinate values and exporter-generated
product names); no coordinate/style/identity normalization was applied to force
agreement. Raw files are retained. The strict byte gate remains open.
All 225 mech checks and manifest conformance pass for this increment.


### Geometry-derived print specifications — 2026-11-05 UTC

Framework 2880211e adds per-solid model-axis X/Y/Z dimensions, volume and source
object name to PRINT_LIST.csv. This fixes a real omission: a 2×3 → 3×2 grid edit
previously left the print CSV unchanged despite different plates/fronts. The plate
now changes 84×126×4.75 → 126×84×4.75 mm and front width 116.4 → 158.4 mm.
Measurements are reported to 1e-6 mm and 1e-6 mm³; geometry is unchanged. Full
floating precision initially failed default-restoration CSV equality because of
sub-tolerance recomputation noise, motivating this explicit reporting precision.

Every solid grouped under one print row must agree in dimensions and volume to
1e-6; mixed-size rows are refused before any CSV is replaced. All 14 refusal
controls pass, including a compound of differently sized boxes with a correct
quantity of two. Existing CSV hashes remain unchanged on refusal. Quantity zero
still identifies an unselected candidate, and UHMWPE process remains unresolved.

Independent GUI/FreeCADCmd five-case exports match all four CSVs byte-for-byte,
including restored defaults. Evidence: desk-dimensional-gui (including archived
input.FCStd and VALIDATION.json), desk-dimensional-headless. Screenshots remain
external and hashed. The full canonical builder rerun changes only print fields
in numerical scenario comparisons; all non-print fields, STEP, cut/panel/hardware
CSV bytes match the preceding build. Refreshed STEP_CHECK and four-document GUI
archive audit pass. PRINT_DIMENSIONS_REBUILD.json distinguishes this new model
from prior-model GUI/refusal evidence; historical references are not relabeled.
All 225 mech checks and manifest conform pass. CSV uses Python csv's CRLF format;
whitespace verification passes with Git's cr-at-eol setting.

This improves the E manufacturing contract without claiming resolved hidden
brackets, physical fastening, print-process validation or exact STEP byte equality.


### Native Gridfinity generation and regeneration — 2026-11-05 UTC

Framework 1c8aff7d adds gridfinity_gui_probe.py and gridfinity_gui_compare.py with
reference/gridfinity-gui. Pinned workbench native CreateSimpleStorageBin and
CreateBaseplate commands generate bins 1×1×3, 2×2×6, 3×2×6 and plates 2×2, 3×2.
Size properties are assigned programmatically in the GUI; no keyboard interaction
is claimed. All five native ViewProviderGridfinity objects are visible and saved.
External screenshots show the native workbench; 3×2 bin/plate images were inspected.

A fresh FreeCADCmd process opens each GUI save, touches its object, and recomputes
through the saved native application proxy. GUI creation and headless regeneration
both exactly match existing independent gridfinity_workbench.py baseline volumes,
bounds and compared properties: zero measured deltas, one valid solid each, no
invalid objects. Each STEP reimport is valid and within 1e-5 mm³ of native volume.
GUI/headless STEP strings match after timestamp-only normalization, but raw files
differ in all five cases. No coordinate or style stripping is applied.

This resolves the missing native generation/regeneration evidence for D's five
required sizes; it does not waive the global raw-byte gate or overwrite prior
catalogue/workbench differences and absent lid-generator evidence. Full A–G is
still incomplete. All 225 mech checks and manifest conformance pass. Models,
STEP pairs, references and comparisons are hashed; screenshots remain external.


### Native MathShapes counterpart GUI evidence — 2026-11-05 UTC

Framework 953f885e adds mathshapes_gui_probe.py and mathshapes_gui_compare.py,
with reference/mathshapes-gui. The existing constrained pad sketch/cylinder is
opened, its old final pad removed, and native PartDesign_Pad invoked. Qt keyboard
events enter 5 mm in the task-panel length field and click OK; the captured field
reads 5.00 mm. The accepted feature is reconnected to the existing Spreadsheet
expression and retains Polari row/anchor metadata. Sketch/cylinder construction
itself is not claimed as interactive. The new pad delta is exactly 2000 mm³,
matching Polari; total volume differs from the prior analytic result by 1.82e-12.

Native FSScrewTap creates the M5 modeled 40-mm cutter. Its settings and minor bore
are assigned programmatically, followed by native Part_Cut. Groove volume is
107.90398071218 mm³, identical to the prior workbench reference. Direct section
measurement gives minor diameter 4.1339729464 mm; measured pitch intervals range
0.7999988181–0.7999988361 mm. Major diameter and pitch observations also match the
prior reference. The rectangular Polari field's three sampled removed-volume
comparisons remain divergent with the same documented profile/discretization
reasons; no field or catalogue values were changed to manufacture agreement.

A fresh FreeCADCmd process opens both GUI saves, touches shape-bearing objects,
and recomputes native features/proxies. Both regenerated volumes match original
references; the pad delta and thread diameter/pitch checks pass. Models are valid
single solids and STEP volume round trips pass the existing 0.1% check. Raw STEP
pairs differ. Thread timestamp-normalized content matches; pad retains tiny
Cartesian-point differences, preserved verbatim. OCCT trailing whitespace is also
retained in raw artifacts; source/JSON/docs whitespace checks pass separately.

Final external screenshots show the full thread and the native Pad preview with
5 mm entered; camera transitions are allowed to settle before capture. One final
headless attempt ended with signal 143 and no fresh reference; after confirming
that process was gone, a fresh-config retry completed and all current hashes were
verified. No incomplete-attempt reference supplies acceptance evidence.
All 225 mech checks and manifest conformance pass. This closes missing native
counterpart GUI observations, not the global exact-byte, solved-rank or literal
hardware gates. Full A–G remains incomplete.


### Current requirement/evidence checkpoint — 2026-11-05 UTC

`custom/freecad/handoff_audit.py` records 27 scoped requirement items under
`reference/handoff-audit/REFERENCE.json`, with hashes of 60 indexed artifacts,
all current comparison-matrix dependencies, source documents and test logs.
All 225 mech checks and manifest conformance pass. This is an integrity/scope
checkpoint, not a substitute for executing geometry tests. Each entry distinguishes
verified observations, recorded results, explained divergence and unmet gates.

The current top table now reflects native relay editor/playback observations;
the physical screen lock is no longer listed as a GUI-work blocker. The MathShapes
aggregate now validates the new GUI/headless artifacts and external screenshots,
then publishes scoped command/regeneration observations instead of its stale
ambiguous gui_verified=false flag. The raw-step-byte gate stays false. The
rectangular field comparison remains divergent with its recorded explanation.

Hard outstanding requirements remain the specified native solved-rank report,
exact GUI/headless STEP bytes, and the literal hidden-bracket design instead of
the angle-bracket candidate. Fit/mass divergences are recorded comparisons with
scope and reasons; prototype mounting/process/strength limitations do not become
new fabrication-certification gates invented by this audit. Existing decisions
D-astra-3/9/10/11 carry the relevant recommendations. A–G is not marked complete,
and no requirement is waived by matching geometry, test counts or artifact hashes.


### Native rotation save/restore isolation — 2026-11-05 UTC

`rotation_roundtrip_probe.py` runs 18 fresh FreeCADCmd processes: six native
10×3×20-mm boxes, each built, reopened, and reopened with explicit native
regeneration. The direct OCCT writer sets its header before writing; no STEP
output is rewritten. Raw STEP is unchanged after restore at 0°, 45° and 135°,
but changes at 90°, 180° and 270°. Touching and recomputing the box restores the
original raw STEP hash at all six angles. Object placement quaternions survive;
the stored shape representation introduces the tiny coordinate/direction drift.
Every STEP reimports as one valid solid of 600 mm³ within 1e-8 mm³.
`reference/rotation-roundtrip/REFERENCE.json` records the measurements and hashes.

A separate full-fixture experiment used symbolic `sin(angle deg)` / `cos(angle
 deg)` placement expressions to avoid expression serialization truncating
Python-generated literals. Reopening GUI saves still changed mfx-1/mfx-3 STEP;
explicitly touching all shape-bearing objects and recomputing made all three
fixture exports byte-equal to their GUI exports through the same direct writer.
`FIXTURE_EXPERIMENT.json` indexes the external inputs, patch, scripts and outputs.
The symbolic edits are retained as an experimental patch, not promoted to the
canonical builders until their reference/dependency graph is regenerated.

This is a concrete path toward the byte gate, not its completion: the direct
writer is geometry-only and does not prove native colored assembly-export
parity. Canonical builders and all required GUI/headless outputs still require
integration and verification. Existing solved-rank and literal hardware gaps
remain. All 225 mech checks and manifest conformance pass for this increment.


### Shared native STEP exporter integrated into fixture builders — 2026-11-05 UTC

The three fixture builders now call `native_step.export_shapes` after explicit
native feature regeneration. Their profile placement expressions retain symbolic
trigonometry; mfx-3 can take `CX035_MFX2_MODEL` to consume the fresh mfx-2 baseplate
instead of silently reusing a previous reference. The exporter sets AP214/mm,
fixed header metadata and stable Polari product identities in OCCT before writing.
It no longer rewrites exported STEP text. Explicit product IDs also remove OCCT's
process-wide product counter, which otherwise changes repeated GUI exports.

Fresh builds under `~/collab/mech-freecad/canonical-step/` are checked by
`fixture_step_probe.py` in native GUI and on headless reopening of GUI saves.
Each path exports twice in one process and requires exact raw hash equality with
the builder. All three fixtures pass; mfx-3 uses the freshly built baseplate.
Native per-part reported volumes are unchanged from the previous references.
Five negative exporter cases preserve the existing file; repeat export bytes and
writer settings restoration are verified. Reimport validation requires one valid
solid per product and per-solid volume error no greater than 0.1%.

`reference/canonical-step-build/REFERENCE.json` indexes the candidate build and
GUI/headless evidence. Existing mfx reference folders remain historical outputs
until their fit, motion, mass, identity and comparison dependencies are regenerated
and promoted together. This increment implements the measured export path; it
does not silently relabel old references as its outputs. Colors/assembly hierarchy
are outside this geometry-only STEP contract, not an additional invented handoff
gate. The requested raw-hash criterion is measured for these candidate outputs;
full A–G completion and canonical-reference promotion remain outstanding.


### Canonical fixture promotion and dependency refresh — 2026-11-05 UTC

The exact-byte fixture outputs are now canonical in `reference/mfx-1`, `mfx-2`
and `mfx-3`. Their measured candidate inputs/outputs remain indexed in
`canonical-step-build/REFERENCE.json`, whose promotion flag checks the actual
canonical FCStd, STEP and reference hashes. The previous reference folders are
preserved outside the repository under `~/collab/mech-freecad/canonical-promotion/previous`.

Regenerated evidence includes all three prescribed motion comparisons, sampled
drawer travel fit, derived shell mass/centroid, 515 identity checks, the independent
extrusion workbench comparison, and all six-row matrices. The shell load's source
reference hash was updated; its numeric mass and centroid were not changed.
BOM/geometry and prescribed motion verdicts remain matching; fit divergences,
different-scope aggregate mass and unavailable native solved-rank DOF remain
explicit. No historical measurement was made current by editing its hash alone.

The handoff audit now marks B.exact-STEP verified against promoted raw bytes.
Global byte reproduction remains partial: Gridfinity, desk and MathShapes need
the measured shared export workflow applied and checked on their outputs. Native
solved-rank and literal hidden-bracket requirements remain unresolved. This
promotion does not declare A–G complete.


### Gridfinity raw STEP reproduction verified — 2026-11-05 UTC

`gridfinity_workbench.py` and the native GUI probe now use `native_step` with
stable per-object identities and native regeneration. Five individual fresh-build
exports are indexed in the Gridfinity reference; the native GUI commands and
headless regeneration of their saves produce exactly the same raw bytes for all
five required sizes. The combined seven-part baseline export, including magnet
plate and catalogue-parameter diagnostic bin, also matches after GUI save and
headless regeneration. No STEP text is rewritten. Geometry/property comparisons
remain independently checked against the fresh workbench measurements.

The five GUI models, their STEP pairs and the combined model/STEP pairs are now
canonical under `gridfinity-gui`; the baseline canonical workbench model/STEP is
refreshed too. The constant comparison records and named style/lid limitations
are unchanged. The only numerical baseline-report change is approximately
6e-11 mm³ in reimported aggregate STEP volume. New external 3×2 bin and plate
screenshots were inspected; old screenshots and references remain archived.

The six-row fixture matrices were regenerated against the current Gridfinity
comparison hash. The handoff audit verifies individual fresh-part files and raw
GUI/headless STEP hashes. Gridfinity joins the three fixtures as raw-byte verified;
desk and MathShapes remain to be converted and checked. Full A–G is not complete.


### MathShapes counterpart STEP bytes verified — 2026-11-05 UTC

Fresh `mathshapes_pad.py` and `mathshapes_iso_thread.py` builds now use the shared
native STEP writer after feature regeneration. The pad input was re-exported
through the named Polari analyses. Native GUI work repeats the 5-mm Pad task
input/OK and the Fasteners tap plus Part Cut commands. Both GUI STEP files equal
the independent fresh-build outputs exactly, and forced headless regeneration of
the GUI saves produces the same raw bytes. No output-text normalization is used.
New pad and full thread screenshots were inspected and remain outside the repo.

Canonical pad/metric-thread and GUI references are refreshed. The aggregate now
checks fresh-reference hashes and actual STEP hashes across all three paths;
`gui_evidence.raw_step_byte_gate_passed` is true. The former timestamp-normalized
pad REPRODUCTION record is explicitly historical and points to its archived
inputs and the current comparison. Pad volumes/edit checks and thread pitch,
diameters, groove volume and field-comparison verdicts are preserved. Tiny native
restore/reimport numerical changes remain within the existing tolerances.

The rectangular field's 2% comparison still diverges with the named profile and
sampling reasons; matching native counterpart STEP bytes does not change that
scientific comparison. Desk is now the remaining global STEP workflow conversion.
Native solved-rank and literal hidden-bracket requirements remain unresolved;
A–G is not declared complete.


## Desk raw STEP and CSV parity — 2026-11-05

`desk-step-parity/REFERENCE.json` indexes the promoted fresh canonical model,
five GUI Spreadsheet API cases (default, width, grid, runner, restored), and
headless regeneration of each saved GUI model. Every case has identical raw
STEP and all four CSV lists across GUI/headless paths. Default and restored
STEP also equal the fresh build. The fresh default lists remain byte-identical
to the prior canonical lists. Screenshots remain external under
`~/collab/mech-freecad/shots/desk-exact-final-gui/`. This is API-driven GUI
editing, not keyboard/cell-editor coverage.

The first attempt exposed native quaternion serialization drift: GUI save/reopen
changed composed rotations, producing tiny direction-coordinate differences.
The generator now retains its original full-precision rotation parameters in
`GeneratorRotationQuaternion` string properties (424 placed objects), restores
those parameters before regeneration, and exports through the shared native
STEP writer. Three diagnostic save/reopen cycles produced identical STEP; the
final five-case run then passed. This preserves generated input parameters; it
does not round geometry or rewrite STEP output. Invalid stored parameters fail
before export: seven malformed/nonunit cases preserve the existing STEP.

The refreshed 160-solid default STEP roundtrip has maximum sorted world-space
bounding-box error 1.000000082740371e-7 mm and volume error
1.8449791241437197e-6 mm³, below the explicit 1e-5 comparison tolerances.
Fourteen manufacturing-list refusal cases preserve existing CSVs. The historical
`PRINT_DIMENSIONS_REBUILD.json` remains linked to archived prior model/STEP,
not relabeled as a measurement of the new canonical build.

Required fixture, Gridfinity, MathShapes counterpart and desk STEP byte gates
now pass. Literal hidden-bracket/profile compatibility and native solved-rank
reporting remain unresolved; this increment does not claim A–G acceptance.


## Saved fixture structure checkpoint — 2026-11-05

The handoff audit now reads each current canonical FCStd Document.xml directly.
It records one parameter Spreadsheet per fixture: 60/21/57 aliases and
100/46/56 objects with native expression records for mfx-1/2/3 respectively.
All twelve input joint rows have exactly one native joint with the expected
instance pair and Fixed/Slider type; mfx-1 additionally has eight fastening
constraints tied to those rows. The drawer slider saves enabled 0/250-mm limits.
`handoff-audit/REFERENCE.json` includes the actual aliases, expressions, mappings,
limits and current model hashes. This verifies saved structure, not connector
geometry, complete parameter sensitivity or the unavailable solved-rank report.

The main plan's section 2 and mxc-3 row now distinguish current raw STEP parity
from historical failing probes. DESK_PARAMETERS documents the shared native
STEP export and static generator-rotation parameters; manually repositioning
parts is outside its supported spreadsheet-input contract. All 225 mech checks
and manifest conformance pass after the audit change.


## Current comparison and solver-source audit — 2026-11-05

Rebuilding all three six-row matrices through the current named Polari analyses
reproduces their committed COMPARE.json files byte-for-byte. The handoff audit
now checks this directly on every run. All rows retain their paired values,
tolerances and reasons; static-fixture motion/mass and force-driven motion are
explicit no-counterpart cases. The derived 0.22043232-kg shell remains separate
from the 2.64-kg loaded aggregate. Fit divergences remain findings, not hidden
passes or a reason to silently alter the input fixtures.

All 21 files in `motion-grammar/SOURCE.json` were rehashed and copied from the
original temporary source cache to `~/collab/mech-freecad/pinned-source/`. The
audit now validates their recorded hashes and sizes. Direct inspection again
finds lastDoF initialized and set only to component-count times six; native GUI
source says solver status reporting is unimplemented. The requested native
solved-rank result remains unavailable, rather than an untested inference from
solve return zero. This source check is not a rebuild of the pinned binary.

Completion remains unproven: B/C require the unavailable native solved-rank
report, and E's literal hidden bracket/profile/fastening combination requires
the D-astra-10/11/12 selection decision. A substitute angle bracket or independent
rank method cannot close those requirements without revising the contract.


## Blocked handoff disposition — 2026-11-05, after current-evidence audit

The last three goal turns made verified progress: saved fixture structure, current
comparison reproduction and pinned-source integrity are now checked directly.
The same acceptance blockers remained throughout, and the latest inbox review
contains no revised CX-035 decision. Current audit hashes verify 257 indexed
artifacts and all cited evidence/documents; tracked worktrees were clean before
this disposition. All required STEP workflows and desk CSV edit comparisons
have measured byte equality. Latest checks remain 225/225 plus manifest OK.

The remaining impasse is specific:

1. **B/C native remaining-DOF report (D-astra-9):** the pinned build does not
   expose a post-solve geometric-rank result. A reported mobility count, solve
   return zero or new independent rank method would not satisfy the named gate.
   Resolution requires an explicit revised acceptance method or an upstream
   reporting implementation with a new pinned verification run.
2. **E literal hidden bracket + selected profiles/fastening (D-astra-10/11/12):**
   the cited inner bracket uses integrated grub screws and does not fit the
   selected E2020 profile/legacy cap-screw/T-nut stack. The measured angle-bracket
   candidate is a different part. Resolution requires an explicit compatible
   profile/fastening selection or acceptance of that distinct candidate; neither
   is silently substituted into the requested prototype.

The GUI lock is no longer a blocker because native private-display observations
and saved-model/headless reproductions are complete for the tested workflows.
Fit divergences, source/workbench differences, native proxy restoration failure
and physical prototype limits remain disclosed findings; they are not converted
into fabricated passes or extra fabrication-certification gates. No active
FreeCAD job remains to wait on. Further repetition of the same passing checks
cannot resolve these two requirements. CX-035 is therefore handed back **blocked,
not complete**, with its original A–G scope intact. Authorized report:
`~/collab/codex-outbox/2026-11-05-CX-035-current-blocked-handoff.txt`.
