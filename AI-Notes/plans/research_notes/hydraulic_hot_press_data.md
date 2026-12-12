# Hydraulic hot press data: hand and electric drives, platens, safety

Compiled 2026-12-11 for the parametric binderless-panel hot press family (200x200 mm coupon press up to 1x1 m at 2-8 MPa).
Labels: [Datasheet] = manufacturer or distributor spec. [Standard-summary] = a standard's rule as restated by a vendor or regulator; we did not read the standard text. [Paper] = peer-reviewed paper or patent. [Open design] = openly licensed design. [Estimate] = our own calculation from cited inputs. Do not cite these as sources.
"acc. 2026" = live web page read in 2026 with no publication year. Unit conversions are ours: 1 in3 = 16.387 cm3, 1 lbf = 4.448 N, 1 psi = 0.06895 bar.

## 1. Hand pumps and bottle jacks

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Enerpac P142 max pressure | 700 (10,000 psi) | bar | 2-speed; 1st stage to 200 psi (13.8 bar) | https://www.enerpac.com/en-us/lightweight-hand-pumps/hand-pump-two-speed/P142 | acc. 2026 | [Datasheet] |
| P142 displacement per stroke, 1st / 2nd stage | 0.221 / 0.055 in3 = 3.62 / 0.90 | cm3 | piston stroke 0.5 in | same | acc. 2026 | [Datasheet] |
| P142 max handle effort | 78 lbf = 347 | N | at rated pressure | same | acc. 2026 | [Datasheet] |
| P142 usable oil | 327 (20 in3) | cm3 | | same | acc. 2026 | [Datasheet] |
| Enerpac P392 displacement per stroke, 1st / 2nd stage | 0.687 / 0.151 in3 = 11.26 / 2.47 | cm3 | 1st stage to 200 psi; 2nd stage to 10,000 psi; piston stroke 1 in | https://www.enerpac.com/en-us/lightweight-hand-pumps/hand-pump-two-speed/P392 | acc. 2026 | [Datasheet] |
| P392 max handle effort | 93 lbf = 414 | N | at 700 bar | same | acc. 2026 | [Datasheet] |
| P392 usable oil / weight | 901 (55 in3) / 4.1 | cm3 / kg | | same | acc. 2026 | [Datasheet] |
| Enerpac P802 displacement per stroke, 1st / 2nd stage | 2.4 / 0.151 in3 = 39.3 / 2.47 | cm3 | 1st stage to 400 psi (27.6 bar) | https://www.enerpac.com/en-us/lightweight-hand-pumps/hand-pump-two-speed/P802 | acc. 2026 | [Datasheet] |
| P802 max handle effort / usable oil | 95 lbf = 423 / 2540 (155 in3) | N / cm3 | | same | acc. 2026 | [Datasheet] |
| Enerpac P-series displacement range across models | 0.90-2.47 | cm3/stroke (HP stage) | catalogue range | https://pdf.directindustry.com/pdf/enerpac/p-series-hydraulic-lightweight-hand-pumps/14336-255447.html | n.d. | [Datasheet] (from search snippet; page returned 403) |
| Holmatro PA 18 H 2 working pressure | 720 | bar | | https://www.holmatro.com/hydraulic-solutions/hand-pump-pa-18-h-2/ | acc. 2026 | [Datasheet] |
| PA 18 H 2 1st stage | 0-45 bar, 42.8 | cm3/stroke | | same | acc. 2026 | [Datasheet] |
| PA 18 H 2 2nd stage | 45-720 bar, 3.1 | cm3/stroke | | same | acc. 2026 | [Datasheet] |
| PA 18 H 2 max operating force | 35 kgf = 343 | N | | same | acc. 2026 | [Datasheet] |
| PA 18 H 2 tank total / usable | 1990 / 1800 | cm3 | weight 7.6 kg | same | acc. 2026 | [Datasheet] |
| Power Team (SPX) P59 displacement | 0.16 / 0.662 in3 = 2.6 / 10.8 | cm3/stroke | 2-speed, 10,000 psi, 55 in3 tank; HP/LP order inferred | https://www.mile-x.com/products/power-team-p59-pump-hand-2-speed-16-662-cu-in-stroke | acc. 2026 | [Datasheet] (distributor title only) |
| Power Team P59F handle effort | 120 lbf = 534 | N | 0.130-0.550 in3/stroke | https://www.mile-x.com/power-team-p59f-pump-hand-2-speed-130-550-cu-in-stroke | acc. 2026 | [Datasheet] (distributor) |
| Enerpac GBJ020 bottle jack | 20 t; stroke 150 mm; closed height 234 mm; screw extension 75 mm; saddle dia. 61 mm; 10.6 kg | various | | https://uk.rs-online.com/web/p/bottle-jacks/1222294 | acc. 2026 | [Datasheet] (distributor) |
| Power Team 9020A low-profile jack handle effort | 70 (ambiguous column) | lbf | 12/20/30 t family; unclear which model | https://equipment.metrohydraulic.com/printitem/jacks-spx-power-team/low-profile-bottle-jacks-12-20-and-30-ton-capacity/9020a | acc. 2026 | [Datasheet] (unverified row) |

