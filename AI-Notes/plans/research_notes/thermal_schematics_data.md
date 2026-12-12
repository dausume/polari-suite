# Thermal schematics — sourced property data

Research notes for the lumped thermal-network ("thermal schematic") tool. Compiled 2026-12-12. Every number carries a source; "not found" means no acceptable source was located (nothing estimated). Raw source PDFs and extraction scripts: `<scratchpad>/tsc-research/` (scratch, not durable).

Licence tags: **[PD-USG]** / (PD) = US-government work, public domain. **[CC BY]** = Creative Commons Attribution 4.0 (commercial + derivatives allowed). **[MIT]** = MIT open-source licence. **[DS]** = manufacturer / industry datasheet, copyrighted, cited only as a datasheet fact (part number + revision); no text reproduced. No NC/ND sources were used. Values marked *conv* / "my conversion" are exact unit conversions; *eq* = a published fit equation evaluated at the stated temperature.

## 1. Material thermal properties (~20-100 °C)

Conversions used (all from NIST SP 811 (2008), App. B.9, [PD-USG]): 1 Btu_IT/(h·ft·°F) = 1.730 735 W/(m·K); 1 Btu_IT/(lb·°F) = 4186.8 J/(kg·K); 1 /°F = 1.8 /K; 1 lb/in³ = 27 679.9 kg/m³. Values marked *conv* are my arithmetic conversions of the stated source value; values marked *eq* are the source's published fit equation evaluated by me at the stated temperature (script: `tsc-research/scripts/nist.py`).

Source keys:
- **[MH5J]** MIL-HDBK-5J, "Metallic Materials and Elements for Aerospace Vehicle Structures", DoD/FAA, 31 Jan 2003, Distribution A (approved for public release). Copy: https://everyspec.com/MIL-HDBK/MIL-HDBK-0001-0099/MIL_HDBK_5J_139/ — **[PD-USG]**
- **[NIST-CRYO]** NIST Cryogenics Group, "Material Properties" pages (fit equations, data range 4-300 K), https://trc.nist.gov/cryogenics/materials/materialproperties.htm — **[PD-USG]** (NIST web content; equation validity ends at 300 K, so only the 20-27 °C end is covered)
- **[NCSTAR]** Luecke W.E., McCowan C.N., Banovic S.W. et al., "Federal Building and Fire Safety Investigation of the WTC Disaster: Physical Properties of Structural Steels", NIST NCSTAR 1-3E, 2005, ch. 7, https://nvlpubs.nist.gov/nistpubs/Legacy/NCSTAR/ncstar1-3e.pdf — **[PD-USG]**
- **[CDA]** Copper Development Association, "Copper alloy" property pages C11000 / C26000 / C36000, https://alloys.copper.org/alloy/C36000 (etc.), retrieved 2026-12-12 — **[DS]** (industry association data, copyrighted, cited as fact)
- **[CLF304]** Cleveland-Cliffs, "304/304L Stainless Steel Product Data Bulletin", file CLF_ProductData_304-304LSS_052021 (05/2021), p.3-4, https://d1io3yog0oux5.cloudfront.net/_7ce3a04c09e74bf31ff5f89fc888db25/clevelandcliffs/db/1190/10510/file/CLF_ProductData_304-304LSS_052021.pdf — **[DS]**
- **[WH]** USDA Forest Service FPL, "Wood Handbook — Wood as an Engineering Material", FPL-GTR-190 (2010), ch. 4 "Moisture Relations and Physical Properties of Wood" (Glass & Zelinka), pp. 4-10 to 4-15, https://research.fs.usda.gov/treesearch/37428 — **[PD-USG]** (GTR-282 (2021) chapter PDF could not be downloaded; GTR-190 page numbers given)
- **[COOLPROP]** CoolProp 8.1.0 (git 4e19537), Bell I.H. et al., Ind. Eng. Chem. Res. 53(6):2498-2508 (2014), http://www.coolprop.org — **[MIT licence, open source]**. Underlying models per CoolProp's BibTeX keys: Air EOS Lemmon et al. JPCRD 2000, air k and μ Lemmon & Jacobsen IJT 2004; water EOS Wagner & Pruss JPCRD 2002 (IAPWS-95), k Huber et al. JPCRD 2012, μ Huber et al. JPCRD 2009. Values are computed at 101 325 Pa (script `tsc-research/scripts/fluids.py`).

### 1a. Carbon / structural steel (no S355 data found from an acceptable source; AISI 1025 [MH5J] and NIST structural-steel recommendations [NCSTAR] used as stand-ins)

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| k = 30.0 Btu/(h·ft·°F) = **51.9** W/(m·K) *conv* | W/(m·K) | 0 °C (32 °F) | [MH5J] Table 2.2.1.0(b), AISI 1025, p.2-9 [PD-USG] |
| cp = 0.116 Btu/(lb·°F) = **486** J/(kg·K) *conv* | J/(kg·K) | 50-100 °C (122-212 °F) | [MH5J] Table 2.2.1.0(b), p.2-9 [PD-USG] |
| density 0.284 lb/in³ = 7861 kg/m³ *conv* | kg/m³ | RT | [MH5J] Table 2.2.1.0(b) [PD-USG] |
| CTE AISI 1025 | 1/K | — | [MH5J] Fig. 2.2.1.0 gives a curve only; no number read (not estimated) |
| cp(T) = c0 + c1·T + c2·T² + c3·T³, c0 = 51.11, c1 = 2.019, c2 = -3.0135e-3, c3 = 1.829e-6 (T in K, cp in J/(kg·K)); valid 0-650 °C; gives **430** (20 °C), **451** (50 °C), **480** (100 °C) *eq* | J/(kg·K) | 0-650 °C | [NCSTAR] Eq. 7-2, §7.2.1, p.104 (pure-iron data recommended for all structural steels, ±2 % data uncertainty) [PD-USG] |
| mean CTE relative to 20 °C: **7.79e-6** (to 25 °C), **8.01e-6** (to 50 °C), **8.24e-6** (to 75 °C), **8.45e-6** (to 100 °C) | 1/K | 20 °C → T | [NCSTAR] Table 7-1, p.115 [PD-USG]. CAUTION: these pure-iron values are well below the 304/copper-family figures and below commonly quoted steel values; NIST notes (§7.3) that some steels differ; cross-check before use |
| k of structural steel: composition-dependent equation (Eq. 7-14, Mn/P/S/Si/Cu/Ni/Cr in wt %); "no single value for thermal conductivity of A 36"; ±20 % | W/(m·K) | 0-700 °C | [NCSTAR] §7.4, pp.106-109 [PD-USG] |
| max continuous service temperature | °C | — | not found |

