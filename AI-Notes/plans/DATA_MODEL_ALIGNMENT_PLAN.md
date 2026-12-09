# Data-model alignment for a later electronics merge (dma) — sub-plan F of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** the eight alignment items stand, with F5 moved from "reserved" to "needed first" and F6 / F2 re-based on composition routing rows. They are re-cut as slices dma-1..dma-9, each with a test. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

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
| F3 | **Feature-kind vocabulary on MechFeature is open and typed** (mount-hole, slot-run, bore-tap, splice-face, snap-hook, electrical-contact (reserved), wire-anchor (reserved)) | boards will contribute features of kind electrical-contact; wires attach to wire-anchor | vocabulary table, not code constants; reserved kinds documented. **R1:** keep the existing names (`hole_pattern`, `slot`, `bore`, `thread`, `solder`, `mount_face` are already in `FEATURE_KINDS`); add only `electrical_contact`, `wire_anchor`, `splice_face`, `snap_hook` (R-12) |
| F4 | **InterfaceDefinition retention schemes are an open vocabulary**, with today's mech kinds plus reserved `solder`, `crimp`, `header-mate`, `screw-terminal` | one interface per physical-electrical join (D-esa-3) | vocabulary rows; reserved, unused. **R1:** `solder` already exists and the field is not validated; add `crimp`, `header-mate`, `screw-terminal`, `press-fit-pin` |
| F5 | **MechPartInstance gets typed "source" refs** (`source_kind`: family / library / board (reserved) / wire (reserved); `source_ref`) instead of only variant_ref | board and wire instances later come from their own generators | additive field; existing rows default to `family` / `library`. **R1:** needed NOW, on the variant: lattice beams, fittings and corner cubes have no link to `MechPartVariant` / `MechPartInstance` today (slice dma-2) |
| F6 | **Process route on every part instance** (`route_ref` = an ordered list of operations, each with a core process section name, a ManufacturingCapability ref and an orientation; see §1a), and material condition derived from it (printed-XY / printed-Z) | furniture proof needs it now; electronics later uses the same field for reflow / hand-solder | additive fields; extrusion profile and beam rows already carry material + process (mat-8); the fitting row carries material only. **R1:** the route is a composition `RoutingDefinition` / `RoutingOperation`, as ruled 2026-11-05, not a new row (R-1, R-2, R-3) |
| F7 | **Sim-to-part binding** uses one mechanism (SimSpaceBindingDefinition with an instance ref), for motion runs now and board sims later | his ask: "mount simulations ... into mechanical models" | document the binding for mech motion runs; no electronics change. **R1:** `SimSpaceBindingDefinition` is per class, with no instance ref, and mech does not use it; this becomes a spike (dma-9, R-6) |
| F8 | **Naming map** electronics row → mech row (MECH_FREECAD_INTERCHANGE §3: Bench→MechAssembly, BenchBoard→MechPartInstance, BoardFoothold→MechFeature, BenchConnection→MechJoint / InterfaceDefinition) kept as data (a mapping table row set), so the later merge is a generator, not a redesign | end goal | data rows + doc. **R1:** the table is at `MECH_FREECAD_INTERCHANGE_PLAN.md:120-133`; rows deferred until a generator reads them (R-14) |

| F9 | **Ghost actuators** (`actuator_kind`: `ideal` now; `motor` / `solenoid` / `manual` reserved), bound to a joint: an ideal source that moves the joint exactly as prescribed (position / velocity profile) with whatever force or torque it takes, and **reports what it took**: force / torque, speed, power over time, peak and RMS. **Always labelled**: every run, animation frame, report and sheet driven this way states "GHOST ACTUATION: ideal drive, not a real motor, not firmware-driven"; a run records its drive source (`ghost` / `firmware-in-loop` / `measured`) and the label cannot be turned off | Dustin 2026-11-28: "ghost actuation of mechanisms with motors that magically work mech wise with exactly the power we want". Mechanisms and animations work before any motor is chosen; the reported demand is the spec a real motor (motors module, later electronics) must meet | extends MechMotionCase (it already has position / velocity / force drives on one joint) to an actuator row; inverse dynamics per run; multi-joint coupled drives (CoreXY belts) need the motion engine beyond 1-DOF, tracked. **R1:** single-joint inverse dynamics already exists (`motion_engine.py:393-423`, `required_drive` `:510-528`); missing are RMS, peak power, the drive-source field and the label (dma-7); no new actuator row yet (R-8) |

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
constant-section prism of any length), and **throughput** (rate → time per part, rough, labelled). The fleet and the
fully modelled Vorons are in sub-plan I (`VORON_DIGITAL_TWIN_PLAN.md`).

