# Thermal-conductivity sources for the motor cooling model (open sources only)

Compiled 2026-12-13. Licence rule applied: public domain (US government), Wikipedia (CC BY-SA), or CC BY / CC BY-SA open access. NC sources excluded. Any source whose licence could not be confirmed is marked **LICENCE FLAG**.
"Measured" = the number is the cited source's own measurement. "Quoted" = the source repeats it from elsewhere.

---

## 1. Dense alumina (Al2O3)

| Value | Conditions | Source | Licence | Type |
|---|---|---|---|---|
| **33 ± 2 W/m·K at 20 °C** (11.4 at 500 °C) | alpha-Al2O3, purity at least 99.5 %, at least 98 % of theoretical density (3.984 g/cm3), 5 um grains | NIST Property Data Summaries for Advanced Materials (SRD 150) / Structural Ceramics Database (SRD 30), "Sintered alpha-alumina", https://srdata.nist.gov/CeramicDataPortal/Pds/Scdaos , DOI 10.18434/T42G62. Evaluation by R. G. Munro, "Evaluated Material Properties for a Sintered alpha-Al2O3", J. Am. Ceram. Soc. 80 (1997) 1919-1928 | **LICENCE FLAG**: the page says "(c) U.S. Department of Commerce ... All rights reserved". NIST SRD can carry copyright under the Standard Reference Data Act. The numbers are facts, but the page is not under an open licence | Evaluated (critically assessed) value, quoted from the literature |
| 26-40 W/m·K at 293 K | "pure" alumina. Note in the article: "NBS recommended ordinary values are for 99.5% pure polycrystalline alumina at 98% density" | Wikipedia, "List of thermal conductivities", https://en.wikipedia.org/wiki/List_of_thermal_conductivities (refs [6],[44],[45],[46]; one of them is Kingery, W.D., J. Am. Ceram. Soc. 37, 88-90, 1954) | CC BY-SA | Quoted |
| 30 W/m·K | unspecified grade | Wikipedia, "Aluminium oxide", ref [4] = makeitfrom.com "Material Properties Data: Alumina" | CC BY-SA. The underlying ref is a commercial aggregator, so **weak** | Quoted |
| **96 % alumina: NOT FOUND** in an open source | — | Only vendor datasheets were found (Maruwa, Innovacera: about 20-24 W/m·K at 25 °C). These are excluded as catalogue data | — | — |

## 2. Aluminium nitride (AlN)

| Value | Conditions | Source | Licence | Type |
|---|---|---|---|---|
| **157 W/m·K** | 4 wt % Y2O3, pressureless sintering at 1800 °C in flowing N2, 3.30 g/cm3, laser flash (Netzsch LFA467) at room temperature | Tang Y., Xue Z., Zhou G., Hu S., "Fabrication of High Thermal Conductivity Aluminum Nitride Ceramics via Digital Light Processing 3D Printing", Materials 17(9):2010 (2024), DOI 10.3390/ma17092010 | CC BY 4.0 | Measured |
| **159 W/m·K** | same, 1720 °C, 0.2 MPa N2, 4 h, 3.32 g/cm3 | same | CC BY 4.0 | Measured |
| **168 W/m·K** (maximum) | same, 1720 °C, 0.6 MPa N2 gas pressure, 3.35 g/cm3. At 0.8 MPa it dropped sharply | same | CC BY 4.0 | Measured |
| 171-200+ W/m·K | Literature in the same paper: Virkar et al. 1850 °C with Y2O3 gave 99.1 % density and 194. Jackson et al. 1850 °C with lanthanide oxides gave 184, and above 200 after a 1000 min hold. Microwave sintering at 1900 °C gave more than 200. Hot pressing at 1750 °C and 15 MPa gave 171 | same (refs [19]-[23]) | CC BY 4.0 | Quoted |
| **120 W/m·K vs 160 W/m·K** (effect of oxygen) | 4 wt % Y2O3, pressureless at 1850 °C for 4 h in N2. Powder oxygen content: lab carbothermal powder 1.47 wt % O (2 h nitridation) gave 120. Commercial powder 0.85 wt % O gave 160. Longer nitridation lowered O from 1.47 to 0.84 wt %. Diffusivity by Linseis XFA500, cp assumed 0.73 J/g·K, room temperature. Mechanism: O dissolved in the AlN lattice makes Al vacancies that scatter phonons. Y2O3 pulls O out at grain boundaries as YAP/YAM | Kim J., Kim J.-Y., Ahn H., Jeong M. H., Lee E., Cho K., Lee S.-M., Shim W., Pee J.-H., "Direct Evidence on Effect of Oxygen Dissolution on Thermal and Electrical Conductivity of AlN Ceramics Using Al Solid-State NMR Analysis", Materials 15(22):8125 (2022), DOI 10.3390/ma15228125 | CC BY 4.0 | Measured |
| 70-210 W/m·K polycrystalline. Up to 285 single crystal | general | Wikipedia "Aluminium nitride", ref [23] = Ioffe Institute database "AlN - Aluminium Nitride" | CC BY-SA. The Ioffe database's own licence is **not confirmed** | Quoted |
| 170-190 W/m·K at 293 K | general | Wikipedia "List of thermal conductivities" (refs [38],[43]) | CC BY-SA | Quoted |
| **321 W/m·K** intrinsic single crystal | high-quality MOCVD single crystal | Wikipedia "Aluminium nitride", ref [6] = Cheng Z. et al., "Experimental observation of high intrinsic thermal conductivity of AlN", Phys. Rev. Materials 4, 044602 (2020), DOI 10.1103/PhysRevMaterials.4.044602 | Wikipedia CC BY-SA. The APS paper itself is **LICENCE FLAG**, not confirmed open | Quoted (the paper is a measurement) |
| 320 W/m·K "theoretical" | — | Kim et al. 2022 (above), citing Slack et al., J. Phys. Chem. Solids 48 (1987) 641-647 | CC BY 4.0 | Quoted |

