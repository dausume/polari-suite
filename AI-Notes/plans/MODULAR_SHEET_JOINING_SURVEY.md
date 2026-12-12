# Modular sheet joining survey: cut-and-folded units into arbitrarily large structures

Date: 2026-12-10. Status: **research only, nothing ruled, nothing built.**
Serves: `PLYWOOD_PLANT_FEEDSTOCKS_PLAN.md` §7.6, D-plw-15 (modular joined sheet structures; separate material-origami and
jig-generation modules). Follows on from `METAL_FOLD_AND_MERGE_SURVEY.md` (fold lines, hand-fold limits, merge routes).

**Rules applied:**
- byproduct closure (D-mfr-9);
- a hand + jig route and a machine + jig route for every step (D-plw-12);
- geometry only from prior art or full-term expired patents (D-plw-13);
- licences must allow commercial use and derivatives (NC/ND flagged);
- jigs built the `assembly_jigs.py` way (D-plw-14).

**Labels.**
- **[D] demonstrated:** measured, tested or peer-reviewed.
- **[V] vendor:** vendor, handbook, trade, project or patent-applicant claim.
- **[I] inferred:** our reasoning, or a value from memory not fetched this session. Verify before any row holds it.

**Retrieval limits.**
- SMACNA *HVAC Duct Construction Standards*, EN 1993-1-3, AISI S100, ISO 15977–15983 and MIL-STD-889D are paywalled. Values
  attributed to them are secondary quotes [V] or [I].
- Many clinch and foldcore numbers exist only in figures and were not extracted.
- Patent status is Google Patents' assumed status, not a legal opinion.
- Licences marked "GH API" were read from the GitHub API on 2026-12-10.

**Basis rule (stricter, user via coordinator, 2026-12-10).** Every recommended geometry, joint, format or tool must
have one of three bases, with a citation:
- **(1) open licence** allowing commercial use and derivatives (cite the licence file);
- **(2) a cited patent that ran its full term** and cannot be reopened. Fee-lapsed patents do **not** count;
- **(3) public domain or prior art**, with a citation showing it.

**Only the items in §B (basis register) are recommendations.** Everything else named in this survey is context, a
capacity reference (commercial machines), or listed in §X (excluded / unverified).

---

## 0. Summary

1. **Fold-formed joints fit our rules best.**
   - These are seams (Pittsburgh, grooved, standing seam), twist and bent tabs, and clinches.
   - They add no material and leave nothing to break down, so they pass byproduct closure trivially.
   - The geometry is old prior art or full-term-expired patents:
     - Pittsburgh lock: named "known in the trade" in US 2,436,383 (1948);
     - twist tab: US 2,722,625 (1951 priority, expired for lifetime);
     - clinching: Sawdon/BTM US 4,459,735 (1980 priority, expired for lifetime in 2001).
   - Each has a hand tool and a machine. Seams: hammer, hand groover or hand seaming tongs, versus a roll former or power
     seamer. Clinch: manual punch pliers, versus a press or C-frame.
2. **Strength (best data found).**
   - Clinch: about 1–8 kN shear per point [V], with peel and pull-out much lower [D]. Fatigue is better than a spot weld
     [D].
   - Standing-seam clip pull-out: 5.25–6.34 kN [D]. A full panel failed at 5.1 kPa uplift [D].
   - 4.8 mm Al/steel blind rivet: 1.2–1.8 kN shear [V].
   - WikiHouse Skylark 18 mm plywood TIE joint: about 7–8 kN tension and shear [D].
   - **No measured tensile, fatigue or efficiency data exist for Pittsburgh, grooved or tab joints.** That is our first
     test gap.
3. **Large structures: the joints govern, not the sheet.**
   - Lattices of joined units reach the ideal scaling only when:
     - the topology is stretch-dominated (Maxwell: b − 3j + 6 ≥ 0 in 3-D; E ∝ ρ̄);
     - joints are ≥ 2× stronger than the members (Jenett 2020 [D]);
     - spans are ≥ 4 cells (89 % of continuum modulus at 4 cells versus 9 % at 1 [D]).
   - NASA ARMADAS failed at the fastener, not the strut [D].
   - Stack-up is managed by self-location (each unit registers on its neighbour) and elastic averaging, not by tighter
     cuts.
4. **Avoid patented "digital material" geometry.** Under the strict basis rule only Fuller's geodesic patent and the
   WikiHouse files below are in the register (§B). Miura-ori, the octet truss, folded-plate joints and Hexayurt still
   lack a citable basis and are in §X.
   - MIT's digital-composite and voxel patents are **live**: US 8,986,809 (to about 2033) and US 12,012,868 (to about
     2042).
   - NASA's ARMADAS robot and fastener are patent-pending.
   - Kirigami Corrugations (MIT 2023), Robofold and Stilfold have unknown or live status.
   - Usable instead (register §B): Fuller geodesic (US 2,682,235, expired 1971) and WikiHouse Skylark
     (**CC BY-SA 4.0**).
   - Candidates still lacking a cited basis (§X): Miura-ori, octet truss, folded-plate academic geometry, Wren.
   - Opendesk is **CC BY-NC, excluded.**
5. **Automation exists for all of these, but none of it is open.**
   - Pittsburgh and button-lock roll formers: 7–30 m/min, 0.45–1.3 mm.
   - Coil duct lines: up to about 23 m/min.
   - Electric standing-seam seamers: 7–14 m/min.
   - Clinch: press cells and cobot pliers.
   - **No openly licensed Pittsburgh, snap-lock or standing-seam former, and no open clinch tool, exists.** We design our
     own from expired prior art. The jigs are generated, the machines are new designs.
6. **Data formats to reuse.**
   - **FOLD** (MIT) for crease patterns and fold states. Its `prefix:` namespacing is the clean home for thickness, radius,
     line pattern and joint data.
   - **FreeCAD SheetMetal** (LGPL-2.1) for unfolding with a K-factor.
   - **Origami Simulator** (MIT) for fold simulation. Sim-FAST (CC BY 4.0 per its README) has no licence file, so it is
     in §X.
   - **boxes.py** (GPL-3.0) for plywood finger joints.
   - Excluded:
     - Tachi's tools (non-commercial);
     - belalugaX/rigid-origami (non-commercial);
     - SWOMPS (no licence);
     - MERLIN (unverified).
7. **Patent-rule finding for Dustin (see §1.2).**
   - D-plw-13 excludes US 8,377,566 as "fee-lapsed, revivable". But its anticipated full term ended 2023-09-26, which is
     now past.
   - A lapsed patent cannot be revived past its full term [I, 35 USC 154 and 41(c)].
   - The same holds for US 7,640,775 (edge joinder with dovetails and keeper, adjusted end 2021-12-29), which a strict
     reading of the rule would also exclude.
   - **Proposed D-msj-1:** a patent counts as "full-term expired" once its anticipated full-term date has passed, whatever
     the lapse reason. This would admit both. Not applied here until ruled.
   - **The strict rule also reaches D-plw-13's allowed list.** Of the eight Durney patents D-plw-13 allows, only
     **US 6,481,259** is "Expired – Lifetime" on Google Patents. The other seven are "Expired – Fee Related", though all
     their full-term dates (2020–2021) have passed: 6,877,349; 7,032,426; 7,152,449; 7,152,450; 7,263,869; 7,374,810;
     8,505,258 (fold survey §A.1).
     - Under the strict wording they need D-msj-1 before they count.
     - Until then §B carries only US 6,481,259 and plain slot rows.

---

## B. Basis register: the only recommended items

Patent rows: legal status from Google Patents, rechecked 2026-12-10 unless marked otherwise. Google's status is an
assumption, not a legal conclusion. Confirm once at USPTO before commercial use.

Licence rows: licence file read via the GitHub API on 2026-12-10 unless marked otherwise.

| # | item | basis | citation |
|---|---|---|---|
| B1 | **Pittsburgh lock** seam, and closed folded box sections with Pittsburgh corners | (2) + (3) | US 2,436,383, "Method and apparatus for bending sheet material", filed 1946-05-27, granted 1948-02-24, **Expired – Lifetime**. The text says "the Pittsburgh lock is shown formed in Figure 9", i.e. a named trade joint by 1946 (prior art). https://patents.google.com/patent/US2436383 |
| B2 | **Grooved seam** (pipe / flat lock), hand groover and hammer route | (3) | US Navy tinsmith training manual (a US government work, so public domain). Layout figure 12-30. https://enginemechanics.tpub.com/14119/Figure-12-30-Layout-Of-Pittsburgh-Lock-Seam-369.html |
| B3 | **Standing seam**, single and double lock | (3) | Copper Development Association, *Copper in Architecture* handbook: joints and seams detail, a long-published trade practice. https://copper.org/applications/architecture/arch_dhb/arch-details/basic_details/joints_and_seams2.php. [I] The citation shows publication, not age. Ancient sheet-roofing practice is not separately cited. |
| B4 | **Snap-lock (button punch)** seam | (3) | *Machinery's Handbook* 31st ed., duct seam section (a published handbook). https://online.flippingbook.com/view/954192180/1609. Machine improvements may be patented. Copy only the seam profile. |
| B5 | **Tab-and-slot** and **twist tab** | (2) | US 2,722,625, "Tab fastening device", filed 1951-05-25, granted 1955-11-01, **Expired – Lifetime** (end 1972-11-01). https://patents.google.com/patent/US2722625A/en. Plain tab-through-slot is disclosed there as its base. |
| B6 | **Lanced slit / strap fold lines** (Durney) | (2) | US 6,481,259 B1, priority 2000-08-17, **Expired – Lifetime** 2020-08-17 (fold survey §A.1). https://patents.google.com/patent/US6481259B1/en |
| B7 | **Round clinch** (lance-free draw + lateral extrusion), punch/die | (2) | US 4,459,735, "Joining sheet metal", priority 1980-09-08, granted 1984-07-17, **Expired – Lifetime** (end 2001-07-17). https://patents.google.com/patent/US4459735A/en |
| B8 | **Geodesic dome** from panels | (2) | US 2,682,235, Fuller, "Building construction", filed 1951-12-12, granted 1954-06-29, **Expired – Lifetime** (end 1971-06-29). https://patents.google.com/patent/US2682235A/en |
| B9 | **WikiHouse Skylark** blocks and TIE / bowtie plywood joints | (1) CC BY-SA 4.0 | Licence statement on the Skylark 250 drawing: https://uploads-ssl.webflow.com/612569c3243035968aaf61f1/6204332d1d9faa7d3dab8e30_SKYLARK250_WALL-XL.pdf; design guide https://www.wikihouse.cc/guides/design. Share-alike: derived blocks must stay CC BY-SA |
| B10 | **Finger / box joints**, generated | (1) GPL-3.0 | boxes.py: https://github.com/florianfesti/boxes/blob/master/LICENSE.txt. Run as an external engine; its outputs are our parts |
| B11 | **FOLD** file format and reference code | (1) MIT | https://github.com/edemaine/fold/blob/main/LICENSE (spec v1.2: `doc/spec.md`) |
| B12 | **FreeCAD SheetMetal** workbench (unfold, K-factor; DXF flat-pattern export through FreeCAD) | (1) LGPL-2.1 | https://github.com/shaise/FreeCAD_SheetMetal/blob/master/LICENSE |
| B13 | **Origami Simulator** | (1) MIT | https://github.com/amandaghassaei/OrigamiSimulator/blob/main/LICENSE |
| B14 | **ORIPA**, **Rabbit Ear** (crease-pattern editing and folding) | (1) GPL-3.0 | https://github.com/oripa/oripa/blob/master/LICENSE ; https://github.com/rabbit-ear/rabbit-ear/blob/main/license |
| B15 | **CircuitousRoot SBA** hand folder (toy scale) | (1) CC BY-SA 4.0 | footer licence on https://circuitousroot.com/artifice/sheet-metal/tools/sba/index.html. The page also links a 3.0 URL; both allow commercial use and derivatives |
| B16 | **calebbahne/press-brake** (immature) | (1) Apache-2.0 | https://github.com/calebbahne/press-brake/blob/main/LICENSE |
| B17 | **Open Source Ecology** designs, as a source to search | (1) CC BY-SA 4.0 / CERN-OHL-S-2.0 | https://wiki.opensourceecology.org/wiki/OSE_License_for_Distributive_Economics |
| B18 | **Kerf-bent plywood** (living hinge, straight parallel kerfs) | (3) | Published and tested in Condoroţeanu et al. 2022, *Appl. Sci.* 12:4303 (article CC BY 4.0). https://www.mdpi.com/2076-3417/12/9/4303. [I] The publication shows the pattern is public. Kerfing for bent wood is old practice, but no older source is cited. |

