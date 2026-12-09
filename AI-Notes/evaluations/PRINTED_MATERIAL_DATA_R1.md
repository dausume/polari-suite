# Printed material data R1: cited values for the gaps fastening and the beam study named

Date 2026-11-28. Framework worktree `/home/dausume/mech-app/framework`, branch `econ/mech-app-20261126` (base
`3554c69ea`). Nothing was committed. Slice tag in code: **cite-1**.

## What changed in the code

- `modules/mech/custom/material_printing.py`: `cited_printed_values()` holds the printed PLA, PETG, ABS and ASA values
  below, plus ASA and ABS thermal values and the ASA density. Each source string gives its URL and "read 2026-11-28".
  Each note quotes the figure, gives the SI conversion, the range read across sources, and how the specimen orientation
  maps to the condition.
- `modules/mech/custom/material_core.py`: `CITED_VALUES` holds the aluminium values. `core_seed_rows` now adds the
  cited sections **before** the priors (`add_sections(..., governing=True)`).
  - The seed already kept the first row for a given value name, so for the same material, key and condition the cited
    row governs. `material_view.value` then returns it, because only one row exists per name.
  - The prior it shadows is written into the cited row's notes as `[supersedes the knob prior value ...]`.
  - No prior entry was removed. `PRINT_FACTORS`, `printed_sections`, `ASA_BULK` and `NEW_MATERIALS` are unchanged. They
    still supply every key and condition with no source: `poissonsRatio` in every printed condition, and the moulded
    bulk values.
- No analysis code was changed. No vocabulary key and no coverage requirement was added.

Orientation mapping, used for every entry:
- **printed-XY**: specimens loaded along an axis in the layer plane. That covers the Prusament "Horizontal" (flat) and
  "Vertical xz" (on edge) specimens, the Polymaker and Bambu "X-Y" specimens, the Ultimaker "printed in the XY plane"
  specimens, and the ASTM D695 "X/Y-axis" cylinders.
- **printed-Z**: specimens loaded along the build direction, across the layers. That covers the Polymaker and Bambu
  "Z" (upright) specimens, the ASTM D695 "Z-axis" cylinders, and the cubes loaded "along the Z-axis".

How a value was picked:
- Where sources differ, the **lowest** value read is entered, and the range is given in the note and in the table below.
- One brand at one print setting is not the material's value. Brand and settings go in the value's `conditions`.

## Evidence table

All sources were opened and read on 2026-11-28. PDFs were downloaded and converted with `pdftotext`; HTML pages were
fetched and their text extracted. "Entered" gives the value-row name that now governs.

