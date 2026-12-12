# Transmission belts, pulleys and chains: open standards research notes

Read on 2026-12-12, for the planned `mech_` belts-and-pulleys module, which sits beside `gears` and `mech_screw`.

**Evidence tags:**
- **[V]** the maker's or standards body's own document. This includes the full ISO text as republished by the Bureau of Indian Standards (BIS) as an identical Indian Standard on law.resource.org.
- **[I]** a third party, such as a distributor, a forum or open-generator source code.
- **[D]** derived here by arithmetic. The formula is shown.
- **[A]** an assumption.
- **OCR?** a value read from an OCR'd scan whose digits may be wrong. It must be checked before it is seeded as accurate.

Unknown values stay unknown and appear as `null` in the JSON.

**Licence rule:**
- Facts and dimensions may be cited from any source.
- Code or CAD may be copied only under an open licence. Open means MIT, BSD, Apache, GPL/LGPL, CC BY or CC BY-SA.
- A licence with NC or ND terms, or no licence at all, counts as not open.

## 0. Key source documents (all freely readable)

| id | document | what it gives | evidence |
|---|---|---|---|
| S-LPP | Gates *Light Power & Precision Drive Design Manual*. Mirror: https://www.maxiparts.com.au/Documents/Supplier/Gates/light-power-and-precision-manual.pdf | GT3 (2/3/5 mm), GT2 (3/5 mm), HTD 3M/5M, MXL, XL: lengths, widths, sprocket PD/OD tables, torque ratings, tension, idler minimums, flange tables, belt thickness. Micro-V (H/J/K) groove table | [V]. The document is Gates', but the copy is hosted by a distributor |
| S-HDV | Gates *Heavy Duty V-Belt Drive Design Manual*: https://www.gates.com/content/dam/documents-library/catalogs/heavy-duty-vbelt-drive-design-manual-en.pdf | 3V/5V/8V and A/B/C/D groove tables (RMA/MPTA practice), belt sections, datum/pitch offsets | [V] |
| S-IS15151 | IS 15151:2002, identical to **ISO 9982:1998** (V-ribbed PH/PJ/PK/PL/PM): https://law.resource.org/pub/in/bis/S01/is.15151.2002.pdf | full groove and belt tables | [V] |
| S-IS2403 | IS 2403:1991, identical to **ISO 606:1982** (roller chains and chain wheels): https://law.resource.org/pub/in/bis/S01/is.2403.1991.pdf | chain table, sprocket tooth-form formulas | [V], but the tables are OCR? |
| S-IS3142 | IS 3142:1993, V-grooved pulleys Z/A/B/C/D/E and SPZ/SPA/SPB/SPC. Prepared "with assistance from" ISO 4183:1989 and ISO 255 (not identical): https://law.resource.org/pub/in/bis/S01/is.3142.1993.pdf | groove table, standard pitch diameters | [V] for IS, [I] as a proxy for ISO 4183. OCR? |
| S-ISO22 | ISO 22:1991 sample pages from iTeh (flat belts and pulleys): https://cdn.standards.iteh.ai/samples/3609/08ff8b6b672c499689f1b22451b1d603/ISO-22-1991.pdf | widths, diameters, crown Annex A | [V]. OCR? |
| S-DIN13050 | DIN/Beuth table of contents, ISO 13050:2022: https://www.din.de/de/mitwirken/normenausschuesse/net/veroeffentlichungen/wdc-beuth:din21:353113259/toc-3345161/download | proves that ISO 13050 contains profile systems **G**, H, R and S, each with a generating tool rack | [V] (contents page only) |
| S-BRECO | BRECOFLEX datasheets T5 / T10 / AT5 via Roth: https://www.roth-ing.de/en/med/02beaaa0-67f5-11db-8a95-eef67902e8af/b4530970-15ee-11e7-789d-da6dd8e01f7b/0/Brecoflex_T5.pdf, https://www.roth-ing.de/en/med/04aba7a0-7a47-11e0-bf82-bceac39248e1/b4530970-15ee-11e7-789d-da6dd8e01f7b/0/Brecoflex_T10.pdf, https://www.roth-ing.de/de/med/05669a30-ebaa-11eb-ab99-b10e6dd8b7d5/b4530970-15ee-11e7-789d-da6dd8e01f7b/0/Brecoflex-AT5.pdf | PU/steel-cord profile drawings, zmin, Fzul, mass, tooth shear tables | [V] (maker's sheet, distributor-hosted) |
| S-OND | Ondrives *Timing Pulleys & Belts Technical* (2024): https://www.ondrives.com/images/uploaded/Timing_Pulleys_Belts_Technical.pdf | T/AT specific tooth-shear rating method and tables. HTD rating factors c1 to c5 | [I] (reseller of BRECO; the T5 table matches S-BRECO) |
| S-OPTI-STD | Optibelt STD datasheet via RS: https://docs.rs-online.com/c83f/A700000007510113.pdf | S5M/S8M/S14M dimensions, materials | [V] |
| S-PFE | Pfeifer Industries profile chart: https://pfeiferindustries.com/documents/Timing%20Belt%20Tooth%20Profiles%20and%20Pitches.pdf | belt height and tooth depth for about 30 profiles | [I] |
| S-TXB | Texas Belting T-series: https://texasbelting.com/pages/t-series-timing-belts | T2.5 to T20 heights, min teeth, widths | [I] |
| S-TAM | Tameson V-belt overview: https://tameson.com/pages/v-belt-overview | V-belt top width/height, min PD | [I] |
| S-WIKI-RC | Wikipedia *Roller chain*: https://en.wikipedia.org/wiki/Roller_chain | ANSI B29.1 table | [I] |
| S-FCG | FreeCAD Gears workbench `timinggear.py` (GPL-3.0): https://github.com/looooo/freecad.gears | GT/HTD tooth-form parameter sets | [I] |
| S-DROF | droftarts *Parametric Pulley* (2012), Kekht fork: https://github.com/Kekht/pulley_customizable | pulley tooth depth/width and PLD per profile | [I] |
| S-NOP | NopSCADlib (GPL-3.0): https://github.com/nophead/NopSCADlib, files `vitamins/belts.scad`, `pulleys.scad`, `ball_bearings.scad` | GT2/T5/T2.5 belt parameters, pulley and idler catalogue, F623/F625/F695 | [I] |
| S-BDW | bd_warehouse (Apache-2.0): https://github.com/gumyr/bd_warehouse, file `data/shaft_key_parameters.csv` | DIN 6885 keys/keyways, sprockets, bearings | [I] |

**Where the official standard texts stand:**
- ISO 5296, ISO 13050, ISO 17396, ISO 4183/4184, ISO 9981 and ASME B29.1 are paywalled. Above, they are covered through maker tables or BIS republications.
- BIS republications on law.resource.org are free full texts. Further ISO-identical Indian Standards may exist there (for example IS 2494 V-belts), but `is.2494.1.1994` is a scanned image with no text layer. It was not read.

---

## 1. Synchronous (timing) belts

### 1.1 Common geometry and rules (all toothed belts)

- **Pitch line:** the pitch line lies within the tensile cord. Pitch diameter is PD = z·p/π. Outside diameter is OD = PD − 2·PLD, where PLD (the pitch-line differential, "u") is the distance from the pitch line to the land. [V] S-LPP p.14; the formula is standard [D].
- **Belt length:** pitch length = number of teeth × p. [V] S-LPP.
- **Teeth in mesh:** keep at least 6 teeth in mesh on loaded sprockets. Subtract 20 % of the torque rating for each tooth fewer than 6, with a minimum of 2. Loaded sprockets need a wrap of at least 60°. [V] S-LPP p.~66.
  - Ondrives/BRECO caps teeth in mesh at ze_max = 12 for T, AT and BRECO M profiles. [I] S-OND.
- **Rating method A (Gates PowerGrip):** the rated torque table, indexed by small-sprocket grooves × rpm at the base width, is multiplied by the width multiplier and the length factor. [V] S-LPP.
  - 2MGT width multipliers: 4 mm 0.60, 6 mm 1.00, 9 mm 1.64, 12 mm 2.32.
  - Example, 2MGT 6 mm: 16 grooves at 100 rpm gives 7.81 lb·in (0.882 N·m [D]). 20 grooves at 100 rpm gives 9.87 lb·in (1.115 N·m [D]). At 1000 rpm the same two give 5.05 and 6.43 lb·in. [V]
- **Rating method B (DIN/BRECO, PU belts):**
  - Required width: b[cm] = F_U / (ze · F_Uspez), where F_Uspez is the specific tooth shear strength (N/cm) per rpm. [V] S-BRECO, [I] S-OND.
  - Check F_U < F_zul, the permitted cord tensile load. [V] S-BRECO.
  - Pre-tension: F_V ≥ 0.5·F_U for two-pulley drives, and ≥ 1.0·F_U for linear or multi-pulley drives. [I] S-OND.
- **Static tension (Gates):** Tst = 1.21·Q/d + M·S² (lb). Q is torque (lb·in), d is PD (in), S is belt speed in ft/min divided by 1000, and M comes from Table 7. [V] S-LPP p.64.
  - Example: 2MGT 6 mm has M = 0.039, Y = 2.08 and a minimum Tst of 2.1 lb per span.
  - General Tst values for 2MGT by width are 4 mm 6 lb, 6 mm 10 lb, 9 mm 17 lb and 12 mm 24 lb. [V]
- **Flanging (Gates):**
  - Two-sprocket drive: flange one sprocket on both sides, or each sprocket on opposite sides.
  - Multi-sprocket drive: flange every other sprocket on both sides, or every sprocket on alternating sides.
  - Vertical shafts: flange at least one sprocket on both sides and the rest on the bottom side.
  - Idlers are generally not flanged. [V] S-LPP p.~62.
  - Flange heights and the extra face width needed are in the following table. [V] S-LPP Tables 22/23.

| belt | min flange height | nominal flange height | face width over belt, unflanged | face width over belt, flanged |
|---|---|---|---|---|
| MXL | 0.040 in | 0.050 in | +0.125 in | +0.040 in |
| XL | 0.060 in | 0.080 in | +0.190 in | +0.060 in |
| 2MGT | 1.10 mm | 1.50 mm | +3.00 mm | +1.00 mm |
| 3M / 3MGT | 1.70 mm | 2.50 mm | +4.00 mm | +1.25 mm |
| 5M / 5MGT | 2.30 mm | 3.80 mm | +5.00 mm | +1.50 mm |

- **Idler minimums (Gates Table 9)** [V]:

| belt | min inside idler (grooves) | min backside idler OD | min inside flat idler OD |
|---|---|---|---|
| MXL | 12 | 0.50 in | 1.00 in |
| XL | 12 | 1.00 in | 2.50 in |
| 3M HTD | 12 | 0.75 in | 1.50 in |
| 5M HTD | 14 | 1.25 in | 2.50 in |
| 2MGT | 12 | 0.50 in | 1.00 in |
| 3MGT | 12 | 0.75 in | 1.50 in |
| 5MGT | 14 | 1.25 in | 2.50 in |

  - Flat backside idlers should be at least 30 % larger than the minimum inside sprocket. An inside flat idler should be at least the PD of a 40-groove sprocket. [V]
- **Groove data access (Gates):** "Some sprocket groove profile data is proprietary and can be furnished only to Gates licensees." Gates supplies master profiles, dimensioned drawings or digitised points on request. [V] S-LPP p.77. This applies to Gates' current groove data. It is not a patent statement.

### 1.2 Trapezoidal, inch pitch (ISO 5296: MXL, XL, L, H, XH, XXH)

The ISO 5296 text was not read because it is paywalled.