**Notes on the register.**
- **Our own designs** are built on the bases above:
  - fold-clamp-leaf, seam-close roll pass sets, screw C-frame clinch jig, tab-locator, merge-compression;
  - the open Pittsburgh / grooved-seam roll former.
  Each cites the B-row it implements.
- **Commercial machines and hand tools** (Lockformer, Malco, Eckold, ESE, …) appear only as capacity references. They
  are not recommended bases.
- **Standard bought fasteners** (blind rivets ISO 15977–15983, bolts) are bought, not designed. Their form is set by
  published ISO standards (prior art). [I] The standard texts were not fetched, so the rivet and bolt forms are **not**
  in the register as geometry to reproduce.
- **Design theory** is cited science, not geometry or tools, and is outside the basis rule [I]: Gibson–Ashby, Maxwell's
  rule, RSS stack-up, elastic averaging.

## X. Excluded or unverified (not recommended until a basis is cited)

| item | why |
|---|---|
| Durney / Industrial Origami patents with "Expired – Fee Related" status: 6,877,349; 7,032,426; 7,152,449; 7,152,450; 7,263,869; 7,374,810; 7,534,501; 7,640,775 (edge joinder / keeper); 8,377,566; 8,505,258 | fee-lapsed. Full-term dates are past, but they do not meet the strict wording. **Pending D-msj-1** |
| US 2006/0277965 A1 J-section joinder tab (abandoned application) and continuation US 2011/0031244 | abandoned applications may be revived by petition [I]. Not "cannot be reopened" |
| About 30 further continuations of US 6,877,349; Stilfold curved folds | unchecked / live |
| Drive slip, S-cleat, **TDC/TDF** flanges | geometry not retrieved (SMACNA paywalled); TDC/TDF systems have had patents, status unchecked |
| **Miura-ori** folded cores | 1970 origin cited only via Wikipedia; needs Miura's primary publication. Derivative patents unchecked |
| **Octet truss** | no primary citation fetched (Bell 1907 / Fuller patents to check) |
| Zipper-coupled origami tubes (Filipov, Tachi, Paulino 2015) | patent status unchecked |
| Folded-plate integral timber joints (EPFL IBOIS, Robeller & Weinand) | academic papers; no patent search done |
| **Hexayurt** | no licence file; "free hardware" claim only. The 2002 publication date is cited via Wikipedia only |
| WikiHouse **Wren** | MPL-2.0 is stated inside the Grasshopper file, per the research; the GitHub repo has **no licence file** (API 404) |
| WikiHouse Swift; Opendesk (**CC BY-NC**, excluded outright); AtFAB | unverified / NC |
| **Sim-FAST** | CC BY 4.0 stated in the README only; **no licence file** (API 404) |
| SWOMPS (no licence); MERLIN (unverified); Tachi's Freeform Origami / Origamizer / Rigid Origami Simulator (**non-commercial**); belalugaX/rigid-origami (**non-commercial**) | excluded |
| Digital-material voxels: US 8,986,809 (to about 2033), US 12,012,868 (to about 2042), and the MIT family; NASA ARMADAS robot and fastener (patent-pending); Kirigami Corrugations (status unknown); Robofold (live: US 12,115,681, US 12,290,934) | live or unknown patents |
| Zome nodes: US 6,840,699 (fee-lapsed), US 5,452,983 (unchecked) | fee-lapsed or unchecked |
| Self-pierce rivets | modern patents, unchecked |
| TOX and Eckold clinch originals; later TOX tool patents (US 8,650,730, US 10,328,481) | numbers or status unverified. Use B7 geometry only |
| US 4,723,432 tab-twisting tool | expiry type unchecked |
| OpenStructures, grid beam, OpenBeam, MakerBeam | per-part licence or patent unverified |
| OHO plate rolling machine (CERN-OHL 1.2) | from a search snippet only; page not opened |
| STEP AP242 kinematics recommended practice; JT | standard or RP documents; reuse terms not checked |
| Kirigami solvers (garyptchoi, Apache-2.0; StructuresComp, GPL-3.0; phanakata, BSD-3) | licences reported by a research agent, not re-read here. Likely fine; recheck before use |

---

## 1. Joints

### 1.1 Seams (fold-formed, no added material)

