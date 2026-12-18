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
| bld-2 | building materials as stock: lumber (nominal and actual size), sheet goods, insulation by R-value, pipe and wire by trade size; read the "Master" sheet's "Actual Dimensions" column | a nominal 2x6 never used as 2 x 6 inches |
| bld-3 | design quantities per building, where a source states them (CAD, module breakdown pages) | an order and a design quantity for the same item, kept apart |
| bld-4 | `buildings_greenhouses`: OSE's aquaponic and Longpond greenhouses | says what their pages do not state |
| bld-5 | checks: spans and loads, heat loss (through `thermal_schematics`), codes side by side | each against a cited rule |
| bld-6 | pages | with pol-core |

## 5. Open questions

- Which third house does "for 3 houses" mean?
- "R1300" for the Maysville house: 1300 of what? No page read says.
- Codes: which ones a Seed Eco-Home is held to. *Seed_Eco-Home_4_Industry_Standards* has not been read.