| profile | pitch | belt height hs | tooth height ht | PLD | evidence |
|---|---|---|---|---|---|
| MXL | 0.080 in = 2.032 mm | 1.14 mm | 0.51 mm | 0.254 mm | hs [V] S-LPP Table 15. ht [I] S-PFE. PLD [D] from S-LPP 20MXL: (0.509 − 0.489)/2 in |
| XL | 0.200 in = 5.08 mm | 2.29 mm | 1.3 mm | 0.254 mm | hs [V] S-LPP. ht [I] S-PFE. PLD [D] from 20XL: (1.273 − 1.253)/2 in |
| L | 0.375 in = 9.525 mm | 3.56 mm | 1.9 mm | 0.381 mm | [I] S-PFE. PLD [I] S-DROF |
| H | 0.500 in = 12.7 mm | 4.32 mm | 2.29 mm | null | [I] S-PFE. PLD not found in a source read |
| XH | 0.875 in = 22.23 mm | 11.18 mm | 6.35 mm | null | [I] S-PFE |
| XXH | 1.250 in = 31.75 mm | 15.75 mm | 9.53 mm | null | [I] S-PFE |

- **Stock widths (Gates):**
  - MXL: belt width codes in 1/100 in. Ratings tables are at 1/8, 3/16, 1/4, 5/16 and 3/8 in. [V]
  - XL: 1/4, 5/16, 3/8, 7/16 and 1/2 in, read from the Table 8 column headers. [V]
- **40 DP:** an instrument profile. Pitch is 0.0816 in, ht 0.46 mm, hs 1.2 mm [I] S-PFE. S-DROF gives a PLD of 0.1778 mm [I].
- **Bug in S-DROF:** droftarts' `H` profile uses a pitch of 9.525 mm, which is L, not H. Do not copy that line.
- **Tooth angles and widths:** not obtained from a source read. Typical values are 40°, and 50° for XL [A]. Treat as unknown until ISO 5296 or a maker drawing is read.

### 1.3 Trapezoidal metric (DIN 7721 / ISO 17396 T; ISO 17396 AT)

| profile | pitch | tooth height ht | back thickness | belt height hs | flank angle | evidence |
|---|---|---|---|---|---|---|
| T2.5 | 2.5 mm | 0.7 | – | 1.3 [I] S-PFE / 1.7 [I] S-TXB (conflict) | null | [I] |
| T5 | 5 mm | 1.2 | 1.0 | 2.2 | 40° | [V] S-BRECO drawing |
| T10 | 10 mm | 2.5 | 2.0 | 4.5 | 40° | [V] S-BRECO |
| T20 | 20 mm | 5.0 | – | 8.0 | null | [I] S-PFE, S-TXB |
| AT5 | 5 mm | 1.2 | 1.5 | 2.7 | 50° | [V] S-BRECO |
| AT10 | 10 mm | 2.5 | – | 4.5 | null | [I] S-PFE |
| AT20 | 20 mm | 5.0 | – | 8.0 | null | [I] S-PFE |

**Minimum teeth for BRECOFLEX PU with steel cord, standard construction** [V] S-BRECO:

| profile | zmin, no contraflexure | dmin idler | zmin, with contraflexure | dmin idler |
|---|---|---|---|---|
| T5 | 10 | 30 mm | 15 | 30 mm |
| T10 | 12 | 60 mm | 20 | 60 mm |
| AT5 | 15 | 25 mm | 25 | 60 mm |

- The DL/DR/T constructions need more (20 to 25 teeth).
- For general (non-BRECO) belts, S-TXB [I] gives min teeth T2.5 15 (18 with back-bend), T5 10 (15), T10 12 (20) and T20 15 (25).

**Permitted cord load Fzul in N, steel or E cord / stainless (VA) cord** [V] S-BRECO:

| profile | width 10 | 16 | 25 | 32 | 50 | 75 | 100 |
|---|---|---|---|---|---|---|---|
| T5 | 330 / 250 | 570 / 435 | 930 / 710 | 1200 / 910 | 1920 | 2940 | 3930 |
| T10 | – | 1000 / 800 | 1800 / 1440 | 2300 / 1840 | 3800 / 3040 | 5800 / 4640 | null |
| AT5 | 700 / 455 | 1260 / 820 | 2030 / 1320 | 2660 / 1730 | 4200 / 2730 | 6370 / 4140 | 8610 / 5597 |

**Belt mass, standard construction, kg/m** [V] S-BRECO:
- T5, widths 10 to 100: 0.022, 0.034, 0.052, 0.067, 0.105, 0.163, 0.210.
- AT5, same widths: 0.031, 0.052, 0.085, 0.105, 0.164, 0.241, 0.328.

**Specific tooth shear strength F_Uspez at 0 rpm (N/cm)** [V] S-BRECO / [I] S-OND:

| profile | 0 rpm | 1000 rpm |
|---|---|---|
| T2.5 | 9.03 | 5.71 |
| T5 | 24.00 | 15.88 |
| T10 | 50.5 | 30.7 |
| AT5 | 35.3 | 25.7 |
| AT10 | 73.5 | 49.5 |

The full rpm tables are in S-OND and are worth seeding as an rpm → N/cm curve row.

**Widths and lengths:**
- BRECO T5 widths: 10, 16, 25, 32, 50, 75, 100 mm.
- BRECO T10 widths: 16, 25, 32, 50, 75, 100 mm.
- AT5 widths: the same as T5.
- Endless lengths are in tooth steps from 720 mm (T5) or 690 mm, up to 15 000 mm (T5) or 22 000 mm (T10). [V]
- **Materials:** TPU body (TPUST3 / TPUST11). The standard cord is steel; E-cord, VA (stainless) cord and a PAZ polyamide tooth-face fabric are options. [V] S-BRECO.

### 1.4 Polyurethane linear-drive (open-ended) belts

- These are the same T/AT (and HTD/STD-compatible) profiles, sold as open-ended rolls in TPU with steel or aramid cord. [I] S-TXB; [V] S-BRECO for the BFX range.
- **Design rules:**
  - Linear drives use pre-tension F_V ≥ F_U. [I] S-OND
  - Size against F_zul for the cord. [V]
  - Stainless cord derates F_zul to about 65 to 80 %. [D] from the Fzul table: for example AT5 455/700 = 0.65 and T5 250/330 = 0.76.
- **Open-ended widths:** T2.5 4, 6, 10, 16 mm. T5 10, 16, 25, 32, 50 mm. T10 16, 25, 32, 50, 75, 100 mm. T20 25, 32, 50, 75, 100 mm. [I] S-TXB
- **3D-printer GT2 open belt:** this is a rubber or PU belt with glass, aramid or steel cord. There is no standard sheet; the values are community values (section 1.6).

### 1.5 Curvilinear: HTD (ISO 13050 H), STD/S (ISO 13050 S), RPP (ISO 13050 R)

| profile | pitch | hs | ht | PLD | min grooves (inside) | stock widths | evidence |
|---|---|---|---|---|---|---|---|
| HTD 3M | 3 | 2.41 | 1.22 [I] (S-FCG groove depth 1.21) | 0.381 | 12 | 6, 9, 15 | hs, widths and min [V] S-LPP. PLD [D] from P20-3M: (0.752 − 0.722)/2 in |
| HTD 5M | 5 | 3.81 | 2.08 [I] (S-FCG 2.06 for the belt) | 0.5715 | 14 | 9, 15, 25 | [V] S-LPP. PLD [D] from 5M: (1.504 − 1.459)/2 in |
| HTD 8M | 8 | 6.0 | 3.4 | 0.686 | null | 20, 30, 50, 85 [I] S-OND (rating pages show 20/30/50) | [I] S-PFE, S-FCG |
| HTD 14M | 14 | 10.0 | 6.0 | null | null | null | [I] S-PFE |
| HTD 20M | 20 | 13.2 | 8.4 | null | null | null | [I] S-PFE |
| S5M (STD) | 5 | 3.40 | 1.91 | null | null | null | [V] S-OPTI-STD |
| S8M (STD) | 8 | 5.40 | 3.20 | null | null | null | [V] S-OPTI-STD (S-PFE gives 5.3 / 2.95: conflict) |
| S14M (STD) | 14 | 9.50 | 5.60 | null | null | null | [V] S-OPTI-STD |
| S2M, S3M | 2, 3 | null | null | null | null | null | Misumi sells them (Mitsuboshi/Bando-compatible). No dimension read |
| RPP 5M | 5 | 3.8 | 1.9 | null | null | null | [I] S-PFE |
| RPP 8M | 8 | 5.4 | 3.2 | null | null | null | [I] S-PFE |
| RPP 14M | 14 | 11.1 | 6.0 | null | null | null | [I] S-PFE |
| RPP 20M | 20 | 14.5 | 8.3 | null | null | null | [I] S-PFE |

- **HTD tooth form:** two equal circular arcs meeting on the tooth centreline, with a conjugate pulley. This is US 3,756,091 (Miller, Uniroyal; filed 1970-02-19, granted 1973-09-04). It expired in about 1990 and is now listed under Gates. [V] https://patents.google.com/patent/US3756091A/en
  - S-FCG holds HTD rack parameters for 3, 5 and 8 mm [I]:
    - htd3: u 0.381, h 1.21, H 2.40, r0 = r1 0.89, rs 0.26.
    - htd5: u 0.5715, h 2.16, H 3.80, r 1.6, rs 0.48.
    - htd8: u 0.686, h 3.45, H 6.00, r 2.46, rs 0.70.
- **HTD rating method (Ondrives):** P·c0 ≤ PR·c1·c5, with c0 = c2 + c3 + c4. [I] S-OND
  - Teeth-in-mesh factor c1: ze = 2, 3, 4 and 5 give 0.2, 0.4, 0.6 and 0.8. ze ≥ 6 gives 1.0.
  - Length factors are given for 5M, 8M and 14M.
- **Materials:**
  - Gates HTD/GT rubber belts: neoprene body, helically wound fibreglass cord, nylon tooth facing. [V] S-LPP
  - Optibelt STD: chloroprene with glass cord. Aramid cord is an option at +60 % on price. [V]

### 1.6 GT / GT2 / GT3 (Gates PowerGrip GT; generic names 2GT/3GT/5GT, 2MGT…)

| profile | pitch | hs (Gates) | ht | PLD | min inside grooves | stock widths (Gates) | evidence |
|---|---|---|---|---|---|---|---|
| 2MGT (GT2/GT3 2 mm) | 2 | 1.52 | 0.76 [I] S-PFE / 0.75 [I] S-FCG, S-NOP | 0.254 | 12 | 4, 6, 9 | hs, min and widths [V] S-LPP. PLD [D] from 2MR-20S: (0.501 − 0.481)/2 in |
| 3MGT | 3 | 2.41 | 1.14 | 0.381 | 12 | 6, 9, 15 | [V] S-LPP, [D] PLD from 3MR-20S |
| 5MGT | 5 | 3.81 | 1.93 | 0.5715 | 14 | 9, 15, 25 | [V] S-LPP, [D] PLD from P24-5MGT |
| 8MGT (GT2 8M) | 8 | 5.59 | 3.28 | 0.9144 [I] S-FCG | null | null | [I] S-PFE |
| 14MGT | 14 | 9.91 | 5.84 | null | null | null | [I] S-PFE |

- **Hobby belt thickness:** community "GT2 6 mm" belts are modelled at hs 1.38 mm, ht 0.75 mm (S-NOP, S-FCG [I]). Gates' own 2MGT is 1.52 mm thick [V]. Hobby belts vary, so keep both values as separate rows.
- **GT rack parameters (S-FCG, GPL-3.0)** [I]. Fields: u = PLD, h = tooth height, H = belt height, r0/r1 = flank arc radii, rs = tip/root radius, offset = arc-centre offset.