Derived numbers [Estimate]:
- Handle effort at rated pressure is 343-534 N across Enerpac, Holmatro and Power Team, 1.7 to 2.7 times our 200 N bar. If handle force scales linearly with pressure (lever pump, fixed handle length), a 200 N limit caps hand-pump pressure at about 340 bar (P392), 400 bar (P142) or 420 bar (Holmatro PA 18). Either rate hand-drive variants at that pressure with a larger cylinder bore, or accept a short over-bar peak and flag it.
- Stroke count. The 1x1 m press with 4 x 133 cm2 (532 cm2) cylinders needs about 1060 cm3 of oil for 20 mm of compaction at high pressure. That is about 430 HP-stage strokes of a P392 (2.47 cm3) or 340 of a Holmatro (3.1 cm3). A hand drive above about 0.25 m2 is not practical without a large-displacement pump or a low-pressure fast-close stage. The 200x200 press with an RC-256 (33.2 cm2) needs about 27 HP strokes for the same 20 mm.

## 2. Cylinders (single and double acting), side load, tilt saddles

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Enerpac RC-256 effective area | 33.2 (5.16 in2) | cm2 | 25 t class, 232 kN at 700 bar | https://uk.rs-online.com/web/p/high-pressure-hydraulic-cylinders/7502714 | acc. 2026 | [Datasheet] |
| RC-256 stroke / oil volume | 158 / 525 | mm / cm3 | spring return, single acting | same | acc. 2026 | [Datasheet] |
| RC-506 effective area / stroke | 71.2 / 159 | cm2 / mm | 50 t class (55.2 t at 700 bar) | https://uk.rs-online.com/web/p/high-pressure-hydraulic-cylinders/1222306 | acc. 2026 | [Datasheet] |
| RR-1006 (double acting) push / pull area | 20.65 / 9.6 in2 = 133.2 / 61.9 | cm2 | 100 t class (103.2 t at 700 bar), stroke 6.63 in = 168 mm | https://www.mrosupply.com/products/96765892/as-markdown/ | acc. 2026 | [Datasheet] |
| RR-1006 oil volume, push / pull | 136.93 / 63 in3 = 2244 / 1032 | cm3 | | https://www.motion.com/products/sku/00902852 | acc. 2026 | [Datasheet] |
| Force-area rule | F[kN] = 0.07 x A[cm2] | | at 700 bar | | | [Estimate] |
| Off-centre load guidance (RC) | qualitative: "Off-center loads produce considerable strain on cylinders and plungers"; spread the load over the whole saddle | | | https://manualmachine.com/enerpac/rc/1475351-user-manual | n.d. | [Datasheet] |
| Side-load causes (CUSP manual) | eccentric load, horizontal load, shifting CoG, misalignment, unsynchronised lifting, unstable base; "minimize or eliminate" | | | https://literature.enerpac.com/pdf/L4215_b_EN.pdf | 2018 (Rev B 07/18) | [Datasheet] |
| CUSP tilting plunger max angle | 2-4 | deg | | same | 2018 | [Datasheet] |
| Enerpac RAC aluminium cylinder side-load resistance | up to 5 | % of capacity | | https://www.transcat.com/media/pdf/enerpac-RAC-series-datasheet.pdf | n.d. | [Datasheet] (search snippet; 403 on fetch) |
| Enerpac lock-nut cylinders (LPL type) side-load resistance | 5-10 (one listing: up to 10, with integral 5 deg tilt saddle) | % of capacity | | search snippet, Enerpac lock-nut listings | n.d. | [Datasheet] (unverified page) |
| CATS tilt saddles (bolt-on) | 5 | deg tilt | CATS52 for 25-30 t RC and 30 t RR; CATS100 for RC50-100 and RR50-75 | https://enerpac.com/en-us/saddles/tilt-saddle/CATS52 ; https://www.hanessupply.com/enerpac-cats100 | acc. 2026 | [Datasheet] |
| CATS vs older CAT/CATG | up to 41 | % lower collapsed height | | https://www.enerpac.com/en-au/news/new-product/new-cats-tilt-saddles-extend-the-life-and-use-of-enerpac-cylinders | acc. 2026 | [Datasheet] |
| "Never use a cylinder as a shim or spacer" | rule | | Implies stop bars must carry over-closure, not a bottomed cylinder | https://literature.enerpac.com/pdf/L4215_b_EN.pdf | 2018 | [Datasheet] |

