# Facet-prefix audit of row class names (arc eit) - 2026-12-08

STATUS: renames DEFERRED, kept for later (Dustin 2026-12-08: "we do not need to do renaming right now but ensure
we keep that for later"). Tracked as eit-0 in plans/ENGINEERED_ITEM_PLAN.md. New classes follow the rule now.

Dustin 2026-12-08 (on ENGINEERED_ITEM_PLAN): "check we use facet names as prefixes for objects where we have
overlaps between domains". Extends the mech-prefix rule (2026-12-08: prefix mechanical classes with mech) to every
discipline facet.

Method: every `class X(treeObject)` under framework/modules (econ tree, 1109 classes) split into words; a word used
by classes in 2+ modules is an overlap; a class in an overlap is OK when its name starts with its facet (or a facet
path, general to specific: Board, BoardThermal, MagnetBlock). Script and raw index:
scratchpad class_terms.json (regenerate with the snippet in §4). Nothing renamed.

## 1. Proposed rule

A row class whose leading noun is used by another domain carries its FACET PATH as a prefix, outermost first
(facets are a tree, so the prefix is a path: `Board` < `BoardThermal`; `Mech` < `MechMotion`). A word that only one
domain uses needs no prefix. Shared item-level concepts (the item itself, its facets, failure modes, the material
core) stay unprefixed: they ARE the bridge.

Facet names used as prefixes (proposal, = the D-eit-3 discipline rows): Mech, Electrical, Electronic (sub-facets
Board, Pcb, Circuit, Schematic, Breadboard, Soc), Firmware, Magnetic (sub-facet MagnetBlock), Thermal, Multiphysics
(Fem, Field), Assembly, Manufacturing (Casting, Wax, Print), Supply, Render.

## 2. Real collisions (same word, different thing, no facet prefix) - priority order

| # | word | collision | classes without the facet | proposed |
|---|---|---|---|---|
| 1 | Part | PCB part vs mech part vs item | pcb `Part`, `PartPowerInput`, `PartTemperatureBehaviour`, `PartTemperatureCurve`, `PartThermalModel`; board `KitPart`, `PartBoard`, `ProtectionPart` | `PcbPart*` (`PcbPartThermalModel` ...), `BoardKitPart`, `BoardProtectionPart` |
| 2 | Clock | a timepiece (impulse clock) vs a clock signal | motors `ClockScaleDefinition`, `ClockSceneLayerDefinition`, `ClockViewDefinition`; board `ClockSource`, `ClockPeer`, `ButtonClockEvent/State` | `MechClock*` (or `ImpulseClock*`); `BoardClock*` |
| 3 | Block | magnet blocks vs logic / register blocks | magnetics `BlockLayoutDefinition`, `BlockPlacement`, `BlockSizeVariant`; board `BlockBehaviour` | `MagnetBlock*`; `BoardLogicBlockBehaviour` |
| 4 | Schematic | PCB (KiCad) schematic vs no-code schematic component | pcb `Schematic`, `SchematicNet`, `SchematicSheet`, `SchematicSymbol`, `Symbol` | `PcbSchematic*`, `PcbSymbol` (hwnocode `SchematicComponent*` -> `HwSchematicComponent*` or keep as the schematic facet owner) |
| 5 | Placement / Route / Net | PCB vs breadboard vs suite / vpn | pcb `Placement`, `Route`, `NetEndpoint`, `NetGeometry`; electrodevice `ComponentPlacement`, `LayoutEdit` | `PcbPlacement`, `PcbRoute`, `PcbNet*`; `BreadboardComponentPlacement`, `BreadboardLayoutEdit` |
| 6 | Component | single-material element vs electronic component | composition `PartComponentDefinition` | `AssemblyMaterialComponent` (it is one material + shape) - with D-eit-2 |
| 7 | Interface | assembly joint interface vs hardware / USB interface | composition `InterfaceDefinition` | `AssemblyInterfaceDefinition` |
| 8 | Thermal | board thermal vs pcb part thermal vs casting vs multiphysics thermal | board `ThermalMitigation`, `ThermalSolution`, `ThermalSystem` | `BoardThermal*` |
| 9 | Contact / Joint | mech contact / joint vs board enclosure contact vs magnet mortar joint | board `EnclosureContact`, `PackageContact`; magnetics `JointMortarAssignment` | `BoardEnclosureContact`, `BoardPackageContact`; `MagnetBlockJointMortar` |
| 10 | Field / Flux / Material role | magnetic field views vs light field / FEM field; magnetic vs heat flux; material use role vs the material core | magnetics `FieldViewDefinition`, `FieldViewGroup`, `FieldThresholdBand`, `FluxNodeDefinition`, `MaterialUseRole` | `MagneticField*` (or `MultiphysicsField*` if they serve every field), `MagneticFluxNode`, `MagneticMaterialUseRole` |
| 11 | Bench | electronics bench vs mech workbench | board `Bench`, `BenchConditions`, `BenchConnection`, `BenchInteraction`, `BenchSolution`, `BenchSystem`; electrodevice `BenchBoard` | `ElectronicBench*` (mech already `MechBench*`) - or one shared bench item with facets (D) |
| 12 | Dimension / Access / Tool | mech rows with generic names | mech `DimensionSource`, `AccessProfile`, `ToolAccess` | `MechDimensionSource`, `MechAccessProfile`, `MechToolAccess` |
| 13 | Device | electronic device vs CI pipeline device | cicd `PipelineDevice` (cntfet `AlignedCNTFETDevice` is prefixed by its technology) | `CicdPipelineDevice` (low priority: software) |

Not collisions (word overlaps, meaning distinct and already scoped by a facet or technology): Firmware* (board,
firmwarefaults), Motor*, Mech*, Magnetic*, CNTFET*/FET*/SiliconFET*, Spice*, Gcode*, KiCad*, Soc*, Usb*, Render*
(the render facet; mech `RenderingMaterial` -> `RenderMaterial` for consistency), Manufacturing* (spans casting /
printing / mech: a facet of its own). Profile / Scenario / Policy / Model / Node / API: generic suffixes, not facets.

Item-level (stay unprefixed, become the bridge): PartArchetypeDefinition (the kind of an item), FailureModeDefinition,
FunctionalPartDefinition, CompositionNode (until D-eit-2), the material core (Material, RawMaterial,
ReferenceMaterial).

## 3. What a rename costs (why nothing was renamed)

A class name is the CRUDE endpoint (`/<ClassName>`), the DB table, the seed pair key, the manifest `classes` /
`imports`, page DisplayDefinition rows, TableDefinition rows, frontend references and every cross-module name ref
(`target_class`). A rename is a migration, not an edit. No class-alias / rename path is known in the framework
(not surveyed yet - eit-0a). Keep-old-code rule applies: old class stays until the renamed one passes its tests
live.

Proposed order:
- eit-0a survey: is there a rename / alias path in polariDataTyping / polariDBmanagement? If not, design one
  (new class + one-time copy analysis + old class read-only until verified).
- eit-0b NEW classes follow the rule from now (cheap). Today's new rows comply: MechMotorMountStandard, mech
  families motor-frame-nema / motor-body-stepper / motor-plate-nema / shaft-coupling (row names, mech-owned).
- eit-0c rename the collisions in §2 in priority order, one module at a time, owners asked first: magnetics field
  views may be Codex's visualization side - never edit Codex's files; board / pcb / hwnocode belong to the embedded
  arc.

## 4. Regenerate

```
python3 - <<'EOF'   # from framework/modules
import re, os, json, collections
cls = {}
for root, _, files in os.walk('.'):
    if '__pycache__' in root or '/upstream' in root: continue
    for f in files:
        if f.endswith('.py'):
            s = open(os.path.join(root, f), errors='ignore').read()
            for m in re.finditer(r'^class (\w+)\((?:[\w.]*\.)?treeObject\)', s, re.M):
                cls.setdefault(m.group(1), set()).add(root.split('/')[1])
print(len(cls))
EOF
```