| seam | geometry vs t | range | strength / sealing | hand route | machine route | standards |
|---|---|---|---|---|---|---|
| **Pittsburgh lock** (longitudinal duct corner) | Pocket edge allowance = 2W + 3/16 in (4.8 mm); flanged edge W − 1/16 in (W = lock width). A 1/4 in lock uses 11/16 in (17.5 mm) [V]. Pocket depth 5/16 in (7.9 mm) or 5/8 in (15.9 mm) [V]. Edge use about 1 in (25 mm) at 26–20 ga, 1⅛ in (29 mm) at 18 ga, 1⅜ in (35 mm) at 16 ga [V] | 0.45–1.6 mm galvanised or mild steel (16–26 ga) [V] | Pressure rating disputed in secondary sources: "≤ 10 in w.g." against SMACNA listings of 4–20 in w.g. (1–5 kPa) [V]. Longitudinal-seam leakage is low compared with transverse joints (SMACNA 2005 as quoted) [V]. **No tensile or fatigue data found** | Layout + hand brake for the pocket; close the flange by hammer or hand seamer | Pittsburgh roll former. Lockformer 20: 7.6 m/min; Super Speed: 22.9 m/min; 14–16 ga models about 10.7 m/min [V] | SMACNA HVAC DCS (paywalled); leakage test ANSI/SMACNA 016-2012 |
| **Snap-lock (button punch)** | Pocket ≥ 5/8 in (15.9 mm) for 20–26 ga [V] | 0.45–0.9 mm steel. **Not for Al or soft metals** (Machinery's Handbook 31 summary) [V] | ≤ 4 in w.g. (1 kPa) with end screws; residential ≤ 2 in w.g. [V]. Can be caulked | Malco SL1R snap-lock punch: Al 0.89 / Cu 0.58 / stainless 0.46 / mild steel 0.61 mm [V] | Button-lock roll former, 18–30 m/min (Lockformer, Tin Knocker TK-20, Flagler) [V] | SMACNA |
| **Grooved seam** (pipe lock / flat lock) | Total allowance 3W, split across the two edges. Groover about 1/16 in (1.6 mm) wider than W; groovers 3/32–5/16 in (2.4–7.9 mm) [V] | Any ductile sheet [I] | **No strength data found.** Sealed by solder or sealant only [I] | Hand groover + hammer (classic tinsmith route) | Lock-seam roll former or a closing roller [I] | Navy tinsmith manual (tpub), DT wiki [V] |
| **Standing seam, single or double lock** | Seam ≥ 1 in (25 mm) high with a 1/2 in (13 mm) lock (CDA copper) [V]. Market seams 25–60 mm [V] | Cu, Zn, Al, steel 0.5–1.0 mm [I] | Sheds water, not pressure-tight. Minimum slope 1 in/ft (8 %) without snow, 3 in/ft (25 %) with snow (CDA; editions conflict) [V]. **Ji et al. 2022 [D]:** 0.7 mm galvanised panel failed at **5.10 kPa** (ASTM E1592 mean). Clip pull-out **5.25 kN** at 10 mm/min, **6.30 kN** at 500 mm/min, **6.34 kN** with wind clips (+20.8 %) | Hand seaming tongs (Klein, Malco, Hilmor), two-stage for double lock | Electric seamers: ESE K9 about 9 m/min; Schlebach 8.5–14 m/min; WUKO Sprinter 7/12 m/min [V]. Portable panel roll formers | ASTM E1592-25; UL 580 (class 90 = +48.5 / −56.5 psf, about 2.3 / 2.7 kPa); FM 4471 (rating ÷ 2 = allowable) |
| **Drive slip / S-cleat; TDC/TDF flanges** (transverse duct joints) | Geometry is in SMACNA tables. **Not retrieved** | — | Transverse joints are the main duct leakage path. SMACNA seal class A (all joints and seams, ≥ 4 in w.g.) / B / C. Rough leakage A 2–5 %, B 3–10 %, C 5–20 %, unsealed 10–40 % [V] | Hand brake; slips driven by hammer | Coil line: level → bead → notch → shear → fold; TDF roll-formed in-line; corners by Cornermatic [V] | SMACNA |

- **[I] Structural reading.**
  - A Pittsburgh-closed rectangle is a folded box beam. Four Pittsburgh corners make a closed torsion-stiff section from
    flat blanks.
  - A grooved seam joins two sheets edge to edge in-plane, for growing a skin.
  - A standing seam is a joint that is also a stiffening rib.
- **Sealing without added sealant is unproven.** Every pressure rating relies on mastic, tape or solder at some joints.
  Byproduct-wise, prefer a natural or breakable sealant (e.g. a bio-wax or a rosin blend, arc plw) [I].

### 1.2 Tab-and-slot, twist tabs, Industrial Origami joinery: geometry and patent status

| item | geometry | patent / basis | usable? |
|---|---|---|---|
| Plain tab-and-slot (self-fixturing) | Slot width = tab width + 2 × cut tolerance. Slot length = t + thickness tolerance. Start at 0.13 mm per side; slip fit +0.25 mm. Tabs ≥ 2t or 3.2 mm wide, ≤ 5× width long (SendCutSend, Protolabs) [V] | prior art | **yes** |
| **Twist tab** (Sylvania) | Tab through an obovate slot with widened ends; diagonal corner "wings" clamp when the tab is twisted. No dimensions in the patent | US 2,722,625, priority 1951-05-25, **expired lifetime 1972** | **yes** |
| Twist-tab PCB mount (Motorola) | as above, chassis + PCB | US 4,076,165, priority 1976, expired lifetime 1995 | yes |
| Tab-twisting tool | hand tool | US 4,723,432 (1987), expiry type not checked | verify |
| Slit/strap precision bending (Durney) | the fold lines, not a lock | US 6,481,259, **expired lifetime 2020-08-17** | yes (D-plw-13) |
| **J-section joinder tab + ramped snap** (Industrial Origami) | a J-tab forms a slot; a registration flange enters and a ramped protrusion snaps into the aperture | US 2006/0277965 A1, **abandoned 2010, never granted** (continuation US 2011/0031244 also abandoned) | **excluded (§X).** An abandoned application can in principle be revived by petition (37 CFR 1.137) [I], so it does not meet the "cannot be reopened" test |
| Edge joinder: dovetails, retention folds, keeper | interlocking dovetails plus a keeper | US 7,640,775, fee-lapsed, adjusted full term ended **2021-12-29** | excluded by the D-plw-13 wording; **D-msj-1 would admit it** |
| Tab/slot interference locking in folded structures | described in the spec | US 7,534,501 (fee-lapsed, term end 2020-08-17); US 8,377,566 (fee-lapsed, term end 2023-09-26) | as above |
| Stilfold curved folds | — | live 2023 patent | **no** |
| About 30 continuations of US 6,877,349; 212 Ind Origami applications | — | not checked one by one | treat as unknown; use only the geometry listed above |

- **No measured strength exists for bent or twisted tabs** [gap]. [I] The capacity of a tab in shear is roughly
  min(tab net section × τ, slot-edge bearing). A twisted tab resists pull-out by wing bearing only. Test before relying
  on it.
- **[I] Role:**
  - tabs are first **locators** (they fix stack-up and make the jig only press or close);
  - second, **light retainers** before a seam, clinch or rivet carries the load.

### 1.3 Clinching (press-joining, no added material)

- **Patents (geometry basis).**
  - Sawdon/BTM US 4,459,735 (lance-free draw plus lateral extrusion; the basis of Tog-L-Loc). Priority 1980-09-08,
    **expired lifetime 2001**. Its cited art (US 2,619,855 of 1952, US 2,924,312 of 1960, US 3,579,809 of 1971) is all
    expired.
  - The original TOX (1986) and Eckold (EP 0330061, 1989) filings would be past 20 years, but their numbers and expiry
    type were not identified.
  - Later TOX tool patents (US 8,650,730, US 10,328,481) may be live.
  - **Use only the basic round-dot punch/die geometry of US 4,459,735 and its expired art.**

| data | value | label |
|---|---|---|
| Böllhoff/Attexor RIVCLINCH range | stack 1–6 mm; die Ø 3–8 mm; **shear 1–8 kN per point**; joining force 25–75 kN; round non-cutting joint "water and gas tight"; Al, Cu, mild steel, stainless ≤ 500 MPa | [V] |
| 1.5 mm AA5052 on 1.0 mm DP980 (Al–steel) | shear 2.84–3.15 kN, peel 1.08–1.12 kN (Al tears) | [D] Fu et al. 2024, *Metals* 14:767 |
| 0.8 mm 5754 + 0.9 mm 6082-T6, clinch-rivet | lap shear 1.06–2.02 kN | [D] Mucha et al. 2021, PMC8197889 |
| 2 mm Al 1060 | 60 → 90 kN force: shear +91 %; no interlock at ≤ 50 kN | [D] Chen et al. 2017, PMC5578253 |
| 1 mm steel, Cu, brass CuZn37 | shear ranks steel > Cu > brass; +epoxy 3–6× | [D] Balawender et al. 2011 (values in figures only) |
| fatigue | lower static strength than a spot weld but a **higher fatigue limit**, no degradation | [D] SAE 1999-01-0368; A5052 J-STAGE |
| pull-out / peel | much lower than shear | [D] Breda/Coppieters, KU Leuven |
| 6082-T6 (and by analogy 6061-T6) | cracks at the clinch bottom, which limits strength. **Clinch 6061 in O/T4, age afterwards** (as in the fold survey) | [D] 6082 / [I] 6061 |

- **Hand route:**
  - Eckold HZ 52 manual punch pliers: 1.0 mm steel / 1.5 mm Al [V].
  - Malco-type hand "button punch" crimpers for duct.
  - A lever or screw C-frame jig with a printed or machined punch/die is our open design [I].
- **Machine route:**
  - Pneumatic pliers (25–50 kN): 2.5–4.5 mm mild steel stack [V].
  - Battery handheld (BTM): 2 mm mild steel [V].
  - TRUMPF TF 350: 3.5 mm [V].
  - Press C-frame; robot cell (BTM: 34 joints over 6 sheets with a Kistler-monitored press) [V].
  - The reaction force loads the arm, so a small cobot is marginal [I].
- **[I] Hand-force check.**
  - 25 kN through a screw press: a 12 mm × 1.75 mm thread with a 300 mm handle at about 20 % efficiency gives
    F_hand ≈ 25,000 × 1.75 / (2π × 300 × 0.2) ≈ 116 N.
  - That is within the 200 N D-plw-12 limit. A hand-screw clinch jig is feasible up to about 1 mm steel stacks.
  - Set the needed force per material × stack, from the 60–90 kN 2 mm Al data, by measurement.
- **Byproducts:** none. **Dissimilar metals:** mechanically fine (Al–steel demonstrated). Galvanic risk is in §1.6.

### 1.4 Fallback fasteners (added material; same-metal choice keeps them recyclable)

| fastener | value | label / source |
|---|---|---|
| 4.8 mm Al/steel break-mandrel blind rivet | shear 1.2–1.8 kN, tension 1.7–2.7 kN | [V] Würth ISO 15977; GESIPA (tested to ISO 14589) |
| 4.8 mm Al blind rivet ISO 15981 | about 1.16 kN shear | [V] McMaster |
| 4.8 mm stainless blind rivet ISO 15983 | about 3.78 kN shear | [V] McMaster |
| Self-pierce rivet | no kN table found; put the stronger sheet on top for Al/steel | [D] Ioannou thesis |
| Design rules | EN 1993-1-3 §8 covers blind rivets in 0.45–4 mm sheet, edge distance ≥ 1.5 d₀ [D, CFM 2019]. Bearing α = 3.6√(t/d) ≤ 2.1 [I, from memory]. AISI S100 J (screws, bolts); rivets and clinches go by test (K) [I] | — |

- **Hand route:** pop-rivet gun, solid rivet + bucking bar, spanner.
- **Machine route:** pneumatic rivet tool, robot rivet or screw end-effector.
- **Policy [I]:** use fasteners for (a) separable nodes of large structures (bolted nodes allow disassembly and reuse),
  and (b) joints where no fold-formed joint meets the load. Choose the rivet metal = the sheet metal where possible
  (§1.6).

### 1.5 Plywood joints (3–18 mm)

| joint | data | label |
|---|---|---|
| **WikiHouse Skylark TIE joint**, 18 mm radiata | tension **7.08 ± 0.72 kN**, shear **7.90 ± 0.63 kN** (standard panel, n = 4). Weather-resistant 7.67 / 7.78 kN; fire-retardant 6.47 / 8.21 kN, **brittle**. 2–3 mm initial seating slop | [D] Sandoval et al. 2025, *Materials* 18:4738 |
| jigsaw joint | plywood **9.28 kN**, OSB 10.29 kN, in tension; plywood delaminates | [D] Goudie 2023 thesis |
| finger joint in tension | fails by delamination at the contact; no kN on the page | [D] Granello 2023 (WikiHouse research) |
| interlocking CNC shear wall | the model matched only with a joint-tolerance correction factor | [D?] engrXiv 2266 (peer review unconfirmed) |
| **kerf living hinge**, 8 mm 5-ply poplar, 6–10 mm pitch | MOR 39.5 → **3.3–9.2 MPa (−77 to −92 %)**; denser kerfs give a smaller radius and lower stiffness | [D] Condoroţeanu et al. 2022, *Appl. Sci.* 12:4303 |
| kerf patterns, birch (56 patterns) | kerf geometry matters more than thickness; no minimum-radius formula | [D] MDPI *Appl. Sci.* 16:3897 (2026) |
| dovetail, dog-bone fillet, box joint | **no measured kN found** | gap |

- **Licences.**
  - Skylark files: **CC BY-SA 4.0** (B9). Wren: MPL 2.0 claimed, but no licence file (§X). Swift: unverified.
  - boxes.py finger-joint generator: **GPL-3.0**.
  - Opendesk: **CC BY-NC, excluded**. AtFAB: unverified.
- **Hand route:** mallet-driven friction fit, with the jig only to square the parts.
- **Machine route:** the CNC router or CO2 laser already cuts the joint. Assembly by press or robot is §3.
- **Closure:** friction joints need no glue. Byproducts are wood offcuts (compostable) and laser char [I].

### 1.6 Galvanic corrosion at dissimilar-metal joints

- **MIL-STD-889D** replaced the potential-difference rule with a galvanic-current corrosion-rate matrix. Category 0
  (< 0.009 mil/yr, about 0.23 µm/yr) is compatible; categories 1–6 are not [D/V, NATO STO MP-AVT-373]. The full matrix
  was not retrieved.
- **Industry anodic-index rule:**
  - ≤ 0.15 V difference in harsh environments;
  - ≤ 0.25 V in normal ones (Carr Lane; NAVAIR uses ≤ 250 mV) [V];
  - ≤ 0.50 V in controlled environments (Engineers Edge, not confirmed).
- Typical indices [I, to verify]: Cu ≈ 0.35 V, brass ≈ 0.40 V, carbon steel ≈ 0.85 V, wrought Al ≈ 0.90–0.95 V,
  Zn ≈ 1.25 V. **Cu/brass with Al or steel fails even the normal limit.**
- **Rules for the model [I]:**
  - each joint instance checks its two sheets plus its fastener against the environment class;
  - a failing pair needs an isolation layer (a closure-passing one, e.g. a natural-rubber or wax tape), a same-metal
    fastener, or a different joint;
  - large anode / small cathode is acceptable; the reverse is not.

### 1.7 Recommended joint set per material (proposal) [I]

| material, t | primary joints | fallback | notes |
|---|---|---|---|
| mild steel 0.4–1.6 mm | Pittsburgh, grooved seam, double standing seam, round clinch, twist tab | blind rivet (steel), bolt | carbon-steel sheet needs a coating or oil. Galvanised is forbidden on lasers (zinc fume); shear-cut galvanised might be allowed, to rule |
| stainless 0.2–1.0 mm | grooved seam, standing seam, clinch (≤ 500 MPa), twist tab | stainless rivet | snap-lock fine; hand-force limit about 1.5 mm/300 mm fold |
| Al 1xxx/3xxx/5xxx, 6061-O/T4, 0.2–2 mm | grooved and standing seams, clinch in O/T4 then age | Al rivet | **not snap-lock** (soft); no clinch in T6 |
| copper, brass 0.2–1.0 mm | standing seam (copper-roofing practice), grooved seam, clinch (steel > Cu > brass) | Cu or brass rivet | isolate from Al and steel |
| plywood 3–18 mm | Skylark-style TIE / bowtie, finger, jigsaw, slot-together; kerf hinge only for non-structural bends | bolts, timber pegs | count 2–3 mm seating slop per joint in stack-up |

---

## 2. Scaling to large shapes

### 2.1 Structural systems from small folded units

| system | how units combine | basis / licence | fit [I] |
|---|---|---|---|
| **Folded box beam** | 1–2 blanks folded into a closed section with Pittsburgh or grooved corner seams (duct practice) | (B1) | the default member; torsionally stiff. End joints: grooved seam or clinch, since TDF is in §X |
| Cold-formed folded-flange channels | extra folds in the flange | Bath: up to **+57 %** bending capacity at equal material [D] | member design rule |
| **Triangulated truss / space frame** | box-beam struts plus folded or bolted nodes | **§X:** no cited basis yet | node design waits for a basis; the theory still applies |
| **Geodesic dome from panels** | flat triangular or folded panels seamed or bolted at the edges | Fuller US 2,682,235 **expired about 1971**; Bauersfeld 1925 earlier [D] | arbitrary size; each panel is a jig-cut unit. **Zome** US 6,840,699 is fee-lapsed, US 5,452,983 unchecked: avoid Zome nodes |
| **Hexayurt** | 4×8 ft (1.22 × 2.44 m) panels, no cutting waste | published 2002; "free hardware", no formal licence [V] | **§X** (no licence file) |
| **Monocoque / stressed skin** | grooved-seam skin on folded ribs | prior art (aircraft, duct) | for shells; buckling governs |
| **Folded-plate architecture** | flat plates at angles; integral through-tenon and dovetail joints for LVL/CLT | EPFL IBOIS: Buri & Weinand; Robeller & Weinand [D] | **§X:** no patent search yet |
| **Miura-ori folded cores / sandwich** | one sheet folded to a core, skins joined by seam or clinch | Miura 1970 publication [D]; patent check incomplete. Heimbs foldcores [D]; 0.3 mm Al Miura core tested (Swinburne) [D] | **§X:** needs Miura's primary citation. Honeycomb still wins in compression at large deformation [D] |
| **Zipper-coupled origami tubes** | paired Miura tubes | Filipov, Tachi, Paulino, PNAS 2015 (academic; patent not checked) [D]: about **100× stiffer** than single tubes | deployable members |
| Kirigami Corrugations | modified Miura, bolted or riveted to plates | MIT 2023 [D]; up to 2× truss-lattice strength; **patent status unknown, hold** | reference only |
| Digital-material voxels (cuboct) | clip or bolt faces into voxels | **live MIT patents**, ARMADAS patent-pending | **excluded**; use their measured scaling only |
| WikiHouse Skylark | CNC plywood blocks with TIE / bowtie joints | **CC BY-SA 4.0** | **B9**; share-alike |
| Open Source Ecology | — | CC BY-SA 4.0 / CERN-OHL-S-2.0 | no sheet building system found |
| OpenStructures (4×4 cm grid), grid beam, OpenBeam, MakerBeam | modular grids | licences per part unverified; grid beam from Ken Isaacs 1950s, no patent found | grid ideas usable as prior art [I]; check before taking files |

### 2.2 How stiffness and strength scale

- **Gibson–Ashby:**
  - stretch-dominated lattices: E ∝ ρ̄, σ ∝ ρ̄;
  - bending-dominated: E ∝ ρ̄², σ ∝ ρ̄^1.5;
  - Maxwell in 3-D: b − 3j + 6 ≥ 0. Octet truss (Z = 12) is stretch-dominated.
  - Source: Deshpande, Fleck & Ashby 2001 [D].
- **Measured exponents:** about 1.0 for rigid cuboct, 1.7–1.95 for compliant lattices (Jenett et al. 2020, *Sci. Adv.*
  eabc9943) [D].
- **Size effect:** 9 / 56 / 73 / 89 % of the continuum modulus at 1 / 2 / 3 / 4 cells across [D]. Members of fewer than
  about 4 cells behave as structures, not materials.
- **The joints set the knock-down.**
  - Cheung & Gershenfeld 2013 (clip-together CFRP): E = 12.3 MPa at 7.2 mg/cm³ [D].
  - ARMADAS bolted voxels: 1.11 MPa at 10.3 mg/cm³, failing at the fastener [D].
  - Reversible joints cost about 10× specific stiffness [I from the two].
- **Design rules [I]:**
  - joint strength ≥ 2× the member (Jenett: joints 2×, fasteners 4× [D]);
  - joint stiffness counted in the member model (the CNC-plywood shear-wall study needed a joint-tolerance factor [D]);
  - stretch-dominated topology;
  - ≥ 4 cells per span.
- **Folded members:** closed folded box sections behave like conventional thin-walled steel in compression (Shi et al.
  2017, JCSR 138) [D]. Slotted fold lines lose capacity roughly in proportion to the area removed (fold survey §A.4)
  [D]. **Put slotted fold lines where a seam, clinch or merge restores the section**, not in a main load path.

### 2.3 Tolerance stack-up over many units

- **Worst case:** e_N = Σ eᵢ, linear in N. **RSS:** e_N = √N · e [I, standard tolerancing].
  - Example [I]: 20 units at ±0.25 mm per joint (SendCutSend bend-to-edge ±0.38 mm per bend [V]) gives ±5 mm worst case,
    ±1.1 mm RSS.
  - Plywood Skylark seating slop of 2–3 mm per joint [D] makes 40–60 mm worst case over 20 joints, unless the joints
    are preloaded.
- **Avoid accumulation by design:**
  - **self-location:** each unit registers on its neighbour's feature (tab, seam pocket), so errors do not add.
    ARMADAS alignment features absorb ±17.8 mm in-plane / 13.4 mm out-of-plane placement error [D];
  - **elastic averaging** (Slocum; Willoughby): many over-constrained compliant contacts average random errors [D]. The
    common "√N" figure for this is unverified;
  - **closing members** measured and cut to fit in a ring or dome (a closure gap row);
  - **grid datum:** a periodic lattice whose node positions come from the grid, not from the chain of parts.
- **Model consequence:** each joint type carries a per-joint error (mean, spread, kind: random or systematic). Each
  assembly graph carries an error budget along its longest chain and at each closed loop (§4a).

### 2.4 Galvanic and environmental checks at scale

- As §1.6, evaluated per joint edge in the assembly graph.
- **A whole structure of one metal family is the default** [I]. Mixing metals needs an isolating joint type.

---

## 3. Automation

| step | commercial (vendor numbers) | open state | our route [I] |
|---|---|---|---|
| Pittsburgh / button-lock forming | roll formers 7.6–30.5 m/min, 0.45–1.6 mm (Lockformer, Flagler, Tin Knocker, GMC) [V] | **none open.** Pittsburgh lock is prior art (US 2,436,383, 1948) | design an open roll former: a pass series of printed or machined rolls on a stepper-driven frame. Start as a hand-cranked version (hand route) |
| Coil duct line (level, bead, notch, shear, fold, TDF) | Iowa Precision about 23 m/min; Vicon about 21 m/min; Comifo 0–18 m/min ≤ 1.2 mm; Engel about 1 duct / 20 s [V] | none | long term only. Our first route is laser- or CNC-cut blanks plus fold jigs |
| Spiral duct | Lockformer Tubeformer 84–104 m/min; generic 1–60 m/min, 0.4–1.2 mm [V] | none | not needed for structures |
| Standing-seam closing | ESE K9 about 9 m/min; Schlebach 8.5–14 m/min; WUKO 7/12 m/min [V]; hand tongs | none | hand tongs jig (two-stage) → a motorised seamer cart riding the seam (same roll pass set) |
| Folding | Salvagnini P4 panel benders (about 2–3 mm), Bystronic robot cells [V]; Robofold (live patents) | CircuitousRoot SBA folder **CC BY-SA 4.0** (B15; 76 mm, toy scale); calebbahne/press-brake **Apache-2.0** (B16; immature) | our `fold-clamp-leaf` jig (D-plw-14) with hand and motor variants |
| Clinching | presses, pneumatic pliers, cobot pliers (BTM HHP-R), robot cells [V] | **none open.** Sawdon geometry expired | screw C-frame clinch jig (hand), then a press frame on the same punch/die (machine) |
| Unit assembly | ARMADAS 256 voxels in 4.2 days (patent-pending) [D]; ETH DFAB robots placed 487 beams, humans bolted [V] | BILL-E / SOLL-E papers (MIT/NASA; patents) | Cartesian or gantry placement onto a grid datum with self-locating tabs; robot closes seams or clinches. Later arc |

- **[I] Key observation:** every automated joint above is a **roll pass sequence or a punch/die pair**. Both are
  parametric geometry generated from the joint type's rules. These are exactly the outputs the jig-generation module
  should produce, as a hand jig first and the same tooling in a powered frame second.

---

## 4. Proposed data structures

**Conventions follow Polari:**
- `treeObject` rows with named primary keys, JSON fields as `*_json`, references by name (`*_ref`), `is_prior`,
  `provenance_id`, `notes`;
- physics as EquationDefinition rows (part-math-models rule);
- geometry as MathShapeDefinition rows;
- new property names registered in `material_vocabulary.py`;
- classes prefixed per the mech-prefix rule (`Origami…`, `Jig…`).

**Reused, not duplicated:**
- `composition.InterfaceDefinition`: retention. Proposed new `RETENTION_SCHEMES` values: `seam`, `clinch`, `tab-lock`.
  Existing `press` and `groove` are too vague.
- `mech.MechJoint`: kinematics.
- `mech.ManufacturingCapability` / `ManufacturingLimit`: machine limits.
- `mathshapes.MathShapeDefinition`: geometry.
- `mech.MechAssemblyOperation`: steps and proofs.
- `pspp.MaterialProcessDefinition`: processes.

### 4a. Module `material_origami` (generic, sheet metal + plywood)

| class | key fields | notes |
|---|---|---|
| `OrigamiSheet` | name, material_ref, temper, thickness_mm, grain_dir_json, outline_shape_ref (MathShape), cut_route_refs_json (ManufacturingCapability), fold_json (FOLD frame, `polari:` namespace) | one blank. Thickness bounded by the D-plw-10 limit rows |
| `OrigamiLinePattern` | name, kind (`plain` / `slot-row` / `lanced-strap` / `perforated` / `kerf-hinge` / `groove`), params_json (**in multiples of t**: slot length, bridge, kerf, jog, strap), basis_kind (`prior-art` / `expired-patent` / `own`), basis_ref (e.g. `US6481259`), basis_status, status_checked_on, licence, source_label (D/V/I), equation_refs_json (fold force, springback, residual strength) | D-plw-13 basis on every row |
| `OrigamiFoldLine` | name, sheet_ref, polyline_json (mm, sheet frame), assignment (FOLD `M`/`V`/`F`/`C`/`J`), fold_angle_deg, inside_radius_mm, line_pattern_ref, fold_order, overbend_deg (springback), relief_json | maps 1:1 to FOLD `edges_*` |
| `OrigamiFoldPattern` | name, fold_file_json (FOLD v1.2, MIT spec), generator_ref (parametric: Miura, box section, tab array), params_json, basis_kind / basis_ref / status_checked_on, licence | crease patterns (Miura, box-beam unfold); generator = an AnalysisDefinition or EquationDefinition row, not a custom API |
| `OrigamiUnit` | name, sheet_refs_json, fold_pattern_ref, fold_sequence_json (ordered fold-line refs + jig strategy per fold), ports_json (named joint sites: edge/face/hole, frame, allowed joint types), envelope_json, mass_g | the reusable building block (hash per design, like jigs) |
| `OrigamiJointType` | name, family (`seam` / `tab` / `clinch` / `rivet` / `bolt` / `finger` / `slot-together` / `merge`), retention_scheme, geometry_rules_json (allowances vs t and W, equation refs), materials_json (allowed material × temper), t_range_mm, sealing (`none` / `shed` / `class-A..C` + sealant ref), separable, adds_material, byproduct_note, error_model_json (mean, sd, kind), basis_kind / basis_ref / status_checked_on, hand_route_ref + machine_route_ref (JigStrategy rows), standards_json | §1 tables become seed rows |
| `OrigamiJointCapability` | name, joint_type_ref, material_ref, temper, t_a_mm, t_b_mm, key (`shear_kN` / `peel_kN` / `tension_kN` / `fatigue_limit` / `efficiency` / `hand_force_N` / `min_radius_mm` / `leak_class`), value, low, high, unit, basis (D/V/I), source, test_ref | same shape as ManufacturingLimit; one row per number |
| `OrigamiFoldCapability` | name, line_pattern_ref, material_ref, temper, thickness_mm, min_radius_mm, hand_force_N_per_300mm, machine_only, residual_strength_frac, ductility_loss_frac, basis, source | the §A.3/§A.6 tables of the fold survey as rows |
| `OrigamiAssembly` | name, units_json (instances: unit_ref, pose, grid cell), joints_json or `OrigamiJointInstance` rows, datum_kind (`grid` / `chain` / `self-locating`), grid_ref, maxwell_json (b, j, result), error_budget_json (longest chain, loops, worst case / RSS), environment_class | the graph. Nodes are units, edges are joints |
| `OrigamiJointInstance` | name, assembly_ref, unit_a + port_a, unit_b + port_b, joint_type_ref, params_json, interface_ref (composition), mech_joint_ref, galvanic_json (pair, Δ index, environment, verdict, isolation), capability_check_json | the one writer keeps InterfaceDefinition / MechJoint in step (as `joint_interface` does) |

- **Checks (selftest-able, as AnalysisDefinition rows):**
  - fold radius ≥ min;
  - hand force ≤ 200 N on the hand route;
  - joint basis allowed (patent rule);
  - galvanic pair;
  - Maxwell count;
  - error budget against the closure gap;
  - joint strength ≥ 2× member demand.
- **Formats.**
  - FOLD is imported and exported as-is (MIT).
  - Unfolding is delegated to FreeCAD SheetMetal (LGPL-2.1, through the existing FreeCAD interpreter path).
  - Simulation goes to Origami Simulator (MIT, B13).
  - Plywood finger and box layout comes from boxes.py (GPL-3.0, B10, run as an external engine, not linked).
  - Flat patterns leave as DXF through FreeCAD (B12).
  - STEP AP242 kinematics is a candidate joint-export target once its reuse terms are checked (§X).

### 4b. Module `jig_generation` (generalising `mech/custom/assembly_jigs.py`)

| class | key fields | from assembly_jigs.py |
|---|---|---|
| `JigFamily` | name (`nut-load`, `fasten`, `fold`, `seam-close`, `clinch`, `merge-compression`, `unit-placement`), purpose, stage_kinds_json, default_material | the `stage` field ('load' / 'fasten') generalised |
| `JigStrategy` | name (e.g. `beam-jig-go-no-go`, `fold-clamp-leaf`), family_ref, order, what, datums_json, applies (predicate text) + applies_check_ref, proof_json (checklist items, each with a check ref or `gap`), physics_json (`covered` / `not_covered` per DOF, force, torque, thermal, pressure), generator_ref (`module:function` or AnalysisDefinition name; '' = not built), default_enabled, flex_contract_json, knob_set_ref, version | one row per `REGISTRY` dict; seeded from REGISTRY first |
| `JigKnobSet` | name (`JIG`, `FENCE`, `PIN`, `SADDLE`, `PEG`, `FOLD-LEAF` …), knobs_json, basis (`knob` / sourced), version, supersedes_ref | the stated-knob dicts, versioned so a knob change makes new hashes |
| `JigDesign` | name = `jig:<sha12>` (hash of version + knobs + geometry spec), strategy_ref, knob_set_ref, shape_ref (MathShape csg root), spec_json (`csg` or `cut` base + tool), design_json (stations, datums, derived sizes), material, source_feature_refs_json, generator_version | one design per hash; identical parts share it |
| `JigVariant` | name, design_ref, route (`hand` / `machine`), drive_json (lever length or motor mount, angle-sensor datum, screw press), capability_ref (ManufacturingCapability), hand_force_N (computed), within_hand_limit | D-plw-12. Same design, two drives |
| `JigPlacement` | name (`jig-<member>-<face>`), design_ref, assembly_ref, member_ref, pose_json, face_out_json, role = `tool`, temporary, targets_json (nuts, fold lines, seams) | the body dict `jig_bodies()` returns |
| `JigStep` | name, placement_ref, phase (`fit` / `hold` / `act` / `withdraw`), operation_ref (MechAssemblyOperation), insertion_path_json, motions_json (incl. flex motions), proof_results_json | the jig steps and proofs |
| `JigSelection` | name, operation_ref, tried_json ([{strategy, verdict, why}]), chosen_strategy_ref, physics_json, locating_error_mm | what `select_fastening()` records today |

- **Generators stay Python** (python-as-analysis is allowed). Each is named by `JigStrategy.generator_ref`, outputs
  MathShape rows plus a `JigDesign`, and is run through the existing FreeCAD interpreter.
- **New generators for this arc:**
  - `fold-clamp-leaf`, from `OrigamiFoldLine`;
  - `seam-close`: a hand-seamer guide / roll pass set from `OrigamiJointType.geometry_rules_json`;
  - `clinch-cframe`: punch/die from the expired round-dot geometry;
  - `tab-locator`;
  - `merge-compression` (D-plw-14).
- **Migration (keep-old-code rule):**
  1. Seed `JigStrategy` and `JigKnobSet` rows from the current `REGISTRY` and knob dicts.
  2. Have `assembly_jigs.py` read them, with the in-code values as fallback.
  3. Prove identical hashes and steps on the shelf assembly video build.
  4. Only then move the code.

---

## 5. Decisions (RULED 2026-12-10, Dustin: "yes go with recommendations")

All seven ruled as recommended. D-msj-1 still needs the one-time USPTO status check per patent before commercial use.

- **D-msj-1 Patent-term reading.** "Full-term expired" means the anticipated full-term date has passed, whatever the lapse
  reason. This admits US 8,377,566 and US 7,640,775 (Industrial Origami joinery). Recommended: yes, after a one-time USPTO
  check.
- **D-msj-2 Fold-formed joints first.** Fold-formed joints (seam, tab, clinch) are the default. Rivets and bolts are
  fallbacks or separable nodes only. Recommended: yes.
- **D-msj-3 Joints govern.** Joint strength must be ≥ 2× the member demand, and stretch-dominated topologies are
  preferred for large structures. Recommended: yes.
- **D-msj-4 Self-location rule.** Every unit registers on its neighbour or a grid datum, and each assembly carries an
  error budget and a closure member. Recommended: yes.
- **D-msj-5 Excluded geometry.** Everything in §X stays out until it has a cited basis. In particular, digital-material voxels (live MIT patents), ARMADAS, Stilfold, Robofold and Kirigami
  Corrugations are excluded until their patents are checked or expire. Recommended: yes.
- **D-msj-6 Module split.** `material_origami` and `jig_generation` as §4. FOLD is the crease-pattern interchange format.
  Recommended: yes.
- **D-msj-7 Open tooling to design.** Build an open Pittsburgh/grooved-seam roll pass set and a screw C-frame clinch jig,
  hand-cranked first. Recommended: yes, after the first joint tests.

## 6. Gaps and first experiments

1. **Tensile, shear and fatigue of Pittsburgh, grooved and double-standing seams, twist tabs and round clinches.**
   - Sheets: 0.5 / 1.0 mm mild steel, 304, 6061-O→T6 and Cu.
   - Measure joint efficiency against the parent sheet.
   - No public data exists for most of these.
2. **SMACNA tables:** drive slip, S-cleat and TDF geometry; Pittsburgh pressure limit. Buy or borrow the standard.
3. **Hand-screw clinch force** per material × stack. Verify the ≤ 200 N hand route.
4. **Patent checks:**
   - one USPTO pass over the Industrial Origami joinery (D-msj-1);
   - Miura-ori derivatives;
   - Kirigami Corrugations;
   - Zome US 5,452,983;
   - TOX and Eckold originals;
   - US 4,723,432.
5. **Licence checks:** WikiHouse Swift, AtFAB, OpenStructures per part, OpenBeam, MakerBeam, Hexayurt formal licence,
   MERLIN.
6. **Data not yet extracted:**
   - galvanic indices from a primary source (MIL-STD-889D matrix);
   - plywood dovetail and box-joint strength;
   - foldcore crush values (Heimbs; data in figures).
7. **A closure-passing seam sealant** (wax or rosin blends, arc plw) for sealed seams, and an isolation tape for
   dissimilar-metal joints.

---

## 7. Build status

### mor-1: built 2026-12-10

- **Location:** framework `modules/material_origami` (README there).
- **Rows built:** the §4a catalogue rows plus sheet and fold-line rows:
  - 7 line patterns, one of them excluded (the J-section tab);
  - 39 fold capabilities: the Al radius table, Cu/brass, steel and stainless soft radii, 10 flow stresses, and the
    6061-T6 no-slot rule;
  - 11 joint types;
  - 7 joint data rows;
  - 4 fold equations.
- **Read-only checks:**
  - `mor-fold-check` and `mor-fold-line-check`: basis, pattern rules in multiples of t, minimum radius, slots allowed,
    and hand force ≤ 200 N;
  - `mor-joint-options`: fold-formed joints first; the low strength value must be ≥ 2× the demand;
  - `mor-basis-register`.
- **Selftest:** 32/32. It reproduces the §A.6 hand-thickness table for six materials, to within 0.06 mm.
- **Gaps the checks report as unknown (data needed, not code):**
  - flow stress for 6061-T4, 3003, 1100 and 5052-H34;
  - minimum radius for 316 and 430;
  - strength for the seams, twist tab and edge joinder;
  - geometry for the edge joinder, which is not yet extracted from US 7,640,775.
- **Next:**
  - mor-2: `OrigamiUnit`, `OrigamiAssembly` and `OrigamiJointInstance`, with the Maxwell count and error budget
    (D-msj-4);
  - FOLD import and export;
  - `jig_generation`: seed `JigStrategy` and `JigKnobSet` rows from the `assembly_jigs.py` REGISTRY, then prove
    identical hashes.

### jgn-1: jig_generation, built 2026-12-10

Framework `modules/jig_generation`; the module README there.

**Rows**
- 10 `JigFamily` rows, including work supports (benches, sawhorses, stands; Dustin 2026-12-10: jigs clamp to a table or bolt to a stand).
- 17 `JigStrategy` rows:
  - the 7 `assembly_jigs.REGISTRY` entries, seeded from the code;
  - 10 new ones: the fold, seam, clinch, tab, merge, placement and thread-making strategies.
- 6 `JigKnobSet` rows: JIG, FENCE, PIN, SADDLE and PEG @asm-jig-1, plus FOLD-LEAF @jgn-fold-1.

**Migration from `assembly_jigs`, step 1 proven.** The rows equal the code, and their design hashes are equal.
`assembly_jigs.py` is unchanged.

**First new generator: `fold-clamp-leaf`.** It produces four parts:
- a base plate;
- a clamp bar whose nose sets the inside radius;
- a hinged leaf;
- a lever, for the hand variant.

Its two variants:
- **Hand:** force = M / L, which must be ≤ 200 N.
- **Machine:** the motor must supply the fold torque M on the hinge axis.

Each part builds as one valid FreeCAD solid, and the volumes match the hand calculation.

**Selftest:** 29/29.

**Gaps**
- No jig stiffness check.
- No machine routes for the existing bench jigs.
- No generators yet for the 9 planned strategies.

### jgn-2 (2026-12-10): migration steps 2 and 3, work-support generator

**Migration step 2.** mech's `assembly_jigs.use_rows` reads the live jig rows, falling back to the code values.
`build_geometry` calls it. The proof-session cache key now includes the jig settings in effect.

**Migration step 3, proven on the small shelf** (`jig_generation_migration_selftest`, 12/12). Code and rows give
identical jigs, pins, saddle candidates and saddle choices, and an identical 174-step session. The full r13 shelf has
not been rerun. Step 4 (moving the code) is not started.

**Work supports (jgn-sup-1).** The generator makes an assembly stand, a sawhorse pair and a roller stand. Each part is
a valid FreeCAD solid whose volume matches the analytic mass volume.

The swing tipping check gives this result for a 1.5 mm steel, 300 mm fold on an 800 mm plywood stand:
- tipping 208 N·m at 67° against 21.6 N·m of restoring weight, so it fails;
- the remedy is floor bolts or about 63 kg of ballast;
- the machine version passes.

Selftest 56/56.

### jgn-3 (2026-12-10): screw tooling and fold-jig stiffness

**Screw tooling (D-msr-4).**
- Thread gauge (centre gauge with a pitch comb): adds a `prism` spec kind to mech's FreeCAD worker.
- Ball-nut loading arbor: no design without a measured root diameter.
- Still not built: the anti-backlash nut preload fixture (waits on the own nut design, msr-2) and the whirling ring.

**Fold-jig stiffness.** Clamp-bar and leaf sag are computed against stated limits; leaf twist is unknown because
plywood's shear modulus is not held.
- Plywood fails by far for 1.5 mm steel. Use steel bars at the reported I_needed.
- The design hash is unchanged.

Selftest 75/75.

### jgn-4 (2026-12-11, uncommitted): merge-compression caul press

Strategy `jig:merge-compression` now has a generator, `jig_generation.custom.merge_press:merge_press`, and its status
is designed. Knob set `knobs:MERGE-PRESS@jgn-merge-1` (stated, not sourced).

**What it builds.** It presses a self-registered stack while it bonds; the sheets' own tabs locate the stack
(D-plw-14). Parts: n steel caul pairs across the stack (n = ⌈X / 150 mm⌉, at least 2), a plywood platen above and
below, and bought threaded rods with a nut and washer at each end. Every part is one valid FreeCAD solid.

**Pressure.** The bond recipe gives the pressure as an input, with no default. Without it, the geometry is still made
and every load check reads `unknown`.

**Checks:**
- force F = p·X·Y, split per caul pair and per rod;
- rod: ISO 898-1 stress area against the property-class limit, the VDI 2230 R8 check while tightening, and the
  ISO 16047 torque (from ISO 4032 / ISO 7089 rows and the friction rows);
- caul: Roark simply supported beam with a centred partial UDL, giving stress against yield and deflection against
  the stated limit; the needed depth is reported;
- platen: a unit strip sagging between cauls.

**Routes:**
- hand (rods): torque stated; capability not held, so `unknown`;
- dead weights: mass = F/g against a stated limit;
- screw press: force stated; frame not designed.

**Example:** 600 × 400 mm at 0.8 MPa needs 192 kN (19.6 tf).
- 40 × 40 S235 cauls fail: 270 MPa and 1.29 mm sag; they would need about 75 mm depth.
- M8 8.8 rods fail at 24 kN each.
- Weights would need 19.6 t.
- Read: at plywood-like pressures a hand caul press needs deep cauls and more, larger rods than the catalogue's M8.

**Not covered:** pressure loss during the bond (rod creep, nut relaxation), stack compliance, heated bonds, caul
lateral-torsional buckling.

Selftest 99/99; migration selftest 12/12.

### jgn-tab-1: tab locator (built 2026-12-11)

`jig_generation.custom.tab_locator:tab_locator`. Strategy `jig:tab-locator` is now designed, with knob set
`knobs:TAB-LOCATOR@jgn-tab-1` and analysis `jgn-tab-locator`. Scope: one 90-degree joint-tab-slot corner.
- **Parts:** a base with a relief window under each slot, carried on two risers so a tool reaches the tab ends, and a
  fence that is the squareness datum. All parts are MathShape boxes, named by hash.
- **Tab rules** (from the joint-tab-slot row):
  - tab width ≥ max(2t, 3.2 mm), reading "2t or 3.2 mm" conservatively;
  - tab length ≤ 5 × width;
  - slot = tab + 2 × 0.13 mm start clearance. The row's "thickness tolerance" is not held, so the start clearance
    stands in for it.
- **Bend:** each tab is a fold of width equal to the tab width, run through material_origami `fold_check`:
  - plastic hinge M = 1.5 σ_f t²/4 · b;
  - hand force at the tool lever ≤ 200 N;
  - minimum inside radius from the capability rows;
  - no radius given → needs-check.
- **Hold:** the clamp at fence height h must hold F = M / h. The clamp's rating is not held; the force is stated.
- **Access:** riser height ≥ bent-over tab length + tool clearance (a knob).
- **Example:** 5052-H32, 1.5 mm, 300 mm joint gives 3 tabs of 10 mm, slots 10.26 × 1.76 mm, 1.90 N·m per tab,
  12.7 N at a 0.15 m lever, and a 23.8 N clamp at 80 mm.
- **Not covered:** springback (lock tightness), twist tabs (slot geometry is set by test), non-90-degree corners, fence
  deflection.
- **Selftest:** jig_generation 116/116 with FreeCAD (`POLARI_FREECAD` pointing at the extracted AppImage's
  `usr/bin/freecadcmd`).

### jgn-clinch-1: clinch C-frame (built 2026-12-11)

`jig_generation.custom.clinch_cframe:clinch_cframe`. Strategy `jig:clinch-screw-cframe` is now designed, with knob
set `knobs:CLINCH-CFRAME@jgn-clinch-1` and analysis `jgn-clinch-cframe`. It is a plate C whose upper arm carries a
screw with a swivel tip; the punch and die are bought tooling.
- **Joint:** the material and temper must be allowed by the joint-round-clinch row (6061-T6 is refused), with the
  stack within 1–6 mm. The force is the input; when none is given, the row's 75 kN upper bound is assumed and stated.
- **Screw:**
  - von Mises while driving (VDI 2230 R8) against the ISO 898-1 class limit;
  - Euler K = 2 on the free length;
  - torque by ISO 16047 with the tip term;
  - hand force = T / bar, against 200 N.
- **Frame:**
  - the depth is stepped up until F e/Z + F/A ≤ yield and the Castigliano opening ≤ 0.1 mm (a knob);
  - **fatigue is unknown**: S235 holds no `enduranceLimitRatio`, so no frame passes long-term use until an endurance
    row is cited (long-term limits are hard).
- **Example:** 5052-H32, 3 mm stack, 100 mm throat, 25 kN.
  - frame: a 25 × 145 mm section, 56 MPa, opening 0.098 mm;
  - screw: M16 8.8 at 434 of 580 MPa;
  - **hand route fails**: 200 N·m, i.e. 667 N on a 0.3 m bar.
  - At the row's 75 kN, M16 8.8 fails (1301 MPa), and M16 is the largest size held.
- **Finding:** a plain hand screw cannot clinch even at the low end of the force range. The hand route needs a force
  multiplier (a toggle or lever press, or a hydraulic bottle jack), or the motor route. That is a new strategy, not
  a relaxed check.
- **Owed:** an endurance row (enduranceLimitRatio) for the frame steel, from an open source.
- **Selftest:** jig_generation 128/128 with FreeCAD.

### jgn-toggle-1: clinch toggle press (built 2026-12-11)

Dustin 2026-12-11: "we can try and find an open source toggle press design", then "go ahead and do so".
- **Search result:** no openly licensed toggle press design was found. Only commercial presses turned up, plus
  toggle clamps with no licence shown and a Printables screw press under CC BY-NC-SA, which is excluded. Precious
  Plastic's lever files are CC BY-SA 4.0, but they are a rack lever, not a toggle.
- **Basis:** the press is built on expired patents (licence rule) and is our own design:
  - US161751A (Butterworth, 1875, expired 1892): a screw draws the knees of two toggles together;
  - US3222913A (Otto, 1965, expired 1982): a hand-lever toggle press with a 10:1 bell crank. Only its hand stage
    is used; it finishes the work stroke with an air cylinder.
  - Neither patent gives dimensions. The force law comes from virtual work.
- **Generator:** `jig_generation.custom.toggle_press:toggle_press`. Strategy `jig:clinch-toggle-press` (family
  clinch, order 1), knob set `knobs:TOGGLE-PRESS@jgn-toggle-1`, analysis `jgn-toggle-press`.
  - It reuses the clinch C-frame's joint and frame/fatigue checks, now shared helpers `joint_check` and
    `frame_checks` (behaviour unchanged, selftest proves it).
  - Parts: frame, guided ram with a punch bore, link plate.
- **Stroke check (the new one):** the loaded toggle stops short of straight by the elastic take-up delta (the frame
  opening plus the links shortening). The clinch force-stroke curve is not held, so:
  - passes = hand force <= 200 N with the full force from w + delta;
  - needs-check = <= 200 N only at delta;
  - fails otherwise.
  - Pin friction is included (friction circle); screw torque is ISO 16047 with the collar term.
- **Result:** for 5052-H32 with a 3 mm stack, 25 kN, a 100 mm throat and a 0.3 m bar:
  - screw-toggle: 316 N at work start, **151 N at the end, against 667 N for the plain screw**. Stroke
    needs-check. M16 8.8 is self-locking and passes while driving.
  - lever-toggle at 0.6 m: fails; it needs a 3.7 m lever (work start) or 2.0 m (end). This is why Otto added air.
  - Dry steel pins (mu prior ~0.57) cost about 2.9 kN of the ~7.9 kN screw tension. Bushed or greased pins are the
    next lever, but no lubricated friction row is held, so none is assumed.
- **Still owed:** a clinch force-stroke curve (it decides needs-check), an S235 endurance row (fatigue unknown), and
  the ram guide and clevis lugs (named, not designed). Selftest jig 163/163.

### Frame fatigue by detail category (2026-12-11)

The C-frame and the toggle press share one frame check (`clinch_cframe.frame_checks`). Its fatigue part now reads a
public-domain design threshold instead of a polished-specimen ratio.
- **Source:** FHWA-IF-12-052 Vol. 12 (*Steel Bridge Design Handbook: Design for Fatigue*, Mertz, Nov 2012). Its
  Table 1 gives the constant-amplitude fatigue thresholds and its Table 2 the constants A, both read from the page
  images. FHWA-NHI-16-016 (2016) is also used:
  - §6.3.1.2: category A is plain non-weathering base metal, rolled or cleaned surfaces, flame-cut edges to a
    specified finish, with no change in geometry (e.g. a cope);
  - §2.3.1: the categories are independent of steel grade.
  - Both are US government works. The AASHTO table itself is not copied, only its numbers as the FHWA publishes them.
- **Rows:** `steel-s235` and `steel-s355` hold `fatigueThreshold` and `fatigueDetailConstant` per category A to E'.
  Each category is a strength section with condition `aashto-detail-<cat>`, and both properties are in the
  vocabulary. They are read by exact condition, with no fallback.
- **Check:**
  - the web (a straight plain section) is checked against category A: passes at or below the threshold, fails above
    it, with the finite cycles N = A / S^3 given;
  - each inner corner now has a radius knob (`corner_r_mm`, 25). Its peak stress is a Winkler-Bach curved-bar stress
    under the web moment, and it also enters the static check. Category A excludes geometry changes and the source
    does not classify a radiused corner, so below the threshold the corner is needs-check (it cannot pass), and
    above it the corner fails. A sharp corner fails as a notch.
  - The frame solid now has R fillets in both inner corners; its FreeCAD volume matches.
- **Result:** clinch C-frame at 25 kN: web 56.1 MPa passes, corner 117.1 MPa is needs-check, against a 165.5 MPa
  threshold. The toggle frame: web 33.8, corner 80.7. The verdict moves from unknown to needs-check: the corner
  classification is the one open item.
- **Selftest:** jig 168/168 with FreeCAD.

### jgn-place-1: unit-placement datum (built 2026-12-11)

`jig_generation.custom.unit_placement:unit_placement`. Strategy `jig:unit-placement-datum` is now designed, with
knob set `knobs:UNIT-PLACEMENT@jgn-place-1` and analysis `jgn-unit-placement`. It implements D-msj-4's grid datum: a
datum plate with a round pin and a slotted pin per grid node (3-2-1). Node positions come from the grid, not from the
chain of units.
- **Chain** (shown only, the alternative the grid avoids): n e worst case and √n e RSS along the longest run. For 20
  units at 0.25 mm per joint that is 4.75 / 1.09 mm, as in §2.3.
- **Grid per unit:** hole position tolerance (0.1 mm knob) + pin radial clearance + thermal mismatch
  |α_plate − α_unit| ΔT r_max. It must be ≤ the allowed error, which is the input or, when none is given, the
  joint-tab-slot slip fit of 0.25 mm (assumed, stated). The grid error does not grow with the unit count.
- **Thermal:** unknown without both CTE rows. A plywood plate with 6061 units is unknown today: neither holds
  `thermalExpansion` in the core rows. That is owed data, like the frame-steel endurance value.
- **Slot:** the free length must take up twice the mismatch over one pitch plus the hole tolerance.
- **Not covered:** plate flatness, pin wear, joining loads on the pins, out-of-plane placement.
- **Selftest:** jig_generation 139/139 with FreeCAD. The 3 × 2 plate's solid volume equals the plate minus 6 holes
  and 6 slots.
- **2026-12-11, moisture:** the Wood Handbook FPL-GTR-282 ch. 4 (public domain) says that unless wood is very dry
  (≤ 3–4 % MC), moisture-driven shrinkage or swelling exceeds thermal expansion, even along the grain.
  - So a wood plate or wood units now report a **moisture check: unknown** (moisture movement is not held). The
    default plywood plate is therefore never passed on CTE alone.
  - `birch-yellow` holds the ch. 4 along-grain CTE for ovendry wood (3.1–4.5 × 10⁻⁶ K⁻¹, any species), as a range.
    A CTE range takes the worst pairing of its bounds.
  - Owed: moisture-movement rows for plywood (the dimensional-change data in the handbook's shrinkage tables or a
    plywood source).

### Owed data resolved (2026-12-11, branch econ/jgn-owed-20261211)

- **Radiused corner fatigue class.** FHWA-NHI-16-016 §6.3.1.2 (public domain) puts "reentrant corners, copes, cuts,
  blockouts" in category C (threshold 68.9 MPa; category A is 165.5 MPa).
  - The frame's corner is now checked against C (`corner_fatigue_detail`, default 'C'): it passes or fails, never
    needs-check. A sharp corner still fails.
  - The depth loop sizes the frame to yield + opening + both thresholds. The clinch C-frame at 25 kN went from about
    145 to 245 mm deep (web 26.3 MPa, corner 67.7 MPa).
- **Lubricated pin and thread friction.**
  - Source: Wikipedia "Leadscrew" (rev 1372857424, CC BY-SA 4.0), steel on steel with machine oil, μ 0.11–0.17.
  - Held as `carbon-steel` tribology section 'machine-oil', `frictionKineticSelf`, read by exact condition.
  - The clinch and toggle presses take `lubrication` (seed 'machine-oil'). Self-locking uses the low bound.
  - Result: the oiled screw-toggle passes the stroke check at 74 N, so the toggle press passes overall. Dry
    operation stays needs-check.
- **Aluminium CTE.** AA 1967 Aluminum Construction Manual §6.1b (incorporated by reference in 24 CFR 200, so public)
  gives 0.000012 /°F = 21.6 × 10⁻⁶ K⁻¹ for 6061-T6 and 6063. Both are now held, so a 6063 plate with 6061 units
  passes the thermal check.
- **Plywood moisture movement.** The Wood Handbook FPL-GTR-282 ch. 13 Table 13-5 dimensional change coefficients
  (6–14 % MC, public domain) are held as `moistureExpansion` (1/%MC) at condition 'moisture-6-14':
  - birch-yellow: radial 0.00256, tangential 0.00338;
  - maple-sugar: 0.00165 / 0.00353;
  - pine-loblolly: 0.00165 / 0.00259;
  - the along-grain value is the ch. 4 range 0.1–0.2 % shrinkage over 30 % MC, derived.
  A plywood plate's in-plane movement uses the iso-strain cross-ply rule. At 4 % MC change and r 950 mm it moves
  0.853 mm, so a birch plywood datum fails at 20 units (moisture, not heat, decides).
- **Still owed:**
  - a clinch force-stroke curve, needed only for dry operation and for the plain clinch screw;
  - plywood thermal expansion (moisture dominates, so it is not urgent).

### msr-2 / jgn thread and seam tooling (2026-12-11, same branch)

- **Own spring split nut** (`mech_screw.custom.split_nut:split_nut`, analysis `msr-split-nut`):
  - Basis: US4131031 (Erikson/Kerk, expired 1997) gives the split halves, spacer and compression spring around it.
  - Ours, as stated knobs (SPLIT_NUT): the anti-rotation keys, all sizes, and a bought spring (rate 5 N/mm, free
    14, solid 4).
  - Checks: preload k(L_free − gap) against the reversing load; flank pressure (eq-screw-nut-bearing-pressure; the
    limit is unknown per D-msr-2); thread shear against yield/√3; spring fit at the set and assembly lengths; key
    placement; wear take-up (F_p − F)/k; drag torque (unknown: no PETG-on-stainless friction row).
  - At 30 N reversing load: preload 40 N, flank 0.64 MPa, 2 mm wear take-up.
- **Split nut assembly clip** (`screw_tooling:split_nut_clip`, `jig:anti-backlash-nut-preload` now designed):
  - a U clip that holds the halves closed against the spring while the nut is threaded on;
  - hand force 42.5 N;
  - the jaw thickness steps up until the opening stays within half the assembly overtravel (PETG, 5.5 mm).
- **Whirling ring** (`screw_tooling:whirling_ring`, `jig:whirling-ring` now designed), after US4278374:
  - the ring is eccentric and turns the same direction at 50× the work speed (stated);
  - its axis is tilted at the helix angle (Tr8x8: 19.99°);
  - cutter planes sit one pitch apart, 0.25 mm per plane, so Tr8x8 has 4 planes, with two opposed bits per plane;
  - each tip radius is solved so the tip lies on its plane's depth on the inclined work axis (checked by 3-D
    point-to-line distance);
  - the bore clears the work over the ring length.
  - Cutting force and power are unknown (no cutting-energy rows), so the verdict is unknown.
