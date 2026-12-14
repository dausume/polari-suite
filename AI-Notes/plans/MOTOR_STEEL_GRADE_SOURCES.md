# Fe and Fe-Si electrical steel properties vs Si: open sources (compiled 2026-12-13)

Scope: values for a motor model. Only open sources are used: US-government works, Wikipedia (CC BY-SA), CC BY papers, and US patent text. Rejected sources are listed at the end.

Measurement labels:
- **M** = measured in the cited work.
- **Q** = quoted or compiled from elsewhere, or a nominal or manufacturer value.
- **F** = fitted or model coefficient.
- **D** = derived here by me (arithmetic only; not in any source).

## Source key

| Key | Source | Licence / status |
|---|---|---|
| S1 | Ma D., Sun C., Li Y., Tian B., Wang L., Pei R., "Study of magnetic properties of electrical steels with different Si content considering the effect of temperature", *AIP Advances* 13, 025044 (2023). doi:10.1063/9.0000578 | CC BY 4.0 |
| S2 | Hiratani T., Zaizen Y., Oda Y., Yoshizaki S., Senda K. (JFE Steel), "Investigation of the magnetic properties of Si-gradient steel sheet by comparison with 6.5%Si steel sheet", *AIP Advances* 8, 056122 (2018). doi:10.1063/1.5007190 | CC BY 4.0 |
| S3 | Sgobba S. (CERN), "Physics and measurements of magnetic materials", CERN-2010-004, pp. 39-63; arXiv:1103.1069 (2011) | CC BY 3.0 (arXiv licence) |
| S4 | Hust J.G., Lankford A.B., "Update of Thermal Conductivity and Electrical Resistivity of Electrolytic Iron, Tungsten, and Stainless Steel", NBS Special Publication 260-90 (1984). https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nbsspecialpublication260-90.pdf | US-government work (NBS), public domain |
| S5 | US 5,643,370 A, Huppi G.S. (Armco), "Grain oriented electrical steel having high volume resistivity and method for producing same", granted 1997-07-01. https://patents.google.com/patent/US5643370A/en | Expired, full lifetime. US patent text is not under copyright restriction. |
| S6 | US 5,308,411 A, Suga Y. et al. (Nippon Steel), "Ultrahigh silicon, grain-oriented electrical steel sheet and process for producing the same", granted 1994-05-03. https://patents.google.com/patent/US5308411A/en | Lapsed 2002 for non-payment, so not a full-term expiry: check against rule D-msj-1. Text is open. |
| S7 | US 12,451,737 B2, Murakawa T., Natori Y. (Nippon Steel), "Rotating electrical machine, stator core and rotor core set ...", granted 2025-10-21. https://patents.google.com/patent/US12451737B2/en | **ACTIVE** patent (expires about 2042). Text is open, and only the measured data are used here, not the claimed method. Flagged against rule D-msj-1. |
| S8 | US 5,116,436 A, Nishimoto A. et al. (NKK), "Method of making non-oriented electrical steel sheets having excellent magnetic properties", granted 1992-05-26 | Lapsed (non-payment). Text is open. |
| S9 | NETL (US DOE), "6.5% Silicon Steel Core Material (Non-Grain-Oriented) datasheet", Rev 0.1, Sept 2018. https://www.netl.doe.gov/sites/default/files/netl-file/Core-Loss-Datasheet---6_5-percent%5B1%5D.pdf | **Licence unclear.** The datasheet carries "© U.S. Department of Energy - NETL", and the work was done by the contractor AECOM under DE-FE0004000. NETL is a federal lab, but because of the copyright line, public-domain status is not confirmed. |
| S10 | NETL (US DOE), "3% Silicon Steel Core Material (Grain-Oriented) datasheet", Sept 2018. https://www.netl.doe.gov/sites/default/files/netl-file/Core-Loss-Datasheet---3-percent%5B1%5D.pdf (also OSTI 1604960, Rev.01) | Same flag as S9 |
| S11 | Ye D. et al., "Study on the Influence of Grain Size and Microstructure on the Mechanical Properties of Fe-6.5 wt%Si High Silicon Steel Prepared by CVD Method", *Crystals* 12(10), 1470 (2022). doi:10.3390/cryst12101470 | CC BY 4.0 |
| S12 | Rodriguez-Vargas B.R., Stornelli G., Folgarait P., Ridolfi M.R., Miranda Pérez A.F., Di Schino A., "Recent Advances in Additive Manufacturing of Soft Magnetic Materials: A Review", *Materials* 16(16), 5610 (2023). doi:10.3390/ma16165610 | CC BY 4.0 (licence link confirmed on the page) |
| S13 | Ferrara E., Appino C., Ragusa C., de la Barrière O., Fiorillo F., "Anisotropy of losses in grain-oriented Fe-Si", *AIP Advances* 11, 115208 (2021). doi:10.1063/5.0066131 | CC BY 4.0 (stated in the article) |
| S14 | Parent G. et al., "Determination of Specific Losses in the Limbs of an Epstein Frame Using a Three Epstein Frame Methodology Applied to Grain Oriented Electrical Steels", *Sensors* 16(6), 826 (2016). doi:10.3390/s16060826 | CC BY 4.0 |
| W1 | Wikipedia, "Electrical steel" (accessed 2026-12-13) | CC BY-SA 4.0 |
| W2 | Wikipedia, "Iron" | CC BY-SA 4.0 |
| W3 | Wikipedia, "Permeability (electromagnetism)" | CC BY-SA 4.0 |
| W4 | Wikipedia, "Electrical resistivity and conductivity" | CC BY-SA 4.0 |
| W5 | Wikipedia, "Steel" | CC BY-SA 4.0 |

