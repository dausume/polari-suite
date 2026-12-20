# Buildings (arc bld)

**Tabled 2026-12-20 (Dustin):** "We had best leave the building work tabled for a bit ... we are not making buildings anytime soon, OSE is, but my project polari ... is for now just meant to be focused on shelving and the bare minimum routes to make them viable." bld-1 to bld-7 stay as built (last push framework dev-holiday 77c5d3d9). The offered next steps (EM 1110-1-1905 Tables 1-2 and 4-8, a sourced snow load, R802.4, settlement by EM 1110-1-1904) wait. What carries over to shelving: the source-and-quote rows, the tolerance rows, and the proven-engine gate (the cft-8 frame solver reuses the Design Aid 6 proofs).

**Status:** bld-1 and bld-2 built 2026-12-18 and pushed (framework dev-holiday 7e0f4830; scratch boot on e48c37b8 clean: 45 min, 0 tracebacks, rows as expected). Owner: isle-core.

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
| `buildings` | `Building`, `BuildingSystem`, `BuildingOrder`, `BuildingOrderLine`, `BuildingCostLine` | the 16 systems (bld-4 added growing systems) |
| `buildings_homes` | `HomeModel` | Seed Eco-Home 4 and 5; the Seed Eco-Home 4 buy list |
| `buildings_greenhouses` | `GreenhouseModel`, `GreenhouseModule` (built 2026-12-18, see 3e) | Aquaponic Greenhouse 1 and 2, the LongPond concept; the Modular Greenhouse BOM workbook |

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
| bld-4 | **done 2026-12-18, see 3e.** `buildings_greenhouses`: OSE's aquaponic and Longpond greenhouses | says what their pages do not state |
| bld-5 | **first part done 2026-12-18, see 3d; both joist tables in full, see 3f.** codes and checks (D-bld-4): a `BuildingCode` source row per code and edition, criteria per clause, judged side by side with signed margins as in joining; spans and loads, heat loss (through `thermal_schematics`); construction tolerances through `tolerancing` | each against a cited clause; a design that fails is a completed run |
| bld-6 | structure engine (Pynite): built, see 3c | done: 18 published formulas reproduced |
| bld-7, bld-8 | ground and energy engines, see 4c | a published worked example reproduced by each engine |
| bld-9 | pages | with pol-core |

## 3b. bld-2: what was built (2026-12-18)

- **Materials on the core model (D-bld-3).** `buildings/custom/materials.py` builds core `MaterialsScienceMaterial`,
  `MaterialSection` and `MaterialPropertyValue` rows, contributed by `buildings`. No vocabulary key had to be added:
  bending strength, bending modulus, crushing strength and shear were already there.
- **Sources read by a tool:** Wood Handbook FPL-GTR-282 Table 5-3a (113 species, green and 12 %), and PS 20-25 Table 3
  (39 nominal sizes with least dressed sizes, dry and green). Files under `~/mech-app/incoming/buildings/`.
- **Seeded for Seed Eco-Home 4:** nine red oak species and American basswood with values; "red oak" as a group with
  ranges; oak, hardwood, pine and softwood not named closer, without values. Nine products. 12 order lines linked.
- **GD&T (D-bld-4), first use:** each product size is a `TolSizeTolerance` row. A standard minimum is one-sided.
- **Findings:**
  - The framing lumber's species and grade are printed nowhere in the two sheets. Without them no strength of a stud or
    joist can be cited, so a structural check of the frame needs that answered first.
  - `tolerancing` needs both deviations and answers "unknown" for a one-sided limit. To raise with pol-core.
  - The red oak boards' actual sizes equal the softwood minimums for the same nominal names. No hardwood size standard
    was read.
  - Specific gravity in the table is ovendry weight over volume at the stated moisture: not a density. Density,
    shrinkage and the across-the-grain constants are still to read (chapters 4 and 5, other tables).

## 3c. bld-6: what was built (2026-12-18)

Dustin: "Go ahead and start with pynite". On the framing's unknown species: "look through OSEs other pages but also
you can just take the lower and upper bounds of different variants of that species and test using all of both kinds".

**D-bld-5 (from the second quote): an unnamed species is bounded, not guessed.** When a source names a kind of wood
and no species, the member is run at the lowest and the highest value of every species of that kind that we hold.