- **Pittsburgh roll pass set** (`jig_generation.custom.seam_roll:seam_roll`, `jig:seam-roll-pass-set` now designed;
  grooved seam not yet):
  - Five stands in US2436383's order and with the angles it states. The offset is not finished in stand 1, the V is
    folded under at 45° in stand 4, and everything is flat in stand 5. Values it does not give are stated knobs.
  - Allowances: W + W + 3/16 in and a flange of W − 1/16 in (NAVEDTRA 14251/14119, public domain).
  - Roll gap t + 0.1 and 100 mm stand pitch after Yang 2023 (CC BY 4.0).
  - Fold radii come from the origami rows. A closed hem fails the 0.5 t row, so the hem is a teardrop.
  - The crank force is a lower bound from plastic work, m Σ|Δθ| R. For DC01 at 0.6 mm it is 11 N, which is
    needs-check, never passes: a bench test is owed.
  - Shaft torsion is also checked.
- **Selftests:** jig_generation 197/197 with FreeCAD (every new solid is one valid solid); mech_screw 41/41.

### mor-2: units, assemblies, wood damping (built 2026-12-11), and mpr-1: machine protection

Dustin, 2026-12-11, asked for plywood origami that layers into thicker parts and gives shapes for damping and shock
absorption in mostly steel or aluminium assemblies, without losing rigidity and while improving longevity. The
research is in `ORIGAMI_PLYWOOD_DAMPING_RESEARCH.md`.