## 1. Electrical resistivity at room temperature

### Formulas vs Si (and other alloying elements)

Units are µΩ·cm (1 µΩ·cm = 1e-8 Ω·m), and contents are in wt %.

- **F1 (S5, US 5,643,370, Eq. 1):** ρ = 9.2 + 12.2·%Si + 4.6·(%Mn + %Cr) + 2·%Cu + %Ni.
  - The patent text adds: "Typically, the volume resistivity is increased by about 10-13 micro-ohm-cm for each weight % of silicon"; Mn adds "4 to 6 micro-ohm-cm" per wt %.
  - Examples measured in the patent: 49, 58 and 61.4 µΩ·cm on GO heats. The patent also says Fe-Si reaches 63 µΩ·cm at 4.5 % Si.
  - Status: Q/F (empirical formula) plus M (heat values).
- **F2 (S7, US 12,451,737, Expression 2):** ρ ≈ 9.9 + 12.4·%Si + 6.6·%Mn + 10.0·%Al, described as "a rough estimate of room-temperature resistance". Status: F.
- **F3 (S1, Ma et al. 2023, Table III):**
  - Values: 0.5 % Si → 17.5; 1.5 % → 28.5; 2.8 % → 42.8; 3.2 % → 47.2; 6.5 % → 83.5 µΩ·cm.
  - Conditions: cold-rolled lab sheets annealed at 900 °C for 30 s. The 6.5 % sample is commercial JFE 10JNEX900.
  - **Caveat:** all five values lie exactly on ρ = 12 + 11·%Si (zero residual; my check). They were therefore probably computed from that standard empirical formula rather than measured. Treat them as Q/F, not M.

### Point values

| Grade | ρ | Conditions | Source | Type |
|---|---|---|---|---|
| Pure (electrolytic) iron | 105.0 nΩ·m (10.5 µΩ·cm) at 300 K; 79.0 nΩ·m at 250 K | NBS reference material RM 8420/8421, RRR 22.5 (range 20-25 gives 104.6-105.6 nΩ·m) | S4, Table 4.1 | M + recommended fit |
| Pure iron | 96.1 nΩ·m at 20 °C (infobox); 9.70e-8 Ω·m at 20 °C (table) | none stated | W2 (uncited); W4 (cites Serway, *Principles of Physics*) | Q |
| Low-carbon steel, AISI 1010 | 14.3e-8 Ω·m at 20 °C | cold drawn | W4, citing MatWeb | Q |
| 3 % Si | 4.72e-7 Ω·m | "example for 3 % Si" | W1 (uncited) | Q |
| GO electrical steel | 46.0e-8 Ω·m at 20 °C | none stated | W4, citing a JFE PDF | Q |
| Fe-Si, general | Si raises ρ "by a factor of about 5" | none stated | W1, citing Tong 2018 and Buschow 2001 | Q |
| 6.5 % Si | 83.5 µΩ·cm | see the F3 caveat | S1 | Q/F |

