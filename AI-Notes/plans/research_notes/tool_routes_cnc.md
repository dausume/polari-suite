# Tool acquisition routes: desktop CNC mill (Milo v1.5 / Voron Cascade)

- **Scope:** market products for routes (2) kit, (3) pre-assembled, (4) commercial open equivalent with open/flashable firmware, (5) fully commercial, not flashable, with a superset of functions.
- **Reference open tools:**
  - **Millennium Machines Milo v1.5**: `MillenniumMachines/Milo-v1.5`, licence **GPL-3.0** (GitHub API, read 2026-12-12) [V]. It is "Based on the OpenBuilds MiniMill" (README) [V]. Firmware is **RepRapFirmware** on a Mellow **Fly CDY v3** board. The manual says: "This manual and associated firmware are for the Milo V1.5 with a Mellow Fly CDYv3 control board" [V]. Configs are in `MillenniumMachines/RRF-Configs` (GPL-3.0) and the probing layer `MillenniumOS` (GPL-3.0) [V]. RepRapFirmware itself is GPL-3.0 (`Duet3D/RepRapFirmware` LICENCE) [V].
    - Envelope per the FAQ: recommended **340 X x 160 Y x 60 Z mm**. The FAQ advises not going much past 450–500 X / 80 Z "with printed parts" [V].
    - Accuracy per the FAQ: "+-0.1mm with 3D printed XY and Z gantry plates". With metal plates and the FMJ it approaches "+-0.03mm or better" [V].
    - Materials per the FAQ: "capable of cutting wood and aluminium effectively"; mild steel "with caveats" [V].
    - The LDO kit adds a 1.5 kW, 10–24k rpm air-cooled ER16 spindle with a VFD [V-reseller].
    - **Successor:** Milo V2.0 (`MillenniumMachines/Milo-V2.0`, GPL-3.0, pushed 2026-12-06) [V]. Travels are X 348 / Y 210 / Z 120 mm (Miley variant X 308). It uses TR8x8 leadscrews or SFK0802 ballscrews, RRF, and the Universal Electronics Box [V docs FAQ]. The V1.5 kit is now discontinued at most resellers (see Route 2).
  - **Voron Cascade**: `VoronDesign/Voron-Cascade`, licence **GPL-3.0** (GitHub API), repo created 2025-10-15, last push 2026-05-18, manual "VERSION 2026-4-18" [V]. The README does not give a work area. From the BOM xlsx, read directly [V]:
    - Frame: 3030 extrusion base, MGN15 rails (MGN12 on some axes), SFU1204 ballscrews (400 mm and 250 mm), NEMA23 motors.
    - Spindle: "500W Brushless ER16 (or ER11)" or "G-Penny 1.5kw 24k RPM ER16 spindle with H100 VFD" ("AC VFD (strongly preferred)").
    - Controller: "Option 1: Expatria FlexiHAL + external drivers (DM542T)" or "Option 2: BTT Scylla", plus "Raspberry Pi 4+ or better". FlexiHAL runs grblHAL [A: board-firmware pairing not re-read on Expatria's page].
    - The work envelope is **not stated** on any page read. From screw lengths it is roughly 200–300 mm X class [D, low confidence].
- **Date read:** 2026-12-12. Prices are as listed on that date and are often sale prices.
- **Evidence tags:** **[V]** vendor or maker's own page or repo. **[D]** derived by me (comparison or inference from [V] data). **[A]** assumption, not checked. **[I]** independent third party (review, retailer, forum, news).
- **Method caveat:**
  - Many vendor sites refused direct fetch on 2026-12-12: makera.com, sainsmart.com, carbide3d.com, fabreeko.com, west3d.com and 123-3d.co.uk returned 429; sienci.com returned 403; hackster returned 403.
  - Where a [V] value came from a search-engine snippet of the maker's own page it is marked "(snippet)".
  - GitHub licence facts were read directly from the GitHub API or the LICENSE files.
- **Licence rule reminder (D-msj-1):** only licences that allow commercial use and derivatives count as open (GPL, CC BY / BY-SA, CERN-OHL). **NC licences do not count.**
  - This **excludes the Rat Rig Mill** design (CAD under CC BY-NC-SA 4.0 per its docs [I snippet]). Its BTT board is "grblHAL / FluidNC compatible" [I snippet], so its firmware would still count.
- **Firmware licences, read 2026-12-12:**

  | firmware | licence | source [V] |
  |---|---|---|
  | grblHAL core | GPL-3.0 | COPYING / header |
  | FluidNC | GPL-3.0-or-later | LICENSE |
  | RepRapFirmware | GPL-3.0 | |
  | LinuxCNC | GPL-2.0 | COPYING |
  | Buildbotics bbctrl-firmware | CERN-OHL-S-2.0 | LICENSE |
  | Smoothieware-based Carvera firmware | GPL-3.0 | |

## Route 2: kit to build the open tool

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| **LDO Milo V1.5 CNC kit** (official Millennium Machines kit by LDO) | LDO Motors, sold through resellers | https://www.matterhackers.com/store/l/ldo-milo-v15-cnc-kit/sk/MZ45P5Q6 ; https://www.fabreeko.com/products/millennim-machines-milo-v1-5-kit-by-ldo ; https://west3d.com/products/milo-v1-5-cnc-kit-from-millennium-machines-by-ldo-motors ; supplementary info: https://github.com/MotorDynamicsLab/LDO-Milo-V1.5 (GPL-3.0) | <ul><li>MatterHackers bundle with printed parts: USD 1,299 [I]. The MZ45P5Q6 page shows no price (fetched).</li><li>Fabreeko: USD 999.99, without printed parts; structured data says "OutOfStock" (snippet).</li><li>West3D: USD 949–1,299.99 by batch (snippet).</li><li>123-3D UK: GBP 1,099 [I].</li><li>Dremc AU: "discontinued"; 3DJake: "no longer sells".</li><li>Launch pre-order (2024-01-31): GBP 1,249.99 [I].</li></ul>Read 2026-12-12. | GPL-3.0 (Milo) [V] | RepRapFirmware (GPL-3.0) on a FLY CDY V3 [V-reseller] | **yes**: this is the reference build | <ul><li>Envelope "340×160×120mm" (reseller) versus the FAQ's 60 mm Z [V].</li><li>Spindle 1.5 kW, 10,000–24,000 rpm, air-cooled, with a 110 V VFD.</li><li>"Self-Assembly"; accuracy "0.05mm to 0.1mm".</li><li>Machined aluminium XY/Z plates and FMJ side plates [I 3DPI].</li><li>Assembly time **not stated**.</li></ul> | **equal**. This *is* the reference. Stock is drying up because V2 has superseded it. Fabreeko had a customer report of missing screws [I] |
| **LDO Milo V2.0 CNC kit** (with Universal Electronics Box) | LDO Motors / Millennium Machines | https://www.fabreeko.com/products/millennium-machines-milo-v2-cnc-kit-open-source-desktop-cnc-mill-ueb-by-ldo ; https://west3d.com/products/milo-v2-cnc-kit-by-millennium-machines-and-ldo-systems ; https://store.dremc.com.au/products/millennium-machines-milo-v2-0-kit-by-ldo | <ul><li>Fabreeko 110 V with electronics box: USD 1,879.99 (snippet).</li><li>West3D base kit, no electronics box: EUR 1,294.95, "ship orders in August" (snippet).</li><li>Dremc 220 V: AUD 2,395.00. Dremc reports "Batch 1 has shipped from LDO on 4th September 2026" [I].</li></ul>Read 2026-12-12. | GPL-3.0 (`Milo-V2.0`) [V] | RepRapFirmware (GPL-3.0) + MillenniumOS (GPL-3.0) [V] | **yes** | <ul><li>X 348 / Y 210 / Z 120 mm travel [V docs FAQ].</li><li>TR8x8 leadscrew default or SFK0802 ballscrew.</li><li>"targets aluminium and softer materials routinely; steel is possible" [V].</li><li>Assembly time not stated.</li></ul> | **better**: the official successor, with more Y and Z travel and the same ecosystem. The base kit has **no printed parts** [I] |
| Milo V1.5 sub-kits (frame, hardware, plates, rail, bearing, motion pack), self-sourced | Fabreeko, DeepFriedHero, Fysetc, CNA (AliExpress), all listed in the official sourcing guide | https://millenniummachines.github.io/docs/milo/bom/sourcing_guide (source: `docs/milo_1.5/bom/sourcing_guide.md`) | Sourcing-guide prices [V; dates not shown]:<ul><li>Frame USD 199.99</li><li>Hardware USD 69.99 or GBP 44.83</li><li>Al plates USD 59.99–60.00</li><li>HoneyBadger stainless rail kit USD 324.99</li><li>Bearing kit USD 14.99</li><li>Motion pack GBP 222.11</li></ul>Spindle, electronics and printed parts are extra. | GPL-3.0 | RRF (GPL-3.0); any RRF board | **yes** | same as the reference | **equal**. This is the closest to route 1 (self-source), using vendor sub-kits |
| **Voron Cascade kit** | none found | n/a | **no kit found** | GPL-3.0 | grblHAL (FlexiHAL) or BTT Scylla, per the BOM [V] | yes (by design) | see header | **Gap.** Searches on 2026-12-12 found no Cascade kit from LDO, Formbot, Fysetc or others. The Voron sourcing guide page for Cascade listed no vendors |

## Route 3: pre-assembled open tool

No ready-built Milo v1.5 or Cascade is sold by the maker or by a kit partner. Every Milo listing found is "Self-Assembly". The only built example found was a partly built used unit on Craigslist [I].

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| **Piccola CNC** (Basic / Pro / Ultimate) | InMachines | https://www.piccolacnc.com/ | <ul><li>MSRP after launch: EUR 1,499 / 1,999 / 2,499.</li><li>Super Early Bird: EUR 1,279 / 1,679 / 1,979 [V].</li><li>Kickstarter, ex VAT: Basic EUR 1,175 / Pro EUR 1,595 / Ultimate EUR 1,847 [I cnx-software 2026-11-23].</li><li>Delivery expected **July 2027** [I].</li></ul>Read 2026-12-12. | Planned CERN-OHL-S-2.0, GPL-3.0, AGPL-3.0, CC BY-SA 4.0. **Files not yet public**; due at first shipment [I]. The maker's page says "100% open source. Not 90%." [V] | grblHAL on RP2350 (GPL-3.0) plus a supervisor MCU [I] | **yes (planned)** | <ul><li>Cutting area 150×150×70 mm.</li><li>Spindles: 100 W brushed at 20k rpm (Basic), 200 W brushed (Pro) or 200 W brushless (Ultimate) at 12k rpm.</li><li>Bent aluminium-sheet frame; 1204 ballscrews on all three axes.</li><li>Repeatability "<10 µm in 5 mm rapids".</li><li>Max speed 2000 mm/min.</li><li>Pro is fully enclosed.</li></ul>Whether it ships assembled is **not stated** [A: likely a finished machine]. | **lesser** on envelope and spindle power (aluminium is "suited" only on Pro/Ultimate). **Better** on enclosure, probing and finish. Not purchasable until 2027 |
| OpenBuilds MiniMill "Mechanical Build" (Milo's parent design) | OpenBuilds (reseller assembled) | https://3dprintronics.com/products/minimill-cnc-machine-mechanical-build ; design: https://builds.openbuilds.com/builds/openbuilds-minimill.5087/ | **price not shown**. **Discontinued**: "OpenBuilds has shut down and no longer sells this model" [I]. openbuildspartstore.com now redirects to openbuilds.com (seen 2026-12-12) | CC BY-SA 4.0 [I] | grbl via OpenBuilds BlackBox (GPL-3.0) [A]; any grbl/grblHAL board | yes | Shipped with the mechanics assembled, but **without** motors, controller, PSU or router [I] | **lesser**: the ancestor of Milo (printed/plate gantry, smaller). Historical only; the used market at best |
| Sienci LongMill MK3 / AltMill (near-assembled open kits) | Sienci Labs | https://sienci.com/product/longmill-mk3-30x30/ ; https://sienci.com/product/altmill-2x4/ | see Route 4 | see Route 4 | grblHAL | yes | AltMill assembly "3-5 hours" (launch guidance); 4–8 h for the 4×8 [V snippet]; forum report of ~8 h [I] | Not pre-assembled. Listed here as the **shortest-build open option** (hours, not days) |

## Commercial checklist (routes 4 and 5)

Ruling D-prj-6 (Dustin, 2026-12-12): we keep no details or simulations of non-open-source products. A commercial
product is recorded only as a checklist of the open reference tools it meets the standard of: yes, unclear (not
checked) or no. Commercial routes only fill gaps, so little effort goes into them. Products that meet no open
reference were dropped. Open designs sold built (e.g. the Sovol SV08, GPL-3.0) are open tools, not commercial
rows (D-prj-8). The rows are seeded from `maker_projects/_tool_options.py` (COMMERCIAL).

| product | maker | url | price (read 2026-12-12) | route | open firmware | meets the standard of |
|---|---|---|---|---|---|---|
| Makera Carvera (ATC) | Makera | https://www.makera.com/products/carvera | USD 5199.0 | open-flashable | yes | milo-v1.5-cnc: yes, milo-v2.0-cnc: unclear |
| Sienci AltMill MK2 2x4 (no spindle) | Sienci Labs | https://sienci.com/product/altmill-2x4/ | USD 2790.0 | open-flashable | yes | milo-v1.5-cnc: yes, milo-v2.0-cnc: unclear |
| Genmitsu PROVerXL 4030 V2 | SainSmart | https://www.sainsmart.com/products/proverxl-4030-v2 | USD 1399.0 | open-flashable | partial | milo-v1.5-cnc: unclear, milo-v2.0-cnc: unclear |
| Onefinity Machinist 16x16 | Onefinity CNC | https://www.onefinitycnc.com/product-page/machinistoriginal | USD 1504.5 | open-flashable | partial | milo-v1.5-cnc: unclear, milo-v2.0-cnc: unclear |
| Carbide 3D Shapeoko 5 Pro | Carbide 3D | https://shop.carbide3d.com/products/shapeoko5 | USD 3550.0 | closed-superset | partial | milo-v1.5-cnc: yes, milo-v2.0-cnc: unclear |

## Gaps and open items

1. **No Voron Cascade kit or pre-assembled unit exists** in the market as of 2026-12-12. The Cascade work envelope is not published in the README, the Voron page or the manual intro. To get it, open `CAD/Voron_Cascade_Assembly_STEP.zip` (22 MB) or read the BOM travel figures.
2. **No pre-assembled Milo** from Millennium Machines or LDO. Route 3 is effectively empty for the reference. Piccola (2027) is the only open, finished-machine candidate, and it is smaller.
3. **Milo v1.5 is being superseded by V2.0.** Kits are discontinued or out of stock at Dremc, 3DJake and Fabreeko (structured data). The planner should probably retarget the reference to Milo V2.0 (GPL-3.0, LDO kit shipping since 2026-09).
4. **Sienci mechanical CAD licence is unconfirmed** (resources.sienci.com returned 403). The controller boards are CERN-OHL-S-2.0 [V]. The firmware fork has no SPDX field.
5. **Stock-board reflash for Genmitsu, Nomad and Shapeoko is not verified.** They speak GRBL, but Carbide's and SainSmart's firmware source releases were not found.
6. **Bantam Tools firmware licence is unknown.** It is assumed closed.
7. Assembly times are mostly unstated. The only maker figures found are Sienci (3–5 h; 4–8 h for the 4×8).
8. **Excluded by the licence rule:** Rat Rig Mill (CC BY-NC-SA 4.0 design). Its price is EUR 585.36 sale for the mechanics, and the US store shows "Coming Soon" [I snippet]. Its firmware (grblHAL/FluidNC) would still count as open.
9. Prices came from search snippets for makera.com, sainsmart.com, carbide3d.com, sienci.com and onefinitycnc.com because direct fetch returned 429/403/404. Re-read them before quoting.
