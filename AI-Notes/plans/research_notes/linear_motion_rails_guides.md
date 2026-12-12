# Linear motion: rails, guides, bushings, wheel-on-extrusion — open standards + seed tables

Research note for the planned `mech_` linear-motion module (sits beside `mech_screw`, `gears`, belts/pulleys).
Date read: 2026-12-12. Evidence marks: **[V]** maker's / standards body's own document (even if hosted by a
distributor), **[I]** third party (retailer, open library source code, blog), **[D]** derived by arithmetic here,
**[A]** assumption. Unknown stays unknown ("—" or "gap").

Facts/dimensions below are cited from any source. Code/design reuse is a separate question, covered in §6 (licences read
from the LICENSE file in the repo, 2026-12-12).

---

## 0. Sources used (short keys used below)

| key | what | URL | mark |
|---|---|---|---|
| HIW-MG | HIWIN Corp, *MG Series* miniature guideway catalogue section, doc G99TE24-2410 (2024/25 edition) | https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf | [V] |
| HIW-HG | HIWIN GmbH, *Linear guideways* catalogue §3.1 HG/QH series, doc GW-11-6-EN-2302-K (2023) | https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf | [V] (distributor-hosted) |
| HIW-05 | HIWIN *Linear Guideway* manual G99LE16-0502 (2005, older HG ratings) | https://damencnc.com/userdata/file/730-3_HIWIN_Manual.pdf | [V] (old edition) |
| EWX | Ewellix, *Profile rail guides interchange* PUB EL-04004-US (Mar 2020) | https://automationdistribution.com/content/EL-04004-US-profile-rail-guides-INTERCHANGE_web.pdf | [V] for Ewellix's own claim |
| THK-LIFE | THK LM Guide selection: nominal life, fC, fW tables | https://www.thk.com/eu/en/products/LM_guide/selection/0007/ | [V] |
| THK-LB | THK General catalogue A-section, *Linear Bushing* (A-523…A-549) | https://www.thk.com/sites/default/files/documents/us_pdf/products/generalA/en_A_523_lbearing.pdf | [V] |
| THK-VR | THK Cross-Roller Guide model VR overview | https://www.thk.com/jp/en/products/other_linear_motion_guides/cross_roller_guide_ball_guide/vr/ | [V] |
| THK-FB | THK Full-ball LM guide family list (HSR, RSR sizes) | https://www.thk.com/eu/en/products/lm_guide/full_ball/ | [V] |
| SAM-LM | Samick catalogue 1501E pp.62-63, LM (Asian standard) closed bushing | https://aimsindustrial.com.au/cdn/shop/files/Samick-Closed-Linear-Bushing-LM-Asian-Standard-Catalogue-Cover-and-Pages-62-63.pdf | [V] (distributor-hosted) |
| SAM-LME | Samick catalogue 1501E pp.102-103, LME (European standard) | https://aimsindustrial.com.au/cdn/shop/files/Samick-Closed-Linear-Bushing-LME-European-Standard-Catalogue-Cover-and-Pages-102-103.pdf | [V] (distributor-hosted) |
| ISO-12090 | ISO 12090-1:2011 page + DIN ISO 12090-1:2016-08 free table of contents | https://www.iso.org/standard/42462.html ; https://www.din.de/de/mitwirken/normenausschuesse/nawgl/wdc-beuth:din21:250077931/toc-2548470/download | [V] (scope/TOC only; text paywalled) |
| ISO-10285 | ISO 10285:2007 (sleeve-type linear ball bearings), ISO 13012-1:2018 (accessories) | https://www.iso.org/standard/32465.html ; https://www.iso.org/standard/68339.html | [V] (scope only) |
| OB-LIC | OpenBuilds Part Store "Open Source License" page (archived) | https://web.archive.org/web/2023/https://openbuildspartstore.com/open-source-license/ | [V] |
| OB-PART | OpenBuilds Part Store product pages (archived 2023): Xtreme Solid V wheel, Eccentric spacer | https://web.archive.org/web/2023/https://openbuildspartstore.com/xtreme-solid-v-wheel-kit/ ; …/eccentric-spacer/ | [V] |
| NOP | NopSCADlib (nophead), `vitamins/rails.scad, linear_bearings.scad, extrusions.scad, sk_brackets.scad, bearing_blocks.scad, sbr_rails.scad` | https://github.com/nophead/NopSCADlib | [I] |
| BOSL2 | BOSL2 `linear_bearings.scad` (lmXuu_info), `sliders.scad`, `joiners.scad` | https://github.com/BelfrySCAD/BOSL2 | [I] |
| MCAD | OpenSCAD MCAD `linear_bearing.scad` | https://github.com/openscad/MCAD | [I] |
| BDW | bd_warehouse `open_builds.py` (build123d models of OpenBuilds parts) | https://github.com/build123d/bd_warehouse | [I] |
| OVS | mmalecki/openscad-v-slot `parameters.scad` | https://github.com/mmalecki/openscad-v-slot | [I] |
| OVW | eraga/openscad_vslot_wheels | https://github.com/eraga/openscad_vslot_wheels | [I] |
| XWB | FabioTavernini/ExtrusionWB (FreeCAD T-slot workbench) README B-type table | https://github.com/FabioTavernini/ExtrusionWB | [I] |
| MOT | Motedis aluminium profiles guide / search snippet (B-type vs I-type slot widths) | https://www.motedis.com/en/blog/aluminium-profiles-guide | [I] |
| MIS-EXT | Misumi extrusion nut overview + PDFs (5 series slot 6, 6 series slot 8, HFS8 slot 10) | https://pt.misumi-ec.com/files/images/products/docs/nutsforaluminiumextrusions.pdf | [V] (via search snippet) |
| ACC | Accuride slide guides / 3832 technical sheet (rating basis) | https://www.accuride.com/en-us/resources/slide-guides | [V] (via search snippet) |
| EN15338 | EN 15338:2024 scope (iTeh catalogue page) | https://standards.iteh.ai/catalog/standards/cen/d65639d2-90e3-43f8-b424-3839d900c00b/en-15338-2024 | [V] (scope only) |

---

## 1. Standards map (what is actually standardised)

| Standard | Covers | What it fixes | Freely readable? |
|---|---|---|---|
| **ISO 12090-1:2011** (= DIN ISO 12090-1:2016-08) "Profiled rail guides for linear motion rolling bearings — Part 1: Boundary dimensions and tolerances for series 1, 2 and 3" [V ISO-12090] | Carriage + rail envelope | TOC: §5 design types (carriages, profiled rails); §6.1 boundary dims of rail guides for **series 1, 2, 3**; §6.2 single-piece and multi-piece rails; §7 tolerances; Annex A general length tolerances of rails. Internal design (raceways, rolling elements, recirculation) is left to the maker [I search summary of ISO abstract]. Exact list of fixed columns (H, W, B, C, rail W/H, hole pitch?) **not readable — gap**. ISO 12090-1 confirmed 2025; ISO/DIS 12090-1 revision adds series 6 and 7 [I search]. | No (CHF 100). Only TOC. |
| **DIN 645-1** | German predecessor/companion for profile rail boundary dims | HIWIN footnote: "HGR65T M20 tapped hole *deviates from DIN 645*" → HG rails are designed to DIN 645 [V HIW-HG Table 3.10]. Rexroth: screw connections "specified in DIN 645-1" can be overstressed [I search snippet]. | No |
| **ISO 14728-1 / -2** | Linear rolling bearings: dynamic rating + rating life (‑1), static rating (‑2) | Reference distance **100 km**. Makers (THK, HIWIN, Samick) still publish C at **50 km** for balls; convert with ISO 14728-1 [V THK-LIFE]. | No |
| **ISO 10285:2007** (+Amd 1 2012; DIN ISO 10285:2019) | Sleeve-type linear ball bearings (bushings): boundary dims, tolerances | Dimension series (see §3). Which LM/LME line maps to which ISO series: **not confirmed** — gap. | No |
| **ISO 13012-1:2018** | Accessories for sleeve-type linear ball bearings, series 1 and 3: housings, shaft support rails/blocks, shafts | Dims + tolerances of housings, supports, shafts | No |
| **EN 15338:2024** (supersedes EN 15338:2007+A1:2010) | Furniture hardware: strength and durability of extension elements (drawer runners, keyboard trays, file pockets) | Test methods/requirements (deflection, operating force, durability cycles, slam, static load, corrosion §6.4); test parameters in normative Annex C — **values not readable — gap** [V EN15338 scope] | No |
| OpenBuilds V-Slot / wheels / plates | De-facto open hardware "standard" | Published under **CC BY-SA 4.0** (§4) | Yes (design files) |
| T-slot extrusion | No international dimensional standard found; "B-type" (Bosch Rexroth-compatible) and "I-type" (item-compatible) are de-facto systems [I MOT] | slot width, lip, bore by system | maker catalogues |

Rated-life formulas (use in the module as EquationDefinition rows):

- Ball guides/bushings: **L = (fH·fT·fC/fW · C/P)^3 × 50 km** (C at 50 km basis) [V THK-LIFE, THK-LB A-538].
- Roller guides: **L = (fH·fT·fC/fW · C/P)^(10/3) × 100 km** (C at 100 km basis) [V THK-LIFE].
- Basis conversion: balls **C100 = C50 / 1.26** [V SAM-LM footnote; = 2^(1/3) D]; rollers **C100 = C50 / 1.23** [D = 2^(3/10) = 1.231; THK quotes 1.23, I search].
- Service hours: **Lh = L·10^6 / (2·ℓs·n1·60)** (L km, ℓs stroke mm, n1 cycles/min) [D; THK states Lh is computed from L, ℓs, n1 but the formula is an image on the page].
- Nominal life formula "may not apply if stroke ≤ 2 × block length" [V THK-LIFE].
- fH = 1.0 for raceway 58–64 HRC, lower hardness reduces ratings (curve) [V THK-LB]. fT: only above 100 °C (curve); standard guides ≤ 80 °C [V THK-LIFE].
- **fC (blocks/nuts in close contact)**: 2 → 0.81, 3 → 0.72, 4 → 0.66, 5 → 0.61, ≥6 → 0.60 (THK guide), normal use 1.0 [V THK-LIFE, THK-LB].
- **fW**: faint vibration V ≤ 0.25 m/s 1.0–1.2; weak 0.25–1 m/s 1.2–1.5; medium 1–2 m/s 1.5–2.0; strong > 2 m/s 2.0–3.5 [V THK-LIFE].
- Linear bushing load-direction factor (C multiplier when load falls between two ball rows): 3 rows 1×, 4 rows 1.41×, 5 rows 1.46×, 6 rows 1.28× [V THK-LB Table 1].
- HIWIN HG: "Cdyn 50 km = 1.26 × Cdyn 100 km" [I search snippet of HIWIN text]; HIW-HG Table 3.4 footnote: Cdyn for 50,000 m travel [V].

---

## 2. Profile rail guides

### 2.1 Miniature: HIWIN MGN (narrow) / MGW (wide)

Source HIW-MG [V] unless marked. Ratings basis: catalogue table does not restate it in the pages read; HIWIN general text uses 50 km [I].

**Ordering code**: `MGN 12 C E 2 R1600 E Z1 P M II + SS/U/EL+RC/-O` → size; block C (standard) / H (long); E special; blocks per rail; rail length; E special rail; preload; precision; material (none/M stainless/HC/NC); rails per axis; options (+SS end seal for size 3, +U bottom seal, +EL lube module, +RC reinforced cap MGN12/15, -O outer recirculation). Sizes: 2, 3, 5, 7, 9, 12, 14 (MGW only), 15.
Interchangeable (separately sold rail/block) vs non-interchangeable (matched sets) both exist; interchangeable has looser pair variation.

**Accuracy classes** (C normal / H high / P precision), mm:

| item | C | H | P |
|---|---|---|---|
| tol. of height H | ±0.04 | ±0.02 | ±0.01 |
| tol. of width N | ±0.04 | ±0.025 | ±0.015 |
| pair variation H | 0.03 | 0.015 | 0.007 |
| pair variation N (master rail) non-interch. | 0.03 | 0.02 | 0.01 |
| pair variation N (master rail) interchangeable | 0.07 | 0.04 | 0.02 |

Running parallelism (µm, C/H/P) by rail length: ≤50: 12/6/2; 50–80: 13/7/3; 80–125: 14/8/3.5; 125–200: 15/9/4; 200–250: 16/10/5; 250–315: 17/11/5; 315–400: 18/11/6; 400–500: 19/12/6; 500–630: 20/13/7; 630–800: 22/14/8; 800–1000: 23/16/9; 1000–1200: 25/18/11 … 2000–: 31/22/16. (The PDF prints the first rows as "550~150, 150~180, 180~125"; read as ≤50, 50–80, 80–125 [D, OCR-garbled range labels].)

**Preload**: ZF light clearance 4–10 µm (class C only); Z0 very light, clearance 0–3 µm (C–P); Z1 light preload 0.02·C (C–P); Z1 not for MG2/MG3.

**Radial stiffness (N/µm, Z0 / Z1)**: MGN7C 40/80, 9C 59/110, 12C 67/109, 15C 87/126; MGN7H 63/134, 9H 86/165, 12H 105/182, 15H 134/204; MGW7C 60/119, 9C 81/148, 12C 95/156, 15C 109/159; MGW7H 86/179, 9H 108/201, 12H 134/227, 15H 158/240; MGN5C-O 30/74, MGN5H-O 39/96, MGW5C-O 43/105.

**Seals / lube**: end seals standard (optional on MGN3 via +SS); bottom seals optional on sizes 9, 12, 14, 15 (reduce H1 to 1 / 2 / – / 3 mm for MGN9/12/15; MGW9 1.9, 12/14/15 2.4); EL auxiliary lubrication module (encapsulated oil, maintenance interval up to 20,000 km, ≤ 50 °C) for MGN7/9/12/15 and MGW9/12; MGN15 & MGW14/15 have grease nipple, smaller sizes lube hole in end cap. Rail-hole caps MGN12/15 (M3): Ø6.15×1.2; MGW12/14/15 (M4): Ø8.15×2.2.
**Materials**: rails MGNR2/3/5 & MGWR2/3/5 stainless only; MGWR14 carbon steel only; others carbon steel or stainless (M).

**Block + rail dimensions (mm), ratings kN, static moments N·m**:

| model | H | H1 | N | W | B | B1 | C | L1 | L | Mxl (block) | rail WR | HR | D | h | d | P | E | rail bolt | C kN | C0 kN | MR | MP | MY | block kg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MGN5C-O | 6 | 1.5 | 3.5 | 12 | 8 | 2 | – | 9.6 | 16 | M2×1.5 | 5 | 3.6 | 3.6 | 0.8 | 2.4 | 15 | 5 | M2×6 | 0.54 | 0.84 | — | — | — | — |
| MGN5H-O | 6 | 1.5 | 3.5 | 12 | 8 | 2 | – | 12.6 | 19 | M2×1.5 | 5 | 3.6 | 3.6 | 0.8 | 2.4 | 15 | 5 | M2×6 | 0.67 | 1.08 | — | — | — | — |
| MGN7C | 8 | 1.5 | 5 | 17 | 12 | 2.5 | 8 | 13.5 | 22.5 | M2×2.5 | 7 | 4.8 | 4.2 | 2.3 | 2.4 | 15 | 5 | M2×6 | 0.98 | 1.24 | 4.70 | 2.84 | 2.84 | 0.010 |
| MGN7H | 8 | 1.5 | 5 | 17 | 12 | 2.5 | 13 | 21.8 | 30.8 | M2×2.5 | 7 | 4.8 | 4.2 | 2.3 | 2.4 | 15 | 5 | M2×6 | 1.37 | 1.96 | 7.64 | 4.80 | 4.80 | 0.015 |
| MGN9C | 10 | 2 | 5.5 | 20 | 15 | 2.5 | 10 | 18.9 | 28.9 | M3×3 | 9 | 6.5 | 6 | 3.5 | 3.5 | 20 | 7.5 | M3×8 | 1.86 | 2.55 | 11.76 | 7.35 | 7.35 | 0.016 |
| MGN9H | 10 | 2 | 5.5 | 20 | 15 | 2.5 | 16 | 29.9 | 39.9 | M3×3 | 9 | 6.5 | 6 | 3.5 | 3.5 | 20 | 7.5 | M3×8 | 2.55 | 4.02 | 19.60 | 18.62 | 18.62 | 0.026 |
| MGN12C | 13 | 3 | 7.5 | 27 | 20 | 3.5 | 15 | 21.7 | 34.7 | M3×3.5 | 12 | 8 | 6 | 4.5 | 3.5 | 25 | 10 | M3×8 | 2.84 | 3.92 | 25.48 | 13.72 | 13.72 | 0.034 |
| MGN12H | 13 | 3 | 7.5 | 27 | 20 | 3.5 | 20 | 32.4 | 45.4 | M3×3.5 | 12 | 8 | 6 | 4.5 | 3.5 | 25 | 10 | M3×8 | 3.72 | 5.88 | 38.22 | 36.26 | 36.26 | 0.054 |
| MGN15C | 16 | 4 | 8.5 | 32 | 25 | 3.5 | 20 | 26.7 | 42.1 | M3×4 | 15 | 10 | 6 | 4.5 | 3.5 | 40 | 15 | M3×10 | 4.61 | 5.59 | 45.08 | 21.56 | 21.56 | 0.059 |
| MGN15H | 16 | 4 | 8.5 | 32 | 25 | 3.5 | 25 | 43.4 | 58.8 | M3×4 | 15 | 10 | 6 | 4.5 | 3.5 | 40 | 15 | M3×10 | 6.37 | 9.11 | 73.50 | 57.82 | 57.82 | 0.092 |
| MGW5C-O | 6.5 | 1.5 | 3.5 | 17 | 13 | 2 | – | 14.1 | 20.5 | M2.5×1.5 | 10 | 4 | 5.5 | 1.6 | 3 | 20 | 5 | M2.5×7 | 0.68 | 1.18 | — | — | — | — |
| MGW7C | 9 | 1.9 | 5.5 | 25 | 19 | 3 | 10 | 21 | 31.2 | M3×3 | 14 | 5.2 | 6 | 3.2 | 3.5 | 30 | 10 | M3×6 | 1.37 | 2.06 | 15.70 | 7.14 | 7.14 | — |
| MGW7H | 9 | 1.9 | 5.5 | 25 | 19 | 3 | 19 | 30.8 | 41 | M3×3 | 14 | 5.2 | 6 | 3.2 | 3.5 | 30 | 10 | M3×6 | 1.77 | 3.14 | 23.45 | 15.53 | 15.53 | — |
| MGW9C | 12 | 2.9 | 6 | 30 | 21 | 4.5 | 12 | 27.5 | 39.3 | M3×3 | 18 | 7 | 6 | 4.5 | 3.5 | 30 | 10 | M3×8 | 2.75 | 4.12 | 40.12 | 18.96 | 18.96 | — |
| MGW9H | 12 | 2.9 | 6 | 30 | 23 | 3.5 | 24 | 38.5 | 50.7 | M3×3 | 18 | 7 | 6 | 4.5 | 3.5 | 30 | 10 | M3×8 | 3.43 | 5.89 | 54.54 | 34.00 | 34.00 | — |
| MGW12C | 14 | 3.4 | 8 | 40 | 28 | 6 | 15 | 31.3 | 46.1 | M3×3.6 | 24 | 8.5 | 8 | 4.5 | 4.5 | 40 | 15 | M4×8 | 3.92 | 5.59 | 70.34 | 27.80 | 27.80 | — |
| MGW12H | 14 | 3.4 | 8 | 40 | 28 | 6 | 28 | 45.6 | 60.4 | M3×3.6 | 24 | 8.5 | 8 | 4.5 | 4.5 | 40 | 15 | M4×8 | 5.10 | 8.24 | 102.70 | 57.37 | 57.37 | — |
| MGW14C | 15 | 3.5 | 10 | 50 | 35 | 7.5 | 18 | 34.8 | 49.4 | M4×4.5 | 30 | 9 | 8 | 4.5 | 4.5 | 40 | 15 | M4 | 5.90 | 8.44 | 116.96 | 48.91 | 48.91 | — |
| MGW14H | 15 | 3.5 | 10 | 50 | 35 | 7.5 | 35 | 53 | 67.6 | M4×4.5 | 30 | 9 | 8 | 4.5 | 4.5 | 40 | 15 | M4 | 7.70 | 12.33 | 170.94 | 102.12 | 102.12 | 0.162 |
| MGW15C | 16 | 3.4 | 9 | 60 | 45 | 7.5 | 20 | 38 | 54.8 | M4×4.2 | 42 (WB 23) | 9.5 | 8 | 4.5 | 4.5 | 40 | 15 | M4×10 | 6.77 | 9.22 | 199.34 | 56.66 | 56.66 | — |
| MGW15H | 16 | 3.4 | 9 | 60 | 45 | 7.5 | 35 | 57 | 73.8 | M4×4.2 | 42 (WB 23) | 9.5 | 8 | 4.5 | 4.5 | 40 | 15 | M4×10 | 8.93 | 13.38 | 299.01 | 122.60 | 122.60 | 0.215 |

Symbols: H assembly height (rail bottom → block top), H1 clearance under block, N rail-side to block edge, W block width, B / C block hole spacing across / along, L1 steel body length, L overall length with end seals (L max incl. screws is 0.4–2 mm more), WR rail width, HR rail height, D/h/d counterbore Ø / depth / through-hole Ø, P hole pitch, E standard end distance. Weights per metre of rail and some MR/MP/MY of the -O types were cut off in the extracted text — gap. MGN2/3, MGW2/3 also in HIW-MG (not seeded).

**Rail lengths and end rule** (HIW-MG §2-4-17):
`L = (n−1)·P + 2·E`; recommended **E ≤ P/2** (end stability) and **E ≥ E_min** (do not break the hole). E tolerance standard rail +0.5/−0.5 mm, jointed rail 0/−0.3. E_min values are not printed in this table — gap; NopSCADlib uses E_min = 5 (MGN5/7/9), 7.5 (12), 10 (15) [I NOP].

| rail | standard lengths L (n holes) | P | Es | max std L (n) | max L |
|---|---|---|---|---|---|
| MGNR5 | 40(3) 55(4) 70(5) 100(7) 130(9) 160(11) | 15 | 5 | 250(17) | 250 |
| MGNR7 | 40(3) 55(4) 70(5) 85(6) 100(7) 130(9) | 15 | 5 | 595(40) | 600 |
| MGNR9 | 55(3) 75(4) 95(5) 115(6) 135(7) 155(8) 175(9) 195(10) 275(14) 375(19) | 20 | 7.5 | 1195(60) | 1200 |
| MGNR12 | 70(3) 95(4) 120(5) 145(6) 170(7) 195(8) 220(9) 245(10) 270(11) 320(13) 370(15) 470(19) 570(23) 695(28) | 25 | 10 | 1995(80) | 2000 |
| MGNR15 | 70(2) 110(3) 150(4) 190(5) 230(6) 270(7) 310(8) 350(9) 390(10) 430(11) 470(12) 550(14) 670(17) 870(22) | 40 | 15 | 1990(50) | 2000 |
| MGWR7 | 50(2) 80(3) 110(4) 140(5) 170(6) 200(7) 260(9) 290(10) | 30 | 10 | 590(20) | 600 (SS), 2000 (carbon) |
| MGWR9 | 80(3) 110(4) 140(5) 170(6) 200(7) 230(8) 260(9) 290(10), then longer entries garbled | 30 | 10 | 1970(66) | 2000 |
| MGWR12/14/15 | 110(3) 150(4) 190(5) 230(6) 270(7) 310(8) 350(9) 390(10) 430(11) 510(13) 590(15) 750(19) 910(23) 1070(27) | 40 | 15 | 1990(50) / 1790(45) / 1990(50) | 2000 / 1800 / 2000 |

(The MGWR9 list is partly garbled in the extracted text. The entries printed as 350(14), 500(19), 710(24), 860(29) do not fit L = (n−1)·30 + 2·10, so they may belong to another column. Do not seed MGWR9 lengths beyond 290 until the PDF is re-read.)

**Check on our robot-arm MGN7 rails** [D, from the rule above, P = 15, Es = 5]:
- 100 mm: n = 7, E = 5 → catalogue standard length. OK.
- 150 mm: n = 10, E = 7.5 = P/2 → allowed (at the limit).
- 200 mm: n = 13 → E = 10 > P/2 (violates the stability recommendation); n = 14 → E = 2.5 < E_min 5 [I]. **No hole count satisfies both rules** — a 200 mm MGN7 rail is non-standard; either accept E = 10 (common in hobby rails, HIWIN advises against) or use 205/190 mm. Worth a mech_ rule check row.

**Installation**: shoulder heights and fillets (mm, r1/r2/E1/E2/H1): MGN7 0.2/0.2/1.2/3/1.5; MGN9 0.2/0.3/1.7/3/2; MGN12 0.3/0.4/1.7/4/3; MGN15 0.5/0.5/2.5/5/4; MGW7 0.2/0.2/1.7/3/1.9; MGW9 0.3/0.3/2.5/3/2.9; MGW12 0.4/0.4/3/4/3.4; MGW15 0.4/0.8/3/5/3.4. Rail bolt torque into steel/cast/aluminium (N·cm): M2 57/39.2/29.4; M3 186/127/98; M4 392/274/206. Mounting-surface flatness ZF/Z0: MG7 0.025/200, MG9 0.035/200, MG12 0.050/200, MG15 0.060/200; halve for Z1 or two parallel rails. Max parallelism between two rails (µm, ZF/Z0/Z1): MG7 3/3/3, MG9 4/4/3, MG12 9/9/5, MG15 10/10/6.

**Discrepancy in open code** [I NOP vs V HIW-MG]: NopSCADlib `rails.scad` has MGN7 Hr = 5 (HIWIN 4.8), MGN9 Hr = 6 (HIWIN 6.5), MGN12 Hr 8 (=), MGN15 Hr 10 (=); MGN9C carriage L = 29.7 (HIWIN 28.9); MGN12C L = 34.7 (=). Use HIWIN values for seeds; flag NopSCADlib values as clone/third-party.

### 2.2 Miniature clones / equivalents (envelope class "MGN-type")

| maker | series | sizes | status here |
|---|---|---|---|
| THK | RSR (full ball, miniature) | page lists RSR-M 3; RSR-WM/WVM 3, 14; RSR-N 2, 3; RSR-WN 2, 3 (EU page); C ranges RSR-WM/WVM 0.25–6.01 kN [V THK-FB / RSR page]. Caged-ball miniature SRS/RSX/AHR also exist [V THK-FB list]. | dims not published on the HTML page — **gap** |
| NSK | PU (narrow) / PE (wide) miniature | — | not read — **gap** |
| Misumi | SSEB/SSEBZ/SSE2B (standard rail), SSEBW (wide), RSE2B (low-temperature black chrome, e.g. RSE2B10 used in OpenArm) | Misumi catalogue marks "frame-surrounded products are compliant with the industry standard specifications" [V Misumi linearguides.pdf, layout unreadable] | dims not extracted — **gap** |
| Bosch Rexroth | miniature ball rail R0442/R0443 etc. | sizes include 12, 15 (longitudinal seals), 3 accuracy classes [I search snippet] | **gap** |
| IKO | MX (miniature cross), ML | — | gap |
| RS PRO listing | groups Rexroth R0442, THK SRS, NSK PU, IKO MX as 12 mm-rail-width equivalents of MGN12 [I] | — | claim only |

**Interchangeability finding (miniature)**: same rail width ≠ drop-in. Only the HIWIN MGN numbers are verified here; for any clone, compare H, W, B×C, Mxl, rail WR/HR, P and E before substitution. Hobby "MGN12" clones follow HIWIN dimensions (NopSCADlib modelled them from HIWIN tables) [I].

### 2.3 Standard: HIWIN HG (HGH square, HGW flange, HGL low) on HGR rail

Source HIW-HG (HIWIN GmbH 2023) [V], ratings at **50 km**. HG = 4 rows of balls, 45° contact (X arrangement), equal load in 4 directions. QH = HG with SynchMotion ball chain, uses same HGR rail.

**Preload** (HIWIN GmbH codes): Z0 slight 0–0.02·C; ZA medium 0.05–0.07·C; ZB high > 0.1·C. (HIWIN Corp/US code set for MG: ZF/Z0/Z1; HG older US: ZF/Z0/Z1–Z3 [V HIW-05].)

**Accuracy classes** C / H / P / SP / UP (Table 3.15, mm; tolerance of H & N; variance of H / N):
- HG15, 20: C ±0.1 (var 0.02/0.02); H ±0.03 (0.01/0.01); P 0/−0.03 assembled, ±0.015 unassembled (0.006); SP 0/−0.015 (0.004); UP 0/−0.008 (0.003).
- HG25, 30, 35: C ±0.1 (0.02/0.03); H ±0.04 (0.015); P 0/−0.04, ±0.02 (0.007); SP 0/−0.02 (0.005); UP 0/−0.01 (0.003).
- HG45, 55: C ±0.1 (0.03); H ±0.05 (0.015/0.02); P 0/−0.05, ±0.025 (0.007/0.01); SP 0/−0.03 (0.005/0.007); UP 0/−0.02 (0.003/0.005).
- HG65: C ±0.1; H ±0.07; P 0/−0.07, ±0.035; SP 0/−0.05; UP 0/−0.03.
Running parallelism (µm, C/H/P/SP/UP): ≤100: 12/7/3/2/2; 100–200: 14/9/4/2/2; 200–300: 15/10/5/3/2; 300–500: 17/12/6/3/2; 500–700: 20/13/7/4/2; 700–900: 22/15/8/5/3; 900–1100: 24/16/9/6/3; 1100–1500: 26/18/11/7/4; 1500–1900: 28/20/13/8/4; 1900–2500: 31/22/15/10/5; 2500–3100: 33/25/18/11/6; 3100–3600: 36/27/20/14/7; 3600–4000: 37/28/21/15/7.

