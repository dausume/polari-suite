# Tool acquisition routes: Voron 2.4 (and Trident)

- **Scope:** market products for routes (2) kit, (3) pre-assembled, (4) commercial open equivalent with open/flashable firmware, (5) fully commercial, not flashable, with a superset of functions. Reference open tool: **Voron 2.4 R2, 350 size** (CoreXY flying gantry, four Z motors, enclosed, Klipper). Design repo `VoronDesign/Voron-2` is **GPL-3.0** (GitHub API licence field, read 2026-12-12). Sibling **Voron Trident** (`VoronDesign/Voron-Trident`) has a GPL-3.0 LICENSE file, though the GitHub API licence field is blank. Trident uses a fixed gantry with three Z lead screws and a moving bed. Reference sizes 250/300/350 mm, per the Voron Design overview [I]. One review gives "up to 350x350x320" [I]. The exact Z height for the 350 build was not confirmed on a Voron page.
- **Date read:** 2026-12-12. All prices are as listed on the date read. They are often sale prices and change frequently.
- **Evidence tags:** **[V]** vendor or maker's own page or repo. **[D]** derived by me, such as a comparison or an inference from [V] data. **[A]** assumption, not checked. **[I]** independent third party, such as a review, retailer, forum or SimplyPrint.
- **Method caveat:** many vendor sites returned HTTP 429/403 to direct fetch on 2026-12-12 (sovol3d, west3d, fabreeko, bambulab, ratrig DNS). Where a [V] value came from a search-engine snippet of the vendor's own page, it is marked "(snippet)". GitHub licence facts were read directly through the GitHub API.
- **Licence rule reminder (D-msj-1 / source-licence-rule):** only open-source licences that allow commercial use and derivatives (GPL, CC BY-SA, CERN-OHL) count as open. **NC licences do not count.** This disqualifies the Rat Rig V-Core 4 design (CC BY-NC-SA 4.0) and the Prusa CORE One CAD (Prusa OCL, no selling) as *open designs*. Their firmware still counts if it is GPL.

## Route 2: kit to build the open tool

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| LDO Voron 2.4 R2 kit (Rev D / D+), 300/350 | LDO Motors (sold via resellers) | https://west3d.com (LDO V2.4 kit page); https://www.fabreeko.com/products/ldo-voron-v2-4-kit | West3D: USD 1,893.00 (reg. 2,111.00) (snippet) [V-reseller]. Fabreeko: USD 1,399.99, with 350/300 pre-orders "expected early January" (snippet). MatterHackers: USD 2,139.00 list with add-ons, "Currently Unavailable". 123-3D UK 350: GBP 1,134.00, sold out. All read 2026-12-12 | Voron 2.4 GPL-3.0 [V] | Klipper (GPL-3.0); user installs it on a Pi/SBC and the MCUs | yes: kit is built from the Voron BOM and runs mainline Klipper | 300 or 350 size; printed parts **NOT included** (Dremc AU states this; MatterHackers sells parts +USD 159–530) [I]; Rev D+ adds pre-terminated wiring and a toolhead PCB [I] | **equal**: this *is* the reference. Assembly time not stated on pages read; All3DP calls it "quite challenging to build" [I] |
| LDO Voron Trident R2 kit (Rev D/D+), 250/300/350 | LDO Motors | https://store.ldomotion.com/products/voron-trident-s1-diy-3d-printer-kit ; https://west3d.com/products/ldo-trident-kit | shop3duniverse: USD 1,224.99 incl. shipping (snippet) [I]. LDO store: price not shown (fetch 429). 2026-12-12 | Voron Trident GPL-3.0 (LICENSE file) [V] | Klipper (GPL-3.0) | yes | 250/300/350; pre-cut and pre-terminated wiring, toolhead PCB, touchscreen, lighting (snippet) [V] | **near**: same CoreXY motion system, enclosure and Klipper. The fixed gantry with a 3-Z moving bed is simpler to build and slightly cheaper. The 2.4's flying gantry keeps the bed stationary, which helps with heavy parts |
| Formbot Voron 2.4 R2 "Pro" 350 kit / Formbot Trident R1 Pro | Formbot (Vivedino) | https://www.formbot3d.com (official page not read) | **price not shown** (official page not read). Forum anecdotes: Trident "USD 859" and "USD 750–800 for 350", undated [I] | GPL-3.0 (Voron) | Klipper (GPL-3.0) | yes | "Pro" 2.4 350 includes Tap, Nevermore, toolhead PCBs and a 5" HDMI screen (forum build log) [I]; Formbot kits exclude printed parts [I] | **equal** (2.4 Pro) or **near** (Trident). Lower cost than LDO; forum reports mention missing parts and QC variance [I] |
| SIBOOR Voron 2.4 R2 kit, 350 | SIBOOR | Tokopedia reseller listing (official siboor store page not found) | IDR 25,917,000 (~USD 1,600 [D]), configuration unclear [I], 2026-12-12 | GPL-3.0 (Voron) | Klipper (GPL-3.0) | yes | 350x350x350 (listing title) [I]; Stealthburner; ABS printed parts optional [I] | **equal**, but the price and contents need confirming with the official store |