## 3. Filled epoxies

Where only wt % was given, it is converted to vol % with phi = (w/rho_f) / (w/rho_f + (1-w)/rho_m), using the papers' own densities: Al2O3 3.89, AlN 3.26, BN 2.1, epoxy 1.17 g/cm3. The epoxy density 1.17 comes from the 2022 paper by the same group. The 2021 paper did not list one, so its conversions are approximate.

### 3a. Al2O3 / epoxy
| Filler | k (W/m·K) | Source / conditions | Type |
|---|---|---|---|
| 0 (neat epoxy) | 0.22 | A | Measured |
| 60 wt % micro Al2O3 (5 um), about 31 vol % | 0.98 | A | Measured |
| 80 wt % micro Al2O3, about 55 vol % | 1.51 | A | Measured |
| 60 wt % nano Al2O3 (0.19 um), about 31 vol % | 0.70 | A | Measured |
| 72.69 vol % spherical Al2O3 (DAB-10SI, d50 14.4 um, broad size distribution) | 2.77 | B | Measured |
| 72.7 vol % Al2O3 + 5.32 vol % BN platelets (74.14 vol % total) | 4.44 (best) | B | Measured |

Viscosity / processing (A): neat 0.105 Pa·s. 80 wt % micro-Al2O3 424 Pa·s. 60 wt % nano-Al2O3 503 Pa·s. Al2O3-BN hybrid at 80 wt % 1069 Pa·s. All at 25 °C and 10 s^-1. The authors take 50 wt % (about 23 vol %) as the point where viscosity "started showing a significant increase" (their percolation threshold). They say viscosity rises exponentially at very high loading. No hard limit is stated. (B): no numeric viscosity values in the text, only figures. Flow ability is lost sharply above 74.47 vol % total filler. B fits the data with the Lewis-Nielsen model, phi_m = 0.85.

- **A** = Lee Sanchez W. A., Huang C.-Y., Chen J.-X., Soong Y.-C., Chan Y.-N., Chiou K.-C., Lee T.-M., Cheng C.-C., Chiu C.-W., "Enhanced Thermal Conductivity of Epoxy Composites Filled with Al2O3/Boron Nitride Hybrids for Underfill Encapsulation Materials", Polymers 13(1):147 (2021), DOI 10.3390/polym13010147, https://pmc.ncbi.nlm.nih.gov/articles/PMC7795928/ . **CC BY 4.0.** Hot Disk TPS 2500 S. Measurement temperature not stated (room temperature implied). Intermediate loadings are in a figure only.
- **B** = Mai V.-D., Lee D.-I., Park J.-H., Lee D.-S., "Rheological Properties and Thermal Conductivity of Epoxy Resins Filled with a Mixture of Alumina and Boron Nitride", Polymers 11(4):597 (2019), DOI 10.3390/polym11040597, https://pmc.ncbi.nlm.nih.gov/articles/PMC6523155/ . **CC BY 4.0.** Laser flash (LFA 447) through-plane at room temperature x DSC cp x Archimedes density. Bisphenol-A epoxy YD-128 with HMPA anhydride hardener.

