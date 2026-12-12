# Tool routes: open laser cutters and heated hydraulic presses (kit / pre-assembled / open-flashable commercial / closed commercial)

Market research for the maker project planner, compiled 2026-12-12. **Scope:** two reference tool classes, four acquisition routes each.
Route numbering follows the planner: **(2) KIT** to build the open tool, **(3) PRE-ASSEMBLED** open tool, **(4) COMMERCIAL OPEN
EQUIVALENT** that runs, or can be flashed with, open firmware or an open controller (preferred route), **(5) FULLY COMMERCIAL, NOT
FLASHABLE**, with a superset of functions. Route (1), building from source files, is covered by `../LASER_CUTTERS_SURVEY.md` and
`../CNC_REFERENCE_BUILDS.md` §9 (lasers) and `hydraulic_hot_press_data.md` (press parts). This file extends those and does not repeat them.

**Evidence labels**
- **[V]** vendor claim: the maker's or seller's own page. Best-case figures.
- **[V-snip]** vendor claim read through a search-engine capture of the maker's own page. Maker shop pages on Shopify (Sculpfun, Ortur,
  OMTech, Dulytek, MSE, MTI) returned HTTP 429 to direct fetch from this box. Prices tagged this way may be stale promotions and must be
  re-read before purchase.
- **[D]** demonstrated: read directly from a repo file, licence file, certification record, or peer-reviewed paper.
- **[A]** anecdotal: forum post or hobby wiki.
- **[I]** inferred: my reasoning, not measured.

**Licence rule** (memory `source-licence-rule`): OK = licences allowing commercial use and derivatives (GPL, CC BY-SA, CERN-OHL ...).
FLAG = NC/ND, missing, or conflicting. "Closed" = no design files published.

**References used for "vs reference"**
- Laser: **Fabulaser Mini V3 / OLSK Small Laser** = 40 W CO2, 600 x 400 mm, Teensy 4.1 + grblHAL (GPL-3) [D, READMEs]. **OLSK Large
  Laser V3** = 1000 x 700 mm, RF CO2 40/60 W or 40 W diode, enclosed [D]. **Lasersaur** = ~100 W CO2, ~1220 x 610 mm (24 x 48 in) [A,
  Dallas Makerspace wiki]. Wood cut depth rule of thumb from the survey: 40 W CO2 ≈ 6 mm, 60 W ≈ 10 mm [V, Epilog].
- Press: **our open design**, heated platens to ~200 °C, ~5 MPa, 200 x 200 mm up to 1 x 1 m, bottle jack or electric pump.
  **[I] Force needed for 5 MPa:** 200 x 200 mm → 200 kN (≈ 20.4 t); 300 x 300 → 450 kN (≈ 46 t); 450 x 450 → ~1 MN (≈ 103 t);
  1 x 1 m → 5 MN (≈ 510 t). This is the main yardstick below: **most "sheet presses" and rosin presses are far below 5 MPa.**

Prices are as shown on 2026-12-12 unless the row says otherwise. Currency as shown by the seller.

---

## A. Open laser cutters