Derived side-load check [Estimate]: the RC (general-purpose) series has no published number. Use 5 % of rated capacity as the conservative bar (RAC value). For a platen with load F at eccentricity e, the guided platen must carry the moment F*e. Treat any unguided cylinder with a lateral reaction above 0.05 x rated capacity as a fault. Platen tilt follows from the frame/guide stiffness, not from the cylinder.

## 3. Electric pumps and power packs

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Enerpac PU (PUJ-14xx) economy pump flow | 3.31 at 13 bar; 0.33 at 700 bar (200 / 20 in3/min) | L/min | 2-speed, 0.5 hp (0.37 kW) universal motor, intermittent duty | https://www.manualsdir.com/manuals/558457/enerpac-pu-series.html?page=2 | n.d. | [Datasheet] |
| PUJ reservoir | 1.9-3.8 (116-231 in3) | L | by suffix | https://www.applied.com/c-enerpac-puj1401e/p/100189656 | acc. 2026 | [Datasheet] |
| ZE3 (1.0 hp / 0.75 kW, 1750 rpm) flow, two-stage | 450 @100 psi; 385 @700 psi; 42 @5000 psi; 40 @10,000 psi (= 7.4 / 6.3 / 0.69 / 0.66 L/min) | in3/min | 60 Hz; 50 Hz flow is about 5/6 of these | https://www.transcat.ca/media/pdf/enerpac-ZE-series-datasheet.pdf | c.2012 (PDF metadata) | [Datasheet] |
| ZE3 single-stage | 43 / 43 / 42 / 40 | in3/min | same pressures | same | c.2012 | [Datasheet] |
| ZE4 (1.5 hp / 1.12 kW) two-stage | 650 / 600 / 62 / 60 | in3/min | same | same | c.2012 | [Datasheet] |
| ZE5 (3.0 hp / 2.24 kW) two-stage | 850 / 825 / 123 / 120 | in3/min | same | same | c.2012 | [Datasheet] |
| ZE6 (7.5 hp / 5.6 kW, 3450 rpm) two-stage | 900 / 890 / 210 / 200 (200 in3/min = 3.3 L/min) | in3/min | same | same | c.2012 | [Datasheet] |
| ZE metric flow at 700 bar (50 Hz) | ZE3 0.55, ZE4 0.82, ZE5 1.64, ZE6 2.73 | L/min | | https://assets.partbase.com/supplier-docs/enerpac/ZE-Series_Electric_Pumps_EN-GB.pdf | n.d. | [Datasheet] (search snippet) |
| ZE relief valve adjustment range | 1000-10,000 (69-700 bar) | psi | user-adjustable on all VM/VE valves | https://www.transcat.ca/media/pdf/enerpac-ZE-series-datasheet.pdf | c.2012 | [Datasheet] |
| ZE reservoir / sound | 1-10 gal (4-40 L) / 75-80 dBA | | | same | c.2012 | [Datasheet] |
| ZE load holding | pilot-operated check valve on VM valves (not VM32) gives hydraulic locking until the valve is shifted to retract; VE32D is "for use when load holding is not required" | | | same | c.2012 | [Datasheet] |
| ZE pressure switch ZPS-E3 | 500-10,000 psi adjustable; repeatability +/-2 %; deadband 115-550 psi (8-38 bar) | | controls pump (auto re-start on decay) | same | c.2012 | [Datasheet] |
| ZE pressure transducer ZPT-U4 | 50-10,000 psi; repeatability +/-0.5 %; deadband 50 psi (3.4 bar); "set pressure" turns the motor off (or valve to neutral on VE33/VE43) | | | same | c.2012 | [Datasheet] |
| ZE heat exchanger | holds oil at 130 F (54 C) at 70 F ambient; 900 Btu/h (264 W) at 5 GPM | | | same | c.2012 | [Datasheet] |
| ZE duty cycle | not published | | | | | gap |
| Relief valve re-seat (hysteresis) | 70-80 | % of set pressure | Danfoss relief valves | https://assets.danfoss.com/documents/587839/BC332375370104en-000204.pdf | n.d. | [Datasheet] |