**HGH-CA / HA (square, top-mount, mm; C, C0 N at 50 km)**:

| model | H | H1 | N | W | B | B1 | C | L1 | L | M×l | T | C N | C0 N | kg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HGH15CA | 28 | 4.3 | 9.5 | 34 | 26 | 4.0 | 26 | 39.4 | 61.4 | M4×5 | 6.0 | 14,700 | 23,470 | 0.18 |
| HGH20CA | 30 | 4.6 | 12.0 | 44 | 32 | 6.0 | 36 | 50.5 | 77.5 | M5×6 | 8.0 | 27,100 | 36,680 | 0.30 |
| HGH20HA | 30 | 4.6 | 12.0 | 44 | 32 | 6.0 | 50 | 65.2 | 92.2 | M5×6 | 8.0 | 32,700 | 47,960 | 0.39 |
| HGH25CA | 40 | 5.5 | 12.5 | 48 | 35 | 6.5 | 35 | 58.0 | 84.0 | M6×8 | 8.0 | 34,900 | 52,820 | 0.51 |
| HGH25HA | 40 | 5.5 | 12.5 | 48 | 35 | 6.5 | 50 | 78.6 | 104.6 | M6×8 | 8.0 | 42,200 | 69,070 | 0.69 |
| HGH30CA | 45 | 6.0 | 16.0 | 60 | 40 | 10.0 | 40 | 70.0 | 97.4 | M8×10 | 8.5 | 48,500 | 71,870 | 0.88 |
| HGH30HA | 45 | 6.0 | 16.0 | 60 | 40 | 10.0 | 60 | 93.0 | 120.4 | M8×10 | 8.5 | 58,600 | 93,990 | 1.16 |
| HGH35CA | 55 | 7.5 | 18.0 | 70 | 50 | 10.0 | 50 | 80.0 | 112.4 | M8×12 | 10.2 | 64,600 | 93,990 | 1.45 |
| HGH35HA | 55 | 7.5 | 18.0 | 70 | 50 | 10.0 | 72 | 105.8 | 138.2 | M8×12 | 10.2 | 77,900 | 122,770 | 1.92 |
| HGH45CA | 70 | 9.5 | 20.5 | 86 | 60 | 13.0 | 60 | 97.0 | 139.4 | M10×17 | 16.0 | 103,800 | 146,710 | 2.73 |
| HGH45HA | 70 | 9.5 | 20.5 | 86 | 60 | 13.0 | 80 | 128.8 | 171.2 | M10×17 | 16.0 | 125,300 | 191,850 | 3.61 |
| HGH55CA | 80 | 13.0 | 23.5 | 100 | 75 | 12.5 | 75 | 117.7 | 166.7 | M12×18 | 17.5 | 153,200 | 211,230 | 4.17 |
| HGH65CA | 90 | 15.0 | 31.5 | 126 | 76 | 25.0 | 70 | 144.2 | 200.2 | M16×20 | 25.0 | 213,200 | 287,480 | 7.00 |

**HGW-CC / HC (flange, M = through-tapped, mount from top or bottom)**:

| model | H | H1 | N | W | B | B1 | C | L1 | L | M | T | C N | C0 N | kg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HGW15CC | 24 | 4.3 | 16.0 | 47 | 38 | 4.5 | 30 | 39.4 | 61.4 | M5 | 6.0 | 14,700 | 23,470 | 0.17 |
| HGW20CC | 30 | 4.6 | 21.5 | 63 | 53 | 5.0 | 40 | 50.5 | 77.5 | M6 | 8.0 | 27,100 | 36,680 | 0.40 |
| HGW20HC | 30 | 4.6 | 21.5 | 63 | 53 | 5.0 | 40 | 65.2 | 92.2 | M6 | 8.0 | 32,700 | 47,960 | 0.52 |
| HGW25CC | 36 | 5.5 | 23.5 | 70 | 57 | 6.5 | 45 | 58.0 | 84.0 | M8 | 8.0 | 34,900 | 52,820 | 0.59 |
| HGW25HC | 36 | 5.5 | 23.5 | 70 | 57 | 6.5 | 45 | 78.6 | 104.6 | M8 | 8.0 | 42,200 | 69,070 | 0.80 |
| HGW30CC | 42 | 6.0 | 31.0 | 90 | 72 | 9.0 | 52 | 70.0 | 97.4 | M10 | 8.5 | 48,500 | 71,870 | 1.09 |
| HGW30HC | 42 | 6.0 | 31.0 | 90 | 72 | 9.0 | 52 | 93.0 | 120.4 | M10 | 8.5 | 58,600 | 93,990 | 1.44 |
| HGW35CC | 48 | 7.5 | 33.0 | 100 | 82 | 9.0 | 62 | 80.0 | 112.4 | M10 | 10.1 | 64,600 | 93,990 | 1.56 |
| HGW35HC | 48 | 7.5 | 33.0 | 100 | 82 | 9.0 | 62 | 105.8 | 138.2 | M10 | 10.1 | 77,900 | 122,770 | 2.06 |
| HGW45CC | 60 | 9.5 | 37.5 | 120 | 100 | 10.0 | 80 | 97.0 | 139.4 | M12 | 15.1 | 103,800 | 146,710 | 2.79 |
| HGW45HC | 60 | 9.5 | 37.5 | 120 | 100 | 10.0 | 80 | 128.8 | 171.2 | M12 | 15.1 | 125,300 | 191,850 | 3.69 |
| HGW55CC | 70 | 13.0 | 43.5 | 140 | 116 | 12.0 | 95 | 117.7 | 166.7 | M14 | 17.5 | 153,200 | 211,230 | 4.52 |
| HGW65CC | 90 | 15.0 | 53.5 | 170 | 142 | 14.0 | 110 | 144.2 | 200.2 | M16 | 25.0 | 213,200 | 287,480 | 9.17 |

HGL (low, 24/36/42/48/60/70 mm high for 15/25/30/35/45/55) and HG20S/25S short blocks also in HIW-HG (not seeded). Assembly height H, square vs flange: HGH15 28 / HGW15 24; 20: 30 / 30; 25: 40 / 36; 30: 45 / 42; 35: 55 / 48; 45: 70 / 60; 55: 80 / 70; 65: 90 / 90 [V]. The flange type is the lower option for sizes 15 and 25–55; equal for 20 and 65.

**Static moments (N·m, M0X / M0Y / M0Z)** [V HIW-HG Table 3.4]: HG15C 120/100/100; HG20C 270/200/200; HG20H 350/350/350; HG25C 420/330/330; HG25H 560/570/570; HG30C 660/530/530; HG30H 880/920/920; HG35C 1160/810/810; HG35H 1540/1400/1400; HG45C 1980/1550/1550; HG45H 2630/2680/2680; HG55C 3690/2640/2640; HG55H 4880/4570/4570; HG65C 6650/4270/4270; HG65H 9380/7380/7380. (M0X = roll = "MR", M0Y = pitch "MP", M0Z = yaw "MY".)

**Radial rigidity (N/µm, Z0/ZA/ZB)**: HG15C 196/365/483; HG20C 232/460/678; HG25C 292/539/705; HG30C 354/618/823; HG35C 395/642/865; HG45C 505/738/980; HG55C 609/828/1092; HG65C 716/918/1201; H blocks: 20H 300/611/824 … 65H 946/1221/1599.

**Ratings differ by edition**: HIWIN 2005 manual [V HIW-05] gives HGH15CA C = 11.38 kN, C0 = 25.31 kN; HGH20CA 17.75/37.84; 25CA 26.48/56.19; 30CA 38.74/83.06; 35CA 49.52/102.87; 45CA 77.57/155.93; 55CA 114.44/227.81; 65CA 163.63/324.71 kN. The 2023 GmbH table gives 14.7/23.47 for size 15 etc. Seed the **current (2023) values with the 50 km basis** and keep the edition in the row; never mix.

**HGR rail (top-mount R, bottom-tapped T)** [V HIW-HG Tables 3.9/3.10]:

| rail | WR | HR | D | h | d | P | bolt (R) | T-type tap S × depth | max L (E1=E2) | min L | E min | E max | kg/m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HGR15 | 15 | 15.0 | 7.5 | 5.3 | 4.5 | 60 | M4×20 | M5 × 8 | 4000 (3900) | 72 | 6 | 54 | 1.45 |
| HGR20 | 20 | 17.5 | 9.5 | 8.5 | 6.0 | 60 | M5×20 | M6 × 10 | 4000/5600 (3900/5520) | 74 | 7 | 53 | 2.21 |
| HGR25 | 23 | 22.0 | 11.0 | 9.0 | 7.0 | 60 | M6×25 | M6 × 12 | 4000/5600 | 76 | 8 | 52 | 3.21 |
| HGR30 | 28 | 26.0 | 14.0 | 12.0 | 9.0 | 80 | M8×30 | M8 × 15 | 4000/5600 (3920/5520) | 98 | 9 | 71 | 4.47 |
| HGR35 | 34 | 29.0 | 14.0 | 12.0 | 9.0 | 80 | M8×35 | M8 × 17 | 4000/5600 | 98 | 9 | 71 | 6.30 |
| HGR45 | 45 | 38.0 | 20.0 | 17.0 | 14.0 | 105 | M12×45 | M12 × 24 | 4000/5600 (3885/5460) | 129 | 12 | 93 | 10.41 |
| HGR55 | 53 | 44.0 | 23.0 | 20.0 | 16.0 | 120 | M14×55 | M14 × 24 | 4000/5600 (3840/5440) | 148 | 14 | 106 | 15.08 |
| HGR65 | 63 | 53.0 | 26.0 | 22.0 | 18.0 | 150 | M16×65 | M20 × 30 (deviates from DIN 645) | 4000/5600 (3750/5350) | 180 | 15 | 135 | 21.18 |

E tolerance standard +0.5/−1 mm; jointed 0/−0.3; E should not exceed P/2 (E max column already applies this with remaining hole). 5600 mm is optional on request.

**Seal options HG** (total block length per option given per size in Table 3.12): SS standard; SSL smooth-running without scraper; ZZ end seal + scraper; ZZX optimised scraper; DD double end seal; KK double + scraper; KKX; SW double-lip; ZW, ZWX. HG15C: SS 61.4, ZZ 69.0, DD 68.0, KK 75.6, SW 63.2, ZW 71.0. **E2 long-term lubrication unit** adds T = 12.5–16 mm per side; relubrication interval 10,000 km (single-sided) / 20,000 km (double-sided).

### 2.4 Cross-maker interchange (standard size)

From Ewellix's own interchange sheet [V EWX]:

| Ewellix | THK | Thomson | HIWIN 2-ball | HIWIN 4-ball |
|---|---|---|---|---|
| LLTH 15…45 | HSR 15…45 | 511 15…45 | LGW/LGH | HGW/HGH |
| LLTH (compact) 15–45 | SR 15–45 | – | AGH | EG (15–30) |

Block styles: Ewellix LLTHC##A ↔ THK HSR##A/CA/TA ↔ Thomson 511A ↔ HIWIN HGW##CA; LA ↔ HSR##LA ↔ HGW##HA; R ↔ HSR##R/CR/TR ↔ HGH##CA; LR ↔ HSR##LR/HR ↔ HGH##HA; U ↔ SR##W ↔ EGH##CA; SU ↔ SR##V ↔ EGH##SA. Accuracy: Ewellix P5/P3/P1 ↔ THK –/H/P ↔ HIWIN C/H/P. Preload: Ewellix T0/T1/T2 ↔ THK –/C1/C0 ↔ HIWIN Z0/ZA/ZB (4-ball). **"When substituting products, both rails and carriages will need to be interchanged"** — envelope (mounting) interchange, not mixing one maker's block on another's rail. Sizes 20/25 of the compact (SR/EG) line have dimensional differences — contact maker.
THK HSR sizes offered: 8, 10, 12, 15, 20, 25, 30, 35, 45, 55, 65, 85, 100, 120, 150 [V THK-FB]; HSR dims not on the HTML page — **gap**. Bosch Rexroth ball rail sizes / block codes (FNS, SNS, FLS, SLS…) — **gap** (catalogue PDF 404 / login).

### 2.5 Roller rails (brief)

Roller profile guides (HIWIN RG, THK SRG/SRN, Rexroth roller rail, Ewellix LLR): rated with the 10/3 exponent and C at 100 km [V THK-LIFE]. No dimension tables collected — **gap**; not needed for the shelf/arm scope.

---

## 3. Round shafts and linear ball bushings

### 3.1 Bushing families

- **LM** (Asian/JIS dimension series; in Polari we have "LM bushings, some sizes"), **LME** (European dimension series, "dimensions and tolerances generally used in Europe" [V THK search snippet]), **LMF/LMK/LMH** (round / square / cut flange versions of LM), **-L** long (two-nut length), **-AJ** adjustable (slit), **-OP** open (for supported shaft) [V THK-LB].
- Material: nut SUJ2 high-carbon chromium bearing steel, outer & inner ground; balls bearing steel; resin retainer standard, metal retainer above 80 °C; stainless (-MG / Samick "S" balls, "N" Ni plated) [V THK-LB, SAM-LM].
- Seals: none / U one side / UU both sides [V SAM-LM].
- Ball rows: LM6–13 4 rows; LM16/20 5; LM25+ 6 (resin retainer); open types one row fewer [V THK-LB table].

**LM (Samick 1501E, C at 50 km)** [V SAM-LM]; dr bore, D OD, L length, B groove-to-groove distance, W groove width, D1 groove diameter:

| part | dr | D | L | B | W | D1 | C N | C0 N | rows | g |
|---|---|---|---|---|---|---|---|---|---|---|
| LM3UU | 3 | 7 | 10 | – | – | – | — | — | — | — |
| LM4UU | 4 | 8 | 12 | – | – | – | — | — | — | — |
| LM5UU | 5 | 10 | 15 | 10.2 | 1.1 | 9.6 | 167 | 206 | 4 | 4 |
| LM6UU | 6 | 12 | 19 | 13.5 | 1.1 | 11.5 | 200 | 260 | 4 | 8 |
| LM8SUU | 8 | 15 | 17 | 11.5 | 1.1 | 14.3 | 170 | 220 | 4 | 11 |
| LM8UU | 8 | 15 | 24 | 17.5 | 1.1 | 14.3 | 260 | 400 | 4 | 16 |
| LM10UU | 10 | 19 | 29 | 22.0 | 1.3 | 18 | 370 | 540 | 4 | 30 |
| LM12UU | 12 | 21 | 30 | 23.0 | 1.3 | 20 | 410 | 590 | 4 | 31.5 |
| LM13UU | 13 | 23 | 32 | 23.0 | 1.3 | 22 | 500 | 770 | 4 | 43 |
| LM16UU | 16 | 28 | 37 | 26.5 | 1.6 | 27 | 770 | 1170 | 5 | 69 |
| LM20UU | 20 | 32 | 42 | 30.5 | 1.6 | 30.5 | 860 | 1370 | 5 | 87 |
| LM25UU | 25 | 40 | 59 | 41.0 | 1.85 | 38 | 980 | 1560 | 6 | 220 |
| LM30UU | 30 | 45 | 64 | 44.5 | 1.85 | 43 | 1560 | 2740 | 6 | 250 |
| LM35UU | 35 | 52 | 70 | 49.5 | 2.1 | 49 | 1660 | 3130 | 6 | 390 |
| LM40UU | 40 | 60 | 80 | 60.5 | 2.1 | 57 | 2150 | 4010 | 6 | 585 |
| LM50UU | 50 | 80 | 100 | 74.0 | 2.6 | 76.5 | 3820 | 7930 | 6 | 1580 |
| LM60UU | 60 | 90 | 110 | 85.0 | 3.15 | 86.5 | 4700 | 9990 | 6 | 2000 |
| LM80UU | 80 | 120 | 140 | 105.5 | 4.15 | 116 | 10130 | 12000 | 6 | 4100 |

LM3/LM4 D and L from BOSL2/MCAD/NopSCADlib [I] (all three agree: 3×7×10, 4×8×12; no retaining grooves). Tolerances (Samick): bore 0/−0.008 (5–8), 0/−0.009 (10–20), 0/−0.010 (25–40), 0/−0.012 …; OD 0/−0.008…−0.022; L 0/−0.12…−0.4 [V]. Long versions (LUU) from NopSCADlib [I]: LM6LUU 35, LM8LUU 45, LM10LUU 55, LM12LUU 57, LM16LUU 70 mm long. Retaining-groove "B" values of NopSCADlib (`h1` column) agree with Samick B for LM5–16 [I/V cross-check]. BOSL2 lists further LM sizes 100 (150×175) [I] — MCAD has LM100 length 150: they disagree; not seeded.

**LME (Samick 1501E, C at 50 km)** [V SAM-LME]:

| part | dr | D | L | B | W | D1 | C N | C0 N | rows | g |
|---|---|---|---|---|---|---|---|---|---|---|
| LME5UU | 5 | 12 | 22 | 14.5 | 1.1 | 11.5 | 200 | 260 | 4 | 12 |
| LME8UU | 8 | 16 | 25 | 16.5 | 1.1 | 15.2 | 260 | 400 | 4 | 20 |
| LME12UU | 12 | 22 | 32 | 22.9 | 1.3 | 21 | 410 | 590 | 4 | 41 |
| LME16UU | 16 | 26 | 36 | 24.9 | 1.3 | 24.9 | 770 | 1170 | 5 | 57 |
| LME20UU | 20 | 32 | 45 | 31.5 | 1.6 | 30.3 | 860 | 1370 | 5 | 91 |
| LME25UU | 25 | 40 | 58 | 44.1 | 1.85 | 37.5 | 980 | 1560 | 6 | 215 |
| LME30UU | 30 | 47 | 68 | 52.1 | 1.85 | 44.5 | 1560 | 2740 | 6 | 325 |
| LME40UU | 40 | 62 | 80 | 60.6 | 2.15 | 59 | 2150 | 4010 | 6 | 705 |
| LME50UU | 50 | 75 | 100 | 77.6 | 2.65 | 72 | 3820 | 7930 | 6 | 1130 |
| LME60UU | 60 | 90 | 125 | 101.7 | 3.15 | 86.5 | 4700 | 9990 | 6 | 2220 |

**LM vs LME are NOT interchangeable**: same shaft but different OD/length (LM8 15×24 vs LME8 16×25; LM12 21×30 vs LME12 22×32) → different housings (SC vs European housings). Samick gives the same C for the same bore.

**Fits** [V THK-LB Tables 1, 2]:

| type | housing loose / transition | shaft normal clearance / small gap |
|---|---|---|
| LM high-accuracy (no symbol), LMF/LMK/LMH, -L | H7 / J7 | f6, g6 / h6 |
| LM precision (P) | H6 / J6 | f5, g5 / h5 |
| LME | H7 / K6, J6 | h7 / k6 |

Shaft: raceway must be 58–64 HRC for full rating (fH = 1) [V THK-LB]; THK sells dedicated LM shafts (SUJ2, induction hardened, ground) and hollow/machined build-to-order shafts [V THK-LB]. Roughness value — not read — gap.

### 3.2 Shaft supports and housings

- **SK** shaft end support (aluminium, slit clamp) [V THK-LB names "LM Shaft End Support Model SK"]; dims from NopSCADlib [I] (d, h centre height, E, W width, L thickness, F overall height, G, P bolt pitch? B, S bolt hole, bolt M5):
  SK8: h 20, E 21, W 42, L 14, F 32.8, G 6, P 18, B 32, S 5.5; SK10: same as SK8; SK12: h 23, F 37.5 (others as SK8); SK16: h 27, E 24, W 48, L 16, F 44, G 8, P 25, B 38, S 5.5.
- **SHF** flanged shaft support — no table collected — **gap**.
- **SC / SCS (UU, LUU)** pillow-block housings with LM bushing (THK models SC6–30 exist [V THK-LB TOC]); dims from NopSCADlib [I] (T, h centre height, E, W, L, F, G, B, C, K, bolt S1):
  SCS6UU: h 9, E 15, W 30, L 25, F 18, G 15, B 20, C 15, M4; SCS8UU: h 11, E 17, W 34, L 30, F 22, G 18, B 24, C 18, M4; SCS10UU: h 13, E 20, W 40, L 35, F 26, G 21, B 28, C 21, M5; SCS12UU: h 15, E 21, W 42, L 36, F 28, G 24, B 30.5, C 26, M5; SCS16UU: h 19, E 25, W 50, L 44, F 38.5, G 32.5, B 36, C 34, M5. Long: SCS8LUU L 58 C 42; SCS10LUU L 68 C 45; SCS12LUU L 70 C 50; SCS16LUU L 85 C 60.
- **SBR** supported rail (aluminium base, open bushing): SBR16: shaft 16, centre height 25, base width 40, thickness 5, hole pitch 150, M5; SBR16UU block H 45, W 45, L 45 [I NOP]. Other sizes — gap.
- ISO 13012-1:2018 standardises housings/supports/shafts for series 1 and 3 — content paywalled; whether SK/SC/SBR follow it: **unknown**.

### 3.3 Plain polymer and printed bushings

- igus iglidur / drylin (RJ4JP, RJMP etc.) are proprietary products; drop-in LM8UU-size polymer bushings exist (OD/L same as LM). Note only — no data seeded; proprietary.
- 3D-printed bushings: common in RepRap-lineage printers (Prusa i3 MK2 printed parts repo is GPL-2.0 [I, LICENSE via GitHub API]; it holds LM8UU, not printed bushings). No open-licensed, tested design data on printed bushing wear/clearance collected — **gap** (would need our own test rows under the graded-confidence rule).

---

## 4. V-slot / wheel-on-extrusion and T-slot systems

### 4.1 OpenBuilds licence (read)

OpenBuilds Part Store "Open Source License" page [V OB-LIC]: *"OpenBuilds Branded Works, Designs and Builds are shared through Open Source License: (CC BY-SA)"*; required attribution text: **"This design incorporates OpenBuilds, LLC design work(s) shared Open Source under the CC BY-SA 4.0 License."** Must be displayed in full with OpenBuilds.com and CreativeCommons.org links on each listing that incorporates the work or remixes. Trademarks/logos (V-Slot®, C-Beam®, OpenRail®, Build Anything!®) are **not** licensed. Product pages repeat "shared Open Source under the CC BY-SA 4.0" [V OB-PART]. → **Open by our rule** (commercial + derivatives), share-alike; name parts descriptively ("V-slot-compatible 20×20"), not with the marks. Note: openbuildspartstore.com now 301-redirects to openbuilds.com; archived pages used.

### 4.2 V-slot profile geometry

From BDW (Apache-2.0 code modelling OpenBuilds drawings) and OVS (MIT) [I, two independent sources agree]:

| param (20 series) | value | source |
|---|---|---|
| unit size | 20 mm; profiles 20×20, 20×40, 20×60, 20×80, 40×40 (BDW); C-Beam separate | BDW |
| slot opening at face (V mouth) | 9.16 mm (half 4.58) | BDW groove polyline + OVS `slot_outer_w` |
| slot neck (behind V) | 6.25 mm (half 3.125) | BDW + OVS `slot_inner_w` |
| V flank | 45° chamfer from 9.16 to 6.25 over 1.455 mm depth [D from polyline (10,4.58)→(8.545,3.125)] | BDW |
| slot depth from face | 6.1 mm (floor at 3.9 from centre) | BDW, OVS `slot_h` |
| slot cavity width | 11 mm (OVS) / 11.0 (BDW: ±5.5) | both |
| outer wall | 1.85 mm (OVS); lip 1.64 cam height (OVS) | OVS |
| centre bore | Ø4.2 mm (M5 tap) | OVS; Systeal listing "4.2 mm for M5" [I] |
| alloy | 6063-T5 (Systeal), 6060-T5 (Electrokit) — vendors differ | [I] search |
| mass | ≈0.456–0.57 kg/m depending on slot count (Systeal 4-slot 0.456) | [I] |
| Ix | 0.689×10⁴ mm⁴ (Systeal 4-slot) | [I] |

### 4.3 V-wheels, spacers, plates

| part | OD | width | bore / bearing | material | source |
|---|---|---|---|---|---|
| Solid V wheel (Delrin) | 23.9 (OVW 24.2 model) | 10.23 | 2× 625 (5×16×5) | Delrin POM, Rockwell M80, 63 MPa | [I retailer RobotShop]; [I OVW] |
| Xtreme Solid V wheel | **23.90** | **10.23** | ID 15.974 ±0.026 for 2× 625-2RS, 5 mm | hardened polycarbonate, Rockwell M75, compression 86 MPa, lube: silicone | [V OB-PART] |
| Mini V wheel (Delrin) | **15.23** | **8.8** | ID 9.974 ±0.026 → 2× "Mini V bearings" (10 mm OD; = MR105 5×10×4 [A, from ID]) + 2× 1 mm shims | Delrin, Rockwell M80, 63 MPa | [I retailer quoting OpenBuilds spec] |
| Steel V wheel | 24.35 (model) | 10.25 | 625 | steel | [I OVW] |
| Eccentric spacer (V7) | rim fits **7.12 mm** hole; **up to 1.5 mm** off-centre adjustment (BDW models 0.79 mm offset); heights 6 mm or 1/4″; 5 mm bore; stainless | [V OB-PART]; [I BDW] |
| Gantry wheel spacing (20 mm rail, solid V) | wheel centres ±19.85 → **39.7 mm** across the rail; eccentric holes Ø7.2, plain Ø5 | [I OVW plate table] |
| Gantry wheel spacing (40 mm rail) | ±29.85 → 59.7 mm | [I OVW] |
| T-nut (OpenBuilds) | 5.9 wide × 10 long, M5, mild steel | [I BDW] |

Ratings: OpenBuilds publishes no load rating for wheels — **gap** (bearing 625 C/C0 from bearing catalogue can bound it; polymer tyre creep limits it — needs test rows).

### 4.4 T-slot extrusion systems

| system | 20 series | 30 series | 40 series | 45 series | note | source |
|---|---|---|---|---|---|---|
| B-type (Bosch Rexroth compatible; inclined flanks, extra pretension) | slot 6 | slot 8 | slot 10 (also 8 in some vendors) | slot 10 | Misumi HFS5 = 20 series slot 6, HFS6 = 30 series slot 8, HFS8 = 40/45 series slot 10 [V MIS-EXT] | [I MOT], [V MIS-EXT] |
| I-type (item compatible; parallel flanks) | slot 5 | slot 6 | slot 8 | — | item "Line 5/6/8" naming [A] | [I MOT] |
| 80/20 inch | 10 series = 1.00″ (1010), 15 series = 1.50″ (1515) | | | | slot opening: 8020 overview says ".236″/6 mm" for 10 series; Faztek 2008 says 0.25″ — **conflict, unresolved** | [I search] |

B-type slot detail (Rexroth-compatible, measured from Motedis CAD, checked vs Rexroth *Aluminum Framing* R999001283) [I XWB]:

| mm | 2020 (slot 6) | 3030 (slot 8) | 4040 L (slot 10) |
|---|---|---|---|
| slot opening | 6.2 | 8 | 10 |
| lip thickness | 1.5 | 2.2 | 6 |
| cavity width | 12 | 16.5 | 20.1 |
| slot depth | 5.5 | 9 | 12.5 |
| centre bore | 5.5 | 7.3 | 10 |
| real section area mm² | 162 | 314 | 561 |

Generic hobby "2020 B-type" (NopSCADlib E2020) [I NOP]: slot 6, cavity 12, lip 2, bore 4.2 (M5); E3030: slot 8, cavity 16.5, bore 6.8; E4040: slot 10, cavity 20, bore 10.5. Note bore conflict (Rexroth-compatible 5.5 vs generic 4.2 for 2020) — different "B-type" vendors differ; do not treat 2020 bore as standard. Misumi HFS5-2020 centre tap M5 × 15 [V MIS-EXT snippet].

