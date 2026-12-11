# Mechanical and assembly schematics, their components, and the benches that use them (arc msc) — PLAN, 2026-12-09

## 1. Rulings (Dustin 2026-12-09)

- "Mechanical Bench Editing and Assembly Bench Editing and Electrical Bench Editing may need to be separate things. ... we do
  not have Mechanical or Assembly Benches yet. Part Editor we also need."
- "Schematic Components, which are segments of schematics for combining together to form a full schematic, I would like to
  do something similar for Mechanical and Assembly and thus would need Assembly Schematic and Mechanical Schematic
  definitions to go by, and then the componentization of them as well."
- "the part that still needed done was refining the componentization of schematics" (the electrical side).
- The assembly side: "different views where we can see forces meant to be exertable, the assembly should be able to show
  different structural loads and stresses and the gravity and handling of it in terms of forces and points of contact when
  assembling parts so we can fully define 'how to assemble this' systemically, as well as defining what the assembly is
  meant to withstand and analyzing that in the bench (in terms of load forces)."
- The mechanical side: "the mechanical bench shows what it is meant to do in terms of actuation enabling movements and what
  those mean in terms of wear and forces on material over time so we can predict when/where failure will occur and what the
  maximum capabilities of the mechanical design are."
- The definitions in §3 were accepted ("Sounds good").

The standing rules apply:
- Long-term limits are hard; the pass bar is at least one week of continuous running.
- Values are derived or cited, never invented. A missing property is named as undetermined, never guessed.
- Structural analysis uses Polari's materialsScience FEM engines, not FreeCAD FEM.
- Engines run as AnalysisDefinition rows.
- UI is configured pages only.
- Classes are prefixed `Mech`.

## 2. What exists (surveyed 2026-12-09)

| Need | Exists | Where |
|---|---|---|
| Electrical schematic components | `SchematicComponent` + Port / Part / Check, solve state, `HardwareFeature` binding, one schematic per solution, KiCad sheet | hwnocode; COMPONENT_BINDING_PLAN.md (suite `origin/dev`) |
| Mechanical schematic (whole network) | bond-graph rows, top-down SVG per level, 7 behaviour views, time simulation | arc mns, MECH_NETWORK_PLAN.md |
| Assembly data | `MechAssembly`, `MechPartInstance`, `MechJoint`, `MechContact`, `MechConflict`; steps `MechAssemblyOperation` / `MechAssemblyRun` | mech objects/assembly, objects/route; ASSEMBLY_INSTRUCTIONS_PLAN.md |
| Loads | `MechLoadCase` (the resultant is derived), `MechMotionCase` (a drive plus acceptance checks), shelf structural checks (creep flagged undetermined) | mech objects/motion, custom/shelf_checks.py |
| Stress | FEM elasticity (axisymmetric, plate), `material_coverage.evaluate` | materialsScience/engines |
| Wear / life | `wear_life` (Archard), `stop_impact_life` (Basquin), `creep_life`, `device_life`, but solenoid-specific | materialsScience/solenoid_lifetime.py |
| Actuation | drivetrains motor→reducer→axis (force/speed), mns simulation | arcs mgt, mns |
| Assembly physics | physics proof of steps, assembly video runs, nut-jig and fastener-variant rules | arc asi, assembly-video runs |

Nothing exists for:
- an assembly schematic;
- mechanical or assembly components (blocks with ports);
- handling or service-load views;
- general (non-solenoid) part life.

## 3. Definitions

**Schematic component (all three disciplines):** a segment of a schematic that is combined with others to form a full one.
It has:
- ports to the outside;
- the parts inside it, each by role;
- checks;
- a solve state: unsolved (drawn red), solved, blocked or stale.

| | Electrical | Mechanical | Assembly |
|---|---|---|---|
| The schematic shows | the circuit | how motion and force flow | which parts join to which, and in what order |
| Drawn as | symbols and nets | the mns network (elements between moving nodes) | parts as boxes, joins as lines (fastening method and mating features), plus join precedence |
| Component | `SchematicComponent` ("a button") | `MechSchematicComponent` ("belt-driven linear axis", "motor + reducer") | `AssemblySchematicComponent` ("nut-in-slot fastening", "corner joint", "shelf panel with its corners") |
| Ports | signal / supply / ground on a pin | shaft (torque, angular speed), carriage (force, linear speed), frame (ground) | the mating features exposed to the outside: a face, a threaded hole, a slot |
| Parts by role | core / pull / series / guard / filter / supply | core / reduction / guide / coupling / tensioner / limit | the parts and joins inside the block |
| Checks | conditioning rules, electrical rules | load against capacity, speed, stiffness, long-term limits | thread engagement, nut jig, tool access, degrees of freedom |
| Combined into | one schematic per hardware solution | a full network → state space → simulation | a full assembly → steps → instructions and animation |

One physical design carries both mechanical views. A mechanical component (a belt axis) is realised by one or more
assembly components.

