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
| F2 | **Manufacturing machines as rows** (`MachineCapability`: kind fdm-printer / pellet-extruder / profile-extruder / cnc / laser / manual; build volume or envelope; nozzle sizes; max temps; materials allowed by core name; max cross-section or die circle for extruders; tolerance class) | every part family must be able to answer "can this machine make me, and in how many pieces"; electronics later adds pick-and-place / reflow machines the same way | new rows; seed from the existing Voron PrinterDefinition and printing_suite PrintProfile (verify both) |
| F3 | **Feature-kind vocabulary on MechFeature is open and typed** (mount-hole, slot-run, bore-tap, splice-face, snap-hook, electrical-contact (reserved), wire-anchor (reserved)) | boards will contribute features of kind electrical-contact; wires attach to wire-anchor | vocabulary table, not code constants; reserved kinds documented |
| F4 | **InterfaceDefinition retention schemes are an open vocabulary**, with today's mech kinds plus reserved `solder`, `crimp`, `header-mate`, `screw-terminal` | one interface per physical-electrical join (D-esa-3) | vocabulary rows; reserved, unused |
| F5 | **MechPartInstance gets typed "source" refs** (`source_kind`: family / library / board (reserved) / wire (reserved); `source_ref`) instead of only variant_ref | board and wire instances later come from their own generators | additive field; existing rows default to `family` / `library` |
| F6 | **Process route on every part instance** (`process_ref` = core process section name, `machine_ref` = MachineCapability, `print_orientation`), and material condition derived from it (printed-XY / printed-Z) | furniture proof needs it now; electronics later uses the same field for reflow / hand-solder | additive fields; extrusion profile / beam / fitting rows already carry material + process (mat-8) |
| F7 | **Sim-to-part binding** uses one mechanism (SimSpaceBindingDefinition with an instance ref), for motion runs now and board sims later | his ask: "mount simulations ... into mechanical models" | document the binding for mech motion runs; no electronics change |
| F8 | **Naming map** electronics row → mech row (MECH_FREECAD_INTERCHANGE §3: Bench→MechAssembly, BenchBoard→MechPartInstance, BoardFoothold→MechFeature, BenchConnection→MechJoint / InterfaceDefinition) kept as data (a mapping table row set), so the later merge is a generator, not a redesign | end goal | data rows + doc |

## 2. Out of scope now

Board 3-D generation (emm-1), connectors (bjc), wiring (wrh), the crucible pilot (cpt). Their plans stay as written;
they now come after sub-plan G is proven.

## 3. Decisions for Dustin

- **D-dma-1** Reserved vocabulary entries (electrical-contact, solder, crimp, ...) are added now but unused, or added
  only when electronics merges. Recommended: add now, marked reserved.
- **D-dma-2** MachineCapability lives in `mech` (manufacturing of mechanical parts) or in a shared place (printing_suite
  owns printers today). Recommended: rows in `mech` that reference printing_suite / voron rows by name, so neither module
  imports the other.