A full 0-70 vol % alumina series with every point in a table: **NOT FOUND** in an open source. Intermediate points in A and B exist only as figures.

### 3b. AlN / epoxy
| Filler | k (W/m·K) | Source | Type |
|---|---|---|---|
| 0 | 0.22 | C | Measured |
| 30 wt % spherical AlN (55 um), about 13 vol % | 1.10 | C | Measured |
| 75 wt % AlN, about 52 vol % | 6.83 (6.72 after 50 thermal-shock cycles) | C | Measured |
| 19.7-27.9 % AlN as a sintered porous **skeleton** (not powder), infiltrated with epoxy | 7.5-19.0 | D | Measured. Different architecture; the paper does not say whether the fraction is vol or wt |

Viscosity (C): neat 0.103 Pa·s. 75 wt % AlN 111 Pa·s at 30-35 °C and 10 s^-1. The authors say viscosity "significantly increases" above 50 wt % AlN (about 26 vol %). D's introduction: about 2 W/m·K needs more than 30 vol % of BN, AlN or Si3N4 powder.

- **C** = Lee Sanchez W. A., Li J.-W., Chiu H.-T., Cheng C.-C., Chiou K.-C., Lee T.-M., Chiu C.-W., "Highly Thermally Conductive Epoxy Composites with AlN/BN Hybrid Filler as Underfill Encapsulation Material for Electronic Packaging", Polymers 14(14):2950 (2022), DOI 10.3390/polym14142950. **CC BY 4.0.** Hot Disk TPS 2500 S at room temperature.
- **D** = Xu Y., Yang C., Li J., Mao X., Zhang H., Hu S., Wang S., "Development of AlN/Epoxy Composites with Enhanced Thermal Conductivity", Materials 10(12):1442 (2017), DOI 10.3390/ma10121442. **CC BY 4.0.** Guarded heat flow meter (DTC-300). Skeleton made with 3 wt % Y2O3, sintered at 1800 °C in N2 for 6 h.

### 3c. BN / epoxy
| Filler | k (W/m·K) | Source | Type |
|---|---|---|---|
| 30 wt % BN flakes (35 um), about 19 vol % | 1.43 | C | Measured |
| 45 wt % BN (maximum loading), about 31 vol % | about 3.5 (3.51 is given for the BN/EP sample in the thermal-shock section; that loading is inferred, not stated) | C | Measured |
| 40 wt % BN (2.5 um), about 27 vol % | 1.19 | A | Measured |

Viscosity: 45 wt % BN 225 Pa·s (C). 40 wt % BN 217 Pa·s (A). BN loading is capped at about 45 wt % by flake shape and surface area (C, qualitative).

Excluded: ACS Omega 2024 (PMC10938327, CC BY-NC-ND), RSC Advances h-BN/c-BN (CC BY-NC).

## 4. Sol-gel derived, low-temperature-cured porous bodies or coatings

| Value | Conditions | Source | Licence | Type |
|---|---|---|---|---|
| **0.0509 / 0.0566 / 0.0957 / 0.1544 W/m·K** | Silica xerogel monoliths, ambient-pressure dried (40 °C gel, then 50 °C 48 h, then 75 °C 24 h, **unfired**), bulk density 250 / 302 / 624 / 969 kg/m3. Hot Disk TPS2500 at 25 °C | Ding W., Wang X., Chen D., Li T., Shen J., "Cast-In-Situ, Large-Sized Monolithic Silica Xerogel Prepared in Aqueous System", Molecules 23(5):1178 (2018), DOI 10.3390/molecules23051178 | CC BY 4.0 | Measured |
| 0.0428 W/m·K | same, after 400 °C for 6 h, 223 kg/m3 | same | CC BY 4.0 | Measured |
| **0.99-1.56 W/m·K** | Sol-gel alumina coating from aluminium alkoxide + ethanol + water + HCl, dried 80 °C then **cured at 200 °C for 24 h**, porosity 17-48 % (48 % gives 0.988; 17 % gives 1.56; 23 % gives 1.25; 37 % gives 1.24; 42 % gives 1.33). Laser flash, ASTM E1461, room temperature | US Patent 10,669,428 B2 (Hyundai Motor Co.; Kim B. et al.), "Manufacturing method for porous thermal insulation coating layer...", granted 2020-06-02, https://patents.google.com/patent/US10669428B2/en | **LICENCE FLAG**: US patent text is not copyrighted in practice, but the patent is **in force, not full-term**, so it does not meet the full-term-patent rule. Data citation only | Measured (patent examples) |
| Open-licensed paper on sol-gel **alumina** (unfired) k | — | **NOT FOUND** | — | — |
| 0.07-0.66 W/m·K, templated mesoporous silica films (calcined) | — | Yan Y. et al., J. Phys. Chem. C 123 (2019) 21721 (via NSF PAR) | **Excluded / LICENCE FLAG**: ACS copyright, not open | — |