Others named but not priced on 2026-12-12: Fysetc (sells Voron 2.4 CNC aluminium parts at MatterHackers [I]), Magic Phoenix MPX (comprehensive 2.4 350 kit with CANbus + Tap per forum build log [I]), and Layerguru EU Trident kit EUR 1,245–1,345 [V-reseller, snippet].

## Route 3: pre-assembled open tool

| product | maker | url | price (currency, date) | design licence | firmware (licence) | open-flashable | key specs [V] | vs reference |
|---|---|---|---|---|---|---|---|---|
| Fully Assembled & Configured Voron 2.4 R2 350 | voronkits.com (US reseller/builder) | https://voronkits.com/products/fully-assembled-configured-voron-2-4-r2-3d-printer-continental-usa-delivery-only | USD 2,800.00 (other colours USD 2,500), snippet; direct fetch returned an empty page. 2026-12-12 [I] | GPL-3.0 (Voron) | Klipper (GPL-3.0) | yes: a stock Voron with stock Klipper | 350x350x350; "4-12 weeks" build lead time; continental-USA delivery only (snippet) | **equal**: the reference, built by someone else. Kit source (LDO/Formbot) not confirmed |
| Voron 2.4r2, Fully Assembled and Locally Delivered | Fitzprints | https://fitzprints.co/products/voron-2-4r2 | USD 2,290.00 regular; **sold out**; "can not be shipped at present" (snippet). 2026-12-12 [I] | GPL-3.0 | Klipper (GPL-3.0) | yes | local delivery only; specs not read | **equal**, but currently unavailable |
| Voron Trident kit + build service ("fully built, tested and tuned") | Layerguru (EU) | https://layerguru.com (product URL returned 404 on fetch) | kit EUR 1,245–1,345; build service priced separately, **price not shown**. 2026-12-12 (snippet) | GPL-3.0 | Klipper (GPL-3.0) | yes | includes Stealthburner + Nevermore (title) | **near** (Trident) |
| MatterHackers "fully assembled Voron 2.4 R2 from LDO kit" | MatterHackers | https://www.matterhackers.com/store/l/voron-design-corexy-fdm-3d-printer | **price not shown**; only an image caption was found, and it is unclear whether this is sold as an assembled unit [I] | GPL-3.0 | Klipper | yes | — | **equal** if offered; unconfirmed |

Caution: voronldo.com / voron.cn advertise an "assembled Voron 2.4 R2 350, factory direct" at USD 866. This is far below every other listing, the "LDO" naming is unverified, and it may not be affiliated with LDO Motors. **Excluded** pending verification.

## Commercial checklist (routes 4 and 5)

Ruling D-prj-6 (Dustin, 2026-12-12): we keep no details or simulations of non-open-source products. A commercial
product is recorded only as a checklist of the open reference tools it meets the standard of: yes, unclear (not
checked) or no. Commercial routes only fill gaps, so little effort goes into them. Products that meet no open
reference were dropped. The rows are seeded from `maker_projects/_tool_options.py` (COMMERCIAL).

| product | maker | url | price (read 2026-12-12) | route | open firmware | meets the standard of |
|---|---|---|---|---|---|---|
| Sovol SV08 | Sovol | https://www.sovol3d.com/products/sovol-sv08-3d-printer | USD 529.0 | open-flashable | yes | voron-2.4-350-fdm: unclear |
| QIDI Max4 | QIDI Tech | https://qidi3d.com/products/max4 | USD 1049.0 | open-flashable | partial | voron-2.4-350-fdm: yes |
| Bambu Lab X1 Carbon | Bambu Lab | https://bambulab.com/en/x1 | USD 1199.0 | closed-superset | partial | voron-0.2-fdm: yes, voron-2.4-350-fdm: no |

## Gaps

1. **Official kit prices** for Formbot, SIBOOR, Fysetc and Magic Phoenix were not read: the vendor sites were not reached or not found. Only reseller and forum figures exist.
2. **Assembly time** is not stated by any Voron kit vendor read. SV08 is about 1 h (vendor) and the Prusa kit "a full weekend" (vendor). A Voron 2.4 build time needs a source (community figures are commonly quoted, but none were read here).
3. **Pre-assembled route is thin.** Builders are small US/EU shops, and stock and lead times are unverified. voronkits.com details came only from a snippet.
4. **Voron 2.4 350 reference specs** (exact Z, speed/accel, temperatures) depend on the build and were not taken from a Voron page. Comparisons are qualitative [D].
6. **QIDI Max4**: speed and acceleration were not found. Whether the full firmware (screen and MCU) is buildable from source is not verified, and no mechanical CAD was found.
7. **Creality K2 Plus**, a 350-class enclosed Klipper machine, was not evaluated. A Creality source-code page exists (creality.com/download/source-code) but was not read.
8. **Rat Rig licence**: CC BY-NC-SA was seen only via search summaries of ratrig.com, because ratrig.com DNS failed. Re-check before ruling.
9. Prices are sale prices, read on 2026-12-12 without shipping or VAT normalisation.