Derived [Estimate]: closing speed is pump flow divided by total piston area. For the 1x1 m press (532 cm2): ZE3 two-stage fast approach about 7.4 L/min gives 14 mm/min, and at 700 bar 0.66 L/min gives 1.2 mm/min. ZE6 gives about 17 and 6.2 mm/min. For the 200x200 press with an RC-256: PUJ gives about 1000 mm/min low-pressure and 100 mm/min at 700 bar. Auto-hold can be done two ways. One is a pressure switch with deadband: the pump restarts when pressure drops 8-38 bar, so the hold band is set by the deadband. The other is a pilot-operated check valve plus transducer.

## 4. Hydraulic safety, seals, oil, heat shielding

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Relief valve setting rule | never above the lowest-rated component (pump or cylinder) | | | https://literature.enerpac.com/pdf/L4215_b_EN.pdf | 2018 | [Datasheet] |
| Enerpac pump safety relief | opens above 10,150 psi (700 bar) | | | same | 2018 | [Datasheet] |
| Relief practice (secondary) | set between working pressure + surge margin and the proof pressure of the weakest part (example 2000-3000 psi for 1800 psi working) | | not a standard | https://industrialmonitordirect.com/blogs/knowledgebase/hydraulic-prv-selection-setting-relief-valves-below-component-proof-pressure | acc. 2026 | [Estimate] (secondary web source) |
| Overpressure past relief cracking | at most 10 | % above cracking | for protecting pressure equipment, per ISO 4126-1 / PED 2014/68/EU | https://manualedistruzioni.it/argo-hytos/control-unit/sr1a-b2/user-manual/19bm7 | n.d. | [Standard-summary] |
| Crane relief (regulatory analogue) | relief capable of operation at 110 % rated load | | Cal. Title 8 s.4955 | https://dir.ca.gov/title8/4955.html | acc. 2026 | [Standard-summary] |
| Hose burst : working | 4:1 | ratio | "conforms to SAE, DIN and EN regulations" | https://hoses.semperitgroup.com/info-center/technical-information-hydraulic-hoses/ | acc. 2026 | [Standard-summary] |
| SAE 100R1AT / 100R2 example | 11,000 burst vs 2,750 working | psi | 4:1 | https://www.scribd.com/doc/218760206/sae-hoses | n.d. | [Datasheet] (secondary table) |
| Hose assembly rating | limited by its lowest-rated part (hose or fitting) | | SAE J517 scope | https://saemobilus.sae.org/content/j517_202007/ | 2020 | [Standard-summary] |
| Gauge range | full scale about 2x operating; operating at or below 75 % of scale (25-75 % preferred); at or below 50 % with pulsation or high media temperature | | ASME B40.100 as restated | https://blog.ashcroft.com/select-pressure-gauge-range | acc. 2026 | [Standard-summary] |
| Gauge requirement | "Install pressure gauge(s) ... to monitor operating pressure" | | | https://literature.enerpac.com/pdf/L4215_b_EN.pdf | 2018 | [Datasheet] |
| Hydraulic equipment and oil temperature limit | 65 (150 F) | C | "do not expose hydraulic equipment to temperatures of 150F [65C] or higher"; "Do not exceed oil temperatures above 150F [65C]"; heat softens packings and weakens hoses | same | 2018 | [Datasheet] |
| Mineral HLP 46 useful range (one product) | -20 / 84 | C | | https://www.irvingoil.com/sites/default/files/2019-04/HYDRAULIC-HP.pdf | 2019 | [Datasheet] |
| HLP vs HVLP typical range | -20..90 / -35..120 | C | vendor claim | https://addinol.de/en/products/industrial-lubricants/hydraulic-oils/hvlp-46/ | acc. 2026 | [Datasheet] |
| NBR (nitrile) seal service range | -34 to 121 | C | general service, most media | https://parker.com/literature/O-Ring%20Division%20Literature/Section%20VII.pdf | n.d. | [Datasheet] |
| FKM seal max (Parker compounds VX165-90, V1289-75) | 204 (400 F) | C | compound-specific; low end -46 to -54 C | https://ph.parker.com/us/17563/en/fluorocarbon-75-durometer-o-ring-extreme-low-high-temperature-vx065-75 ; https://www.nrc.gov/docs/ML1630/ML16302A252.pdf | acc. 2026 | [Datasheet] |
| Cylinder drift mechanism | drift comes mainly from valve spool / rod-seal leakage. A sealed cylinder with plugged ports holds "indefinitely" unless the rod seal leaks. Pilot-operated check valves are the standard lock | | | https://www.powermotiontech.com/hydraulics-at-work/article/21885179/how-to-troubleshoot-hydraulic-cylinder-drift | acc. 2026 | [Datasheet] (trade article) |
| Oil cubical thermal expansion / bulk modulus | 0.00046 /F (0.00083 /K); 3.0e5 psi (2.07 GPa) | | MIL-H-83282; method: dP = alpha * B * dT in a closed volume | https://www.theleeco.com/support-resources/engineering-tools/fluid-mechanics-for-liquids/bulk-modulus/ | acc. 2026 | [Datasheet] |