Formula F1 at selected Si contents (D):

| Si (wt %) | 0 | 0.5 | 1.0 | 1.5 | 3.0 | 3.2 | 6.5 |
|---|---|---|---|---|---|---|---|
| ρ (µΩ·cm) | 9.2 | 15.3 | 21.4 | 27.5 | 45.8 | 48.2 | 88.5 |

Formula F3 gives 12.0 at 0 % and 83.5 at 6.5 %. The two formulas differ by about 5 % at 6.5 % Si. A model input should list Mn and Al separately (F2).

## 2. Saturation polarisation J_s (T), room temperature

| Grade | J_s | Conditions | Source | Type |
|---|---|---|---|---|
| Pure iron | about 2.15 T, "not strongly influenced by purity" | iron grades | S3, §2.3 | Q (review) |
| Si steel, 3.5 % Si | "2 T for 3.5 % Si" | none stated | S3, §2.5 | Q |
| About 3 % Si | 2.03 T | none stated | S6, background text | Q |
| 6.5 % Si | 1.80 T | none stated | S6 | Q |
| 6.5 % Si, CVD, homogeneous (JFE) | **1.79 T** | 0.1 mm sheet; saturates above 20 kA/m | S2 | **M** |
| Si-gradient sheet (5.5 % average, 4.5 % core) | 1.86 T | same as above | S2 | M |
| 6.5 % Si (NETL cut core) | about 1.62 T | Anhysteretic fit: term m1 with n1 = 1, from 10 Hz loops. The drive was amplifier-limited, so this is not the true saturation value. | S9, Table 3 | F |
| 3 % GO (NETL cut core) | about 1.75 T | same as above | S10, Table 3 | F |
| GO vs NO | GO saturation "typically decreased by 5 %" | none stated | W1, citing Fu & Fan 2025 (*Metals*, CC BY) and Wang 2018 | Q |
| Low-carbon steel | NOT FOUND (open) | | | |
| 0.5-1.5 % Si (point value) | NOT FOUND (open) | Ma et al. (S1) state only that J_s falls with Si | | |

**D (linear interpolation of the points above):** J_s ≈ 2.15 − 0.054·%Si (T).
- This gives 2.12 T at 0.5 %, 2.07 at 1.5 %, 1.99 at 3 %, and 1.80 at 6.5 %.
- At 3 % it is within 0.04 T of the S6 value.
- It is my interpolation, not a published formula.

## 3. Relative permeability

| Grade | µr | Conditions | Source | Type |
|---|---|---|---|---|
| Iron, 99.95 %, H2-annealed | 200 000 (max) | Wikipedia marks it "better source needed"; cites HyperPhysics | W3 | Q, weak |
| Iron, 99.8 % | 5 000 | none stated | W3 (HyperPhysics) | Q |
| Pure iron, annealing practice | For high µmax, anneal at 925-1000 °C (above A3) and cool at < 5 °C/min. For high µ at B ≥ 1.2 T, anneal at ≤ 800 °C. µ drops in cold-worked material. | none | S3, §2.3 | Q |
| Carbon steel | 100 | at 0.002 T | W3 (HyperPhysics) | Q |
| Low-C steel 1010, annealing | Magnetic anneal at 815-980 °C for 1-6 h, furnace cool, 28 °C/h through 849-682 °C. Subject to magnetic ageing unless C, N, S < 20-30 ppm. | none | S3, §2.4 | Q |
| Electrical steel (4 % Si) | initial about 2 000, max 38 000 at about 1 T | none stated | W3, citing Kaye & Laby "Si steel" | Q |
| Electrical steel, general | 4 000-38 000 | none stated | W1 | Q |
| GO 3 % Si | µmax about 5×10^4, about 10× NO steel; Hc 4-10 A/m | none stated | S3, §2.6 | Q |
| NO Si steel | about 5×10^3 (implied: 10× below GO) | none stated | S3, §2.6 | Q/D |
| 3 % GO (NETL cut C-core, 0.30 mm) | fit parameter µr = 30 192 (B → 0) | Cut and gapped core, so this is an effective value | S10, Table 4 | F |
| 6.5 % NO (NETL cut core, 0.10 mm) | fit parameter µr = 62 848 (B → 0) | same as above | S9, Table 4 | F |
| 6.5 % Si | maximum permeability peaks at about 6.5 % Si (magnetostriction about 0) | none stated | S11, S2 | Q |