**Rulings from the conversation**
- Folded wood goes in parallel with the metal, or as a shear layer between metal faces. It never sits in series as a
  clamped shim.
- One-time crush fuses are for faults only: press over-closure, axis over-travel, missed blow. They are not a
  per-cycle consumable.
- A crushed fuse must physically stop the machine:
  - a coded break-wire in the hardware enable loop and / or a geometry lock;
  - Polari records the fuse state and checks that a detection channel exists; it is not the enforcement.

- Dustin, later the same day: also shear pins, and account for other machine fault systems. The crush fuse moved
  into a new module, `mech_protection` (see below), before the merge.

**Rows:** `OrigamiUnit`, `OrigamiAssembly`, `OrigamiJointInstance` and `OrigamiDampingElement`, as in the §4a
table. A new line pattern, `line-kerf-dense-linear`, has two birch plywood capability rows (R >= 50 mm at
3 and 4 mm; Grasos 2026, CC BY 4.0).

**Checks**
- **Mobility:** Gruebler 3-D, M = 6(N − 1) − Σc. Family defaults are an inference and can be overridden per joint.
- **D-msj-4 error budget:**
  - grid or self-locating datum = the worst single joint;
  - chain = worst case and RSS along the longest run;
  - a loop needs a closure member.
- **Wood-at-metal hard limits:**
  - MC ≤ 15 % (FPL-GTR-220);
  - ≤ 80 °C (Wood Handbook ch. 18);
  - aluminium isolated from wood;
  - 300-series stainless fasteners;
  - bearing, not clamp friction (Wakashima 2019: about 15 % of the clamp force left at 50 years);
  - wood in series in the metal path is refused.