Derived [Estimate]:
- Trapped-oil thermal pressure: dP/dT = alpha*B, about 1.7 MPa/K (17 bar/K) for a rigid, air-free volume. Real systems with hose compliance and entrained air see much less, so treat it as an upper bound. Practical consequences: oil warming during a hold raises pressure toward relief, and cooling causes pressure decay with no leak at all. With an electric drive, the pressure switch deadband (8-38 bar) covers this. With a hand drive, re-pump on a gauge band. Model pressure decay as leak plus thermal plus mat creep (the mat relaxes under the stop bars).
- Heat shielding requirement: the cylinder, seal and oil side must stay below 65 C (Enerpac) with NBR seals. A 220 C platen needs a delta-T of about 155 K or more across the insulation plus the support steel. With Glastherm HT 250 M (lambda about 0.23 W/mK) at 25 mm, heat flux is about 0.23*155/0.025 = 1.4 kW/m2. A free-convection cylinder face can shed only about 10 W/m2K x 40 K = 0.4 kW/m2, so you still need a ventilated gap or water-cooled bolster plate between the insulation and the cylinder. Check with a two-node thermal model.
- Hydraulic temperature fault bands: oil/equipment above 65 C = warn (Enerpac), oil above 84 C = fault (HLP 46 datasheet), NBR above 121 C = seal fault. FKM (about 204 C max) is the option if seals must sit close to the heat.