- **Sub-module `buildings_structure`** (requires `buildings`). Rows: `StructureProof`, `StructureMemberCase`. Bridge
  `custom/pynite_bridge.py`. Analyses `bld-structure-engine-proofs`, `bld-structure-member-case`, each with a
  solution `bld-structure-run-...` to ask it over the API.
- **Engine: PyNiteFEA 2.0.2** (MIT; the licence file in the wheel was read). 2.0.2 is the newest release whose stated
  requirements fit the backend image's numpy 2.1.3; from 2.1.0 the package asks for numpy >= 2.4.0. 3.3.0 gave the
  same answers on numpy 2.1.3 in a trial, but against its own metadata, so it is not used. Moving to 3.x waits on the
  image's numpy. `requirements.txt` pins `PyNiteFEA==2.0.2` and `prettytable==3.19.0`: the next image build installs
  them. Until then the engine is absent on built images and every structure result is a refusal that says so.
- **Proved first.** Four figures of AWC Design Aid No. 6 (Figures 1, 15, 23, 29: simple beam, propped cantilever,
  fixed-fixed, two equal spans; 18 formulas, read from the page images because the formulas are drawn). The engine
  must reproduce all of them in the running process before a member result is returned. Tolerance 1e-9, except the
  two formulas printed with the rounded divisor 185 (exactly 184.6), where the tolerance is that rounding (0.5/185).
  All 18 held on the first run; the worst exact one was off by 5e-16. No tolerance was changed after a run.
- **Material `wood-softwood`** (core reference material, contributed by buildings): the lowest and highest of all 47
  softwoods of Wood Handbook Table 5-3a. Bending modulus 5.5 to 13.7 GPa at 12 % (Northern white cedar to slash
  pine), 4.4 to 11.0 GPa green. The table holds species never sold as framing, so this is wider than any yard's.
- **Two joist cases of Seed Eco-Home 4** (buy-list rows 193 "2x12x16" and 214 "2x12x20 joists"), each at its full
  bought length under 1 N/mm, run at both ends of the range, dry on the dry least size and green on the green one:

  | Case | Span used | Midspan deflection per 1 kN/m | Bending stress per 1 kN/m |
  |---|---|---|---|
  | row 193, 2x12 | 4876.8 mm (16 ft, upper bound) | 7.3 to 20.3 mm | 5.3 to 5.7 MPa |
  | row 214, 2x12 | 6096 mm (20 ft, upper bound) | 17.7 to 49.6 mm | 8.2 to 9.0 MPa |

  The verdict of both is `unknown`. Missing: the design span (a bought length is only the longest it can be), the
  design load, and design values for a grade with a code's limits.
- **OSE pages searched for species and grade (2026-12-18): nothing.** Seed_Eco-Home_4, _5, _4_Industry_Standards,
  _4_Calculations, _4_Build_Instructions, _4_BOM, Seed_Home_v2, Lumber_Sourcing and three wiki searches. No species,
  grade, design load, spacing or code year. Not fetched: Seed_Home_2_Calculations, Seed_Eco-Home_Design_Guide,
  Rich's_Seed_Eco-Home_Design, and the Google documents the Calculations page points to.

Findings:
- The "16" in "2x12x16" has no unit in the sheet. It is read as feet and the case says so.
- Clear-wood strength is carried beside each stress for scale and never makes a pass.
- Pynite's member needs G, Poisson's ratio, density, the other second moment and a torsion constant. In a planar
  beam they do not enter; they are set to 1 and a selftest shows that 777 gives the same numbers.

Next for structure: joist spacing and spans (bld-3 design quantities), a load source (bld-5: which code), design
values by species group and grade (a source still to choose and read; none has been),
then studs as columns and a wall or roof frame.

## 3d. bld-5 first part, D-bld-6, and what the ground engine showed (2026-12-18)

Dustin, 2026-12-18: "the materials are owned by the general material object we already use for everything else, we can
have a dedicated sub-object for building materials. Everything else just go with your recommendations or find solutions
if they are not listed".