### 1b. 6061-T6 aluminium

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| k = **154** (293 K), **155** (300 K) *eq* | W/(m·K) | 20 / 27 °C | [NIST-CRYO] 6061-T6 (UNS A96061), log-polynomial coefficients a-i, fit error 0.5 % [PD-USG] |
| cp = **943** (293 K), **954** (300 K) *eq* | J/(kg·K) | 20 / 27 °C | [NIST-CRYO] 6061-T6, fit error 5 % [PD-USG] |
| CTE (derivative of the published linear-expansion polynomial) = **22.6e-6** *eq* | 1/K | 20-27 °C | [NIST-CRYO] 6061-T6 linear expansion fit (4 % fit error) [PD-USG] |
| density 0.098 lb/in³ = 2713 kg/m³ *conv* | kg/m³ | RT | [MH5J] Table 3.6.2.0(b1), p.3-264 [PD-USG] (C, K, α given only as curves, Fig. 3.6.2.0) |
| max continuous service temperature | °C | — | not found |

### 1c. Copper

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| C11000: k = 226 Btu/(h·ft·°F) = **391** *conv* | W/(m·K) | 20 °C (68 °F) | [CDA] C11000 [DS] |
| C11000: cp = 0.092 Btu/(lb·°F) = **385** *conv* | J/(kg·K) | 20 °C | [CDA] C11000 [DS] |
| C11000: mean CTE 9.4e-6/°F = **16.9e-6** (20-100 °C); 17.3e-6 (20-200 °C); 17.6e-6 (20-300 °C) *conv* | 1/K | ranges stated | [CDA] C11000 [DS] |
| OFHC C10100/C10200 (stand-in): k = **393** (RRR 50), **397** (RRR 100) at 293 K *eq*; cp = **389** *eq*; CTE = **16.6e-6** *eq* | as stated | 20 °C | [NIST-CRYO] OFHC copper, rev. 02/03/2010 [PD-USG] |

### 1d. Brass

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| C36000 (free-cutting): k = 67 Btu/(h·ft·°F) = **116**; cp 0.09 Btu/(lb·°F) = **377**; mean CTE 11.4e-6/°F = **20.5e-6** (20-300 °C) *conv* | W/(m·K); J/(kg·K); 1/K | k, cp at 20 °C; CTE 20-300 °C | [CDA] C36000 [DS] |
| C26000 (cartridge brass): k = 70 → **121**; cp 0.09 → **377**; CTE 11.1e-6/°F → **20.0e-6** (20-300 °C) *conv* | as above | as above | [CDA] C26000 [DS] |
| NIST cryo brass C26000 fit | — | — | valid only 5-110 K, not usable |

### 1e. Grey cast iron

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| k, cp, CTE, service temperature | — | — | **not found** from an acceptable source (MIL-HDBK-5J has no grey iron; foundry datasheets found were login-gated; only MakeItFrom/Matmatch-type databases found, which are not acceptable) |

### 1f. Stainless 304

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| k = 9.4 Btu/(h·ft·°F) = **16.2** W/(m·K) (stated); 21.4 at 500 °C | W/(m·K) | 100 °C | [CLF304] p.3 [DS] |
| k = **15.1** (293 K), **15.3** (300 K) *eq* | W/(m·K) | 20 / 27 °C | [NIST-CRYO] 304 (UNS S30400), fit error 2 % [PD-USG] |
| cp = 0.12 Btu/(lb·°F) = **500** J/(kg·K) (stated) | J/(kg·K) | 0-100 °C | [CLF304] [DS] |
| cp = **471** (293 K), **469** (300 K) *eq* | J/(kg·K) | 20 / 27 °C | [NIST-CRYO] 304, fit error 5 % [PD-USG] |
| mean CTE **16.9e-6** (0-100 °C), 17.3e-6 (0-315 °C), 18.4e-6 (0-538 °C) (stated) | 1/K | ranges | [CLF304] [DS] |
| instantaneous CTE **15.4e-6** *eq* | 1/K | 20 °C | [NIST-CRYO] 304 linear-expansion fit [PD-USG] |
| density 8.03 g/cm³ | — | RT | [CLF304] [DS] |
| max continuous exposure without appreciable scaling **899** (1650 °F); intermittent 816 | °C | air | [CLF304] "Oxidation resistance", p.4 [DS] |

### 1g. Polymers

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| **PLA** k = **0.13** (ASTM C518) | W/(m·K) | not stated | SD3D, "PLA (Polylactic Acid) Technical Data Sheet", 1 p., undated, hosted at https://3dp.seas.harvard.edu/files/2023/01/PLAMDS.pdf [DS] |
| PLA heat capacity **1800** (ASTM E1269) | J/(kg·K) | not stated | same [DS] |
| PLA CTE **41e-6** (ASTM E832) | 1/K | not stated | same [DS] |
| PLA Tg 57 (DSC) / 63 (DMA); HDT **49** (ASTM D648, load not stated); density 1.24 g/cm³ | °C | — | same [DS] |
| PLA max continuous service temperature | °C | — | not found (only HDT/Tg) |
| **PETG** (Eastman Eastar 6763 copolyester): k = **0.21** (ASTM C177) | W/(m·K) | 23 °C | Eastman, "Eastar copolyester 6763" TDS, generated 2/18/2021, https://irp.cdn-website.com/111de763/files/uploaded/Eastman+Eastar-6763-copolyester+TDS.pdf (third-party host of Eastman TDS) [DS] |
| PETG cp = **1300** (60 °C), **1760** (100 °C) (DSC) | J/(kg·K) | 60 / 100 °C | same [DS] |
| PETG CLTE **51e-6** (ASTM D696) | 1/K | -30 to 40 °C | same [DS] |
| PETG Tg 80 (DSC); HDT 70 (0.455 MPa) / 64 (1.82 MPa); Vicat 85 | °C | — | same [DS] |
| PETG max continuous service temperature | °C | — | not found (only HDT/Tg) |
| **ABS** (Röchling Maywotron ABS P sheet): k = **0.17** (DIN 52612-1) | W/(m·K) | not stated | Röchling, "Maywotron ABS P – Technical Data Sheet (EN) [709713]", Version 4.0, released 11/11/2024, https://www.roechling.com/fileadmin/assets/13/97/ (file name as title) [DS] |
| ABS CTE **90e-6** (DIN 53752) | 1/K | not stated | same [DS] |
| ABS service temperature long-term **85**, short-term max 100; Vicat B 102 | °C | — | same [DS] |
| ABS specific heat | J/(kg·K) | — | not found in an acceptable datasheet |