### A-2. KIT to build the open tool

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| Fabulaser Mini V3 kit | InMachines Ingrassia GmbH (DE) | github.com/fab-machines/Fabulaser-Mini ; fabulaser.net (timed out) ; inmachines.net | **price not shown**. No shop or order page found on inmachines.net or the README; contact info@inmachines.net. BOM "about 2000€" in 2022 [D, Ingrassia et al., Fab17 proceedings, zenodo.org/records/7432139] | CERN-OHL-W-2.0 + CC BY-SA 4.0 [D] | grblHAL on Teensy 4.1 (GPL-3); README also cites grbl-LPC GPLv3 [D] | **yes** (it is the open firmware) | 40 W CO2, 600 x 400 mm, "cut 8mm acrylic" [V-author]; kit described as incl. air-assist, exhaust fan, filter, chiller [D, README] | **equal** (is the reference). Kit is described but **not offered for sale publicly** |
| OLSK Small Laser kit | InMachines / Fab City Hamburg OLSK | github.com/Open-Lab-Starter-Kit/OLSK-Small-Laser ; inmachines.net/open-lab-starter-kit | **price not shown**; page gives only contact email/phone | CERN-OHL-W-2.0 (hardware), CC BY-SA 4.0 (manual) [D] | grblHAL, Teensy 4.1 (GPL-3) [D]; controller shield in OLSK-Electronics (CERN-OHL-W-2.0) [D, GitHub licence field] | **yes** | 40 W CO2, 600 x 400 mm [V-author] | **equal** (derived from Fabulaser Mini). Same gap: kit described, no public price |
| Lasersaur part kits | Nortd Labs | github.com/nortd/lasersaur | **not available**: Nortd shop closed Feb 2019 [A, theshamblog.com build log]; build log total ≈ US$6,529 (2018 prices) [A] | open (survey §9); CC BY-SA 4.0 per an open-hardware directory [A] | LasaurGrbl / DriveBoard (GPL) | yes | ~100 W CO2, ~24 x 48 in [A] | **equal** design, but **no kit route** today |
| OpenBuilds ACRO 1010 (frame kit, diode not included) | OpenBuilds Part Store (US) | openbuildspartstore.com/openbuilds-acro-system/ | US$357.99 (ACRO 1010 base page) or US$627.97 (bundles page); BlackBox controller US$199.99–219.99 [V-snip, 2026-12-12 capture] | **FLAG: conflicting** (build page CC BY-NC-SA vs store CC BY-SA 4.0, survey §1.2) | BlackBox: GRBL (GPL-3) | yes | 40 x 40 in frame; "Laser Diode (Not Included)" [V-snip] | **lesser** power (diode only, user-supplied) but **better** area than Fabulaser; licence must be resolved before use |
| Engravinator Mk1 kit | Maniacal Labs (US) | tindie.com/products/maniacallabs/engravinator-kit/ | **not available** ("no longer available for sale"); launch price "starting at $450" [A, Hackster] | CERN-OHL v1.2, OSHWA US000199 [D, survey] | GRBL-class | yes | 130 x 130 mm, any 16 x 40 mm diode module | **lesser** (tiny bed, diode) |

### A-3. PRE-ASSEMBLED open tool

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| OLSK Large Laser V3 (built by designer) | InMachines Ingrassia GmbH | github.com/Open-Lab-Starter-Kit/OLSK-Large-Laser | **price not shown**; no listing found, contact only | CERN-OHL-W-2.0 + CC BY-SA 4.0 [D] | "all-on-one Micro ATX controller", OLOS V2 software; firmware folder not described in README [D] | partial / unknown (OLOS licence not read) | 1000 x 700 mm, RF CO2 40/60 W or 40 W diode, tool changer, enclosed [V-author] | **superset** of Fabulaser (bigger, RF, multi-source) — **if** a build can be ordered; unverified |
| LaserDuo | InMachines (Fab Lab Kamp-Lintfort origin) | github.com/fab-machines/LaserDuo ; inmachines.net | **not for sale** (inmachines.net links only the repo) | CERN-OHL-W-2.0 [D, survey] | GRBL 1.1 (satshakit) | yes | 1500 x 1000 mm, 130 W CO2 + 75 W YAG [V-author] | **superset**, but no purchase route |
| (none found) | — | — | — | — | — | — | — | **Gap**: no seller of an assembled, openly licensed CO2 laser was found. Treat route 3 as "ask InMachines for a quote" |

## B. Heated hydraulic press for binderless plant composites / plywood

