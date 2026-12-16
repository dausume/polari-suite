# Open Source Ecology machines and related open designs: licence and capability survey (arc ose)

Date: 2026-12-11. Author: isle-core. Status: survey only. Nothing here is ruled, and nothing was downloaded.
Serves: Dustin's split of 2026-12-11, task B. Bring in OSE machines and designs as rows. Refinement routes
(`MATERIAL_FAMILIES_AND_REFINEMENT_PLAN.md`, mfr-4) and the binderless hot press
(`BINDERLESS_PLANT_COMPOSITES_PLAN.md` §6.4, plant_composites) come first.
Pattern: `CNC_REFERENCE_BUILDS.md` (pointer list plus licence) and the `shopprofiles` seed (ManufacturingCapability +
ManufacturingLimit, each limit cited with the URL and the date read, or uncited as `knob`).

**Licence rule.** The design must allow commercial use AND derivatives (GPL, CC BY, CC BY-SA, CERN-OHL, MIT), or be
covered by an expired patent cited past its full term, or be cited public domain. NC or ND licences are excluded.

**Labels.**
- **[M] measured:** a test result the source reports as measured.
- **[V] vendor:** a project's own claim, from its wiki, product page or talk page. Almost everything here is [V].
  Talk-page figures are marked [V-talk]: they are development notes, not specs.
- **[I] inferred:** our reasoning or arithmetic. Verify before use.

**Retrieval limits.** Pages were read on 2026-12-11 through a fetcher, as text. Last-edited dates are the wiki's own.
Most OSE machine pages were last edited between 2017 and 2021, so their status may be stale. Linked subpages (BOMs,
versioned build pages) were mostly **not** read; each table says which.

---

## 0. Summary

1. **OSE licensing passes the rule.**
   - Every page footer reads "Content is available under CreativeCommons by-sa4.0 unless otherwise noted."
   - The licence page names CC BY-SA 4.0 for wiki content and design files, CERN-OHL-S-2.0 for hardware files, and AGPL for software.
   - The Copyright page says CC BY-SA 4.0 dual-licensed with GFDL, and GPLv3 for software.
   - The two pages disagree on details. Every option they name is a copyleft licence that allows commercial use and derivatives.
   - No NC, ND or all-rights-reserved notice was found. The licence page explicitly rejects CC BY-NC as "not open source". (§1)
2. **Most GVCS machines are research stage or have little documentation.**
   - Built repeatedly with numbers on the page: CEB Press (product release), Power Cube, LifeTrac, the D3D printers.
   - The refinement chain (Induction Furnace → Press Forge, Rod and Wire Mill) is all **research phase**. The page gives no numbers beyond "modular in power units of 5 or 10 kW". (§2)
3. **Hot press: no open hot press reaches 5 MPa on a panel.**
   - The Precious Plastic Sheetpress (CC BY-SA 4.0) is the only open heated press found, and it is built for plastic sheet at low pressure.
   - The nearest open match to the **20–50 t coupon press** is an unheated hydraulic press. Farm Hack's BioBeast briquetter (CC BY 4.0) has a 5 in bore at 3000 psi, which gives ≈ 26.7 tf [I]. That is enough for a ≈ 229 mm square coupon at 5 MPa [I]. (§3)
   - Our hot press is therefore best built as an OSE-style hydraulic frame: Power Cube plus a CEB-class cylinder, with heated platens taken from the Sheetpress.
4. **Gaps:**
   - no open induction furnace design with numbers;
   - no open steam-explosion rig;
   - the CINVA-Ram patent status is not found;
   - 21 of 31 OSE GitHub repos were not read;
   - the LifeTrac and CEB-Press repos show no licence field; they are CC BY-SA under D-ose-1. (§5)

---

## 1. Licence findings (read 2026-12-11)