| profile | pitch | u | h | H | r0 | r1 | rs | offset |
|---|---|---|---|---|---|---|---|---|
| gt2 | 2.0 | 0.254 | 0.75 | 1.38 | 0.555 | 1.0 | 0.15 | 0.40 |
| gt3 | 3.0 | 0.381 | 1.14 | 2.40 | 0.85 | 1.52 | 0.25 | 0.61 |
| gt5 | 5.0 | 0.5715 | 1.93 | 3.81 | 1.44 | 2.57 | 0.416 | 1.03 |
| gt8 | 8.0 | 0.9144 | 3.088 | 6.096 | 2.304 | 4.112 | 0.6656 | 1.648 |
| gt1.5 | 1.5 | 0.1905 | 0.5625 | 1.035 | 0.4163 | 0.75 | 0.1125 | 0.30 |

  - The ratios scale with pitch. For example, gt8 is close to 4 × gt2: 0.555 × 4 = 2.22 against 2.304, so the scaling is not exact [D].
  - None of these values cite a source in the code. Treat them as community measurements.
- **droftarts / Kekht pulley data** [I]:
  - GT2 2 mm: tooth depth 0.764 mm, width 1.494 mm, PLD 0.254.
  - GT2 3 mm: 1.169 / 2.31, PLD 0.381.
  - GT2 5 mm: 1.969 / 3.952, PLD 0.5715.
  - The script's header says its DXF tooth data came from SDP-SI/cadregister and that diameters were checked against SDP-SI handbook D265.
- **Current Polari rows checked** [D]:
  - GT2 16T: PD = 16·2/π = 10.186 mm, OD = 9.678 mm. NopSCADlib uses 9.75 for 16T, a vendor value.
  - GT2 20T: PD 12.732 mm, OD 12.224 mm. This matches NopSCADlib's 12.22.
  - 1000 mm belt = 500 teeth. 2000 mm belt = 1000 teeth.
- **Compatibility:**
  - "PowerGrip GT3 belts must run in PowerGrip GT2 sprockets. They are not compatible with HTD sprockets." [V] S-LPP p.14.
  - Running GT belts in HTD pulleys loses the low-backlash benefit. Gates states that HTD clearance is "approximately four times" GT2 clearance on small pulleys. [I] Gates PDF quoted in a search result, not re-read here.

**Patent status of the GT profile (searched 2026-12-12):**

| patent | title / owner | filed | granted | expected expiry | relevance |
|---|---|---|---|---|---|
| US 3,756,091 | Miller, Uniroyal → Gates. Positive power transmission system | 1970-02-19 | 1973-09-04 | about 1990 | HTD two-arc profile |
| US 4,515,577 | Cathey, Gaynor, Nelson; Uniroyal → Gates. Low backlash, high-torque system: convex arcuate flanks, ht/w 0.50 to 0.67, flank angle 18 to 23°, belt tooth about 0.98 × groove width | 1982-10-20 | 1985-05-07 | 2002-10-20 | the "modified curvilinear, low-backlash" family that GT belongs to. **Best match found** [I: inference] |
| US 4,605,389 | Westhoff, Gates. Toothed belt and sprocket with tractrix flanks | 1985-04-22 | 1986-08-12 | 2005-04-22 | a Gates curvilinear profile |
| US 4,838,843 | Westhoff, Gates. Toothed belt (fabric/aramid; profile not claimed) | 1982-04-16 | 1989-06-13 | 2006-06-13 | construction only |
| US 5,209,705 | Gregg, Goodyear. Oblique, offset teeth | 1992-05-29 | 1993-05-11 | 2012-05-29 | not GT |
| US 5,807,194 | Knutson & Dodson, Gates. Carbon-cord toothed belt | 1996-10-31 | 1998-09-15 | 2016-10-31 | cord only |

Sources: https://patents.google.com/patent/US4515577A/en, https://patents.google.com/patent/US4605389A/en, https://patents.google.com/patent/US4838843A/en, https://patents.google.com/patent/US5209705A/en and https://patents.google.com/patent/US5807194A/en. Google's expiry dates are its own estimate. The expiry dates have not been checked with USPTO maintenance-fee records.

**Conclusion on the GT patents:**
- No patent that names GT or GT2 was found. Gates marketing calls the tooth "patented", but no number was given in any source read.
- Every candidate Gates or Uniroyal curvilinear-profile patent found expired by 2006 at the latest.
- The GT tooth form is now standardised as **ISO 13050 profile system G**, with belt tooth dimensions, a generating tool rack and groove tables (S-DIN13050 contents page [V]). That G corresponds to GT is an inference [A].
- Status under our licence rule (D-msj-1):
  - The dimensions and facts are usable.
  - Usable as a patent-expired design only if the GT2 patent can be identified and its full term shown to be over. That is an open item.
  - The cheap route to authoritative geometry is to buy ISO 13050:2022 (CHF 204) and seed profile G from it.
- **Trademarks:** "PowerGrip", "GT", "HTD", "Micro-V" and "Taper-Lock" are trade names; Taper-Lock is noted as a Reliance Electric registered mark in S-LPP. Name our rows by generic codes (`2M-curvilinear-G`, `3M-H`, …) with the trade names held only as aliases.

---

## 2. V-belts and V-ribbed belts

### 2.1 Belt sections

| section | top width | height | angle | min pulley PD/datum | evidence |
|---|---|---|---|---|---|
| Z (10) | 10 mm | 6 mm | 40° | 50 mm | [I] S-TAM |
| A (13) | 13 mm (Gates A: 1/2 in × 5/16 in = 12.7 × 7.9 mm) | 8 mm | 40° | 71 mm (Gates A: 3.0 in datum) | [I] S-TAM. Gates [V] S-HDV |
| B (17) | 17 mm (Gates B: 21/32 × 13/32 in = 16.7 × 10.3 mm) | 11 mm | 40° | 125 mm (Gates B: 5.4 in) | [I] / [V] |
| C (22) | 22 mm (Gates C: 7/8 × 17/32 in = 22.2 × 13.5 mm) | 14 mm | 40° | 200 mm (Gates C: 9.0 in) | [I] / [V] |
| D (32) | 32 mm (Gates D: 1-1/4 × 3/4 in = 31.8 × 19.1 mm) | 19 mm [V] (S-TAM prints 9, a typo) | 40° | 355 mm | [V] S-HDV / [I] |
| E (38) | 38 mm (Gates E: 1-1/2 × 29/32 in = 38.1 × 23.0 mm) | 23 mm | 40° | 500 mm | [V] / [I] |
| SPZ | 9.7 mm | 8 mm | 40° | 63 mm | [I] S-TAM, Maedler sheet (search result) |
| SPA | 12.7 mm | 10 mm | 40° | 90 mm | [I] |
| SPB | 16.3 mm (S-TAM 17) | 13 mm | 40° | 140 mm | [I] (conflict) |
| SPC | 22 mm | 18 mm | 40° | 224 mm | [I] |
| 3V | 3/8 in = 9.5 mm | 23/64 in = 9.1 mm | 40° nominal | 2.65 in OD (3VX 2.20) | [V] S-HDV |
| 5V | 5/8 in = 15.9 mm | 37/64 in = 14.7 mm | 40° nominal | 7.10 in OD (5VX 4.40) | [V] S-HDV |
| 8V | 1 in = 25.4 mm | 29/32 in = 23.0 mm | 40° nominal | 12.50 in OD | [V] S-HDV |
| 2L / 3L / 4L / 5L (FHP) | 6.4 / 9.5 / 12.7 / 16.7 mm | 3.2 / 5.6 / 7.9 / 9.5 mm | null | null | [I] S-TAM |

- The 40° belt angle is nominal. Groove angles are smaller (34 to 42°), as in section 2.2.
- **ISO 4184:2025** defines lengths in the datum system for classical Y/Z/A/B/C/D/E and narrow SPZ/SPA/SPB/SPC. [V] ISO catalogue (search result).
- **Length designation:** datum length Ld in mm, for example `SPZ 1250`. Classical belts are also designated by inside length in inches, for example `A48`. The common conversion is Ld ≈ Li + 30 mm (A) or + 40 mm (B) [A]. Do not seed that conversion until a maker table is read.
- **Materials:** chloroprene or EPDM body; polyester or aramid cords; wrapped or raw-edge cogged. [I] general. No single maker sheet was read for this.

### 2.2 Pulley grooves, classical and narrow (IS 3142:1993 ≈ ISO 4183, datum-width system)

All values in mm. [V] S-IS3142 (OCR? on some digits). The groove pitch width lp equals the belt datum width.

| groove | lp | b min (above lp) | h min (below lp) | e (centre to centre) | f (edge to first groove) | groove angle by PD | min top width g | OD |
|---|---|---|---|---|---|---|---|---|
| Z / SPZ | 8.5 | 2.0 | 9 | 12 ± 0.3 | 8 +2/−1 | 34° ≤ 80; 38° > 80 | 9.7 / 9.9 | dp + 4.0 |
| A / SPA | 11 | 2.75 | 11 | 15 ± 0.3 | 10 +2/−1 | 34° ≤ 118; 38° > 118 | 12.7 / 12.9 | dp + 5.5 |
| B / SPB | 14 | 3.5 | 14 | 19 ± 0.4 | 12.5 +2/−1 | 34° ≤ 190; 38° > 190 | 16.1 / 16.4 | dp + 7.0 |
| C / SPC | 19 | 4.8 | 19 | 25.5 ± 0.5 | 17 +2/−1 | 34° ≤ 315; 38° > 315 | 21.9 / 22.3 | dp + 9.6 |
| D | 27 | 8.1 | 19.9 | 37 ± 0.6 | 24 +3/−1 | 36° ≤ 499; 38° ≥ 500 | OCR? (printed 21.9 / 22.3, which cannot be right for D) | dp + 16.2 |
| E | 32 | 9.6 | 23.4 | 44.5 ± 0.7 | 29 +4/−1 | 36° ≤ 629; 38° ≥ 630 | OCR? | dp + 19.2 |

- **Note to the table:** if a pulley carries only Z/A/B/C belts, the h value may be reduced by 20 %.
- **Face width:** L = (x − 1)·e + 2f.
- **Finish:** groove Ra 6.3 µm.
- **Material:** grey cast iron FG 200, or cast steel with grooves at least 130 HB.
- **Standard pitch diameters (Table 2):**
  - Z: 50 to 800 mm. A: 75 to 800. B: 125 to 1120. C: 200 to 1600. D: 355 to 2000. E: 500 to 2500.
  - The SP sections use the same series from 63 (SPZ), 90 (SPA), 140 (SPB) and 224 (SPC). R20 series, tolerance ±0.8 %.
- **Dynamic balance check:** balance dynamically if n > n1 = 1.58×10^9 / (l·d), with l the face width and d the diameter, both in mm. The constant is OCR?.

**RMA/MPTA narrow grooves (Gates Super HC, standard groove)**, inch values [V] S-HDV:

| groove | angle by OD | be (effective width) | hg min | Sg | Se | 2a | min OD |
|---|---|---|---|---|---|---|---|
| 3V | 36° ≤ 3.49; 38° to 6.00; 40° to 12.00; 42° above | 0.350 | 0.340 | 0.406 | 0.344 | 0.050 | 2.65 |
| 5V | 38° ≤ 9.99; 40° to 16.00; 42° above | 0.600 | 0.590 | 0.688 | 0.500 | 0.100 | 7.10 |
| 8V | 38° ≤ 15.99; 40° to 22.40; 42° above | 1.000 | 0.990 | 1.125 | 0.750 | 0.200 | 12.50 |