### B-2. KIT to build (open press, platen kits, frames)

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| Open-source cold and hot scientific sheet press (DIY, no kit sold) | Woods, Brooks, Pearce (Western Univ. FAST lab) | doi.org/10.1016/j.ohx.2024.e00566 ; github.com/uwo-fast/desktop-sheet-press ; OSHWA CA000055 | no kit; line items sum ≈ CA$1,702.91 excl. labour [D, PMC11647965, my sum] | **CERN-OHL-S-2.0** hardware, **GPL-3.0** firmware/docs [D, OSHWA + README] | Arduino Nano Every, 2-channel PID, MAX31855 thermocouples, SSRs, SD log (GPL-3.0) [D]; "no longer developed" | **yes** (it *is* an open controller; reusable on any press below) | 12 x 12 in (305 x 305 mm) plates, PID RT–350 °C, 4 t bottle jack standalone, 8 t in a shop press [D] | **lesser** pressure: 4 t / 0.093 m² ≈ 0.42 MPa, 8 t ≈ 0.84 MPa vs 5 MPa [I]; **near** on temperature and platen size (300 mm class) |
| Mini Sheet Press DIY Parts KIT (45 x 45 cm) | Studio MBB (NL), Precious Plastic Bazar | bazar.preciousplastic.com/machines/sheetpress/sheet-press-kits/mini-sheet-press-diy-parts-kit-220vac-14a-single-phase-3kw-45x45-cm-sheets-clone/ | €2,950.00 [V, 2026-12-12] | **closed**: "Are the blueprints open source?" → "No" [V] | 2 PID controllers (brand not named) + 2 SSR 40 A [V] | **yes, replaceable** (standard PID + SSR → open controller above) [I] | 45 x 45 cm, 250 °C, 2 x 1500 W, 3 t jack + 3 t spring force [V] | **lesser** pressure: 3 t / 0.2 m² ≈ 0.15 MPa [I]; **near** temperature; good size step between 200 mm and 1 m |
| Dulytek retrofit rosin heat-plate kit 3 x 6 in (for 10–20 t shop press) + Dulytek 20 t benchtop shop press | Dulytek (US) | dulytek.com (retrofit kit; dulytek.com/products/dulytek-20-ton-hydraulic-benchtop-shop-press-with-adjustable-height-bed) | kit US$299.00 [A/retailer snippet, trimleaf.com]; shop press price not read | closed | dual-channel temperature/timer controller [V-snip] | **yes, replaceable** (standalone controller box) [I] | plates 3 x 6 in (76 x 152 mm); 20 t frame [V-snip] | **better** pressure on tiny area (20 t on 0.0116 m² ≈ 17 MPa) but **lesser** size (below 200 x 200 mm); temp max for this kit not read (DHP20 sibling 150 °C) |
| VEVOR 4 x 7 in rosin press plate kit, dual PID | VEVOR (CN/US) | vevor.com/heat-press-machine-c_11148/4-x7-rosin-press-plate-kit-singler-layer-controller-dual-pid-with-heating-rod-p_010305900486 | price not shown in capture | closed | "Double PID Temperature Controller Box" [V-snip] | **yes, replaceable** [I] | 4 x 7 in (102 x 178 mm), 0–399 °F (≈ 204 °C), for presses ≤ 20 t with ram ≤ 2.16 in [V-snip] | **near** temperature (≈ 200 °C), **lesser** size; on a 20 t press ≈ 10 MPa on 0.018 m² [I] |
| Precious Plastic Sheetpress (DIY from download kit, no kit sold) | One Army / Precious Plastic | onearmy.github.io/academy/build/sheetpress ; github.com/ONEARMY/precious-plastic-kit (folder "3. Build/7. Sheetpress") | materials ≈ €2,550 + €860 cooling press/table (NL prices) [V, academy page] | **CC BY-SA 4.0** ("all of our content is licensed by Stichting One Army under ... CC BY-SA 4.0") [D, `0. Start/License & Disclaimer .pdf`] | PID brand not specified [V] | yes, replaceable [I] | 1000 x 1000 mm sheet, 1220 x 1220 plates, 300 °C, 15 kW 400 V 32 A; force not stated [V] | **equal** size and **better** temperature; **far lesser** pressure (plastic-sheet presses run well under 1 MPa; see B-3 rows) |