The NETL datasheets (S9, S10) give full anhysteretic B-H fit coefficients (Shane-Sudhoff form) and Steinmetz loss coefficients. These are ready-made model inputs, but carry the licence flag.

## 4. Thermal conductivity near room temperature

| Grade | λ (W/m·K) | Conditions | Source | Type |
|---|---|---|---|---|
| Electrolytic iron | **76.4 at 300 K** (76.0-76.7 for RRR 20-25); 81.5 at 250 K; 67.5 at 400 K | NBS RM 8420/8421 | S4, Table 4.1 | M + recommended fit |
| Pure iron | 80.4 | no temperature stated | W2 infobox (uncited) | Q |
| NO steel, Si 2.69 / Mn 0.20 / Al 0.30 (ρ_est 47.6 µΩ·cm) | **24.76** | Room temperature, 0.35 mm sheet. Laser-flash diffusivity × DSC heat capacity × density. | S7, Table 1, material A | M |
| NO steel, Si 4.08 / Mn 0.21 / Al 0.29 (ρ_est 64.8) | **17.58** | same | S7, material B | M |
| NO steel, Si 3.49 / Mn 2.49 / Al 1.48 (ρ_est 84.5) | **13.84** | same | S7, material D | M |
| Si 6.50 / Mn 2.49 / Al 1.48 (ρ_est 121.7) | **9.69** | same | S7, material W | M |
| NO stator sheet / rotor sheet, claimed range | 12-35 / 10-33 | none | S7 | Q (claim) |
| Low-carbon steel | NOT FOUND (open, measured) | Wikipedia "List of thermal conductivities" gives 36-54 for "carbon steel" from mixed engineering sources. | | Q, weak |
| 6.5 % Si without Mn/Al | NOT FOUND (open) | | | |

D, from the S7 data: λ·ρ/T ≈ 3.9-4.0×10^-8 W·Ω/K² for all four steels. So a practical estimate for an electrical steel is λ ≈ 4.0e-8 × T / ρ.

**Example (D):** a 3 % Si steel at 45.8 µΩ·cm and 293 K gives about 25.6 W/m·K.

For pure iron, S4 gives a lower Lorenz value of 2.67e-8, so do not apply 4.0e-8 below about 0.5 % Si.

Laminated stacks have a much lower conductivity through the stack. That source (Yamazaki et al. 2021) is CC BY-NC-ND and was rejected (see below).

## 5. Density (g/cm³)

| Grade | ρ_m | Source | Type |
|---|---|---|---|
| Pure iron | 7.874 at 20 °C | W2, citing Arblaster 2018 | Q |
| Steel, general | 7.75-8.05 | W5 | Q |
| 0.5 % Si | 7.70 | S1, Table I | Q (nominal) |
| 1.5 % Si | 7.85 | S1 (looks high: probably a nominal value for that grade) | Q |
| 2.8 % Si / 3.2 % Si | 7.65 / 7.65 | S1 | Q |
| 3 % Si | 7.65 | W1 (uncited) | Q |
| 6.5 % Si | 7.49 | S1 | Q |

## 6. Processing notes

- **Why high Si is hard to cold-roll.**
  - At high Si, Fe-Si forms the ordered B2 and D0₃ phases on cooling (B2 by nearest-neighbour pairing from disordered A2, then D0₃ as Si rises). The ordered phases cause severe brittleness and limit workability at low temperature (S12, Materials 2023, CC BY, citing its refs [39, 42, 43, 143]).
  - Above about 4 % Si, ductility falls so far that thin sheet cannot be made by ordinary rolling (S2).
  - Practical commercial alloys stay at or below about 3.2 % Si because higher Si makes cold rolling brittle (W1, citing Tong 2018).
  - S3 (Fig. 4) calls 3.5 % Si the "upper industrial limit".
  - S6 calls high-Si steel "difficult to cold-roll because of its high fragility", with rollability deteriorating "significantly" above 7.1 % Si.