## 3b. Paired concepts across domains (Dustin 2026-12-09: "try to pair concepts across different domains if possible while prefixing them with their facet")

Naming follows the facet-prefix rule (evaluations/FACET_PREFIX_AUDIT.md):
- Every row class carries its facet path.
- Concepts shared at item level stay UNPREFIXED, because they are the bridge. For schematics the bridge is the composition
  module, which is already built:
  - `CompositionNode`: a component at any level, with its members;
  - `InterfaceDefinition`: a designed boundary between two members (degrees of freedom removed, retention, failure modes);
  - `RoutingOperation`: a step, with its join inputs and the node it emits;
  - `FunctionalPartDefinition`: what the design needs done;
  - `FailureModeDefinition`.
- Each facet's schematic rows point at that bridge, so one node can be assembly-solved while still mechanically unsolved.
- Existing unprefixed classes are NOT renamed now (renames deferred, eit-0); the target names are listed for later.

| Concept | Bridge (unprefixed) | Electronic | Mech | Assembly |
|---|---|---|---|---|
| a component (segment of a schematic) | `CompositionNode` | `SchematicComponent` (hwnocode; later `ElectronicSchematicComponent`) | `MechSchematicComponent` (new) | `AssemblySchematicComponent` (new) |
| a port to the outside | - | `SchematicComponentPort` (signal / supply / ground) | `MechSchematicPort` (new: shaft torque + angular speed, carriage force + speed, frame) | `AssemblySchematicPort` (new: an exposed mating feature, e.g. thread, face, slot, hole) |
| a part inside, by role | `PartComponentDefinition` | `SchematicComponentPart` | `MechSchematicComponentPart` (new) | the node's members |
| a connection | `InterfaceDefinition` | pcb `SchematicNet` / a port's `net` | `MechNetworkElement` between `MechNetworkNode`s | `InterfaceDefinition` + `MechJoint` |
| a rule decision | - | `SchematicComponentCheck` | `MechSchematicCheck` (new) | `AssemblySchematicCheck` (new) |
| the whole schematic | composition tree | one schematic per `HardwareSolution` | `MechNetwork` | `AssemblySchematic` (new, one per root node) |
| its drawing | - | `solution-schematic` view + KiCad sheet | `MechSchematicView` | `AssemblySchematicView` (new) |
| a step | `RoutingOperation` | (firmware flash, wiring step) | - | `MechAssemblyOperation` (later `AssemblyOperation`) |
| the bench | - | board `Bench` (later `ElectronicBench`) | `MechBench` (new, cpc-6) | `AssemblyBench` (new, cpc-7; `MechBenchDesign` later `AssemblyBenchDesign`) |
| what it must withstand | - | (rail / current limits) | duty cycle → `MechLifePrediction` (new) | `MechLoadCase` (service loads; later `AssemblyLoadCase`) + `AssemblyHandlingCase` (new, per step) |

**Physics pairing (bond graph).** Electronic and mechanical components share one physical language. The mns elements
already carry these roles, so a component part's role is paired across facets:

| Bond role | Electronic | Mech translational | Mech rotational | Magnetic | Thermal |
|---|---|---|---|---|---|
| effort / flow | voltage / current | force / velocity | torque / angular speed | mmf / flux rate | temperature / heat flow |
| R (dissipates) | resistor | damper, friction | rotary damper, bearing drag | reluctance (eddy loss) | thermal resistance |
| C (stores, compliance) | capacitor | spring, belt stretch | torsion spring, shaft twist | permeance | heat capacity |
| I (stores, inertia) | inductor | mass | rotor inertia | - | - |
| TF (transforms) | transformer | lever, pulley | gear, belt, screw (rotary → linear) | - | - |
| GY (couples domains) | motor / generator (electrical ↔ mechanical) | ← | ← | coil (electrical ↔ magnetic) | - |
| Se / Sf (source) | supply | actuator force | motor torque | magnet | heater |
| ground | ground | frame | frame | - | ambient |

**Conditioning roles paired** (the parts that make a core part behave in its context):

| Role | Electronic | Mech | Assembly |
|---|---|---|---|
| core | the button, the LED | the motor, the axis | the member being joined |
| pull (sets a default state) | pull-up / pull-down resistor | preload spring, belt tensioner | clamp preload, spring washer |
| series (limits the flow) | current-limiting resistor | torque limiter, slip clutch | shoulder / depth stop |
| guard (stops backflow) | guard diode | backstop, one-way clutch, end stop | anti-rotation key, thread lock |
| filter (smooths) | filter capacitor | vibration isolator, flywheel | damping pad |
| supply | battery / rail | motor | fastener supplying the clamp |

## 4. Refining componentization (msc-0, all three disciplines)

Proposed for the shared shape (to confirm against hwnocode on `dev` before building):
- **Definition vs use.** A component definition is a reusable template ("button with debounce", "GT2 belt axis"). A
  component use is one placed instance in one schematic. The parts and parameters live on the definition; the bindings
  (pins, frame, mating partner) live on the use.