- **Damping:**
  - η_mode = f η_wood + (1 − f) η_metal (modal strain energy, Everstine & Marcus 1985 NTRS);
  - f is stated, or k_e/(k_e + k_m) for a parallel element;
  - the band must cover the service MC and temperature;
  - reversed-bending fatigue ≤ 28 % MOR (Table 5-17). Past 30e6 cycles is a needs-check.
**Selftest 63/63:**
- Mobility hand counts, including the mechanism and loop cases.
- Chain worst case and RSS.
- Damping example with stated bands (spruce ζ from Merhar 2024 → η = 2ζ; steel from Aggogeri 2017):
  - f = 0.1 gives η 0.0015–0.0027, 2.5–2.7× bare steel;
  - only material damping: joints, which dominate, are not modelled.

jig_generation 198/198 still passes after the pattern-scoped capability lookup.

**Owed**
- Every test in the research report's table, most of all:
  - folded-wood crush plateaus (every crush-fuse guard stays `unknown` without one);
  - hinge fatigue;
  - plywood, cork and self-bonded loss factors;
  - the steel–cork–plywood constrained-layer test;
  - break-wire placement and false-trip tests.
- Not built:
  - the fuse go/no-go gauge (jig_generation);
  - FOLD import and export;
  - RKU / FE strain-energy fractions for shear layers;
  - the enable-loop wiring, which belongs to the embedded / electrical arc.

