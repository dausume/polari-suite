# Wiring and harness routing (wrh) — sub-plan D of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** deferred; anchors confirmed, design not re-sliced. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN, nothing built.** The goal is to account for wiring at the mechanical level: each wire's physical path
through the chassis, kept tight and organised with brackets and clips, with its electrical and thermal limits.

## 1. What exists

- Electrical: `board.BenchConnection` (wire / jumper, colour, label), `SystemLink` (jumper-wire medium),
  `electrodevice.WireColorScheme`, nets (BoardNet, CircuitNetDefinition).
- **No wire length, gauge, insulation, bend radius, bundle or route anywhere** (survey). `pcb` Route length_mm is copper
  only.
- Mech side:
  - beams with slot runs (`MechExtrusionSlotRun`: side, start / end, ends open or closed);
  - flush slot covers (fittings);
  - extrusion channels (covered-slot sides keep a channel);
  - the 1-DOF motion engine for moving axes.

## 2. Design

1. **Wire as a physical object** (`embedded.WireDefinition` + `WireInstance`):
   - conductor material (core model: copper, tinned copper) and cross-section (AWG ↔ mm², stranded / solid);
   - insulation material and thickness (PVC / silicone / PTFE, from the core model, with service temperature from
     coverage);
   - outer diameter;
   - minimum bend radius (k × OD by type);
   - end terminations (interfaces from bjc: crimp / solder / Dupont / screw terminal);
   - net name.

   Length is DERIVED from its route plus a slack allowance, never typed.
2. **Routes.** A route is a polyline of waypoints in assembly coordinates. Each waypoint is attached to:
   - a beam slot run (inside the channel: position along the run);
   - a clip / bracket feature;
   - a cable-tie anchor;
   - a free point.

   Checks:
   - bend radius at every vertex;
   - minimum clearance to moving parts over the motion range (sweep the 1-DOF joints);
   - clearance to hot parts (the crucible / heater: insulation service temperature vs local temperature from the
     thermal run);
   - unsupported span ≤ max (clip spacing);
   - strain relief at both ends;
   - service loop at moving joints (length margin over the joint's travel).
3. **Harness and bundles.** Wires sharing a path segment form a bundle. Bundle OD gives clip / channel size, and the
   channel fill fraction ≤ limit (a covered-slot channel's area comes from the lattice section!).
4. **Organisation hardware as families:**
   - `cable-clip` for slot mount (snap into slot opening; parametric by slot system and bundle OD);
   - `cable-tie-anchor`;
   - `drag-chain` (later, for the traverse axis);
   - `grommet` / pass-through.

   All are mech families with MathShape rows.
5. **Electrical / thermal limits.**
   - Ampacity per gauge and insulation (cited table) vs the net's current (from BoardPin / driver ratings).
   - Voltage drop over the derived length.
   - Heater leads must be rated for the heater current and the local temperature.

   These are graded like material coverage: valid / provisional / invalid with reasons.

## 3. Slices

- **wrh-0** WireDefinition / WireInstance rows; conductor and insulation materials in the core model; AWG table (cited);
  a net ↔ wire link.
- **wrh-1** route waypoints on slot runs, clips and free points; derived length; bend-radius and span checks.
- **wrh-2** cable-clip (slot-mount) and tie-anchor families; bundle fill for covered channels.
- **wrh-3** moving-joint sweeps (clearance, service loop) using the motion engine; hot-zone checks using thermal runs.
- **wrh-4** ampacity and voltage drop; harness BOM; build walkthrough steps (wire cut lengths, labels).

## 4. Decisions for Dustin

- **D-wrh-1** Wire length is always derived from the route plus slack (recommended).
- **D-wrh-2** Routing is waypoint-based on existing features (slots, clips), not free 3-D splines, until a need appears.
- **D-wrh-3** Which ampacity table to cite (e.g. a chassis-wiring table); flagged until chosen.