- Groove angles are ±0.25°.
- Deep-groove variants and the classical A/B/C/D datum groove tables are on the same pages.
  - Classical datum widths: A bd 0.418 in, B 0.530 in.
  - Datum → OD offset 2hd: A 0.25 in, B 0.35, C 0.40, D 0.60.
  - Pitch → OD offset 2a: 3V 0.05 in, 5V 0.10, 8V 0.20. [V] S-HDV Table D17

### 2.3 V-ribbed (poly-V) belts (ISO 9982:1998 = IS 15151; PK also in ISO 9981)

All values in mm. [V] S-IS15151.

| profile | rib/groove pitch e | groove angle | rt min (tip) | rb max (bottom) | check ball dB | 2x nom | 2N max | f min | min effective dia de | effective line differential be | belt height h (ref) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PH | 1.6 ± 0.03 | 40° ± 0.5° | 0.15 | 0.3 | 1.0 | 0.11 | 0.69 | 1.3 | 13 | 0.8 | 3 |
| PJ | 2.34 ± 0.03 | 40° | 0.2 | 0.4 | 1.5 | 0.43 | 0.81 | 1.8 | 20 | 1.2 | 4 |
| PK | 3.56 ± 0.05 | 40° | 0.25 | 0.5 | 2.5 | 0.99 | 1.68 | 2.5 | 45 | 2.0 | 6 |
| PL | 4.7 ± 0.05 | 40° | 0.4 | 0.4 | 3.5 | 2.36 | 3.5 | 3.3 | 75 | 3.0 | 10 |
| PM | 9.4 ± 0.08 | 40° | 0.75 | 0.75 | 7.0 | 4.53 | 5.92 | 6.4 | 180 | 4.0 | 17 |

- Belt rib tip/root radii are given in Table 6. The min/max rows are garbled by OCR?.
- The sum of pitch deviations must be ≤ ±0.3 mm.
- The groove centreline must be at 90° ± 0.5° to the axis.
- **Speed ratio** uses dp = de + 2·be. [V]
- **Designations:**
  - Pulley: `P <grooves> <profile> <de>`, for example `P10PM250`.
  - Belt: `<ribs> <profile> <effective length>`, for example `10PM3550`. Belt width b = n × pb.
- **Length measurement:**

| profile | measuring pulley circumference | force per rib |
|---|---|---|
| PH | 100 mm | 30 N |
| PJ | 100 or 300 mm | 50 N |
| PK | 300 mm | 100 N |
| PL | 500 mm | 200 N |
| PM | 800 mm | 450 N |

  - Effective length is Le = Emax + Emin + Ue. [V]
- **Gates Micro-V (ARPM) inch grooves for H/J/K** [V] S-LPP Table 47:
  - Sg: H 0.063, J 0.092, K 0.140 in.
  - Groove angle 40° ± 0.5°.
  - Minimum effective diameter: H 0.50, J 0.80, K 1.8 in.
  - These sections are equivalent to PH, PJ and PK [D by pitch: 0.092 in = 2.34 mm].

---

## 3. Flat belts and round belts

### 3.1 Flat belts (ISO 22:1991)

All values in mm. [V] S-ISO22 (OCR?).

- **Belt inside lengths, preferred:** 500, 560, 630, 710, 800, 900, 1000, 1120, 1250, 1400, 1600, 1800, 2000, 2240, 2500, 2800, 3150, 3550, 4000, 4500, 5000. These are the R20 series.
- **Belt inside lengths, secondary:** 530, 600, 670, 750, 850, 950, 1060, 1180, 1320, 1500, 1700, 1900.
- Endless belts are specified at fitting tension.
- **Belt widths:** 16, 20, 25, 32, 40, 50, 63, 71, 80, 90, 100, 112, 125, 140, 160, 180, 200, 224, 250, 280, 315, 355, 400, 450, 500.
- **Belt width tolerances:** ±2 up to 63 mm, ±3 up to 200, ±4 up to 315, ±5 above. The band edges are OCR?.
- **Pulley widths:** 20 to 560, from the R10 and R20 series. Annex B pairs belt and pulley widths:

| belt | 16 | 20 | 25 | 32 | 40 | 50 | 63 | 71 | 80 | 90 | 100 | … | 500 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pulley | 20 | 25 | 32 | 40 | 50 | 63 | 71 | 80 | 90 | 100 | 112 | … | 560 |

  This is one step up the series.
- **Pulley diameters:** 40 to 2000 (R20). The tolerance runs from ±0.5 at 40 mm to ±10 at 2000 mm.
- **Crown (Annex A, informative):**
  - Shape: a regular symmetrical curve. A flat centre is allowed if it is at most 40 % of the pulley width and tangential to the curve.
  - Crown height h for D = 40 to 710 depends on D only. The digits are OCR-reconstructed:

| D | h |
|---|---|
| 40 to 112 | 0.3 |
| 125 to 140 | 0.4 |
| 160 to 180 | 0.5 |
| 200 to 224 | 0.6 |
| 250 to 280 | 0.8 |
| 315 to 355 | 1.0 |
| 400 to 500 | 1.2 |
| 560 to 710 | illegible (likely 1.2 to 1.5 [A]) |

  - For D = 800 to 2000, h depends on D and width b:

| D | b ≤ 250 | b ≥ 280 |
|---|---|---|
| 800 to 1000 | 1.2 | 1.5 |
| 1120 to 1400 | 1.5? | 2 |
| 1600 to 2000 | 1.8 | 2.5 |

    These are all OCR?.
  - The withdrawn ISO 100:1975 used h = 0.003·D [I] (iTeh sample, search result).
- **Materials:** leather, rubber/fabric, or polyamide-core laminated. Not researched further.

### 3.2 Round (O-ring style) PU belts

- **No ISO standard was found.** Diameters are given in mm, with stock 2 to 15 mm. They are sold by the metre and welded.
- **Minimum pulley diameter:** maker data gives about 8 to 10 × the belt diameter [I] (RS PRO listings):

| belt dia | min pulley |
|---|---|
| 4 mm | 38 mm |
| 5 mm | 48 to 50 mm |
| 6 mm | 57 mm |
| 7 mm | 67 mm |
| 8 mm | 76 to 80 mm (depending on hardness) |

- **Working load:** quoted at 8 % elongation, for example 5.3 kg for a 5 mm belt and 14 kg for an 8 mm belt [I] (RS PRO).
- **Gap:** groove geometry is not standardised. A semicircular groove of radius about 0.5 × d is common practice [A]. The Chiorino datasheets are not yet read.

---

## 4. Roller chain and sprockets

### 4.1 ISO 606:1982 chain table (from IS 2403:1991, identical; OCR? on several digits)

Units: p and d1 max, b1 min, d2 max (pin) and h2 max (inner plate depth) are in mm. Q min (simplex breaking load) is in kN, taken as daN/100.

| ISO no. | p | d1 | b1 | d2 | h2 | Q min (kN) | ANSI equivalent |
|---|---|---|---|---|---|---|---|
| 05B | 8.00 | 5.00 | 3.00 | 2.31 | 7.11 | 4.4 | – |
| 06B | 9.525 | 6.35 | 5.72 | 3.28 | 8.26 | 8.9 | – |
| 08A | 12.70 | 7.92 (OCR "7.9i") | 7.85 | 3.96 | 12.07 | 13.8 | 40 |
| 08B | 12.70 | 8.51 | 7.75 | 4.45 | 11.81 | 15.8 (OCR?) | – |
| 10A | 15.875 | 10.16 | 9.40 | 5.08 | 15.09 | 21.8 | 50 |
| 10B | 15.875 | 10.16 | 9.65 | 5.08 | 14.73 | 22.2 | – |
| 12A | 19.05 | 11.91 | 12.57 | 5.94 | 18.08 | 31.1 | 60 |
| 12B | 19.05 | 12.07 | 11.68 | 5.72 | 16.13 | 28.9 | – |
| 16A | 25.40 | 15.88 | 15.75 | 7.92 | 24.13 | 55.6 | 80 |
| 16B | 25.40 | 15.88 | 17.02 | 8.28 | 21.08 | 42.3 | – |
| 20A | 31.75 | 19.05 | 18.90 | 9.53 | 30.18 | 86.7 | 100 |
| 20B | 31.75 | 19.05 | 19.56 | 10.19 | 26.42 | 64.5 | – |
| 24A | 38.10 | 22.23 | 25.22 | 11.10 | 36.20 | 124.6 | 120 |
| 24B | 38.10 | 25.40 | 25.40 | 14.63 | 33.40 | 97.9 | – |
| 28A | 44.45 | 25.40 | 25.22 | 12.70 | 42.24 | 169 | 140 |
| 28B | 44.45 | 27.94 | 30.99 | 15.90 | 37.08 | 129 (OCR?) | – |
| 32A | 50.80 | 28.58 | 31.55 | 14.27 | 48.26 | 222.4 | 160 |
| 32B | 50.80 | 29.21 | 30.99 | 17.81 | 42.29 | 169 | – |
| 40A | 63.50 | 39.68 | 37.85 | 19.84 | 60.33 | 347 | 200 |
| 40B | 63.50 | 39.37 | 38.10 | 22.89 | 52.96 | 262 (OCR?) | – |
| 48A | 76.20 | 47.63 | 47.35 | 23.80 | 72.39 | 500 | 240 |
| 48B | 76.20 | 48.26 | 45.72 | 29.24 | 63.88 | 400 (OCR?) | – |

- 56B, 64B and 72B are also listed (Q 543, 712 and 897 kN).
- Cycle chains 081 to 085 are in Table 2.
- The ANSI equivalent column is [I] (S-WIKI-RC and common practice).
- **Inner width:** S-WIKI-RC gives 0.312 in for ANSI 40, which matches the inch value of 08A b1 (7.85 mm, about 0.309 in min).
- **Designation:** ISO no. plus strands, for example 08B-1 (simplex) or 08B-2 (duplex). The first two digits give the pitch in sixteenths of an inch. [V]
- **Proof load:** 1/3 of the minimum breaking load.
- **Length tolerance:** +0.15 %/0 over at least 610 mm (OCR?). [V]
- **Version note:** later ISO 606 editions (2004, 2015) raised several B-series breaking loads and added 04C/06C (ANSI 25/35). Re-check before seeding Q as current [A].

**ANSI B29.1 (S-WIKI-RC [I]):**

| no. | p (in) | roller max (in) | inner width (in) | min UTS (lb) |
|---|---|---|---|---|
| 25 | 0.250 | 0.130 | 1/8 | 780 |
| 35 | 0.375 | 0.200 (bush, rollerless) | 3/16 | 1760 |
| 41 | 0.500 | 0.306 | 1/4 | 1500 |
| 40 | 0.500 | 0.312 | 5/16 | 3125 |
| 50 | 0.625 | 0.400 | 3/8 | 4880 |
| 60 | 0.750 | 0.469 | 1/2 | 7030 |
| 80 | 1.000 | 0.625 | 5/8 | 12500 |
| 100 | 1.25 | 0.750 | – | 19531 |
| 120 | 1.5 | 0.875 | – | 28125 |
| 140 | 1.75 | 1.000 | – | 38280 |
| 160 | 2.0 | 1.125 | – | 50000 |
| 180 | 2.25 | 1.460 | – | 63280 |
| 200 | 2.5 | 1.562 | – | 78175 |
| 240 | 3.0 | 1.875 | – | 112500 |

### 4.2 Sprocket (chain wheel) tooth form (ISO 606:1982 §5)

[V] S-IS2403. The formulas are re-typed from OCR and checked for internal consistency [D].