- **How 6.5 % Si sheet is made.**
  - Commercial 6.5 % Si sheet (JFE/NKK) is made by CVD siliconizing of 3 % Si non-oriented sheet (S2, citing Yamaji 1994 and Haiji 1996).
  - SiCl4 carried in N2 reacts with the strip (SiCl4 + 5Fe → Fe3Si + 2FeCl2↑). A diffusion anneal in N2 then homogenises the Si (S11).
  - In the S11 lab procedure: 3 % Si Baosteel sheet 0.3 mm thick, high-purity N2, 1200 °C, 60 s reaction plus 140 s diffusion, then rapid N2 cooling.
  - Process window per S11: above about 1023 °C (FeCl2 volatilisation) and no higher than 1230 °C. About 6.5 % Si is reached above 1050 °C by adjusting time.
  - S11 also notes that CVD is the only route industrialised so far, and that it is costly.
- **Decarburising and final annealing of NO steel.**
  - C is kept at or below 0.005 % by annealing in a decarburising atmosphere such as hydrogen (W1, citing Sidor & Kovac 2005).
  - Mechanism: Fe + C + 2H2 → Fe + CH4; H2 also removes O, S and N as H2O, H2S and NH3. Purification can run as high as 1475 °C (S3).
  - Concrete open conditions found:
    - GO steel decarburising (S5): humidified H2-N2, peak 815-880 °C reached in about 60 s, pH2O/pH2 = 0.15-0.25.
    - Fully processed NO steel, final anneal: 800-1050 °C (S8; slab C ≤ 0.0050 %, so no decarburising step is needed); 800 °C for 30 s in the S7 examples; 900 °C for 30 s in S1.
    - Hot-band anneal (S8): N2 with > 5 % H2; example 75 % H2 / 25 % N2 at 850 °C for 3 h.
  - **NOT FOUND (open):** an NO-specific decarburising schedule (temperature, dew point, time) for semi-processed NO steel. The Slovenian NO decarburisation paper (840 °C, wet H2, pH2O/pH2 = 0.03, 15 min) is "rights reserved", so it is rejected.

## 7. Grain-oriented anisotropy

- **Texture and direction (S3, S13).**
  - GO sheet has Goss texture (110)[001]: the easy axis [001] lies along the rolling direction (RD), and the transverse direction (TD) is [110].
  - Conventional GO has about 7° dispersion; HGO has about 3°.
  - The hardest direction is near 54.7-55° from RD ([111] in the sheet plane). Above about 54.7°, the harder 90°-domain-wall processes of the [100]/[010] phases come in.
  - Losses at any angle θ can be modelled as a linear combination of the RD and TD behaviour (S13, M on HGO M2H 0.289 mm strips cut 0-90° in 15° steps, 1-300 Hz). The numbers are in the figures only.
- **Flux density (W1, citing Fu & Fan 2025, *Metals*, CC BY).** Flux density is about 30 % higher in the coil rolling direction than in NO steel; saturation is about 5 % lower.
- **Permeability (S3).** GO µmax is about 5×10^4, roughly 10× NO steel.
- **Anisotropy ratio (S14, CC BY).** "the anisotropy ratio can reach values up to 20,000". The quantity is not stated, but is presumably permeability RD/TD. Use with caution.
- **NO steel (W1).** CRNGO (2-3.5 % Si) has "similar properties in all directions".
- **NOT FOUND (open, numeric):** tabulated TD/RD values of B800 or W/kg for a named GO grade, beyond the S13 figures.

## Rejected (not open or NC)

- Ouyang et al., "Review of Fe-6.5 wt%Si high silicon steel", JMMM 481 (2019), doi:10.1016/j.jmmm.2019.02.089: Elsevier. It is listed on OSTI (Ames Lab, a contractor-operated lab), but no open licence was found. It is the best review of 6.5 % Si; flag it if Dustin wants it.
- Zhang et al., PNAS 2022 (Fe-Si thermal conductivity): CC BY-NC-ND.
- Yamazaki, Kurosaki, Wakisaka, *Tetsu-to-Hagane* 107 (2021), stack thermal conductivity: CC BY-NC-ND. It gives useful values: λ in-plane about 21-23, through-stack 2.8-10.3 W/m·K for 35A300.
- Steiner Petrovič et al., *Materiali in tehnologije* 35 (2001): rights reserved.
- JFE Steel technical report 031-04: copyright JFE.
- US 3,127,289 (Armco 1964; decarburising steel coil at 1250-1350 °F, i.e. about 677-732 °C, in wet H2-bearing gas with effluent H2:H2O = 2-3.5): open and expired, but not electrical-steel specific. Kept as background only.