**D-bld-6: there is no separate vocabulary owner to ask.** The material is the core material object. Values that only
buildings use (thermal resistance per thickness, vapour permeance, fire class, strength grade and its design values)
go in a dedicated building sub-object of the core material, owned by `buildings`; the core vocabulary file is not
edited for them. bld-2b is therefore no longer a proposal to another owner. Not built yet: no such value has been read
from a source. The first candidates are the design values the code's span tables rest on.

**Which code first: the International Residential Code** (the recommendation, now taken). The edition held is 2012,
because it is the one that could be read: the scan Public.Resource.Org published as law incorporated by reference
(sha1 475dd149...; no text layer, pages read by eye). The current edition at codes.iccsafe.org refused automated
reading. A row says what this edition prints, never which edition is in force at a site; whether Missouri or DeKalb
County enforce any is not known.

Built (framework `66e86306`): row class `BuildingCodeValue`, source `bsrc-icc-irc-2012`, 145 values: 9 least live loads
(Table R301.5; rooms 40 psf = 1.916 kPa, sleeping rooms 30 psf = 1.437 kPa, by the code's own factor 0.0479), 8
deflection limits (Table R301.7; L/360 floors with plaster or stucco, L/240 other members), 128 longest spans of 2 x 12
floor joists (Table R502.3.1(2): 4 spacings x 4 species groups x 4 grades x 2 dead loads; 3073.4 mm to 7086.6 mm). The
table as read is consistent with itself (no span grows with wider spacing, lower grade or heavier dead load).

`member_case` now carries a `code` block. Spacing is not stated by the design, so the engine runs at each spacing the
span table lists, at both loads and both limits. A bought length is an upper bound on the span: it can meet a limit,
never fail it.

| Joist row | Span table (cells that allow it) | Deflection, 40 psf, L/360 |
|---|---|---|
| 193, 4876.8 mm | 74 of 128 | meets at 304.8 mm spacing over the whole softwood range (4.2 to 11.9 mm against 13.5); unknown at wider spacings |
| 214, 6096 mm | 23 of 128 | unknown at every spacing; at 609.6 mm even the stiffest softwood would break it if the span really were the bought length |

Not read: Table R502.3.1(1) (sleeping areas), the other joist sizes, roof, snow, wind and seismic loads, walls,
foundations, and the design values behind the span tables. Strength is still not judged.

**Lumber least sizes.** Since pol-core's gdt-8, the 8 `TolSizeTolerance` rows that come from PS 20's minimum sizes say
`limit='min'` (framework `abbddf2b`); `tolerancing` answers them with a least size and no greatest size. The 4
printed-actual trim rows state no tolerance and stay unknown.

**Ground engine (bld-7): not built, and why.** geolysis 0.24.1 was tried in a scratch container: MIT (licence file
read), installs beside the image's numpy. Its source shows that its "Terzaghi" method uses Terzaghi's Nc and Nq with
N-gamma = (Nq - 1) tan(1.4 phi), which the one source read (Kouretzis, *Fundamentals of Foundation Engineering and
their Applications* 2e, CC BY 4.0, section 5.04) attributes to Meyerhof (1963), and it rounds each factor to two
places. That book's own examples use other factors (Australian Standard AS 5100.3) and none matches the engine's
mix. The US government manuals that would hold a Terzaghi worked example (EM 1110-1-1905, UFC 3-220-10, FHWA
NHI-06-089) refused automated download. Until a published example is in hand that the engine reproduces, nothing is
built on it. Ways forward: Dustin saves one of those PDFs locally; or the proof is made against the engine's Vesic
method from a source that prints one.

## 3e. bld-4: greenhouses (2026-12-18)

Dustin: "Greenhouses submodule may be good for now". Module `buildings_greenhouses`, requires `buildings`.

- **Row classes:** `GreenhouseModel` (a height as a value or a range with what it measures, frame spacing, glazing,
  purpose, licence line, each beside its quote) and `GreenhouseModule` (one kind of prebuilt module: count, what one
  is made of, glazing panels as printed and in mm).
- **Buildings:** Aquaponic Greenhouse 1 (2015; 7 ft front wall; 4 ft centres), Aquaponic Greenhouse 2 (2016; 8 ft
  front walls; 2 ft centres, "for easy code compliance"), LongPond (a concept; "1-2 m").
- **The Modular Greenhouse BOM workbook** (sha1 36f2503482, linked from *Modular_Greenhouse_BOM* revision 168537): 60
  order lines and 8 module kinds, generated by `ose-tools/buildings/gh1_bom.py`.
- **What the sources do not state:** length, width and floor area of either build; where greenhouse 2 stands; a
  unit or currency for the workbook's numbers; a total for the build.
- **Where the workbook disagrees with itself (both kept):** roof panel 48 by 192 in against 48 by 168 in; 3 doors
  against 4; glazing 6 mm in places, 8 mm in others, and an 8 mm sheet in the actual order.
- **Found on the way:** the roof sheet prints "SYP #1" and "SYP #2", the first species and grade in any OSE list
  read. The IRC 2012 tables held have a Southern pine column, so these rafters are the first members that could be
  judged with a stated species once the rafter tables (R802.5.1) are read.
- **Core change:** building system `bsys-growing-systems`; the "softwood, species not stated" material is one shared
  helper, so homes and greenhouses seed the same row.
- **Not read:** the Drive folders (Sweet Home 3D designs, build instructions for both greenhouses), FreeCAD files,
  slide decks, the "experimental build cost" sheet, the build log's pond temperatures and heater notes. The sizes
  are most likely in the design files.
- **Next for greenhouses:** sizes from the design files; the log's thermal record as measured data; the roof
  rafters as structure cases; heat loss, which needs the energy engine (bld-8).

## 3f. bld-5 second part: both floor joist tables in full (2026-12-18)

Dustin: "joist tables after if you have time".

- **Held now:** Table R502.3.1(1) (sleeping areas, 30 psf) and Table R502.3.1(2) (living areas, 40 psf), each for
  2 x 6, 2 x 8, 2 x 10 and 2 x 12: 1024 cells, 1041 `BuildingCodeValue` rows with the loads and limits.
- **How the reading was checked:** the 2 x 12 columns read earlier were read again and agree in all 128 cells; all
  1024 cells pass five orderings (wider spacing, lower grade, heavier dead load, shallower joist and heavier live load
  never lengthen a span).
- **One cell kept as the scan prints it:** sleeping areas, Hem-fir #2, 2 x 12 at 19.2 in, "17-1". Its neighbours
  suggest a longer span (about 18 ft). The shorter reading is kept and the row says so.
- **Seed Eco-Home joists against both tables:** the 16 ft length is allowed in 74 of 128 living-area cells and 95 of
  128 sleeping-area cells; the 20 ft length in 23 and 46. Both stay unknown until species group, grade, spacing and
  dead load are stated.
- **Still not read:** rafter and ceiling joist tables (R802), girders and headers, cantilevers, snow and wind loads.

## 3g. bld-5 third part: rafter tables, and the first greenhouse roof check (2026-12-18)

Dustin: "rafter tables sound good".

- **Held now:** Table R802.5.1(1) (roof live load 20 psf, ceiling not attached, L/180) and R802.5.1(2) (ceiling
  attached, L/240), 2 x 4 to 2 x 12: 1280 cells; 2321 `BuildingCodeValue` rows in all. 112 cells print "Note b"
  (span exceeds 26 feet) and are held as "more than 26 ft", never as a span. All 1280 cells pass five orderings.
- **`judge_span` grew:** it can be narrowed by what is stated (species group, grade, dead load) and takes the
  member's own spacing. New verdict **`not-covered`**: the spacing is wider than the table lists, so the prescriptive
  table says nothing. It is neither a pass nor a failure.
- **Greenhouse 1 roof (`buildings_greenhouses/custom/roof_check.py`):** 16 ft 2x8 "SYP #1" at the stated 4 ft
  centres is **not covered**: the tables stop at 24 in. OSE's own review says the 2015 version "may pass code, but
  only with engineering approval" and that the move to 2 ft centres in 2016 was "for easy code compliance"; the table
  shows why. At 2 ft centres the same rafter may span 17-9 at 10 psf dead load (16 ft meets it) and 15-4 at 20 psf.
- **Readings of mine, marked as such:** "SYP" is read as the code's Southern pine group.
- **Missing for a verdict:** the site's ground snow load (decides which rafter table applies; tables (3) to (8) for
  30, 50 and 70 psf are not read), the dead load, the design span, greenhouse 2's rafter size and grade.