### 1h. Wood (birch / maple / pine) — [WH] FPL-GTR-190 ch. 4 [PD-USG]

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| Conductivity across grain: **k = G_x (B + C·x) + A**, A = 0.01864, B = 0.1941, C = 0.004064 (k in W/(m·K)); G_x = specific gravity on ovendry mass and volume at MC x (%); valid G_x > 0.3, x < 25 %, ~24 °C | W/(m·K) | ~24 °C | [WH] Eq. 4-15, p.4-11 |
| along-grain k ≈ 1.5-2.8× across-grain (avg ≈ 1.8×); k rises 2-3 % per 10 °C | — | — | [WH] p.4-11 |
| Table 4-7, k at 12 % MC (ovendry): yellow birch (G 0.66) **0.18** (0.15); sweet birch (0.71) 0.19 (0.16); sugar maple (0.66) **0.18** (0.15); red maple (0.56) 0.15 (0.13); eastern white pine (0.37) **0.11** (0.090); loblolly pine (0.54) 0.15 (0.12); ponderosa (0.42) 0.12 (0.10); "may vary by as much as 20 %" | W/(m·K) | ~24 °C | [WH] Table 4-7, pp.4-13/4-14 |
| Dry-wood heat capacity **c_p0 = 0.1031 + 0.003867·T** (kJ/(kg·K), T in K); valid 280-420 K, below fibre saturation | kJ/(kg·K) | 7-147 °C | [WH] Eq. 4-16a, p.4-11/4-12 |
| Moist wood: c_p,x = (c_p0 + c_pw·x/100)/(1 + x/100) + A_c, c_pw ≈ 4.18 kJ/(kg·K); A_c = x(b1 + b2·T + b3·x), b1 = -0.06191, b2 = 2.36e-4, b3 = -1.33e-4 (T in K) | kJ/(kg·K) | 280-420 K | [WH] Eq. 4-17, 4-18, p.4-12 |
| Table 4-8 heat capacity (ovendry / 12 % MC): 1.2 / 1.6 at 290 K (17 °C); 1.3 / 1.7 at 300 K; 1.3 / 1.8 at 320 K; 1.4 / 1.9 at 340 K; 1.5 / 2.0 at 360 K | kJ/(kg·K) | as stated | [WH] Table 4-8, p.4-15 |
| CTE parallel to grain **3.1-4.5e-6** (ovendry) | 1/K | -51 to 54 °C | [WH] p.4-14 |
| CTE radial α_r = (32.4·G0 + 9.9)e-6; tangential α_t = (32.4·G0 + 18.4)e-6 (G0 = ovendry SG, 0.1-0.8; ovendry wood) | 1/K | -51 to 54 °C | [WH] Eq. 4-19a, 4-20a, p.4-15 |
| typical thermal diffusivity 1.6e-7 | m²/s | — | [WH] p.4-12 |
| max continuous service temperature | °C | — | not found in ch. 4 |

### 1i. Insulation board (calcium silicate)

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| Johns Manville Thermo-1200 (ASTM C533 Type I), flat, ASTM C518: k = **0.051** (38 °C mean), 0.054 (93), 0.057 (149), 0.062 (204), 0.067 (260), 0.073 (316), 0.081 (371) | W/(m·K) | mean temps stated | Johns Manville, "Thermo-1200 Calcium Silicate Pipe & Block Insulation Data Sheet", IND-303 04/08/25 (replaces 02/28/24), p.2, https://www.jm.com/content/dam/jm/global/en/industrial-insulation/calcium-silicate/thermo-1200/JM_IND_Thermo-1200_DS.pdf [DS] |
| pipe (ASTM C335): 0.050 (38), 0.056 (93), 0.063 (149), 0.070 (204) | W/(m·K) | mean temps | same [DS] |
| maximum service temperature (ASTM C447) **650** (1200 °F); dry density < 240 kg/m³ | °C | — | same [DS] |
| calcium silicate specific heat; mineral-wool board (k, cp, max T) | — | — | not found (not searched to completion) |

### 1j. Air (dry, 101 325 Pa) — [COOLPROP] [MIT]

| T (°C) | k W/(m·K) | cp J/(kg·K) | ρ kg/m³ | ν m²/s | Pr | β 1/K |
|---|---|---|---|---|---|---|
| 20 | 0.02587 | 1006.1 | 1.2046 | 1.511e-5 | 0.7080 | 3.421e-3 |
| 40 | 0.02735 | 1006.9 | 1.1274 | 1.700e-5 | 0.7055 | 3.201e-3 |
| 60 | 0.02880 | 1008.0 | 1.0596 | 1.897e-5 | 0.7034 | 3.007e-3 |
| 80 | 0.03023 | 1009.5 | 0.9995 | 2.102e-5 | 0.7017 | 2.836e-3 |

### 1k. Water (liquid, 101 325 Pa) — [COOLPROP] [MIT]

| T (°C) | k W/(m·K) | cp J/(kg·K) | ρ kg/m³ | ν m²/s | Pr | β 1/K |
|---|---|---|---|---|---|---|
| 20 | 0.5980 | 4184.1 | 998.21 | 1.003e-6 | 7.008 | 2.068e-4 |
| 40 | 0.6285 | 4179.4 | 992.22 | 6.579e-7 | 4.341 | 3.855e-4 |
| 60 | 0.6510 | 4185.0 | 983.20 | 4.740e-7 | 2.996 | 5.233e-4 |
| 80 | 0.6670 | 4196.8 | 971.79 | 3.643e-7 | 2.228 | 6.414e-4 |