## 5. Heated platens and press insulation

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Carver 4386 bench press platens | 2 x 6x6 in steel, 700 W each (= 3.0 W/cm2), to 650 F (343 C) | | | https://somf.engr.tamu.edu/carver-bench-top-standard-heated-presses | acc. 2026 | [Datasheet] (user listing) |
| Carver 4389 (25 t) | 9x9 in steel, 700 W each (= 1.34 W/cm2), to 650 F | | | https://datasheets.globalspec.com/ds/acs-group/model-4389/71fef3d4-0fbc-4c62-bb59-44a64e100e2a | acc. 2026 | [Datasheet] |
| Carver 30-12H | 12x12 in steel, 2600 W each (= 2.8 W/cm2), to 650 F | | | https://una.edu/engineering-industrial-professions/docs/Detailed Specifications - Heated Model press.docx.pdf | acc. 2026 | [Datasheet] (tender spec) |
| Carver aluminium platens | 6x6 in, 66-260 C (150-500 F), thermostatic | | | https://www.fishersci.com/shop/products/fred-s-carver-lab-press-heated-platens-aluminum-2/1387230 | acc. 2026 | [Datasheet] |
| Wabash 12x12 in platen | 2000 W per platen (= 2.15 W/cm2) | | used-machine listing | https://surplusrecord.com/listing/200-ton-wabash-4-post-heated-platen-press-12-stroke-55-x-27-platens-44-x-14-between-posts-27-40-adjustable-daylight-10-hp-1000f-plc-dual-palm-pressure-gauge-731923 | acc. 2026 | [Datasheet] |
| Wabash P3H-15-CLX | 15 in platens, 5 x 1400 W each (7 kW per platen = 4.8 W/cm2) | | | https://nanofab.ku.edu/wabash-press | acc. 2026 | [Datasheet] (user listing) |
| Precious Plastic sheetpress heater sizing | one 300 W cartridge heats a 240x240x10 mm Al plate (= 0.52 W/cm2) | | milled (not rolled) Al; mineral-wool insulation | https://onearmy.github.io/academy/build/sheetpressbuild | acc. 2026 | [Open design] CC BY-SA 4.0 |
| Precious Plastic sheetpress v1 | 1220x1220 mm Al plates, 1x1 m sheet, 15 kW, 400 V/32 A, max 300 C, 4-35 mm sheets, 450 kg | | | https://onearmy.github.io/academy/build/sheetpress | acc. 2026 | [Open design] CC BY-SA 4.0 |
| Sheetpress press force | long-ram bottle jack, minimum 8 t hot press / 3 t cooling press | | equals about 0.08 MPa on 1 m2, 25-100x below our 2-8 MPa | https://onearmy.github.io/academy/build/sheetpressbuild | acc. 2026 | [Open design] |
| Polymech sheetpress cell 650 | 650 mm plate, 15 mm 5083-type Al (listed "5038"), 9 x 300 W cartridges 12x80 mm (2.7 kW = 0.64 W/cm2); warm-up 20 min @220 V, 10 min @400 V | | | https://library.polymech.info/en/library/products/sheetpress/components/sprcb-650-rc2 | acc. 2026 | [Open design] CERN-OHL v2 (variant not stated) |
| Platen material | Carver/Wabash steel platens for high-tonnage hot presses; Al for low-pressure sheetpress / Carver Al option to 260 C | | | above | | [Datasheet] |
| Röchling Glastherm HT 250 M | max continuous 250 C; compressive 600 MPa RT / 445 MPa @200 C (ISO 604); lambda about 0.23 W/mK; density 2.0 g/cm3; CTE 10-15e-6/K | | | https://www.roechling.com/fileadmin/assets/Technical Data Sheet Glastherm® HT 250 M 716640 EN.pdf | 2026 (rel. 30/03/2026) | [Datasheet] |
| Glastherm HT 300 | max 300 C; compressive 330 MPa RT / 280 MPa @200 C | | | https://www.roechling.com/fileadmin/assets/Technical Data Sheet Glastherm® HT 300 716651 EN.pdf | acc. 2026 | [Datasheet] (search snippet) |
| Glastherm HT 200 | max 200 C; compressive 320 / 230 MPa @200 C | | too close to the 220 C platen limit | https://www.roechling.com/fileadmin/assets/57/66/Glastherm® HT 200 – Technical Data Sheet (FR) [716657].pdf | acc. 2026 | [Datasheet] (search snippet) |
| Calcium silicate Promatect-MST | 1000 C class; 750 kg/m3; cold compressive 18 N/mm2 | | no hot strength or creep data | https://www.promat.com/siteassets/industry/downloads/technical-data-sheets-tds/calcium-silicates/eng/promat-promatect-mst-product-data-sheet.pdf | acc. 2026 | [Datasheet] |
| Platen flatness / parallelism | no manufacturer number found. Carver ties parallelism to the tie rods; vendor FAQ claims +/-1 C uniformity and "micron-level" flatness (unverified marketing) | | | https://spectraservices.com/mm5/graphics/00000001/Carver Laboratory Press Catalog.pdf ; https://kinteksolution.com/faqs/what-are-the-important-specifications-for-the-platens-of-a-heated-lab-press | acc. 2026 | gap / [Datasheet]-weak |

Derived [Estimate]: published lab-press heater density is 1.3-4.8 W/cm2 (steel, to 343 C). Open sheetpress designs run 0.5-0.64 W/cm2 (Al, to 300 C, slow warm-up). For 160-220 C use 1.0-1.5 W/cm2: 0.4-0.6 kW for the 200x200 platen and 10-15 kW per 1x1 m platen face. Calcium silicate at 18 MPa cold has only 2.25x margin over 8 MPa panel pressure and no hot-creep data. Use a glass-epoxy/mica press board (Glastherm HT 250 M or HT 300) under the platen, with calcium silicate only at edges or non-load paths.

