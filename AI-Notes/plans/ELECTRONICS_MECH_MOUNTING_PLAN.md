# Electronics ↔ mechanical mounting (emm) — sub-plan B of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** deferred; anchors corrected, design not re-sliced. `BreadboardLayout` field is `pitch_mm`; `mounted` is written by `bench_mount.py:82` but missing from the `BenchConnection` kinds comment. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN, nothing built.** The goal is that boards, breadboards, protoboards and PCBs, plus the simulations bound
to them, can be placed in mechanical models and mounted to beams through real mounts.

## 1. What exists (survey, econ tree)

| need | exists | gap |
|---|---|---|
| board identity | `board.BoardDefinition` (BoardDefinition.py:9), `BoardInstance`, `BenchBoard` (`electrodevice/objects/layout/BenchBoard.py`) | no physical fields |
| board 2-D geometry | `electrodevice.BoardOutline` (w, h); `BreadboardLayout` (pitch 2.54, rows, rails); `pcb.PcbBoard` (outline_json, thickness_mm); `BoardFoothold` x/y; Uno R3 outline + 3 cited holes (pv_shapes.py:217-225, 320-343); board model seeds (`_board_seeds.py:18-45`, layouts `:53-62`, outlines `:64-69`); BUD outline row 47.0 × 36.1 mm (not drawable), 8.4 mm depth in its basis text only | no thickness for devboards / breadboards; one hole uncited; no component height envelope; protoboard and pcb BoardModel kinds reserved |
| 3-D placement | `mech.MechPartInstance.placement_json` {origin, rotation}; `MechAssembly`; `MechJoint` | boards never placed in 3-D |
| board-on-board | `board/custom/bench_mount.py` (2-D x, y, rotation; one BenchConnection per pin, kind `mounted`) | 2-D only |
| 3-D models | pcb `KiCadArtifact` lists `.step` as '3d-model' without parsing; `ingest.py:117` can run `kicad-cli pcb export step` | no 3-D ref on board rows |
| beam mounts | extrusion beams, slot runs, joining plates, T-nut slot interface (`mech/custom/families/extrusion_*`) | no board carrier or standoff family; no DIN-rail-to-beam link (the GrabCAD DIN brackets are references only) |
| simulation views | 2-D pin view / layout view; sim-space viewer is used by other modules; `SimSpaceBindingDefinition` is unused by electronics | no 3-D board in a mech scene |

## 2. Design

1. **Board physical profile** (new rows in `embedded`, one per BoardModel). `BoardPhysicalProfile`:
   - board_model_ref, outline source (BoardOutline | PcbBoard | derived from BreadboardLayout);
   - thickness_mm (FR-4 1.6 default for PCBs; Uno 1.6 cited when found; breadboard body thickness, e.g. 8.5–9.5,
     cited per vendor);
   - component envelope heights (top and bottom keep-outs, as a coarse height map: headers 8.5 mm, USB-B 11 mm, ...);
   - mounting holes [{x, y, d, plated}] with basis.

   The Uno's 4th hole must become cited or stay marked as a knob.
2. **Board → MechPartInstance generator** (`embedded.custom.board_part`). It generates a mech part variant from the profile:
   - math family `board-slab` = outline prism + holes + keep-out envelopes;
   - mounting holes → MechFeatures (kind `mount-hole`);
   - footholds → MechFeatures (kind `electrical-contact`, net and foothold refs).

   It places the variant with `placement_json`, and the mech instance carries `board_model_ref` / `bench_board_ref`.
   Breadboards use the same generator. The adhesive backing becomes a feature (`adhesive-pad`) and a mount option.
3. **Mount families** (mech families, parametric, selftested):
   - `standoff` (M2.5 / M3, length, hex / round; metal or printed);
   - `carrier-plate` (a plate with the board's hole pattern plus a slot pattern on the beam pitch: it reuses the
     fittings pad lattice, so the plate mounts on any extrusion system);
   - `breadboard-tray` (a pocket for a breadboard body with a retention lip, or an adhesive land);
   - `din-clip` adaptor;
   - `sensor-mount` families (thermocouple probe clamp, load-cell block, limit-switch bracket) as parametric fixture
     parts.

   A mount is a MechPartInstance plus MechJoints whose interfaces are fastener (screw into standoff) or slot
   (T-nut into a beam slot run).
4. **3-D board ↔ 2-D board coherence.** The mech instance's feature coordinates are derived from the board-frame
   coordinates (y-down, top-left origin) through one transform. A selftest proves that every foothold's 3-D point,
   projected back, equals its x_mm / y_mm. bench_mount's 2-D stacking (shield on Uno) becomes a 3-D stack using
   connector mated heights (bjc).
5. **Simulations mounted on mechanical models.**
   - A board's sim (twin session, SimRigState temperature, PCB thermal spread) binds to the mech instance through a
     `SimSpaceBindingDefinition` (class_name = the sim row class, binding_json = instance ref + frame). The 3-D scene
     shows the board in place, with the sim overlay drawn on its top face.
   - Thermal coupling: board heat sources feed the enclosure / beam thermal model through materialsScience plate
     engines (later; listed so the binding schema allows it).
6. **Protoboard and PCB kinds un-reserved.** A protoboard is a BreadboardLayout-like hole grid with per-hole pads, solder
   connectivity (strip / pad-per-hole / bus patterns) and a thickness. A PCB uses the existing PcbBoard rows. Both feed
   the same generator.

## 3. Slices

- **emm-0** `embedded` module skeleton, BoardPhysicalProfile rows, seeds:
  - Uno R3 (outline + holes cited, thickness cited or knob);
  - half / full / mini breadboards (body dimensions cited per vendor or knobs);
  - the BUD board.
- **emm-1** board → MechPartInstance generator (board-slab family, features, placement), with the projection
  selftest; Uno + breadboard placed in a test MechAssembly.
- **emm-2** standoff, carrier-plate, breadboard-tray families (MathShape + native check); carrier plate on beam pitch;
  mounting joints.
- **emm-3** sensor-mount families for the pilot's sensors (thermocouple clamp, limit switch, optional load cell).
- **emm-4** protoboard kind (strip / perf / bus patterns as data); PCB via PcbBoard; shield-on-Uno 3-D stack.
- **emm-5** sim binding into a mech 3-D scene (SimSpaceBindingDefinition) and a scene page.

## 4. Decisions for Dustin

- **D-emm-1** The board stays the electrical truth; the mech instance is generated (recommended), vs. a manually
  modelled mech part.
- **D-emm-2** Thickness and component heights with no cited source are knobs: prior, flagged, visible on the page.
- **D-emm-3** Carrier plates reuse the fittings pad lattice, so any board mounts on any extrusion system through one
  rule.