| Source | What it says | URL |
|---|---|---|
| OSE License for Distributive Economics (edited 2026-07-08) | "CC-BY-SA-4.0 is what we put all of our content under on the wiki, same for our design files." · "For actual hardware files, we use CERN OHL-S-2.0" · "Software should be AGPL." · "must be OSHWA compliant" · "CC-BY-NC is not open source" | https://wiki.opensourceecology.org/wiki/OSE_License_for_Distributive_Economics |
| Copyright page (edited 2025-04-15) | "All OSE content is Dual Licensed": CC BY-SA 4.0 and GNU FDL · "Any Software that OSE develops is licensed under the GPL, preferably GPLv3." | https://wiki.opensourceecology.org/wiki/Copyright |
| Footer, every wiki page | "Content is available under CreativeCommons by-sa4.0 unless otherwise noted." | (all pages read) |
| CEB Press page | "Open source hardware, controller, and software (CC-BY-SA 4.0, GPLv3)" | https://wiki.opensourceecology.org/wiki/CEB_Press |
| Universal Rotor page, Talk:Induction_Furnace | "OSHWA and OSI compliant. CC-BY-SA-4.0 International, GPLv3, DIN SPEC 3105." | https://wiki.opensourceecology.org/wiki/Universal_Rotor |
| GitHub org OpenSourceEcology (10 of 31 repos read, licence label from the org listing) | iconic-cad, iconic-tutor: AGPL-3.0 · circular_knitic(+pick-a-needle): MIT (fork of var-mar) · ansible: GPL-3.0 · LifeTrac, CEB-Press, ose-library-workbench, ose-library-site, vcs-library: no licence label shown, so they are **CC BY-SA 4.0 under D-ose-1** | https://github.com/OpenSourceEcology |
| Precious Plastic | "Creative Commons Attribution-Sharealike 4.0". The footer says only "Creative Commons Attribution"; the SA wording is taken as controlling | https://preciousplastic.com/about/open-source |
| Farm Hack | Licence set per tool. The tools read are CC BY 4.0 | https://www.farmhack.org/tool-licenses/creative-commons-attribution-40-international-license |
| Appropedia | Licensing page: content defaults to CC BY-SA 4.0, hardware to CERN-OHL-S. The page-data table says CC BY-SA 3.0 (conflict) | https://www.appropedia.org/Appropedia:Licensing |