## 5. Steels

| Value | Conditions | Source | Licence | Type |
|---|---|---|---|---|
| AISI 1010 / 1018 measured value | — | **NOT FOUND** in an open source. Only MatWeb, AZoM and MakeItFrom datasheets (about 49.8-51.9 W/m·K, "typical/estimated") | — | — |
| **52.04 W/m·K at 25.4 °C; 51.39 at 50.1 °C; 50.92 at 75.4 °C; 50.47 at 100.4 °C**. Fit lambda(T) = 52.500 - 0.02228 T[°C], valid 25-150 °C | **AISI 1045** (medium carbon, nearest open measured proxy). Inverse-method estimate (BFGS + finite difference) | Carollo L. F. S., Lima e Silva A. L. F., Lima e Silva S. M. M., "A Different Approach to Estimate Temperature-Dependent Thermal Properties of Metallic Materials", Materials 12(16):2579 (2019), DOI 10.3390/ma12162579 | CC BY 4.0 | Measured (matches the quoted Grzesik values of 51.8 / 51.4 / 51.0 / 50.4 within 0.5 %) |
| 36-54 W/m·K at 293-298 K | carbon steel, Fe + 0.5-1.5 % C | Wikipedia "List of thermal conductivities" (refs [24],[37],[5],[51],[7]) | CC BY-SA | Quoted |
| **Electrical steel, bulk / in-plane: 23.0 (M19, 26 ga, 0.470 mm); 21.9 (M19, 29 ga, 0.356 mm); 20.6 (HF10, 0.254 mm); 22.4 (Arnon 7, 0.178 mm) W/m·K.** Measured in-plane stack value for M19 29 ga: 21.8 ± 1.38 W/m·K (U95) | Non-oriented Si lamination steels. Bulk k by xenon flash. Through-stack rig to ASTM D5470-12, sample mean 65-85 °C, 138-1000+ kPa clamping. **Through-stack effective k is far lower** and pressure-dependent, shown in figure only. NREL slides give about 0.7-2.1 W/m·K (not read directly). Wikipedia's list gives 0.51-1.02 W/m·K for 30 varnished Si-steel foils at 358 K (Taylor 1920) | Cousineau J. E., Bennion K., DeVoto D., Narumanchi S., "Experimental Characterization and Modeling of Thermal Resistance of Electric Machine Lamination Stacks", Int. J. Heat Mass Transfer (2019), accepted manuscript at https://www.osti.gov/pages/biblio/1476248 | **LICENCE FLAG**: DOE public-access accepted manuscript (NREL, contract DE-AC36-08GO28308). The US Government holds a licence, but there is no CC licence and the published version is Elsevier. Use as a cited fact only | Measured |

## 6. Aluminium alloys

| Value | Conditions | Source | Licence | Type |
|---|---|---|---|---|
| **6061-T6: 154.3 W/m·K at 293 K; 155.3 at 300 K** (computed from the fit) | Fit log10 k = sum a_i (log10 T)^i with a..h = 0.07918, 1.0957, -0.07277, 0.08084, 0.02803, -0.09464, 0.04179, -0.00571. Valid 1-300 K, data 4-300 K, fit error 0.5 % | NIST Cryogenics Material Properties, "6061-T6 Aluminum (UNS A96061)", https://trc.nist.gov/cryogenics/materials/6061%20Aluminum/6061_T6Aluminum_rev.htm | US Government work, public domain (no copyright notice on page) | Correlation of measured data (NIST cites a ref page). Note: 300 K is the top of the fit range |
| 6061-T6 about 152 W/m·K at 25 °C. Alloy range 151-202 | — | Wikipedia "6061 aluminium alloy" | CC BY-SA, **uncited in the article** | Quoted |
| **6063-T5: 201.1 W/m·K at 293 K; 200.9 at 295 K** (computed from the fit) | 8th-order log fit, coefficients a..i = 22.401433, -141.13433, 394.95461, -601.15377, 547.83202, -305.99691, 102.38656, -18.810237, 1.4576882. Valid 4-295 K, fit error 2 % | NIST Cryogenics, "6063-T5 Aluminum (UNS A96063)", https://trc.nist.gov/cryogenics/materials/6063_T5%20Alulminum/6063-T5Aluminum_rev.htm | Public domain (US Gov) | Correlation of measured data. 295 K is the top of the range, so do not extrapolate to 60 °C without care |
| 6063: 201-218 W/m·K (temper unspecified) | — | Wikipedia "6063 aluminium alloy" infobox | CC BY-SA, **uncited** | Quoted |