**T-nut kinds** (for catalogue rows; per slot width & system): slide-in (inserted from profile end; OpenBuilds T-nut), drop-in / roll-in (spring-ball or rhombic "hammer" nut, inserted from the face after assembly), pre-assembly nuts; must match **both** system type and slot width [I MOT]. No dimension tables collected for nuts — **gap** (Misumi nut PDF exists: https://pt.misumi-ec.com/files/images/products/docs/nutsforaluminiumextrusions.pdf).

V-slot vs T-slot: V-slot 20 series uses the same 6 mm-class neck and M5 hardware as B-type 2020, so B-type slot-6 drop-in nuts commonly fit [A — not verified dimensionally: V-slot neck 6.25 vs B-type opening 6.2].

---

## 5. Other guides

- **Crossed-roller slides — THK VR** [V THK-VR]: sizes VR1, 2, 3, 4, 6, 9, 12, 15, 18. Basic load rating **per roller** (kN, C / C0): VR1 0.152/0.153; VR2 0.276/0.271; VR3 0.639/0.611; VR4 1.38/1.35; VR6 3.78/3.78; VR9 9.53/9.48; VR12 17.6/17.2; VR15 27.9/26.8; VR18 40.9/38.8. Rating of a set depends on rollers in load zone (C·Z^(…) rule — not read, gap). Model codes like VR 9-200×10Z (rail length × roller count) [I search]. Mounting thread scale M2 (VR1) … M14 (VR18) [I search; only VR18 M14 seen in a model code]. Rail width/height/roller Ø — **gap**.
- **Dovetail slides**: no dimensional standard found. Open generators: BOSL2 `dovetail()` (gender, width, height, slide, angle/slope, taper, chamfer, round) and `slider()`/`rail()` (default flank angle 30°) [I BOSL2, BSD-2]. Machine-tool dovetail angles (often quoted 45/55/60°) — not verified [A].
- **Drawer slides (ball-bearing telescopic)**: EN 15338:2024 governs furniture extension-element strength/durability test methods; values in Annex C not readable [V EN15338]. Maker rating convention (Accuride): rating = dynamic (cycled) load an **18″ (457 mm) pair** carries without failure (some sheets 22″ slide in 24″ drawer); **rating decreases proportionally beyond 18″**; 3832 series 100 lb (45 kg) per pair, full extension, 50,000 cycles, 12.7 × 45.7 mm section [V ACC via search snippets]. Seed as a rule row: `C_len = C_18in × min(1, 457/L)` [D from Accuride text].
- **Shafts with printed carriages**: OpenSCAD libraries model LM bushings + SK/SCS (NopSCADlib, MCAD, BOSL2 `linear_bearing_housing()`), so printed carriages around LMxUU can be generated openly. Voron-0/Voron-2 (GPL-3.0) use MGN rails, not shafts [I LICENSE via API].

---

## 6. Open generators / libraries (licence read from LICENSE file or repo licence field, 2026-12-12)

| repo | what it has for this module | licence (read) | open by our rule? |
|---|---|---|---|
| **nophead/NopSCADlib** https://github.com/nophead/NopSCADlib | rails MGN5/7/9/12/15, SSR15, HGH15CA/20CA + carriages; LM3–16 UU/LUU/OP; SK8–16; SCS6–16 UU/LUU; SBR16; extrusions Makerbeam, 1515, 2020/2040/2060/2080, 3030/3060, 4040/4080 (+t variants); extrusion brackets; leadnuts; rods | **GPL-3.0** (COPYING) | yes (copyleft) |
| **BelfrySCAD/BOSL2** https://github.com/BelfrySCAD/BOSL2 | `linear_bearing()`, `lmXuu_info()` LM4–LM100 (d, D, L), `linear_bearing_housing()`, `slider()`/`rail()` dovetail slide, `dovetail()` joiner | **BSD-2-Clause** | yes |
| **openscad/MCAD** https://github.com/openscad/MCAD | `linear_bearing.scad` LM3–LM100 with groove B/D1/W | repo LGPL-2.1 (lgpl-2.1.txt); this file header: "Dual licenced under CC BY-SA 3.0 and LGPL2 or later" | yes |
| **build123d/bd_warehouse** https://github.com/build123d/bd_warehouse | `open_builds.py`: V-slot 20×20/40/60/80, 40×40 profiles, C-Beam, gantry plates, Xtreme solid V wheel, eccentric spacer, T-nut, spacers, lead screw + anti-backlash nut block; also bearings, flanges | **Apache-2.0** (code); the modelled designs are OpenBuilds CC BY-SA 4.0 → keep the OpenBuilds attribution when shipping geometry | yes |
| **mmalecki/openscad-v-slot** | V-slot profile parameters + renderer | **MIT** | yes |
| **eraga/openscad_vslot_wheels** | Delrin/PC/steel/mini V wheels, spacer/eccentric, wheel plates (hole tables) for NopSCADlib | **MIT** | yes |
| **FabioTavernini/ExtrusionWB** (FreeCAD "TSlotWorkbench") | parametric metric T-slot profiles; B-type 2020/3030/4040 real slot dims; brackets, T-nuts, feet | **LGPL-2.1** | yes |
| **shaise/FreeCAD_FastenersWB** | fasteners incl. GN 505 / 505.4 / 506 / 507 T-slot nut data (FsData) | **LGPL-2.1** | yes |
| boltsparts/BOLTS_archive | parametric profiles (C/I/L/Z/hollow), extrusions.blt | GPL-3.0 (archived 2023) | yes, archived |
| gumyr/cq_warehouse | fasteners, threads, bearings — **no rails/extrusion** | Apache-2.0 | n/a |
| FreeCAD/FreeCAD-library | parts library | NOASSERTION (mixed) | check per file |
| PeithonKing/PrintableParts (printed roller linear rail) | | NOASSERTION | **not open** until a licence is found |
| machineagency/jubilee | | NOASSERTION | check |

Best fits: **NopSCADlib** (widest catalogue, GPL-3.0 — fine for us, copyleft) for rails/bushings/SK/SCS/extrusions; **bd_warehouse** (Apache-2.0) for OpenBuilds V-slot system in build123d (Python → easiest to wrap as treeObject generators); **BOSL2** (BSD-2) for dovetail slides and LM housings; **ExtrusionWB** (LGPL-2.1) for B-type T-slot geometry in FreeCAD.
No open, sourced generator found for HIWIN-exact HG/HGW carriages beyond NopSCADlib's two HGH sizes — we generate from the tables in §2.3.

---

## 7. Gaps (unknown stays unknown)

1. ISO 12090-1 / DIN 645-1 / ISO 10285 / ISO 13012-1 / EN 15338 tables — paywalled; only scope/TOC. Which LM/LME line = ISO 10285 series 1/3 unconfirmed.
2. THK HSR / RSR / SR, NSK PU/PE/NH, Misumi SSEB/SE2B/RSE2B, Bosch Rexroth miniature + standard block dims and ratings — not extracted (HTML pages lack tables; PDFs login/404/unparseable).
3. MGN E_min per size (HIWIN table omits; NopSCADlib values [I] only); MGWR9 standard length list garbled; rail kg/m for MG.
4. Rated basis (50 km) for HIW-MG table not restated in the pages read.
5. SHF supports; SBR sizes other than 16; shaft roughness spec.
6. 80/20 inch slot dimensions (conflicting); item I-type dims; T-nut dimension tables.
7. V-wheel load ratings / creep; Mini V bearing exact designation (MR105 is an inference).
8. Crossed-roller rail cross-sections and set-rating rule; dovetail angle conventions.
9. Roller profile rail tables.

---

## 8. Seed rows (JSON)

Conventions: lengths mm, forces kN unless `_N`, moments N·m. `evidence` per row = weakest mark used in that row. `rating_basis_km` given where known.

```json
{"family_table": "mech_profile_rail_miniature", "rows": [
{"family":"mgn","size":"5","carriage":"C-O","H_mm":6,"H1_mm":1.5,"N_mm":3.5,"carriage_w_mm":12,"B_mm":8,"C_hole_mm":null,"L1_mm":9.6,"carriage_l_mm":16,"carriage_screw":"M2x1.5","rail_w_mm":5,"rail_h_mm":3.6,"rail_cb_D_mm":3.6,"rail_cb_h_mm":0.8,"rail_hole_d_mm":2.4,"hole_pitch_mm":15,"E_std_mm":5,"rail_screw":"M2x6","C_kN":0.54,"C0_kN":0.84,"MR_Nm":null,"MP_Nm":null,"MY_Nm":null,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"5","carriage":"H-O","H_mm":6,"H1_mm":1.5,"N_mm":3.5,"carriage_w_mm":12,"B_mm":8,"C_hole_mm":null,"L1_mm":12.6,"carriage_l_mm":19,"carriage_screw":"M2x1.5","rail_w_mm":5,"rail_h_mm":3.6,"rail_cb_D_mm":3.6,"rail_cb_h_mm":0.8,"rail_hole_d_mm":2.4,"hole_pitch_mm":15,"E_std_mm":5,"rail_screw":"M2x6","C_kN":0.67,"C0_kN":1.08,"MR_Nm":null,"MP_Nm":null,"MY_Nm":null,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"7","carriage":"C","H_mm":8,"H1_mm":1.5,"N_mm":5,"carriage_w_mm":17,"B_mm":12,"C_hole_mm":8,"L1_mm":13.5,"carriage_l_mm":22.5,"carriage_screw":"M2x2.5","rail_w_mm":7,"rail_h_mm":4.8,"rail_cb_D_mm":4.2,"rail_cb_h_mm":2.3,"rail_hole_d_mm":2.4,"hole_pitch_mm":15,"E_std_mm":5,"rail_screw":"M2x6","C_kN":0.98,"C0_kN":1.24,"MR_Nm":4.70,"MP_Nm":2.84,"MY_Nm":2.84,"block_kg":0.010,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"7","carriage":"H","H_mm":8,"H1_mm":1.5,"N_mm":5,"carriage_w_mm":17,"B_mm":12,"C_hole_mm":13,"L1_mm":21.8,"carriage_l_mm":30.8,"carriage_screw":"M2x2.5","rail_w_mm":7,"rail_h_mm":4.8,"rail_cb_D_mm":4.2,"rail_cb_h_mm":2.3,"rail_hole_d_mm":2.4,"hole_pitch_mm":15,"E_std_mm":5,"rail_screw":"M2x6","C_kN":1.37,"C0_kN":1.96,"MR_Nm":7.64,"MP_Nm":4.80,"MY_Nm":4.80,"block_kg":0.015,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"9","carriage":"C","H_mm":10,"H1_mm":2,"N_mm":5.5,"carriage_w_mm":20,"B_mm":15,"C_hole_mm":10,"L1_mm":18.9,"carriage_l_mm":28.9,"carriage_screw":"M3x3","rail_w_mm":9,"rail_h_mm":6.5,"rail_cb_D_mm":6,"rail_cb_h_mm":3.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":20,"E_std_mm":7.5,"rail_screw":"M3x8","C_kN":1.86,"C0_kN":2.55,"MR_Nm":11.76,"MP_Nm":7.35,"MY_Nm":7.35,"block_kg":0.016,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"9","carriage":"H","H_mm":10,"H1_mm":2,"N_mm":5.5,"carriage_w_mm":20,"B_mm":15,"C_hole_mm":16,"L1_mm":29.9,"carriage_l_mm":39.9,"carriage_screw":"M3x3","rail_w_mm":9,"rail_h_mm":6.5,"rail_cb_D_mm":6,"rail_cb_h_mm":3.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":20,"E_std_mm":7.5,"rail_screw":"M3x8","C_kN":2.55,"C0_kN":4.02,"MR_Nm":19.60,"MP_Nm":18.62,"MY_Nm":18.62,"block_kg":0.026,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"12","carriage":"C","H_mm":13,"H1_mm":3,"N_mm":7.5,"carriage_w_mm":27,"B_mm":20,"C_hole_mm":15,"L1_mm":21.7,"carriage_l_mm":34.7,"carriage_screw":"M3x3.5","rail_w_mm":12,"rail_h_mm":8,"rail_cb_D_mm":6,"rail_cb_h_mm":4.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":25,"E_std_mm":10,"rail_screw":"M3x8","C_kN":2.84,"C0_kN":3.92,"MR_Nm":25.48,"MP_Nm":13.72,"MY_Nm":13.72,"block_kg":0.034,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"12","carriage":"H","H_mm":13,"H1_mm":3,"N_mm":7.5,"carriage_w_mm":27,"B_mm":20,"C_hole_mm":20,"L1_mm":32.4,"carriage_l_mm":45.4,"carriage_screw":"M3x3.5","rail_w_mm":12,"rail_h_mm":8,"rail_cb_D_mm":6,"rail_cb_h_mm":4.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":25,"E_std_mm":10,"rail_screw":"M3x8","C_kN":3.72,"C0_kN":5.88,"MR_Nm":38.22,"MP_Nm":36.26,"MY_Nm":36.26,"block_kg":0.054,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"15","carriage":"C","H_mm":16,"H1_mm":4,"N_mm":8.5,"carriage_w_mm":32,"B_mm":25,"C_hole_mm":20,"L1_mm":26.7,"carriage_l_mm":42.1,"carriage_screw":"M3x4","rail_w_mm":15,"rail_h_mm":10,"rail_cb_D_mm":6,"rail_cb_h_mm":4.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":40,"E_std_mm":15,"rail_screw":"M3x10","C_kN":4.61,"C0_kN":5.59,"MR_Nm":45.08,"MP_Nm":21.56,"MY_Nm":21.56,"block_kg":0.059,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgn","size":"15","carriage":"H","H_mm":16,"H1_mm":4,"N_mm":8.5,"carriage_w_mm":32,"B_mm":25,"C_hole_mm":25,"L1_mm":43.4,"carriage_l_mm":58.8,"carriage_screw":"M3x4","rail_w_mm":15,"rail_h_mm":10,"rail_cb_D_mm":6,"rail_cb_h_mm":4.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":40,"E_std_mm":15,"rail_screw":"M3x10","C_kN":6.37,"C0_kN":9.11,"MR_Nm":73.50,"MP_Nm":57.82,"MY_Nm":57.82,"block_kg":0.092,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"7","carriage":"C","H_mm":9,"H1_mm":1.9,"N_mm":5.5,"carriage_w_mm":25,"B_mm":19,"C_hole_mm":10,"L1_mm":21,"carriage_l_mm":31.2,"carriage_screw":"M3x3","rail_w_mm":14,"rail_h_mm":5.2,"rail_cb_D_mm":6,"rail_cb_h_mm":3.2,"rail_hole_d_mm":3.5,"hole_pitch_mm":30,"E_std_mm":10,"rail_screw":"M3x6","C_kN":1.37,"C0_kN":2.06,"MR_Nm":15.70,"MP_Nm":7.14,"MY_Nm":7.14,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"7","carriage":"H","H_mm":9,"H1_mm":1.9,"N_mm":5.5,"carriage_w_mm":25,"B_mm":19,"C_hole_mm":19,"L1_mm":30.8,"carriage_l_mm":41,"carriage_screw":"M3x3","rail_w_mm":14,"rail_h_mm":5.2,"rail_cb_D_mm":6,"rail_cb_h_mm":3.2,"rail_hole_d_mm":3.5,"hole_pitch_mm":30,"E_std_mm":10,"rail_screw":"M3x6","C_kN":1.77,"C0_kN":3.14,"MR_Nm":23.45,"MP_Nm":15.53,"MY_Nm":15.53,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"9","carriage":"C","H_mm":12,"H1_mm":2.9,"N_mm":6,"carriage_w_mm":30,"B_mm":21,"C_hole_mm":12,"L1_mm":27.5,"carriage_l_mm":39.3,"carriage_screw":"M3x3","rail_w_mm":18,"rail_h_mm":7,"rail_cb_D_mm":6,"rail_cb_h_mm":4.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":30,"E_std_mm":10,"rail_screw":"M3x8","C_kN":2.75,"C0_kN":4.12,"MR_Nm":40.12,"MP_Nm":18.96,"MY_Nm":18.96,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"9","carriage":"H","H_mm":12,"H1_mm":2.9,"N_mm":6,"carriage_w_mm":30,"B_mm":23,"C_hole_mm":24,"L1_mm":38.5,"carriage_l_mm":50.7,"carriage_screw":"M3x3","rail_w_mm":18,"rail_h_mm":7,"rail_cb_D_mm":6,"rail_cb_h_mm":4.5,"rail_hole_d_mm":3.5,"hole_pitch_mm":30,"E_std_mm":10,"rail_screw":"M3x8","C_kN":3.43,"C0_kN":5.89,"MR_Nm":54.54,"MP_Nm":34.00,"MY_Nm":34.00,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"12","carriage":"C","H_mm":14,"H1_mm":3.4,"N_mm":8,"carriage_w_mm":40,"B_mm":28,"C_hole_mm":15,"L1_mm":31.3,"carriage_l_mm":46.1,"carriage_screw":"M3x3.6","rail_w_mm":24,"rail_h_mm":8.5,"rail_cb_D_mm":8,"rail_cb_h_mm":4.5,"rail_hole_d_mm":4.5,"hole_pitch_mm":40,"E_std_mm":15,"rail_screw":"M4x8","C_kN":3.92,"C0_kN":5.59,"MR_Nm":70.34,"MP_Nm":27.80,"MY_Nm":27.80,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"12","carriage":"H","H_mm":14,"H1_mm":3.4,"N_mm":8,"carriage_w_mm":40,"B_mm":28,"C_hole_mm":28,"L1_mm":45.6,"carriage_l_mm":60.4,"carriage_screw":"M3x3.6","rail_w_mm":24,"rail_h_mm":8.5,"rail_cb_D_mm":8,"rail_cb_h_mm":4.5,"rail_hole_d_mm":4.5,"hole_pitch_mm":40,"E_std_mm":15,"rail_screw":"M4x8","C_kN":5.10,"C0_kN":8.24,"MR_Nm":102.70,"MP_Nm":57.37,"MY_Nm":57.37,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"15","carriage":"C","H_mm":16,"H1_mm":3.4,"N_mm":9,"carriage_w_mm":60,"B_mm":45,"C_hole_mm":20,"L1_mm":38,"carriage_l_mm":54.8,"carriage_screw":"M4x4.2","rail_w_mm":42,"rail_wb_mm":23,"rail_h_mm":9.5,"rail_cb_D_mm":8,"rail_cb_h_mm":4.5,"rail_hole_d_mm":4.5,"hole_pitch_mm":40,"E_std_mm":15,"rail_screw":"M4x10","C_kN":6.77,"C0_kN":9.22,"MR_Nm":199.34,"MP_Nm":56.66,"MY_Nm":56.66,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"},
{"family":"mgw","size":"15","carriage":"H","H_mm":16,"H1_mm":3.4,"N_mm":9,"carriage_w_mm":60,"B_mm":45,"C_hole_mm":35,"L1_mm":57,"carriage_l_mm":73.8,"carriage_screw":"M4x4.2","rail_w_mm":42,"rail_wb_mm":23,"rail_h_mm":9.5,"rail_cb_D_mm":8,"rail_cb_h_mm":4.5,"rail_hole_d_mm":4.5,"hole_pitch_mm":40,"E_std_mm":15,"rail_screw":"M4x10","C_kN":8.93,"C0_kN":13.38,"MR_Nm":299.01,"MP_Nm":122.60,"MY_Nm":122.60,"block_kg":0.215,"source":"https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf","evidence":"V"}
]}
```

```json
{"family_table": "mech_profile_rail_classes", "rows": [
{"family":"mg","kind":"preload","code":"ZF","definition":"clearance 4-10 um","accuracy":"C","source":"HIWIN MG G99TE24-2410 Table 2-4-6","evidence":"V"},
{"family":"mg","kind":"preload","code":"Z0","definition":"clearance 0-3 um","accuracy":"C-P","source":"HIWIN MG Table 2-4-6","evidence":"V"},
{"family":"mg","kind":"preload","code":"Z1","definition":"preload 0.02*C","accuracy":"C-P","source":"HIWIN MG Table 2-4-6","evidence":"V"},
{"family":"hg","kind":"preload","code":"Z0","definition":"0-0.02*C","source":"HIWIN GmbH GW-11-6-EN-2302-K Table 3.3","evidence":"V"},
{"family":"hg","kind":"preload","code":"ZA","definition":"0.05-0.07*C","source":"HIWIN GmbH Table 3.3","evidence":"V"},
{"family":"hg","kind":"preload","code":"ZB","definition":">0.1*C","source":"HIWIN GmbH Table 3.3","evidence":"V"},
{"family":"mg","kind":"accuracy","code":"C","H_tol_mm":0.04,"N_tol_mm":0.04,"H_pair_var_mm":0.03,"source":"HIWIN MG Table 2-4-3","evidence":"V"},
{"family":"mg","kind":"accuracy","code":"H","H_tol_mm":0.02,"N_tol_mm":0.025,"H_pair_var_mm":0.015,"source":"HIWIN MG Table 2-4-3","evidence":"V"},
{"family":"mg","kind":"accuracy","code":"P","H_tol_mm":0.01,"N_tol_mm":0.015,"H_pair_var_mm":0.007,"source":"HIWIN MG Table 2-4-3","evidence":"V"},
{"family":"hg","size_group":"15-20","kind":"accuracy","code":"C","H_tol":"+-0.1","H_var_mm":0.02,"N_var_mm":0.02,"source":"HIWIN GmbH Table 3.15","evidence":"V"},
{"family":"hg","size_group":"15-20","kind":"accuracy","code":"H","H_tol":"+-0.03","H_var_mm":0.01,"N_var_mm":0.01,"source":"HIWIN GmbH Table 3.15","evidence":"V"},
{"family":"hg","size_group":"15-20","kind":"accuracy","code":"P","H_tol":"0/-0.03 assembled; +-0.015 unassembled","H_var_mm":0.006,"N_var_mm":0.006,"source":"HIWIN GmbH Table 3.15","evidence":"V"},
{"family":"hg","size_group":"15-20","kind":"accuracy","code":"SP","H_tol":"0/-0.015","H_var_mm":0.004,"N_var_mm":0.004,"source":"HIWIN GmbH Table 3.15","evidence":"V"},
{"family":"hg","size_group":"15-20","kind":"accuracy","code":"UP","H_tol":"0/-0.008","H_var_mm":0.003,"N_var_mm":0.003,"source":"HIWIN GmbH Table 3.15","evidence":"V"},
{"family":"any_ball_guide","kind":"life_equation","expr":"L_km = (fH*fT*fC/fW * C/P)^3 * 50","C_basis_km":50,"source":"https://www.thk.com/eu/en/products/LM_guide/selection/0007/","evidence":"V"},
{"family":"any_roller_guide","kind":"life_equation","expr":"L_km = (fH*fT*fC/fW * C/P)^(10/3) * 100","C_basis_km":100,"source":"https://www.thk.com/eu/en/products/LM_guide/selection/0007/","evidence":"V"},
{"family":"any_ball","kind":"basis_conversion","expr":"C100 = C50 / 1.26","source":"Samick 1501E p.62 footnote","evidence":"V"},
{"family":"any_roller","kind":"basis_conversion","expr":"C100 = C50 / 1.23","source":"derived 2^(3/10)","evidence":"D"},
{"family":"any","kind":"factor_fC","values":{"1":1.0,"2":0.81,"3":0.72,"4":0.66,"5":0.61,"6+":0.60},"source":"https://www.thk.com/eu/en/products/LM_guide/selection/0007/","evidence":"V"},
{"family":"any","kind":"factor_fW","values":[{"speed":"V<=0.25 m/s","fW":[1.0,1.2]},{"speed":"0.25-1 m/s","fW":[1.2,1.5]},{"speed":"1-2 m/s","fW":[1.5,2.0]},{"speed":">2 m/s","fW":[2.0,3.5]}],"source":"https://www.thk.com/eu/en/products/LM_guide/selection/0007/","evidence":"V"},
{"family":"any","kind":"rail_length_rule","expr":"L = (n-1)*P + 2*E ; E <= P/2 ; E >= E_min","source":"HIWIN MG Eq.2.4","evidence":"V"}
]}
```

```json
{"family_table": "mech_rail_standard_lengths", "rows": [
{"family":"mgn","size":"5","hole_pitch_mm":15,"E_std_mm":5,"std_lengths_mm":[40,55,70,100,130,160],"max_std_len_mm":250,"max_len_mm":250,"E_min_mm":5,"E_min_evidence":"I","source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgn","size":"7","hole_pitch_mm":15,"E_std_mm":5,"std_lengths_mm":[40,55,70,85,100,130],"max_std_len_mm":595,"max_len_mm":600,"E_min_mm":5,"E_min_evidence":"I","source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgn","size":"9","hole_pitch_mm":20,"E_std_mm":7.5,"std_lengths_mm":[55,75,95,115,135,155,175,195,275,375],"max_std_len_mm":1195,"max_len_mm":1200,"E_min_mm":5,"E_min_evidence":"I","source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgn","size":"12","hole_pitch_mm":25,"E_std_mm":10,"std_lengths_mm":[70,95,120,145,170,195,220,245,270,320,370,470,570,695],"max_std_len_mm":1995,"max_len_mm":2000,"E_min_mm":7.5,"E_min_evidence":"I","source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgn","size":"15","hole_pitch_mm":40,"E_std_mm":15,"std_lengths_mm":[70,110,150,190,230,270,310,350,390,430,470,550,670,870],"max_std_len_mm":1990,"max_len_mm":2000,"E_min_mm":10,"E_min_evidence":"I","source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgw","size":"12","hole_pitch_mm":40,"E_std_mm":15,"std_lengths_mm":[110,150,190,230,270,310,350,390,430,510,590,750,910,1070],"max_std_len_mm":1990,"max_len_mm":2000,"source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgw","size":"15","hole_pitch_mm":40,"E_std_mm":15,"std_lengths_mm":[110,150,190,230,270,310,350,390,430,510,590,750,910,1070],"max_std_len_mm":1990,"max_len_mm":2000,"source":"HIWIN MG Table 2-4-15","evidence":"V"},
{"family":"mgn","size":"7","check":"robot_arm_rails","len_mm":100,"holes":7,"E_mm":5,"ok":true,"evidence":"D"},
{"family":"mgn","size":"7","check":"robot_arm_rails","len_mm":150,"holes":10,"E_mm":7.5,"ok":true,"note":"E = P/2 limit","evidence":"D"},
{"family":"mgn","size":"7","check":"robot_arm_rails","len_mm":200,"holes":13,"E_mm":10,"ok":false,"note":"E > P/2; 14 holes gives E 2.5 < E_min 5","evidence":"D"}
]}
```

```json
{"family_table": "mech_profile_rail_standard", "rows": [
{"family":"hgh","size":"15","carriage":"CA","H_mm":28,"H1_mm":4.3,"N_mm":9.5,"carriage_w_mm":34,"B_mm":26,"C_hole_mm":26,"L1_mm":39.4,"carriage_l_mm":61.4,"carriage_screw":"M4x5","rail_w_mm":15,"rail_h_mm":15,"hole_pitch_mm":60,"rail_screw":"M4x20","E_min_mm":6,"E_max_mm":54,"C_kN":14.7,"C0_kN":23.47,"MR_Nm":120,"MP_Nm":100,"MY_Nm":100,"rating_basis_km":50,"edition":"HIWIN GmbH 2023","source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"20","carriage":"CA","H_mm":30,"H1_mm":4.6,"N_mm":12,"carriage_w_mm":44,"B_mm":32,"C_hole_mm":36,"L1_mm":50.5,"carriage_l_mm":77.5,"carriage_screw":"M5x6","rail_w_mm":20,"rail_h_mm":17.5,"hole_pitch_mm":60,"rail_screw":"M5x20","E_min_mm":7,"E_max_mm":53,"C_kN":27.1,"C0_kN":36.68,"MR_Nm":270,"MP_Nm":200,"MY_Nm":200,"rating_basis_km":50,"edition":"HIWIN GmbH 2023","source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"20","carriage":"HA","H_mm":30,"H1_mm":4.6,"N_mm":12,"carriage_w_mm":44,"B_mm":32,"C_hole_mm":50,"L1_mm":65.2,"carriage_l_mm":92.2,"carriage_screw":"M5x6","rail_w_mm":20,"rail_h_mm":17.5,"hole_pitch_mm":60,"rail_screw":"M5x20","C_kN":32.7,"C0_kN":47.96,"MR_Nm":350,"MP_Nm":350,"MY_Nm":350,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"25","carriage":"CA","H_mm":40,"H1_mm":5.5,"N_mm":12.5,"carriage_w_mm":48,"B_mm":35,"C_hole_mm":35,"L1_mm":58,"carriage_l_mm":84,"carriage_screw":"M6x8","rail_w_mm":23,"rail_h_mm":22,"hole_pitch_mm":60,"rail_screw":"M6x25","E_min_mm":8,"E_max_mm":52,"C_kN":34.9,"C0_kN":52.82,"MR_Nm":420,"MP_Nm":330,"MY_Nm":330,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"25","carriage":"HA","H_mm":40,"H1_mm":5.5,"N_mm":12.5,"carriage_w_mm":48,"B_mm":35,"C_hole_mm":50,"L1_mm":78.6,"carriage_l_mm":104.6,"carriage_screw":"M6x8","rail_w_mm":23,"rail_h_mm":22,"hole_pitch_mm":60,"rail_screw":"M6x25","C_kN":42.2,"C0_kN":69.07,"MR_Nm":560,"MP_Nm":570,"MY_Nm":570,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"30","carriage":"CA","H_mm":45,"H1_mm":6,"N_mm":16,"carriage_w_mm":60,"B_mm":40,"C_hole_mm":40,"L1_mm":70,"carriage_l_mm":97.4,"carriage_screw":"M8x10","rail_w_mm":28,"rail_h_mm":26,"hole_pitch_mm":80,"rail_screw":"M8x30","E_min_mm":9,"E_max_mm":71,"C_kN":48.5,"C0_kN":71.87,"MR_Nm":660,"MP_Nm":530,"MY_Nm":530,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"30","carriage":"HA","H_mm":45,"H1_mm":6,"N_mm":16,"carriage_w_mm":60,"B_mm":40,"C_hole_mm":60,"L1_mm":93,"carriage_l_mm":120.4,"carriage_screw":"M8x10","rail_w_mm":28,"rail_h_mm":26,"hole_pitch_mm":80,"rail_screw":"M8x30","C_kN":58.6,"C0_kN":93.99,"MR_Nm":880,"MP_Nm":920,"MY_Nm":920,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"35","carriage":"CA","H_mm":55,"H1_mm":7.5,"N_mm":18,"carriage_w_mm":70,"B_mm":50,"C_hole_mm":50,"L1_mm":80,"carriage_l_mm":112.4,"carriage_screw":"M8x12","rail_w_mm":34,"rail_h_mm":29,"hole_pitch_mm":80,"rail_screw":"M8x35","E_min_mm":9,"E_max_mm":71,"C_kN":64.6,"C0_kN":93.99,"MR_Nm":1160,"MP_Nm":810,"MY_Nm":810,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"35","carriage":"HA","H_mm":55,"H1_mm":7.5,"N_mm":18,"carriage_w_mm":70,"B_mm":50,"C_hole_mm":72,"L1_mm":105.8,"carriage_l_mm":138.2,"carriage_screw":"M8x12","rail_w_mm":34,"rail_h_mm":29,"hole_pitch_mm":80,"rail_screw":"M8x35","C_kN":77.9,"C0_kN":122.77,"MR_Nm":1540,"MP_Nm":1400,"MY_Nm":1400,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"45","carriage":"CA","H_mm":70,"H1_mm":9.5,"N_mm":20.5,"carriage_w_mm":86,"B_mm":60,"C_hole_mm":60,"L1_mm":97,"carriage_l_mm":139.4,"carriage_screw":"M10x17","rail_w_mm":45,"rail_h_mm":38,"hole_pitch_mm":105,"rail_screw":"M12x45","E_min_mm":12,"E_max_mm":93,"C_kN":103.8,"C0_kN":146.71,"MR_Nm":1980,"MP_Nm":1550,"MY_Nm":1550,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"45","carriage":"HA","H_mm":70,"H1_mm":9.5,"N_mm":20.5,"carriage_w_mm":86,"B_mm":60,"C_hole_mm":80,"L1_mm":128.8,"carriage_l_mm":171.2,"carriage_screw":"M10x17","rail_w_mm":45,"rail_h_mm":38,"hole_pitch_mm":105,"rail_screw":"M12x45","C_kN":125.3,"C0_kN":191.85,"MR_Nm":2630,"MP_Nm":2680,"MY_Nm":2680,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgw","size":"15","carriage":"CC","H_mm":24,"H1_mm":4.3,"N_mm":16,"carriage_w_mm":47,"B_mm":38,"C_hole_mm":30,"L1_mm":39.4,"carriage_l_mm":61.4,"carriage_screw":"M5 thru-tapped","rail_w_mm":15,"rail_h_mm":15,"hole_pitch_mm":60,"rail_screw":"M4x20","C_kN":14.7,"C0_kN":23.47,"MR_Nm":120,"MP_Nm":100,"MY_Nm":100,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgw","size":"20","carriage":"CC","H_mm":30,"H1_mm":4.6,"N_mm":21.5,"carriage_w_mm":63,"B_mm":53,"C_hole_mm":40,"L1_mm":50.5,"carriage_l_mm":77.5,"carriage_screw":"M6 thru-tapped","rail_w_mm":20,"rail_h_mm":17.5,"hole_pitch_mm":60,"rail_screw":"M5x20","C_kN":27.1,"C0_kN":36.68,"MR_Nm":270,"MP_Nm":200,"MY_Nm":200,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgw","size":"25","carriage":"CC","H_mm":36,"H1_mm":5.5,"N_mm":23.5,"carriage_w_mm":70,"B_mm":57,"C_hole_mm":45,"L1_mm":58,"carriage_l_mm":84,"carriage_screw":"M8 thru-tapped","rail_w_mm":23,"rail_h_mm":22,"hole_pitch_mm":60,"rail_screw":"M6x25","C_kN":34.9,"C0_kN":52.82,"MR_Nm":420,"MP_Nm":330,"MY_Nm":330,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgw","size":"30","carriage":"CC","H_mm":42,"H1_mm":6,"N_mm":31,"carriage_w_mm":90,"B_mm":72,"C_hole_mm":52,"L1_mm":70,"carriage_l_mm":97.4,"carriage_screw":"M10 thru-tapped","rail_w_mm":28,"rail_h_mm":26,"hole_pitch_mm":80,"rail_screw":"M8x30","C_kN":48.5,"C0_kN":71.87,"MR_Nm":660,"MP_Nm":530,"MY_Nm":530,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgw","size":"35","carriage":"CC","H_mm":48,"H1_mm":7.5,"N_mm":33,"carriage_w_mm":100,"B_mm":82,"C_hole_mm":62,"L1_mm":80,"carriage_l_mm":112.4,"carriage_screw":"M10 thru-tapped","rail_w_mm":34,"rail_h_mm":29,"hole_pitch_mm":80,"rail_screw":"M8x35","C_kN":64.6,"C0_kN":93.99,"MR_Nm":1160,"MP_Nm":810,"MY_Nm":810,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgw","size":"45","carriage":"CC","H_mm":60,"H1_mm":9.5,"N_mm":37.5,"carriage_w_mm":120,"B_mm":100,"C_hole_mm":80,"L1_mm":97,"carriage_l_mm":139.4,"carriage_screw":"M12 thru-tapped","rail_w_mm":45,"rail_h_mm":38,"hole_pitch_mm":105,"rail_screw":"M12x45","C_kN":103.8,"C0_kN":146.71,"MR_Nm":1980,"MP_Nm":1550,"MY_Nm":1550,"rating_basis_km":50,"source":"https://almotion.nl/wp-content/uploads/2020/01/HG_QH_serie.pdf","evidence":"V"},
{"family":"hgh","size":"15","carriage":"CA","C_kN":11.38,"C0_kN":25.31,"edition":"HIWIN 2005 G99LE16-0502 (superseded ratings; dims same)","source":"https://damencnc.com/userdata/file/730-3_HIWIN_Manual.pdf","evidence":"V"}
]}
```

```json
{"family_table": "mech_profile_rail_interchange", "rows": [
{"envelope":"4-row 45deg heavy, DIN 645 series","sizes":[15,20,25,30,35,45],"ewellix":"LLTH","thk":"HSR","thomson":"511","hiwin_2ball":"LGW/LGH","hiwin_4ball":"HGW/HGH","swap_rule":"swap rail AND carriage together","source":"https://automationdistribution.com/content/EL-04004-US-profile-rail-guides-INTERCHANGE_web.pdf","evidence":"V"},
{"envelope":"compact","sizes":[15,20,25,30,35,40,45],"ewellix":"LLTH (U/SU)","thk":"SR","thomson":null,"hiwin_2ball":"AGH","hiwin_4ball":"EG (15-30)","note":"sizes 20/25 dimensional differences","source":"https://automationdistribution.com/content/EL-04004-US-profile-rail-guides-INTERCHANGE_web.pdf","evidence":"V"},
{"kind":"accuracy_map","ewellix":["P5","P3","P1"],"thk":[null,"H","P"],"thomson":["N","H","P"],"hiwin":["C","H","P"],"evidence":"V","source":"Ewellix EL-04004-US"},
{"kind":"preload_map","ewellix":["T0","T1","T2"],"thk":[null,"C1","C0"],"thomson":["0","1","2"],"hiwin_4ball":["Z0","ZA","ZB"],"evidence":"V","source":"Ewellix EL-04004-US"}
]}
```

```json
{"family_table": "mech_linear_bushing", "rows": [
{"family":"lm","size":"3","bore_mm":3,"od_mm":7,"len_mm":10,"C_N":null,"C0_N":null,"source":"BOSL2/MCAD/NopSCADlib agree","evidence":"I"},
{"family":"lm","size":"4","bore_mm":4,"od_mm":8,"len_mm":12,"C_N":null,"C0_N":null,"source":"BOSL2/MCAD/NopSCADlib agree","evidence":"I"},
{"family":"lm","size":"5","bore_mm":5,"od_mm":10,"len_mm":15,"groove_B_mm":10.2,"groove_W_mm":1.1,"groove_D1_mm":9.6,"C_N":167,"C0_N":206,"ball_rows":4,"mass_g":4,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"6","bore_mm":6,"od_mm":12,"len_mm":19,"groove_B_mm":13.5,"groove_W_mm":1.1,"groove_D1_mm":11.5,"C_N":200,"C0_N":260,"ball_rows":4,"mass_g":8,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"8S","bore_mm":8,"od_mm":15,"len_mm":17,"groove_B_mm":11.5,"groove_W_mm":1.1,"groove_D1_mm":14.3,"C_N":170,"C0_N":220,"ball_rows":4,"mass_g":11,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"8","bore_mm":8,"od_mm":15,"len_mm":24,"groove_B_mm":17.5,"groove_W_mm":1.1,"groove_D1_mm":14.3,"C_N":260,"C0_N":400,"ball_rows":4,"mass_g":16,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"10","bore_mm":10,"od_mm":19,"len_mm":29,"groove_B_mm":22.0,"groove_W_mm":1.3,"groove_D1_mm":18,"C_N":370,"C0_N":540,"ball_rows":4,"mass_g":30,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"12","bore_mm":12,"od_mm":21,"len_mm":30,"groove_B_mm":23.0,"groove_W_mm":1.3,"groove_D1_mm":20,"C_N":410,"C0_N":590,"ball_rows":4,"mass_g":31.5,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"13","bore_mm":13,"od_mm":23,"len_mm":32,"groove_B_mm":23.0,"groove_W_mm":1.3,"groove_D1_mm":22,"C_N":500,"C0_N":770,"ball_rows":4,"mass_g":43,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"16","bore_mm":16,"od_mm":28,"len_mm":37,"groove_B_mm":26.5,"groove_W_mm":1.6,"groove_D1_mm":27,"C_N":770,"C0_N":1170,"ball_rows":5,"mass_g":69,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"20","bore_mm":20,"od_mm":32,"len_mm":42,"groove_B_mm":30.5,"groove_W_mm":1.6,"groove_D1_mm":30.5,"C_N":860,"C0_N":1370,"ball_rows":5,"mass_g":87,"rating_basis_km":50,"source":"Samick 1501E p.62","evidence":"V"},
{"family":"lm","size":"25","bore_mm":25,"od_mm":40,"len_mm":59,"groove_B_mm":41.0,"groove_W_mm":1.85,"groove_D1_mm":38,"C_N":980,"C0_N":1560,"ball_rows":6,"mass_g":220,"rating_basis_km":50,"source":"Samick 1501E p.63","evidence":"V"},
{"family":"lm","size":"30","bore_mm":30,"od_mm":45,"len_mm":64,"groove_B_mm":44.5,"groove_W_mm":1.85,"groove_D1_mm":43,"C_N":1560,"C0_N":2740,"ball_rows":6,"mass_g":250,"rating_basis_km":50,"source":"Samick 1501E p.63","evidence":"V"},
{"family":"lm","size":"35","bore_mm":35,"od_mm":52,"len_mm":70,"groove_B_mm":49.5,"groove_W_mm":2.1,"groove_D1_mm":49,"C_N":1660,"C0_N":3130,"ball_rows":6,"mass_g":390,"rating_basis_km":50,"source":"Samick 1501E p.63","evidence":"V"},
{"family":"lm","size":"40","bore_mm":40,"od_mm":60,"len_mm":80,"groove_B_mm":60.5,"groove_W_mm":2.1,"groove_D1_mm":57,"C_N":2150,"C0_N":4010,"ball_rows":6,"mass_g":585,"rating_basis_km":50,"source":"Samick 1501E p.63","evidence":"V"},
{"family":"lm","size":"50","bore_mm":50,"od_mm":80,"len_mm":100,"groove_B_mm":74.0,"groove_W_mm":2.6,"groove_D1_mm":76.5,"C_N":3820,"C0_N":7930,"ball_rows":6,"mass_g":1580,"rating_basis_km":50,"source":"Samick 1501E p.63","evidence":"V"},
{"family":"lme","size":"5","bore_mm":5,"od_mm":12,"len_mm":22,"groove_B_mm":14.5,"groove_W_mm":1.1,"groove_D1_mm":11.5,"C_N":200,"C0_N":260,"ball_rows":4,"mass_g":12,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"8","bore_mm":8,"od_mm":16,"len_mm":25,"groove_B_mm":16.5,"groove_W_mm":1.1,"groove_D1_mm":15.2,"C_N":260,"C0_N":400,"ball_rows":4,"mass_g":20,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"12","bore_mm":12,"od_mm":22,"len_mm":32,"groove_B_mm":22.9,"groove_W_mm":1.3,"groove_D1_mm":21,"C_N":410,"C0_N":590,"ball_rows":4,"mass_g":41,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"16","bore_mm":16,"od_mm":26,"len_mm":36,"groove_B_mm":24.9,"groove_W_mm":1.3,"groove_D1_mm":24.9,"C_N":770,"C0_N":1170,"ball_rows":5,"mass_g":57,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"20","bore_mm":20,"od_mm":32,"len_mm":45,"groove_B_mm":31.5,"groove_W_mm":1.6,"groove_D1_mm":30.3,"C_N":860,"C0_N":1370,"ball_rows":5,"mass_g":91,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"25","bore_mm":25,"od_mm":40,"len_mm":58,"groove_B_mm":44.1,"groove_W_mm":1.85,"groove_D1_mm":37.5,"C_N":980,"C0_N":1560,"ball_rows":6,"mass_g":215,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"30","bore_mm":30,"od_mm":47,"len_mm":68,"groove_B_mm":52.1,"groove_W_mm":1.85,"groove_D1_mm":44.5,"C_N":1560,"C0_N":2740,"ball_rows":6,"mass_g":325,"rating_basis_km":50,"source":"Samick 1501E p.102","evidence":"V"},
{"family":"lme","size":"40","bore_mm":40,"od_mm":62,"len_mm":80,"groove_B_mm":60.6,"groove_W_mm":2.15,"groove_D1_mm":59,"C_N":2150,"C0_N":4010,"ball_rows":6,"mass_g":705,"rating_basis_km":50,"source":"Samick 1501E p.103","evidence":"V"},
{"family":"lme","size":"50","bore_mm":50,"od_mm":75,"len_mm":100,"groove_B_mm":77.6,"groove_W_mm":2.65,"groove_D1_mm":72,"C_N":3820,"C0_N":7930,"ball_rows":6,"mass_g":1130,"rating_basis_km":50,"source":"Samick 1501E p.103","evidence":"V"},
{"family":"lm","kind":"fit","grade":"high (no symbol)","housing_loose":"H7","housing_transition":"J7","shaft_normal":"f6,g6","shaft_small_gap":"h6","source":"THK A-532 Tables 1-2","evidence":"V"},
{"family":"lm","kind":"fit","grade":"precision P","housing_loose":"H6","housing_transition":"J6","shaft_normal":"f5,g5","shaft_small_gap":"h5","source":"THK A-532","evidence":"V"},
{"family":"lme","kind":"fit","housing_loose":"H7","housing_transition":"K6,J6","shaft_normal":"h7","shaft_small_gap":"k6","source":"THK A-532","evidence":"V"},
{"family":"any_bushing","kind":"load_direction_factor","rows3":1.0,"rows4":1.41,"rows5":1.46,"rows6":1.28,"source":"THK A-537 Table 1","evidence":"V"},
{"family":"any_bushing","kind":"shaft_hardness","HRC_min":58,"HRC_max":64,"fH_at_range":1.0,"source":"THK A-538","evidence":"V"}
]}
```

```json
{"family_table": "mech_shaft_support_housing", "rows": [
{"family":"sk","size":"8","shaft_mm":8,"centre_h_mm":20,"E_mm":21,"w_mm":42,"thick_mm":14,"overall_h_mm":32.8,"G_mm":6,"P_mm":18,"bolt_pitch_mm":32,"bolt_hole_mm":5.5,"bolt":"M5","source":"https://github.com/nophead/NopSCADlib/blob/master/vitamins/sk_brackets.scad","evidence":"I"},
{"family":"sk","size":"10","shaft_mm":10,"centre_h_mm":20,"E_mm":21,"w_mm":42,"thick_mm":14,"overall_h_mm":32.8,"G_mm":6,"P_mm":18,"bolt_pitch_mm":32,"bolt_hole_mm":5.5,"bolt":"M5","source":"NopSCADlib sk_brackets.scad","evidence":"I"},
{"family":"sk","size":"12","shaft_mm":12,"centre_h_mm":23,"E_mm":21,"w_mm":42,"thick_mm":14,"overall_h_mm":37.5,"G_mm":6,"P_mm":18,"bolt_pitch_mm":32,"bolt_hole_mm":5.5,"bolt":"M5","source":"NopSCADlib sk_brackets.scad","evidence":"I"},
{"family":"sk","size":"16","shaft_mm":16,"centre_h_mm":27,"E_mm":24,"w_mm":48,"thick_mm":16,"overall_h_mm":44,"G_mm":8,"P_mm":25,"bolt_pitch_mm":38,"bolt_hole_mm":5.5,"bolt":"M5","source":"NopSCADlib sk_brackets.scad","evidence":"I"},
{"family":"scs","size":"6UU","bushing":"LM6UU","centre_h_mm":9,"E_mm":15,"w_mm":30,"l_mm":25,"overall_h_mm":18,"G_mm":15,"B_mm":20,"C_mm":15,"bolt":"M4","source":"https://github.com/nophead/NopSCADlib/blob/master/vitamins/bearing_blocks.scad","evidence":"I"},
{"family":"scs","size":"8UU","bushing":"LM8UU","centre_h_mm":11,"E_mm":17,"w_mm":34,"l_mm":30,"overall_h_mm":22,"G_mm":18,"B_mm":24,"C_mm":18,"bolt":"M4","source":"NopSCADlib bearing_blocks.scad","evidence":"I"},
{"family":"scs","size":"10UU","bushing":"LM10UU","centre_h_mm":13,"E_mm":20,"w_mm":40,"l_mm":35,"overall_h_mm":26,"G_mm":21,"B_mm":28,"C_mm":21,"bolt":"M5","source":"NopSCADlib bearing_blocks.scad","evidence":"I"},
{"family":"scs","size":"12UU","bushing":"LM12UU","centre_h_mm":15,"E_mm":21,"w_mm":42,"l_mm":36,"overall_h_mm":28,"G_mm":24,"B_mm":30.5,"C_mm":26,"bolt":"M5","source":"NopSCADlib bearing_blocks.scad","evidence":"I"},
{"family":"scs","size":"16UU","bushing":"LM16UU","centre_h_mm":19,"E_mm":25,"w_mm":50,"l_mm":44,"overall_h_mm":38.5,"G_mm":32.5,"B_mm":36,"C_mm":34,"bolt":"M5","source":"NopSCADlib bearing_blocks.scad","evidence":"I"},
{"family":"scs","size":"8LUU","bushing":"2xLM8UU","centre_h_mm":11,"w_mm":34,"l_mm":58,"C_mm":42,"bolt":"M4","source":"NopSCADlib bearing_blocks.scad","evidence":"I"},
{"family":"scs","size":"12LUU","bushing":"2xLM12UU","centre_h_mm":15,"w_mm":42,"l_mm":70,"C_mm":50,"bolt":"M5","source":"NopSCADlib bearing_blocks.scad","evidence":"I"},
{"family":"sbr","size":"16","shaft_mm":16,"centre_h_mm":25,"base_w_mm":40,"base_t_mm":5,"hole_pitch_mm":150,"bolt":"M5","block":"SBR16UU H45 W45 L45","source":"NopSCADlib sbr_rails.scad + bearing_blocks.scad","evidence":"I"}
]}
```

```json
{"family_table": "mech_extrusion_profile", "rows": [
{"family":"vslot","size":"2020","licence":"CC BY-SA 4.0 (OpenBuilds)","unit_mm":20,"slot_mouth_mm":9.16,"slot_neck_mm":6.25,"v_angle_deg":45,"slot_depth_mm":6.1,"cavity_w_mm":11,"centre_bore_mm":4.2,"centre_tap":"M5","source":"https://github.com/build123d/bd_warehouse (open_builds.py) + https://github.com/mmalecki/openscad-v-slot","evidence":"I"},
{"family":"vslot","size":"2040","unit_mm":20,"slot_mouth_mm":9.16,"slot_neck_mm":6.25,"centre_bore_mm":4.2,"source":"bd_warehouse open_builds.py","evidence":"I"},
{"family":"vslot","size":"2060","unit_mm":20,"source":"bd_warehouse open_builds.py","evidence":"I"},
{"family":"vslot","size":"2080","unit_mm":20,"source":"bd_warehouse open_builds.py","evidence":"I"},
{"family":"vslot","size":"4040","unit_mm":20,"source":"bd_warehouse open_builds.py","evidence":"I"},
{"family":"tslot_btype","size":"2020","slot_mm":6.2,"lip_mm":1.5,"cavity_w_mm":12,"slot_depth_mm":5.5,"centre_bore_mm":5.5,"area_mm2":162,"compat":"Bosch Rexroth N6","source":"https://github.com/FabioTavernini/ExtrusionWB (README, from Motedis CAD vs Rexroth R999001283)","evidence":"I"},
{"family":"tslot_btype","size":"3030","slot_mm":8,"lip_mm":2.2,"cavity_w_mm":16.5,"slot_depth_mm":9,"centre_bore_mm":7.3,"area_mm2":314,"compat":"Bosch Rexroth N8","source":"ExtrusionWB README","evidence":"I"},
{"family":"tslot_btype","size":"4040L","slot_mm":10,"lip_mm":6,"cavity_w_mm":20.1,"slot_depth_mm":12.5,"centre_bore_mm":10,"area_mm2":561,"compat":"Bosch Rexroth N10 light","source":"ExtrusionWB README","evidence":"I"},
{"family":"tslot_generic","size":"2020","slot_mm":6,"cavity_w_mm":12,"lip_mm":2,"centre_bore_mm":4.2,"centre_tap":"M5","source":"NopSCADlib extrusions.scad E2020","evidence":"I"},
{"family":"tslot_generic","size":"3030","slot_mm":8,"cavity_w_mm":16.5,"lip_mm":2,"centre_bore_mm":6.8,"source":"NopSCADlib E3030","evidence":"I"},
{"family":"tslot_generic","size":"4040","slot_mm":10,"cavity_w_mm":20,"lip_mm":5.5,"centre_bore_mm":10.5,"source":"NopSCADlib E4040","evidence":"I"},
{"family":"misumi_hfs","series":"5","unit_mm":20,"slot_mm":6,"centre_tap":"M5x15","source":"https://pt.misumi-ec.com/files/images/products/docs/nutsforaluminiumextrusions.pdf (search snippet)","evidence":"V"},
{"family":"misumi_hfs","series":"6","unit_mm":30,"slot_mm":8,"centre_tap":"M8x24 (bracket doc)","source":"Misumi PDFs (search snippet)","evidence":"V"},
{"family":"misumi_hfs","series":"8","unit_mm":40,"slot_mm":10,"end_tap_option":"M12x36","source":"Misumi PDFs (search snippet)","evidence":"V"},
{"family":"tslot_itype","series":"20","slot_mm":5,"source":"https://www.motedis.com/en/blog/aluminium-profiles-guide (search snippet)","evidence":"I"},
{"family":"tslot_itype","series":"30","slot_mm":6,"source":"Motedis","evidence":"I"},
{"family":"tslot_itype","series":"40","slot_mm":8,"source":"Motedis","evidence":"I"}
]}
```

```json
{"family_table": "mech_vwheel_hardware", "rows": [
{"family":"vwheel","kind":"xtreme_solid","od_mm":23.90,"width_mm":10.23,"bearing_seat_mm":15.974,"bearing":"2x 625-2RS (5x16x5)","shims":"2x 5mm precision shim","nut":"M5 nyloc","material":"hardened polycarbonate","hardness":"Rockwell M75","compression_MPa":86,"lubricant":"silicone","licence":"CC BY-SA 4.0 (OpenBuilds)","source":"https://web.archive.org/web/2023/https://openbuildspartstore.com/xtreme-solid-v-wheel-kit/","evidence":"V"},
{"family":"vwheel","kind":"solid_delrin","od_mm":23.9,"width_mm":10.23,"bearing":"2x 625 (5x16x5)","material":"POM (Delrin)","hardness":"Rockwell M80","compression_MPa":63,"source":"RobotShop listing (search snippet); eraga/openscad_vslot_wheels models 24.2","evidence":"I"},
{"family":"vwheel","kind":"mini_delrin","od_mm":15.23,"width_mm":8.8,"bearing_seat_mm":9.974,"bearing":"2x Mini V bearing, 10 mm OD (MR105 assumed)","shims":"2x 1mm","material":"POM (Delrin)","hardness":"Rockwell M80","compression_MPa":63,"source":"OpenBuilds spec quoted by retailers (search snippet)","evidence":"I"},
{"family":"vwheel","kind":"eccentric_spacer_v7","bore_mm":5,"rim_hole_mm":7.12,"adjust_mm":1.5,"heights":["6mm","1/4in"],"material":"stainless steel","source":"https://web.archive.org/web/2023/https://openbuildspartstore.com/eccentric-spacer/","evidence":"V"},
{"family":"vwheel","kind":"gantry_spacing_20","wheel_centre_span_mm":39.7,"plain_hole_mm":5,"eccentric_hole_mm":7.2,"source":"https://github.com/eraga/openscad_vslot_wheels vwheel_plates.scad","evidence":"I"},
{"family":"vwheel","kind":"gantry_spacing_40","wheel_centre_span_mm":59.7,"source":"eraga/openscad_vslot_wheels vwheel_plates.scad","evidence":"I"},
{"family":"vslot_tnut","kind":"slide_in","w_mm":5.9,"l_mm":10,"thread":"M5x0.8","material":"mild steel","source":"bd_warehouse open_builds.py TNut","evidence":"I"}
]}
```

```json
{"family_table": "mech_other_guides", "rows": [
{"family":"crossed_roller_vr","size":"VR1","C_per_roller_kN":0.152,"C0_per_roller_kN":0.153,"source":"https://www.thk.com/jp/en/products/other_linear_motion_guides/cross_roller_guide_ball_guide/vr/","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR2","C_per_roller_kN":0.276,"C0_per_roller_kN":0.271,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR3","C_per_roller_kN":0.639,"C0_per_roller_kN":0.611,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR4","C_per_roller_kN":1.38,"C0_per_roller_kN":1.35,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR6","C_per_roller_kN":3.78,"C0_per_roller_kN":3.78,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR9","C_per_roller_kN":9.53,"C0_per_roller_kN":9.48,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR12","C_per_roller_kN":17.6,"C0_per_roller_kN":17.2,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR15","C_per_roller_kN":27.9,"C0_per_roller_kN":26.8,"source":"THK VR page","evidence":"V"},
{"family":"crossed_roller_vr","size":"VR18","C_per_roller_kN":40.9,"C0_per_roller_kN":38.8,"source":"THK VR page","evidence":"V"},
{"family":"drawer_slide","kind":"rating_rule","expr":"rated_pair_load(L) = rated_pair_load_18in * min(1, 457.2/L_mm)","basis":"dynamic cycled load of an 18in pair; some sheets 22in slide in 24in drawer","source":"https://www.accuride.com/en-us/resources/slide-guides (search snippet)","evidence":"D"},
{"family":"drawer_slide","kind":"example","model":"Accuride 3832 (E)","pair_load_kg":45,"cycles":50000,"extension":"full","section_mm":"12.7 x 45.7","source":"Accuride 3832E technical sheet (search snippet)","evidence":"V"},
{"family":"drawer_slide","kind":"standard","name":"EN 15338:2024","scope":"strength/durability test methods for furniture extension elements; parameters in Annex C (not read)","source":"https://standards.iteh.ai/catalog/standards/cen/d65639d2-90e3-43f8-b424-3839d900c00b/en-15338-2024","evidence":"V"},
{"family":"dovetail","kind":"generator","name":"BOSL2 dovetail()/slider()/rail()","licence":"BSD-2-Clause","source":"https://github.com/BelfrySCAD/BOSL2","evidence":"I"}
]}
```

```json
{"family_table": "mech_linear_open_generators", "rows": [
{"repo":"https://github.com/nophead/NopSCADlib","licence":"GPL-3.0","licence_read_from":"COPYING","covers":["MGN5-15 rails+carriages","HGH15/20","SSR15","LM3-16 UU/LUU/OP","SK8-16","SCS6-16","SBR16","extrusions 1010-4080"],"open":true},
{"repo":"https://github.com/BelfrySCAD/BOSL2","licence":"BSD-2-Clause","licence_read_from":"LICENSE","covers":["lmXuu LM4-LM100","linear_bearing_housing","dovetail","slider/rail"],"open":true},
{"repo":"https://github.com/openscad/MCAD","licence":"LGPL-2.1 (file: CC BY-SA 3.0 + LGPL2+)","licence_read_from":"lgpl-2.1.txt + linear_bearing.scad header","covers":["LM3-LM100 with grooves"],"open":true},
{"repo":"https://github.com/build123d/bd_warehouse","licence":"Apache-2.0","licence_read_from":"LICENSE","covers":["OpenBuilds V-slot 2020-2080/4040","C-Beam","gantry plates","Xtreme V wheel","eccentric spacer","T-nut"],"note":"geometry is OpenBuilds CC BY-SA 4.0 design work: carry attribution","open":true},
{"repo":"https://github.com/mmalecki/openscad-v-slot","licence":"MIT","licence_read_from":"LICENSE","covers":["V-slot profile"],"open":true},
{"repo":"https://github.com/eraga/openscad_vslot_wheels","licence":"MIT","licence_read_from":"LICENSE","covers":["V wheels","spacers","wheel plates"],"open":true},
{"repo":"https://github.com/FabioTavernini/ExtrusionWB","licence":"LGPL-2.1","licence_read_from":"LICENSE","covers":["FreeCAD T-slot profiles generic + B-type 2020/3030/4040","brackets","T-nuts"],"open":true},
{"repo":"https://github.com/shaise/FreeCAD_FastenersWB","licence":"LGPL-2.1","licence_read_from":"GitHub API licence field","covers":["GN505/506/507 T-slot nuts"],"open":true},
{"repo":"https://github.com/PeithonKing/PrintableParts","licence":"NOASSERTION","covers":["printed roller linear rail"],"open":false}
]}
```
