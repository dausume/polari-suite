# Extrusion + fastener reference tables for the parametric corner bracket
Compiled 2026-11-28. Every number has a source; "drawing" means read off the vendor's dimensioned drawing (PDF rendered and checked by eye).

## 0. Findings that affect the existing 2020/3030 design
- **2020 with M6 differs from the vendors.** Misumi end-taps HFS5-2020 to **M5 depth 15** in the Ø4.2 core (S4, S5). M6 needs a 5.0 mm drill in a 4.2 mm core. Check that your extrusion supplier really taps M6.
- **The 3030 counterbore is too tight.** ISO 7380-1 M8 button head: dk **max 14.00, min 13.57** (S7). With an ISO head, a Ø14.0 counterbore leaves 0 to 0.43 mm of diametral clearance. "dk 13" is not an ISO 7380-1 M8 head. Use about Ø15 (dk_max + about 1 mm for FDM).
- 3030 → M8 is confirmed: Misumi HFS6-3030 is end-tapped M8 depth 24 (S5), and Rexroth 30x30 has a Ø7.3 core finished M8 (S2).
- Key widths of 6.0 (2020) and 8.0 (3030) equal the nominal slot opening. Misumi product listings describe the 5-series groove as "6±0.30" (search snippet only; not seen in S4). Consider undersizing the key about 0.2 mm.

## 1. Extrusion profiles (mm)
Terms used here: **opening** is the slot width at the face. **Lip** is face → underside of the lip (flange thickness). **Depth** is face → slot floor. **Undercut** is the inner T width. **Core** is the centre bore diameter. **End tap** is the vendor's standard end-tap finishing.

| Size | Vendor / family | Opening | Lip | Depth | Undercut | Core Ø | End tap | Src |
|---|---|---|---|---|---|---|---|---|
| 1515 | Misumi HFS3-1515 | 3.4 | 1.1 | 3.6 | 5.7 | 2.5 | (M3 by drill size; no vendor tap spec found) | S6 |
| 2020 | Misumi 5 series (HFS5), "B-type" slot 6 | 6 | 2 | 6 | 12 | 4.2 | **M5** depth 15 (heli-coil option M3) | S4, S5 |
| 3030 | Misumi 6 series (HFS6), slot 8 | 8 | 2 | 9 | 16.5 | (6.8, NopSCADlib) | **M8** depth 24 (heli-coil M5) | S3, S5, S10 |
| 3030 | Bosch Rexroth 30x30, slot 8 | 8 | 2.2 | 9 | 16.5 | 7.3 | **M8** (40 deep in drawing) | S2 |
| 4040 | Misumi 8 series (HFS8), slot 10 | 10 | 5.5 | 12.5 | 20 | — | **M12** depth 36 (heli-coil M8 d15) | S1, S5 |
| 4040 | Bosch Rexroth 40x40, slot 10 | 10 | — | 12.5 (drawing) | 20.1 | 10 | **M12** (standard finishing "M12/DB17") | S8, S9 |
| 4040 | item Profile 8 40x40 light, "I-type" slot 8 | 8 | 4.5 | 12.25 | — | 6.8 | **M8** implied (Ø6.8 = M8 tap drill; item sells "Thread M8x18" end processing) | S11, S12 |
| 4545 | Misumi HFS8-4545, slot 10 | 10 | 5.5 | 12.5 | 20 | 12.5 | **M12** depth 18 via heli-coil in Ø12.5 (option M10) | S1, S5 |
| 4545 | Bosch Rexroth 45x45 L, slot 10 | 10 | — | 14.5 (L) / 12.5 (heavy) | 20.1 | 10 (L: Ø12.2/Ø16 rings) | **M12** (catalogue "M12 60…6000", M12/M12, M12/D17) | S8, S9 |
| 5050 | Misumi HFS6-5050, slot 8 | 8 | 2 | 9 | 16.5 | — | **M8** depth 24 | S3, S5 |
| 5050 | Misumi HFS8-5050, slot 10 | 10 | 5.5 | 12.5 | 20 | 12.5 | **M12** depth 18 heli-coil (option M10) | S1, S5 |
| 5050 | Bosch Rexroth 50x50, slot 10 | 10 | — | 12.5 (drawing) | 20.1 | 10 | M12 (series finishing) | S8 |