## 8. Hysteresis loss, loss-separation coefficients and coercivity (added on coordinator request)

### Additional source key

| Key | Source | Licence / status |
|---|---|---|
| S15 | Wang Q. et al. (Coombs group), "Optimisation and loss analyses of pulsed field magnetisation in a superconducting motor with cryocooled iron cores", *Supercond. Sci. Technol.* (2025). doi:10.1088/1361-6668/ada830 | CC BY 4.0 (stated). The arXiv preprint 2412.01679 is non-exclusive licence only, so cite the IOP version. |
| S16 | pyleecan, `pyleecan/Data/Material/M400-50A.json` (saved by pyleecan 1.3.8, 2022-04-20). https://github.com/Eomys/pyleecan (HEAD 1e940df9) | Apache-2.0 (repo licence). **The provenance of the loss and B-H numbers is not stated in the file**; they are presumably a datasheet transcription. |
| S17 | López-Granados N.M., Gutiérrez-Castañeda E.J., Salinas-Rodríguez A., "Effect of Cold Rolling Prior to Annealing on the Grain Size-Energy Losses Relationship in a Low Carbon Grain Non-Oriented Semi-Processed Electrical Steel", *Metals* 12(7), 1211 (2022). doi:10.3390/met12071211 | CC BY 4.0 |
| S18 | Paltanea G., Manescu V., Antoniac A., Nemoianu I.V., Gavrila H., "Mechanical and Magnetic Properties Variation in Non-Oriented Electrical Steels with Different Cutting Technology: A Review", *Materials* 17(6), 1345 (2024). doi:10.3390/ma17061345 | CC BY 4.0 |
| S19 | Satpute N., Dhoka P., Iwaniec M., Jabade S., Karande P., "Manufacturing of Pure Iron by Cold Rolling and Investigation for Application in Magnetic Flux Shielding", *Materials* 15(7), 2630 (2022). doi:10.3390/ma15072630 | CC BY 4.0 (confirmed on the page) |
| S20 | Lu X., Yuan X., Chai R., Fan L., Dong L., "Effect of Annealing Temperature on Recrystallization Behavior of 0.25 mm Thin-Gauge Non-Oriented Electrical Steel", *Metals* 16(11), 1267 (2026). doi:10.3390/met16111267 | CC BY 4.0 |
| S21 | Leuning N. et al., "Material Design for Low-Loss Non-Oriented Electrical Steel for Energy Efficient Drives", *Materials* 14(21), 6588 (2021). doi:10.3390/ma14216588 | CC BY 4.0 |
| W6 | Wikipedia, "Coercivity" | CC BY-SA 4.0 |

### 8a. Loss-model coefficients

**Bertotti coefficients, NO 0.35 mm grades (S15, Table 3, room temperature)**

Model: P = K_h·f·B^α + K_c·(f·B)² + K_e·(f·B)^1.5, in W/kg, with B peak in T and f in Hz.
- α = 2 for all three grades.
- K_c is classical: π²σd²/(6·ρ_mass). It reproduces 5.06e-5 for σ = 1.92e6 S/m, d = 0.35 mm, 7650 kg/m³ (my check).

| Grade | σ (S/m) | K_h | K_c | K_e | Origin |
|---|---|---|---|---|---|
| M235-35A | 1.92e6 | 2.00e-2 | 5.09e-5 | 1.46e-3 | cited to S15's ref [28] |
| M270-35A | 1.92e6 | 2.20e-2 | 5.06e-5 | 1.37e-3 | fitted by the authors (Motor-CAD) to data interpolated between M235 and M330 |
| M330-35A | 2.29e6 | 2.62e-2 | 6.06e-5 | 1.24e-3 | cited to S15's ref [28] |