## 2. Surface emissivity (thermal emittance)

Main source **[H84]**: Henninger, J.H., *Solar Absorptance and Thermal Emittance of Some Common Spacecraft Thermal-Control Coatings*, NASA Reference Publication 1121, NASA Goddard, 1984. NTRS 19840015630. https://ntrs.nasa.gov/api/citations/19840015630/downloads/19840015630.pdf. Licence: US Government work, public domain (NTRS determination GOV_PUBLIC_USE_PERMITTED).
How it was measured: these are **normal** emittance (ε_n) values, taken **at room temperature** with a Gier-Dunkle DB-100 emissometer (5-25 µm). They are averages with a stated tolerance of ±0.02 ("Normal Emittance" measurement section and the note before the tables). They are not hemispherical values.

| surface | ε_n | unit | at temperature | source |
|---|---|---|---|---|
| Buffed (polished) aluminium | 0.03 | – | room temp | [H84] "Metals and Conversion Coatings" table, PDF p.15 (PD) |
| Vapour-deposited aluminium | 0.02 | – | room temp | [H84] "Vapor-Deposited Coatings", PDF p.15-16 (PD) |
| Anodised Al, sulphuric | 0.87 | – | room temp | [H84] "Anodized Aluminum Samples", PDF p.14 (PD). The table notes that coating thickness is critical |
| Anodised Al, clear | 0.76 / 0.84 (two samples) | – | room temp | [H84] PDF p.14 (PD) |
| Anodised Al, black | 0.82 / 0.86 (two samples) | – | room temp | [H84] PDF p.14 (PD) |
| Anodised Al, chromic | 0.56 | – | room temp | [H84] PDF p.14 (PD) |
| Anodised Al, "plain" | 0.04 | – | room temp | [H84] PDF p.14 (PD) |
| Stainless steel, polished | 0.11 | – | room temp | [H84] Metals table, PDF p.15 (PD) |
| Stainless steel, machined | 0.14 | – | room temp | [H84] PDF p.15 (PD) |
| Stainless steel, sandblasted | 0.38 | – | room temp | [H84] PDF p.15 (PD) |
| 304 stainless foil, 1 mil | 0.05 | – | room temp | [H84] PDF p.15 (PD) |
| Buffed copper | 0.03 | – | room temp | [H84] PDF p.15 (PD) |
| Copper foil tape, tarnished | 0.04 | – | room temp | [H84] PDF p.15 (PD) |
| Iron oxide (vapour-deposited film) | 0.56 | – | room temp | [H84] Vapor-Deposited table (PD). This is a thin film, not oxidised bulk steel |
| Black paint, Chemglaze Z306 | 0.91 | – | room temp | [H84] "Black Coatings", PDF p.11 (PD) |
| Black paints, range over 15 products (Z306, 3M Black Velvet, Parsons, GSFC 313-1, Hughson H322/L-300, Martin N-150-1, etc.) | 0.84-0.94 | – | room temp | [H84] Black Coatings, PDF p.11 (PD) |
| Black lacquer (Paladin) | 0.75 | – | room temp | [H84] PDF p.11 (PD) |
| White paints, range (Z-93, S-13G, A-276, Sherwin Williams, etc.) | 0.82-0.92 | – | room temp | [H84] "White Coatings", PDF p.12 (PD) |
| Aluminium-pigment ("silver") paints, range | 0.23-0.36; epoxy aluminium paint 0.81 | – | room temp | [H84] "Conductive Paints" table (PD) |
| Black Delrin plastic | 0.87 | – | room temp | [H84] PDF p.11 (PD) |
| Black polyethylene plastic | 0.92 | – | room temp | [H84] PDF p.11 (PD) |
| **Wood, untreated** | 0.84 (emissometer); 0.85 (IR thermography, and the paper's reference value) | – | near room temp (emissometer per ASTM C1371; camera band 8-14 µm) | Barreira, Almeida, Simões, "Emissivity of Building Materials for Infrared Measurements", *Sensors* 21(6):1961, 2021, Table 7 (also Table 2), doi:10.3390/s21061961, https://pmc.ncbi.nlm.nih.gov/articles/PMC8002048/ (**CC BY 4.0**). Species not stated |
| Stainless steel (same paper) | 0.16 (emissometer); 0.06 (IRT) | – | near room temp | Barreira et al. 2021, Table 7 (CC BY 4.0) |
| Oxidised / bare mild (carbon) steel | **not found** | | | No NASA/NIST/CC-BY primary source was found. Wikipedia lists only "iron, polished 0.06", without a source (CC BY-SA), so it was not used |
| Birch / maple / pine, by species | **not found** | | | Pitarma & Crisóstomo 2019 (Pinus pinaster, J. Eng. 2019:4925056, CC BY 4.0) was identified, but the PDF could not be fetched (403) |

## 3. Convection correlations

**[J23]**: Jaffer, A., "Natural Convection Heat Transfer From an Isothermal Plate", *Thermo* 3(1):148-175, MDPI, 2023, doi:10.3390/thermo3010010, https://www.mdpi.com/2673-7264/3/1/10/pdf. Licence: **CC BY 4.0**. The paper restates the Churchill-Chu and Schulenberg formulas, citing Churchill & Chu, Int. J. Heat Mass Transfer 18:1323 (1975), and gives new formulas of its own.
**[G25]**: Guo, Kaneko, Le Bris, Patera, "Mathematical Modeling and Error Estimation for the Thermal Dunking Problem: A Hierarchical Approach", arXiv:2511.07138v1, 2025, https://arxiv.org/abs/2511.07138. Licence: **CC BY 4.0**. It restates the textbook flat-plate correlations, citing [SG16] and Lienhard & Lienhard [LL24].
The ℓp-norm used in [J23] is ‖F0,F∞‖p = (|F0|^p + |F∞|^p)^(1/p) ([J23] Eq. 20).

| formula | validity | fluid properties at | source |
|---|---|---|---|
| Vertical isothermal plate (Churchill-Chu): **Nu^(1/2) = 0.825 + 0.387 Ra^(1/6) / [1 + (0.492/Pr)^(9/16)]^(8/27)** | 1 ≤ Ra ≤ 10^12, all Pr | (not stated; Ra uses plate height) | [J23] Eq. (2), p.152 (CC BY) |
| Vertical plate, Jaffer: **Nu0 = ‖0.682, 0.150 (Ra/Ξ(Pr))^(1/3)‖_(1/2)**, with Ξ(Pr) = ‖1, 0.5/Pr‖ as in Eq. 54. Characteristic length L0 = harmonic mean of the perimeter's vertical spans | 1 < Ra < 10^12, 0.024 < Pr < 2200 | – | [J23] Eqs. (54)-(55), p.160 (CC BY). The paper reports less than 1 % difference from Churchill-Chu (Conclusions, p.174) |
| Horizontal plate, heated face up (Jaffer): **Nu\* ≈ [0.642 + 0.370 Ra^(1/6)]²** (ℓ1/2-norm form). Characteristic length L\* = area/perimeter | 1 < Ra < 10^12. Reported error 5.4 % RMSRE on 4 datasets. Assumes unobstructed flow | – | [J23] Eq. (30), p.156 (CC BY) |
| Horizontal plate, heated face down (Schulenberg, normalised): **Nu = 0.544 Ra^(1/5) / [1 + (0.785/Pr)^(3/5)]^(1/3)**; the corrected form is Nu = 0.544 Ra^(1/5)/[1+(0.477/Pr)^(3/5)]^(1/3) | strip of width 2L | – | [J23] Eqs. (3)-(4), p.152 (CC BY) |
| Horizontal plate, heated face down (Jaffer): **Nu_R ≈ 0.341 + 0.550 (Ra/Ξ)^(1/5)** (ℓ1-norm, i.e. a plain sum) | 10^6 < Ra < 10^12. Reported error 3.8 % RMSRE | – | [J23] Eq. (56), p.160 (CC BY) |
| Forced flow, laminar flat plate, average: **Nu_L = 0.664 Re_L^(1/2) Pr^(1/3)** | Pr ≥ 0.6; laminar, Re_L ≤ 1×10^5 as the paper states it | (not stated) | [G25] §(flat plate), p.51 (CC BY) |
| Forced flow, turbulent flat plate with a laminar leading section, average: **Nu_L = 0.664 Re_tr^(1/2) Pr^(1/3) + 0.037 (Re_L^(4/5) − Re_tr^(4/5)) Pr^0.6** | Re_tr ≈ O(10^5) transition Reynolds number; transitional region neglected | (not stated) | [G25] p.52, citing Lienhard & Lienhard 2024 (CC BY) |
| Cylinder in crossflow (Churchill-Bernstein): **Nu_D = 0.3 + 0.62 Re^(1/2) Pr^(1/3)/[1+(0.4/Pr)^(2/3)]^(1/4) · [1+(Re/282000)^(5/8)]^(4/5)** | Re_D < 10^7, 0.7 < Pr < 500 | – | [G25] p.52 (CC BY) |
| Air reference properties used in [G25]: ρ 1.177 kg/m³, cp 1006 J/kg·K, k 0.0264 W/m·K, ν 1.575×10⁻⁵ m²/s, Pr 0.71 | – | 27 °C | [G25] properties table, p.67 (CC BY). Relevant to item 1 (air) |
| DOE-HDBK-1012/2-92 gives only Q = hAΔT (Eq. 2-9, HT-02 p.18-19). It has **no** Nu correlations and no h = C(ΔT/L)^0.25 air formula | – | – | DOE Fundamentals Handbook, Thermodynamics, Heat Transfer & Fluid Flow, Vol. 2, 1992, https://archive.org/download/MManuals/Thermo-HeatTransfer-FluidFlowVolIi.pdf (US Gov, PD) |


## 4. Temperature operating windows (datasheet facts)

### 4a. Li-ion / LiFePO4 cell temperature windows

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| **Samsung SDI INR18650-25R (NMC)**: charge 0 to 50 | °C | cell surface temperature; note says "recommended recharge release < 45 °C" | Samsung SDI, "Specification of Product, INR18650-25R", Spec. No. INR18650-25R, Version 1.0, Mar. 2014, §3.11, PDF p.5. Copy hosted at https://mivvyenergy.cz/img/cms/INR18650-25R-pdf.pdf (third-party host, "Samsung SDI Confidential Proprietary" header) [DS] |
| 25R discharge -20 to 75 | °C | surface temperature; "recommended re-discharge release < 60 °C" | same, §3.11 [DS] |
| 25R storage: 1.5 yr at -30 to 25; 3 months at -30 to 45; 1 month at -30 to 60 | °C | ex-factory 50±5 % SOC; 90 % capacity recovery after storage | same, §3.12 [DS] |
| **Panasonic (Sanyo) NCR18650B**: charge 0 to +45 | °C | ambient. Footnote: below 10 °C, charge at 0.25C | Panasonic "NCR18650B Specifications" sheet, footer "VERSION 13.11 R1, © 2012 SANYO Energy (U.S.A.) Corporation", p.1. https://www.batteryspace.com/prod-specs/NCR18650B.pdf [DS] |
| NCR18650B discharge -20 to +60 | °C | ambient | same [DS] |
| NCR18650B storage -20 to +50 | °C | ambient | same [DS] |
| **LG Chem INR18650 MJ1 3500 mAh**: charge 0 to 45 | °C | operating temperature | LG Chem, "Product Specification, Lithium Ion INR18650 MJ1 3500mAh", Doc. No. LRB-PS-CY3500_MJ1, Rev 1, 2016-06-30, §2.9. Copy: https://cdn.shopify.com/s/files/1/0721/2761/1190/files/LG-MJ1.pdf [DS] |
| MJ1 discharge -20 to 60 | °C | operating temperature | same, §2.9 [DS] |
| MJ1 storage (shipping state): 1 month -20 to 60; 3 months -20 to 45; 1 year -20 to 20 | °C | shipping state of charge | same, §2.10 [DS] |
| **A123 ANR26650M1-B (LiFePO4)**: operating -30 to 55 | °C | the sheet gives one range, with no separate charge range | A123 Systems, "ANR26650M1-B" data sheet, doc MD100113-02, © 2012, p.1. Copy: https://bto.pl/files/Karty%20katalogowe/a123%20datasheet_26650m1b.pdf [DS] |
| ANR26650M1-B storage -40 to 60 | °C |  | same [DS] |
| **Lithium Werks ANR26650M1B (same cell, later owner)**: discharge -30 to 60 | °C |  | Lithium Werks, "26650 Lithium Ion Power Cell" data sheet, "Specs for ANR26650M1B", doc SF00008 rev 2, URL dated 2022-08. https://lithiumwerks.com/wp-content/uploads/2022/08/26650-Power-Cell-080322.pdf [DS] |
| ANR26650M1B charge 0 to 60 (charge at < 250 mA below 0 °C for some applications) | °C |  | same [DS] |
| ANR26650M1B storage -40 to 70 | °C |  | same [DS] |

Note: the two A123-lineage sheets for the same part disagree (55 vs 60 °C upper operating limit, 60 vs 70 °C storage). Keep both and cite each by revision.

### 4b. Motor winding insulation thermal classes

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| Ambient basis 40 | °C | all classes | US DOE AMO, "Premium Efficiency Motor Selection and Application Guide: A Handbook for Industry", DOE/GO-102014-4107, Feb 2014, Table 6-2 "Temperature Limitations for Insulation Classes", p.6-6. https://www.energy.gov/sites/prod/files/2014/04/f15/amo_motors_handbook_web.pdf [PD-USG; prepared for DOE by Washington State University Energy Program; no copyright notice found in the text] |
| Allowable rise, SF 1.0: A 60, B 80, F 105, H 125 | K (°C rise) | over 40 °C ambient | same, Table 6-2 |
| Operating limitation, SF 1.0: A 100, B 120, F 145, H 165 | °C | winding | same, Table 6-2 |
| Allowable rise, SF 1.15: A 70, B 90, F 115, H 135 | K | over 40 °C ambient | same, Table 6-2 |
| Operating limitation, SF 1.15: A 110, B 130, F 155, H 175 | °C | winding | same, Table 6-2. Text on p.6-6: "Class A ... at or below 110°C ... Class B ... 130°C ... Class F ... 155°C ... Class H ... limiting temperature of 175°C" |
| Class E | — | — | **not found** in the DOE guide (it lists only A, B, F and H) |

Caution: these DOE figures are operating limits that include the 1.15 service factor. They are **not** the IEC 60085 / NEMA thermal-class ratings commonly quoted (A 105, E 120, B 130, F 155, H 180 °C). No open or public-domain primary source for that A 105 / E 120 / H 180 ladder was found; secondary pages giving it (Engineering ToolBox) are not acceptable. Both disagreements are real: A 110 vs 105, H 175 vs 180.

### 4c. NdFeB maximum operating temperature by grade suffix

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| N (no suffix) 80; M 100; H 120; SH 150; UH 180; EH 200; VH/AH 230 | °C | max working temperature "based on a High working point" | Eclipse Magnetics, "Technical Data Sheet – NdFeB Magnets / Neodymium Iron Boron Magnets", 2 pp., PDF metadata 2017-04-18, "Temperature Ratings" table, p.2. Hosted by Digi-Key: https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/453/Neodymium.pdf [DS] |
| Exception: N54, N52, N50, N52M, N50M max 60 | °C |  | same, footnote * [DS] |
| Reversible temp. coefficient of Br: N -0.120; M -0.115; H -0.110; SH -0.105; UH -0.100; EH -0.095; VH/AH -0.090 | %/°C | 20 to 100 °C | same [DS] |
| Grade examples: N52 80; N50M 100; N48H 120; N44SH 150; N40UH 180; N35EH 200 | °C | stand-alone parts with effective L/D > 0.7; "strong dependence on the loadline" | Electron Energy Corp. (EEC), "NdFeB Material Sheet", 2 pp., PDF created 2017-06-14, chart "Operating Temperatures by NdFeB Grade", p.1 and footnote (2), p.2. https://www.electronenergy.com/hubfs/Electronenergy_December2018/Docs/EEC-NdFeB-Material-Sheet.pdf [DS] |
| Bulk NdFeB (thermal-network extra): k = 7.7 kcal/(m·h·°C) [≈ 8.95 W/m·K, my conversion ×1.163]; c = 0.12 kcal/(kg·°C) [≈ 502 J/kg·K, ×4186.8]; CTE ∥ 3.4e-6, ⊥ -4.8e-6 /°C; Curie 310 °C | as stated | not stated | Eclipse Magnetics NdFeB data sheet, physical-properties table, p.2 [DS] |

The two manufacturers disagree on N52: Eclipse gives 60 °C, the EEC chart gives 80 °C.

### 4d. General-purpose lithium grease

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| SKF LGMT 2 operating temperature range -30 to +120 | °C | — (the sheet prints the °F equivalent as "-20 to +250 °F", an inconsistency in the source; -30 °C = -22 °F) | SKF, "LGMT 2 General purpose industrial and automotive bearing grease" technical data sheet, PUB MP/P8 12018/2 EN, June 2017, © SKF Group 2017, p.1. https://perma-tec.com/_Resources/Lubricants/SKF/LGMT_2_TDS_en.pdf [DS] |
| LGMT 2 dropping point (DIN ISO 2176) > 180 | °C |  | same [DS] |
| LGMT 2 base-oil viscosity 110 / 11 | mm²/s | 40 °C / 100 °C | same [DS] |
| Thickener: lithium soap (not lithium complex); mineral base oil; NLGI 2 | — |  | same [DS] |
| Lithium-complex grease range | — | — | **not found** (no lithium-complex datasheet with a stated range was retrieved; the Mobil PDS URL tried returned no file) |

### 4e. Hydraulic mineral oil (ISO VG 32/46) temperature band, compared with 65 °C

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| Mineral oil fluid temperature min -20, max +70 | °C | fluid | Eaton Vickers, "Solenoid Operated Directional Valves Product Catalog", V-VLDI-MC011-E, September 2008 (supersedes GB-2072B), Appendix "Temperature Limits". Read via https://paro.nl/library//storage/datasheets/Eaton/V-VLDI-MC011-E.pdf/datasheet.html (HTML text extraction; PDF page number not confirmed) [DS] |
| Recommended maximum fluid temperature 65 (150 °F) "to obtain optimum service life from both fluid and hydraulic system, ... except for water-containing fluids" | °C | fluid | same [DS] |
| Water-containing fluids: min +10, max +54 | °C | fluid | same [DS] |
| Ambient range -20 to 70 | °C | ambient | same [DS] |
| Oil-specific (ISO VG 32/46 product TDS) operating band | — | — | **not found**: the mineral HM 46 TDSs located (Shell Hydraulic S1 M, Motul Rubric HM) list pour point and viscosity only, not an operating band |

**Comparison to 65 °C:** for mineral oil, 65 °C is exactly Eaton's recommended maximum for fluid and system life. It sits 5 K below Eaton's absolute maximum of +70 °C. Treat 65 °C as the continuous design ceiling, not a mid-band value.

## 5. Fans and BTU/h conversion

### 5a. Axial fans

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| **Delta AFB1212HHE-TP02 (120×120×38 mm, 12 VDC, 2 ball bearings)**: max airflow 3.400 (min 3.130) m³/min = **204.0 m³/h** (my conversion ×60) = **120.07 (min 110.53) CFM** | m³/min, CFM | 25 °C, 65 % RH, 760 mmHg; at zero static pressure | Delta Electronics (Thailand) PCL, "Specification for Approval", Delta model AFB1212HHE-TP02, sample rev 01, sheet A00, p.1. https://mouser.com/datasheet/2/632/AFB1212HHE_TP02-3433413.pdf [DS] |
| AFB1212HHE max air pressure 9.00 (min 7.62) mmH₂O = 0.354 inH₂O [≈ 88.3 Pa, my conversion ×9.80665] | mmH₂O | at zero airflow, 25 °C | same, p.1 [DS] |
| AFB1212HHE: 2900 rpm, 4.80 W (max 8.40 W), 44.0 dB(A) | — | 25 °C | same, p.1 [DS] |
| AFB1212HHE operating temperature -10 to +70; storage -40 to +75 | °C | ambient | same, §4 Environmental, p.3 [DS] |
| AFB1212HHE life L10 70 000 | h | 40 °C, 15-65 % RH | same, p.2 [DS] |
| **Delta AUB0812H-E (80×80×25.4 mm, 12 VDC, sleeve bearing)**: max airflow 1.421 (min 1.279) m³/min = **85.26 m³/h** (×60) = **50.15 (min 45.13) CFM** | m³/min, CFM | 25 °C, 65 % RH; at zero static pressure | Delta Electronics, Inc. (Taiwan), "Specification For Approval", AUB0812H-E, sample revision 00, issue date 2021-05-10, p.1. https://mouser.com/datasheet/2/632/AUB0812H_E-2948442.pdf [DS] |
| AUB0812H-E max air pressure 6.080 (min 4.925) mmH₂O = 0.239 inH₂O [≈ 59.6 Pa, ×9.80665] | mmH₂O | at zero airflow | same, p.1 [DS] |
| AUB0812H-E: 3900 rpm, 2.76 W (max 3.60 W), 37.5 dB(A) | — | 25 °C | same [DS] |
| AUB0812H-E operating temperature -10 to +85; storage -40 to +85 | °C | ambient | same, §4 Environmental, p.3 [DS] |
| AUB0812H-E life L10 50 000 | h | 40 °C, 15-65 % RH | same, p.2 [DS] |
| Delta AFB0812 series (80 mm) catalog rows: LD 0.949 m³/min, 33.52 CFM, 3.27 mmH₂O; MD 1.180 / 41.68 / 4.63; HD 1.397 / 49.34 / 6.33; HHD 1.582 / 55.87 / 7.90; VHD 1.799 / 63.54 / 10.02 | m³/min, CFM, mmH₂O | free air, rated 12 V, typical | Delta catalog page 23 (AFB0812xx table), Mouser file https://mouser.com/datasheet/2/632/AFB0812HD_AF00-3433082.pdf. **Operating temperature not stated on that page** [DS] |

Derived conversions in brackets are mine: 1 mmH₂O = 9.80665 Pa (conventional, NIST SP 811 Table B.8); 1 m³/min = 60 m³/h.

### 5b. BTU/h to watt

| value | unit | at temperature | source (licence) |
|---|---|---|---|
| 1 Btu_IT/h = 2.930 711 E−01 W | W | n/a | NIST SP 811 (2008 ed.), A. Thompson & B. N. Taylor, "Guide for the Use of the International System of Units (SI)", Appendix B.8 "Factors for units listed alphabetically", p.46 (PDF p.58). https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication811e2008.pdf [PD-USG] |
| 1 Btu_th/h = 2.928 751 E−01 W | W | n/a | same, p.46 [PD-USG] |
| Exact Btu_IT = 1.055 055 852 62 kJ, so 1 Btu_IT/h = 1055.05585262/3600 W = 0.29307107017 W | J | n/a | same, footnote 9 to Sec. B.8, p.45. The 8-significant-figure value **0.29307107** is derived arithmetically from this exact definition; SP 811 itself prints 7 figures (0.2930711) [PD-USG] |

## 6. Thermal contact / interface conductance

Unit conversions below are exact arithmetic, not estimates. 1 W/(in²·°C) = 1550.0 W/(m²·K), because 1 in² = 6.4516×10⁻⁴ m². 1 Btu/(h·ft²·°F) = 5.678263 W/(m²·K) (NIST SP 811, App. B).

| joint | value (as printed) | SI | at temperature / conditions | source |
|---|---|---|---|---|
| Bare metal-to-metal joint (spacecraft modular power-system design value, quoted from earlier refs) | 9.16×10⁻² W/in²·°C (1.42×10⁻² W/cm²·°C) | 142 W/m²·K | conditions not stated; described as about 25 % of grease | **[S92]** Scialdone, Clatterbuck, Wall, *Thermal Conductance of Two Interface Materials and Their Applications in Space Systems*, NASA TM-104554, Goddard, March 1992, p.1 (PDF p.4), https://ntrs.nasa.gov/api/citations/19920010792/downloads/19920010792.pdf (US Gov, PD) |
| Silicone grease joint (same design basis) | 0.36 W/in²·°C (printed as 5.68×10⁻² W/cm²·°C) | 558 W/m²·K from the in² figure; 568 from the cm² figure | conditions not stated | [S92] p.1 (PD). The two printed figures disagree by about 2 % |
| CV-2946 filled-silicone compound + 0.5 mil Teflon sheet, Al-Cu plates | 0.62 W/cm²·°C (4 W/in²·°C) | 6200 W/m²·K | vacuum, after 24 h, ~350 psi (2.41 MPa) average clamping | [S92] abstract, PDF p.3 (PD) |
| Cho-Therm 1671 pad (0.016 in), Al-Cu plates | 4.3 W/in²·°C maximum | 6665 W/m²·K | ~200 psi (1.38 MPa) | [S92] abstract (PD) |
| Cho-Therm 1671, steady state | 3.4 W/in²·°C | 5270 W/m²·K | vacuum, after 72 h, independent of pressure | [S92] abstract (PD) |
| Braycote 601EF grease, SS304-SS304, BLT 128 µm, installed joint | R″ 6.624×10⁻⁴ (vac) / 6.930×10⁻⁴ (amb) m²·K/W | h 1511 / 1444 W/m²·K | mean temp ~29-61 °C; nominal pressure 3.10-3.60 kPa | **[C26]** Chang & Hernandez, "Development and Validation of a High-Vacuum Thermal Conductivity Testbed for Aerospace Interface Materials", TFAWS 2026, NASA MSFC, p.8, https://ntrs.nasa.gov/api/citations/20260008001/downloads/ThermalControlProtection_38_TFAWS_Paper.pdf (NTRS: PUBLIC_USE_PERMITTED; NASA plus contractor co-author) |
| Krytox LVP grease, SS304-SS304, BLT 50.5 µm | R″ 4.196×10⁻⁴ (vac) / 4.310×10⁻⁴ (amb) m²·K/W | h 2384 / 2324 W/m²·K | same rig; stated expanded uncertainty 12-13.5 % | [C26] p.8 (public use permitted) |
| Grease bulk conductivity (from the same rig) | Braycote 0.184-0.207; Krytox 0.113-0.123 W/m·K | – | 26.8-61.3 °C | [C26] Table 2, p.8 |
| Bolted Al plate joint, 22 in·lb torque (**calculated**, not measured) | 10,000 Btu/h·ft²·°F at +250 °F; 6,800 at −250 °F | 56,780 W/m²·K at 121 °C; 38,610 W/m²·K at −157 °C | vacuum; 17-15 µin roughness data | Douglas Aircraft Report SM-47700, *Thermal Contact Conductance in a Vacuum Environment*, Dec 1964 (NASA contract), §8.2-8.3, PDF p.79-81, NTRS 19660024118 (NTRS GOV_PUBLIC_USE_PERMITTED) |

## Gaps (not found from an acceptable source)

### Item 1 (materials)
- Grey cast iron: k, cp, CTE, service temperature not found from an acceptable source.
- Carbon steel: no numeric CTE from MIL-HDBK-5J (curve only); NIST NCSTAR 1-3E pure-iron mean CTE (7.8-8.5e-6 /K near RT) looks low versus common steel values; needs a cross-check source. No S355-specific data.
- Max continuous service temperature: not found for carbon steel, 6061-T6, copper, brass, PLA, PETG, wood (only HDT/Tg for the polymers; 304 oxidation limit and ABS long-term 85 °C found).
- ABS specific heat: not found in an acceptable datasheet.
- Mineral-wool board (k, cp, max T) and calcium-silicate specific heat: not found / not searched to completion.
- Wood Handbook FPL-GTR-282 (2021) chapter PDF would not download; values cited from FPL-GTR-190 (2010) ch. 4, which has the same equations to the best of my reading but page numbers may differ in GTR-282.
- NIST cryogenic fits end at 300 K, so 6061/304/Cu values from them cover 20-27 °C only; 50-100 °C values for those metals come only from the datasheet rows.

### Items 2, 3, 6 (emissivity, convection, contact)
- Emissivity of oxidised and of bare mild/carbon steel: not found in a PD or CC BY primary source.
- Species-level wood emissivity (birch, maple, pine): not found. Only "untreated wood" 0.84-0.85 [Barreira 2021].
- Hemispherical (rather than normal) emittance at room temperature for these surfaces: not found. [H84] is normal emittance only.
- Simplified air formulas such as h = 1.42 (ΔT/L)^0.25 for natural convection: not found in an acceptable source. They are absent from DOE-HDBK-1012/2-92. MIL-HDBK-251 (1978, PD) probably contains them, but the EverySpec copy is a 697-page image scan with no text layer, and it was not OCR'd.
- Local (not average) flat-plate Nu_x and turbulent-only Nu = 0.037 Re^0.8 Pr^(1/3): not found as stand-alone statements. Only the mixed laminar-turbulent form above was found.
- Contact conductance of bare metal joints as a function of pressure and roughness (tabulated, measured): not found as a table. The 1964 Douglas report and McKinzie, NASA Lewis 1970 "Simplified method for calculating thermal conductance of rough, nominally flat surfaces in high vacuum" (NTRS 19700007806) give it as plots and correlations only, and were not transcribed.
- Thermal pad datasheets (e.g. Bergquist/Chomerics current parts): not searched (out of scope).

### Items 4, 5 (operating windows, fans)
- Motor insulation **Class E** and the IEC/NEMA thermal-class ladder (A 105 / E 120 / B 130 / F 155 / H 180 °C): not found in an acceptable open or public-domain source. The DOE guide gives A/B/F/H operating limits only (110/130/155/175 °C at SF 1.15).
- **Lithium-complex** grease datasheet range: not found (only SKF LGMT 2, a lithium-soap grease, was retrieved).
- **ISO VG 32/46 oil-product** operating band (from an oil maker's TDS): not found. Only Eaton component guidance was found (65 °C recommended max, 70 °C absolute).
- Delta AFB0812 catalog page (80 mm): no operating temperature on the retrieved page. The AUB0812H-E spec sheet covers 80 mm instead.
- Battery cell datasheets are third-party-hosted copies of manufacturer documents. The official Samsung / LG / Panasonic URLs were not found.
