# Open laser cutters / engravers by source type, and what each source can process

Survey, 2026-12-10. Extends `CNC_REFERENCE_BUILDS.md` §9 (Lasersaur, Fabulaser Mini, OLSK Small/Large, Buildlog 2.x); those
five machines are **not repeated** here except where something new was found. It feeds `PLYWOOD_PLANT_FEEDSTOCKS_PLAN.md` §7
(standard sheet sizes and cut depth by source). Nothing was downloaded. Neither of those two files was edited.

**Evidence labels used throughout**
- **[D] demonstrated**: a measured result in a paper or institutional study, or a fact read directly from a repo file.
- **[V] vendor claim**: a manufacturer's own test or marketing figure. Best-case conditions; treat as an upper bound.
- **[A] anecdotal**: a forum post or hobby wiki.
- **[I] inferred**: my reasoning from physics or from the other sources. Not measured.

**Licence rule** (memory `source-licence-rule`): only licences that allow commercial use and derivatives. **OK** = MIT, BSD,
Apache, GPL/LGPL/AGPL, CC0, CC BY, CC BY-SA, CERN-OHL (v1.2, -S/-W/-P). **FLAG** = NC/ND, missing, or conflicting.
GitHub's licence field often says `NOASSERTION` when a repo holds several licence files; in those cases the files themselves were read.