- The paper also gives 77 K values. For example, M270-35A at 77 K: K_h 2.32e-2, K_c 5.87e-5, K_e 1.65e-3.
- Type: Q/F.
- The B and f range of the fit is not stated in the table. The machine study runs at power frequency.

**Steinmetz coefficients (NETL cut cores, S9/S10, flagged licence)**

Model: P_w = k_w·(f/1 Hz)^α·(B/1 T)^β in W/kg, using the pre-impregnation mass. Type: F, fitted to M (CLTS measurements, near room temperature).

| Core | Waveform | k_w | α | β |
|---|---|---|---|---|
| 3 % GO, 0.30 mm | sine | 9.930e-4 | 1.578 | 1.920 |
| 3 % GO, 0.30 mm | 50 % duty | 9.285e-4 | 1.560 | 1.968 |
| 6.5 % NO, 0.10 mm | sine | 6.640e-3 | 1.154 | 1.803 |
| 6.5 % NO, 0.10 mm | 50 % duty | 3.857e-3 | 1.247 | 2.008 |

- The sheets also give coefficients for 10 % and 30 % duty sawtooth and trapezoidal waveforms.
- Validity ranges are shown only in figures. The amplifier limits were ±75 V and ±6 A, so high B was not reached at high f.
- The 6.5 % datasheet states hysteresis dominates below about 60 Hz; the 3 % GO datasheet states below about 5 Hz.
- Because these are cut C-cores, the values include gap and cut-edge effects.

**pyleecan M400-50A.json (S16), as requested**

- **Fields present:**
  - `mag.LossData` (ImportMatrixVal): 92 rows of [f (Hz), B (T peak), P (W/kg)].
  - `mag.BH_curve`: 44 points, 0-170 kA/m.
  - `mag.ModelBH` {Bmax 2.31, delta 100, Hmax None}.
  - `mag.mur_lin` 2500.
  - `mag.Wlam` 0.0005 m.
  - `elec.rho` 4.6e-7 Ω·m.
  - `struct.rho` 7650 kg/m³.
  - `HT.lambda_x/y/z` = 1 (a placeholder, not real data).
- **No Bertotti or Steinmetz coefficients are stored.** pyleecan fits its loss model from LossData at run time.
- The B-H curve keeps rising to 2.30 T at 170 kA/m, which is above any credible J_s + µ0H for a 3 % Si class steel (about 2.0 + 0.21 T). Treat the tail above about 1.9 T as extrapolated, not measured.
- **LossData excerpt (W/kg):**

| f (Hz) | 0.5 T | 1.0 T | 1.5 T | 1.8 T |
|---|---|---|---|---|
| 50 | 0.46 | 1.49 | 3.57 | 5.47 |
| 100 | 1.27 | 4.15 | 9.82 | n/a |
| 200 | 3.33 | 11.7 | 28.3 | n/a |
| 400 | 9.37 | 35.9 | 91.7 | n/a |
| 1000 | 39.0 | 173.3 | 488.4 | n/a |
| 2500 | 172 | 899 | n/a (data run to 1.4 T: 2130) | n/a |

- Full table: 50 Hz at 0.1-1.8 T; 100-1000 Hz at 0.1-1.5 T; 2500 Hz at 0.1-1.4 T.
- **D (my Bertotti least-squares fit to S16, relative error weighting):**

| Fit range | α | k_h | k_e | k_exc | RMS error | Max error |
|---|---|---|---|---|---|---|
| f ≤ 400 Hz, B 0.1-1.5 T | 1.87 | 2.01e-2 | 1.52e-4 | 6.3e-4 | 7 % | 22 % (at 0.1 T) |
| f ≤ 1000 Hz, B ≤ 1.5 T | 1.90 | 2.18e-2 | 1.33e-4 | 6.6e-4 | 9 % | not stated |
| 50-200 Hz, B 0.5-1.5 T | 2.60 | 1.01e-2 | 8.6e-5 | 2.3e-3 | 4 % | not stated |

- The classical k_e = π²d²/(6ρρ_m) = 1.17e-4 for 0.5 mm, ρ = 4.6e-7 Ω·m, 7650 kg/m³. This is consistent with the fitted k_e.
- Loss-separation coefficients are not unique: k_h, α and k_exc trade off against each other. Quote the fit range alongside any coefficients you use.

