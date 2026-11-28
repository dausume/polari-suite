# Flush-plate sources for T-slot extrusions (2026-11-28)

The categories are (a) joining or connector plates on the faces, (b) flush end caps or end plates, (c) slot covers or infill strips, and (d) flush in-slot mounting plates.
Licences come from the Printables GraphQL `license` field (`api.printables.com/graphql/`) or from the GitHub licence API or the repo's LICENSE file.
All Printables files below download anonymously: the `getDownloadLink` mutation returns a link without a login (tested on 1327067 and 1388225).
Thingiverse sat behind a Cloudflare challenge, so no Thingiverse licence could be checked (see "Unverified").

## 1. Parametric or multi-size sources (the ones that matter)

| source | cat | licence | sizes | format | login? | parametric? | key dims (source) |
|---|---|---|---|---|---|---|---|
| [sid5432/8020parts](https://github.com/sid5432/8020parts) | a | GPL-3.0 | 8020 **40-series metric** plates 40-4328 (160×160), 40-4350 (120×80), 40-4351 (120×120); gussets 40-4332/4334/4336/4338 and 30-4336; L-brackets 40-4302/4375/4376 | OpenSCAD | no | each part has its own variable block (A..J), not one size-generic module | 40-series plate: T=6, hole Ø8.3, pitch 40, first hole 20 from edge (`plt40_4328`/`4350` params in [40-4328.scad](https://github.com/sid5432/8020parts/blob/main/40-4328.scad)). 30-4336: T=4, Ø6.81, module 30 ([30-4336.scad](https://github.com/sid5432/8020parts/blob/main/30-4336.scad)). Author's README says the values were taken from 8020 catalogue drawings. **Downloaded.** |
| [matthew-yates/openbuildsParts](https://github.com/matthew-yates/openbuildsParts) `connectors.scad` `join90deg()` | a | CC-BY-SA-4.0 (OpenBuilds attribution, [LICENSE](https://github.com/matthew-yates/openbuildsParts/blob/main/LICENSE)) | OpenBuilds V-slot 20 | OpenSCAD | no | no; dimensions are hard-coded, measured off OpenBuilds' GrabCAD models | 60×60×4 plate, Ø5.3 holes at 10/30/50 mm, so pitch 20 and edge 10 ([connectors.scad](https://github.com/matthew-yates/openbuildsParts/blob/main/connectors.scad)). **Downloaded.** |
| [palmhoej/freecad-aluframe-tools](https://github.com/palmhoej/freecad-aluframe-tools) `SplicePlates` and `EndCaps` macros | a, b | LGPL-2.1 | MISUMI series 5/6/8 (2020…100100) | FreeCAD macros; the vendor STEPs are fetched separately by `tools/fetch_misumi_parts.py` under MISUMI's terms | no (repo) | the placement logic is parametric; the plate geometry is the vendor's | Measured HPT table: HPTSS5 36×18 T2.3; HPTSS6 55×25 T3.2; HPTSS8 75×35 T3.2; HPTSSL8 155×35 (4 holes); HPTSD8 75×75 (2×2). "Hole pitch is the series module". Screw length = slot depth (6/9/12) − T ([SplicePlates.FCMacro](https://github.com/palmhoej/freecad-aluframe-tools/blob/main/Macro/Assembly__AluProfiles__SplicePlates.FCMacro)). HFC caps: 3 mm plate with pins into the core ([EndCaps.FCMacro](https://github.com/palmhoej/freecad-aluframe-tools/blob/main/Macro/Assembly__AluProfiles__EndCaps.FCMacro)). **Downloaded, not run.** |
| [adgaudio/OpenSCAD_connectors](https://github.com/adgaudio/OpenSCAD_connectors) `corner_bracket()` | a (gusset) | MIT | any size via `side_length` | OpenSCAD | no | yes | Already in `incoming/corner-refs/` (see EXTRUSION_FASTENER_TABLES.md). |
| [Printables 1327067](https://www.printables.com/model/1327067) "Aluminium extrusion end cap" | b | CC-BY-SA | 40×40 with 10 mm slot and Ø10 core | .scad + STL | no | light: `size` variable; key width 10 and pin Ø10 are hard-coded | 3 mm edge, 4 slot keys 8 deep, split pin into the core spread by a 3×20 screw ([scad](https://www.printables.com/model/1327067)). **Downloaded.** |
| [Printables 1303083](https://www.printables.com/model/1303083) / [1303076](https://www.printables.com/model/1303076) T-slot channel cover, slot 6 / slot 8 | c | CC-BY | slot 6, slot 8 | STL (20/40/60/80) + Fusion .f3d | no | the length is parametric (.f3d); slot size has one file per size | 1 mm wall throughout (page text). |
| [Printables 1836228](https://www.printables.com/model/1836228) "Fully Parametric End Cap" | b | CC0 | generic box section (25×25, 25×50 shipped) | .f3d + STL | no | yes (Fusion) | not T-slot specific; you would re-key it for slots. |
| [NopSCADlib](https://github.com/nophead/NopSCADlib) `vitamins/extrusion_brackets.scad` | not a flat plate | GPL-3.0 | E20/E40 inner and outer corner brackets; 3D corners 2020/3030/4040 | OpenSCAD | no | table-driven | Has **no flat joining plates, caps or covers**. E20_corner_bracket is 28×28×20 with M4 sliding T-nut ([file](https://github.com/nophead/NopSCADlib/blob/master/vitamins/extrusion_brackets.scad)). |

BOSL2 has no extrusion plates. The FreeCAD extrusion workbenches ([ExtrusionWB](https://github.com/FabioTavernini/ExtrusionWB), [FramingWorkbench](https://github.com/Ofir-T/FramingWorkbench)) make profiles only; FramingWorkbench's repo holds just a README.

## 2. Fixed-size permissive models (Printables; all STL unless noted; no login)

(a) Joining plates
- [149575](https://www.printables.com/model/149575) CC0: 2020 90° plate, M3 holes, derived from the OpenBuilds GrabCAD STEP.
- [125303](https://www.printables.com/model/125303) and [125304](https://www.printables.com/model/125304) CC-BY-SA: 90° L and T plates.
- [806035](https://www.printables.com/model/806035) CC-BY-SA: 2020 L, 5 holes (.3mf).
- [258803](https://www.printables.com/model/258803) CC-BY-SA: 3030 T plate, 90×90×4, M6 holes on 30 mm spacing.
- [968742](https://www.printables.com/model/968742) CC0: 1515 L, 50×50×3, M3 countersunk.
- [411672](https://www.printables.com/model/411672) CC-BY-SA: 1515 corner plate.
- [939963](https://www.printables.com/model/939963) GPL-2.0: 2020 plate set (2/3-way, L, triangular), M4 countersunk, slot keys.
- [1620376](https://www.printables.com/model/1620376) and [1600939](https://www.printables.com/model/1600939) CC0: flat connectors 20/40, M5×10 (SLDPRT + STL).
- [1533363](https://www.printables.com/model/1533363) CC-BY: 4040 plate, M8.
- [1212308](https://www.printables.com/model/1212308) CC-BY: 2020 gusset, 4×5 mm holes.
- [71423](https://www.printables.com/model/71423) CC0: 4040 right-angle plate, 5 mm walls, Ø5.3 holes for M5 drop-in nuts (STEP + SLDPRT).

(b) Flush end caps
- [437764](https://www.printables.com/model/437764) CC0: 1515 cap with an M3 screw hole into the core (STEP).
- [1388359](https://www.printables.com/model/1388359) CC-BY-SA: 3030 cap (STEP + Onshape).
- [994977](https://www.printables.com/model/994977) GPL-3.0: 8020 1515 (1.5″) cap (STEP).
- [513404](https://www.printables.com/model/513404) CC-BY: 8020 1530 cap with holes for 1/4″ flat-head screws.
- [286376](https://www.printables.com/model/286376) CC-BY-SA: 3″ 8020 cap.
- [157777](https://www.printables.com/model/157777) BSD: 2020 cap.
- [1535318](https://www.printables.com/model/1535318) BSD: 2020 cap, rounded.
- [146913](https://www.printables.com/model/146913) CC-BY: 2020 cap.
- [1476836](https://www.printables.com/model/1476836) CC-BY: 3030 cap.
- [142003](https://www.printables.com/model/142003) CC-BY: Motedis 3030 B-type cap.
- [197388](https://www.printables.com/model/197388) CC-BY: 2525 cap.
- [1098899](https://www.printables.com/model/1098899) and [1343496](https://www.printables.com/model/1343496) CC-BY: 4040 caps.
- [653473](https://www.printables.com/model/653473) and [1160907](https://www.printables.com/model/1160907) CC-BY-SA: 4040 caps.
- [427648](https://www.printables.com/model/427648) CC-BY-SA: Rexroth 3030 cap/foot.

(c) Slot covers
- [272264](https://www.printables.com/model/272264) CC-BY: 2020/2040 strip whose top sits level with the frame face, so it is truly flush.
- [1169141](https://www.printables.com/model/1169141) BSD: 2020 cover (STEP).
- [85280](https://www.printables.com/model/85280) CC-BY: 2020 flat cover.
- [361958](https://www.printables.com/model/361958) CC-BY: Misumi HFSB5-2020 cover.
- [1589516](https://www.printables.com/model/1589516) CC-BY-SA: Misumi 2020 cover.
- [538684](https://www.printables.com/model/538684) CC0: 2020 cover.
- [281044](https://www.printables.com/model/281044) CC0: RatRig 3030 cover.
- [645632](https://www.printables.com/model/645632) GPL-2.0: 4040 V-slot cover.
- [1201401](https://www.printables.com/model/1201401) CC-BY-SA: 2020 T-slot cover.

(d) Flush in-slot mounting plates
- No permissive design was found, so this is a gap.
- The nearest is [115102](https://www.printables.com/model/115102) CC0, a copy of the MISUMI HCJ5 blind-joint anti-rotation plate for 2020; its author says the PETG print failed.

## 3. Vendor hole-pattern and thickness rules (for our generator)

General rule: holes sit on the slot centreline at pitch = profile module, and the first hole is pitch/2 from the plate edge. Each line below confirms it.
- **OpenBuilds 20 V-slot:** 4 mm 6105-T5 aluminium, holes 20 mm apart, M5 low-profile screws (10 mm for the 3-hole plate) ([3-hole plate](https://openbuildspartstore.com/3-hole-joining-strip-plate/)). Edge distance 10 ([connectors.scad](https://github.com/matthew-yates/openbuildsParts/blob/main/connectors.scad)).
- **MISUMI 5 series (6 mm slot; 20/25/40):** straight plates T=2.3, L and T plates T=3.2; holes Ø5.5; M5-8 screws with M5 nuts. HPTSS5 is 36×18 with 2 holes 20 apart, which implies about 8 mm edge distance; that is our inference ([p2_555.pdf](https://my.misumi-ec.com/pdf/fa/2014/p2_555.pdf), [2019_US_2706.pdf](https://mx.misumi-ec.com/en/pdf/fa/2019/2019_US_2706.pdf)).
- **MISUMI 6 series (8 mm slot; 30/50/60):** T=3.2, HPTSS6 55×25, measured from the STEP ([SplicePlates.FCMacro](https://github.com/palmhoej/freecad-aluframe-tools/blob/main/Macro/Assembly__AluProfiles__SplicePlates.FCMacro)). I could not fetch MISUMI's own 6-series page (HTTP 403).
- **MISUMI 8 series (10 mm slot; 40/80):** holes Ø9, T=3.2, M8-15 screws with HNTT nuts. Steel (SPHC) or SUS304. A "-SET" option adds the screws and nuts ([p2_665.pdf](https://my.misumi-ec.com/pdf/fa/2014/p2_665.pdf)).
- **MISUMI 8-45 series (45/90):** Ø9, T=3.2, M8-15. The HPTTD8-45 drawing gives pitch 45 and edge 21.5. HPTSD8-50 also exists, for 50 frames ([p2_711_001.pdf](https://my.misumi-ec.com/pdf/fa/2014/p2_711_001.pdf)).
- **8020 10 series (fractional):** pitch 1.000″, edge 0.5″, hole 0.257″, T=0.188″ (part 4120 line drawing, [Steiner](https://steinerelectric.com/Catalog/80-20-T-Slotted-Framing-And-Components/Fastening-Methods/External-Fasteners/Flat-Joining-Plates/Angled-Plates/90-Degree-Angled-Plates/80-20-4120-10-S-6-HOLE-90-DEG-JOINING-PLATE-513442)).
- **8020 15 series:** pitch 1.500″, edge 0.750″, hole 0.328″, T=0.250″; 4328 is 6×6″ (4328 line drawing, [Steiner](https://steinerelectric.com/Catalog/80-20-T-Slotted-Framing-And-Components/Fastening-Methods/External-Fasteners/Flat-Joining-Plates/Angled-Plates/90-Degree-Angled-Plates/80-20-4328-15-S-12-HOLE-90-DEGREE-JOINING-PLATE-513640)). These values come from the search-engine extract of that page; the page itself would not render for me, so check them on a drawing.
- **8020 40 series (metric):** T=6, Ø8.3, pitch 40, edge 20. **8020 30 series:** T=4, Ø6.81. Both come from catalogue-derived OpenSCAD ([8020parts](https://github.com/sid5432/8020parts)).
- **item Line 8 (8 mm slot, 40 module):** Joining Plate Set 8 40×160 is steel, bright zinc-plated, with countersunk holes. It uses 4× DIN 7991 M8×16 screws and 4× T-slot nut V 8 at 25 Nm. The page does not state thickness or pitch, and its datasheet PDF redirects to a login ([item24 0.0.708.01](https://www.item24.com/en-hu/blacha-wezla-8-40-160-70801)).
- **Bosch Rexroth:** no plate pitch or thickness found. Distributor pages list only die-cast connection plates for 100×100 profiles with M16 threads ([RS 2789059](https://nz.rs-online.com/web/p/connecting-components/2789059)).

Vendor CAD terms. None of this is open source; usable for design, but no redistribution.
- **MISUMI:** STEP comes from MISUMI's CAD service under their terms; the aluframe-tools README says it ships no MISUMI data for that reason.
- **8020:** CAD through 3D ContentCentral, PartSolutions and CAD Direct ([8020.net/tools-cad](https://8020.net/tools-cad)); their terms were not checked.
- **item:** datasheets need a login (above).
- **OpenBuilds:** the exception. Its designs are CC BY-SA 4.0 (attribution wording in the [openbuildsParts LICENSE](https://github.com/matthew-yates/openbuildsParts/blob/main/LICENSE)), and its STEPs are on [GrabCAD](https://grabcad.com/openbuilds-1/models), where a login is required.

## 4. Excluded (NC, personal-use only, or no licence)

- **Printables, NC/ND:** 382730 (CC-BY-NC, the same design as Thingiverse 2503622 customizable plate bracket); 154054, 482780, 593582, 1603764, 787127 and 294185 (CC-BY-NC-SA plates); 233937 (CC-BY-NC Voron connector plate).
- **Printables, NC caps:** 1433924 (4040 parametric cap, CC-BY-NC); 665961 (8020 cap/plate, CC-BY-NC); 1702994 (8020 45-series cap, CC-BY-NC); 696850 (CC-BY-NC).
- **Printables, NC covers:** 1365393 (customizable covers 2020/2040/4040, CC-BY-NC); 84049 (customizable v-slot cover, CC-BY-NC); 118190 and 627820 (CC-BY-NC).
- **Printables, personal use:** 1637369 (Standard Digital File).
- **GitHub:** [bobnet/Joining-plates](https://github.com/bobnet/Joining-plates) has 24 OpenSCAD plates for 20/40 with no licence, so all rights are reserved.
- **Unverified:** [Thingiverse 5084087](https://www.thingiverse.com/thing:5084087) is a customizable connector reported as CC-BY by a mirror, but the Thingiverse page was blocked.

## 5. Downloads (`incoming/flush-plate-refs/`; nothing executed; SHA256SUMS in that directory)

```
ba7c539f2992509fd57304ac9449aed8889054d504f48fc4a5c2402fc4419c21  sid5432-8020parts/sid5432-8020parts-4b0b0e9.tar.gz          (commit 4b0b0e991ab7)
28371fc5926d1da9ecaa3814c040725184eb37100e3766bcd0d94fbdf6b7796b  matthew-yates-openbuildsParts/...-17abbf7.tar.gz             (commit 17abbf71892c)
6615ec1ccf8821847a7631f2a4239d37fca4e83516a26249cbab090c2cf4a001  palmhoej-freecad-aluframe-tools/...-9f21824.tar.gz           (commit 9f2182469062)
c35d225c0b994e91dc39e59f8aadd09a728a9b548315ddfc1a11513733ce82fb  printables-1327067-4040-end-cap/4040-extrusion-end-cap.scad
```
`incoming/` is not a git repository, so nothing was committed; the hashes above are the record.

Bottom line: no permissive source has one parametric flat plate across 1515…5050. The vendor rule above is regular enough to generate plates from our own system table (pitch 20/30/40/45/50, slot 6/8/10, T = 2.3–6 by series). Use 8020parts and openbuildsParts as cross-checks.