- **Not served over the API yet:** the roof check is a function with a selftest.

## 3h. bld-5 fourth part: the snow-load rafter tables (2026-12-18)

- **Held now:** all eight rafter tables, R802.5.1(1) to (8): 5120 cells, 6161 `BuildingCodeValue` rows in all.
  Tables (3) to (8) are for ground snow loads of 30, 50 and 70 psf, each with the ceiling not attached and attached.
- **Checked:** every ordering over all 3840 new cells (spacing, grade, dead load, depth, deflection limit, snow), and
  rows the tables print identically are identical in my reading across all 5120.
- **Kept as printed, each row saying so:**
  - table (4) prints one cell as "10-" with no inches: held as "at least 10 ft", never as a span;
  - table (6) allows 16-8 where table (4) allows 15-11 for the same cell, although (6) has the tighter limit: the
    code disagrees with itself, both kept;
  - tables (7) and (8), Hem-fir SS 2 x 12 at 24 in: 13-11 and 12-4, odd beside their neighbours, confirmed at 300 dpi.
- **Greenhouse rafter (2x8 Southern pine #1) at 2 ft centres, dead load 10 psf, no ceiling:** 17-9 with no snow
  table, 14-9 at 30 psf of ground snow, 12-0 at 50, 10-5 at 70. A 16 ft bought length is longer than every snow
  figure, so the design span is what decides it.
- **Still missing:** a ground snow load for any site. The code leaves it to the jurisdiction (Table R301.2(1)); its
  map is a figure, and a value read off a map by eye would be my guess, not a source. Needs a county or ASCE figure.

## 3i. bld-4b: the greenhouse roof check is served (2026-12-18)

- The roof-rafter check is served the way `buildings_structure` serves its results: a read-only analysis
  `bld-greenhouse-roof-rafters` and a solution `bld-greenhouse-run-roof-rafters`. Input `building` is a
  Building name; left empty, every greenhouse held is answered.
- Called live in a scratch boot (framework 2e1f65e4, all modules): greenhouse 1 `not-covered` (4 ft centres,
  tables stop at 24 in), greenhouse 2 and LongPond `unknown` with what is missing listed, a building not held
  is reported as not held. None of these is a pass.
- Guard added to the greenhouses selftest: the 4 lumber products and 8 size tolerances seeded by both
  `buildings_homes` and `buildings_greenhouses` are identical (a second seed of an existing name is skipped,
  so a difference would be silent).
- Still needed for a real verdict: a sourced ground snow load for the site, the roof dead load, the design span.

## 3j. bld-7: the ground, by the manual's own formulae (2026-12-19)

Dustin saved EM 1110-1-1905 ("Bearing Capacity of Soils", U.S. Army Corps of Engineers, 30 October 1992; sha1
b27db469...) on 2026-12-19. That settled the engine question of 3d.

- **geolysis is not taken.** It reproduces the manual's clay example (7.98 against 8 ksf) but gives 6.54 ksf where the
  manual's Vesic method prints 5.86 for a rectangular footing under an inclined load: 12 percent on the unsafe side.
  Its "Vesic" inclination factors are the ones the manual prints for Meyerhof, it takes one unit weight where the
  manual takes two, and it treats the water table differently.
- **No outside engine.** Module `buildings_ground` writes the manual's formulae out as cited code (Equation 4-1,
  Tables 4-1 to 4-6, Equations 1-4, 1-6, 1-7): Terzaghi, Meyerhof, Hansen, Vesic.
