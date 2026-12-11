# Engineered items: one thing, many discipline facets (arc eit) - 2026-12-08

Dustin 2026-12-08: "do we have generic component/part definitions that bridge different disciplines yet? Like how a
component like an electric motor may have simultaneously a MultiPhysics, Electronics, Assembly, and Mechanical
definition. Or it may only have segments of that which are defined." / "facets like most things in polari can be a
tree of parent child relations. Composition as a name is probably not descriptive enough."

Status: eit-1 + first eit-2 rules BUILT 2026-12-08 (uncommitted), see §6. Dustin 2026-12-08: "This sounds good" (design accepted; D-eit-1..3 still open). Name of the module and rows is D-eit-1 (proposal below).

## 1. What exists (survey 2026-12-08, econ tree, modules/)

There is no row that names one real thing once and lists its discipline definitions. Each discipline has its own
row and they point at each other by name strings set by whichever module wrote them. One motor today:

| discipline | row(s) | module | link today |
|---|---|---|---|
| electrical / performance | MotorCatalogEntry `cat:ldo-motors:ldo-42sth48-2504ac` (curve, R, L, I) | motors | - |
| behaviour model | PartArchetypeDefinition `at-stepper-motor` + EquationDefinition `eq-mech-stepper-*` | composition, mech | archetype name in families |
| magnetics / multiphysics | MotorDesignDefinition, MotorPartSlot, MaterialMagneticProfile (designed motors only) | motors, magnetics | none to catalogue motors |
| mechanical: casing | MechPartVariant `motor-frame-nema-17` | mech | MotorCatalogEntry.mount_frame |
| mechanical: body | MechPartVariant `motor-body-stepper-ldo-...` | mech | dims motor_ref |
| assembly | MechAssembly `mma-nema17` + CompositionNode / PartComponentDefinition | mech, composition | parameters_json motor |
| supply / cost | SupplySourceProfile, PriceCitation | supplychain | item_ref = `cat:` name |
| electronics | nothing for a motor (CircuitComponentDefinition = SPICE element, SchematicComponent, BoardComponent cover chips and passives) | electrodevice, hwnocode, board | - |

`composition` is the most generic layer but does not do this: PartArchetypeDefinition = a KIND of part (math
model), PartComponentDefinition = a single-material element, CompositionNode = an assembly-tree node. The emm plan
(ELECTRONICS_MECH_MOUNTING_PLAN) designs one more pairwise bridge (board -> mech variant), not a general one.
Precedent: MATERIALS_UNIFICATION_PLAN solved the same problem for materials (one core row, module facets by
`material_ref`, read through `material_view.facet_value`).

## 2. Design

Three trees, kept apart:

1. **Item** - the real thing, once. One row per thing at any level (component, part, assembly, product):
   "LDO 42STH48-2504AC", "NEMA 17 motor on its plate", "the shelf unit". Fields (proposal): name, display_name,
   level, archetype_ref (the kind: `at-stepper-motor`), parent (item tree = physical decomposition: rotor, stator,
   end caps under the motor; motor, plate, screws under the assembly), maker / model when bought, coverage_json
   (derived, see 4), is_prior, provenance_id, notes.
2. **Facet** - one discipline view of an item, as a TREE of rows (Dustin: "a tree of parent child relations"). A
   facet row has: name, item_ref, parent (another facet, '' = top), discipline (mechanical | electrical |
   electronics | magnetic | thermal | multiphysics | assembly | supply | firmware | ...), aspect (casing, body,
   torque-curve, footprint, symbol, field-model, price, ...), target_class + target_ref (the EXISTING row it is, by
   name: `MechPartVariant` / `motor-frame-nema-17`), state (defined | partial | missing | not-applicable), basis
   (cited | derived | knob | undetermined), notes. A discipline may have any depth:

   ```
   item ldo-42sth48-2504ac
   +- mechanical
   |  +- casing        MechPartVariant motor-frame-nema-17           defined
   |  +- body          MechPartVariant motor-body-stepper-ldo-...     defined
   +- electrical
   |  +- motor card    MotorCatalogEntry cat:ldo-motors:...           defined
   |  +- driver        MotorControllerProfile -                       missing
   +- behaviour        PartArchetypeDefinition at-stepper-motor       defined
   +- multiphysics
   |  +- field model   MotorDesignDefinition -                        missing
   |  +- thermal       -                                             missing
   +- electronics
   |  +- symbol / footprint (connector, KiCad)                       missing
   +- assembly
   |  +- used in       MechAssembly mma-nema17                        defined
   +- supply
      +- price         PriceCitation price:cat-ldo-...                partial (is_estimate: NZD inferred)
   ```
