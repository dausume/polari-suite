# Equipment and costs for a community-scale (microfactory) binderless plant-fibre board line

Scope: equipment map for capability levels L0–L6 (L1 random fibre board, L2 oriented fibre, L3 cross-laminated, L4 hardwood-veneer faced, L5 mineral-reinforced, L6 functionally graded). Researched 2026-12-10 with a limited budget (~17 search/fetch calls). Prices are asking prices from listings seen on that date unless marked otherwise. Anything marked **[estimate]** or **[inference]** is my own reasoning, not from a source.

Licence test (Dustin's rule): open source AND commercial use allowed AND derivatives allowed (MIT/BSD/Apache/MPL/LGPL/GPL/CC0/CC BY/CC BY-SA/CERN-OHL-S/W/P). NC or ND = not acceptable. No stated licence = not usable.

---

## Q1. Open-source designs for each equipment class (repo/URL, licence, maturity, capacity)

### Takeaway
Only one relevant design is mature, documented, and clearly licensed for commercial use: the Precious Plastic **Sheetpress** (CC BY-SA 4.0, 1 m × 1 m heated platens, 300 °C). It is built for melting plastic at low pressure and is far short of the 2–5 MPa binderless boards need, so it serves as a reference for platen heating and control, not as a board press. Decorticators exist as open designs (OSE wiki CC BY-SA 4.0, unreplicated; DIYHD, licence not confirmed). I found **no** open design for disc refiners, steam-explosion reactors, veneer lathes, or fibre-orientation and mat formers.

### Cited Findings

**Heated press: Precious Plastic Sheetpress (One Army)**
- The download kit disclaimer says the material is open source under **CC BY-SA 4.0** (Creative Commons Attribution-ShareAlike 4.0), licence holder Stichting One Army. Acceptable under the rule, with share-alike obligations on derivatives. — [Precious Plastic licence PDF (polymech mirror)](https://service.polymech.info/api/vfs/get/machines/injection/lever-laser-cut/resources/license.pdf); summarised via search of [preciousplastic.com sheets starter kit](https://preciousplastic.com/starterkits/buy/sheets). The licence PDF found is attached to the injection-machine kit. The Academy sheetpress spec pages state no licence themselves, so confirm the licence file inside the sheetpress download kit before relying on it.
- The One Army community-platform software repo is MIT, but that covers only the code, not the machine designs. — [GitHub ONEARMY/community-platform LICENSE](https://github.com/ONEARMY/community-platform/blob/master/LICENSE)
- Specs: 1000 × 1000 mm finished sheet on 1220 × 1220 mm aluminium plates; max 300 °C; 15 kW, 400 V, 32 A; melt cycles 40 min (6 mm) to 60 min (20 mm); 3 sheets/day at 12 mm standalone, or 10/day with the full system (cooling press + table); max 8 h/day running. — [Precious Plastic Academy, Sheetpress specifications](https://onearmy.github.io/academy/build/sheetpress)
- DIY material cost (NL): about €2,550 for the sheetpress plus about €860 for the cooling press and table. Year not stated (v4 era, c. 2020–2021). — [Academy specs](https://onearmy.github.io/academy/build/sheetpress)
- Ready-built Sheets Starterkit (hot press, cold press, rolling table, 2 moulds, training): **€16,520** ex tax and shipping, shown "sold out" with 8-week dispatch when seen 2026-12. — [preciousplastic.com starterkits/buy/sheets](https://preciousplastic.com/starterkits/buy/sheets)
- Build details: **300 W cartridge heaters** in aluminium blocks under milled aluminium plates. One 300 W element per 240 × 240 mm of 10 mm aluminium plate. Elements are laid out in a 45° array, offset top to bottom, and split over three phases. Each plate has its own PID controller with a K-type thermocouple. Force comes from long-ram **bottle jacks of at least 8 t** (cooling press at least 3 t) acting through die springs; the page warns not to press past full spring compression. Pressure on the sheet is not stated. — [Precious Plastic Academy, Sheetpress build](https://onearmy.github.io/academy/build/sheetpressbuild)
- Community variants exist: Sheetpress v4 Fiction Factory version, and Sheetpress 2.3 (CE certification). Not fetched. — [community.preciousplastic.com sheetpress v4 Fiction Factory](https://community.preciousplastic.com/how-to/sheetpress-v4--fiction-factory-version); [Sheetpress 2.3 CE](https://community.preciousplastic.com/how-to/spr---23)

**Decorticators**
- OSE Hemp Decorticator: blunt crop-roller pairs separate hurd from bast; the page says it can also process jute or kenaf. One version (V.20.01) is at "stage 1 of 5: Design", and "No versions of this product have been replicated yet" (page last edited 15 May 2021). No capacity or cost is given. Wiki content licence is **CC BY-SA 4.0 unless otherwise noted**, which covers the page content, not necessarily separate CAD files. — [OSE wiki Hemp decorticator](https://wiki.opensourceecology.org/wiki/Hemp_decorticator); [V.20.01](https://wiki.opensourceecology.org/wiki/Hemp_decorticator_V.20.01)
- DIY Hemp Decorticator (DIYHD, diyhd.org, linked to OSE France): presented at EIHA 2018 as "open source available", low-cost and low-tech. — [Amadieu, EIHA 2018 slides](https://eiha.org/media/2018/07/Pierre_Amadieu-EIHA_2018.pdf.pagespeed.ce.2pRNYCZ5Qb.pdf). One slide deck mentions "CC-BY-SA 4.0" in connection with OSE France, but it is unclear whether that covers the DIYHD blueprints. **Licence unconfirmed: do not use until verified.** — [Scribd DIYHD deck](https://www.scribd.com/document/685512362/DIYHDat-6th-IHBAAA)
- Hand-powered tabletop hemp break plans (Growing Warriors / Fibershed) are published as "open source plans"; licence not checked. — [Bulk Hemp Warehouse, open-source hemp break](https://bulkhempwarehouse.com/building-a-hand-powered-tabletop-hemp-break)
- Several recent US patents cover decorticators (e.g., US 11186924, US 10837125, US 12163253). Patented, not open. — [USPTO 11186924](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11186924)

**OSE presses (hydraulic)**
- OSE's Liberator CEB (compressed-earth-brick) hydraulic press is released under the "OSE License". An older beta spec page calls it the "OSE-Post Scarcity Economics License", described as "compatible with CC-BY-SA, GPL for hardware". A forum post says CEB documentation is under the GNU FDL and that machines built from the plans may be sold. — [OSE Liberator Beta v1.0 specs](https://wiki.opensourceecology.org/wiki/The_Liberator_Beta_v1.0_Specifications); [OSE CEB press](https://wiki.opensourceecology.org/wiki/CEB_press). The text of the OSE licence was not found, so **commercial use and derivative rights are unconfirmed**. It is a soil-block press, not a heated flat-platen press, but its hydraulic power unit (the OSE Power Cube) and frame are reusable references.
- OSE wiki also lists a "Precious Plastic Manual Plastic Sheet Production System" page. — [OSE wiki](https://wiki.opensourceecology.org/wiki/Precious_Plastic_Manual_Plastic_Sheet_Production_System)

**Steam-explosion reactors**
- No open or DIY steam-explosion reactor found. Reference rig: Aberystwyth University bespoke rig, 30 L vessel (0.2–2 kg biomass), 30 barG, up to 25 runs/day. Commercially manufactured; no price. — [Aberystwyth research equipment](https://research.aber.ac.uk/en/equipments/steam-explosion-rig-bespoke/)
- A vendor page quotes typical steam-explosion conditions of up to 48 bar and 260 °C and stresses rigorous safety protocols. Marketing source. — [Kindle-tech FAQ](https://kindle-tech.com/faqs/what-role-does-a-pilot-scale-high-pressure-reactor-play-in-the-steam-explosion-pretreatment-of-wheat-straw)
- Closest open analogue: Four Thieves Vinegar "microlab" jacketed reactor ($300–500). It is a general low-pressure chemistry reactor and not suitable for steam explosion. — [GitHub FourThievesVinegar/solderless-microlab](https://github.com/FourThievesVinegar/solderless-microlab)

**Veneer lathes / slicers**
- No open-source rotary veneer lathe found. The ACIAR guide on manufacturing rotary veneer from small logs is the best technical reference for small-log spindleless peeling. — [ACIAR guide](https://www.aciar.gov.au/publication/guide-manufacturing-rotary-veneer-and-products-small-logs). Commercial benchmark: Raute spindleless lathe R3. — [Raute R3](https://raute.com/lines-and-machines/machines/veneer-lathes/veneer-lathe-r3)
- A DIY constraint from a maker forum: large rotary lathes use drive centres about 4" across, so cores under about 5" are not practical, and small diameters deflect. — [homemadetools.net veneer mill thread](https://www.homemadetools.net/forum/veneer-mill-video-69307-print)
- Open general lathes exist (OSE Mostly 3D Printed Wood Lathe; Modulathe; Open Lathe on Printables), but none is designed for veneer. — [OSE wiki](https://wiki.opensourceecology.org/wiki/Mostly_3D_Printed_Wood_Lathe); [Hackster Modulathe](https://www.hackster.io/news/looking-for-a-lathe-why-not-give-maxim-kachurovskiy-s-3d-printable-modulathe-a-shot-be68e84cc5d5)

**Shredders / hammer mills**
- Precious Plastic shredder designs are in the same CC BY-SA 4.0 kit family [inference from the licence PDF above; not separately verified]. They are built for plastic, not fibrous stalks.
- No open-licensed biomass hammer-mill design was found in this pass. Commercial benchmarks are in Q4.

### Inferences
- [inference] For L1–L3, only press **controls and heating** have a usable open reference (Sheetpress: 300 W cartridges per 240 × 240 mm, PID per plate, offset heater array). Frame, hydraulics, and platen thickness must be designed from scratch for about 10–50× the Sheetpress pressure.
- [inference] Equipment classes with no open design: disc refiner, steam explosion, classifier/sieve, belt dryer, mat former/orienter, veneer lathe, multi-daylight press. These are candidate Polari-generated designs built from cited numbers, which matches the rule to generate designs from scratch rather than pull third-party files.

### Gaps
- Sheetpress licence: the CC BY-SA 4.0 PDF seen is attached to the injection-machine kit. The sheetpress kit's own licence file was not opened.
- DIYHD licence and the OSE License text: not confirmed.
- No OSHWA-certified decorticator, hammer mill, or refiner was found; the OSHWA registry was not searched directly (call budget).
- Open sieve/classifier, dryer, and fibre-orientation device designs were not searched individually. I found none incidentally.

---

## Q2. Heated press realities: heating, uniformity, force vs area, press costs

### Takeaway
Binderless pressing needs about 2–5 MPa at about 160–220 °C. At 1 m² that is roughly **200–510 tonnes-force**, which is why one large-area press is the cost wall. A new 50 t heated lab press (about 0.15–0.3 m² platens) lists at **$20–45k**. Used heated presses start around $20k, and unheated 50 t frames cost about $3–12k.

### Cited Findings
- Platen heating, electric cartridge: Sheetpress uses 300 W cartridges per 240 × 240 × 10 mm aluminium area (about 5.2 kW/m² of platen per side) and reaches 300 °C. Uniformity comes from many small offset heaters plus PID control per plate. — [Precious Plastic Sheetpress build](https://onearmy.github.io/academy/build/sheetpressbuild)
- Lab press heating density: Dake 50-ton lab press, 600 °F (315 °C) max, 7,200 W per press, **$29,495** (Penn Tool listing, seen 2026). — [Penn Tool Co. Dake 44-251](https://www.penntoolco.com/44-251)
- Used 50 t Wabash with 24" × 18" electric-heated platens at 9,600 W (about 34 kW/m²); price not listed. — [SurplusRecord](https://surplusrecord.com/listing/50-ton-wabash-pc50-2418-4tm-platen-press-24-x-18-electric-heated-9600-watts-553577/)
- New Hidrobrasil 50 t heating lab press, platens to 250 °C: **€44,800 + VAT** (listing seen 2026). — [Machineseeker](https://www.machineseeker.ie/hidrobrasil-laborpresse/i-5710053)
- Used 2011 Advanced Hydraulics 50 t moulding press (Wabash Vantage copy) with 19" × 19" heated platens: **$19,900**. — [Revelation Machinery](https://revelationmachinery.com/product/50-ton-advanced-hydraulics-moulding-press-2011/)
- Unheated 50 t: SAM 50 t hydraulic press £2,849 ex VAT (RS Online); used 50 t Denison $12,500 OBO (eBay). — [RS Online](https://uk.rs-online.com/web/p/machine-presses/2829161); [eBay](https://www.ebay.com/itm/375595771233)
- Industrial plywood multi-daylight presses use **steam** or thermal oil; e.g., a used Yamamoto HE2-500-30W, 30 openings, 500 t, 54" × 108" plates, steam heated, 1991 (price on request). — [SurplusRecord](https://surplusrecord.com/listing/yamamoto-he2-500-30w-multi-opening-plywood-hot-press-30-opening-500-ton-4-7-daylight-54-x-108-x-1-5-press-plates-1991-328486/)
- Binderless conditions in the literature: kenaf-core boards hot pressed at 140–200 °C (Okuda and Sato). — [J Wood Sci, s10086-003-0528-8](https://link.springer.com/doi/10.1007/s10086-003-0528-8); temperature effects for straw binderless boards. — [PMC6471877](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6471877/)
- Thick boards press slowly because heat conducts poorly to the core. — [J Wood Sci s10086-013-1358-y](https://jwoodscience.springeropen.com/counter/pdf/10.1007/s10086-013-1358-y.pdf)

### Inferences
- [calculation] Force = pressure × area; 1 MPa on 1 m² = 1 MN ≈ 102 tf.

  | Platen | at 2 MPa | at 3 MPa | at 5 MPa |
  |---|---|---|---|
  | 100 × 100 mm | 2.0 tf | 3.1 tf | 5.1 tf |
  | 300 × 300 mm | 18 tf | 28 tf | 46 tf |
  | 500 × 500 mm | 51 tf | 76 tf | 127 tf |
  | 1000 × 1000 mm | 204 tf | 306 tf | 510 tf |
  | 1220 × 2440 (4×8 ft) | 607 tf | 911 tf | 1,518 tf |

  So a 20 t press covers about 0.04 m² at 5 MPa, 50 t about 0.1 m², 100 t about 0.2 m², and 200 t about 0.4 m² (about 630 × 630 mm).
- [inference, jack count not confirmed] The Sheetpress (bottle jacks of at least 8 t through die springs on 1 m²) delivers on the order of 0.1–0.5 MPa. That is enough for plastic melt, but about an order of magnitude below binderless needs.
- [estimate] Electric platen heating: 5–35 kW/m² per side is the range seen (Sheetpress to Wabash). At 1 m² × 2 sides that is roughly 10–70 kW installed, feasible on 3-phase. Steam or oil heating suits multi-daylight presses but adds a boiler and pressure-vessel compliance.

### Gaps
- No priced 20 t, 100 t, or 200 t **heated** press listings were collected (call budget). 100–200 t heated lab presses (e.g., Carver/Wabash/PHI) are typically quoted by request. Treat a figure of $40–120k as **[estimate, unsourced]**.
- No measured platen temperature uniformity data (±°C) was found for any DIY design.

---

## Q3. Scalable alternatives to one large-area hydraulic press; what is demonstrated for binderless boards

### Takeaway
For **binderless** boards, demonstrated routes are batch hot pressing (lab, ≤ about 0.5 m²) and **steam-injection pressing** (kenaf core, Japan). Hot-air/hot-steam pre-heating, which cut total press time by 25%, is demonstrated on binderless MDF. Continuous belt/calender, RF/microwave, and multi-daylight pressing are proven for **resin-bonded** panels. I found no binderless demonstration of these, so they remain proposals for this use.

### Cited Findings
- **Steam-injection pressing (binderless, demonstrated):** Xu et al. made binderless kenaf-core particleboard with excellent internal bond (IB) even at low steam pressure (0.6–1.0 MPa), density 0.40–0.70 g/cm³ (another summary gives 200–650 kg/m³). Durability was relatively poor against JIS particleboard requirements. — [J Wood Sci s10086-002-0485-7](https://link.springer.com/article/10.1007/s10086-002-0485-7); [Kyoto Univ repository](https://repository.kulib.kyoto-u.ac.jp/server/api/core/bitstreams/b293c88a-be5f-4c0b-a156-980de73a82fb/content)
- Steam injection degrades hemicellulose, lignin, and cellulose more than conventional hot pressing. — [J Wood Sci s10086-005-0770-3](https://jwoodscience.springeropen.com/counter/pdf/10.1007/s10086-005-0770-3.pdf)
- Binderless MDF from mixed softwood and hardwood fibre by steam-injection pressing had **poor** bonding (Okamoto et al.). Mixed results. — [J Wood Sci s10086-003-0608-9](https://jwoodscience.springeropen.com/counter/pdf/10.1007/s10086-003-0608-9.pdf)
- Steam-injection platen hardware is patented (EP1121235A1). — [Google Patents](https://patents.google.com/patent/EP1121235A1/cs)
- **Hot-air/hot-steam pre-heating (binderless MDF, demonstrated, lab):** improved IB and thickness swelling, and cut total pressing time by 25% when combined with hot pressing. The authors note an integrated pre-press with radio-frequency pre-heating as a further option. — [Euring et al., BioResources 11(3) 6613, 2016](https://bioresources.cnr.ncsu.edu/wp-content/uploads/2016/07/BioRes_11_3_6613_Euring_KK_Prepressing_Preheating_Process_Binderless_MDF_9664.pdf)
- **RF/HF heating (resin-bonded, demonstrated):** an RF-equipped hot press was developed to shorten pressing of thick particleboard; fast internal heating raises vapour pressure and blow-out risk, so air injection was tested. — [J Wood Sci s10086-013-1351-5](https://jwoodscience.springeropen.com/counter/pdf/10.1007/s10086-013-1351-5.pdf). A review says HF can shorten cycles and lower platen temperature, and that HF-pressed fibreboard may have better IB and dimensional stability. — [Forest Products Journal 66(7-8) p419](https://fpj.kglmeridian.com/downloadpdf/view/journals/fpro/66/7-8/article-p419.pdf). HF heating of veneer composites. — [Wei et al., BioResources 9(2) 3304](https://bioresources.cnr.ncsu.edu/BioRes_09/BioRes_09_2_3304_Wei_WDZ_High_Freq_Heating_Veneer_Composites_5286.pdf)
- **Microwave pre-heat (patented, resin-bonded):** microwave applied in the initial compression zone, fibreboard listed among products. — [US 7070676](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7070676)
- **Continuous belt/calender presses (patents, resin-bonded industry):** belt press with steam supply plus hot calendering section for lignocellulosic board — [US 6123884](https://patents.google.com/patent/US6123884). Calender press with heated drum and steel band — [US 4417866A](https://patents.google.com/patent/US4417866A/enExample). Continuous presses need expensive precision roller tables at high pressure and are temperature-limited by roller-table lubricating oil — [EP0741635B1](https://data.epo.org/publication-server/rest/v1.2/patents/EP0741635NWB1/document.pdf)
- **Multi-daylight presses:** standard in plywood. New Chinese 4×8 ft multi-layer presses (e.g., 100–160 t, 1–8 daylights; 500–600 t, 15 layers) are widely listed, prices on request. — [Alibaba 120 t 5-layer](https://hbweichang.en.alibaba.com/product/60450262973-213867747/120T_woodworking_hot_press_machine_5_Layer_hot_press_for_plywood_door.html); [Hanvy 600 t 15-layer 4×8](https://hanvy.en.alibaba.com/product/60619957262-218374918/2019_BY214X8_6A_15_600Ton_4x8ft_size_Siemens_control_system_plywood_hot_press_machine.html)

### Inferences
- [inference] Plywood multi-daylight presses run at about 1 MPa for glued veneer (600 t / 15 openings at 4×8 ft is about 2 MPa max). A multi-opening press multiplies **throughput**, not pressure per opening. A small press with N daylights at about 0.3 × 0.3 m to 0.5 × 0.5 m is the most credible way to scale binderless output without a 500 t frame.
- [proposal] **Step/segmented pressing:** a small high-pressure platen indexed along a long mat (overlapped bites, as in some calibration presses). It has no binderless precedent found and risks seam lines and re-heating of already-pressed zones.
- [proposal] **Steam-injection + platen** in a small press is the best-evidenced way to cut cycle time for binderless boards, but it needs a boiler (0.6–1.0 MPa steam), perforated platens, and pressure-vessel compliance.
- [proposal] Vacuum-bag + heat gives only ≤0.1 MPa, about 20–50× below binderless needs. Useful only for L4 veneer facing of an already-consolidated core (if a bio-adhesive is admitted) or for post-cure.
- [proposal] Calender/roller consolidation suits thin sheets (paper or hardboard-like, ≤3–4 mm). Dwell time at temperature is very short, so binderless self-bonding (which needs minutes at 160–220 °C) is unlikely without steam.

### Gaps
- No binderless trial on a continuous, roller, RF, or microwave press was found; the call budget did not allow a deeper literature sweep.
- No quantitative RF press-time reduction (%) for thick fibreboard was found.

---

## Q4. Cost ranges per capability level (USD, year) and labour/energy per m²

### Takeaway
Few cost points exist at community scale. Hard numbers found: heated 50 t lab press **$20–45k (2026 listings)**; Precious Plastic sheetpress system **€3.4k DIY materials (c. 2021) / €16.5k ready-built (2026)**; small hammer mills **€1.35k used (7.5 kW) to $3.1k new (11 kW)**. The rest of the map is **[estimate]**. No source reported labour or energy per m² for binderless boards.

### Cited Findings
- Hammer mill: used Skjold DM 2.4 V, 7.5 kW, **€1,350** (needs extraction). — [resale.info](https://www.resale.info/en/skjold-dm-2,4-v-hammer-mills/No-165581278). New 11 kW wood crusher/hammer mill rated 1.0 t/h, **$3,100**. — [SurplusRecord](https://surplusrecord.com/listing/wood-crusher-cutler-hammer-mill-11-kw-1-0-ton-hr-new-1189912/). LITech HM 300 7.5 kW (2025), price on request. — [Machineseeker](https://www.machineseeker.ie/litech-hm+300+-+7.5kw/i-5219979). A 5 t/h complete biomass hammer-mill line (2 × 75 kW): **$146,350** ex GST (AU). — [manmonthly.com.au](https://www.manmonthly.com.au/detail/unknown-hammer-mill-1060516)
- Sheetpress energy: 15 kW connected; 3 sheets/day of 1 m² at 12 mm standalone. — [Academy specs](https://onearmy.github.io/academy/build/sheetpress). [calculation, upper bound] 15 kW × 8 h / 3 m² ≈ 40 kWh/m² at full duty; the real figure is lower because thermostats cycle. This is for plastic, not fibre.
- FAO ran a portfolio of small-scale forest industries for developing countries, mainly fibreboard and particleboard, and concluded modern plant design can be scaled down to labour-intensive operations with much smaller capital than pulp and paper. — [FAO n8595e](https://www.fao.org/4/n8595e/n8595e02.htm)
- UNIDO (Chian Yinglin): Chinese small wet-process hardboard plants of about 10 t/day; plants of 5,000 t/yr produced 70% of China's output at the time. — [UNIDO document](https://downloads.unido.org/ot/47/91/4791791/10001-15000_11026E.pdf). UNIDO's guidelines for wood-based panel industries include capital requirements for a minimum-capacity plant; figures were not extracted. — [UNIDO](https://downloads.unido.org/ot/46/89/4689245/00001-10000_06163.pdf)
- Lab binderless boards from kenaf, coconut husk, and bagasse had properties "acceptable and comparatively as good as commercial boards". — [J Tropical Forest Science (FRIM)](https://jtfs.frim.gov.my/jtfs/article/download/520/402/604)

### Inferences: equipment map (L0–L6)
All costs are **[estimate]** unless a source is cited above. They are 2026 USD for new or used community-scale gear, excluding building and permits.

| Level | Added capability | Equipment | Open design? | Est. cost added |
|---|---|---|---|---|
| L0 test/lab | Make 100–300 mm coupons, test | Hammer mill or kitchen-scale mill, sieves (ISO test sieves), drying oven, 20–50 t press + DIY heated platens (cartridge + PID, Sheetpress-style), moisture meter, scale | Platen heating: Sheetpress CC BY-SA 4.0 (reference) | $3–8k DIY; $20–45k with a commercial heated 50 t lab press (cited) |
| L1 random fibre board | 0.3–0.5 m² boards, routine | 7.5–11 kW hammer mill ($1.4–3.1k cited), optional decorticator (OSE CC BY-SA, unreplicated), rotary/vibratory sieve, belt or batch dryer, forming box, 100–200 t press with 0.25–0.4 m² heated platens, cold press, edge saw | Decorticator only | $25–90k |
| L1+ fibre quality | Refined fibre / pre-treatment | Atmospheric disc refiner (used lab Sprout-Bauer class), small steam-explosion or steam-pretreatment vessel (30 L class; pressure-vessel certified) | None | $15–80k (steam vessel compliance dominant) |
| L2 oriented fibre | Aligned mats | Orienting former: vibrating comb/fin plates or electrostatic orienter; carding for long bast | None found | $3–15k (mostly fabrication) |
| L3 cross-laminated | Lay-up of oriented plies, one-shot pressing | Same press; jigs for ply alignment; possibly more daylight | None | $2–10k |
| L4 hardwood veneer faced | Veneer face sheets | Buy veneer (cheapest), or veneer slicer/rotary lathe (used Chinese spindleless 4–8 ft lines exist; ACIAR guide), veneer dryer, flattening | None (ACIAR guide only) | $0 buy-in → $20–60k lathe line |
| L5 mineral-reinforced | Mineral fillers / layers | Powder dosing, ribbon/paddle mixer, dust extraction (ATEX/combustible-dust aware) | None | $5–20k |
| L6 functionally graded | Through-thickness gradients | Multi-hopper metered former (2–3 heads), possibly steam-injection platens to manage core heating, inline thickness/density gauge | None | $20–80k |
| Throughput scaling | m²/day | Multi-daylight version of L1 press (3–5 openings) or steam-injection press | None | $50–250k (new Chinese multi-daylight plywood presses are listed; prices on request) |

- [inference] The **press** is the dominant cost and the main design decision at every level. The suggested microfactory path is a 0.3–0.5 m², 2–5 MPa, multi-opening electric press: 100–200 t frame, cartridge-heated aluminium or steel platens, PID per platen. That avoids the 500 t frame a 1 m² single opening would need.
- [inference] The most expensive regulatory item is steam above 0.05 MPa (boiler + pressure-vessel codes), which affects steam explosion and steam injection.

### Gaps
- No sourced labour-hours or kWh per m² for binderless boards at any scale.
- No priced listings were collected for decorticators, disc refiners, belt dryers, rotary sieves, veneer lathes, or multi-daylight presses. The figures in the table are unsourced estimates and need quotes.
- The UNIDO and FAO small-plant capital-cost tables exist but were not extracted (older, 1970s–80s, USD would need inflation adjustment).