- **Proved on the manual itself:** its six worked answers (8, 5.25, 4.69, 5.86, 2.54, 2.94 ksf) within 0.6 percent and
  63 printed intermediate numbers within 1.6 percent (declared tolerances 1 and 2 percent: the manual carries two or
  three figures through each step); its factor table, 312 cells, agrees in all but one (Hansen N-gamma at 48 degrees,
  printed 368.88, formula 368.67). Example c reuses example b's failure depth (5.2 ft at 26 degrees; Equation 1-4 gives
  4.80); kept and said. Nothing is answered while a proof fails.
- **Served:** analyses `bld-ground-proofs` and `bld-ground-bearing-capacity`, solutions `bld-ground-run-proofs` and
  `bld-ground-run-bearing-capacity`. Called live in a scratch boot: example b in metric gives 251.9, 224.3, 280.5 kPa.
- **What it is not:** an ultimate capacity only. No factor of safety (Table 1-2 not read), no settlement (EM
  1110-1-1904, not held), no frost depth, no layered soil. A missing soil value is asked for, never assumed; cases the
  manual leaves open are refused by name; parts no worked example exercises are listed as unproved in the answer.
- **No soil of any site is held.** A verdict on any OSE building needs a soil report or stated design values.

Next for the ground: Table 1-2 (factors of safety) and Table 4-8 (presumptive values) from the same manual; settlement
needs EM 1110-1-1904; the water table against a foundation (MODFLOW 6 / FloPy) is still open.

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

