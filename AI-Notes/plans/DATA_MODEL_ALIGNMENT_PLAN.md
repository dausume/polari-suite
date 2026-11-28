# Data-model alignment for a later electronics merge (dma) — sub-plan F of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

Status: **PLAN.** Do this BEFORE the printed-furniture proof (sub-plan G). Build no electronics features. Only make sure
today's mechanical rows can later carry boards, wires and electro-mechanical joins without a schema rewrite.

His words (2026-11-28): "We do not want to do everything to merge electronics and mechanics until after we proof
mechanics at least sort of works with some furniture model assembly and animation anyways. But what we want to do is
re-align the data models so we are capable of doing that merge later, and keeping it in mind that is an end goal."

## 1. Alignment items (each small, each with a selftest)

| # | item | why (the later merge needs it) | change now |
|---|---|---|---|
| F1 | **Finish the one material model for printing** (sub-plan A): mat-3 (wax / MSM scale-row L0 values, appearance), mat-4 (printing / casting process rows → process sections; PrintProfile and printable reference classes → process@fdm-print values) | printed furniture needs PLA / PETG / PA process facts and printed-orientation properties; electronics later needs solder, copper and FR-4 in the same model | migrate, with parity tests |
| F2 | **Manufacturing capabilities as rows, for every tool, not just printers** (`ManufacturingCapability`; full model in §1a) | every part must be able to answer "can the tools we have make me, in how many pieces, and if not, which tool would"; electronics later adds pick-and-place / reflow / hand-solder the same way | new rows + a feasibility analysis; seed printers from the existing Voron PrinterDefinition and printing_suite PrintProfile (verify both) |
| F3 | **Feature-kind vocabulary on MechFeature is open and typed** (mount-hole, slot-run, bore-tap, splice-face, snap-hook, electrical-contact (reserved), wire-anchor (reserved)) | boards will contribute features of kind electrical-contact; wires attach to wire-anchor | vocabulary table, not code constants; reserved kinds documented |
| F4 | **InterfaceDefinition retention schemes are an open vocabulary**, with today's mech kinds plus reserved `solder`, `crimp`, `header-mate`, `screw-terminal` | one interface per physical-electrical join (D-esa-3) | vocabulary rows; reserved, unused |
| F5 | **MechPartInstance gets typed "source" refs** (`source_kind`: family / library / board (reserved) / wire (reserved); `source_ref`) instead of only variant_ref | board and wire instances later come from their own generators | additive field; existing rows default to `family` / `library` |
| F6 | **Process route on every part instance** (`route_ref` = an ordered list of operations, each with a core process section name, a ManufacturingCapability ref and an orientation; see §1a), and material condition derived from it (printed-XY / printed-Z) | furniture proof needs it now; electronics later uses the same field for reflow / hand-solder | additive fields; extrusion profile / beam / fitting rows already carry material + process (mat-8) |
| F7 | **Sim-to-part binding** uses one mechanism (SimSpaceBindingDefinition with an instance ref), for motion runs now and board sims later | his ask: "mount simulations ... into mechanical models" | document the binding for mech motion runs; no electronics change |
| F8 | **Naming map** electronics row → mech row (MECH_FREECAD_INTERCHANGE §3: Bench→MechAssembly, BenchBoard→MechPartInstance, BoardFoothold→MechFeature, BenchConnection→MechJoint / InterfaceDefinition) kept as data (a mapping table row set), so the later merge is a generator, not a redesign | end goal | data rows + doc |

| F9 | **Ghost actuators** (`actuator_kind`: `ideal` now; `motor` / `solenoid` / `manual` reserved), bound to a joint: an ideal source that moves the joint exactly as prescribed (position / velocity profile) with whatever force or torque it takes, and **reports what it took**: force / torque, speed, power over time, peak and RMS. **Always labelled**: every run, animation frame, report and sheet driven this way states "GHOST ACTUATION: ideal drive, not a real motor, not firmware-driven"; a run records its drive source (`ghost` / `firmware-in-loop` / `measured`) and the label cannot be turned off | Dustin 2026-11-28: "ghost actuation of mechanisms with motors that magically work mech wise with exactly the power we want". Mechanisms and animations work before any motor is chosen; the reported demand is the spec a real motor (motors module, later electronics) must meet | extends MechMotionCase (it already has position / velocity / force drives on one joint) to an actuator row; inverse dynamics per run; multi-joint coupled drives (CoreXY belts) need the motion engine beyond 1-DOF, tracked |

## 1a. Manufacturing capability model (F2; Dustin 2026-11-28)

His words: "extruder is not meant to be a specific term, I just meant whatever manufacturing tool is being used for the
part needs to have it's limitations in terms of materials, tolerances, scales, and possible dimensions it can produce, all
defined. So we can know if it is even possible to make something with the tools we have or what tools we need."

So there is no special "extruder" case. Every tool is one `ManufacturingCapability` row: an FDM or resin printer, a
pellet or profile extruder, a CNC mill or router, a laser or water-jet cutter, a saw, a drill press, a tap set, a
soldering iron later. Each declares the same four groups of limits, as data with units and a source (derive-or-cite;
unknown values are tracked gaps, as with materials):