### Tool access is per user, not per tool (Dustin 2026-11-28)

His words: "We should be able to have users account for makerspace type access vs personally owned tools vs
self-manufacturable tools."

A capability row describes what a tool can do, the same for everyone. Whether a given user can use it is a separate
**`ToolAccess`** row: user (or workspace), capability ref, access kind and its details.

| access kind | details held | example |
|---|---|---|
| `owned` | state: `unassembled` / `commissioning` / `operational` / `down` | Dustin's SV08 |
| `shared-access` | venue (a makerspace row: name, location, hours / booking notes, membership requirement); sign-off required; whether the user holds it; prerequisites (e.g. Nova Labs Green Orientation) | Nova Labs Prusa MK4S (FDM 101, held); ShopSabre CNC router (sign-off not held) |
| `self-manufacturable` | the tool is itself an assembly with its own route; feasibility of that route with the user's current access; what it adds once made | a printed extrusion drill guide, made on the SV08 (§1b) |
| `purchasable` | supplier offering (price, lead time, dated) | a tap set, a hand drill |
| `catalog` | none: a known tool with no route to it yet | a profile extruder |

**Feasibility runs against one user's access set,** with scenarios that widen it. Each answer says which scenario it
needed:
- **now:** operational owned tools, plus shared-access tools whose sign-offs are held;
- **after sign-offs:** names each sign-off to take;
- **after making tools:** self-manufacturable tools, which are proven makeable first, recursively;
- **after buying:** names each purchase, with its cost;
- **once built:** owned tools in state `unassembled` (for example a kit), after assembly.

### Where the rows live: sample profiles, separate from mech (Dustin 2026-11-28)

His words: "we can make these as sample profiles they should not be inextricably linked to the module, like how we
separate out other kinds of modules. But voron devices should be the mainstay, and a Voron 0.2 I think is a good
default model to start building things with and learning if no Makerspace access exists. If makerspace access does
exist, should use whatever FDM resources you can from there."

- **`mech` holds only the classes and analyses:** ManufacturingCapability, ToolAccess, the feasibility analysis and the
  route policy. It seeds no specific machine, venue or person.
- **Voron devices are the mainstay.** Their capability rows live with the `voron` module (next to PrinterDefinition)
  and are the default machine catalog.
- **Everything else is sample profiles in separate, optional modules,** referenced by name only. Removing one breaks
  nothing in mech or voron.
  - **Access profiles:**
    - `starter-voron-0.2`, the **default** when a user has nothing else;
    - `makerspace-member`, a template;
    - `dustin`: SV08, a Voron 0.2 kit (unassembled), Nova Labs with FDM 101.
  - **Venue profiles:** Nova Labs and its fleet, as the first sample makerspace.
  - **Self-manufacturable tool families** (§1b): printable jigs and tools as their own module.
- **Default route policy:**
  - **With makerspace FDM access** (sign-off held), use the makerspace's FDM machines wherever they help. The
    largest suitable bed gives the fewest pieces and joints. Owned printers are the fallback, or the choice when the
    part fits them equally well.
  - **Without makerspace access,** the default profile is a Voron 0.2. Its build volume is small (~120 mm class, cite at
    seed time), so most furniture parts become aggregates (sub-plan H). That is deliberate: it is the learning default,
    and it exercises splicing hardest.
  - The policy is a row; a user can override it, for example to prefer owned machines to avoid travel.

### 1b. Self-manufacturable tools (printable jigs and tools)

Many useful printed tools are **fixtures**: they do not cut anything themselves. They improve what another tool can
do. A drill guide turns "hand drill, freehand" into "hand drill, ±0.2 mm position, perpendicular", for example. So a
self-made tool row declares:
- **base operation:** the operation it assists;
- **capability change:** which limits it improves (position tolerance, perpendicularity, repeatable length, square);
- **needs:** the base tool it needs (a hand drill, a tap wrench, a hacksaw, a soldering iron for inserts).

Every printed tool is one of our own families. We take dimensional facts only from a source with a clean licence, and
record the licence of each source when the row is seeded. Many popular jig pages show no licence, or "all rights
reserved"; those are not used as sources.

Candidates, by what the furniture and Voron builds need. Licence column: verify each before use.