## 4c. Engines (Dustin, 2026-12-18)

> "we should also try and see if there are existing open source building architecture and building simulation software
> especially if it uses python, that we can integrate into polari to act as an engine for building architecture
> simulation as well as handling simulation of plausibility of the base structure (due to complications from ground
> water and weather)"

First survey, 2026-12-18. Licences were read from each project's own licence file unless marked. Nothing is installed
or tried yet. The framework already has the seam: `requires.engines` in a manifest, kind `python` (in process) or
`system` / worker image (separate process), resolved by a ladder that ends in a refusal by name.

| job | candidate | Python | licence (as read) | how it would sit |
|---|---|---|---|---|
| building model, exchange | IfcOpenShell (IFC files) | yes, bindings | LGPL-3.0 | python engine |
| building model, drawing | FreeCAD BIM workbench (in FreeCAD since 1.0) | yes | not read; FreeCAD is already a `mechanical` engine | the existing freecad engine |
| structure: frames, beams, P-delta | Pynite | pure Python | MIT | python engine |
| structure: nonlinear, seismic | OpenSees / OpenSeesPy | yes | noncommercial grant only; commercial use needs a licence | **left out** (Dustin 2026-12-18: "leave out openSees") |
| energy, heat, moisture in assemblies | EnergyPlus (+ its Python API) | yes | its own BSD-style text; read in full before use | worker image |
| energy model building | OpenStudio | bindings | BSD-style text; read in full before use | worker image, with EnergyPlus |
| weather files (EPW), sun | Ladybug / Honeybee | pure Python | AGPL-3.0 | separate process only, or not taken |
| sun and PV yield | pvlib | pure Python | BSD-3-Clause | python engine |
| groundwater: water table, flow to a footing drain | MODFLOW 6 + FloPy | FloPy is Python; MODFLOW is a binary | US public domain (USGS), CC0 waiver | worker image + python driver |
| soil: bearing capacity, settlement | geolysis | pure Python | MIT | python engine |
| soil: wider geotechnical formulae | groundhog | pure Python | GPL-3.0 in the repository (an old PyPI page, 0.4.0, says CC BY-NC-SA) | **taken** (Dustin 2026-12-18: "groundhog is gpl3 so it is fine"); separate process, as other copyleft engines; record the licence file of the version installed |
| heat and seepage fields in ground | scikit-fem | pure Python | already a `materials_science` engine | reuse |

Not found in this pass: a maintained open Python engine for frost depth, for wind and snow loads from a code, or for
moisture in walls on its own. Those look like cited formulae and tables of a code, which is D-bld-4's job, with the
engines above doing the field solves.

Rules for taking one: the licence file read in full and recorded; copyleft engines run as a separate process, never
imported into the framework (as CBMC and cppcheck are run); each engine proved on a published worked example before any
result is shown; an engine that is absent is a refusal by name, never a silent fallback.

Proposed order: bld-6 Pynite on a Seed Eco-Home wall and roof member; bld-7 ground (geolysis for bearing, then
MODFLOW 6 / FloPy for the water table against the foundation); bld-8 EnergyPlus for heat loss and weather; IFC in and
out with bld-3. Pages move to bld-9.

## 5. Open questions

- Which third house does "for 3 houses" mean?
- "R1300" for the Maysville house: 1300 of what? No page read says.
- Codes: which ones a Seed Eco-Home is held to. *Seed_Eco-Home_4_Industry_Standards* has not been read.