| group | what it holds (examples) |
|---|---|
| **Materials** | core material names it can process; the condition it produces (printed-XY / printed-Z, as-cut, as-extruded); per-material process windows (temperatures) |
| **Dimensions** | work envelope (build volume, bed, travel); stock limits (max sheet, max bar length, max cross-section / die circle); max part mass; orientations allowed |
| **Scales** | minimum feature, wall, hole, slot and tie; resolution (layer height, nozzle width, kerf, tool diameter); overhang and bridging limits; max aspect ratio |
| **Tolerances** | achievable tolerance per dimension kind (in-plane, Z, hole diameter); systematic offsets (hole shrinkage, kerf); fit classes it can hold |

Plus the **geometry it can produce** (operation kinds: additive freeform, 2-D profile cut, 2.5-D pocket, drill, tap,
constant-section prism of any length), **throughput** (rate → time per part, rough, labelled), and an
**availability** flag per row: `owned` (in our shop), `shared-access` (e.g. a Nova Labs machine, with its sign-off
requirement as data) or `catalog` (a known tool we cannot reach). The fleet and the two fully modelled Vorons are in
sub-plan I (`VORON_DIGITAL_TWIN_PLAN.md`). Owned tools also carry a state (`unassembled` /
`commissioning` / `operational` / `down`); feasibility uses operational ones unless asked for a "once built" scenario.

**Ordering is a route too** (Dustin, 2026-11-28: "it can also be the case you are just ordering it and that is that").
A `procure` step is bound to a supplier offering instead of a tool. The offering row declares the same limit groups for
what it can deliver: materials, stock sizes or catalogue sizes, cut-to-length limits, tolerances, plus price and lead
time. Examples: aluminium extrusion cut to length, a printed part from a print service, a purchased hinge, caster or
heat-set insert. Library parts (screws, casters) already exist, and they become parts whose route is a single `procure`
step. A procured part may still go through further steps (buy bar, then drill and tap).

**Post-processing tools and features.** Post-processing steps are capability rows of the same class. Examples:
- support removal, sanding and deburring;
- annealing;
- vapour smoothing, painting and coating;
- drilling or reaming to final size, tapping;
- heat-set insert installation, gluing, cutting to length.

Each declares, besides its limits, its **effects** on the part, as data:
- **material condition change:** annealed PLA or PETG gets new property values, and may shrink;
- **dimension change:** coating adds thickness, sanding removes it, reaming sets a hole to a tolerance;
- **feature added:** a tapped thread, an insert, a chamfer;
- **surface finish / tolerance change:** for example a reamed hole moves from print tolerance to the reamer's.

The part's features (F3) record which step produced them. So "M5 thread" can be printed, tapped after printing, or
carried by an insert, and each choice has its own strength and tolerance. Feasibility checks the part as it leaves the
last step. A feature no step in the route can produce is a refusal that names the missing step.

**Process routes are sequences.** A part's route is an ordered list of operations, each bound to a capability: print,
then drill and tap; or extrude, then cut to length, then drill. The F6 `process_ref` / `machine_ref` fields point at
that route, not at one machine.

**Feasibility analysis** (AnalysisDefinition; no custom API). Input: a part instance (family + parameters + material)
and a tool set (owned, or owned + catalog). Routes mix make, procure and post-process steps. Output, per route:
- `feasible` / `feasible-in-N-pieces` (hands over to aggregation, sub-plan H) / `infeasible`;
- every refusal names the limit and the excess (e.g. "length 1200 mm > envelope diagonal 360 mm on <printer>",
  "wall 0.6 mm < 2 × nozzle 0.4 mm", "PA6-GF30 not in materials of <printer>");
- the tool gap: with catalog tools included, which catalog capability would make the part possible, so "what tools do
  we need" is a query, not a guess;
- the buy option: the supplier offerings that can deliver the part (or its stock), with price and lead time, so
  make-vs-buy is shown side by side;
- results graded like material coverage (valid / provisional when a limit value is uncited / invalid).

An assembly's feasibility is the roll-up over its parts: parts makeable with owned tools, parts needing aggregation,
parts to order, parts needing a tool we do not have.

## 2. Out of scope now

Board 3-D generation (emm-1), connectors (bjc), wiring (wrh), the crucible pilot (cpt). Their plans stay as written;
they now come after sub-plan G is proven.

## 3. Decisions for Dustin

- **D-dma-1** Reserved vocabulary entries (electrical-contact, solder, crimp, ...) are added now but unused, or added
  only when electronics merges. Recommended: add now, marked reserved.
- **D-dma-2** ManufacturingCapability lives in `mech` or in a shared place (printing_suite owns printers today).
  Recommended: rows in `mech` that reference printing_suite / voron rows by name, so neither module imports the other;
  electronics later adds its tools as rows of the same class.
- **D-dma-3** Which tools are seeded as `owned` first. Known: a Sovol SV08 (Voron 2.4 derivative, 350 × 350 × 345, operational); Voron kits owned but
  unassembled (state `unassembled`); Nova Labs FDM 101 sign-off held (Prusa FDM machines `shared-access`;
  XL and resin need further sign-offs). Still needed: any other
  printers, saws, drills or CNC he actually has, so feasibility answers "with the tools we have".
- **D-dma-4** Supplier offerings: seed a few generic ones (extrusion cut-to-length, print service, standard hardware)
  with cited sizes; prices and lead times as editable, dated values, never treated as current without a date.