Temper matters: O temper is higher than T6 for 6061 (about 180 W/m·K). No open measured source was found for that; **NOT FOUND**.

## 7. Dry air, 1 atm

Source: Hilsenrath J. et al., "Tables of Thermal Properties of Gases", NBS Circular 564 (1955), DOI 10.6028/NBS.CIRC.564, https://nvlpubs.nist.gov/nistpubs/Legacy/circ/nbscircular564.pdf . **US Government work, public domain.** Tables 2-8, 2-9 and 2-10 are tabulated (evaluated) values. Reference values: eta0 = 1.716x10^-4 poise, k0 = 2.414x10^-4 W/(cm·K).

| T (K) | k/k0 | k (W/m·K) | eta/eta0 | eta (Pa·s) | Pr |
|---|---|---|---|---|---|
| 290 | 1.055 | 0.02547 | 1.048 | 1.798e-5 | 0.713 (280 K) |
| 300 | 1.087 | **0.02624** | 1.076 | **1.846e-5** | **0.708** |
| 298.15 (interpolated) | 1.081 | **0.02610** | 1.071 | **1.838e-5** | **0.709** |
| 320 | 1.151 | 0.02779 | 1.130 | 1.939e-5 | 0.703 |
| 340 | 1.213 | 0.02928 | 1.183 | 2.030e-5 | 0.699 |

Kinematic viscosity at 25 °C: nu = eta/rho. With the ideal-gas rho = pM/RT = 101325 x 0.028964 / (8.314 x 298.15) = 1.184 kg/m3, **nu = 1.552e-5 m2/s** (derived here, not printed in the source). At 300 K, rho = 1.177, so nu = 1.569e-5.
Modern correlations (Lemmon & Jacobsen 2004, not open) differ by about 1 % for k. NBS 564 is adequate for convection estimates.

## 8. AlN by carbothermal reduction-nitridation (CRN), and dense sintering

- Route: Al2O3 + 3C + N2 -> 2AlN + 3CO, run in a nitrogen atmosphere at **1600-1800 °C** as the conventional range. Fine or well-mixed precursors bring it down to about 1400-1550 °C. Excess carbon is burned off in air at more than 600 °C. Sources:
  - Tang W. et al., "Low-Temperature Formation of Aluminum Nitride Powder from Amorphous Aluminum Oxalate via Carbothermal Reduction", Inorganics 13(10):317 (2025), DOI 10.3390/inorganics13100317, **CC BY**. Quotes 1600-1800 °C. Their own result: pure AlN at 1500 °C from an amorphous oxalate precursor. They note at least 90 wt % AlN is usually only reached at 1550 °C or above.
  - Wen Q. et al., "Carbothermal Reduction Synthesis of Aluminum Nitride from Al(OH)3/C/PVB Slurries Prepared by Three-Roll Mixing", Materials 14(6):1386 (2021), DOI 10.3390/ma14061386, **CC BY**. Measured route: 1550 °C for 3 h in flowing N2, then decarburised at 700 °C in air.
  - Wikipedia "Aluminium nitride" (CC BY-SA) also states the CRN route (ref: Ide et al., J. Am. Ceram. Soc. 82 (1999) 2993).
- Dense sintering: needs sintering aids, typically about **3-5 wt % Y2O3** (or CaO), in **N2** at about **1800-1850 °C** pressureless. Gas-pressure (0.6 MPa N2) lowers that to 1720 °C, and hot pressing to about 1750 °C. That gives 157-168 W/m·K (Tang 2024) and up to about 200 W/m·K with long holds. Lattice oxygen from the powder (about 0.85-1.5 wt % O) is what limits k (Kim 2022). Wikipedia: "sintering aids, such as Y2O3 or CaO, and hot pressing is required to produce a dense technical-grade material."
