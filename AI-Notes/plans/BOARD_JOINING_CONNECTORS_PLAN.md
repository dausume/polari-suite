# Board joining and connectors (bjc) — sub-plan C of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** deferred; one fact corrected, design not re-sliced. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN, nothing built.** The goal is that soldering two PCBs together, PCBs onto protoboards, header mates, and
custom printed connectors (from open-source models and purchasable standard parts) are modelled as physical + electrical
joins.

## 1. What exists

| need | exists | gap |
|---|---|---|
| electrical connections | `board.BenchConnection` (wire / jumper / mated / mounted), `SystemLink` (trace, jumper-wire, usb ...), `pcb` Route / NetGeometry (copper length) | no solder joint, crimp or connector housing rows |
| physical joins | `composition.InterfaceDefinition` (retention snap / groove / fastener / adhesive, `interface/_shared.py:13`), `mech.MechJoint` | `solder` retention exists (R1); no `crimp`; no join that is both electrical and mechanical |
| connectors | `board.Connector` / `ConnectorPin` (header / usb / icsp, footprint name); `pcb` Footprint / LandPattern / PcbPad (drill, pad sizes, pitch) | no connector catalogue (Dupont, JST-XH/PH, screw terminals, pin headers) with mated geometry; no 3-D housing |
| board-on-board | `bench_mount` (2-D) | no stack height / mated height |
| open-source references | mech library / FreeCAD conversion pipeline; NopSCADlib cited for extrusions; licence rules | connector models not surveyed yet |

## 2. Design

1. **Joint kinds as interfaces.** InterfaceDefinition gains retention schemes `solder`, `crimp`, `press-fit-pin`,
   `header-mate` and `screw-terminal`. Each joint row (`embedded.ElectroMechJoint`) names:
   - its InterfaceDefinition;
   - its electrical endpoints (foothold / pin refs);
   - its mechanical side (MechJoint);
   - process facts (solder alloy → a core material such as SAC305 or Sn63Pb37; fillet geometry; temperature window).

   Solder alloys are added to the one material model (melting range, density, CTE, conductivity), so coverage grades
   solder joints for thermal-cycling physics.
2. **Board-to-board patterns.**
   - **Header-pin-through-protoboard:** pins from board A pass through protoboard holes and are soldered. The join count
     equals pin count, and the pitch must match (2.54).
   - **Castellated-edge:** module edge pads soldered to pads.
   - **Stacked headers:** shield on Uno; the mated height comes from the connector catalogue.
   - **Wire-to-board:** links sub-plan D.

   Validation rules:
   - pitch match;
   - hole drill ≥ pin size + clearance;
   - pad sizes;
   - mechanical support: a board joined only by solder carries no load beyond its own weight unless it is also fastened.
     This is a requirement check, as the extrusion transition rules are.
3. **Connector catalogue** (rows plus math families, `embedded`):
   - **Standard purchasable:** pin headers 2.54 (single / dual row, heights), Dupont housings, JST-XH / PH, screw
     terminals 5.08 / 3.5, barrel jacks.
   - Each entry has pitch, mated height, wire range (AWG), current rating, the housing envelope as a math family, and
     sources (datasheet, cited).
   - **Open-source models:** take dimensional facts only. Licence-clean (no NC / personal-use), recorded per entry.
   - **Custom printed connectors:** a math family parameterised by pin count, pitch, latch style and wire gauge,
     generating the housing, including printed strain relief and keyed shells that mate a standard header. Material
     comes from the core model (PETG / PA, printed orientation); coverage gates its use for latch-flex physics.
4. **Ingest of vendor 3-D models.** STEP from vendors or KiCad 3-D libraries is converted through the existing pipeline
   (`tools/grabcad_fetch`-style plus `step_to_fcstd`), kept as reference implementations, and compared to our families
   (the corner-cube method), never redistributed.

## 3. Slices

- **bjc-0** retention schemes plus the ElectroMechJoint row; solder alloys in the material model (SAC305, Sn63Pb37) with
  coverage.
- **bjc-1** connector catalogue: 2.54 headers, Dupont, JST-XH, screw terminal, with cited dimensions and math families.
- **bjc-2** board-to-board patterns with their validation rules; pilot case: a MAX31855 breakout (or equivalent
  thermocouple amplifier module) on a protoboard via header-through-hole solder, protoboard to beam by carrier plate.
- **bjc-3** custom printed connector family (housing + strain relief), with a native check and a print-orientation
  material condition.
- **bjc-4** vendor / KiCad STEP references for the catalogue, with deviation reports.

## 4. Decisions for Dustin

- **D-bjc-1** One InterfaceDefinition per physical-electrical join, shared by the electrical and mechanical rows
  (recommended).
- **D-bjc-2** Solder and contact metals live in the one material model; joints reference them by name.
- **D-bjc-3** Which connector families first: recommended 2.54 headers + Dupont + JST-XH + 5.08 screw terminal (what the
  pilot uses).