## 6. Board-press practice: stop bars, degassing, blows

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Binderless kenaf-core board optimum | 180 C, 5.3 MPa, 10 min; 5 mm board | | Okuda and Sato, via review | https://bioresources.cnr.ncsu.edu/wp-content/uploads/2016/06/BioRes_11_2_REVIEW_5600_Tajuddin_AI_Review_Natural_Fibers_Binderless_Boards_8077.pdf | 2016 | [Paper] |
| Kenaf powder binderless boards tested | 140-200 C; 2, 5, 10 min | | | https://jwoodscience.springeropen.com/counter/pdf/10.1007/s10086-005-0770-3.pdf | 2005-06 | [Paper] |
| Multi-step pressing to avoid blistering | 3-step schedule used because of high mat moisture | | kenaf + furfural | J. Wood Sci. kenaf papers (above set) | 2003-05 | [Paper] |
| Steam release time (steam-injection press) | about 30 | s | delamination occurs when internal pressure exceeds IB at unloading; vacuum recommended | https://jwoodscience.springeropen.com/counter/pdf/10.1007/s10086-002-0485-7.pdf | 2002-03 | [Paper] |
| Conventional press opening | slow, about 5-10 s, plus a degassing step (platens loosened slightly) to avoid blisters | | particleboard | https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6849322 | 2005 (US6849322) | [Paper] (patent) |
| Internal steam pressure vs panel size | peak steam pressure changes up to 3.5x between 56 cm and 86 cm square panels; mid-cycle "burp" studied | | particleboard | https://research.fs.usda.gov/treesearch/33268 (Cai et al., For. Prod. J. 59(4):40-44) | 2009 | [Paper] |
| Degassing step level as schedule variable | studied for MDF | | | https://mdpi.com/1996-1944/15/4/1413 | 2022 | [Paper] |
| Distance (thickness) bars | hard stop for the platens; fix thickness, so density = mat mass / volume; include bar thermal expansion in the thickness tolerance | | vendor FAQ | https://kinteksolution.com/faqs/why-is-the-use-of-specific-thickness-distance-bars-necessary-during-the-hot-pressing-process-of-wood-fiber-boards | acc. 2026 | [Datasheet]-weak |
| Spacer structure in heating-platen press | spacers determine pressed thickness | | | https://patents.google.com/patent/US3635626A/en | 1972 | [Paper] (patent) |

Derived [Estimate]. Opening sequence: (1) hold on the stop bars; (2) drop to a low "breathing" pressure, or crack the platens about 0.5-1 mm, for 30-120 s so steam vents through the edges; (3) open slowly over 5-10 s or more. Steam pressure scales with panel size (3.5x from 56 to 86 cm), so the 1x1 m press needs a longer degas than the coupon press. Use edge vent channels or screens. Stop-bar over-closure check: steel bars at 220 C grow about 12e-6 x 200 K = 0.24 % (0.024 mm on a 10 mm bar). Bar bearing area must carry the full ram force at final pressure, because the mat no longer carries it once it is on the bars.

## 7. Frames and open designs

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| Press bed deflection, field norm | 0.0018 in/ft = 0.15 | mm/m | load over 2/3 of bed | https://www.thefabricator.com/thefabricator/article/bending/press-selection-sorting-it-out---part-iv | n.d. | [Datasheet] (trade article) |
| Bed deflection, newer norm | 0.001 in/ft = 0.083 | mm/m | | same | n.d. | [Datasheet] (trade article) |
| Bed warp still acceptable in precision press | about 0.1 | mm | 780 mm bed | https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4255113 | 1981 (US4255113) | [Paper] (patent) |
| Column deflection, conventional vs stiff frame | 0.15 vs 0.02 | mm | 200 t | https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4794781 | 1989 (US4794781) | [Paper] (patent) |
| Frame types | multi-frame / side-slab = high stiffness, better off-centre capacity; 4-post parallelism held by guiding (Beckwood active leveling under off-centre load) | | | https://beckwoodpress.com/product-lines/custom/4-post/ | acc. 2026 | [Datasheet] |
| OSE CEB press | CC BY-SA 4.0 (wiki footer) + GPLv3 (controller/software); 2400 psi (165 bar) system | | commercial + derivatives OK | https://wiki.opensourceecology.org/wiki/CEB_Press | acc. 2026 | [Open design] |
| OSE Press Forge | wiki footer is CC BY-SA 4.0 "unless otherwise noted"; no page-specific statement checked | | licence of CAD files unverified | https://wiki.opensourceecology.org/wiki/Press_Forge | acc. 2026 | [Open design] (flag) |
| Precious Plastic machines incl. sheetpress | CC BY-SA 4.0 (Stichting One Army); Academy site code GPL-3.0 | | | https://www.wikipedia.org/wiki/Precious_Plastic ; https://www.preciousplastic.com/about/open-source | acc. 2026 | [Open design] |
| Polymech sheetpress cell | CERN-OHL v2 | | third-party derivative | https://library.polymech.info/en/library/products/sheetpress/components/sprcb-650-rc2 | acc. 2026 | [Open design] |