### B-3. PRE-ASSEMBLED open press

All rows are Precious Plastic Bazar listings, read 2026-12-12. "Open blueprints: Yes" is the seller's own answer; the derived design is
the CC BY-SA 4.0 Sheetpress [D for the parent licence, V for the seller's claim].

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| 1×1m Hot Sheet Press — Fully Built (CE) | The Recreus Lab | bazar.preciousplastic.com/machines/sheetpress/sheet-press-fully-built/sheet-press-1x1-meter-factory-made-and-robust-free-moulds-available/ | €3,500.00 | seller: blueprints open "Yes"; PP-derived (CC BY-SA 4.0) | "PID Controller with Auto tuning & dual display", brand not named | **yes, replaceable** [I] | 1100 x 1100 mm sheets, 48 cartridge heaters, ~15 kW 3-phase, 15 t manual jack (10–50 t "customisable"), 430 kg; max temp not stated | **equal** size, **far lesser** pressure: 15 t / 1.21 m² ≈ 0.12 MPa; 50 t ≈ 0.41 MPa [I] |
| Heavy-Duty Hydraulic Sheet Press — 1×1m | RECOSOLUTION LLP | bazar.preciousplastic.com/machines/sheetpress/sheet-press-fully-built/automatic-hydraulic-sheet-press-system-1x1-meter/ | €6,953.00 (+ €1,100 shipping to USA) | seller: blueprints open "Yes" | controller not specified | likely replaceable [I] | 1 x 1 m, 4-jack system, "10 Ton double-stroke jack", 2 HP pump, 36 L tank, 30 kW 380/415 V; max temp not stated | **equal** size, electric pump route; **far lesser** pressure (tens of tonnes vs 510 t for 5 MPa) [I] |
| Mini Sheet Press 30*30 CM | Carbon Fusion | bazar.preciousplastic.com/machines/sheetpress/sheet-press-fully-built/mini-sheet-press-300-x-300-mm/ | €2,067.00 | open status not read on this listing | 2 x Multispan temperature controllers [V] | **yes, replaceable** (standard panel controllers) [I] | 350 x 350 mm working area, 300 °C, 3 t jack [V] | **near** size/temp (300 mm class); **lesser** pressure: 3 t / 0.09 m² ≈ 0.33 MPa [I] |

### Commercial checklist (routes 4 and 5)

Ruling D-prj-6 (Dustin, 2026-12-12): we keep no details or simulations of non-open-source products. A commercial
product is recorded only as a checklist of the open reference tools it meets the standard of: yes, unclear (not
checked) or no. Commercial routes only fill gaps, so little effort goes into them. Products that meet no open
reference were dropped. Open designs sold built (e.g. the Sovol SV08, GPL-3.0) are open tools, not commercial
rows (D-prj-8). The rows are seeded from `maker_projects/_tool_options.py` (COMMERCIAL).

| product | maker | url | price (read 2026-12-12) | route | open firmware | meets the standard of |
|---|---|---|---|---|---|---|
| Sculpfun S30 Ultra 33W | Sculpfun | https://sculpfun.com/products/sculpfun-s30-ultra-33w-laser-engraving-machine | USD 769.99 | open-flashable | yes | fabulaser-mini-laser: unclear |
| OMTech AF2028-60 + open-controller swap | OMTech | https://omtechlaser.com | USD 2499.99 | open-flashable | partial | fabulaser-mini-laser: yes |
| xTool P2S 55W | xTool | https://www.xtool.com/products/xtool-p2-55w-co2-laser-cutter | USD 2999.0 | closed-superset | no | fabulaser-mini-laser: yes |
| Glowforge Pro | Glowforge | https://glowforge.com/our-products/pro | USD 6995.0 | closed-superset | no | fabulaser-mini-laser: yes |
| Epilog Fusion Pro 32 | Epilog Laser | https://www.epiloglaser.com/laser-machines/fusion-pro-laser-series/ | not shown | closed-superset | no | fabulaser-mini-laser: yes |
| MSE PRO 30-ton heated lab press 200 x 200 mm | MSE Supplies | https://www.msesupplies.com/products/mse-pro-30-ton-benchtop-heated-lab-press-300-c-with-dual-flat-heating-plates-200x200-mm | USD 8026.95 | open-flashable | partial | binderless-hot-press-1000: no, binderless-hot-press-200: yes, binderless-hot-press-500: no |
| Kindle Tech split manual lab heat press 30T | Kindle Tech | https://kindle-tech.com/products/split-manual-lab-heat-press-30t-40t | not shown | open-flashable | unknown | binderless-hot-press-1000: no, binderless-hot-press-200: unclear, binderless-hot-press-500: no |
| Fontijne LabPro 500 | Fontijne Presses | https://www.fontijnepresses.com | not shown | closed-superset | no | binderless-hot-press-1000: no, binderless-hot-press-200: yes, binderless-hot-press-500: unclear |
| Carver Auto Series Plus | Carver Inc. | https://www.carverpress.com | not shown | closed-superset | no | binderless-hot-press-1000: no, binderless-hot-press-200: yes, binderless-hot-press-500: no |

## Gaps and cautions

1. **No public price or order page for any open laser kit or built open laser** (Fabulaser Mini, OLSK Small/Large). InMachines' site
   lists only the repos and a contact. Lasersaur kits ended in 2019; Engravinator kits are discontinued. Route A-2/A-3 = "request a
   quote" or self-source the BOM (≈ €2,000 in 2022).
2. **Laser route 4 has no CO2 machine near Fabulaser size with verified open firmware.** Diode machines (Sculpfun) are the only ones
   with published GPL source; K40-class CO2 machines run GRBL-protocol boards with unpublished source; mid-size CO2 needs a controller
   swap (Ruida/Rykon → grblHAL), which is undocumented for OMTech. A short test of reflashing a Sculpfun S30 board with upstream FluidNC
   would settle "open-flashable" for diode [I].
3. **Licence questions still open:** OpenBuilds ACRO (CC BY-NC-SA vs CC BY-SA); Ortur repos have no root LICENSE; Brookwood T41U5XBB
   breakout board licence not stated in its README; OLOS V2 (OLSK Large) not read.
4. **Press pressure is the dominant gap.** Every open or open-derived press found (Woods/Pearce, Precious Plastic family, Studio MBB)
   delivers **≈ 0.1–0.8 MPa**, an order of magnitude below the 5 MPa reference. Only closed lab presses reach ≥ 3 MPa, and only at
   ≤ 500 x 500 mm. **No product of any route reaches 5 MPa on 1 x 1 m** (needs ≈ 510 t) [I]. Our design is therefore genuinely new at
   the large end; at the small end (200 x 200 mm, 20 t) a 20 t shop press + plate kit + open PID controller is a cheap near-equivalent.
5. **Rosin-press temperatures are borderline:** Dulytek DHP20 stops at 150 °C; VEVOR 4 x 7 kit reaches ~204 °C. Binderless pressing at
   ~200 °C needs the upper end, so check every rosin kit's maximum.
6. **Controller brands not named** on any Bazar or rosin listing; "replaceable" is inferred from the stand-alone PID + SSR layout. Verify
   on the unit (panel-mount 48 x 48 mm PID with thermocouple input) before planning a swap.
7. **Prices tagged [V-snip]** came from search captures of maker pages (direct fetch blocked by HTTP 429/403). Several show conflicting
   promotional figures (Glowforge US$1,295 vs US$6,995; MSE US$7,457.95 vs US$8,026.95). Re-read before quoting.
8. Not read: Carver press controller make; Kindle Tech controller; MTI true force rating; MSE 300 °C controller; Lasersaur current
   status at nortd.com; fabulaser.net (timed out).