**mpr-1: `mech_protection` (built 2026-12-11, branch econ/mech-protection-20261211, requires mech)**

`MechFaultGuardKind` seeds 14 kinds, with functional descriptions only and no trip numbers:
- shear pin;
- crush fuse, pointing at an `OrigamiUnit`;
- ball-detent torque limiter;
- slip clutch;
- breakaway mount;
- relief valve;
- burst disc;
- electrical fuse;
- breaker;
- motor current limit / stall detection;
- thermal cutout;
- limit switch;
- hard stop;
- controller watchdog.

A kind's firmware detections name firmwarefaults Technique rows (watchdog, timeout-fsm). `MechFaultGuard` is one
fitted device.

Checks:
- **`mpr-guard-check`:**
  - trip band with its source;
  - trip low ≥ margin × normal;
  - trip high × path factor < capacity;
  - fault energy for absorbers;
  - detection: a sacrificial guard that does not cut the energy needs a break-wire, contact, geometry lock or motion
    check (inherent or none is refused);
  - state;
  - the fold check of a crush fuse's unit.
- **`mpr-path-check`:** along one load path, in one unit:
  - trip bands must not overlap;
  - all below the weakest member;
  - none trips in normal running;
  - resettable guards trip before sacrificial ones.
- **`mpr-shear-pin-size`:**
  - nominal F = n(πd²/4)τ_u, T = Fr, with τ_u from core `shearStrength`;
  - always a needs-check: break a batch to set the band.

Selftest 34/34.

Owed: pin batch tests and fuse crush tests.