Cross-check from the NopSCADlib data table (S10, GPL-3.0). Columns are core / opening / internal / tab: E1515 3.3/6.2/9.5/1.0, E2020 4.2/6/12/2, E3030 6.8/8/16.5/2, E4040 10.5/10/20/5.5. It agrees with Misumi except at 1515, where its E1515 is a 6.2-slot "MakerBeam XL-like" profile, not Misumi HFS3.

**Vendor disagreements and naming problems**
- **4040 comes in two families.** One is slot 10 with an M12 core (Misumi 8, Rexroth, "I-type/EU 10"). The other is slot 8 with an M8 Ø6.8 core (item Line 8, many "B-type 4040" clones). The generator needs `slot_width` and `end_tap` as separate parameters, not values derived from the size.
- **5050 also comes in two families:** slot 8 with M8 (Misumi 6 series) and slot 10 with M12 (Misumi 8, Rexroth).
- **4545:** Misumi gives M12 through a heli-coil. Rexroth gives M12 in a Ø10 core.
- **Lip thickness for slot 10:** Misumi's 5.5 is the face-to-lip-underside depth. It includes the recessed slot shoulder, so the 2.5 mm key engages fine. Rexroth does not label lip thickness in the overview drawing.
- **"B-type" and "I-type" are reseller terms, not standards.** No manufacturer catalogue defines them, and resellers disagree (S13). Name profiles by vendor family instead.
- **8020:** 8020.net returned 403 to every fetch, so I have no 8020 metric numbers. Its "15 series" is the fractional 1.5 in line, not metric 1515.
- **OpenBuilds:** no profile drawing was fetched.

## 2. Fasteners (mm)
| Thread | ISO 7380-1 button dk max / min | k max | hex s | ISO 4762 SHCS dk max (plain) | k max | hex s | ISO 273 fine / medium / coarse |
|---|---|---|---|---|---|---|---|
| M4 | 7.60 / 7.24 | 2.20 | 2.5 | 7.00 | 4.00 | 3 | 4.3 / 4.5 / 4.8 |
| M5 | 9.50 / 9.14 | 2.75 | 3 | 8.50 | 5.00 | 4 | 5.3 / 5.5 / 5.8 |
| M6 | 10.50 / 10.07 | 3.30 | 4 | 10.00 | 6.00 | 5 | 6.4 / 6.6 / 7.0 |
| M8 | 14.00 / 13.57 | 4.40 | 5 | 13.00 | 8.00 | 6 | 8.4 / 9.0 / 10.0 |
| M10 | 17.50 / 17.07 | 5.50 | 6 | 16.00 | 10.00 | 8 | 10.5 / 11.0 / 12.0 |
| M12 | 21.00 / 20.48 | 6.60 | 8 | 18.00 | 12.00 | 10 | 13.0 / 13.5 / 14.5 |

- The ISO 4762 knurled-head dk max is larger: 7.22, 8.72, 10.22, 13.27, 16.27 and 18.27 (S14). Size counterbores from the knurled value.
- The ISO 273 series map to H12, H13 and H14 (S16). The existing 6.4 and 8.4 holes are the ISO 273 "fine" series.