- **Pitch circle:** d = p / sin(180°/z).
- **Root diameter:** df = d − d1. Tolerances, lower deviation: 0.25 mm for df ≤ 127, 0.30 mm for df up to 250, h11 above.
- **Measurement over pins:**
  - Even z: Ma = d + dR.
  - Odd z: Ma = d·cos(90°/z) + dR.
  - Pin dR = d1 (+0.01/0).
- **Tooth gap, minimum form:**
  - re max = 0.12·d1·(z + 2)
  - ri min = 0.505·d1
  - α max = 140° − 90°/z
- **Tooth gap, maximum form:**
  - re min = 0.008·d1·(z² + 180)
  - ri max = 0.505·d1 + 0.069·∛d1 (mm)
  - α min = 120° − 90°/z
- **Tip diameter:**
  - da max = d + 1.25·p − d1
  - da min = d + p·(1 − 1.6/z) − d1
- **Height above the pitch polygon:**
  - ha max = 0.625·p − 0.5·d1 + 0.8·p/z
  - ha min = 0.5·(p − d1)
- **Rim (axial section):**
  - Tooth width bf1: for p ≤ 12.7, 0.93·b1 (simplex) or 0.91·b1 (duplex/triplex), h14. For p > 12.7, 0.95·b1 or 0.93·b1.
  - Tooth side radius rx nom = p.
  - Side relief ba nom = 0.13·p (0.06·p for cycle chain).
  - Width over multiple teeth: bf2 = (strands − 1)·pt + bf1.
  - Max shroud diameter dg = p·cot(180°/z) − 1.04·h2 − 0.76 mm.
- **Run-out:**
  - Radial: 0.0008·df + 0.08 mm, minimum 0.15, maximum 0.76.
  - Axial: 0.0009·df + 0.08 mm, maximum 1.14. OCR? on the constants.
  - Bore: H8.
- **Range of teeth:** the standard applies to **z = 9 to 150**. Preferred counts are 17, 19, 21, 23, 25, 38, 57, 76, 95 and 114. [V]
- **Gap:** the ASME B29.1 American sprocket tooth form (with its "maximum and minimum" tooth sections) was not obtained.

### 4.3 Bead / ball chain