| # | value entered (SI) | source, URL | figure as stated | standard | conditions that matter | entered as |
|---|---|---|---|---|---|---|
| 1 | pla printed-XY E = **2.3e9 Pa** | Prusa Polymers, Prusament PLA TDS v1.1 (27-07-2022), copy at https://www.matterhackers.com/r/xFvGl8 | "Tensile Modulus [GPa] Horizontal 2.3 ± 0.1, Vertical xz 2.4 ± 0.1" | ISO 527-1 | i3 MK3, 0.20 mm layers, 2 perimeters, 100 % rectilinear infill, 215/60 °C | `pla#elastic@printed-XY:youngsModulus`, cited. Range read 2.3–3.43 GPa (UltiMaker 2346.5 MPa, Bambu 2680, Polymaker 3426.9). Replaces the knob 3.325e9 |
| 2 | pla printed-XY tensile = **39e6 Pa** | Bambu Lab PLA Basic TDS V2.0, https://cdn.shopify.com/s/files/1/0380/5149/files/Bambu_PLA_Basic_Technical_Data_Sheet.pdf | "Tensile Strength (X-Y) 39 ± 2 MPa" | ISO 527, GB/T 1040 | 220/35 °C, 200 mm/s, 100 % infill, annealed and dried 55 °C 8 h | `pla#strength@printed-XY:tensileStrength`, cited. Range 39–52.3 MPa (UltiMaker yield 49.5, Prusament yield 51, Polymaker 52.3). Replaces the knob 51e6 |
| 3 | pla printed-Z E = **2.16e9 Pa** | Bambu PLA Basic TDS V2.0 (as 2) | "Young's Modulus (Z) 2160 ± 90 MPa" | ISO 527 | as 2 | `pla#elastic@printed-Z:youngsModulus`, cited. Range 2.16–3.06 GPa (Polymaker 3064.9). Replaces the knob 2.8e9 |
| 4 | pla printed-Z tensile = **35e6 Pa** | Bambu PLA Basic TDS V2.0 (as 2) | "Tensile Strength (Z) 35 ± 3 MPa" | ISO 527 | as 2 | `pla#strength@printed-Z:tensileStrength`, cited. Range 35–40.5 MPa (Polymaker 40.5 ± 0.5). Prusament's "Interlayer Adhesion 17 ± 3 MPa" (Prusa Polymers in-house method) is **not** used: it is a different test, but it is quoted in the note as a warning. Replaces the knob 33e6 |
| 5 | pla printed-XY compressive = **26.87e6 Pa** | Pastor-Artigues et al., Materials 2020 13(1):15, doi:10.3390/ma13010015, Table 5, https://pmc.ncbi.nlm.nih.gov/articles/PMC6981541/ | "Compressive yield point strength (ASTM D695)", means: prism L=2a 26.87 (SD 1.92), cylinder L=2D 41.86, prism L=4a 34.02, cylinder L=4D 43.77 MPa | ASTM D695-02a | BCN3D Sigma, BCN3D PLA 2.85 mm, 90 % infill, 0.1 mm layers, 205 °C, raster 45°; layers "oriented in the direction of the stresses" | `pla#strength@printed-XY:compressiveStrength`, cited. The lowest specimen type is entered; range 26.9–43.8 MPa. Compressive yield (the peak before softening) is used as the strength. New: there was no prior |
| 6 | pla printed-Z compressive = **78.06e6 Pa** | Amza et al., Polymers 2021 13(23):4132, doi:10.3390/polym13234132, Table 3, https://pmc.ncbi.nlm.nih.gov/articles/PMC8659210/ | "Compressive str. PLA (Control) 78.06 ± 0.55" | none named (15 mm cubes, 1 mm/min, "along the Z-axis") | Ender-3, Fillamentum PLA Extrafill, 100 % grid infill ±45°, 0.2 mm layers, 205/45 °C | `pla#strength@printed-Z:compressiveStrength`, cited but **is_prior=True**. A cube (L/D = 1) with no standard overstates strength because of platen friction, so it grades provisional |
| 7 | pla printed-XY creep rupture = **15e6 Pa at 1.18 h, 25 °C** | Waseem et al., Polymers 2020 12(12):2962, doi:10.3390/polym12122962, Table 3, https://pmc.ncbi.nlm.nih.gov/articles/PMC7764475/ | "constant stress of 15 MPa", "constant room temperature, i.e., 25 °C"; rupture times 1.176–2.250 h (39 runs; 1.176–2.240 h at 100 % infill) | ASTM D2990 specimen geometry | MakerBot, printed "in a flat orientation", layers 0.1–0.3 mm, infill 10–100 % | `pla#strength@printed-XY:creepRuptureStrength`, cited, with its stress, time and temperature in `conditions`. A single stress, temperature and roughly 1 h timescale. It shows that 15 MPa sustained is far too much and gives **no** long-term allowable. The paper's creep-rate column (0.06–0.11 "1/s") is not entered. The `creep` requirement stays invalid (no `creepModulus`) |
| 8 | petg printed-XY E = **1.46e9 Pa** | Bambu Lab PETG Basic TDS V2.0, https://cdn.shopify.com/s/files/1/0380/5149/files/Bambu_PETG_Basic_Technical_Data_Sheet.pdf | "Young's Modulus (X-Y) 1460 ± 190 MPa" | ISO 527, GB/T 1040 | 255/70 °C, 150 mm/s, 100 % infill, annealed and dried 65 °C 8 h | `petg#elastic@printed-XY:youngsModulus`, cited. Range 1.46–2.12 GPa (Prusament 1.5 / 1.6, Polymaker PolyLite PETG 2116.8). Replaces the knob 1.995e9 |
| 9 | petg printed-XY tensile = **47e6 Pa** | Prusa Polymers, Prusament PETG TDS v1.1 (16-02-2022), https://storage.googleapis.com/prusa3d-content-prod-14e8-wordpress-prusament-prod/2023/10/9f8d2165-tds_prusament-petg_n_en.pdf | "Tensile Yield Strength [MPa] Horizontal 47 ± 2, Vertical xz 50 ± 1" | ISO 527-1 | i3 MK3, 0.20 mm, 100 % rectilinear, 250/80 °C | `petg#strength@printed-XY:tensileStrength`, cited. Range 47–50.8 MPa (Bambu 48, Polymaker 50.8). Replaces the knob 45.05e6 |
| 10 | petg printed-Z E = **1.12e9 Pa** | Bambu PETG Basic TDS V2.0 (as 8) | "Young's Modulus (Z) 1120 ± 130 MPa" | ISO 527 | as 8 | `petg#elastic@printed-Z:youngsModulus`, cited. Range 1.12–1.90 GPa (Polymaker 1898.7). Replaces the knob 1.68e9 |
| 11 | petg printed-Z tensile = **39e6 Pa** | Bambu PETG Basic TDS V2.0 (as 8) | "Tensile Strength (Z) 39 ± 3 MPa" | ISO 527 | as 8 | `petg#strength@printed-Z:tensileStrength`, cited. Range 39–42.8 MPa (Polymaker V5.4; its older V5.2 sheet said 13.4 MPa according to the search summary, which was not opened). Prusament "Interlayer Adhesion 18 ± 4" is quoted, not used. Replaces the knob 29.15e6 |
| 12 | petg printed-XY compressive = **34.51e6 Pa** | Mercado-Colmenero & Martín-Doñate, Polymer Testing 2024, doi:10.1016/j.polymertesting.2024.108389, Table 7 (read in the author copy https://arxiv.org/pdf/2508.13164) | "X/Y-axis printed specimens", ultimate stress: concentric 43.24, zig-zag 34.51, lines 0/90 36.24, lines ±45 40.05 MPa | ASTM D695-15 | cylinders 50.8 mm high, Ultimaker S5, Smart Materials 3D PETG, 100 % infill, 0.15 mm layers, 235/70 °C, 48 mm/s | `petg#strength@printed-XY:compressiveStrength`, cited, lowest infill pattern. Range 34.5–43.2 MPa. New |
| 13 | petg printed-Z compressive = **27.15e6 Pa** | as 12, Table 6 | "Z-axis printed specimens", ultimate stress: concentric 33.53, zig-zag 39.02, lines 27.15 MPa | ASTM D695-15 | as 12 | `petg#strength@printed-Z:compressiveStrength`, cited. Range 27.2–39.0 MPa. Amza (cube, along Z, PrimaSelect PETG) gave 65.94 ± 9.0. New |
| 14 | abs printed-XY E = 2.2466e9 Pa; tensile 33.4e6 Pa | Polymaker PolyLite ABS TDS V5.5, https://cdn.shopify.com/s/files/1/0548/7299/7945/files/PolyLite_ABS_TDS_EN_V5.4.pdf?v=1731955200 | "Young's modulus (X-Y) 2246.6 ± 58.2 MPa", "Tensile strength (X-Y) 33.4 ± 0.6 MPa" | ISO 527, GB/T 1040 | 260/90 °C, 90 °C chamber, 2 shells, 3 top/bottom layers, 100 % infill | `abs#elastic@printed-XY:youngsModulus`, `abs#strength@printed-XY:tensileStrength`, cited. Only one ABS sheet could be opened. Replaces the knobs 2.09e9 / 35.7e6 |
| 15 | abs printed-Z E = 2.0809e9 Pa; tensile 29.7e6 Pa | as 14 | "Young's modulus (Z) 2080.9 ± 92.7 MPa", "Tensile strength (Z) 29.7 ± 0.3 MPa" | ISO 527 | as 14 | `abs#...@printed-Z:...`, cited. Replaces the knobs 1.76e9 / 23.1e6 |
| 16 | abs Tg 101 °C, Vicat 104 °C, HDT 98 °C at 1.8 MPa | as 14 | "Glass transition temperature DSC, 10 °C/min 101 °C"; "Vicat ISO 306 104 °C"; "HDT ISO 75 1.8MPa 98 °C" (0.45 MPa: 100 °C) | DSC / ISO 306 / ISO 75 | filament/specimen as 14 | `abs#thermal:glassTransition`, `:vicatSoftening`, `:heatDeflection` (load in `conditions`), cited. New |
| 17 | asa printed-XY E = 1.6e9 Pa; tensile 42e6 Pa | Prusa Polymers, Prusament ASA TDS v1.1 (20-05-2024), https://storage.googleapis.com/prusa3d-content-prod-14e8-wordpress-prusament-prod/2024/05/bc8551ef-tds_prusament-asa_2024_en.pdf | "Tensile Modulus [GPa] Horizontal 1.6 ± 0.1, Vertical xz 1.7 ± 0.1"; "Tensile Yield Strength [MPa] Horizontal 42 ± 1, Vertical xz 45 ± 2" | ISO 527-1 | i3 MK3S, 0.20 mm, 100 % rectilinear, 265/110 °C | `asa#...@printed-XY:...`, cited. Range E 1.6–2.38 GPa, strength 42–45 MPa (Polymaker ASA 2379 / 43.8). Replaces the knobs 2.185e9 / 38.25e6 |
| 18 | asa printed-Z E = 1.965e9 Pa; tensile 32e6 Pa | Polymaker ASA TDS (tested on PolyLite ASA PF01046), https://cdn.shopify.com/s/files/1/0548/7299/7945/files/PolyLite_ASA_TDS_EN_V5.4.pdf?v=1731955208 and the same table at https://wiki.polymaker.com/.../abs-asa/polymaker-tm-asa | "Young's modulus (Z) 1965 ± 136 MPa", "Tensile strength (Z) 32 ± 1.8 MPa" | ISO 527 | 260/90 °C, 90 °C chamber, 100 % infill | `asa#...@printed-Z:...`, cited. The only Z values read. The printed-Z E (1965) is above the printed-XY E (1600): the two come from different brands, and the lowest per condition is kept. Prusament "Interlayer Adhesion 11 ± 1" is quoted, not used. Replaces the knobs 1.84e9 / 24.75e6 |
| 19 | asa Tg 98 °C; Vicat 105 °C; HDT **86 °C at 1.8 MPa**; density 1070 kg/m³ | Polymaker ASA (Tg, Vicat), Prusament ASA (HDT, density) | Polymaker "Glass transition temp. DSC 10 °C/min 98 °C", "Vicat ISO 306 105 °C", "HDT ISO 75 1.8MPa 100 °C, 0.45MPa 103 °C"; Prusament "HDT (0.45 MPa) 93, (1.80 MPa) 86, ISO 75", "Density 1.07 g/cm³ ISO 1183" | DSC / ISO 306 / ISO 75 / ISO 1183 | — | `asa#thermal:*` cited (new); `asa#physical:density` cited, replacing the knob 1070 with the same number. No maximum service temperature is stated by either sheet, so it stays absent |
| 20 | aluminium-6063 (T5, unconditioned) shear = **89.63e6 Pa** | Aluminum Association, Aluminum Construction Manual, *Specifications for Aluminum Structures* (2nd printing 1968, incorporated in 24 CFR 200 S), Table 3.3.1a, https://law.resource.org/pub/us/cfr/ibr/001/aa.construct.manual.1967.pdf | row "6063-T5 Extrusions up thru 0.500 [in]: Ftu 22, Fty 16, Fcy 16, Fsu 13, Fsy 9, Fbu 46, Fby 26 ksi"; minimum expected | AA specification | extrusions ≤ 0.500 in (over 0.500: Fsu 12 ksi) | `aluminium-6063#strength:shearStrength` = 13 ksi × 6.894757 = 89.63 MPa, cited. The ASM/MatWeb "AA; Typical" figure of 117 MPa is higher, so the minimum is entered. This is an old edition: the current Aluminum Design Manual was not read |
| 21 | aluminium-6063 T6 shear = **131.0e6 Pa** | as 20 | row "6063-T6 Extrusions All: Ftu 30, Fty 25, Fcy 25, Fsu 19, Fsy 14, Fbu 63, Fby 40 ksi" | AA specification | all thicknesses | `aluminium-6063#strength@T6:shearStrength` = 19 ksi = 131.0 MPa, cited. ASM/MatWeb typical: 152 MPa (22000 psi), read at https://www.aerospacemetals.com/wp-content/uploads/2023/06/Aluminum-6063-T6.pdf |
| 22 | aluminium-6060 T66 yield 150e6 Pa, tensile 195e6 Pa | EN 1999-1-1 Table 3.2b and EN 755-2 Table 37 as reproduced in R. Gitter (GDA), "Design of Aluminium structures: Selection of Structural Alloys", Brussels 2008, Tables A.3/A.4, https://www.is-argebau.de/Dokumente/42310430.pdf | Table 3.2b row 6060 T66 EP 3 < t ≤ 25: f_o 150, f_u 195 N/mm² (t ≤ 3: 160 / 215); EN 755-2 extruded profile T66 3 < e ≤ 25: Rm 195, Rp0,2 150 | EN 1999-1-1 / EN 755-2 | extruded profiles 3–25 mm | `aluminium-6060#strength@T66:*`, cited. Same numbers as before, but the temper label the old prior asked to verify is now confirmed, so `is_prior` is now False |
| 23 | aluminium-6060 T66 shear = 86.60e6 Pa; T5 shear = 69.28e6 Pa | EN 1999-1-1 §6.2.6, "V_Rd = A_v f_o / (√3 γ_M1)", quoted in European Aluminium, *Introduction to Eurocode 9 with worked examples* (Nov 2020) p. 40, https://european-aluminium.eu/wp-content/uploads/2022/08/design-of-aluminium-structure-introduction-to-eurocode-9-with-worked-examples-1.pdf | f_o / √3 | EN 1999-1-1 6.2.6 | f_o of row 22 (150) and of the T5 row held (Hydro, 120 MPa, t ≤ 5) | `aluminium-6060#strength@T66:shearStrength` and `@T5:shearStrength`, **derived**. This is a shear *yield* standing in for the ultimate, so it is conservative. Grades provisional |

Read and confirmed, but not entered:
- **ASM/MatWeb 6063-T6.** AA typical values: Ftu 241, Fty 214 MPa. This confirms the `aluminium-6063@T6` priors (214 / 241, flagged "as remembered"). They were left as priors because the conservative values are the AA 1967 minima (Fty 25 ksi = 172.4 MPa, Ftu 30 ksi = 206.8 MPa). Replacing them would change bars in the beam study, which is Dustin's call.
- **Bearing and compressive yield of 6063.**
  - 6063-T5: Fcy 16 ksi = 110.3 MPa; Fbu 46 ksi; Fby 26 ksi (e/D = 2).
  - 6063-T6: Fcy 25 ksi, Fbu 63 ksi, Fby 40 ksi. ASM typical T6: bearing ultimate 434 MPa, bearing yield 276 MPa (e/D = 2.0).
  - Not entered, because the vocabulary has no bearing or compressive-yield key and no analysis reads one.
- **Compression creep of a screw joint** (Amza 2021, §3.4, "practical compression creep"). An M6 at 5.07 N·m (2816 N on a 62.92 mm² washer, 40.9 MPa) lost **3.3 %** of its clamp force in PLA and **11.5 %** in PETG over 1 week. This is relevant to fastening F4 (creep loss of preload), but it is not a creep modulus, so it was not entered.
- **Friction, VDI 2230 Part 1 (2015).** Bossard, *Friction and friction coefficients*, 01-2025, https://assets.eu.ctfassets.net/0vp0u5uh75zd/18oe56PEV3BfmTmCx86F5T/01d62d82f1a1c6d8c5652fd0924d3ae8/057_Friction_coefficients_Fastening_EN_01_2025.pdf, gives the friction-class table:
  - class E is "≥ 0,30" for "Al and Mg alloys" with lubrication "none";
  - class B (0,08–0,16) covers Al and Mg alloys lubricated.
  - The dry steel-in-aluminium prior μ = 0.47 sits inside class E, but the table gives only a lower bound, not a value.
  - Nothing was entered: the friction priors are unchanged. Friction lives in the generated `mech_material_seed.py` (registry) and was not edited.

## Searched for and not found (or could not open)

- A standard-geometry **across-layer (Z) compressive strength for PLA**. Only the Amza cube was found. Pastor-Artigues is in-plane.
- **Interlaminar shear strength** of printed PLA or PETG. No source was opened.
- **Creep modulus** (ISO 899-1 / ASTM D2990 strain against time at stated stress) of printed PLA or PETG. The search
  summary pointed at a PETG thesis (creep modulus 690–1300 MPa by infill, core.ac.uk) and a Polymers 2024 paper at
  10 / 20 MPa and 23 / 40 / 60 °C (dlib.si). The dlib.si fetch timed out and the thesis was not opened, so neither is
  cited.
- **Compressive modulus** of printed PLA or PETG. These were read (Pastor-Artigues up to 1521.5 MPa without
  machine-compliance correction; Mercado-Colmenero 1018–1333 MPa), but the vocabulary has no compressive-modulus key.
  The tensile `youngsModulus` was not overwritten with them.
- **ABS from a second maker.** The Bambu ABS and ASA hosts returned HTML, not PDFs, and the Prusament ABS page no longer
  lists a TDS.
- **Ultimate shear strength of 6060** (any temper), **EN 1999-1-1 itself**, and the **current Aluminum Design Manual**.
  Copies are paywalled or did not open, so 6060 shear is derived (row 23).
- **ASM/MatWeb** pages directly (connection refused) and **makeitfrom** (HTTP 403). Printed copies of the ASM sheets
  were read instead.
- **Dry friction pairs**: steel on PLA, PLA on PLA, PLA on aluminium. No tribology source was opened. The priors stay.
- **Maximum service temperature for ASA**: neither datasheet states one.

## Effect (no analysis code changed)

See the before/after tables in the session report (and the reproduction script
`/tmp/claude-1000/-home-dausume/25cc2314-3f48-4e1c-81e6-8d3daa50155b/scratchpad/probe/effect_probe.py`). In short:

**Corner joint** (seeded ISO 4762 M5x8 screw, 2020 corner cube in pla `printed-XY`, extrusion-2020-L300 in al_6063, no tool):

| | torque | governing check | preload limits (N): tension / strip / head | grade |
|---|---|---|---|---|
| before | 6.65 N·m | screw tension (A2-70 assumed) | 2652.57 / not evaluated / not evaluated | invalid |
| after | **1.92 N·m** | **crushing under the head** (26.87 MPa × 28.5813 mm² = 767.98 N) | 2652.57 / 6898.79 / 767.98 | **provisional** (μ priors, class K-4, engagement upper bound, family-default materials) |

With `clamped_condition=printed-Z`, the head is still governing, using the cube prior of 78.06 MPa: the limit is
78.06 × 28.5813 = 2231.06 N, which gives **5.59 N·m**, provisional. Before, the result was 6.65 N·m and invalid.

The 6.65 N·m recommended before gives F = 2650.9 N and p = 2650.9 / 28.5813 = 92.7 MPa under the head. That is 3.4 × the
cited in-plane compressive strength of 26.87 MPa.

**Shelf beam, 540 mm, 10 kg uniform, L/200 = 2.7 mm, profile 30-4, access profile dustin.** Sag is in mm, rigid / knob
splices. "Margin" is capacity divided by demand.

| strategy | material | sag before | sag after | tension margin before → after | compression before → after | result before → after |
|---|---|---|---|---|---|---|
| S1 standing (printed-Z) | pla | 1.98 / 2.25 | **2.57 / 2.91** | 12.0 (33 MPa) → 12.8 (35) | not evaluated → 28.5 (78.06, prior) | pass → **knob-splice deflection fails (2.91 > 2.7)** |
| S2 flat two-slot (printed-XY) | pla | 1.58 / 1.79 | **2.28 / 2.58** | 19.7 (51) → 15.1 (39) | not evaluated → 10.4 (26.87) | pass → pass (margin 1.05 on the knob sag) |
| S4 strongback, full composite | pla | 0.54 / 0.81 | **0.73 / 1.08** | worst 5.55 → 4.24 (strongback 9.19 MPa vs 39) | not evaluated → worst 2.92 (9.19 vs 26.87) | pass → pass |
| S4 strongback, non-composite | pla | 1.74 / 1.95 | **2.28 / 2.56** | worst 5.55 → 4.24 | not evaluated → 2.92 | pass → pass |
| S1 standing | petg | 3.30 / 3.74 | **4.95 / 5.62** | 10.6 (29.15) → 14.2 (39) | not evaluated → 9.9 (27.15) | fail → fail (worse) |
| S2 flat two-slot | petg | 2.63 / 2.98 | **3.59 / 4.07** | 17.4 (45.05) → 18.2 (47) | not evaluated → 13.3 (34.51) | knob fails → **both fail** |
| S4 strongback, full | petg | 0.90 / 1.35 | **1.31 / 1.99** | worst 4.90 → 5.11 | not evaluated → 3.75 | pass → pass |
| S4 strongback, none | petg | 2.89 / 3.25 | **4.29 / 4.82** | worst 4.90 → 5.11 | not evaluated → 3.75 | fail → fail |

Every grade stays **provisional**:
- poissonsRatio is still a knob.
- The pla printed-Z compressive value is a prior.
- The splice and friction values are knobs.

Long-term (creep) stays **invalid** for every printed strategy. No creepModulus is held, and the one creep-rupture point
does not change that.

The cited moduli are lower than the knobs (PLA Z 2160 against 2800, PETG Z 1120 against 1680), so every printed beam
sags more. Strength margins are large wherever strength is checked: the deflection governs, not the strength. The pla
standing beam S1 now fails its knob-splice deflection limit. Only the strongback (S4, full composite) stays within
L/200 in PETG.

## What a small set of test prints would need to measure

These are on Dustin's printer, filament and slicer profile, and they close what datasheets cannot.

1. **Z tensile bars** (ISO 527-2 1A or 5A, printed upright), five per material, at the real layer height, wall count
   and temperature. This gives printed-Z E and strength. It is the S1 standing-beam tension value, the one most
   sensitive to settings: the sources span 17 (Prusa in-house) to 42.8 MPa.
2. **XY tensile bars**, flat and on edge, five each. This gives printed-XY E and strength, and settles whether the
   Bambu 39 MPa or the Polymaker 52 MPa figure is closer.
3. **Compression to ISO 604 / ASTM D695**: 10 × 10 × 20 mm prisms (L = 2a), upright (loaded along Z) and lying (loaded
   in plane), five each. This gives printed-Z and printed-XY compressive strength and modulus. It replaces the Amza cube
   prior that now governs the printed-Z crushing check.
4. **Head-bearing coupon**: the corner-cube seat wall (2.4 mm) under an ISO 4762 M5 head, loaded to crush. This gives
   the real bearing pressure under a screw head, which is not the same as the compressive strength of a prism.
5. **Torque-tension of the M5 in the 2020 end bore** (a load washer, or the turn-of-nut angle), dry. This gives μ
   thread and μ head for steel in 6063 and steel on PLA, the two priors that still make every joint provisional.
6. **Creep**: a 3-point-bend shelf coupon at the design stress (about 3 MPa) and 25–35 °C, with deflection logged for
   1000 h; and a tensile creep bar at two stresses. This gives `creepModulus` at a stated stress, time and temperature,
   and is the only way the `creep` requirement can become valid.
7. **Preload loss**: the corner joint at its recommended torque, clamp force (or re-tightening torque) checked after
   1, 24 and 168 h. Compare with Amza's 3.3 % (PLA) and 11.5 % (PETG).