3. **Discipline rows stay where they are.** Nothing moves or is rewritten; a facet only POINTS at them. A module
   that wants the link back adds nothing (the facet holds it); later, optionally, an `item_ref` field (additive).

Reading across: one pure reader `item_view.facet(manager, item, discipline, aspect)` -> the target row (like
`material_view.facet_value`), so the simulation, BOM costing, fit checks, electronics and the page start from one
item and pull the view they need, never from another module's internals.

Facet templates per archetype: `at-stepper-motor` says which facets a stepper SHOULD have (the tree above, with
state missing). An item made from the archetype gets the full tree; coverage is then honest by construction
("only segments defined" = the missing leaves).

## 3. Rules

- Names, not imports: the module imports no domain module; targets resolve by name through `manager.objectTables`.
- A facet whose target does not resolve is state `missing` with the name kept, never dropped.
- Items are generated where rows already imply them (every MotorCatalogEntry, every catalogue MechPartVariant that is
  bought whole, every MechAssembly), with their facets linked from the existing name refs; hand-made otherwise.
- Item tree and facet tree are different trees: "the rotor is part of the motor" (item parent) is not "the torque
  curve is part of the electrical view" (facet parent).

## 4. Slices

- eit-0 naming - DEFERRED, KEEP (Dustin 2026-12-08: "we do not need to do renaming right now but ensure we keep
  that for later"). Origin (Dustin 2026-12-08: "use facet names as prefixes for objects where we have overlaps between
  domains"): audit in AI-Notes/evaluations/FACET_PREFIX_AUDIT.md - 13 collision groups, nothing renamed; 0a find /
  design a rename path, 0b new classes follow the rule now, 0c rename collisions module by module (owners first).

- eit-1 rows + manifest: Item, ItemFacet (names per D-eit-1), facet templates on archetypes (new
  `facet_template_json` on PartArchetypeDefinition, additive) ; selftest.
- eit-2 generators: items + facet trees from MotorCatalogEntry (38), motor-body / frame variants, price rows,
  mma-nema assemblies; coverage derived; selftest asserts the LDO tree above.
- eit-3 reader `item_view` + one consumer switched (bom_cost reads price through the item; old path kept until the
  new one passes - keep-old-code rule).
- eit-4 page: item table + facet tree panel (configured rows), coverage column.
- eit-5 more disciplines: boards (BoardComponent / BoardDefinition), electronic parts (CircuitComponentDefinition),
  designed motors (MotorDesignDefinition as the multiphysics facet), materials (the MSM core as a facet of a
  single-material item).

## 5. Decisions for Dustin

- D-eit-1 name. Proposal: module `engineered_items`, rows `EngineeredItem` + `EngineeredItemFacet` ("engineered
  item": any level, any discipline, made or bought; "part" implies a level, "component" collides with
  PartComponentDefinition / SchematicComponent / BoardComponent, "composition" is not descriptive). Alternatives:
  `ProductItem`, `DesignItem`, `ItemDefinition` (+ `ItemFacet`).
- D-eit-2 does `composition` keep PartArchetypeDefinition / CompositionNode as they are (items point at them), or
  do they move under the new module later? Proposal: keep, point at them.
- D-eit-3 discipline vocabulary: a fixed list (above) or rows (a `DisciplineDefinition` table) so new disciplines
  are data. Proposal: rows, seeded with the list.

## 6. Built (2026-12-08, Dustin: "put together the engineered item and try to survey for engineered items")

D-eit-1 taken as proposed ("engineered item"): module `modules/engineered_items`, registered (manifest conforms,
polari-modules.json, feature_imports, polariServer class list + seed line, module_loading FEATURE_MODULES,
app_taxonomy). Rows:
- EngineeredItem (level, archetype_ref, parent = PHYSICAL tree, maker/model, root_class/root_ref, coverage_json).
- EngineeredItemFacet (item_ref, parent = FACET tree, discipline, aspect, target_class + target_ref, state
  defined|partial|missing|not-applicable, basis, rule_ref).
- EngineeredItemDiscipline (22 rows, a tree: electronic > board/pcb/circuit/schematic/breadboard; manufacturing >
  casting/printing/wax; magnetic > magnet-block; each with its class_prefix) - D-eit-3 taken as rows.
- EngineeredItemFacetTemplate (at-stepper-motor: mechanical casing/body, electrical motor-card/driver, behaviour
  model, multiphysics field-model, thermal thermal-model, electronic connector, assembly used-in, supply price).
- EngineeredItemLinkRule: joins as DATA (root rows -> items; join target path == root path, JSON paths allowed;
  named transforms only; constant refs; many; partial-if-estimate). 6 stepper rules.
- custom/item_view.py: plan_items / build_items / item_tree / facet / coverage; analyses eit-build-items,
  eit-item-tree (+ eit-run-* solutions). Imports no domain module.
- Selftest engineered_items_selftest 14/14: fixture tree hand-checked; real seeds -> 38 stepper items, 36 with
  casing + body, LDO 42STH48 -> motor-frame-nema-17 / its body / mma-nema17 / price partial (NZD inferred).
D-eit-2 (composition rows stay put, items point at them) followed.

## 7. Survey: things to unify across facets (2026-12-08, read-only sweep of modules/, spot-checked)

26 real things found with rows in 2+ disciplines. Facet counts (rows seen in files, exact names in the sweep):

| item | level | facets | where its rows are | links today |
|---|---|---|---|---|
| Arduino UNO R3 | product | 12 | board (BoardDefinition arduino-uno-r3, ChipLadderEntry, KitPart arduino-starter-kit:arduino-uno, datasheets, HardwareEnclosure, HardwareSystem uno-class-led, ClockPeer), electrodevice (BoardModel uno-r3, BenchBoard bench-uno-1), pcb (uno_shield HOST), hal (soc_rules) | board.custom.board_object ALIASES is the only resolver; NO mech row (only the text 'Arduino Uno board' in selftests), no price |
| PLA | material | 8 | materials_science PLA, mech MechMaterialOption pla, casting pla-filament, supplychain filament-pla + price, printing_suite 'PLA (generic)' text, shopprofiles limits | pla / filament-pla / pla-filament / free text |
| Voron 2.4 350 | product | 8 | voron PrinterDefinition + PrinterBoard x3 + HardwareApp, ManufacturingCapability voron-2.4-350-fdm, printing_suite / kirimoto profiles, printcam Camera, casting route | printer refs OK; capability uses class-qualified tool_ref 'voron.PrinterDefinition:...' |
| UNO light demo | assembly | 6 | board FirmwareVariant / BenchSystem / ThermalSolution / HardwareSystem, cmod FirmwareSolution, hwnocode LightState | name reuse 'uno-light' |
| Lavet clock M0 | assembly | 6 | motors MotorDesignDefinition clock-lavet-m0, gears GearTrain clock-train-m0, composition fp-m0-stator + nodes, magnetics topology, techtree m0-lavet-stepper, mech bench lavet-v2-* | gears -> motors only |
| Copper magnet wire | material | 6 | supplychain magnet-wire-copper (price), magnetics opt-copper-magnet-wire, composition pc-magnet-wire-32awg, motors MotorPartSlot m1-coils, M1 formula, bizops flows | magnetics item_ref -> supply name |
| Voron 0.2 | product | 6 | voron-0.2-120 / voron-0.2-fdm / starter-voron-0.2 / voron-v02-* chassis rows (generated in code) | 4 name forms |
| LDO 42STH48 (and 37 more steppers) | component | 5 | motors, mech body + frame, mma-nema17, price | BUILT (eit rules) |
| Ferrite ring magnet (M2 rotor) | component | 5 | supplychain price, magnetics opt-sintered-hexaferrite, motors ferrite-pm-m2, M2 formula, mech bench m2-magnet-ring | item_ref ceramic-ring-magnet |
| ATmega328P | component | 5 | board ChipLadderEntry / HardwareEnclosure U1 package / ClockSource / registers, hal SOCS | soc key |
| TMP36 | component | 5 | board KitPart + datasheet, pcb part, electrodevice layout, cmod isotope | 'tmp36' / kit key / MPN |
| also | | 2-4 | ESP32-C3-DevKitM-1, UNO button-clock bench, UNO shield, 2 breadboards, Sovol SV08, Prusa CORE One, PETG, Gridfinity bin on plate, 2020 extrusion, ISO 7380 M5x12, magnetite powder, plunger solenoid (kind only), SimpleFOC driver, 8 mm shaft, Xeon build, carnauba / beeswax / machinable wax | |

Findings that shape the rules:
- `MechPartVariant.item_ref` exists but is empty on all 462 catalogue variants; supplychain points AT mech names
  (iso7380-1-M5x12), so catalogue parts can root items with a price join item_ref == variant name.
- Same thing, different names (need an alias / identity rule, not a rename): UNO (arduino-uno-r3 / uno-r3 /
  arduino-starter-kit:arduino-uno / bench-uno-1), ESP32-C3 (esp32c3 / esp32-c3 / esp32-c3-devkitm-1), PLA (4 forms),
  magnet wire (magnet-wire-copper / opt-copper-magnet-wire, mix-up recorded at motors/objects/motor_parts/_shared.py),
  8 mm shaft (shaft-rod-8mm has no length vs rod-8-L300/L500), Voron 0.2 (4 forms), Lavet M0 (5 forms), motor_ref
  vs body variant ('.' -> '-'; join through dims_json.motor_ref, never by deriving names).
- Kind-only things (no single real row): plunger solenoid, Prusa CORE One (capability only, no PrinterDefinition).
- Some rows are generated in code, not seeded (Voron V0.2 chassis, UNO enclosures): rules must run on LIVE rows.

Next rule sets (eit-2, in this order - richest first, each a selftest with hand-checked trees):
1. boards: root BoardDefinition; joins BoardModel.board_definition, KitPart via an alias facet, HardwareEnclosure
   board, HardwareSystem boards, datasheets for_board, ChipLadderEntry boards_json (contains).  Needs two rule
   features: `contains` (JSON list membership) and an alias table as rows (EngineeredItemAlias) instead of code.
2. materials: root the materials_science core; joins MechMaterialOption.msci_material_ref, Feedstock.material_ref,
   MagneticMaterialOption, PriceCitation via the option's item_ref (two-hop join).
3. catalogue parts: root MechPartVariant (bought families); join PriceCitation.item_ref == name.
4. printers: root PrinterDefinition; joins capability tool_ref (class-qualified form), profiles, boards, camera.
5. designed motors / clock: root MotorDesignDefinition; joins GearTrain.motor_design_ref, MotorPartSlot.design_ref.

## 8. Boards built (eit-2 boards, 2026-12-08, Dustin "go ahead")

Builder additions (data, not special cases): EngineeredItemAlias rows (canonical, alias, scope_class, source - each
identity cites where it is stated; 7 rows: UNO x4 from board_object ALIASES / BoardModel.board_definition /
kit_parts, ESP32-C3 x3); rule fields `match` (equals | in-list: JSON list, comma text, or objects read at
`list_key`) and `use_aliases`. Template at-board (15 leaves); 15 board rules rooted on BoardDefinition.
Selftest 23/23: hand fixtures (in-list, list_key, comma list, alias, alias scope) + real board/electrodevice seeds.

Real seeds: 33 board items. UNO 13 of 16 leaves (chip atmega328p, 5 connectors, 6 datasheets, uno-class-led,
16U2 clock peer, U1+U2, BoardHardware, layout model uno-r3, 17 firmware variants, simavr sim cost, 3 enclosure
rows, kit part); missing: mechanical body, price, thermal model. ESP32-C3 10/16. 30 boards have only their
definition (board module holds rows for UNO / C3 only).
Findings: BoardDefinition.soc is free text ("ATmega328P (typical builds)") - not joinable to ChipLadderEntry.soc_key;
chip-ladder board names (esp32-c6-devkitc-1, rpi-pico2...) differ from BoardDefinition names (esp32-c6,
pico2-rp2350) with no stated identity anywhere - aliases NOT added (would be invented); BenchBoard (owned
instances) and BoardComponent U1/U2 are the next physical-tree children (item parent), not leaves.

## 9. Materials, bought parts, printers, designed motors (eit-2, 2026-12-08, Dustin "okay go on")

Builder additions (all data-driven): `root_alias_path` (the core MaterialsScienceMaterial.aliases_json already states
121 materials' option names - D-mat-1 - so no EngineeredItemAlias rows were needed); `via_rule` (two-hop joins,
comma list of rules); `match='qualified'` ('voron.PrinterDefinition:<name>'); list-valued filters (any of) and
list-valued root values; one leaf per row when two rules find it; OPTIONAL template leaves nothing fills are left
out (only required ones read `missing`); a rebuild prunes the rebuilt items' stale facets. Selftest 30/30.

Dry runs over LIVE tables (backend27 rows):
| set | root | items | facets | notes |
|---|---|---|---|---|
| materials | MaterialsScienceMaterial | 175 | 1818 | 15 priced (some via option.item_ref two hops); 28 have no sections; PLA: core + 16 sections + mech option + casting pla-filament + 5 machine limits, NO price |
| bought parts | MechPartVariant of 23 bought families | 394 | 4985 | all have family + dimension source + core material; 30 a behaviour model (family archetypes); 2 priced (ISO 7380 M5x12 / M8x12) |
| printers | voron PrinterDefinition | 2 | 44 | 2.4-350: capability, 3 limits, 3 boards, app, print + slicer profile, camera; 0.2-120: capability, limits, app, 2 access rows; both: no frame, no price |
| designed motors | MotorDesignDefinition | 6 | 102 | parts + materials; M1/M3 phase bindings; M0 gear train; none verified (MotorVerificationRun table empty), none priced |

Findings (data, NOT fixed here - other modules' rows):
- PLA price: supplychain 'filament-pla' is never stated to be core 'pla' (MechMaterialOption pla.item_ref is '').
  Fix = set pla.item_ref='filament-pla' in mech (owner's call), or core aliases_json.
- Copper magnet wire: magnetics 'opt-copper-magnet-wire' has no msci_material_ref and no core alias -> M1's coils
  and the composition magnet-wire component reach no material. mat-3 (magnetics into the core) is the fix.
- Possible data error: magnetics opt-nizn-ferrite-powder.item_ref AND nizn-ferrite-powder-def.item_ref are
  'mnzn-ferrite-powder' (NiZn pointing at the MnZn price). Flag for the magnetics owner.
- 364 of 394 bought parts have no behaviour model: their family archetype_ref names no PartArchetypeDefinition.
- Voron V0.2 chassis rows (mech chassis generators) name no PrinterDefinition -> printer assembly/frame missing.
- Sovol SV08 / Prusa CORE One: capabilities only, no printer row to root an item on.

## 10. tta-1: binding items to the tech trees (Dustin 2026-12-08: "go ahead")

Asked: "to what level are mechanical, assembly, and electronics capable of integrating now and being bound to the tech
trees for accountability". Survey (live, backend32): 167 nodes, 99 with any segment; electric-motors 0/7 and
manufacturing-devices 0/6 bound; 1 RealArtifact (waxprinter-v1, unproven); 33 of 34 real refs dangle (mostly
software tools: Yosys, OpenROAD, gcc ...); no engineered item linked to any node; AP levels had nowhere to live.

Built (uncommitted):
- techtree_seed: 8 RealArtifacts, hardware_design_ref class-qualified (`motors.MotorDesignDefinition:<name>`,
  `voron.PrinterDefinition:<name>`): clock-lavet-m0, clock-lavet-m0b, clock-assembly-m0, reluctance-6s4p-m1,
  ferrite-pm-m2, dual-stator-axial-m3, voron-2.4-350, voron-0.2-120. Routes point at the existing product-route rows
  (m0b, m1, m2); others empty. proven=False everywhere (no physical evidence).
  10 real assignments: m0-lavet-stepper <- m0 + m0b; m0-wall-clock <- m0b + clock-assembly; m1-switched-reluctance
  <- m1; m2-pm-rotor <- m2; m3-axial-flux <- m3; wax-3d-printer <- waxprinter-v1; 3d-printing <- both Vorons.
  (A motor is NOT bound as the real segment of the device it powers; that is the node's cross ref.)
- Accountability: each artifact's evidence_json carries `{"kind": "accountability", "ap_reached": "unassessed",
  "next_point": "AP1 ...", "verification_runs": 0}`. No per-design AP grading exists yet, so no level is guessed.
- engineered_items: discipline `techtree` (23 disciplines); rules `eit-rule:{design,printer}:techtree-artifact`
  (qualified match on hardware_design_ref) and `:techtree-node` (via the artifact -> TechSegmentAssignment.ref_name).
  Selftests: engineered_items 33/33 (new synthetic check: qualified match, both nodes, no false m0xyz hit); techtree
  75/75.

Still unbound / open (for Dustin):
- drive-electronics, traction-inverter: no drive board item (SimpleFOC profile rows exist but no BoardDefinition).
- crucible-hoist, handheld-drill-driver, miniature-traction-unit, electric-train-engine: no design rows.
- The shelf unit (assembly video) and the solenoid / impulse clock: no tech node to bind to.
- 33 software-tool real refs: re-point as theory, or create records.
- Next: tta-2 derive the AP level from study/verification rows instead of the 'unassessed' placeholder; boards and
  bought parts as artifacts when a node needs them.

### 10b. tta-1b / tta-1c (Dustin 2026-12-08: "for shelf unit yes, for solenoid yes, for a solenoid specific clock no,
that is just a sample not a core technology. Software should be able to be marked as done")

- RealArtifact gains `artifact_kind` (hardware | software | standard); techtree_analysis `_soft_done`: software done =
  proven by a recorded Polari run (evidence names the committed report + printed version) + open route with source and
  a verified licence; standard done = used in a recorded run + a cited spec; no commercial route for either. Hardware
  unchanged (physical proof + both routes). The artifact upsert API accepts artifact_kind.
- 35 records for the compute-lod tool refs (computelod_seed untouched): 13 software DONE (riscv-gnu-toolchain, gcc,
  binutils, Yosys, Icarus Verilog, PicoRV32, OpenSTA, SKY130 PDK, SKY130 libraries, ngspice, Magic, OpenROAD,
  OpenVAF), licences read from upstream licence files 2026-12-08 (URLs on each row; all allow commercial use +
  derivatives); 4 standards used but waiting for a cited spec (ELF, Liberty, LEF, Verilog-A); 14 never run here
  (ABC, BOOM, CVA6, Ibex, KLayout, OpenLane, Renode, Rocket, VexRiscv, Verilator, clang, llvm/clang, nextpnr, spike).
- New node electric-motors/solenoid-actuator, bound to latch-12v-6mm-r2 (works in sim) and demo-24v-40mm (fails hot,
  kept bound so the negative result is seen). Designs live in code (solenoid_geometry.DESIGNS), not rows yet.
  The impulse clock is a sample use, not a node.
- New tree `mechanical-assemblies` (baseline domain tree #10) with node shelving-unit, bound to
  shelf-unit-three-way. Not in manufacturing-devices: that tree's check "every device names its motor" holds the
  bootstrap chain to powered devices, and was kept, not relaxed.
- techtree selftest 77/77 (new: software/standard done-tests; every techtree-seeded real ref has a record).