- No ISO or ANSI standard was found in this sweep.
- **Gap:** trade sizes (#3, #6, #10 …) need a maker table. Do not seed yet.

---

## 5. Hubs, bores, bushings and idlers

- **Set-screw hubs (Gates MPB sprockets):**
  - Two set screws at 90°. Small sprockets (12 to 16 or 10 to 12 grooves) have one.
  - Hub dimensions are given per sprocket, for example 2MR-20S-06: W 0.290 in, L 0.625 in, H 0.364 in, bore 0.188 in, 4-40 screw.
  - Table 3 gives set-screw torque. [V] S-LPP
  - Gates also warns that the minimum metal between the keyway and the root must not be reduced by over-boring. [V]
- **Parallel keys (DIN 6885 / ISO 773 family)** [I] S-BDW `shaft_key_parameters.csv` (Apache-2.0). Columns: shaft size range → key b × h, hub depth t2, shaft depth t4.

| shaft (mm) | key b × h | hub depth t2 | shaft depth t4 |
|---|---|---|---|
| 6 to 8 | 2×2 | 1.0 | 1.2 |
| 9 to 10 | 3×3 | 1.4 | 1.8 |
| 11 to 12 | 4×4 | 1.8 | 2.5 |
| 13 to 17 | 5×5 | 2.3 | 3.0 |
| 18 to 22 | 6×6 | 2.8 | 3.5 |
| 24 to 30 | 8×7 | 3.3 | 4.0 |
| 32 to 38 | 10×8 | 3.3 | 5.0 |
| 40 to 44 | 12×8 | 3.3 | 5.0 |
| 46… | 14×9 | 3.8 | 5.5 |

  - The table continues in the file.
  - Hub fits (ISO 286 D10/JS9/P9) are coded in `shaft_key.py`.
  - IS 2048:1983 (parallel keys) is also freely readable on law.resource.org (`is.2048.1983.pdf`) but was not parsed here.
- **Taper bushes / QD:**
  - "Taper-Lock" is a registered trademark of Reliance Electric [V] S-LPP.
  - No ISO standard was found. The sizes (1008, 1108, 1210, 1610, 2012, 2517, …) are a de-facto interchange.
  - QD is likewise proprietary-named. Its owner and patents were not checked.
  - Treat both as **commercial-checklist only** (D-prj-6) until a dimensioned open source is found.
- **Flanged bearings used as GT2 idlers:**

| bearing | d × D × B | flange dia × thickness | evidence |
|---|---|---|---|
| F623 | 3×10×4 mm | 11.5×1 | [I] S-NOP |
| F693 | 3×8×3 | 9.5×0.7 | [I] |
| F695 | 5×13×4 | 15×1 | [I] |
| F625 | 5×16×5 | 18×1 | [I] |
| F624 | 4×13×5 | null | base 624 [I] S-BDW. Flange not found |

  - Plain-bearing load ratings (C/C0, kN) from S-BDW: 623 0.54/0.18, 624 0.936/0.29, 625 1.14/0.38, 608 3.45/1.37.
  - NopSCADlib idler convention: two F623 stacked make a 6 mm GT2 smooth idler, with the belt riding on OD 10 (`f623_2x_idler`).
  - Gates' rule says a smooth idler running on the teeth should be at least the PD of a 40-groove sprocket: 2MGT 40 × 2/π = 25.5 mm [D]. Running toothed belts on a 10 mm smooth bearing breaks that rule. Flag it in our analysis.

---

## 6. Open generators and libraries

| project | repo | licence (LICENSE file read) | covers | tooth data cited? | open? |
|---|---|---|---|---|---|
| FreeCAD Gears workbench (looooo) | https://github.com/looooo/freecad.gears | **GPL-3.0** | Timing gear: gt1.5, gt2, gt3, gt5, gt8, htd3, htd5, htd8 (arc parameters). Trapezoidal T timing gear (pitch, tooth height, u, flank angle α). Involute, cycloid and lantern gears. Chain connector | no. One comment says "pulley from SolidEdge measured" | **yes** |
| NopSCADlib (nophead) | https://github.com/nophead/NopSCADlib | **GPL-3.0** (COPYING) | GT2 6/9/12 belts, T5, T2.5. About 20 GT2 pulleys and idlers (vendor-named). F623/F625/F695 flanged bearings. Belt path routing | no (vendor measurements) | **yes** |
| bd_warehouse (gumyr, build123d) | https://github.com/gumyr/bd_warehouse | **Apache-2.0** | Sprocket and chain (chain pitch, roller diameter, clearance; simplified tooth: OR = PR + d1/4 or chordal), DIN 6885 keys/keyways, DIN 471/472 circlips, SKF-style bearing CSVs, O-rings | keys, yes (DIN 6885, ISO 286). Sprocket form not ISO 606 | **yes** |
| cq_warehouse (gumyr, CadQuery) | https://github.com/gumyr/cq_warehouse | **Apache-2.0** | Sprocket and chain (same author, older), bearings, fasteners | as above | **yes** |
| BOSL2 | https://github.com/BelfrySCAD/BOSL2 | **BSD-2-Clause** | Involute gears, racks, worms. **No timing-belt pulleys or sprockets** (grep found none) | – | yes, but not useful for belts |
| droftarts *Parametric Pulley* (2012) | Thingiverse thing:16627 (403 to our fetcher) | **unverified** | MXL, 40DP, XL, H (mis-pitched), T2.5, T5, T10, AT5, HTD 3/5/8, GT2 2/3/5 | header cites cadregister DXF + SDP-SI D265 | **treat as not open until the licence is seen** |
| Kekht *pulley_customizable* (fork of droftarts) | https://github.com/Kekht/pulley_customizable | **no LICENSE file** | same as droftarts | same | **no** (facts only) |

- **Recommendation:** build our own generator from first principles. Use cited facts:
  - PLD and pitch tables (Gates [V]).
  - The ISO 606 sprocket formulas [V].
  - The ISO 9982 groove table [V].
  - The IS 3142 V-groove table [V].
- FreeCAD Gears' GT/HTD arc parameters (GPL-3.0) may be *reused as data* with attribution. GPL code may be ported only if the derived module is GPL-compatible.
- The cleanest route for GT/HTD/S/R groove geometry is to buy ISO 13050:2022 (generating-rack data for G, H, R and S).

---

## 7. Gaps and open items

1. **GT2 patent:** no GT2-specific patent was identified. Candidate patents expired by 2002 to 2006. A USPTO assignee search ("Gates", 1995 to 2010, "tooth profile") is still owed. ISO 13050 profile G is the standards route.
2. **Paywalled standard texts:** ISO 5296 (inch trapezoidal tooth angles and widths, pulley grooves), ISO 17396 (T/AT tooth widths, PLD, pulley OD tables) and ISO 13050 (all curvilinear groove racks) were not read.
3. **HTD:** 14M/20M PLD and minimum grooves, and 8M/14M stock widths from a maker sheet.
4. **V-belts:** ISO 4184 length tables; the datum ↔ inside length offsets per section; and the IS 3142 OCR digits for D/E top width.
5. **Poly-V:** standard effective lengths. ISO 9982 has no length series; it is maker-specific.
6. **Chain:** ISO 606:2015 values (04C, 06C, updated B-series loads), the ASME B29.1 sprocket form, and chain power-rating tables (ANSI/ACA method).
7. **Bead chain:** no standard found.
8. **Round belts:** groove profile and durometer-dependent minimum diameters (Chiorino sheets).
9. **Flat belts:** crown heights for 560 to 710 mm are illegible in the OCR. Belt materials and power ratings were not covered.
10. **Licence:** confirm droftarts' Thingiverse licence by a manual browser visit.

---

## 8. Seed rows (JSON, one block per family)

### 8.1 Synchronous, trapezoidal inch (ISO 5296)
```json
[
 {"family":"timing_trapezoidal_inch","profile":"MXL","standard":"ISO 5296","pitch_mm":2.032,"belt_height_mm":1.14,"tooth_height_mm":0.51,"pld_mm":0.254,"min_inside_idler_teeth":12,"min_backside_idler_od_in":0.50,"min_inside_flat_idler_od_in":1.00,"flange_height_min_in":0.040,"flange_height_nom_in":0.050,"face_width_add_unflanged_in":0.125,"face_width_add_flanged_in":0.040,"tooth_angle_deg":null,"source":"S-LPP Tables 9,15,22,23 + 20MXL PD/OD; S-PFE for ht","evidence":{"belt_height_mm":"V","tooth_height_mm":"I","pld_mm":"D","min_inside_idler_teeth":"V"}},
 {"family":"timing_trapezoidal_inch","profile":"XL","standard":"ISO 5296","pitch_mm":5.08,"belt_height_mm":2.29,"tooth_height_mm":1.3,"pld_mm":0.254,"min_inside_idler_teeth":12,"min_backside_idler_od_in":1.00,"min_inside_flat_idler_od_in":2.50,"flange_height_min_in":0.060,"flange_height_nom_in":0.080,"face_width_add_unflanged_in":0.190,"face_width_add_flanged_in":0.060,"widths_in":[0.25,0.3125,0.375,0.4375,0.5],"tooth_angle_deg":null,"source":"S-LPP; S-PFE","evidence":{"belt_height_mm":"V","tooth_height_mm":"I","pld_mm":"D","widths_in":"V"}},
 {"family":"timing_trapezoidal_inch","profile":"L","standard":"ISO 5296","pitch_mm":9.525,"belt_height_mm":3.56,"tooth_height_mm":1.9,"pld_mm":0.381,"source":"S-PFE; S-DROF (PLD)","evidence":"I"},
 {"family":"timing_trapezoidal_inch","profile":"H","standard":"ISO 5296","pitch_mm":12.7,"belt_height_mm":4.32,"tooth_height_mm":2.29,"pld_mm":null,"source":"S-PFE","evidence":"I"},
 {"family":"timing_trapezoidal_inch","profile":"XH","standard":"ISO 5296","pitch_mm":22.225,"belt_height_mm":11.18,"tooth_height_mm":6.35,"pld_mm":null,"source":"S-PFE","evidence":"I"},
 {"family":"timing_trapezoidal_inch","profile":"XXH","standard":"ISO 5296","pitch_mm":31.75,"belt_height_mm":15.75,"tooth_height_mm":9.53,"pld_mm":null,"source":"S-PFE","evidence":"I"}
]
```

### 8.2 Synchronous, trapezoidal metric T / AT (DIN 7721 / ISO 17396), incl. PU steel-cord
```json
[
 {"family":"timing_trapezoidal_metric","profile":"T2.5","standard":"DIN 7721 / ISO 17396","pitch_mm":2.5,"tooth_height_mm":0.7,"belt_height_mm":null,"belt_height_candidates_mm":[1.3,1.7],"min_teeth":15,"min_teeth_backbend":18,"open_widths_mm":[4,6,10,16],"fu_spez_n_per_cm_0rpm":9.03,"source":"S-PFE; S-TXB; S-OND","evidence":"I"},
 {"family":"timing_trapezoidal_metric","profile":"T5","standard":"DIN 7721 / ISO 17396","pitch_mm":5,"tooth_height_mm":1.2,"belt_height_mm":2.2,"flank_angle_deg":40,"min_teeth":10,"min_teeth_contraflexure":15,"min_idler_d_mm":30,"widths_mm":[10,16,25,32,50,75,100],"fzul_steel_n":[330,570,930,1200,1920,2940,3930],"fzul_stainless_n":[250,435,710,910,null,null,null],"mass_kg_per_m":[0.022,0.034,0.052,0.067,0.105,0.163,0.210],"fu_spez_n_per_cm_0rpm":24.0,"materials":"TPU, steel cord std; E/VA cord options","source":"S-BRECO T5","evidence":"V"},
 {"family":"timing_trapezoidal_metric","profile":"T10","standard":"DIN 7721 / ISO 17396","pitch_mm":10,"tooth_height_mm":2.5,"belt_height_mm":4.5,"flank_angle_deg":40,"min_teeth":12,"min_teeth_contraflexure":20,"min_idler_d_mm":60,"widths_mm":[16,25,32,50,75,100],"fzul_steel_n":[1000,1800,2300,3800,5800,null],"fzul_stainless_n":[800,1440,1840,3040,4640,null],"fu_spez_n_per_cm_0rpm":50.5,"source":"S-BRECO T10","evidence":"V"},
 {"family":"timing_trapezoidal_metric","profile":"T20","standard":"DIN 7721 / ISO 17396","pitch_mm":20,"tooth_height_mm":5.0,"belt_height_mm":8.0,"min_teeth":15,"min_teeth_backbend":25,"open_widths_mm":[25,32,50,75,100],"source":"S-PFE; S-TXB","evidence":"I"},
 {"family":"timing_trapezoidal_metric","profile":"AT5","standard":"ISO 17396","pitch_mm":5,"tooth_height_mm":1.2,"belt_height_mm":2.7,"flank_angle_deg":50,"min_teeth":15,"min_teeth_contraflexure":25,"min_idler_d_mm":25,"widths_mm":[10,16,25,32,50,75,100],"fzul_steel_n":[700,1260,2030,2660,4200,6370,8610],"fzul_stainless_n":[455,820,1320,1730,2730,4140,5597],"mass_kg_per_m":[0.031,0.052,0.085,0.105,0.164,0.241,0.328],"fu_spez_n_per_cm_0rpm":35.3,"source":"S-BRECO AT5","evidence":"V"},
 {"family":"timing_trapezoidal_metric","profile":"AT10","standard":"ISO 17396","pitch_mm":10,"tooth_height_mm":2.5,"belt_height_mm":4.5,"fu_spez_n_per_cm_0rpm":73.5,"source":"S-PFE; S-OND","evidence":"I"},
 {"family":"timing_trapezoidal_metric","profile":"AT20","standard":"ISO 17396","pitch_mm":20,"tooth_height_mm":5.0,"belt_height_mm":8.0,"source":"S-PFE","evidence":"I"}
]
```

### 8.3 Synchronous, curvilinear H (HTD), S (STD), R (RPP)
```json
[
 {"family":"htd","profile":"3M","standard":"ISO 13050 H","pitch_mm":3,"belt_height_mm":2.41,"tooth_height_mm":1.22,"pld_mm":0.381,"min_inside_idler_teeth":12,"min_backside_idler_od_in":0.75,"min_inside_flat_idler_od_in":1.50,"widths_mm":[6,9,15],"flange_height_min_mm":1.70,"flange_height_nom_mm":2.50,"rack":{"h":1.21,"H":2.40,"r0":0.89,"r1":0.89,"rs":0.26},"patent":"US3756091 expired ~1990","source":"S-LPP; S-PFE; S-FCG","evidence":{"belt_height_mm":"V","pld_mm":"D","widths_mm":"V","tooth_height_mm":"I","rack":"I"}},
 {"family":"htd","profile":"5M","standard":"ISO 13050 H","pitch_mm":5,"belt_height_mm":3.81,"tooth_height_mm":2.08,"pld_mm":0.5715,"min_inside_idler_teeth":14,"min_backside_idler_od_in":1.25,"min_inside_flat_idler_od_in":2.50,"widths_mm":[9,15,25],"flange_height_min_mm":2.30,"flange_height_nom_mm":3.80,"rack":{"h":2.16,"H":3.80,"r0":1.6,"r1":1.6,"rs":0.48},"source":"S-LPP; S-PFE; S-FCG","evidence":{"belt_height_mm":"V","pld_mm":"D","widths_mm":"V","tooth_height_mm":"I","rack":"I"}},
 {"family":"htd","profile":"8M","standard":"ISO 13050 H","pitch_mm":8,"belt_height_mm":6.0,"tooth_height_mm":3.4,"pld_mm":0.686,"widths_mm":[20,30,50],"rack":{"h":3.45,"H":6.00,"r0":2.46,"r1":2.46,"rs":0.70},"source":"S-PFE; S-FCG; S-OND","evidence":"I"},
 {"family":"htd","profile":"14M","standard":"ISO 13050 H","pitch_mm":14,"belt_height_mm":10.0,"tooth_height_mm":6.0,"pld_mm":null,"source":"S-PFE","evidence":"I"},
 {"family":"htd","profile":"20M","standard":"ISO 13050 H","pitch_mm":20,"belt_height_mm":13.2,"tooth_height_mm":8.4,"pld_mm":null,"source":"S-PFE","evidence":"I"},
 {"family":"std_s","profile":"S5M","standard":"ISO 13050 S","pitch_mm":5,"belt_height_mm":3.40,"tooth_height_mm":1.91,"materials":"chloroprene, glass cord (aramid option)","source":"S-OPTI-STD","evidence":"V"},
 {"family":"std_s","profile":"S8M","standard":"ISO 13050 S","pitch_mm":8,"belt_height_mm":5.40,"tooth_height_mm":3.20,"conflict":"S-PFE gives 5.3/2.95","source":"S-OPTI-STD","evidence":"V"},
 {"family":"std_s","profile":"S14M","standard":"ISO 13050 S","pitch_mm":14,"belt_height_mm":9.50,"tooth_height_mm":5.60,"source":"S-OPTI-STD","evidence":"V"},
 {"family":"std_s","profile":"S2M","standard":"ISO 13050 S","pitch_mm":2,"belt_height_mm":null,"tooth_height_mm":null,"source":"Misumi catalogue lists S2M; no dims read","evidence":"I"},
 {"family":"std_s","profile":"S3M","standard":"ISO 13050 S","pitch_mm":3,"belt_height_mm":null,"tooth_height_mm":null,"source":"Misumi catalogue lists S3M; no dims read","evidence":"I"},
 {"family":"rpp_r","profile":"5M","standard":"ISO 13050 R","pitch_mm":5,"belt_height_mm":3.8,"tooth_height_mm":1.9,"source":"S-PFE","evidence":"I"},
 {"family":"rpp_r","profile":"8M","standard":"ISO 13050 R","pitch_mm":8,"belt_height_mm":5.4,"tooth_height_mm":3.2,"source":"S-PFE","evidence":"I"},
 {"family":"rpp_r","profile":"14M","standard":"ISO 13050 R","pitch_mm":14,"belt_height_mm":11.1,"tooth_height_mm":6.0,"source":"S-PFE","evidence":"I"},
 {"family":"rpp_r","profile":"20M","standard":"ISO 13050 R","pitch_mm":20,"belt_height_mm":14.5,"tooth_height_mm":8.3,"source":"S-PFE","evidence":"I"}
]
```

### 8.4 Synchronous, curvilinear G (GT / 2GT / 3GT / 5GT)
```json
[
 {"family":"gt_g","profile":"2M (2GT/2MGT)","standard":"ISO 13050 G (G=GT inferred, A)","pitch_mm":2,"belt_height_mm":1.52,"belt_height_hobby_mm":1.38,"tooth_height_mm":0.75,"pld_mm":0.254,"min_inside_idler_teeth":12,"min_backside_idler_od_in":0.50,"min_inside_flat_idler_od_in":1.00,"smooth_idler_min_pd_mm":25.5,"widths_mm":[4,6,9],"width_multiplier":{"4":0.60,"6":1.00,"9":1.64,"12":2.32},"rated_torque_lbin_6mm":{"16T@100rpm":7.81,"20T@100rpm":9.87,"16T@1000rpm":5.05,"20T@1000rpm":6.43},"tst_general_lb":{"4":6,"6":10,"9":17,"12":24},"flange_height_min_mm":1.10,"flange_height_nom_mm":1.50,"face_width_add_unflanged_mm":3.00,"face_width_add_flanged_mm":1.00,"rack":{"h":0.75,"H":1.38,"r0":0.555,"r1":1.0,"rs":0.15,"offset":0.40},"materials":"neoprene, helically-wound fibreglass cord, nylon facing (Gates)","patent":"no GT2-specific patent found; related US4515577 exp 2002-10-20, US4605389 exp 2005-04-22","source":"S-LPP pp.14-18,64-66,78; S-FCG; S-NOP","evidence":{"belt_height_mm":"V","belt_height_hobby_mm":"I","tooth_height_mm":"I","pld_mm":"D","widths_mm":"V","rated_torque_lbin_6mm":"V","rack":"I","smooth_idler_min_pd_mm":"D"}},
 {"family":"gt_g","profile":"3M (3GT/3MGT)","standard":"ISO 13050 G","pitch_mm":3,"belt_height_mm":2.41,"tooth_height_mm":1.14,"pld_mm":0.381,"min_inside_idler_teeth":12,"widths_mm":[6,9,15],"flange_height_min_mm":1.70,"flange_height_nom_mm":2.50,"rack":{"h":1.14,"H":2.40,"r0":0.85,"r1":1.52,"rs":0.25,"offset":0.61},"source":"S-LPP; S-PFE; S-FCG","evidence":{"belt_height_mm":"V","pld_mm":"D","tooth_height_mm":"I","rack":"I"}},
 {"family":"gt_g","profile":"5M (5GT/5MGT)","standard":"ISO 13050 G","pitch_mm":5,"belt_height_mm":3.81,"tooth_height_mm":1.93,"pld_mm":0.5715,"min_inside_idler_teeth":14,"widths_mm":[9,15,25],"flange_height_min_mm":2.30,"flange_height_nom_mm":3.80,"rack":{"h":1.93,"H":3.81,"r0":1.44,"r1":2.57,"rs":0.416,"offset":1.03},"source":"S-LPP; S-PFE; S-FCG","evidence":{"belt_height_mm":"V","pld_mm":"D","tooth_height_mm":"I","rack":"I"}},
 {"family":"gt_g","profile":"8M (GT2 8M)","standard":"ISO 13050 G","pitch_mm":8,"belt_height_mm":5.59,"tooth_height_mm":3.28,"pld_mm":0.9144,"source":"S-PFE; S-FCG","evidence":"I"},
 {"family":"gt_g","profile":"14M (GT2 14M)","standard":"ISO 13050 G","pitch_mm":14,"belt_height_mm":9.91,"tooth_height_mm":5.84,"pld_mm":null,"source":"S-PFE","evidence":"I"},
 {"family":"gt_g_check","profile":"2M","teeth":16,"pd_mm":10.186,"od_mm":9.678,"source":"PD=z*p/pi, OD=PD-2*PLD","evidence":"D"},
 {"family":"gt_g_check","profile":"2M","teeth":20,"pd_mm":12.732,"od_mm":12.224,"source":"PD=z*p/pi, OD=PD-2*PLD","evidence":"D"}
]
```

### 8.5 V-belts (classical, narrow ISO, narrow RMA) and grooves
```json
[
 {"family":"vbelt_groove_iso","section":["Z","SPZ"],"lp_mm":8.5,"b_min_mm":2.0,"h_min_mm":9,"e_mm":12,"e_tol_mm":0.3,"f_mm":8,"groove_angle":[{"deg":34,"dp_max_mm":80},{"deg":38,"dp_min_mm":81}],"od_offset_mm":4.0,"min_pd_mm":{"Z":50,"SPZ":63},"source":"S-IS3142 Table 1; S-TAM (min PD)","evidence":{"groove":"V","min_pd_mm":"I"}},
 {"family":"vbelt_groove_iso","section":["A","SPA"],"lp_mm":11,"b_min_mm":2.75,"h_min_mm":11,"e_mm":15,"e_tol_mm":0.3,"f_mm":10,"groove_angle":[{"deg":34,"dp_max_mm":118},{"deg":38,"dp_min_mm":119}],"od_offset_mm":5.5,"min_pd_mm":{"A":71,"SPA":90},"source":"S-IS3142; S-TAM","evidence":{"groove":"V","min_pd_mm":"I"}},
 {"family":"vbelt_groove_iso","section":["B","SPB"],"lp_mm":14,"b_min_mm":3.5,"h_min_mm":14,"e_mm":19,"e_tol_mm":0.4,"f_mm":12.5,"groove_angle":[{"deg":34,"dp_max_mm":190},{"deg":38,"dp_min_mm":191}],"od_offset_mm":7.0,"min_pd_mm":{"B":125,"SPB":140},"source":"S-IS3142; S-TAM","evidence":{"groove":"V","min_pd_mm":"I"}},
 {"family":"vbelt_groove_iso","section":["C","SPC"],"lp_mm":19,"b_min_mm":4.8,"h_min_mm":19,"e_mm":25.5,"e_tol_mm":0.5,"f_mm":17,"groove_angle":[{"deg":34,"dp_max_mm":315},{"deg":38,"dp_min_mm":316}],"od_offset_mm":9.6,"min_pd_mm":{"C":200,"SPC":224},"source":"S-IS3142; S-TAM","evidence":{"groove":"V","min_pd_mm":"I"}},
 {"family":"vbelt_groove_iso","section":["D"],"lp_mm":27,"b_min_mm":8.1,"h_min_mm":19.9,"e_mm":37,"e_tol_mm":0.6,"f_mm":24,"groove_angle":[{"deg":36,"dp_max_mm":499},{"deg":38,"dp_min_mm":500}],"od_offset_mm":16.2,"min_pd_mm":355,"source":"S-IS3142 (OCR?)","evidence":"V"},
 {"family":"vbelt_groove_iso","section":["E"],"lp_mm":32,"b_min_mm":9.6,"h_min_mm":23.4,"e_mm":44.5,"e_tol_mm":0.7,"f_mm":29,"groove_angle":[{"deg":36,"dp_max_mm":629},{"deg":38,"dp_min_mm":630}],"od_offset_mm":19.2,"min_pd_mm":500,"source":"S-IS3142 (OCR?)","evidence":"V"},
 {"family":"vbelt_section","section":"Z","top_width_mm":10,"height_mm":6,"source":"S-TAM","evidence":"I"},
 {"family":"vbelt_section","section":"A","top_width_mm":12.7,"height_mm":7.9,"source":"S-HDV (1/2 x 5/16 in)","evidence":"V"},
 {"family":"vbelt_section","section":"B","top_width_mm":16.7,"height_mm":10.3,"source":"S-HDV (21/32 x 13/32 in)","evidence":"V"},
 {"family":"vbelt_section","section":"C","top_width_mm":22.2,"height_mm":13.5,"source":"S-HDV (7/8 x 17/32 in)","evidence":"V"},
 {"family":"vbelt_section","section":"D","top_width_mm":31.8,"height_mm":19.1,"source":"S-HDV (1-1/4 x 3/4 in)","evidence":"V"},
 {"family":"vbelt_section","section":"E","top_width_mm":38.1,"height_mm":23.0,"source":"S-HDV (1-1/2 x 29/32 in)","evidence":"V"},
 {"family":"vbelt_section","section":"SPZ","top_width_mm":9.7,"height_mm":8,"source":"S-TAM","evidence":"I"},
 {"family":"vbelt_section","section":"SPA","top_width_mm":12.7,"height_mm":10,"source":"S-TAM","evidence":"I"},
 {"family":"vbelt_section","section":"SPB","top_width_mm":16.3,"top_width_alt_mm":17,"height_mm":13,"source":"Maedler/S-TAM (conflict)","evidence":"I"},
 {"family":"vbelt_section","section":"SPC","top_width_mm":22,"height_mm":18,"source":"S-TAM","evidence":"I"},
 {"family":"vbelt_rma_narrow","section":"3V","top_width_in":0.375,"height_in":0.359,"groove_be_in":0.350,"groove_sg_in":0.406,"groove_se_in":0.344,"groove_hg_min_in":0.340,"pitch_od_offset_2a_in":0.05,"groove_angle_by_od_in":[{"deg":36,"od_max":3.49},{"deg":38,"od_max":6.00},{"deg":40,"od_max":12.00},{"deg":42}],"min_od_in":2.65,"min_od_cogged_in":2.20,"source":"S-HDV","evidence":"V"},
 {"family":"vbelt_rma_narrow","section":"5V","top_width_in":0.625,"height_in":0.578,"groove_be_in":0.600,"groove_sg_in":0.688,"groove_se_in":0.500,"groove_hg_min_in":0.590,"pitch_od_offset_2a_in":0.10,"groove_angle_by_od_in":[{"deg":38,"od_max":9.99},{"deg":40,"od_max":16.00},{"deg":42}],"min_od_in":7.10,"min_od_cogged_in":4.40,"source":"S-HDV","evidence":"V"},
 {"family":"vbelt_rma_narrow","section":"8V","top_width_in":1.0,"height_in":0.906,"groove_be_in":1.000,"groove_sg_in":1.125,"groove_se_in":0.750,"groove_hg_min_in":0.990,"pitch_od_offset_2a_in":0.20,"groove_angle_by_od_in":[{"deg":38,"od_max":15.99},{"deg":40,"od_max":22.40},{"deg":42}],"min_od_in":12.50,"source":"S-HDV","evidence":"V"}
]
```

### 8.6 V-ribbed (ISO 9982)
```json
[
 {"family":"poly_v","profile":"PH","standard":"ISO 9982:1998","rib_pitch_mm":1.6,"pitch_tol_mm":0.03,"groove_angle_deg":40,"rt_min_mm":0.15,"rb_max_mm":0.3,"check_ball_mm":1.0,"f_min_mm":1.3,"min_effective_dia_mm":13,"effective_line_diff_mm":0.8,"belt_height_mm":3,"measuring_force_per_rib_n":30,"source":"S-IS15151","evidence":"V"},
 {"family":"poly_v","profile":"PJ","standard":"ISO 9982:1998","rib_pitch_mm":2.34,"pitch_tol_mm":0.03,"groove_angle_deg":40,"rt_min_mm":0.2,"rb_max_mm":0.4,"check_ball_mm":1.5,"f_min_mm":1.8,"min_effective_dia_mm":20,"effective_line_diff_mm":1.2,"belt_height_mm":4,"measuring_force_per_rib_n":50,"source":"S-IS15151","evidence":"V"},
 {"family":"poly_v","profile":"PK","standard":"ISO 9982:1998 / ISO 9981","rib_pitch_mm":3.56,"pitch_tol_mm":0.05,"groove_angle_deg":40,"rt_min_mm":0.25,"rb_max_mm":0.5,"check_ball_mm":2.5,"f_min_mm":2.5,"min_effective_dia_mm":45,"effective_line_diff_mm":2.0,"belt_height_mm":6,"measuring_force_per_rib_n":100,"source":"S-IS15151","evidence":"V"},
 {"family":"poly_v","profile":"PL","standard":"ISO 9982:1998","rib_pitch_mm":4.7,"pitch_tol_mm":0.05,"groove_angle_deg":40,"rt_min_mm":0.4,"rb_max_mm":0.4,"check_ball_mm":3.5,"f_min_mm":3.3,"min_effective_dia_mm":75,"effective_line_diff_mm":3.0,"belt_height_mm":10,"measuring_force_per_rib_n":200,"source":"S-IS15151","evidence":"V"},
 {"family":"poly_v","profile":"PM","standard":"ISO 9982:1998","rib_pitch_mm":9.4,"pitch_tol_mm":0.08,"groove_angle_deg":40,"rt_min_mm":0.75,"rb_max_mm":0.75,"check_ball_mm":7.0,"f_min_mm":6.4,"min_effective_dia_mm":180,"effective_line_diff_mm":4.0,"belt_height_mm":17,"measuring_force_per_rib_n":450,"source":"S-IS15151","evidence":"V"}
]
```

### 8.7 Flat and round belts
```json
[
 {"family":"flat_belt","standard":"ISO 22:1991","belt_widths_mm":[16,20,25,32,40,50,63,71,80,90,100,112,125,140,160,180,200,224,250,280,315,355,400,450,500],"pulley_for_belt_width_mm":{"16":20,"20":25,"25":32,"32":40,"40":50,"50":63,"63":71,"71":80,"80":90,"90":100,"100":112,"112":125,"125":140,"140":160,"160":180,"180":200,"200":224,"224":250,"250":280,"280":315,"315":355,"355":400,"400":450,"450":500,"500":560},"belt_lengths_preferred_mm":[500,560,630,710,800,900,1000,1120,1250,1400,1600,1800,2000,2240,2500,2800,3150,3550,4000,4500,5000],"pulley_diameters_mm":[40,45,50,56,63,71,80,90,100,112,125,140,160,180,200,224,250,280,315,355,400,450,500,560,630,710,800,900,1000,1120,1250,1400,1600,1800,2000],"crown_height_mm_by_d":[{"d_min":40,"d_max":112,"h":0.3},{"d_min":125,"d_max":140,"h":0.4},{"d_min":160,"d_max":180,"h":0.5},{"d_min":200,"d_max":224,"h":0.6},{"d_min":250,"d_max":280,"h":0.8},{"d_min":315,"d_max":355,"h":1.0},{"d_min":400,"d_max":500,"h":1.2},{"d_min":560,"d_max":710,"h":null}],"crown_flat_max_fraction_of_width":0.40,"source":"S-ISO22 (iTeh sample)","evidence":"V","note":"crown digits OCR-reconstructed"},
 {"family":"round_belt","material":"PU","standard":null,"min_pulley_dia_mm_by_belt_dia":{"4":38,"5":48,"6":57,"7":67,"8":76},"working_load_basis":"8% elongation","groove":null,"source":"RS PRO listings (search result)","evidence":"I"}
]
```

### 8.8 Roller chain and sprocket formulas
```json
[
 {"family":"roller_chain","iso":"05B","pitch_mm":8.00,"roller_d_mm":5.00,"inner_width_mm":3.00,"pin_d_mm":2.31,"plate_depth_mm":7.11,"break_kN":4.4,"source":"S-IS2403 (ISO 606:1982)","evidence":"V"},
 {"family":"roller_chain","iso":"06B","pitch_mm":9.525,"roller_d_mm":6.35,"inner_width_mm":5.72,"pin_d_mm":3.28,"plate_depth_mm":8.26,"break_kN":8.9,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"08A","ansi":"40","pitch_mm":12.70,"roller_d_mm":7.92,"inner_width_mm":7.85,"pin_d_mm":3.96,"plate_depth_mm":12.07,"break_kN":13.8,"source":"S-IS2403","evidence":"V","note":"roller OCR '7.9i'"},
 {"family":"roller_chain","iso":"08B","pitch_mm":12.70,"roller_d_mm":8.51,"inner_width_mm":7.75,"pin_d_mm":4.45,"plate_depth_mm":11.81,"break_kN":15.8,"source":"S-IS2403","evidence":"V","note":"break load OCR?; later editions differ"},
 {"family":"roller_chain","iso":"10A","ansi":"50","pitch_mm":15.875,"roller_d_mm":10.16,"inner_width_mm":9.40,"pin_d_mm":5.08,"plate_depth_mm":15.09,"break_kN":21.8,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"10B","pitch_mm":15.875,"roller_d_mm":10.16,"inner_width_mm":9.65,"pin_d_mm":5.08,"plate_depth_mm":14.73,"break_kN":22.2,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"12A","ansi":"60","pitch_mm":19.05,"roller_d_mm":11.91,"inner_width_mm":12.57,"pin_d_mm":5.94,"plate_depth_mm":18.08,"break_kN":31.1,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"12B","pitch_mm":19.05,"roller_d_mm":12.07,"inner_width_mm":11.68,"pin_d_mm":5.72,"plate_depth_mm":16.13,"break_kN":28.9,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"16A","ansi":"80","pitch_mm":25.40,"roller_d_mm":15.88,"inner_width_mm":15.75,"pin_d_mm":7.92,"plate_depth_mm":24.13,"break_kN":55.6,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"16B","pitch_mm":25.40,"roller_d_mm":15.88,"inner_width_mm":17.02,"pin_d_mm":8.28,"plate_depth_mm":21.08,"break_kN":42.3,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"20A","ansi":"100","pitch_mm":31.75,"roller_d_mm":19.05,"inner_width_mm":18.90,"pin_d_mm":9.53,"plate_depth_mm":30.18,"break_kN":86.7,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"20B","pitch_mm":31.75,"roller_d_mm":19.05,"inner_width_mm":19.56,"pin_d_mm":10.19,"plate_depth_mm":26.42,"break_kN":64.5,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"24A","ansi":"120","pitch_mm":38.10,"roller_d_mm":22.23,"inner_width_mm":25.22,"pin_d_mm":11.10,"plate_depth_mm":36.20,"break_kN":124.6,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain","iso":"24B","pitch_mm":38.10,"roller_d_mm":25.40,"inner_width_mm":25.40,"pin_d_mm":14.63,"plate_depth_mm":33.40,"break_kN":97.9,"source":"S-IS2403","evidence":"V"},
 {"family":"roller_chain_ansi","ansi":"25","pitch_in":0.250,"roller_d_in":0.130,"inner_width_in":0.125,"uts_lb":780,"source":"S-WIKI-RC","evidence":"I"},
 {"family":"roller_chain_ansi","ansi":"35","pitch_in":0.375,"roller_d_in":0.200,"inner_width_in":0.1875,"uts_lb":1760,"note":"bushing chain (no roller)","source":"S-WIKI-RC","evidence":"I"},
 {"family":"roller_chain_ansi","ansi":"41","pitch_in":0.500,"roller_d_in":0.306,"inner_width_in":0.25,"uts_lb":1500,"source":"S-WIKI-RC","evidence":"I"},
 {"family":"roller_chain_ansi","ansi":"40","pitch_in":0.500,"roller_d_in":0.312,"inner_width_in":0.3125,"uts_lb":3125,"source":"S-WIKI-RC","evidence":"I"},
 {"family":"roller_chain_ansi","ansi":"50","pitch_in":0.625,"roller_d_in":0.400,"inner_width_in":0.375,"uts_lb":4880,"source":"S-WIKI-RC","evidence":"I"},
 {"family":"roller_chain_ansi","ansi":"60","pitch_in":0.750,"roller_d_in":0.469,"inner_width_in":0.5,"uts_lb":7030,"source":"S-WIKI-RC","evidence":"I"},
 {"family":"roller_chain_ansi","ansi":"80","pitch_in":1.000,"roller_d_in":0.625,"inner_width_in":0.625,"uts_lb":12500,"source":"S-WIKI-RC","evidence":"I"},
 {"family":"sprocket_iso606","formulas":{"d":"p/sin(180/z)","df":"d-d1","Ma_even":"d+d1","Ma_odd":"d*cos(90/z)+d1","re_max":"0.12*d1*(z+2)","ri_min":"0.505*d1","alpha_max_deg":"140-90/z","re_min":"0.008*d1*(z^2+180)","ri_max":"0.505*d1+0.069*d1^(1/3)","alpha_min_deg":"120-90/z","da_max":"d+1.25*p-d1","da_min":"d+p*(1-1.6/z)-d1","ha_max":"0.625*p-0.5*d1+0.8*p/z","ha_min":"0.5*(p-d1)","bf1_simplex":"0.93*b1 (p<=12.7) / 0.95*b1 (p>12.7)","bf1_multiplex":"0.91*b1 / 0.93*b1","rx_nom":"p","ba_nom":"0.13*p","dg":"p*cot(180/z)-1.04*h2-0.76"},"teeth_range":[9,150],"preferred_teeth":[17,19,21,23,25,38,57,76,95,114],"bore_fit":"H8","source":"S-IS2403 §5 (ISO 606:1982)","evidence":"V","note":"retyped from OCR; check before use"}
]
```

### 8.9 Hubs, keys, idler bearings
```json
[
 {"family":"parallel_key","standard":"DIN 6885","rows":[{"shaft_mm":[6,8],"b":2,"h":2,"hub_t2":1.0,"shaft_t":1.2},{"shaft_mm":[9,10],"b":3,"h":3,"hub_t2":1.4,"shaft_t":1.8},{"shaft_mm":[11,12],"b":4,"h":4,"hub_t2":1.8,"shaft_t":2.5},{"shaft_mm":[13,17],"b":5,"h":5,"hub_t2":2.3,"shaft_t":3.0},{"shaft_mm":[18,22],"b":6,"h":6,"hub_t2":2.8,"shaft_t":3.5},{"shaft_mm":[24,30],"b":8,"h":7,"hub_t2":3.3,"shaft_t":4.0},{"shaft_mm":[32,38],"b":10,"h":8,"hub_t2":3.3,"shaft_t":5.0},{"shaft_mm":[40,44],"b":12,"h":8,"hub_t2":3.3,"shaft_t":5.0}],"source":"bd_warehouse data/shaft_key_parameters.csv (Apache-2.0)","evidence":"I"},
 {"family":"flanged_bearing_idler","bearing":"F623","d_mm":3,"D_mm":10,"B_mm":4,"flange_d_mm":11.5,"flange_t_mm":1.0,"C_kN":0.54,"C0_kN":0.18,"source":"NopSCADlib ball_bearings.scad; bd_warehouse 623 ratings","evidence":"I"},
 {"family":"flanged_bearing_idler","bearing":"F693","d_mm":3,"D_mm":8,"B_mm":3,"flange_d_mm":9.5,"flange_t_mm":0.7,"source":"NopSCADlib","evidence":"I"},
 {"family":"flanged_bearing_idler","bearing":"F695","d_mm":5,"D_mm":13,"B_mm":4,"flange_d_mm":15,"flange_t_mm":1.0,"source":"NopSCADlib","evidence":"I"},
 {"family":"flanged_bearing_idler","bearing":"F625","d_mm":5,"D_mm":16,"B_mm":5,"flange_d_mm":18,"flange_t_mm":1.0,"C_kN":1.14,"C0_kN":0.38,"source":"NopSCADlib; bd_warehouse 625","evidence":"I"},
 {"family":"flanged_bearing_idler","bearing":"F624","d_mm":4,"D_mm":13,"B_mm":5,"flange_d_mm":null,"flange_t_mm":null,"C_kN":0.936,"C0_kN":0.29,"source":"bd_warehouse 624 (flange not found)","evidence":"I"},
 {"family":"bushing_system","name":"Taper-Lock / taper bush","open":false,"note":"trade-marked (Reliance Electric per Gates manual); no ISO; commercial checklist only","evidence":"V"}
]
```

### 8.10 Open generators
```json
[
 {"family":"generator","name":"FreeCAD Gears workbench","url":"https://github.com/looooo/freecad.gears","licence":"GPL-3.0","open":true,"profiles":["gt1.5","gt2","gt3","gt5","gt8","htd3","htd5","htd8","T (generic trapezoidal)","involute","cycloid","lantern"],"data_cited":false,"evidence":"I"},
 {"family":"generator","name":"NopSCADlib","url":"https://github.com/nophead/NopSCADlib","licence":"GPL-3.0","open":true,"profiles":["GT2 6/9/12","T5","T2.5","F623/F625/F695 idlers"],"data_cited":false,"evidence":"I"},
 {"family":"generator","name":"bd_warehouse","url":"https://github.com/gumyr/bd_warehouse","licence":"Apache-2.0","open":true,"profiles":["roller-chain sprocket (simplified form)","chain","DIN 6885 keys","bearings"],"data_cited":"keys yes (DIN 6885, ISO 286); sprocket form not ISO 606","evidence":"I"},
 {"family":"generator","name":"cq_warehouse","url":"https://github.com/gumyr/cq_warehouse","licence":"Apache-2.0","open":true,"profiles":["sprocket","chain"],"data_cited":false,"evidence":"I"},
 {"family":"generator","name":"BOSL2","url":"https://github.com/BelfrySCAD/BOSL2","licence":"BSD-2-Clause","open":true,"profiles":["involute gears/racks/worms only; no belt pulleys or sprockets"],"evidence":"I"},
 {"family":"generator","name":"droftarts Parametric Pulley","url":"https://www.thingiverse.com/thing:16627","licence":null,"open":"unverified","profiles":["MXL","40DP","XL","H(mis-pitched=L)","T2.5","T5","T10","AT5","HTD3","HTD5","HTD8","GT2 2/3/5"],"data_cited":"cadregister DXF + SDP-SI D265","evidence":"I"},
 {"family":"generator","name":"Kekht pulley_customizable","url":"https://github.com/Kekht/pulley_customizable","licence":null,"open":false,"note":"no LICENSE file; facts only","evidence":"I"}
]
```