- **Nesting.** A component may contain components: "shelf panel" holds four "corner joint" uses. Ports of an inner
  component may be exposed as the outer component's ports.
- **Connections as rows.** Port-to-port links are rows (the composition). A schematic is its component uses plus their
  connections; it is never drawn by hand.
- **Typed ports per discipline.** Two ports may connect only when their kinds are compatible: electrical nets; mechanical
  effort/flow pairs; assembly mating features (a thread meets a thread, a face meets a face).
- **State rolls up.** A composite is solved only when every inner component and every connection check is solved. Anything
  stale is marked with what changed.

## 5. Views

### Assembly (Assembly Bench)

- **A1 Handling: how to assemble it.** For every step:
  - gravity direction;
  - each part's weight and centre of mass, derived from material density and volume, never typed;
  - the support and contact points, with the reaction forces while the part is placed;
  - what holds it (hand, jig, an earlier part);
  - the insertion effort (thread torque, press force);
  - whether the partial assembly is stable before it is fastened.

  This is what makes "how to assemble this" systemic: it feeds the asi steps and the nut-jig rule, and it is proven with
  the asi-2c physics first.
- **A2 Service loads: what it must withstand.** For each design `MechLoadCase`:
  - the load path through the joins;
  - the force on every joint;
  - the stresses in members (the materialsScience FEM engines as AnalysisDefinition rows);
  - the margin against the long-term limits (creep, fastener preload loss).

  A missing property is undetermined, never guessed.
- **A3 Forces exertable.** The forces and moments the assembly is meant to take or apply at its interfaces (its ports),
  shown on the drawing.

### Mechanical (Mechanical Bench)

- **M1 Actuation.** The movements it enables: degrees of freedom, ranges, and the force/torque and speed envelope per axis
  (mns network + drivetrains).
- **M2 Wear and life.** A duty cycle drives the time simulation, giving each element's forces over time. From those:
  - wear (Archard);
  - fatigue (S-N / Basquin, Miner's sum);
  - creep;
  - bearing life.

  Together they predict where failure occurs first and when. The solenoid life models are generalised into mech part
  life rows.
- **M3 Maximum capability.** The envelope inside which every long-term limit holds for at least one week of continuous
  running, and which limit binds at its edge.

## 6. Slices

| Slice | What | Needs |
|---|---|---|
| msc-0 | refined component core (§4) ON the composition bridge (§3b); mech + assembly first, electrical rows gain a `composition_node_ref` additively later | Dustin's answers on COMPONENT_BINDING_PLAN §9 for the electrical side |
| msc-1 | assembly schematic rows + drawing (joins and precedence), generated from MechAssembly / MechJoint / operations | BUILT 2026-12-09 (structure view; precedence view later): custom/assembly_schematic.py, objects/assembly_schematic, /display/assembly-schematics, selftest 12/12; VERIFIED LIVE 2026-12-09: 18 schematics, 6 blocked (mfx-1 bracket pairing; NEMA 6/23/24/34/42 mounts: no screw chosen) |
| msc-2 | `AssemblySchematicComponent` + ports as mating features; existing checks reused | BUILT 2026-12-09: ports joined / fastener / free from MechFeature + MechJoint; checks = joint validity, fit_checks, dof_solver, retention basis, routing step |
| msc-3 | A1 handling view per step (statics: weight, CoM, contacts, reactions, stability) | part mass and CoM from material rows |
| msc-4 | A2 service-load view (joint forces, FEM member stress, long-term margins) + A3 | FEM engine wrappers |
| msc-5 | `MechSchematicComponent` on the mns network + mechanical ports | BUILT 2026-12-09: custom/mech_schematic_components.py, MechSchematicComponent / Part / Port / Check, on /display/mech-networks, selftest 13/13 (incl. M1 actuation-envelope check from mech_drivetrain); VERIFIED LIVE 2026-12-09 (backend43): 6 networks componentized; drivetrain check refuses lift-direct and lift-cycloidal15 though their simulated moves follow |
| msc-6 | M1 actuation envelope | - |
| msc-7 | M2 wear / life (generalised life models, duty-cycle rows) + M3 capability | cited wear and fatigue data per material |
| msc-8 | Assembly Bench page (compose assembly components, run A1-A3) | msc-2..4, cpc-7 |
| msc-9 | Mechanical Bench page (compose mechanical components, run M1-M3) | msc-5..7, cpc-6 |
| cpc-3 | Part Editor page | - |

Proposed first proof cases:
- assembly: the shelf unit, whose sub-assemblies and video runs exist;
- mechanical: one gantry axis drivetrain (arc mgt).

## 7. Open with Dustin

- The two questions in COMPONENT_BINDING_PLAN §9: which columns are required for "complete"; one row per struct field or per
  component.
- Order: assembly first (shelf), mechanical first (gantry axis), or the shared component core first?
- Where duty cycles come from for M2: typed per design, or derived from the device's missions / motion cases?