**Verdicts.**
- OSE wiki content and design files: **pass**. Record CC BY-SA 4.0 and keep attribution plus share-alike on anything derived.
- OSE repo files with no licence label: **pass**, CC BY-SA 4.0 (D-ose-1, ruled 2026-12-11: OSE's nonprofit mission statement covers all its projects). Using their files as geometry is still D-ose-2.
- Precious Plastic: **pass** (CC BY-SA 4.0).
- Farm Hack tools read: **pass** (CC BY 4.0).
- Excluded or unclear:
  - the OSE Steam Engine's "Mounster" design (the page says its IP is "unclear");
  - the external 3D-printed CNC knee mill linked from the OSE CNC Machine page ("unclear on liscencing");
  - the Lasersaur laser cutter (licence not checked).

## 2. OSE machines by priority

Status as stated on each page [V]. "No numbers" means the page gives none.

### 2.1 Refinement routes (link to mfr-4 RefinementImplementation when it lands)

| Machine | Page (last edited) | Status | Stated figures | Docs | Row plan |
|---|---|---|---|---|---|
| Induction Furnace | wiki/Induction_Furnace (2025-11-12) | "currently in the research phase" | "Modular in power units of 5 or 10 kW" [V]. [V-talk]: crucible 300 mm Ø × 400 mm, coil radius 170 mm from 16 mm tube, 20 × 100 mm Cu bus bars, part-price estimates; development template 0 % on all 22 items | FreeCAD `InductionFurnaceCore.fcstd` linked from the talk page (not fetched). BOM subpage not read. Build and user manuals are redlinks. Untested Arduino controller sketch | Capability `ose-induction-furnace` (process `induction-melt`, operation `condition-change`), is_prior. Limit: power module 5 / 10 kW cited. Implementation of steel@scrap → steel@ingot when mfr-4 lands (OPEN_ROUTES_LOCALIZABILITY_PLAN) |
| Open Source Electric Arc Furnace | wiki/Open_Source_Electric_Arc_Furnace (2020-04-08) | none stated. "As of 2020 this page is mainly on small welder run style devices" | No numbers. A welder, a carbon rod and 1–2 firebricks [V] | BOM and design sections empty | Capability `ose-welder-arc-furnace`, research, no limits (a named gap) |
| Aluminum Extractor | wiki/Aluminum_Extractor (2021-03-06) | none stated | Aluminium from clay in a closed **hydrofluoric acid** loop; runs only on grid surplus (starts at 50.5 / 60.5 Hz, full power at 51.0 / 61 Hz) [V] | No CAD. BOM lists only cryolite | **Taken in with a warning (D-ose-3, Dustin 2026-12-11).** Fails byproduct closure; see §2.1a |
| Metal Casting | wiki/Metal_Casting (2011-01-23) | stub | two external links | none | Pointer only |
| Press Forge | wiki/Press_Forge (2017-03-09) | "Research Phase"; waits on the Induction Furnace | No numbers. Press, die, feeder, roller and control box; uses a hydraulic motor and the Power Cube | BOM and manuals are redlinks | Capability, research, no limits |
| Rod and Wire Mill | wiki/Rod_and_Wire_Mill (2017-03-09) | "research phases"; waits on the Induction Furnace | No numbers | redlinks | Capability, research, no limits |

### 2.1a Aluminum Extractor: taken in with a warning (D-ose-3)

**Ruling (Dustin 2026-12-11, relayed by econ-core):** "if they have an explicit alumnium extractor that has byproducts
we cannot break down, let's take it for now but flag it with a warning that it is not an ideal solution and comes with
risks".

**Warning carried on every row:** NOT AN IDEAL SOLUTION, AND IT CARRIES RISKS. Its byproducts fail byproduct closure
(D-mfr-9). It does not meet closure. No emission tolerance is set, because closure allows none.

Pages read 2026-12-11:
- [main] Aluminum_Extractor, edited 2021-03-06;
- [R&D] /Research_Development, edited 2018-02-15;
- [BOM] /Bill_of_Materials, edited 2018-02-13;
- [Clays] Aluminum_Extraction_From_Clays, edited 2012-06-29.

The pages contradict each other:
- [main] says HF in a "closed-loop cycle". [R&D] and [Clays] describe HCl leaching.
- Several sections are marked "speculative" by their authors.
- No page states loop recovery rates, what leaves the loop, or any safety precaution.

| Byproduct / stream | Where the page names it | Closure (a): broken down to non-harmful? | Closure (b): fate if it leaks | Verdict |
|---|---|---|---|---|
| Hydrogen fluoride / fluoride (the HF loop) | [main] "closed-loop cycle involving hydroflouric acid" | No breakdown is possible: ATSDR, "Fluorine cannot be destroyed in the environment; it can only change its form." Binding fluoride as a mineral salt (e.g. CaF₂) is a change of form, not a breakdown, and the pages state no such step [I] | ATSDR: HF gas "will be absorbed by rain ... to form hydrofluoric acid, which will fall to the ground". "Fluorides will accumulate in plants and animals ... primarily in the bones". HF is "very irritating to the skin, eyes, and respiratory tract" | **fails** |
| Fluoride bath (cryolite, "little fluoride" in the Hall cell) | [BOM] "Cryolyte for dissolving alumina"; [Clays] Hall process needs "little fluoride to lower melting point" | as above (fluoride) | as above | **fails** |
| Perfluorocarbons CF₄ / C₂F₆ | **Not named on the pages.** Inferred [I]: the [Clays] Hall process uses "some carbon source to smelter electrodes", and carbon-anode fluoride cells emit PFCs during anode effects (textbook, not fetched) | none known | EPA: "Once emitted, PFCs ... persist in the atmosphere for hundreds or thousands of years". "For CF4, with a lifetime of 50,000 years" | **fails** (inferred stream) |
| Chlorine (AlCl₃ electrolysis variant) | [Clays] "no CO2 exhaust but Cl, maybe recycleable to clay extraction" | recycling is "maybe", not shown | not assessed here | not shown, so it cannot qualify |
| HCl leach liquor | [R&D] "leached out with hydrochloric acid"; "70% efficiency" | not stated | not assessed here | not shown |
| CO / CO₂ (carbothermal variant), graphite anode consumption | [R&D] carbon "oxidized to produce carbon mon- and di-oxide"; [Clays] "graphite consumption" | not assessed here (econ's D-mfr-9 assessment) | — | not assessed |

Sources:
- ATSDR ToxFAQs, Fluorides, Hydrogen Fluoride, and Fluorine (last reviewed 2014-05-06):
  https://wwwn.cdc.gov/TSP/ToxFAQs/ToxFAQsDetails.aspx?faqid=211&toxid=38
- EPA, Understanding Global Warming Potentials (updated 2026-12-09):
  https://www.epa.gov/ghgemissions/understanding-global-warming-potentials

Other figures: the Hall route "needs huge amount electricity (15kwh/kg)" [Clays] [V]. The grid-frequency trigger [main]
[V] is described in §2.1.

**Rows:** the capability is seeded with its warning, and its processes are left unqualified. When mfr-4 lands, econ's
process row carries the verdict "fails closure: accepted with warning (Dustin 2026-12-11)".

### 2.2 Presses and hydraulics (hot press, CEB)

| Machine | Page (last edited) | Status | Stated figures | Docs | Row plan |
|---|---|---|---|---|---|
| CEB Press "Liberator" v17.08 | wiki/CEB_Press (2021-04-30; "Last updated Jan 2018") | "at product release status and is being actively manufactured" | 6 bricks/min at 12.5 gpm; 6–10/min by power unit. Brick 4 × 6 × 12 in, height 2–4 in ±1/16 in. **2400 psi** (16.5 MPa) system; valve 10 gpm at 3000 psi. Machine 1700 lb; block about 25 lb. BOM about $5000; sale $10k FOB without power unit (2021). **Cylinder bore and press force not stated** | Taught in FreeCAD. BOM on CEB_Press_v17.08 (not read). GitHub CEB-Press (OpenSCAD, no licence label) | Capability `ose-ceb-press` (process `compress-earth-block`, `shape`). Limits: rate, block size, system pressure, all cited. Force is a named gap until the bore is read from v17.08 |
| Power Cube | wiki/Power_Cube (2021-02-06) | "in development to product release" after many prototypes | No kW, psi or gpm on the main page. Uses an off-the-shelf gasoline engine. 12.5 gpm comes from the CEB page | v15.6 subpage not read | Capability `ose-power-cube` (`procure`-like power source). Flow limit cited from CEB Press. Read v15.6 next |
| Ironworker | wiki/Ironworker (2021-07-08) | built at OSE in 2010 | Shears, punches and notches plate. **Force conflict:** "150 ton" in a blog link and "120 Ton Hole Puncher" in See Also | none on the page | Capability with no force limit until the 120-ton page is read |
| Universal Rotor | wiki/Universal_Rotor (2021-04-05) | "prototyping phase" | 32 and 6 cu in hydraulic motors; "15,000 Inch Pound" wheel motors; radial load "up to 11,000" (unit not stated) | CAD on openpario (external) | Engineered item (component) for the gantry drivetrain proof (arc mgt), not a capability |

### 2.3 CNC and fabrication

| Machine | Page (last edited) | Status | Stated figures | Docs | Row plan |
|---|---|---|---|---|---|
| D3D CNC Circuit Mill | wiki/D3D_CNC_Circuit_Mill (2021-02-09) | built 2018 on the Universal Axis. Published in Inventions (MDPI) | "works to 0.5 mm traces". Design notes: frame 13 in, X 11 in, Y 13 in, Z 8 in | FreeCAD `.fcstd` (assembly, axes, spindle mount), STL, BOM in Google Sheets, `.odg` wiring diagram | Capability `ose-d3d-circuit-mill` (process `pcb-isolation-mill`). Limits: min trace 0.5 mm, travel X/Y/Z cited as design notes |
| D3D 3D printers | wiki/3D_Printer_Genealogy (2023-12-17) | the D3D family is a "low-volume commercial product release" (GVCS_State_of_Completion, 2026) | v20.04 Pro 2: 12 in bed, 1200 W heater · Pro 3: 18 in bed, 1800 W · Mega v23.05: 2 × 2 ft bed · v19.04 eco: 500 W bed. 358-page build guide (v18.10) | FreeCAD part library | Capabilities per version (fdm-print). Bed X/Y cited; Z is a gap |
| CNC Torch Table | wiki/CNC_Torch_Table (2025-05-11) | development "is rebooting" | 2014 goal, not a result: 1 in steel to 1/16 in over 10 in | GitHub OSE/CNC-Torch-Table-OSE (licence not read) | Capability, research. The goal goes in notes, not limits |
| CNC Machine / Multimachine | wiki/CNC_Machine (2025-01-18) | none stated; points to the circuit mill | no numbers | broken file links | Pointer only |
| Laser Cutter | wiki/Laser_Cutter (2017-12-17) | "Development phase by Lasersaur" | no numbers | none | Pointer only. Lasersaur licence to check |

### 2.4 Other GVCS (pointer rows only for now)

- **Sawmill** (2025-11-21): a prototype is under construction. GitHub Veradrix90/Dimensional-Sawmill (licence not read).
- **Bioplastic Extruder** (2017): research. Ram extruder with induction heating; materials "expected" around $5k.
- **Bakery Oven** (2022): research.
- **Steam Engine** (2017): on hold, Mounster IP unclear. **Excluded** until resolved.
- **Remaining GVCS list** (from wiki/Global_Village_Construction_Set, edited 2026-09-04: 51 entries, six groups). Not read individually:
  - Habitat: Cement Mixer, Bulldozer, Backhoe.
  - Agriculture: LifeTrac, Seeder, Hay Rake, Well-Drilling Rig, MicroTrac, Soil Pulverizer, Spader, Hay Cutter, Trencher, Dairy Milker, Microcombine, Baler.
  - Industry: Welder, Plasma Cutter, Metal Roller, 3D Scanner, Industrial Robot, Chipper Hammermill, Drill Press.
  - Energy: Gasifier Burner, Solar Concentrator, Electric Motor Generator, Hydraulic Motor, Heat Exchanger, Wind Turbine, Pelletizer, Universal Power Supply, Nickel-Iron Battery.
  - Transport: Car, Truck.
- **Relevant to plant fibre** and read next:
  - **Chipper Hammermill** (fibre preparation);
  - **Pelletizer**;
  - **Metal Roller** (roller pressing, plan §6.4);
  - **Gasifier Burner** (process heat).

## 3. Related open designs (not OSE)

| Project | What | Stated figures [V] | Licence (source) | Verdict | Use |
|---|---|---|---|---|---|
| Precious Plastic Sheetpress Pro | Heated hydraulic press, 1 × 1 m plastic sheets, about 20 kg each | 15 kW, 400 V / 32 A, 450 kg, 1620 × 1620 × 1780 mm. "Pressure 10kPa" as printed. Platen temperature not stated | CC BY-SA 4.0 (preciousplastic.com/about/open-source; preciousplastic.com/machines/pro) | pass | Heated-platen reference for the hot press. At 10 kPa over 1 m² it gives about 1 tf, 500× below the 5 MPa target [I]. If the figure is right, only its heating design carries over |
| Precious Plastic Extrusion Pro / Basic | Single-screw extruder | Pro: 5 kW, up to 20 kg/h, 110 kg. Basic: 4 kW, 90 kg | CC BY-SA 4.0 | pass | Capability rows (extrude). Relevant to bioplastic |
| Precious Plastic Injection (Basic) | Hand-lever injection | 800 W, 30 kg. Clamp force not stated | CC BY-SA 4.0 | pass | Capability row |
| Farm Hack BioBeast briquetter | Hydraulic briquette press for manure or bedding | 8.5 hp engine; 3000 psi; cylinder 5 in bore × 24 in stroke; 90 lb/h dry; briquette 7 × 9 × 9 in; materials $2,103 | CC BY 4.0 (farmhack.org/tools/livestock-manure-fuel-briquetter-biobeast) | pass | **Coupon-press frame reference.** Force π·2.5²·3000 = 58,900 lbf = 262 kN = 26.7 tf [I]; at 5 MPa that presses a 0.052 m² (≈ 229 mm square) coupon [I]. Unheated |
| Farm Hack modular hop oast / tray drier | PID cabinet drier | 3.5 kW heater; 220 V; 4 × 4 × 8 ft module; 300 lb wet hops from 80 % to 10 % moisture in 8 h | CC BY 4.0 | pass | Fibre-drying step before pressing (plan §7 step 2 moisture) |
| Farm Hack flax and hemp processing | concept only | none | CC BY 4.0 | pass, no design | Pointer |

Not found in this pass: open induction heaters or furnaces with a licence; open steam-explosion or steam-pretreatment
rigs; open lab hot presses on GitHub or Hackaday; CINVA-Ram (the guessed Appropedia URLs returned 404, and no patent
number was found, so expiry is unverified).

## 4. What gets built as rows (first slice, ose-1)

A sample-data module following `shopprofiles`. It owns no classes. It names mech's classes as `pkg.mod:Class` and
seeds:
- **ManufacturingCapability** per machine in §2.1–2.3 and the passing rows of §3. Each has `is_prior` True, provenance
  `ose-1`, and notes giving the licence and the page URL with the date read.
- **ManufacturingLimit**: only figures stated on a page. Basis `cited`, with the source text "URL (read 2026-12-11):
  quote". Derived figures (the BioBeast force) get basis `derived`, with the arithmetic in notes. No limit is
  invented. A machine with no numbers has no limits, so coverage reports it as a gap.
- Machine **EngineeredItem** rows are deferred to slice ose-2, once the archetype for "machine" is settled with econ.
- Furnace and refinement links (RefinementImplementation) wait for econ's mfr-4 classes (slice ose-3).

## 5. Next reads (ose-0b)

1. CEB_Press_v17.08 (BOM, cylinder bore → press force); Power_Cube_v15.6 (hp, psi, gpm); the 120 Ton Hole Puncher.
2. The other 21 OSE GitHub repos (https://github.com/orgs/OpenSourceEcology/repositories?type=all), and the licence
   files of LifeTrac and CEB-Press.
3. Chipper Hammermill, Metal Roller, Pelletizer, Gasifier Burner, Universal Axis.
4. Electric Arc Furnace vs Induction Furnace (edited 2026-01-06); Automated Arc Furnace.
5. Open steam-explosion rigs and lab hot presses: a targeted search, and the CINVA-Ram patent number.

## 6. Open questions for Dustin

- **D-ose-1 (RULED 2026-12-11):** OSE repos with no licence file (LifeTrac, CEB-Press and the rest) are covered by
  CC BY-SA 4.0. Dustin: "OSE explicitly states all of it's projects are covered by CC BY SA in their nonprofit mission
  statement". Rows taken from those repos record CC BY-SA 4.0 and cite this ruling.
- **D-ose-3 (RULED 2026-12-11):** the Aluminum Extractor is taken in with a warning even though it fails byproduct closure (§2.1a).
- **D-ose-2 (RULED 2026-12-11):** OSE's FreeCAD and CAD files are used **directly as reference geometry, with the
  source recorded**. Dustin: "use their freecad and cad files directly as reference geometry with source recorded, we
  are eventually going to want to directly similate them and create assembly and material and capabiliity profiles
  for them all". This is an explicit exception to "no pulled design files" for OSE, like the Diffraction Limited
  exception in CNC_REFERENCE_BUILDS §5. Files are fetched into a local store, outside any repo, with a PROVENANCE.json
  (repo or URL, commit or wiki revision, licence, date fetched). The end goal: simulate each machine, and build an
  assembly, material and capability profile for every OSE machine.

## 7. Reference geometry store (D-ose-2), fetched 2026-12-11

Local copy on isle-core: `~/mech-app/incoming/ose/repos/<repo>/`. These are shallow clones, 1.1 GB, kept outside any
repo of ours; LFS was not smudged, and none was needed. `~/mech-app/incoming/ose/PROVENANCE.json` records, per repo,
the commit, commit date, licence basis, file counts and CAD inventory.

| Repo | CAD in it | Licence basis |
|---|---|---|
| CEB-Press | 134 scad, 519 stl, 19 dxf, 53 svg (parametric OpenSCAD) | D-ose-1 |
| CEB-Press-Nik (horizontal), CEB-Press-Belize | 1 fcstd each | D-ose-1 |
| LifeTrac | 63 scad, 19 dxf | D-ose-1 |
| microtrac (fork of tensortoast/microtrac) | 28 fcstd | GPL-3.0 file |
| 3D-Printer-Part-Library | 23 fcstd, 4 stl | D-ose-1 |
| D3D_v19.04 | 7 fcstd, 2 stl | D-ose-1 |
| D3D-Universal-Mill, Extruder, Planetary-Geardown, RAMPS_1.4 | 1 fcstd each | D-ose-1 |
| vcs-library (Village Construction Set part library) | 9 fcstd | LICENSE.md: CC BY-SA 4.0 ("follows the OSE License") |
| OpenSCAD | 6 scad | D-ose-1 |
| circular_knitic (fork, var-mar), circular_knitic_pick-a-needle | 117 scad, 54 stl, 14 dxf, 4 skp | MIT files |
| CNC-Torch-Table | no CAD (docs) | LICENSE.md: CC-BY-SA |
| OSE-CEB-Press-17.08 (fork of Witz0), OSE_CEB_Press_v19.01 | controller code, no CAD | D-ose-1 |

Not fetched, and why: Recyclebot-v5 (an outside lab's project, licence not checked); software, firmware and docs repos
(Deepnest, ansible, iconic-*, ose-library-*, Marlin, the templates).

**Wiki-hosted CAD is NOT fetched yet.** Examples: InductionFurnaceCore.fcstd, the D3D circuit mill assembly, and the
D3D part library. The wiki's MediaWiki API answered HTTP 403 to an automated listing request, so nothing was retried
around it. That needs Dustin: ask OSE for a bulk export or permission, or fetch the files by hand.

### 7.1 Map and first assessment (2026-12-11)

Details are in the store: `README.md`, `MAP.json` and `FREECAD_ASSESS.json`, beside PROVENANCE.json.

- **1,029 CAD files:** 73 FCStd, 319 SCAD, 579 STL, 52 DXF, 4 SKP. Every FCStd is FreeCAD 0.16–0.18.
- **All 73 open in FreeCAD 1.1.4** [M].
  - 34 have objects that fail recompute (old sketches and topological naming).
  - 10 shapes are invalid.
  - 8 files have no top-level solid.
- **No file assigns a material** [M]. Material profiles come from our rows.
- **Best starting points:**
  - CEB Press Belize (409 solids with OSE part numbers, for the BOM / assembly profile);
  - CEB-Press OpenSCAD (parametric);
  - MicroTrac (28 FCStd);
  - the vcs-library copies of wiki models (power cube, CEB drawer guide).
- **Storage:** long-term storage is pol-core's 2 TB asset HDD (Dustin 2026-12-11), handed over once mapping and
  assessing are finished.

### 7.2 Wiki-hosted CAD (crawled 2026-12-11; supersedes the "not fetched" note in §7)

- **How it was fetched.** The wiki's API refused automation (403), but plain file downloads work. Dustin downloaded
  one file by phone, and isle-core repeated it with a plain request.
- **What the crawl fetched:** machine pages and their subpages, 3 s apart, with no API calls. 142 files, 270 MB:
  84 FCStd, 30 SKP, 13 STL, 7 DXF, 5 .blend, 2 STEP, plus InductionFurnaceCore.fcstd. Each file's page, URL, sha1 and
  linking pages are in the store's `wiki/PROVENANCE.json`.
- **FreeCAD 1.1.4** [M]:
  - All 85 open.
  - 36 have recompute errors, 3 shapes are invalid, and 13 have no top-level solid.
  - **InductionFurnaceCore** opens clean: 35 solids, 1110 × 478 × 750 mm, with melt chamber, crucible and pivots,
    induction coil, and a cooling loop (radiator, fan, tank, pump, hoses). It is the first geometry for the ose-3
    furnace.
  - **CEBPress.FCStd** has 532 solids. Also found: the CNC Torch Table v19.10 (44 files), MicroTrac v17.10 (21),
    LifeTrac 6 modules (17), CNC Circuit Mill (15), Gasifier 3D CAD (4).

## 8. Every OSE project as rows (ose-4, 2026-12-15)

Dustin (2026-12-15): aggregate as many of OSE's existing projects as possible. The axial-flux motor is already in
(econ, arc axf, motors `axf-v1909-*`), so it is not repeated here.

- **Pages read.** 384 wiki pages were saved as text on isle-core: the 50 GVCS machines, their genealogy, version,
  BOM, R&D and spec pages, and the part libraries. They were fetched one at a time, 3 s apart, without api.php.
  The MediaWiki revision ids and redirects are recorded (`~/mech-app/incoming/ose/wiki/pages/INDEX.json`).
  65 titles redirect. For example, Soil_Pulverizer goes to the Rototiller article and Multimachine to a general
  CNC Machine article, so those two have no machine of their own.
- **Framework module `openmachines` (branch isle/ose-aggregate).** It gets its first classes:
  - **OpenDesignProject:** 145 rows. These are the 50 GVCS machines with the chart's category and colour-key stage
    (30 Planning, 3 Design, 16 Prototype, 1 Almost done: the CEB Press), plus 51 versions, 5 modules, 25 part
    libraries, 4 buildings and 1 program.
  - **OpenDesignSpec:** 759 figures, each with its page, the date read and the exact quote. Units are kept as
    printed, and "$60k" stays 60 kUSD.
  - **OpenDesignFile:** 1,046 pointers into the reference store: origin, sha1, FreeCAD 1.1.4 measurements.
- **How the facts were checked.** Subagents extracted the facts, then a build tool checked them:
  - Every quote must be an exact substring of the saved page text.
  - Every number must be printed in its quote.
  - A curation list drops supplier quotes, commercial benchmarks and general chemistry.
  - 34 figures were dropped in all. Some figures were extracted after a conversion; those are dropped unless the
    printed form ("k") can be restored.
- **Capabilities.** ose-1's capabilities now name their project row (`tool_ref`). ose-4 adds 19 capabilities, and
  10 limits taken only from achieved or designed capability figures, never targets. Planning-stage machines get no
  capability: they have nothing built to describe.
- **Conflicts the pages contain** are kept as notes, never resolved by us:
  - CEB system pressure: 2200 / 2300 / 2400 psi.
  - CEB minimum flow: 6 / 12.5 / 14 gpm.
  - CEB press force: 43,000 lb vs 45,080 lbf.
  - Power Cube flow: 15.2 / 14.4 / 14.33 GPM.
  - D3D v20.04.27 bed heater: 1200 W vs 1800 W.
  - Bulldozer push: 24,000 vs 20,000 lb.
- **Still open:**
  - ose-2: EngineeredItem rows. Proposed: an `at-open-machine` archetype rooted on OpenDesignProject, to settle with
    econ.
  - ose-3: the refinement links. Econ has already linked the three ose-1 capabilities in
    materialsScience/refinement_processes_seed: the extractor (with the D-ose-3 warning), the induction furnace and
    the arc furnace. Their names are unchanged here, and selftest_refinement_processes passes 26/26 with ose-4.
    Candidates still to link: the gasifier burner and the biodigester (both have no capability on purpose, see the
    project notes) and the Pelletizer / Chipper Hammermill as feedstock preparation.
  - Wiki pages not yet read: individual logs, and the Automated Arc Furnace page, which came back empty.

## 9. ose-2 items, wave 3, OSE software (2026-12-16)

Dustin: "finish the remaining work, stop bothering to wait on their answer". Framework dev-holiday is at d77069cd
(ose-2) and 9eac07c7 (wave 3).

- **ose-2:** `openmachines_items.py` seeds rows of engineered_items' classes by name, and only when that module is on:
  - 3 facet templates: at-open-machine, at-open-building and at-open-module;
  - 11 link rules.
  - eit-build-items makes 132 items (machines; versions as children of their family; modules; buildings). Their
    facets are the project, stated specs, CAD files, part libraries, modules, capability and limits, and econ's
    RefinementImplementation through the capability. Required leaves that nothing fills read `missing`: 101 files and
    34 specs.
  - It needed a one-line fix in engineered_items `item_view`: a `qualified` ref now keeps a name that contains ':'.
    Voron refs are unchanged, and eit's selftest passes 33/33.
- **ose-3:** done by econ for the extractor, the induction furnace and the arc furnace. These now show on the items.
  The gasifier and biodigester would need fuel-gas processes in materials science; none exist, so nothing was
  invented.
- **Wave 3:**
  - 28 more pages read. There are 161 projects and 835 specs, plus three OSE software repositories with their own
    licences: Iconic CAD and Iconic Tutor (AGPL-3.0) and the Library Workbench.
  - An off-chart capability now needs a figure of a built or designed machine. Goals alone (fermentor,
    fluidized-bed reactor, injection molder) give none.
  - The pages that were rejected, and why, are listed in the module README ("Wave 3").
- **Still open:** archiving the store to pol-core (deferred by Dustin). The store does not yet hold the three new
  software repos; they are pointers only.

## 10. Wave 4: every machine on the wiki (2026-12-16)

Dustin: "do not disregard machines not in the original catalogue ... make sure you pull every machine". Framework
dev-holiday is at 65356761; rf-node is at 45a440f.

- **Crawl:** the wiki's machine categories were followed to a fixed point. 1934 pages had not been read before.
  Each was triaged as machine, version, module, outside machine, process or topic, with a gas flag.
- **Extraction:** 542 pages were read whole. That covers every machine call, plus borderline topic pages that turned
  out to be machines (450 kW Induction Furnace, Automated Arc Furnace, Open Source Lathe Prototype I, ...).
- **Result:** 565 projects (440 OSE, 125 outside) and 1525 cited specs, and 536 ose-2 items. 24 new ose-4
  capabilities; the sawmill, filament maker and drill press capabilities move to their documented versions.
- **Gas:** 80 projects are marked "Gas handling: relevant", and 66 gas process pages were found. Both are listed in
  GAS_HANDLING_PLAN §4.2.
- **Kept out, with the reason written down:**
  - Corrections to the extractors' output are in ose-tools `wave4_fix.py` on isle-core: an outside EDM's speed, a
    vendor's generator figures, a general gas-turbine range, contributor estimates (now goals), and Ironworker
    figures placed back on the family.
  - Numbers stated only in words were dropped by the quote check.
- **Still open:**
  - The process pages are references, not rows; they wait on the gas slices (D-gas-1).
  - Most new projects have no CAD files yet: 448 items show `missing` reference files.