No open design was found for a 2-8 MPa hot board press. Precious Plastic and Polymech press at about 0.1 MPa (plastic sheet). OSE CEB is a soil-block press at 165 bar with a different geometry. None is structurally reusable for our frames, only for heater and controls patterns.

## 8. Hand-force limits

| item | value | unit | conditions | source (URL) | year | label |
|---|---|---|---|---|---|---|
| 1-hand pull, "green" (protects 80 %+ of workforce) | 38-44 lbf = 169-196 | N | hand height 32-48 in (0.81-1.22 m); objective spine/shoulder limits | https://dam.assets.ohio.gov/image/upload/info.bwc.ohio.gov/forms/PushPullGuidelines.pdf (Weston et al., Ohio State SRI) | n.d. (>=2016) | [Paper] (guideline) |
| 1-hand pull, "red" (protects <50 %) | 47-54 lbf = 209-240 | N | same | same | | [Paper] |
| 2-hand push, green | 48-68 lbf = 214-302 | N | 32-48 in | same | | [Paper] |
| 2-hand pull, green | 41-73 lbf = 182-325 | N | 32-48 in | same | | [Paper] |
| Snook and Ciriello (1991) limits | up to 30 % too high, per the above study | | | same | | [Paper] |
| Valve lever typical operator force | 150 lbf = 670 | N | MSS SP-91 assumption (single effort, not repetitive) | https://webstore.ansi.org/preview-pages/MSS/preview_MSS+SP-91-2009.pdf | 2009 | [Standard-summary] |

Derived [Estimate]: 200 N sits at the top of the 1-hand pull green band (169-196 N) and inside the 2-hand push green band (214-302 N). Keep 200 N for a two-hand vertical pump stroke and use about 170 N if the design allows one-handed pumping. Every commercial 700 bar hand pump exceeds this at rated pressure (343-534 N). Size hand-drive variants by limiting pressure or by a longer handle, and take the stroke-count cost.

## Gaps not filled
- Numeric side-load limit for Enerpac RC (general purpose) cylinders. Only RAC (5 %) and lock-nut (5-10 %) are published. Pages for Larzep and Power Team cylinders were not checked.
- Hand-pump handle length and pump-handle (lever) ergonomic limits specific to repetitive pumping. The available data is whole-body push/pull; MIL-STD-1472 lever tables were not reached.
- Bottle jack handle effort at rated load: no confirmed figure (Power Team 9020A row ambiguous).
- Electric pump duty cycle (ZE has none published; PU says only "intermittent").
- Normative text of ISO 18752 / EN 853 / SAE J517 for 4:1, ISO 4413 for relief-valve margin, and ASME B40.100 for the 75 % gauge rule. All are vendor restatements.
- Platen flatness, parallelism and temperature-uniformity numbers from Carver, Wabash, Collin, Gibitre or Fontijne: none published openly.
- Platen thickness for steel lab platens; water-cooling channel specs (cooling rate, flow) not found.
- Quantitative degas schedule (pressure level, kPa internal steam) for binderless boards at 160-220 C. The Cai et al. 2009 full text was not read.
- Frame fatigue data (S-N for press frames, cycles per lifetime) not researched.
- Calcium silicate hot compressive strength and creep at 200 C.
- Power Team P59 handle effort (only P59F) and the official datasheet; the Holmatro year of issue.