## 3. Corner-bracket reference designs
| Design | Licence | Sizes | Login-free download | Closeness to cube corner + counterbored end screws |
|---|---|---|---|---|
| **NopSCADlib `extrusion_corner_bracket_3D`** ([vitamins/extrusion_brackets.scad](https://github.com/nophead/NopSCADlib/blob/master/vitamins/extrusion_brackets.scad), [extrusion_bracket.scad](https://github.com/nophead/NopSCADlib/blob/master/vitamins/extrusion_bracket.scad)) | GPL-3.0 (copyleft, not NC) | 2020, 3030, 4040 from one parametric table | yes (GitHub) | Medium. It is a 3-way cube-ish corner with slot keys, but it fixes with grub screws into sliding T-nuts, not end-tapped counterbored screws. It is useful for per-size key and arm proportions. |
| **adgaudio/OpenSCAD_connectors** `corner_bracket()` ([repo](https://github.com/adgaudio/OpenSCAD_connectors)) | MIT | any size via `side_length` (default 20) | yes, **downloaded** (below) | Low. It is a plate/gusset bracket with through holes for T-nuts. There are no counterbores, no end screws and no slot key. |
| FollyMaker "Corner Blocks", Thingiverse 5084087 ([mirror](https://stlfinder.com/model/corner-blocks-fSIEwaPe/4935108), [3dgo](https://3dgo.app/models/thingiverse/5084087)) | CC-BY (per mirrors; not verified on Thingiverse) | 1010/1515/2020/3030/4040, OpenSCAD | Thingiverse normally needs no login, but our fetch was blocked by Cloudflare | Medium. It is a 90° block with slot tabs and optional counterbores, fastened into the slots (T-nuts), not into tapped ends. It is the best licence-clean candidate to fetch manually. |
| Printables 1388225 "Parametric corner bracket (OpenSCAD)" ([link](https://www.printables.com/model/1388225)) | CC0 | generic (`bracket_xy`=45, M5), not extrusion-specific | yes | Low. It is a wedge with BOSL2 `screw_hole(counterbore=)`. BOSL2's screw tables are a usable counterbore-data source. |
| Printables 71850 "Printable 2020 Corner Cube" ([link](https://www.printables.com/model/71850)) | CC-BY-SA | 2020 only | yes | High (cube corner, M5), but only one size. |
| Printables 514226 "MakerBeam XL Corner Cube (1515)" ([link](https://www.printables.com/model/514226)) | CC-BY-SA | 1515 only | yes | High (cube), but only one size. |

**Excluded (NC or personal-use only):** Printables 960804 and 1267830, Supported/Ribbed Corner Bracket 2020/3030/4040/5050. These use the Printables "Standard Digital File License", which gives personal-use rights only. Printables 1815988 "BEEFY 2020/3030/4040" is CC-BY-NC-SA. Printables 154054 "Corner Plate Brackets 1515–4040" is CC-BY-NC-SA. Printables 1121023 (3030 cube) is CC-BY-NC-SA. Printables 1324136 (4040 cube) is CC-BY-NC. Printables 1026190 (4545 M8 corner) is CC-BY-NC. Printables 963855 (4545) is CC-BY-NC-SA. Printables 1003451 (parametric 90° bracket) is CC-BY-NC. Thingiverse 2503622 (mightynozzle plate bracket) is CC-BY-NC (S17).

**Conclusion:** I found no licence-clean design that is both a cube corner with counterbored end screws and available in 3 or more sizes. NopSCADlib is the closest multi-size parametric reference. For true cube-corner geometry, the CC-BY-SA single-size cubes (1515, 2020) are the nearest.

**Downloaded:** `/home/dausume/mech-app/incoming/corner-refs/adgaudio-OpenSCAD_connectors/`
- Commit 643a09d799a0d3bd2e2380c02aa46a0dc9c6f62a, extracted to `src/`. Nothing was executed.
- `OpenSCAD_connectors-643a09d.tar.gz` sha256 `d279bd18aa98cf00e6746ab5033ac4c0afea89bc040a0305b5460dc0ac07bb75`
- NopSCADlib was not copied into corner-refs because it is copyleft, not permissive. Pinned commit 82eee70fdb2085421a6768ce6f6457f54a086bba. sha256 of the files read: extrusions.scad `63cad768d99c770215e83b3c2b71b01a9c2e4e5109afed1c9ae7fea0eb06ecd1`, extrusion_brackets.scad `e5daef7b980af730a10f81ca361b706e45066213b8358a10b9ba37c1fda2be1b`, extrusion_bracket.scad `dbb9204fc6725ac5dcdd8e2c6bffd6aab3c41f24d56ecf2f09a833af093e2edc`.
- Fastener table sources: ISO 7380-1 is S7, ISO 4762 is S14, ISO 273 is S15 and S16.

## Sources
- S1 Misumi 8 series overview (slot 10, depth 12.5, T 20, slot drawing 5.5/7): https://uk.misumi-ec.com/pdf/fa/2014/P2_0629-0630_F40_EN.pdf
- S2 Rexroth MGE 13.2 p.2-16/2-17, 8 mm slot (30x30: Ø7.3, 16.5, 2.2, 9, M8): https://docs.rs-online.com/c75a/0900766b816ca1a7.pdf
- S3 Misumi 6 series overview (slot 8, depth 9, T 16.5, lip 2): https://uk.misumi-ec.com/pdf/fa/2014/P2_0569-0570_F40_EN.pdf
- S4 Misumi 5 series overview (slot 6, depth 6, T 12, lip 2): https://uk.misumi-ec.com/pdf/fa/2014/P2_0527-0528_F40_EN.pdf
- S5 Misumi alterations, end-tapping table (LTP/LHP): https://uk.misumi-ec.com/pdf/fa/2014/P2_0757-0758_F40_EN.pdf
- S6 Misumi HFS3-1515 drawing: https://uk.misumi-ec.com/pdf/fa/2014/P2_0741-0742_F40_EN.pdf
- S7 ISO 7380-1:2022 preview, Table 1: https://cdn.standards.iteh.ai/samples/78699/a175805085534f98983d6c8aa583a5b0/ISO-7380-1-2022.pdf
- S8 Rexroth MGE 13.2 p.2-24, 10 mm slot (Ø10, 20.1, 12.5/14.5) plus 40x40L "M12/DB17": https://docs.rs-online.com/191e/0900766b816ca1bb.pdf
- S9 Rexroth 45x45L finishing list (M12): https://nonprod.docs.rs-online.com/80ea/0900766b816ca1c9.pdf
- S10 NopSCADlib extrusions.scad (GPL-3.0): https://github.com/nophead/NopSCADlib/blob/master/vitamins/extrusions.scad
- S11 item Profile 8 40x40 light datasheet (Ø6.8, 8, 4.5, 12.25): https://docs.rs-online.com/6c2f/A700000016010640.pdf
- S12 item "Connection Processing, End Face, Thread M8x18": https://www.item24.com/en-de/threaded-insert-m8-for-cube-fastening-set-8-bright-zinc-plated-70179
- S13 Reseller disagreement on slot widths: https://www.fonnovaluminium.com/slot-width.html and https://www.maunsystem.de/en/blog/aluminium-profiles-series-sizes-guide
- S14 ISO 4762:2004 preview, Table 1: https://cdn.standards.iteh.ai/samples/34460/06335046afaf46fb8e84d91a3eda001d/ISO-4762-2004.pdf
- S15 ISO 273 chart: https://www.albanycountyfasteners.com/media/6b/b8/g0/1764944339/clearance-hole-chart.pdf ; standard page: https://www.iso.org/standard/4183.html
- S16 IS 1821:1987 (identical to ISO 273; fine = H12, medium = H13, coarse = H14): https://law.resource.org/pub/in/bis/S01/is.1821.1987.pdf
- S17 Licences: Printables API/model pages (e.g. https://www.printables.com/model/960804); mightynozzle: https://harktech.co.uk/m/thingiverse/2503622