| tool | assists | why we need it | candidate sources (licence to verify) |
|---|---|---|---|
| extrusion drill guide (access holes, cross holes) | hand drill / drill press | blind joints, slot access; Voron frames | VoronUsers repo (GPL-3.0 repo-wide; per-mod check); raw.org 2040 drill guide; Printables 2020 / 1515 / V-slot drill and tap jigs (licences not shown) |
| tap guide (square to the bore end) | tap wrench | tapping extrusion core bores, printed bores | same as above; our own family is simple (sleeve on the profile, guide bore = tap diameter) |
| cut-to-length / miter guide for extrusion and rod | hacksaw / bandsaw | cutting extrusion and rod to length without a chop saw | to survey |
| frame squaring and alignment jig | clamps | square frames (furniture, Voron 0.2 1515 blind joints) | Voron mods listings (some are "all rights reserved"; check each) |
| heat-set insert guide / press | soldering iron | inserts square and to depth in printed parts | to survey |
| belt tension gauge | none | Voron belts (also a measurement for the twin) | to survey |
| hex key and driver handles, clamps, squares | hand tools | general assembly | to survey; generic shapes, easy to derive ourselves |
| tool and part storage (Gridfinity-style bins) | none | organising the build; also a storage-furniture test case | Gridfinity (reported MIT; verify) |

**Tool families must close the loop:** a jig is itself a printed part, so it gets a route, a feasibility check, part
sheets and instructions (sub-plan J), like any other assembly.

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
and one user's access set plus a scenario (above). Routes mix make, procure and post-process steps. Output, per route:
- `feasible` / `feasible-in-N-pieces` (hands over to aggregation, sub-plan H) / `infeasible`;
- every refusal names the limit and the excess (e.g. "length 1200 mm > envelope diagonal 360 mm on <printer>",
  "wall 0.6 mm < 2 × nozzle 0.4 mm", "PA6-GF30 not in materials of <printer>");
- the tool gap: with catalog tools included, which catalog capability would make the part possible, so "what tools do
  we need" is a query, not a guess;
- the buy option: the supplier offerings that can deliver the part (or its stock), with price and lead time, so
  make-vs-buy is shown side by side;
- results graded like material coverage (valid / provisional when a limit value is uncited / invalid).

An assembly's feasibility is the roll-up over its parts: parts makeable now, parts needing aggregation, parts to order,
parts needing a sign-off, a self-made tool or a purchase, and parts needing a tool we cannot reach.

## 2. Out of scope now

Board 3-D generation (emm-1), connectors (bjc), wiring (wrh), the crucible pilot (cpt). Their plans stay as written;
they now come after sub-plan G is proven.

## 3. Decisions for Dustin

- **D-dma-1** Reserved vocabulary entries (electrical-contact, solder, crimp, ...) are added now but unused, or added
  only when electronics merges. Recommended: add now, marked reserved.
- **D-dma-2** RESOLVED 2026-11-28: classes and analyses in `mech`; Voron capability rows in `voron` (the mainstay);
  people, venues and jig families as separate optional sample-profile modules, referenced by name.
- **D-dma-6** Module names for the sample profiles. Proposed: `shopprofiles` (access and venue profiles, including the
  `dustin` and `starter-voron-0.2` samples) and `shoptools` (printable jig and tool families).
- **D-dma-3** RESOLVED 2026-11-28, Dustin's access set (seeded as the `dustin` sample profile, not in mech):
  - **owned:** a Sovol SV08 (Voron 2.4 derivative, 350 × 350 × 345; the only 2.4-class kit; state to confirm) and a
    Voron 0.2 kit (`unassembled`); no other tools;
  - **shared-access:** Nova Labs (Reston, VA), with the FDM 101 sign-off held. Nova Labs listings also show a metal
    shop (Enco 12 × 36 lathe; shears, pan brake, spot welder; bandsaw, grinder, drill press), a ShopSabre CNC router,
    two 100 W CO2 laser cutters, and a woodshop (router, table saw). These need their own sign-offs, mostly after Green
    Orientation, and the listings are dated (some 2021); re-check before seeding.
- **D-dma-5** RESOLVED 2026-11-28 (Dustin accepted the recommendation): first self-made tools, in order:
  1. **extrusion drill guide** (access and cross holes; 1515 for the Voron 0.2, plus the furniture's printed and
     aluminium profiles);
  2. **tap guide** (square to the bore, for core bores and printed bores);
  3. **frame squaring jig** (furniture frames, Voron 0.2 blind joints).

  Each is a parametric family in the `shoptools` sample module, sized from the profile it fits. Each is proven like
  any part: route, feasibility under both sample profiles, sheets and instructions. Each declares the base tool it
  needs and the limits it improves.
- **D-dma-4** Supplier offerings: seed a few generic ones (extrusion cut-to-length, print service, standard hardware)
  with cited sizes; prices and lead times as editable, dated values, never treated as current without a date.