"LED lasers" (Dustin's term) are read as **laser diodes**. LEDs are incoherent and cannot be focused to cutting intensity [I].

---

## 0. New findings about the §9 machines

| machine | new finding | source |
|---|---|---|
| Fabulaser Mini V3 | The README lists the safety and service kit: air-assist compressor, exhaust radial fan, indoor air filter, water chiller, and an interlocked aluminium-plate housing. It states the 40 W CO2 "is able to cut 8mm acrylic" [V, author]. Repo holds `LICENSE_CERN_OHL_W_V2.txt` + `LICENSE_CC_BY_SA_4.0.txt`. Door interlock is not named in the README. | local clone `~/mech-app/incoming/laser/fab-machines-Fabulaser-Mini/Fabulaser-Mini/README.md` |
| Lasersaur | The wiring drawing in the docs names **DOOR 1 / DOOR 2 sensors** and an **air-assist** output. Exhaust and chiller pages moved to the wiki (`github.com/nortd/lasersaur/wiki/exhaust`, `/chiller`), not read. | local clone `.../nortd-lasersaur/lasersaur/docs/` |
| OLSK Large Laser V3 | The README also lists **CC BY-SA 4.0** (besides CERN-OHL-W-2.0). It is fully enclosed and takes RF CO2 60 W, RF CO2 40 W or a **40 W diode** on a magnetic kinematic tool changer. Whether "40 W" for the diode is optical or electrical is not stated. The "LicenseRef-Magenta" item is still unread. | `github.com/Open-Lab-Starter-Kit/OLSK-Large-Laser` README, read 2026-12-10 |

---

## 1. Machines by source type

Specs are the authors' own [V-author] unless marked. "Last push" is the GitHub `pushed_at` date read 2026-12-10.

### 1.1 CO2 (10.6 µm, glass DC tube or RF)

| machine | repo / URL | licence | bed | power | controller / firmware | CAD | maturity | safety features |
|---|---|---|---|---|---|---|---|---|
| **LaserDuo** (Daniele Ingrassia, Fab Lab Kamp-Lintfort) | github.com/fab-machines/LaserDuo | **OK**: `LICENSE_CERN_OHL_W_V2.txt` in repo (GitHub shows NOASSERTION) | **1500 × 1000 mm**, Z 500 mm | **130 W CO2 + 75 W YAG (1064 nm)** dual source | satshakit-grbl (ATmega328, **GRBL 1.1** laser mode) + satshakit-mega for dual-laser logic + satstep6600 (TB6600HG) drivers on NEMA 24; integrated tablet | `LaserDuo v1.step.zip` + Fusion `.f3d`; BOM PDF | built and used ">1 year" per author; last push 2022-01; 114 stars | fully enclosed aluminium housing, **window interlock**, emergency switch, certified laser protective window, **sealed exhaust chamber** (3 exhaust tubes), air assist |
| **Laser_MK1** (nemgrea) | github.com/nemgrea/Laser_MK1 | **OK**: GPL-3.0 | **820 × 550 mm**, full-width Y pass-through slot; Z ~100 mm hand wheel | tube 40–100 W (frame extension for longer tubes) | not stated | full-assembly `.stp` in `Laser_Mk1.zip`, printed parts | **incomplete**: README says BOM and some bought parts are missing; est. US$1–1.5k; last push 2019-08 | not stated |
| OpenBuilds FreeBURN-1 (V-slot, 60–100 W) | builds.openbuilds.com/builds/openbuilds-freeburn-1-v-slot-co2-laser-60-100w.1001/ | CC BY-SA per a search-result snippet; **not verified** (openbuilds.com did not resolve from this box) | not read | 60–100 W | not read | not read | old build log | not read |
| Buildlog.net 2.x (update to §9) | buildlog.net/blog/2011/02/buildlog-net-2-x-laser/ ; LinuxCNC configs e.g. github.com/jv4779/2x_laser (no licence) | Make (2011) says "Creative Commons", variant not stated; **FLAG** until read | — | 40 W class | LinuxCNC / EMC2 (third-party configs) | drawings, 3D models, Gerbers stated by author | 2011, dormant | — |
| Risha Laser | github.com/RishaLaser/RishaDesign | CC0 | — | — | — | **repo is empty** (LICENSE + README only) | dead, 2014 | — |
| K40 upgrades (software only) | meerk40t (MIT), K40 Whisperer (GPL-3) | OK (software) | the K40 box itself is closed, ~300 × 200 mm | ~40 W nominal | stock Lihuiyu M2 Nano | — | — | not a design to build |

Takeaway: **LaserDuo** is new and important. It is the only open design found with a **bed large enough for a full 1220 × 610 mm
quarter sheet with margin**, a real enclosure and interlocks, and a **1064 nm source on the same gantry** (wood + metal). Its
cost and build effort are high: it needs a 2.5 × 1.25 m CNC router to make the POM and aluminium parts, and a membrane press.
**Laser_MK1** is the closest match to our extrusion + slot-nut + printed-part style (2020/2040 + MGN12), but it is unfinished.

### 1.2 Diode (blue ~445–455 nm laser diodes, incl. fibre-coupled modules)

| machine | repo / URL | licence | bed | power | controller / firmware | CAD | maturity | safety features |
|---|---|---|---|---|---|---|---|---|
| **Engravinator Mk1** (Maniacal Labs, Adam Haile) | github.com/ManiacalLabs/Engravinator ; OSHWA cert **US000199** | **OK**: CERN-OHL **v1.2** (LICENSE file read) | **130 × 130 mm** | any PWM diode module with a 16 × 40 mm M3 pattern | GRBL-class (not read in detail) | Fusion `.f3z` with full history + **STEP for every printed part** + STL | kit sold on Tindie; last push 2021-12 | optional "recommended" **full enclosure** for eye safety |
| **MokeyLaser V1** | github.com/mokeylaser/MokeyLaserV1 | **OK**: GPL-3.0 | not stated in README or Hackaday writeup | SainSmart FL55, **455 nm, 5.5 W** | Arduino Uno + CNC Shield V3 (A4988), **GRBL** | per-part **STEP + .f3d**; STL; priced BOM (~US$400) | single author; last push 2023-01 | none (open frame) |
| OLSK Large Laser V3, diode head | see §0 | OK (§9) | 1000 × 700 mm | 40 W diode | grblHAL Teensy 4, OLOS | STEP + Fusion | 2025-05 | enclosed |
| Vox Laser Cutter | github.com/RyLeeHarrison/Vox-Laser-Cutter | OK: MIT | not stated | not stated | not stated | only an Autodesk 360 viewer link; no files | stub, 2019 | — |
| OpenBuilds ACRO | openbuilds.com/builds/openbuilds-acro-system.5416 | **FLAG: conflicting**. The build page lists CC BY-NC-SA; the OpenBuilds part-store page says CC BY-SA 4.0 (search snippets; page unreachable from here) | several sizes (e.g. 510 × 510) | 2–7 W class modules historically | BlackBox GRBL | OpenBuilds parts | mature commercial kit | open frame |
| Plasma-v (V-slot plasma/laser) | github.com/kpatel122/Plasma-v | **FLAG: conflicting**. LICENSE file GPL-3.0, README says CC BY-NC-SA 4.0 | — | — | — | — | — | — |
| "mini laser printer" ($64, Tom's Hardware 2026) | github.com/Elias55745/mini-laser-printer | **FLAG: no licence** | small | low | Arduino Nano GRBL + LaserGRBL | STL | 2026-04 | — |

No open diode design was found at the ~400 × 400 mm bed that `PLYWOOD_PLANT_FEEDSTOCKS_PLAN.md` §7 assumes for PLY-S. That
size is typical of **closed** commercial diode frames (Ortur, Atomstack, xTool D1). Open frames are either small
(Engravinator 130 × 130 mm) or the OLSK Large. The real open route to a cheap diode cutter at PLY-S or PLY-M size is **[I]**
to mount a diode module on an open CO2-class gantry (Fabulaser Mini / OLSK Small 600 × 400, Laser_MK1 820 × 550) or on our own
extrusion gantry. Diode modules are self-contained (no mirrors, no tube, no chiller), so this is mechanically easy.

### 1.3 Fibre / 1064 nm (MOPA or Q-switched; galvo markers and gantry cutters)

**No open-source fibre laser machine frame (galvo or gantry) was found.** The only open 1064 nm machine is LaserDuo's 75 W **YAG**
on a gantry (§1.1), a lamp/DPSS Nd:YAG and not a fibre source. The open work for this source type is **controllers and software**
that replace EzCad2 on the Chinese BJJCZ (JCZ "LMC") boards found in almost every cheap fibre galvo marker, plus XY2-100 galvo
drivers for building one's own head.

| project | URL | licence | what it does | maturity |
|---|---|---|---|---|
| **MeerK40t** | github.com/meerk40t/meerk40t | OK: MIT | full laser software; drivers for Lihuiyu (K40), **GRBL**, **EzCad2-compatible JCZ galvo**, Moshiboard, NewlyDraw, **Ruida**; Ruida emulation | active (push 2026-09), 462 stars |
| **galvoplotter** | github.com/meerk40t/galvoplotter | OK: MIT | low-level command system for EzCad2 LMC-controller galvo lasers | 2023-10 |
| **balor** (Bryce Schroeder) | gitlab.com/bryce15/balor | OK: **GPL-3.0**. The LICENSE file is GPL-3 text; GitLab's auto-detection says "SSPL-1.0", which is wrong | Python CLI for BJJCZ boards: svg, raster, text, aligner, fiducials | last activity 2022-11; reported in Hackaday 2022-01 |
| balor-meerk40t | github.com/tatarize/balor-meerk40t | OK: GPL-3.0 | MeerK40t plugin for balor (later merged into MeerK40t) | 2022-03 |
| usblm-v1-meerk40t | github.com/Meliadolin/usblm-v1-meerk40t | OK: MIT | open replacement for the BJJCZ USBLM-V1 stack | 2026-09, 3 stars, young |
| **OPAL / OpenGalvo** | github.com/opengalvo/OPAL ; r/OpenGalvo | OK: GPL-2.0 | Teensy 4.0 firmware: **G-code → XY2-100** digital galvo (SN75174N line driver); tested on SinoGalvo SG7110 | **"PRE ALPHA"** per README; 2024-11; 115 stars |
| galvo-controller, xy2-100 | github.com/georgemihaila/galvo-controller, /xy2-100 | OK: GPL-3.0 | G-code parsing → XY2-100 on Arduino/ESP | 2024–2025 |
| XY2_100 (Teensy 3.2/LC) | github.com/Tuet/XY2_100 | OK: MIT | XY2-100 library | 2019 |
| XY2Galvo | github.com/earlynerd/XY2Galvo | OK: BSD-3-Clause | Arduino XY2-100 library | 2025-11 |
| GalvOS | github.com/Andre1Becker/GalvOS | OK: GPL-3.0 | ESP32-S3 laser **show** controller (not machining) | 2026-09 |
| OpenMopa | github.com/luizbueno3d/OpenMopa | OK: MIT | stated aim: open MOPA/galvo controller | 2026-07, 0 stars, unproven |

Host/G-code software usable across sources (all OK): LaserGRBL (GPL-3), LaserWeb4 (AGPL-3.0), rayforge (MIT),
openlaser.app (MIT). Firmware: GRBL (GPL-3), grblHAL (GPL-3), FluidNC (GPL-3).

**[I] Implication:** a "buildable open fibre marker" today = a bought fibre source (Raycus/JPT/MAX, 20–100 W, closed) + bought
galvo head + F-theta lens + either the stock BJJCZ board driven by MeerK40t/balor, or a Teensy + OPAL on XY2-100. The frame is
trivial (column + Z). A fibre **gantry** cutter for sheet metal needs ≥ ~1 kW (see §2.3) and has no open design.

---

## 2. Material capability per source type

### 2.1 Plywood and wood (cut depth, kerf, char, glue)

**CO2 cut depth vs power**

| CO2 power | wood/plastic cut depth | label / source |
|---|---|---|
| 30 W | 3–4 mm (1/8") | [V] Epilog, "How do I choose my laser system's wattage?" (minimum recommended power), support.epiloglaser.com/?p=17781 |
| 40 W | 5–6 mm (1/4") | [V] Epilog, same page |
| 40 W | 6 mm birch ply in one pass; 8–15 mm basswood ply | [V/secondary] CNCSourced guide, cncsourced.com/guides/laser-cutting-plywood/ |
| 50–60 W | 10 mm (3/8") | [V] Epilog |
| 75–120 W | 13 mm (1/2") | [V] Epilog |
| ≥ 100 W | ~18 mm plywood | [secondary blog] scienceinsights.org; not trusted |
| 1.5 kW CW (Rofin) | 3, 6, 9 mm plywood studied with DOE over power, speed, air pressure and focal position; kerf and edge quality "influenced greatly" by these | [D] Eltawahni, Rossini, Olabi, Benyounis, *Optics and Lasers in Engineering* 51(9) 1029–1043, **2013**, doi:10.1016/j.optlaseng.2013.02.019 (full text 403 from here; numbers not read) |

The Epilog figures are a fair planning base: 40 W → 6 mm, 60 W → 10 mm, 100–120 W → 13 mm in one pass. A 40 W open machine
(Fabulaser Mini) matches the **3 / 4 / 6 mm** thickness set in plan §7.2 **[I]**.

**Diode cut depth vs optical power** (no peer-reviewed plywood data found; vendor + review)

| diode (optical) | result | label / source |
|---|---|---|
| 5 W | 2–3 mm basswood, 1 pass | [secondary review] CNCSourced |
| 5.5 W 450 nm | ~3.5 mm plywood, parameter study (Latvian) | [D, results not read] journals.rta.lv HET article 3628 |
| 10 W | no figure found | gap |
| 20 W | ~10 mm basswood, 1 pass | [secondary review] CNCSourced |
| 20 W (xTool D1 Pro) | 10 mm acrylic in 14 passes; **18 mm poplar ply: could not cut**, even with air assist | [V] xTool support article 776 |
| 40 W (xTool) | poplar ply 10 mm at 600 mm/min; **18 mm poplar ply in 6 passes at 300 mm/min**; pine 10 mm 4 passes at 700 mm/min; spruce 36 mm in 7 passes | [V] xTool support article 776, support.xtool.com/article/776 |
| 40 W (Snapmaker Ray) | "15 mm basswood ply, one pass, 3 mm/s" | [V] snapmaker.com Ray product page |
| 40 W (Bambu H2C) | 3 mm ply did **not** cut through in one pass for one user | [A] forum.bambulab.com/t/.../258452 |

Rule of thumb **[I]**: diode 5 W ≈ 3 mm in several passes; 10–20 W ≈ 3–6 mm; 40 W ≈ 6–10 mm in a few passes. Low-density
basswood and poplar cut far deeper than birch, and multiple passes increase charring (xTool says the same [V]). Standardise
the **3 mm** grade for diodes, as plan §7.2 already proposes.

**Fibre (1064 nm) on wood**: no data found. It marks and engraves wood surfaces; cutting needs many passes [I]. Use it for
metal layers only, as plan §7.1 says.

**Kerf width and heat-affected zone (char)**
- **CO2, 135 W machine, 5 mm solid wood:** mean top kerf **0.42 mm beech, 0.46 mm oak, 0.50 mm spruce** (± 0.10–0.15 mm) [D]
  Štefančin et al., *BioResources* 21(3) 6463–6481, **2026**, bioresources.cnr.ncsu.edu/resources/effects-of-co2-laser-cutting-parameters-on-kerf-width-in-native-wood-species/.
  The units are given as both µm and mm in different places; µm is the consistent reading.
- **Diode, 445 nm, 2.5 mm oak/walnut veneer:** kerf up to **0.226 mm**; HAZ up to **0.104 mm** at high power and low feed [D]
  Çiftçi, *BioResources* 21(4) 11545–11561, **2026**. Note this is a thin veneer at low power (from 1.67 W), so the kerf is
  narrow; thicker stock in several passes will widen it [I].
- Planning value **[I]**: joint clearance 0.1–0.2 mm per side on CO2, measured per machine and stock (plan §7.3).

**Glue lines (urea-formaldehyde vs bio-adhesive)**
- No controlled study comparing UF vs PF vs bio-adhesive glue lines for laser kerf quality was found. **Gap.**
- Emissions: the cutting plume contains wood fragments plus **adhesive fragments (formaldehyde; phenol for PF resins)**. E0/E1
  formaldehyde grades describe ambient emission, **not** emission during laser decomposition [secondary] WBPI, wbpionline.com/?p=6616.
- Several makerspaces ban **formaldehyde-bonded MDF/HDF/engineered boards** and "adhesive or resin filled" wood [D-policy]
  Emory TechLab prohibited list (ats.emory.edu/sdl/student-resources/prohibited-laser-cutter-materials.html); UW CSE fab lab
  bans MDF/LDF ("may contain formaldehyde ... detrimental to lenses and mirrors") (Laser-Cutter-Approved-Materials-2022.12.29.pdf).
- **[I]** For the project's byproduct rule, a **bio-adhesive (protein, lignin, tannin, starch) or PVA** glue line removes
  formaldehyde from the plume. The wood itself still makes CO, aldehydes and PAHs (§2.6). PVA-bonded "laser ply" is reported
  to cut cleanly [secondary, StyleCNC blog], not measured.

**High-density boards (~1000–1200 kg/m³)**: no cut-depth-vs-density data found. Studies exist on HDF kerf (ANN model, beech
ply + HDF, hrcak.srce.hr/file/499162, 2025) and on specific cutting energy across pine ply, beech ply and HDF (ojs.tuzvo.sk
AFXZ article 160); neither was read in full. Hardboard is ~800–1040 kg/m³ [secondary, Xometry]. **[I]** Cut depth per pass
falls roughly in inverse proportion to density for the same line energy, so a 1100 kg/m³ board would cut at about half the
depth of 550 kg/m³ birch ply. Must be measured.

### 2.2 Non-metals other than wood

| material | CO2 | diode (~450 nm) | fibre (1064 nm) | notes / sources |
|---|---|---|---|---|
| **Acrylic, cast** | cut; engraves **frosted white** | cut only if **coloured/opaque**; clear and blue are transparent at 450 nm → no cut without black paint/tape | poor; clear PMMA transmits 1064 nm [I] | Epilog acrylic page; Trotec helpcenter "material handling acrylic"; xTool/Creality diode acrylic guides [V] |
| **Acrylic, extruded** | cut with **flame-polished edge**; engraves clear (low contrast) | as above | as above | Epilog: "Extruded acrylic will cut cleanly and smoothly and will have a flame-polished edge" [V]. Fabulaser 40 W: 8 mm acrylic [V-author]. xTool 40 W diode: black acrylic 15 mm in 1 pass, 10 mm acrylic 6 passes [V] |
| Paper, card, cardboard | cut (fire risk) | cut | mark | Cardboard gave the **highest respirable PM, 253.9 ± 47.6 mg/m³** (no ventilation) [D] Fang, Niu, O'Neill, Wang, *Aerosol Air Qual. Res.* 24(8) 240032, **2024**, stacks.cdc.gov/view/cdc/208326. CMU EHS flags cardboard as fire-prone [D-policy] |
| Leather, **vegetable-tanned** | cut/engrave | cut thin/engrave | mark | UW CSE approves natural leather, bans synthetic [D-policy] |
| Leather, **chrome-tanned** | **avoid** | avoid | avoid | **Cr(VI) at high concentration** when ventilation was off [D] Niu, Hall, Wang, Lange, *ACS Chem. Health Saf.*, **2024** ("Airborne Hexavalent Chromium and Particulate Matter Emissions during the Laser Cutting of Leathers"). Emory bans it |
| Textiles, natural (cotton, wool felt, rayon) | cut | cut | — | UW CSE approved [D-policy]. Felt produced **HCN 15 ppm** in Kiefer & Moss **1997** (NIOSH-indexed, stacks.cdc.gov/view/cdc/189415) [D]: wool is a protein, so it has nitrogen |
| Textiles, synthetic (nylon) | cut with caution | cut | — | Nylon → cyanide, NOx [D-policy] CMU EHS Table 1 |
| Cork | cut/engrave | cut/engrave | — | no data found [gap]; natural, no binder for solid cork; agglomerated cork has PU/UF binder [I] |
| Rubber, non-chlorinated (natural, laser-grade) | engrave (stamps) / cut thin | weak | — | Emory bans "rubber, elastomer" generally; no measured data found [gap] |
| **POM (Delrin)** | cuts well (LaserDuo uses 8 mm POM parts) | — | — | emits **formaldehyde** [D-policy] CMU EHS; banned by UW CSE and Emory; LaserDuo's own BOM requires a CO2 cutter "able to cut 8mm POM" |
| PET / PETG, Mylar | thin film cut | weak (clear) | — | UW CSE approves PETG and non-reflective Mylar [D-policy] |
| PLA (thin) | cut | weak | — | UW CSE approved [D-policy] |
| Foams | PE/PU: case by case; **polystyrene and polypropylene foam: banned** (fire); **EVA/PEI foam: banned** | — | — | UW CSE: polystyrene foam "#1 cause of laser fires" [D-policy] |
| Kapton (polyimide) | cut | — | mark | UW CSE approved [D-policy] |
| **Glass** | **engrave only** (frost via micro-fractures; glass absorbs ~94 % at 10.6 µm); cutting shatters from thermal shock | no (transparent) | **no** (1064 nm passes through) | [D] SCIRP "Glass Marking with CO2 Laser" (paperid 16996); ULS aluminosilicate page [V]; Epilog glass etching [V] |
| Stone, ceramic tile, slate | engrave only | engrave dark coatings / with marking paste | mark / engrave | UW CSE approves non-reflective marble [D-policy]; no depth data [gap] |

### 2.3 Metals

| question | answer | label / source |
|---|---|---|
| What can a **20–100 W fibre galvo** do? | **Marks** all common metals (anneal colour, dark oxide, ablation). **Cuts only thin foil/sheet with many passes**: reports range from "can't reliably cut 1 mm stainless at 30–50 W" [V, Boss Laser FAQ, a kW-cutter seller] to "0.5–2 mm steel/aluminium/brass in multiple passes" [secondary, Atomm 2026] to "1.5 mm aluminium with patience at 30 W" [A, forum]. No controlled study found. | gap; **[I] planning value: ≤ 0.2 mm foil routinely, ~0.5 mm steel/brass as a slow multi-pass job, ≥ 1 mm not a production process** |
| Reflective copper/brass at low power | hardest of the set; reflect strongly at 1064 nm (better absorbed at 450 nm and 515/532 nm) | [secondary] Atomm, IPG "laser cutting reflective metals" [V] |
| **Fibre gantry** sheet cutting scale | ~1 kW: stainless 4 mm, aluminium 2 mm, brass/copper 2 mm | [V] a 1000 W vendor table (made-in-china listing); Boss Laser FAQ recommends ~1 kW for thin sheet. **No open design.** |
| **CO2 + oxygen assist** | 150 W: ~2 mm mild steel at ~1 MPa O2 (≈ 1–3 mm/s) [V, gwklaser.com]; 150 W "up to 1/8 in" (3.2 mm) per Coherent, 150 W "0.09 in" (2.3 mm) per Kern [V, quoted on OSE wiki]; 100 W "1/40 in" (0.6 mm) at 40 psi O2 [A]. Stainless and aluminium need N2 fusion cutting and far more power [I]. | wiki.opensourceecology.org/wiki/Small_Laser_Metal_Cutting_Capacity. **[I]** Needs a gas-tight nozzle, an O2 supply and a fire-safe bed; not for the 40 W class. |
| **Diode on metals** | **Marks** stainless (slow, multi-pass) and removes **anodised layers / marking pastes**. xTool 40 W claims a cut through **0.1 mm stainless** in 1 pass and 0.15 mm steel [V]. | xTool article 776; Snapmaker "can you laser engrave metal" [V] |
| Hazard | **galvanized (zinc) metal must not be heated**: zinc fumes; metals in general → "heavy metals" in fume | UW CSE; CMU EHS Table 1 [D-policy] |

### 2.4 Diode transparency rule
Blue 445–455 nm passes through **clear and blue** acrylic, glass and many light/transparent plastics, and reflects off some.
Black or opaque coloured materials absorb it. Coating with matte black paint or tape is the workaround, at lower edge quality
[V] xTool, Creality, Atomm guides. **[I]** The same rule makes pale woods (basswood, maple, birch face veneers) slower to start
cutting than dark ones at the same power, and it is why diodes are poor on white paper and cotton.

### 2.5 Capability matrix (summary)

C = cut, E = engrave, M = mark (surface colour change only), — = not practical, **X = forbidden**. Thickness = single job, best
case, multiple passes allowed. Sources as in §2.1–2.4.

| material | CO2 40 W | CO2 100–130 W | diode 5–10 W | diode 20–40 W | fibre galvo 20–100 W |
|---|---|---|---|---|---|
| plywood / solid wood | C ≤ 6 mm, E | C ≤ 13 mm (Epilog), E | C ≤ 3 mm, E | C 6–10 mm (40 W: 18 mm in 6 passes, vendor), E | E/M only |
| MDF / HDF, UF-bonded | C ≤ 6 mm, but formaldehyde → **avoid** | same | same | same | — |
| acrylic, cast/extruded | C ≤ 8 mm (Fabulaser), E | C ≥ 10 mm | C thin, **dark/opaque only** | C ≤ 10–15 mm dark only (vendor) | — |
| paper / card | C, E | C, E | C, E | C, E | M |
| leather (veg-tan) | C, E | C, E | C thin, E | C, E | M |
| textiles (natural) | C | C | C | C | — |
| cork | C, E (gap) | C, E | E, C thin | C | — |
| POM | C (formaldehyde; LaserDuo uses it) | C | — | — | — |
| PET/PETG/Mylar film | C thin | C | dark only | dark only | — |
| foams PE/PU | case by case | case by case | — | — | — |
| glass | E only | E only | — | — | — (transparent) |
| stone / ceramic | E | E | E (dark/coated) | E | M/E |
| stainless / mild steel | — | M; C ~2 mm mild steel with O2 at ≥ 150 W | M (slow / paste) | M; C ≤ 0.1–0.15 mm foil (vendor) | M, E; C foil ≤ ~0.2 mm, ~0.5 mm multi-pass (inferred) |
| aluminium | — | — (reflective) | M anodised layer only | M anodised; foil | M, E; C thin foil |
| copper / brass | — | — | — | — | M, E; C foil only (reflective) |
| **PVC, vinyl, chlorinated** | **X** | **X** | **X** | **X** | **X** |
| **PTFE / fluoropolymers** | **X** | **X** | **X** | **X** | **X** |
| **ABS, polycarbonate, HDPE, PS/PP foam, fibreglass, coated CF, chrome leather, treated wood, galvanised** | **X** | **X** | **X** | **X** | **X** |

### 2.6 Fumes from cutting wood and plywood, and extraction

**Composition**
- **Wood, incl. MDF and plywood:** soot, **benzene, formaldehyde, acrolein, polyaromatic hydrocarbons (PAHs)** [D-policy] CMU EHS
  "Laser Cutter Safety" guideline, Table 1, rev. 12, reviewed 2026-11-09 (cmu.edu/ehs/Guidelines/ehs-guideline-laser-cutter-safety-v.11.pdf).
  Universal Laser Systems also lists CO, acrolein and formaldehyde, mainly from cellulose burning [V] (ULS wood page, now 404).
- **Measured (desktop CO2):** wood and cardboard emitted **more VOCs and CO** than plastic (high VOC, no CO) or glass (none). Cardboard
  gave 253.9 ± 47.6 mg/m³ respirable PM and **5.8 × 10¹⁰ particles/min** below 0.5 µm, geometric mean diameter **53 nm**, with
  no ventilation. Ventilation "effectively reduces" respirable particles and **removed the gaseous contaminants completely** [D]
  Fang et al. 2024, *AAQR* 24(8) 240032.
- **Acrylic, for comparison (60 W ULS VLS6.60, 3.2 mm PMMA):** MMA ~0.5 ppm (OSHA PEL 100 ppm); particles peaked at
  **18,143 /cm³** (10–420 nm), mode **27–36 nm**, and **kept rising for ≥ 20 min after the cut ended**. Aluminium tracer showed
  airborne micro/nano-plastics. The extractor captured gases well but **not particulates** [D] Munoz, Schmidt, Suffet, Tsai,
  *J. Chem. Health Saf.* 30(4) 182–192, **2023**, doi:10.1021/acs.chas.3c00013.
- **Plywood adhesive** adds formaldehyde (UF, MUF, PF) and phenol (PF) to the plume [secondary] WBPI.
- **Wool felt** gave HCN 15 ppm; Formica 8–10 ppm [D] Kiefer & Moss 1997.

**Extraction and filtration**
- Room ≥ **15 air changes per hour**; a dedicated exhaust or filtration; ventilation on **before** lasing; CO2 extinguisher [D-policy] CMU EHS §6.
- Run extraction **after** the cut until particles clear (≥ 20 min of continued generation seen for acrylic) [D] Munoz et al. 2023.
- Recirculating units stack a **pre-filter → fine/HEPA (0.3 µm) → activated carbon** stage. Example: Grizzly G0953, 335 CFM
  (≈ 570 m³/h) at 0.91 in static pressure [V]. Wood smoke tar clogs carbon pores if particulates are not removed first [A].
  No authoritative m³/h-per-watt sizing rule was found. **Gap.**
- **[I] for the byproduct rule:** wood/plywood fumes are mostly CO, CO2, water, aldehydes, organic acids, PAH-laden soot and
  ultrafine carbon. HEPA catches the particles; activated carbon adsorbs VOCs and aldehydes. Spent HEPA (soot) and carbon are
  solid wastes, and the carbon can be thermally regenerated. CO and formaldehyde vented outdoors are broken down in the
  atmosphere (OH-radical oxidation, days to months for CO). PAH-laden soot persists, so particulate capture is the part that
  must not be skipped. A small afterburner or catalytic oxidiser that takes the VOC/aldehyde/CO stream to CO2 + H2O would fully
  meet the rule. Not found in any open laser design. **Gap.**

---

## 3. Forbidden materials and why (all source types)

| material | hazard on lasing | why it fails the byproduct rule | sources |
|---|---|---|---|
| **PVC, vinyl, Sintra, Kydex, pleather, CPVC, chlorinated rubber (neoprene)** | **HCl**, possible **phosgene**, benzene, trace **dioxins/furans and PCBs**; corrodes optics, mirrors and motion parts | dioxins/furans/PCBs are persistent organic pollutants; HCl is acidic | CMU EHS Table 1; UW CSE ("Emits chlorine gas!!!"); Emory |
| **EVA, PEI, other plastic foams** | listed with the chlorine hazard by UW CSE (EVA itself has no chlorine, so the stated mechanism is doubtful [I]); fire | — | UW CSE |
| **PTFE (Teflon), other fluoropolymers (FEP, PVDF)** | **HF, carbonyl fluoride (COF₂)**, fluorocarbons; **perfluoroisobutylene** at higher temperature; polymer fume fever (~350 °C onset); "if vented directly outside, deadly to birds"; cannot be filtered | HF is very corrosive; fluorocarbons persist | CMU EHS Table 1; UW CSE; NCBI Bookshelf NBK594276; TURI "Thermal degradation of fluoropolymers" (2020) |
| **ABS** | **HCN**; melts rather than vaporising; ignites | HCN is acutely lethal | UW CSE; Emory |
| **Polycarbonate (Lexan)** | benzene, toluene, xylene, cresol, PAHs; absorbs IR → melts, discolours, ignites | aromatic VOCs, PAHs | CMU EHS Table 1; UW CSE |
| **Nylon / polyamide, wool, felt, Dureflex, melamine (Formica)** | **HCN**, NOx | — | CMU EHS (nylon); Kiefer & Moss 1997 (felt 15 ppm, Formica 8–10 ppm); UW CSE (Dureflex). Natural wool felt is still on UW's approved list; treat it as **conditional, extraction required** |
| **POM (Delrin, acetal)** | **formaldehyde** (carcinogen) | breaks down in air, but it is an acute exposure hazard | CMU EHS; UW CSE; Emory. **Conditional**: LaserDuo cuts it, so it needs a sealed enclosure and outside exhaust |
| **Polystyrene, polypropylene foams; HDPE** | fire (PS foam "#1 cause of laser fires"); styrene monomer; HDPE melts and burns | — | UW CSE; CMU EHS |
| **Fibreglass, epoxy composites, coated carbon fibre** | glass will not cut; epoxy resin burns → benzene (dominant), **HCN**; **respirable fibrous particles**, ~90 % of mass < 0.25 µm for epoxy CFRP | fibres persist | UW CSE; Trasser et al. 1991 (Fraunhofer, publica.fraunhofer.de/handle/publica/180323); Noskov et al. (STAMI, PubMed 30456607); Walter et al. 2014 (LZH) |
| **Chrome-tanned leather** | **hexavalent chromium (Cr VI)** aerosol (carcinogen), more ultrafine particles | Cr VI is toxic and persistent in water | Niu et al. 2024 ACS Chem. Health Saf.; Emory |
| **Pressure-treated wood (CCA, ACQ), painted, varnished, fire-retardant** | arsenic, chromium, copper oxides (CCA); unknown pigment and retardant chemistry (often halogenated or phosphorus) | toxic metals | UW CSE ("should never be burned, period"); Emory (flame-retardant) |
| **UF/MUF-bonded MDF, HDF, particleboard** | formaldehyde (+ phenol for PF); heavy smoke on optics | — | Emory; UW CSE; WBPI. **Conditional**: our own plywood should use bio-adhesive (plan §3) |
| **Galvanised steel** | **zinc oxide fume** (metal fume fever) | — | UW CSE |
| **Coniferous / oily / resinous woods** | heavy resin smoke, flare-ups | — | Emory; UW CSE (allows "non-resinous and non-oily woods") |
| **Mirrored / highly reflective surfaces** (CO2) | beam reflects into the head | — | UW CSE |
| **Self-adhesive / sticky-backed materials, unknown plastics** | unknown adhesive chemistry (often acrylic or PVC film) | — | Emory; UW CSE ("Materials not listed here cannot be cut without approval. Submit a SDS") |
| **Food** | carcinogenic residues | — | UW CSE; Emory |

**[I] Rule for the microfactory:** whitelist, not blacklist. Allowed by default: wood and plywood with **non-formaldehyde (bio or
PVA) glue**, paper/card, vegetable-tanned leather, natural textiles (with extraction), cast/extruded acrylic, PET/PETG/PLA film,
Kapton, cork without synthetic binder, glass/stone (engrave), metals for fibre (not galvanised). Everything else needs an SDS
check against the table above.

---

## 4. Gaps

1. **No open fibre machine.** Galvo control is open (MeerK40t, balor, galvoplotter, OPAL), but no open-licensed fibre marker
   frame or fibre gantry cutter was found. Sources, galvo heads and F-theta lenses are bought, closed parts.
2. **No open ~400 × 400 mm diode frame.** Open diode frames are small (Engravinator 130 × 130) or the OLSK Large. PLY-S
   (380 × 380) has no named open machine; the likely route is a diode head on an open CO2 gantry or our own extrusion gantry.
3. **Licences to settle:** OpenBuilds ACRO (NC vs BY-SA conflict), FreeBURN-1 (CC BY-SA per snippet, page unreachable),
   Buildlog 2.x (CC variant unknown), Plasma-v (GPL file vs NC README), OLSK Large "LicenseRef-Magenta", satshakit boards used
   by LaserDuo (not checked), the $64 mini engraver (no licence).
4. **Cut depth data are mostly vendor claims.** Need measured plywood depth vs power and passes for CO2 40/60/100/120 W and
   diode 5/10/20/40 W **optical**, on our own species, glue and density. Eltawahni 2013 (1.5 kW) and the Latvian 5.5 W diode paper
   were not read in full (403 / Latvian).
5. **Glue-line effect** on cut quality and fumes (UF vs PF vs bio-adhesive vs PVA): no controlled study found.
6. **High-density boards (1000–1200 kg/m³)**: no cut-depth data; two candidate papers (Hrcak 2025 HDF ANN; AFXZ energy dose)
   to read.
7. **Fibre galvo cut limits for 0.1–1 mm steel/aluminium/copper/brass at 20–100 W**: no controlled data; must be test-coupon
   measured (power, frequency, pulse width, passes).
8. **Quantitative wood/plywood fume composition** (mg/m³ formaldehyde, acrolein, PAH per metre of cut): not found. CMU gives
   the species list; Fang 2024 gives PM only for cardboard. Next: UCLA thesis (escholarship qt7d9099q0), CDC 204100.
9. **Extraction sizing rule** (m³/h vs power, bed area): not found. Also no open design for a **catalytic oxidiser / afterburner**
   to finish VOCs/CO, which the byproduct rule would favour over carbon-only filtration.
10. **Cork, natural rubber, cast vs extruded acrylic fumes, diode-specific fumes**: no measured data.
11. **Fabulaser paper** (Ingrassia et al., zenodo.org/records/7432139) not read; it may hold measured performance for the
    Fabulaser Mini.

---

## 5. What this means for plan §7 (suggestions only; not edited there)

- The PLY-Q (1220 × 610) bed now has a second open candidate, **LaserDuo** (1500 × 1000, CERN-OHL-W-2.0), beside Lasersaur.
  It also offers a 1064 nm head for the metal layers of composite plywoods.
- Cut-depth planning numbers with sources: CO2 **40 W → 6 mm, 60 W → 10 mm, 100–120 W → 13 mm** single pass (Epilog [V]);
  diode **≤ 3 mm at 5–10 W, 6–10 mm at 40 W multi-pass** [V/I].
- Kerf planning: CO2 ~0.4–0.5 mm on 5 mm solid wood at 135 W (Štefančin 2026 [D]); diode ~0.2 mm on 2.5 mm veneer (Çiftçi 2026 [D]).
- The adhesive choice (plan §3) is confirmed as a laser choice: avoid formaldehyde-based glues to keep formaldehyde out of the
  plume and to stay off makerspace ban lists.