**Low-carbon steel and pure iron loss-separation coefficients: NOT FOUND (open).**

### 8b. Coercivity H_c (A/m)

| Grade / state | H_c | Conditions | Source | Type |
|---|---|---|---|---|
| Pure iron, electrodeposited, cold rolled, H2-annealed (980 °C, 30 min) | **52** | Loop to only 600 A/m (minor loop), 60 s cycle, IEC 60404-4. 99.8 % Fe. Other values: µmax 7818, Br 1.14 T, ρ 9.65e-8 Ω·m. | S19, Table 5 | M |
| Iron (99.95 %), H2-annealed | about 4 A/m (0.05 Oe) | Appears via the HyperPhysics table (not an open source) and the W6 range "iron filings 4-37 400 A/m" | W6 | Q, weak |
| Low-C, low-Si semi-processed NO steel (C 0.03, Si 0.38, Mn 0.59, Al 0.22) | absolute values NOT given; **H_c rises about 75 % above the initial state as cold deformation increases**, and annealing lowers it | VSM loops | S17 | M (relative) |
| Low-C steel, annealed vs cold-worked, absolute | NOT FOUND (open) | | | |
| Electrical steel, general | 32-72 | Wikipedia's reference is a dead cartech link | W6 | Q, weak |
| NO 3.53 % Si + 0.73 Al, 0.25 mm, annealed 950 °C for 3 min in N2 | **62.64** | Other values: Br 515 mT, B50 1.865 T, P1.0/400 = 10.85 W/kg | S20 | M |
| NO 2.4 % and 3.2 % Si (grain sizes 15-332 µm) | No numbers; states that larger grains lower H_c | | S21 | M (qualitative) |
| GO 3 % Si | **4-10** | | S3 | Q |
| 1 % Si | NOT FOUND (open) | | | |
| 6.5 % Si | NOT FOUND (open) | Sandia SAND2023-11031J reports 102-124 A/m for hybrid cutting-extrusion sheet, but it is a contractor-authored accepted manuscript with government-use licence only, so it is **not open**. | | |

**How cold work raises H_c and hysteresis loss (open sources):**
- **S17.**
  - 5 % cold strain raises losses about 10 %, and 20 % strain raises them about 50 %.
  - Hysteresis loss (VSM to 2.1 T, quoted at 50 Hz): 3.4 W/kg as received, 6.7 W/kg after 20 % deformation, 2.1-2.2 W/kg after 20 % deformation plus an 850 °C anneal (1 h in air).
  - The paper's earlier MRS work found hysteresis loss rising 1.2-2.0× for 5-20 % reduction.
- **S3.** Initial and maximum permeability drop in cold-worked iron; annealing restores them (see §3).
- **S18.** Dislocations from punching pin domain walls (magnetic hardening). Laser-cut 2 % Si NO steel showed the highest H_c. On M400-65A strips, punched samples have about 2× the hysteresis energy of waterjet-cut ones (about 35 vs 17 mJ/kg per cycle, as reported).

### 8c. Hysteresis energy per cycle

| Grade | W_h | Conditions | Source | Type |
|---|---|---|---|---|
| M350-50A rings | **about 240 J/m³ untreated, about 130 J/m³ annealed** | Quasi-DC. B_peak not stated in the review. | S18, citing Füzer et al. | M (secondary) |
| Low-C NO steel (S17) | 3.4 W/kg ÷ 50 Hz = 0.068 J/kg ≈ 0.53 kJ/m³ (D, assuming 7850 kg/m³) | Loop to saturation (2.1 T), so a major loop, not 1-1.5 T | S17 | D from M |
| M400-50A | 50 Hz loss ÷ f, an upper bound that includes eddy loss: 1.0 T → 0.0298 J/kg (228 J/m³); 1.5 T → 0.0714 J/kg (546 J/m³) | | S16 | D |
| M400-50A, hysteresis part only | k_h·B^α from the fit above: about 154 J/m³ at 1.0 T, about 328 J/m³ at 1.5 T | | S16 fit | D |
| M270-35A | K_h·B²: 168 J/m³ at 1.0 T, 379 J/m³ at 1.5 T (7650 kg/m³) | | S15 | D |
