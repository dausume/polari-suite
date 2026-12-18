# Buildings (arc bld)

**Status:** bld-1 built 2026-12-18 on framework `isle/work`, not merged yet. Owner: isle-core.

## 1. Rulings (Dustin, 2026-12-18)

> "building architecture should likely be it's own module we put eco-homes into, it has it's own significant sets of
> considerations seperate from just what we have been doign for assemblies."

> "buildings probably, and we should define sub-modules for such things, homes and greenhouses can be different
> submodules and so on"

- **D-bld-1:** buildings get their own module, `buildings`. The machine parts model in `openmachines` is not stretched to
  fit them.
- **D-bld-2:** one sub-module per kind of building. `buildings_homes` first; `buildings_greenhouses` and others follow.

> "we should make sure building material specific values and properties are tracked as a sub-object of a standard
> polari material defiend via materials science. Design should be according to standard architectural designs and
> building codes and/or leverage GD&T from mechanical engineering where it makes sense to"

- **D-bld-3:** a building material is a core `MaterialsScienceMaterial`. Its building values are sub-objects of it:
  `MaterialSection` and `MaterialPropertyValue` rows with `contributed_by = 'buildings'`, as mech, magnetics and casting
  already contribute theirs. Buildings keeps no material table of its own.
- **D-bld-4:** design follows standard architectural practice and building codes, cited side by side as the joining
  standards are. Sizes, fits and tolerances go through `tolerancing` (GD&T) where that fits; construction tolerances
  that a code or trade standard states are cited from there.

## 2. Shape

Sub-modules are separate modules with the `buildings_` prefix that require `buildings`, the way `mech_belts` and
`mech_rails` sit beside `mech`.

| module | owns | seeds |
|---|---|---|
| `buildings` | `Building`, `BuildingSystem`, `BuildingOrder`, `BuildingOrderLine`, `BuildingCostLine` | the 15 systems |
| `buildings_homes` | `HomeModel` | Seed Eco-Home 4 and 5; the Seed Eco-Home 4 buy list |
| `buildings_greenhouses` | not built | |

Rules carried over from the other arcs: every number has a source and a quote; missing is unknown, never 0; metric
beside the printed value; other modules are named by data reference, never imported.

Rules that are new here:
- **A buy list is not a design quantity.** An order says which buildings it covers and quotes its sheet on that. Nothing
  is divided between buildings without a source.
- **Counts keep their printed unit.** `as printed` where the sheet states none.
- **Non-material costs are rows too** (land, permits, labour, carrying costs, travel), apart from materials.
- **Section and system are two fields.** The section is the sheet's header; the system is our reading of it.

## 3. bld-1: what was built

- The "Final" sheet that *Seed_Eco-Home_4_BOM* (revision 307303) links first: 367 order lines in 14 systems, 21 cost
  lines in six groups.
- The sheet covers more than one house ("both houses", "for 3 houses", "150 R2000, 114 R1300") and prints no unit.
- Its materials total, $60,000, agrees with the Seed Eco-Home 4 page's "$60k including 6kW PV".
- Seed Eco-Home 4's floor area is not stated on its page. Seed 5's is: 2000 sf.
- Seed Eco-Home 7 has no list yet: its BOM page holds seven product links.
- The same list had gone into `openmachines` as machine part uses for a few hours (mpm-16); that was taken out.

## 4. Slices

| slice | builds | proof |
|---|---|---|
| bld-1 | the two modules, the Seed Eco-Home 4 buy list | hand-checked rows; the Labor lines add up to the printed total |
| bld-2 | building materials on the core material model (D-bld-3): core materials for what the buy list uses (softwood lumber, OSB, plywood, PVC, EPDM, fibreglass, concrete), each with cited values in sections contributed by `buildings`; `BuildingProduct` rows for what is a product, not a material (a 2x6 stud: nominal name, actual size, the material it is made of); order lines linked to products | a nominal 2x6 never used as 2 x 6 inches; a material value read back through the core material view |
| bld-2b | vocabulary: building properties the core vocabulary lacks (thermal resistance per thickness, vapour permeance, fire class, strength grade), proposed to the materials owner | each key with its unit and a cited definition |
| bld-3 | design quantities per building, where a source states them (CAD, module breakdown pages) | an order and a design quantity for the same item, kept apart |
| bld-4 | `buildings_greenhouses`: OSE's aquaponic and Longpond greenhouses | says what their pages do not state |
| bld-5 | codes and checks (D-bld-4): a `BuildingCode` source row per code and edition, criteria per clause, judged side by side with signed margins as in joining; spans and loads, heat loss (through `thermal_schematics`); construction tolerances through `tolerancing` | each against a cited clause; a design that fails is a completed run |
| bld-6 | pages | with pol-core |

## 4b. Hardwoods (Dustin, 2026-12-18)

> "Incorporating in hardwoods as a new material is something we need to do if it is used as a building material in eco
> houses"

They are used, as interior trim, so they go into bld-2 as core materials:
- **Red oak:** "Master" sheet rows 719-723 and 740-744, a store receipt pasted into the sheet: "1/2X4-4' CLR RED OAK BRD
  S4S ... Size: 7/16\" x 3-1/2\" x 4' Actual Size" and "1X2-8' CLR RED OAK BOARD S4S ... Size: 3/4\" x 1-1/2\" x 8' Actual
  Size". These lines print nominal and actual size side by side.
- **Oak, kind not stated:** row 798-802, "Unfinished Oak Cove/Inside Corner Moulding", 3/8 x 3/8 x 4'.
- **Basswood:** rows 726-730, "Unfinished Hardwood Reversible Fluted Moulding ... Color: Unfinished Basswood".
- **Hardwood, species not stated:** "Final" sheet row 502, "casing | white hardwood", count 1.
- **Not hardwood:** "Spring Birch" is the colour of a vinyl plank floor; "special walnut" is a stain colour. The butcher
  block's wood is not stated.

Property values need a cited source; the USDA Forest Products Laboratory *Wood Handbook* is the candidate (not fetched
yet). A species gets values only where the source prints them for that species; "hardwood, species not stated" gets
none.

## 5. Open questions

- Which third house does "for 3 houses" mean?
- "R1300" for the Maysville house: 1300 of what? No page read says.
- Codes: which ones a Seed Eco-Home is held to. *Seed_Eco-Home_4_Industry_Standards* has not been read.
