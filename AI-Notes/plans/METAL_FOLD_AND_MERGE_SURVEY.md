# Metal fold-and-merge survey: cut → fold → merge, hand and machine routes

Date: 2026-12-10. Status: research only. Nothing here is ruled.
Serves: `PLYWOOD_PLANT_FEEDSTOCKS_PLAN.md` §7.5 (D-plw-10 thickness limits), §7.6 (D-plw-11 foldable cut sheets and merged
stacks, D-plw-12 hand + machine route per step) and `LASER_CUTTERS_SURVEY.md` §2.3.
Rules applied: byproduct closure (D-mfr-9), source licence rule (commercial use + derivatives; NC/ND flagged), copper and
brass forbidden on 1064 nm lasers.

**Labels.**
- **[D] demonstrated:** measured, tested or peer-reviewed.
- **[V] vendor:** vendor, handbook, patent-applicant or trade claim.
- **[I] inferred:** our reasoning or arithmetic, or a textbook value not fetched in this session. Verify before use.

**Retrieval limits.** Most papers were read as abstracts, snippets or excerpts, not full text. Numbers are as the source
states them. Patent status is Google Patents' assumed status, not a legal opinion.

---

## 0. Summary

1. **Fold lines are a solved, free design space.**
   - The Industrial Origami / Durney lanced-slit patent family is **expired as of Dec 2026**: 2000-priority members
     lapsed around Aug–Oct 2020, the last fee-lapsed member, US 8,377,566, in 2023 (§A.1).
   - Its geometry rules (jog < 0.5t, kerf ≤ 0.3t, strap 0.7–2.5t) and plain slot-row rules (bridges ≥ t, about 20–30 %
     of line length) are usable now.
   - Slotting cuts fold force by 29–59 % (FEA) [D]. It also cuts tensile capacity across the line roughly in proportion
     to the material removed, and ductility by 87–97 % [D].
2. **Hand folding with a jig is practical** over most of the range we can cut.
   - On a 0.5 m lever at 200 N over a 300 mm fold, plain sheet folds to about 1.5 mm (stainless) to 2.8 mm (6061-O).
   - A slotted line with 30 % bridges roughly doubles that [I] (§A.6).
   - The laser limits in §7.5 (stainless and Al ≤ 0.5 mm, mild steel ~2 mm), not hand force, are what bind for
     laser-cut parts.
3. **Merging.**
   - Fluxless routes that meet the closure rule exist for every metal family:
     - vacuum or reducing-atmosphere diffusion bonding (DB) for Cu, mild steel and stainless;
     - vacuum or H₂ Cu-braze or BNi-braze for steels;
     - BCuP for Cu–Cu;
     - vacuum aluminium brazing (Mg getter) or friction-stir spot welding for Al.
   - The main failure modes:
     - aluminium needs about 40 % upset or interlayers to diffusion bond [D];
     - brass loses zinc in vacuum above about 500–750 °C [D];
     - NOCOLOK and fluoride silver-braze fluxes fail closure (HF, leachable fluoride) [D/V].
4. **Compression jigs.**
   - Differential thermal expansion (DTE) overshoots the needed strain about 100-fold. The pressure is therefore set by a
     yield- or creep-limited element (crushable shim or load regulator), not by elastic interference. Existing patents
     already do this [V].
   - Molybdenum-free clamp frames: Si₃N₄ or SiC (CTE about 3–4.6 ppm/K at 1000 °C) loaded in compression, or carbon-fibre
     composite (CFC) / graphite in vacuum or inert gas [V/D].
   - Invar is useless above about 250 °C [D].
5. **Precedents.**
   - Laminated dies and moulds (Nakagawa 1984 onward; Himmer/Fraunhofer; Toyota 1997 automated cut-weld-stack cell),
     printed-circuit heat exchangers (PCHE, Heatric, ASME VIII App. 42) and motor-lamination interlocks prove that
     cut-stack-bond automation works.
   - Only DB (or full-face brazing) gives a leak-tight, full-strength monolith [D].
6. **Biggest gaps.**
   - No open vacuum furnace or hot press rated ≥ 1000 °C.
   - No measured fatigue data for lanced fold lines.
   - No laser-specific Cr(VI) data.
   - No aluminium merge route that suits a minimal workshop and passes closure.
   - No open-licensed hand brake at useful scale. We should design our own bending-bar jig.

---

## A. Fold-line design and folding

### A.1 Industrial Origami (Max W. Durney) patents

All data from the Google Patents pages, fetched 2026-12-10 (`patents.google.com/patent/<number>`) [V]. Term rule:
35 USC 154(a)(2), 20 years from the earliest non-provisional US filing claimed, plus any patent term adjustment.

| Patent | Subject (short) | Filed | Earliest priority | Granted | Status (Google) / expiry |
|---|---|---|---|---|---|
| US 6,481,259 B1 | precision bending, stepped slits (Durney; Castle Inc.) | 2000-08-17 | 2000-08-17 | 2002-11-19 | Expired, lifetime, 2020-08-17 |
| US 6,877,349 B2 | precision bending, slit sheets (CIP) | 2002-09-26 | 2000-08-17 | 2005-04-12 | Expired, fees, 2020-08-17 |
| US 7,032,426 B2 | precision-folded, high-strength, fatigue-resistant structures | 2004-06-04 | 2000-08-17 | 2006-04-25 | Expired, fees, 2020-08-17 |
| US 7,152,449 B2 | same title ("smile" arcuate slits) | 2003-09-26 | 2000-08-17 | 2006-12-26 | Expired, fees, 2020-08-17 |
| US 7,152,450 B2 | bend-controlling displacements (Durney, Arnold) | 2004-03-03 | 2000-08-17 | 2006-12-26 | Expired, fees, 2020-09-30 (adjusted) |
| US 7,263,869 B2 | bend-controlling grooves, continuous web | 2004-08-31 | 2000-08-17 | 2007-09-04 | Expired, fees, 2020-10-02 (adjusted) |
| US 7,374,810 B2 | divisional of 6,877,349 | 2004-09-27 | 2000-08-17 | 2008-05-20 | Expired, fees, 2020-09-01 |
| US 8,505,258 B2 | load-bearing 3-D structure | 2008-02-08 | 2000-08-17 | 2013-08-13 | Expired, fees, 2021-06-17 |
| US 8,377,566 B2 | precision-folded fatigue-resistant structures | 2011-01-20 | 2002-09-26 | 2013-02-19 | Expired, fees, 2023-09-26 |
| US 8,438,893 B2 | forming 2-D sheet into 3-D structure | 2010-08-30 | 2006-10-26 | 2013-05-14 | Expired for unpaid fees; would have run to 2028-06-27 |

- **[I] As of Dec 2026 every listed patent is expired.**
  - The two fee-lapsed late members (8,377,566 and 8,438,893) could in principle be revived by petition, though
    intervening rights would apply. Do one USPTO Patent Center check before commercial use.
  - Google lists US 9,538,404 in this family, but its page is a Qualcomm wireless-testing patent. This is a Google data
    error; ignore it.
- **Live IP to avoid copying:** Stilfold (Sweden) holds newer curved-folding patents (The Fabricator, "Stilfold
  patents industrial origami manufacturing technology") [V].

**Geometry, from the patent text** [V]:
- **Stepped slit (US 6,481,259).**
  - Two parallel slit segments on opposite sides of the bend line, joined by a transverse jog.
  - Kerf from 0 to just under t.
  - End stress-relief holes wider than t. Example: 0.070 in (1.78 mm) aluminium, 0.015 in (0.38 mm) kerf, 0.140 in
    (3.56 mm) end holes.
- **Arcuate "smile" slits (US 7,152,449 / 7,032,426 / 6,877,349).**
  - Jog (lateral offset of the slit from the bend line) < 1.0t, preferably < 0.5t, ideally about 0.3t.
  - Kerf ≤ about 0.3t.
  - Strap (bridge) width 0.5–4t, preferably 0.7–2.5t.
  - Strap axis at ≤ 26° to the bend line.
  - No numeric slit length is given.
- **Displacement version (US 7,152,450):** jog −0.5t to +0.5t. A jog of −0.8t in 0.060 in sheet gave two bend lines,
  which is a failure.
- **Groove version (US 7,263,869):** groove width ≈ t, depth 80–90 % of t, rib ends 5–10t from the bend line.
- **Claims:**
  - Bend lands within ±0.005 in (±0.13 mm).
  - "Considerably less force"; foldable with hand tools.
  - Survives 5–10 straighten/re-bend cycles (US 6,877,349).
  - No tested force or fatigue numbers in the text.
- **Independent use:** an aluminium, adhesively bonded body-in-white built with low-cost fixtures. Venhovens et al.,
  SAE Int. J. Passeng. Cars – Mech. Syst. 6(2):584–600, 2013, doi:10.4271/2013-01-0373 [D, design study; fatigue data
  not retrieved].

### A.2 Other fold-line patterns

- **Straight slot rows** (practitioner rule; Walter, Hackaday 2016-05-18,
  hackaday.com/2016/05/18/the-art-and-science-of-bending-sheet-metal/) [V]:
  - Bridges total about 20 % of line length (bridge ≈ ¼ slot length), each ≥ 0.75t, for steel up to 1/8 in (3.2 mm).
  - Gives an inside radius < ⅔t.
  - "Not for heavily loaded bends."
- **SendCutSend hand-bend guide** (sendcutsend.com/blog/hand-bend-laser-cut-metal/) [V]:
  - Relief gap ≥ 0.5t, more for harder metals. Examples: 1.905 mm gap in 3.175 mm Al; 3.30 mm gap in 0.187 in steel.
  - Bridges ≥ t; about 6 slots per bend to start.
  - Approach the final angle from one side only. Overbending and returning cracks the bridges.
- **Sculpteo test** (sculpteo.com blog 2017-03-15; from a search snippet, page returned 403): 1, 2 and 3 mm sheet with
  50/60/70/80 % of the fold line removed all folded "more easily and precisely" [V, no numbers].
- **UC Merced origami-sheet-metal programme** [D: FEA + tests]:
  - Ablat & Qattawi, Int. J. Adv. Manuf. Technol. 102 (2019), doi:10.1007/s00170-018-3149-5.
  - Ablat Nuryar, PhD thesis, UC Merced 2020, escholarship.org/content/qt6r68d3q8.
  - Parameters studied: kerf/thickness k/t, web-to-width w/b, offset s.
  - Findings:
    - higher k/t lowers stress concentration;
    - lower w/b and thinner sheet lower the force;
    - smaller offset s improves bend-line accuracy.
- **Grooved / half-etched V-groove lines:** the only numeric rule found is US 7,263,869 (above).
  - No peer-reviewed rule for 0.1–3 mm metal.
  - [I] Grooves need a depth-controlled process: CNC mill or router, chemical half-etch, or many laser passes. A
    through-cut slot pattern needs only the cutting step, so slots are the default for laser routes.
- **Kerf "living hinges" in metal:** no published design rule found (gap).

### A.3 Minimum inside bend radius (multiples of t, 90° cold bend)

**Aluminium** (Aluminum Association-style table, Aircraft Spruce catalogue p. 41,
aircraftspruce.com/pdf/2026Individual/Cat26041.pdf) [V/handbook]:

| Alloy / temper | t = 0.8 mm | t = 1.6 mm | t = 3.2 mm |
|---|---|---|---|
| 1100-O | 0 | 0 | 0 |
| 3003-H14 | 0 | 0 | 0–1t |
| 5052-H32 | 0 | 0 | 0–1t |
| 5052-H34 | 0 | 0–1t | ½–1½t |
| 6061-O | 0 | 0 | 0 |
| 6061-T4 | 0–1t | ½–1½t | 1–2t |
| 6061-T6 | ½–1½t | 1–2t | 1½–3t (4.8 mm: 2–4t) |

- The table says to use the small end of a range "with extreme caution". Tighter radii are possible right after
  quenching (W temper).
- SendCutSend offers 5052-H32, not 6061-T6, for bending (sendcutsend.com/guidelines/bending/) [V].
- **[I] Rule for us.** Fold 6061 in O or freshly quenched W/T4, then age to T6 after folding (and after merging, when
  the merge temperature solutionises it). Do not fold T6 below 1.5t at ≥ 1.6 mm. Slotted lines force a tight radius
  (< ⅔t, §A.2), so **6061-T6 must not be slot-folded**. Use O or T4, or 5052.

**Copper and brass** (Aurubis datasheets: C11000 aurubis.com …/c11000-cu-etp-us.pdf; C26000 aurubis.be
…/c26000-cuzn30-us.pdf; r/t ratios, GW = bend axis across the rolling direction, BW = along it) [V]:
- C11000, soft: 0 (90° and 180°).
- C11000, H02: 90° GW 0 / BW 0.5; 180° GW 0 / BW 1.0.
- C11000, H04: 90° 1.0 / 2.0.
- C26000 brass, soft and H02: 0.
- C26000, H04: 0 GW / 1.5 BW.
- C26000, H06: 0.5 GW / 2.5 BW.

**Steels:**
- Kalpakjian & Schmid, *Manufacturing Engineering and Technology*, Table 7.2 (soft / hard) [handbook]:
  - austenitic stainless 0.5t / 6t;
  - low-carbon, low-alloy and HSLA steel 0.5t / 4t;
  - aluminium alloys 0 / 6t;
  - low-leaded brass 0 / 2t.
- Protocase stocked tooling (protocase.com/resources/Protocase-Bend-Radii-Bend-Sizes.pdf) [V]:
  - 304 2B, 1.27 mm: about 0.8–1t;
  - cold-rolled steel A1008, 1.52 mm: about 0.5–0.75t;
  - 5052-H32, 1.63 mm: about 0.6t;
  - copper, 1.63 mm: about 0.55t.
- 316 and 430: no sourced table.
  - [I] Treat annealed 316 like 304 (≥ 1t).
  - [I] Treat 430 as ≥ 1–1.5t with the bend axis across the rolling direction.

### A.4 Strength and fatigue penalty of slotted or lanced fold lines

- **Fold force.** FEA of a wiping die on AA2036 (Ablat Nuryar thesis 2020, Table 3.1) [D: FEA validated against an
  empirical formula]:
  - plain sheet 15,459 N;
  - with discontinuities, 29–59 % lower depending on cut topology;
  - force reduction is not proportional to the material removed;
  - springback was also reduced.
- **Tension across the line.** AA6061-O, 1.6 mm (Ablat Nuryar et al., ASME J. Eng. Mater. Technol. 144(2):021012,
  2022) [D]:
  - plain 2109 N; cut patterns 647–732 N (−65 to −69 %); worst pattern 178 N (−92 %);
  - extension at max load −87 to −97 %;
  - [I] per remaining area the strength is unchanged (about 102 vs 105 MPa), so **the penalty ≈ the area removed, plus
    a large ductility loss**.
- **Fracture during folding.** 6061-O at 1.6, 2.3 and 3.2 mm (Ablat, Alafaghani, Sun, Nikhare, Qattawi, Int. J. Adv.
  Manuf. Technol. 2022, doi:10.1007/s00170-021-08576-0) [D]:
  - higher k/t → less fracture; thicker sheet → more fracture;
  - one family of patterns has a limiting k/t; the other family is fracture-proof at any k/t.
- **Perforated steel folds.** Titles verified, numbers not retrieved:
  - Shi, Heitzmann & Gattas, Eng. Struct. 209 (2020) 110218, doi:10.1016/j.engstruct.2020.110218: rotational stiffness
    and panel clash in 2–3 mm specimens.
  - Shi, Shi, Gattas & Kitipornchai, J. Constr. Steel Res. 138 (2017) 235–245, doi:10.1016/j.jcsr.2017.07.010: folded
    sections behave like conventional thin-walled steel in compression.
  - A search snippet says fatigue life falls with thickness and hole length and rises with hole width and spacing
    [unverified].
- **Fatigue: no measured S-N data found for lanced (Industrial Origami) lines.** Their fatigue claims are patent
  assertions [V]. Gap: needs a test (§F).
- **[I] Design consequence for merged parts.** If a fold line lies inside a merged stack, its strength is restored by
  the bond. A DB or braze fills or bridges the slots at the faces. In a single-skin folded flange, the fold line is a
  designed weak line, and the bridge fraction must be sized for the load.

### A.5 Reliefs, tabs and accuracy

- **Bend relief** [V]:
  - Depth ≥ t + inside radius (The Fabricator, design tips for bend relief).
  - Width ≥ t (Protocase blog, 2025-09-19) vs ≥ 0.5t (SendCutSend, "Guide to designing bend reliefs"). The sources
    disagree; [I] use ≥ t.
  - Features within about 4t of a bend distort (Protolabs design guidelines).
- **Protolabs** (protolabs.com/services/sheet-metal-fabrication/design-guidelines) [V]:
  - flange ≥ 4t;
  - tabs ≥ 2t or 3.2 mm wide and ≤ 5× width long;
  - bend angle ±1°;
  - bend-to-edge ±0.25 mm (t < 3.3 mm), ±0.76 mm across 3+ bends.
- **SendCutSend** [V]: ±1° up to 610 mm long; bend-to-edge ±0.38 mm, accumulating per bend.
- **Tab and slot** (SendCutSend blog, tab-and-slot design) [V]:
  - slot width = tab width + 2 × cut tolerance;
  - slot length = t + thickness tolerance;
  - start at about 0.13 mm per side; slip fit +0.25 mm.
  - [I] Tab-and-slot is also the merge-jig's locator: sheets self-register, so the compression jig only has to press, not
    locate. This is the same role interlocks play in motor stacks (§D.2).

### A.6 Hand fold force and torque (D-plw-12)

- **Model** [I, standard plastic-hinge result]:
  - Full plastic moment per unit width m = σ_f·t²/4.
  - Fold torque M = 1.5·m·b·φ, where:
    - 1.5 allows for strain hardening, friction and overbend;
    - b = fold width;
    - φ = bridge fraction (1 for plain sheet).
  - Hand force at the lever end F = M / L.
  - σ_f ≈ midpoint of yield and UTS.
- **Cross-checks.**
  - Die-bending force F = k·UTS·L·t²/W (Kalpakjian & Schmid Eq. 7.11) [handbook].
  - The 29–59 % FEA reduction (§A.4) is [D]. The φ scaling overstates the benefit when the cut topology is poor [I].
- **Human limit:** about 196 N initial and 107 N sustained two-handed push/pull, acceptable to 90 % of females (Snook &
  Ciriello tables, ergoweb.com/force-guidelines; still valid per Garg et al. 2014 review, stacks.cdc.gov/view/cdc/194194)
  [D, psychophysical]. We plan at **200 N (any operator)** and 400 N (strong, occasional) [I].

**Maximum hand-foldable t (mm) for b = 300 mm** [I; σ_f in MPa; "slot" = φ 0.3, i.e. 70 % of the line cut]:

| Material (σ_f) | 0.5 m lever, 200 N: plain / slot | 0.5 m, 400 N: plain / slot | 1 m, 400 N: plain / slot |
|---|---|---|---|
| Mild steel DC01 (300) | 1.7 / 3.1 | 2.4 / 4.4 | 3.4 / 6.3 |
| 304 annealed (400) | 1.5 / 2.7 | 2.1 / 3.8 | 3.0 / 5.4 |
| 430 (380) | 1.5 / 2.8 | 2.2 / 3.9 | 3.1 / 5.6 |
| 5052-H32 (225) | 2.0 / 3.6 | 2.8 / 5.1 | 4.0 / 7.3 |
| 6061-O (110) | 2.8 / 5.2 | 4.0 / 7.3 | 5.7 / 10 |
| 6061-T6 (290) | 1.8 / 3.2 (radius forbids slots, §A.3) | 2.5 / 4.5 | 3.5 / 6.4 |
| Cu C110 soft / H02 (150 / 285) | 2.4 / 4.4; 1.8 / 3.2 | 3.4 / 6.3; 2.5 / 4.6 | 4.9 / 8.9; 3.5 / 6.4 |
| Brass C260 soft / H02 (260 / 390) | 1.8 / 3.4; 1.5 / 2.8 | 2.6 / 4.8; 2.1 / 3.9 | 3.7 / 6.8; 3.0 / 5.5 |

- **Scaling.** The force scales with b. Halving the fold width doubles the torque margin; t scales as √(L·F / (b·φ)).
- **Cross-check against a vendor rating.** A 1.22 m brake rated for 1.5 mm mild steel needs about 310 N·m by this model,
  i.e. two people on handles. That matches vendor ratings (§A.7) [I].
- **Conclusion for D-plw-12** [I]:
  - **Hand limit (plain fold line):**
    - about 1.5 mm stainless / 1.7 mm mild steel / 2 mm 5052 / 2.4 mm soft Cu per 300 mm of fold on a 0.5 m lever.
    - It is higher with a longer lever: 3–3.4 mm stainless / mild steel at 1 m and 400 N.
  - **Hand limit (slotted line, φ 0.3):** above the 3 mm top of our range for all metals.
  - **Binding limit:** the cut, not the fold. The laser limits are ~2 mm mild steel and ~0.5 mm stainless and Al
    (§7.5). Thicker stainless and Al blanks come from CNC and can carry a slotted line made with an end mill.
  - **Machine-only limit:** anything above the plain hand limit when the fold must stay unslotted for strength.
- **Jig stiffness.** These numbers assume a rigid clamp bar and leaf. Real jig bars deflect, so a clamp bar sized for
  the plain hand limit must carry M with < 0.5° deflection [I].

### A.7 Folding equipment: hand and machine

**Hand brakes (commercial, for capacity reference only)** [V]:

| Brake | Rated capacity (mild steel) | Notes |
|---|---|---|
| Baileigh BB-4816 / BB-4816E | 16 ga (1.5 mm) over 48 in (1.22 m) | max 135° |
| Tennsmith HBU48-16 | 16 ga over 48¼ in | |
| Grizzly G0950 | 18 ga (1.2 mm) full width; 16 ga at half width | |
| Shop Fox M1118 | 18 ga full width; 16 ga at half width | |

Sources: baileigh.com/heavy-duty-box-and-pan-brake-bb-4816; grizzly.com/products/G0950; toolnut.com M1118 page.

**Open designs (licence-checked):**

| Design | Licence | Verdict |
|---|---|---|
| CircuitousRoot "SBA" folder, 3D-printed ABS, 76 mm wide; can-stock Al and thin brass (circuitousroot.com/artifice/sheet-metal/tools/sba/) | CC BY-SA 4.0 (footer says 3.0: inconsistent) | allowed; toy-scale |
| MakerWorld "Mini Sheet Metal Brake" (makerworld.com/models/572493) | Standard Digital File License: no sharing, remixing or commercial use | **NC/ND, excluded** |
| Thingiverse lonsnail mini brake; Instructables "Sheet Metal Brake" | not verified | unusable until checked |
| Gingery Book 7, *Building the Sheet Metal Brake* | copyrighted plans | not open [I] |
| MIT HTMAA 2024 "Programmable Bending" (D. Griffin): stepper + lead-screw three-leaf brake with IMU angle feedback (fab.cba.mit.edu/classes/865.24/people/danny/) | none stated, so all rights reserved | idea only |
| github.com/hardwork-machines/Linuxcnc-Press-Brake | not verified; work in progress | check |
| Open Source Ecology | no brake or folder found | |

- [I] **Recommendation: design our own clamp-bar + hinged-leaf bending jig** under our own licence. Generate it from the
  part like the nut jigs:
  - a cut or printed fold-line locator;
  - a clamp bar;
  - a hinged leaf with a hard angle stop and springback overbend.
- [I] The **machine route** uses the same clamp bar and leaf with the leaf driven by a stepper or gearmotor, closed-loop
  on an angle sensor (as in the MIT HTMAA 2024 brake).
- [I] Hand and machine share the fold-line design, the locator and the stop geometry. That is exactly what D-plw-12 asks
  for.

**Other machine folding:**
- **Robofold** (G. Epps, London): two ABB robots fold pre-scored sheet under CAD control, no hard tooling. Typical stock
  1.5 mm Al; laser-cut steel or stainless up to 1.5 mm (develop3d.com "Robofold – into the fold"; aecmag.com "into the
  fold") [V]. Proprietary.
- **Commercial CNC folders:** articulating-beam folders bend up and down around existing flanges (The Fabricator,
  "sheet metal folding evolves") [V]. Protocase prefers its folder to its press brake for accuracy; folder radii
  0.04–0.078 in for 0.9–2 mm CRS, 304 and 5052 [V].
- **Laser forming** (no tooling, same laser):
  - Temperature-gradient mechanism: about 0.1–3° per scan, falling with repeated passes [V/review].
  - Shen & Vollertsen, "Modelling of laser forming – an review", Comput. Mater. Sci. 2009 [D; DOI not verified].
  - [I] A 90° fold takes tens to hundreds of passes: slow, but a zero-tooling machine route for foil and thin sheet. It
    can also correct angle errors after a jig fold.

---

## B. Merging sheets into one solid part

### B.1 Diffusion bonding (DB): fluxless, best closure fit

**316L / 430 multilayer stacks** (Liu, Lin, Lin, Lee & Gwo, *Materials* 17(15):3713, 2024, doi:10.3390/ma17153713) [D]:
- Stack: 12 × 3 mm plates (11 interfaces), 55 × 55 and 100 × 50 mm.
- Conditions: 5 × 10⁻⁴ Torr, 1000–1048 °C, 15–60 min, 10–25.3 MPa; best 1048 °C / 25.3 MPa / 15 min.
- **Strength:**
  - across the bonds, 77–103 % of parent UTS (581.7 MPa), best 99 %;
  - parallel to the bonds, 96.6–103.5 %;
  - elongation across the bonds 7.7–39.6 % vs 43 % for parent.
- Height loss: 1.9–3.4 % for 316L; **44 % for 430**, which creeps. Ferritic grades squash at these pressures.
- Preparation: 0.1 µm alumina polish, then acetone.
- Pressure was applied thermally in a fixture and **re-applied by hand when it dropped**. Losing pressure during the hold
  caused deformation and bond failure.

**Other steel data:**
- Mild steel: 55 cold-rolled steel sheets at 1100 °C, 5.9 MPa, 1 h, vacuum (Nakagawa et al., cited in Walczyk & Dolar,
  "Bonding Methods for Laminated Tooling", SFF 1997, utw10945.utweb.utexas.edu/Manuscripts/1997/1997-24-Walczyk.pdf)
  [D, secondary]. Plain carbon steel has no Cr₂O₃ film and bonds more easily than stainless [I].
- 45 steel to AM 316L at 900 °C / 15 MPa in vacuum: 487 MPa shear at 40 min, falling at 60 min as carbides form (J.
  Mater. Res. Technol. 2024, doaj.org/article/0f8e1d1044f24c6eb1e7e89ba4909edb) [D].
- Cr₂O₃ blocks interdiffusion. Polishing, Ni plating or Ni interlayers are the usual fixes (review,
  joe.uobaghdad.edu.iq/index.php/main/article/download/1593/993/14520) [D].
- Walczyk & Dolar 1997 [D, secondary]:
  - DB reaches up to 100 % of parent strength, with no bond line and no thermal contact resistance;
  - but it needs a hot press, about 10 µm shrink per joint, flat matched faces and about 0.67 T_m;
  - Al–Al is impractical.

**Copper (the easiest metal on our list):**
- OFHC copper bonded to base-metal strength at 500–700 °C and only 0.005–0.15 MPa, 4 × 10⁻⁴ Pa, 1 h, on ultra-finely
  machined faces (Q. J. Japan Welding Soc. 15(3):467,
  jstage.jst.go.jp/article/qjjws1983/15/3/15_3_467/_article) [D].
- SLAC/NLC accelerator structures (Phys. Rev. ST Accel. Beams 4:053502, doi:10.1103/PhysRevSTAB.4.053502) [D]:
  - near base strength at ≥ 700 °C and 3.45 MPa;
  - at 3.45 kPa it needed ≥ 800 °C.
- 200 µm Cu foils at 10 MPa in vacuum: strength rises from 750 to 1000 °C and from 20 to 90 min (*Metals* 9(10):1044,
  2019, mdpi.com/2075-4701/9/10/1044) [D].

**Aluminium:**
- About 40 % deformation is needed to rupture the oxide in solid-state bonding (Shirzadi, Cambridge,
  phase-trans.msm.cam.ac.uk/2005/surface.htm) [D]. A laminate can't take that dimensionally [I].
- Shirzadi methods reach up to 242 MPa shear (92 % of parent), or about 90 % bonding in air (Shirzadi thesis 2008,
  phase-trans.msm.cam.ac.uk/2008/Shirzadi_Thesis.pdf) [D].
- Interlayers:
  - Ag / Ni / Au on 6063: best at 520 °C / 13 MPa / 3 h (METU thesis, open.metu.edu.tr/bitstream/handle/11511/26639) [D].
  - **Zn interlayer below 400 °C:** the oxide migrates away at 360 °C (J. Mater. Res. Technol. Nov 2023,
    doaj.org/article/87ef2e6de19e486ea8c1c3ebd28982dc) [D].
  - Cu transient liquid phase (TLP) bonding: 18.75 MPa (Al2219, 520 °C) up to 85 % of base shear (580 °C / 60 min), with
    brittle eutectic and oxide agglomeration (pmc.ncbi.nlm.nih.gov/articles/PMC10373175;
    doaj.org/article/0543b4bcb8664c609d4042f547cf4dc5) [D].
- Ga-assisted oxide disruption on 6061 (US 6,669,534) [V]. [I] Ga embrittles Al grain boundaries; do not use it on
  structural parts.

**Brass:**
- Vacuum dezincification at 500–800 °C leaves surface voids and cracks (Trans. JIM 17(3):165, 1976,
  jstage.jst.go.jp/article/matertrans1960/17/3/17_3_165/_article) [D].
- In a Ta/CuZn patent, no Zn loss up to 700 °C; estimated onset about 750 °C; debonding at 900 °C (US 8,157,973) [V].
- [I] Keep brass ≤ 650 °C, under an Ar partial pressure rather than high vacuum, or use an Ag interlayer.
- Evaporated Zn condenses as Zn or ZnO on cold walls. It is recoverable, so closure is met with a cold-trap step.

**PCHE precedent** (§D.3): industrial, fluxless, filler-free 316L stacks of hundreds of etched plates [V/I].

- **Automation:** batch vacuum furnace or hot press, robot load and unload, hours per cycle.
- **Byproducts:** outgassing only. Pump oil mist goes away with a dry scroll pump [I]. **Best closure fit.**
- **Hand route** (minimal workshop):
  - Bolted DTE jig (§C) wrapped in 309/321 stainless "tool-wrap" foil with a Ti-bearing getter, in an electric kiln.
  - Vendor temperature ratings about 1010–1227 °C (conflicting). Single-use, since the Ti is consumed. Some tint remains
    (Travers Tool, solutions.travers.com/…/how-to-use-tool-wrap; Online Metals 309 tool wrap; CTE Magazine 2001,
    ctemag.com/…/0101-heatedexchange.pdf) [V].
  - A sealed box with charcoal or Ti sponge, or an argon-purge bag, is plausible [I].
  - Pottery kilns reach about 1260–1300 °C (cone 10), which covers DB of steel and Cu [I].
- **Hand-vs-machine quality gap** [I]:
  - **Cu:** small. CO from charcoal reduces Cu₂O at 700–900 °C, and Cu needs little pressure.
  - **Mild steel:** moderate. Expect partial bonds; reducing atmosphere helps.
  - **Stainless:** large. Cr₂O₃ forms at oxygen levels far below what a foil wrap holds, so expect patchy bonds.
  - **Al:** not workable.

### B.2 Furnace brazing: fluxless fillers per metal

| Base metal | Fluxless filler / atmosphere | Data | Label |
|---|---|---|---|
| Mild steel | pure Cu, about 1100–1120 °C, H₂, N₂-H₂-CO (dew point −40 to −10 °C) or vacuum | Cu-braze in a 1120 °C H₂ conveyor furnace (core.ac.uk/download/334593866.pdf); N₂-based atmosphere 850–1150 °C (CA 2,156,815); cold-rolled steel and stainless in H₂ or vacuum (US 4,294,395) | D / V |
| Stainless | BNi-2 (Ni-Cr-Si-B), 1026–1054 °C, vacuum about 10⁻⁶ Torr | 304 with BNi-2 at 1050 °C: 483 MPa tensile, best of BNi-2/3/4/7 (UT Austin SFF 2023, utw10945.utweb.utexas.edu/…/028 Dissimilar Vacuum Brazing…pdf; koreascience JAKO200723421066846). Higher T or longer time lowered shear on 422 SS (AWS WJ, app.aws.org/bsmc/wj0409-59.pdf) | D |
| Aluminium | Vacuum aluminium brazing (VAB): Al-Si clad (4004/4104-type, Mg-bearing), about 590–610 °C, ≤ 10⁻⁵ mbar. Mg evaporates, getters O₂ and H₂O and breaks the oxide (US 3,917,151; US 6,896,977); in inert gas the Mg is slowed (US 4,240,574) | parameters [I]; mechanism [V] | V / I |
| Copper | BCuP (Cu-P, optionally Ag), self-fluxing on Cu–Cu (Harris Products tech tip; Lucas-Milhaupt "copper brazing") | strong, ductile Cu–Cu joints [V] | V |
| Brass | BCuP needs flux on brass (P cannot reduce ZnO; same sources) [V]. Fluxless only in vacuum or H₂, with Zn-loss care | | V / I |
| Any | Ag fillers (Cd-free) need flux in air; fluxless in vacuum or H₂ | | I |

- **Strength.** A brazed joint is normally stronger than the filler but weaker than the base metal (general brazing
  references) [secondary]. A full-face laminate braze is therefore filler-limited in peel and base-limited in shear [I].
- **Never use BCuP on Fe or Ni.** It forms brittle phosphides [I, standard practice].
- **Byproducts:**
  - Cu/H₂ braze: water only; exhaust H₂ flared.
  - BNi: none emitted. B and Si stay in the joint. Ni powder is a skin sensitiser, so handle it closed.
  - VAB: Mg/MgO condensate on cold walls (US 3,917,151) is recyclable and benign. **All of these pass closure** [I].
- **NOCOLOK / controlled-atmosphere brazing (CAB) of aluminium: fails closure as normally run.**
  - Flux about 90 % KAlF₄ + 10 % K₃AlF₆, melting about 560 °C (US 5,156,326) [V].
  - With water it forms KF + HF, so moisture must be excluded (US 5,450,666) [V].
  - Solvay routes the exhaust to a wet scrubber (industry.gov.au …/ex0081_-_attachment_3.pdf) [V].
  - K-Al-F plus MgF₂ residue stays on the part (Mgmt & Prod. Eng. Review 2023, czasopisma.pan.pl …/art12_corr.pdf) [D].
  - Fluoride leached in a 20-day water soak: 586 ppm standard vs 41 ppm for the Li grade (Solvay NOCOLOK Li brochure)
    [V].
  - [I] It passes only with HF scrubbed to CaF₂ plus acceptance of a leaching residue. **Use VAB instead.**
- **Silver-braze fluxes: flag.**
  - Typical FB3-A paste: potassium tetraborate 45–60 %, KHF₂ 20–35 %, boric acid 10–20 %, KBF₄ 5–15 %. SDS signal word
    "Danger" (skin burns, respiratory irritation) (Type G SDS, cdn.shopify.com …/SDS-_Type_G_Silver_Brazing_Paste_Flux.pdf)
    [V].
  - Patent example: KBF₄ 26 / H₃BO₃ 26 / KHF₂ 24 / K₂B₄O₇ 20 % (US 6,277,210) [V].
  - Exposure limits (ACGIH): fluoride 2.5 mg/m³; boric acid 2 mg/m³ TWA.
  - [I] Borates are natural minerals and pass closure. The bifluoride and fluoroborate parts give HF and fluoride fume
    and fail.
  - [I] A borate-only flux (borax / boric acid, no fluoride) works for steels and copper alloys at ≥ 760 °C; it fails on
    aluminium and on chromia-forming stainless.
- **Hydrogen safety:**
  - EU HIAD incident records include retort and brazing explosions caused by incomplete N₂ purge or backfill and residual
    H₂ during maintenance (knowledge.clean-hydrogen.europa.eu/hiad/incidents/hydrogen-retort-explosion;
    …/explosion-during-brazing) [D].
  - [I] Prefer vacuum, or ≤ 5 % H₂ forming gas (to verify against NFPA 86), over pure H₂.
- **Automation:** high. Mesh-belt or vacuum batch furnaces with filler preplaced as foil or paste.
- **Hand route** [V/I]:
  - Torch BCuP on Cu–Cu is genuinely fluxless and good. It is the best hand merge on our list.
  - Torch silver braze needs flux and fails closure, unless the flux is borate-only.
  - Cu-braze of mild steel in a sealed foil envelope or charcoal box in a kiln at about 1100–1120 °C is plausible but
    uneven.
- **Gap:** a torch heats locally, so it distorts and leaves voids over large laminate faces. A furnace wets the full
  face uniformly.

### B.3 Resistance spot and seam welding

- **Stack limits:**
  - Low-carbon steel procedures cap 2- and 3-sheet stacks at a 3:1 thickness ratio and ≤ 9 mm total (BSI, resistance
    spot welding procedure for low-carbon steels, knowledge.bsigroup.com) [standard].
  - Above a total-to-thinnest ratio of 3–5, the thin-sheet nugget is hard to get without expulsion (US 12,440,917) [V].
- **Three-sheet stacks shown:**
  - 6061-T6 at 1/1/1 and 1.5/1/2 mm (AWS Welding Journal Dec 2016, p. 144) [D].
  - DP600 at 0.8/1.9/1.9 mm with domed electrodes and current stepping (SAE 2007-01-1363) [D].
- **Copper and brass:**
  - Copper is "traditionally unworkable" because its conductivity matches the electrodes, which stick (US 10,532,420)
    [V].
  - Mo or W electrode faces are the workaround (TWI FAQ on electrode sticking) [V].
  - Sticking shortens tip life on Cu, brass and Al (Zhou, J. Electron. Mater. 2001,
    uwaterloo.ca/…/jem-2001_zhou.pdf) [D].
- **Fit:** discrete nuggets, not a full-face bond. Good for structural stacks; not a monolith or a seal (seam welding
  seals edges only) [I].
- **Byproducts:** CuCrZr dressing swarf (recyclable copper), minor fume, no flux [I]. Passes closure.
- **Open hardware:**
  - KaeptnBalu Arduino Spot Welder V4 (car-battery source, 0.15–0.2 mm Ni strip, KiCad): **GPL-3.0**
    (github.com/KaeptnBalu/Arduino_Spot_Welder_V4).
  - HotTips-3000, a rewound microwave-oven transformer with SSR and dual pulse: **GPL-3+**
    (hackster.io/woodrowwiest/hottips-3000-94f4a8).
  - idiydownunder arduino-spot-welder-control: **CC BY-NC-SA 4.0, NC, excluded**.
  - avdweb and maciejkwasek controllers: licence not confirmed.
  - The OSE spot welder page returned 404; licence not verified.
- **Hand route:** a pedal or lever spot welder on a transformer source. It is good for ≤ 0.5 mm steel. DIY units lack
  force and current control above that [V/I].
- **Gap vs a robot cell:** large in consistency [I].

### B.4 Laser welding

- **Pulsed Nd:YAG on 100 µm 316L foil lap joints** (UNESP repository, repositorio.unesp.br …/169f9269…;
  Trans. Indian Inst. Met. s12666-017-1100-3) [D]:
  - 1.0–2.25 J, 4 ms pulses;
  - UTS peaks at intermediate energy;
  - very sensitive to the gap between sheets.
- [I] A 75 W average pulsed YAG (LaserDuo-class) covers this window, about 1–2 J × 10–40 Hz.
- [I] A 20–100 W ns galvo fibre is marginal: conduction tacks on ≤ 0.1–0.2 mm foil only.
- **Copper** absorbs about 2–5 % at 1064 nm vs about 60–75 % at 450 nm:
  - 600 W blue gives full penetration of 1 mm Cu (US 10,940,562) [V];
  - 3 kW blue gives ≤ 2 mm keyhole at 75 mm/s, and green at 532 nm gives about 50 % absorptivity (Int. J. Adv. Manuf.
    Technol. 2025, doi:10.1007/s00170-025-15179-6) [D];
  - Nuburu 1.5 kW in a 400 µm spot (Laser Focus World) [V].
  - Copper and brass stay forbidden on our 1064 nm sources. A blue-diode weld route would need about 0.5–1 kW, far above
    hobby diodes [I].
- **Fume, stainless.** No laser-specific Cr(VI) data found. Arc welding of stainless gives:
  - Cr(VI) 50–7800 µg/min (Keane et al., NIOSH, pmc.ncbi.nlm.nih.gov/articles/PMC4764053) [D];
  - about 6 % of fume Cr as Cr(VI) (Cena et al., pmc.ncbi.nlm.nih.gov/articles/PMC4736724) [D];
  - lower under inert shielding (Keane, J. Environ. Monit. 2009, doi:10.1039/b814063d) [D].
  - **Closure:** Cr(VI) is not closure-safe alone. [I] It becomes so with capture, then reduction to Cr(III) with
    ferrous sulphate, plus Ar shielding.
- **Fit:** seams and tacks, not full-face bonds. Laser tacks are a good *pre-fixing* step before a furnace merge
  (Toyota-style, §D.1) [I].
- **Hand route:** none worth having for stacks. Handheld kW fibre welders exist but are not minimal-workshop tools [I].

### B.5 Solid-state and forge routes

- **Roll bonding:**
  - Needs a threshold reduction, about 40–45 % for Al, lowered by wire brushing and heat. Strength climbs towards that of
    the base metal above the threshold (review via pmc.ncbi.nlm.nih.gov/articles/PMC5099706; Int. J. Mater. Form. 2024,
    doi:10.1007/s12289-024-01839-7; doaj.org/article/495d45be150748b9a75ba3bd779d7fa0) [D].
  - [I] It loses 50–70 % of thickness and works only on flat blanks, so it suits making clad *feedstock* (e.g.
    Al-Si-clad brazing sheet, Cu-clad steel), not finished folded parts. Waste: brushing dust only. Passes closure.
- **Friction stir lap welding / friction stir spot welding (FSSW):**
  - Three or more 0.3 mm AA5754 sheets FSSW-welded with a pinless convex tool (Cranfield/LSBU,
    dspace.lib.cranfield.ac.uk …/0128a79d…) [D].
  - The thinnest sheet must be in the middle (iris.unica.it/handle/11584/283776) [D].
  - AA7055/6022 three-sheet lap welds (PNNL 2024) [D].
  - [I] It can run on a rigid CNC mill for Al and Cu. No fume, no flux. **This is our best machine merge for aluminium
    without a high-vacuum furnace.**
- **Ultrasonic additive manufacturing (UAM; Fabrisonic):**
  - 150 µm 6061 and C110 tapes at 20 kHz (Sriraman, SFF 2010, utw10945.utweb.utexas.edu/Manuscripts/2010/2010-31-Sriraman.pdf)
    [D].
  - Interface strength for 3003: about 15 % of bulk in tension, about 50 % in shear (ORNL publication on 3003 bonding
    interfaces) [D]. Z-direction weakness comes from voids (OSTI 1495987) [D].
  - About 90 % of bulk after post-weld heat treatment (OSU Dapino lab, u.osu.edu/smsl/?p=1735) [D].
  - IP: Fabrisonic (2011) combines EWI and Solidica IP; live patents include US 12,257,652 and US 12,403,546
    (engineering.com) [V]. Original Solidica patents from about 1999–2003 are probably expired (not verified) [I].
  - No open machine design found.
- **Explosive welding:** not automatable in a workshop, and its detonation products are a closure issue. Excluded [I].
- **Forge / pattern welding (mild and carbon steel):**
  - Fluxless "dry" canister welding: a sealed can excludes O₂, and kerosene inside consumes residual O₂ but may
    carburise slightly (Blade Magazine "how to forge damascus"; American Bladesmith Society forum Dec 2013;
    makeitfrommetal.com) [practitioner, not peer-reviewed].
  - Borax flux slag is a sodium borate glass: natural, low toxicity, passes closure. Boron is a reproductive toxicant
    at high dose, so contain the dust [I].
  - **Strongest hand merge for mild steel.**
  - [I] Gap vs a machine: inclusions and cold shuts. The automated analogue is hot-pressing a sealed, evacuated can.
- **Hot isostatic pressing (HIP) and hot pressing:**
  - Invar–316L HIP bonds show residual stress from the CTE mismatch (pmc.ncbi.nlm.nih.gov/articles/PMC7764307) [D].
  - CLAM-steel first-wall panels bonded by one-step HIP at 1100 °C / 150 MPa / 3 h (SOFT 2010 abstract P3-079) [D,
    abstract].
  - Open channels let the HIP gas in, so channels must be sealed. Two-step HIP with venting stops channel collapse (CEA,
    US 9,289,847) [V].
  - [I] HIP is out of reach. A canned stack in a hot press, or in a DTE jig, is the realistic version.

### B.6 Open equipment for the merge step

| Design | Licence | Use |
|---|---|---|
| jbruce12000/kiln-controller (Raspberry Pi PID, auto-tune; MAX31855/31856 thermocouple boards) | **GPL-3.0+** (verified) | control for kilns and furnaces at all temperatures |
| Open-source vacuum oven (Hubbard, Putman, Techtmann & Pearce, *J. Manuf. Mater. Process.* 5(2):52, 2021, mdpi.com/2504-4494/5/2/52) | **CC BY** | low-temperature drying only; chamber and controller patterns reusable |
| OSE Induction Furnace (wiki.opensourceecology.org/wiki/Talk:Induction_Furnace) | CC BY-SA 4.0 / GPLv3 (per talk page) | research stage; induction heating for a hot press |
| Spot welders | see §B.3 | |
| Open vacuum brazing or DB furnace at ≥ 1000 °C | **none found** | gap: build from the GPL controller, a vacuum chamber, and a Mo-free hot zone (graphite or CFC heaters and shields in vacuum; or a SiC/MoSi₂-element retort in a kiln) [I] |
| Open hot press | **none found** | gap |

- The vacuum pump is already a critical gap (memory note "vacuum pump critical": no openly licensed pump found). Every
  vacuum merge route inherits it.
- [I] Until an open pump exists, prefer **retort plus flowing reducing or inert gas** (Ar, N₂-H₂ forming gas, or
  charcoal-generated CO) over vacuum.

---

## C. Compression jigs

### C.1 Pressure sources

- **Differential thermal expansion (DTE) clamps (classic TZM)** [V, patents]:
  - US 4,089,456 (patents.google.com/patent/US4089456): stainless dies (about 16.2 ppm/K) expand against TZM C-clamps
    (about 4.1 ppm/K) at 1093–1288 °C. The patent states the known failure: "bonding pressure is not readily
    controllable, resulting in frequent workpiece and fixture distortion". Its fix is **crushable shims**.
  - US 5,848,746 sizes a **load regulator** from differential strain, temperature and the required force.
  - US 7,118,021: the TZM tensioner and its nut need near-equal CTE to protect the threads.
  - US 9,751,147: TZM tie rods work at about 2000–2300 °F.
  - TZM: CTE 5.3–5.7 ppm/K (0–300 °C) (Wieland TZM datasheet); about 350 MPa at 1000 °C vs > 690 MPa at room
    temperature (Goodfellow) [V].
- **Pressure arithmetic** [I]:
  - Mismatch strain ε = Δα·ΔT. Stainless (about 17–18 ppm/K mean) against Si₃N₄/SiC/TZM (about 3–5.5 ppm/K) over
    1000 K gives ε ≈ 0.012, i.e. 0.24 mm on a 20 mm stack.
  - E·ε (about 2 GPa) exceeds every hot yield stress, so pressure ≈ min(E·ε, σ_y of the weakest member at T).
  - Austenitic stainless at about 1000 °C yields at only tens of MPa, and DB wants 5–25 MPa (§B.1). **Design a
    yield-limited, crushable or spring element that sets the pressure. Do not rely on elastic interference.**
  - The same applies to Cu (about 17 ppm/K) and Al (about 23 ppm/K). Their DTE strain is large but their hot strength is
    low, so they need even softer regulators.
- **Molybdenum-free frame materials:**
  - Ceramic CTE in ppm/K: Si₃N₄ 2.8, SiC 3.7, 99 % Al₂O₃ 7.2 (Kyocera, 40–400 °C).
  - Over 20–1000 °C (Morgan): Al₂O₃ 6.3–9.4, SiC 4.1–5.2, Si₃N₄ about 3.0, ZrO₂ 9–10, MgO 13.0. [V]
  - NIST Structural Ceramics Database: SiC 2.8 → 4.6, Si₃N₄ 1.5 → 3.3 from 100 to 1000 °C [D].
  - [I] Ceramics are weak in tension and bending. Use **compression geometry**: a ceramic ring or frame around an
    expanding stack, or ceramic posts in compression. Never ceramic bolts.
  - **Carbon-fibre composite (CFC) and graphite:**
    - "very low and even zero CTE", stronger hot, used with light CFC springs in Al and Cu radiator vacuum brazing (Heat
      Treat Today, Demmel, heattreattoday.com/?p=38373 and ?p=68464; Shunk, Thermal Processing 2014) [V].
    - They oxidise in air above about 450 °C, so vacuum, inert gas or a sealed charcoal box only [I].
  - **Invar 36: useless hot.** Curie point about 256 °C (Int. J. Thermophys. 2022, doi:10.1007/s10765-022-03124-8) [D].
    Mean CTE about 10.5–11.8 ppm/K at 500–600 °C (matmatch) [V]. Kovar behaves the same way above about 450 °C [I].
  - **Ni-superalloy bolts:** CTE 13–16 ppm/K, close to stainless, so little differential. They also creep-relax at
    1000 °C [I].
- **Dead weight:** exact and temperature-independent, but 10 MPa on 10 cm² needs about 1 t.
  - [I] Fine for brazing (locating pressure only) and for Cu DB at 0.005–0.15 MPa (§B.1).
  - Heavy weights shadow radiant heat in vacuum furnaces, which is why CFC springs replace them [V].
- **Bolted platens:** creep relaxation at temperature. Liu 2024 had to re-apply pressure by hand, and steady pressure
  loss deformed the specimens and failed the bond [D].
  - [I] Hand route: torque the bolts cold to a computed preload, then add a DTE frame. Machine route: a servo or
    pneumatic hot press with force feedback.
- **Vacuum hot press:** Liu 2024 conditions (§B.1) [D].

### C.2 Stop-off (anti-bond) coatings: chemistry and closure

| Product / material | Disclosed chemistry | Closure verdict [I] |
|---|---|---|
| Nicrobraz Green Stop-Off (Wall Colmonoy) | solvent (Type I) or water (Type II); ferrous and non-ferrous, not Ti/Zr (distributor listing, carbideprocessors.com) [V]. **Oxide identity not disclosed**; SDS §3 unavailable | fails by default until the SDS is disclosed |
| Grobet Stop Flow Type II | water 40–70 %, "transition metal oxide" (trade secret) 15–40 %, NH₄OH 0.1–1 % (Grobet SDS 54.472) [V] | fails by default (undisclosed oxide) |
| Morgan Stopyt | white = alumina; 62A pink = yttria (Aimtek table, aimtek.com/?p=38) [V] | oxide passes; check binder |
| JM STOP-FLO No. 2 | yttrium compound, for Ti (matthey.com) [V] | passes if binder is benign |
| BN water-based (BN25, BN10) | to 1000 °C for Fe, Cu, Ni, Al; "non-hazardous preparation" (a-m.de/englisch/hartloeten.htm) [V] | passes. BN slowly hydrolyses to boric acid + NH₃; contain dust |
| BN aerosols | ethanol 15–20 %, acetone 30–35 % + propane/butane (Morgan SDS PP-FL2-100A) [V] | solvents burn to CO₂/H₂O; pass, but prefer water-based |
| BN in polyisobutylene; BN in inorganic binders (alumina, Mg silicate, Al phosphate) (US 4,230,614) | [V] | organic binder pyrolyses to soot or tar in vacuum; allow only with an air pre-burn or afterburner |
| Bare graphite against Fe / Ni | Fe-C eutectic just under about 1150 °C; carburises stainless and can fuse part to fixture (Semco Carbon blog) [V] | not a byproduct issue but a **process hazard**: coat graphite with alumina or BN (these "degrade relatively fast", Semco) or TiC/TiN (US 4,892,788); Cu-coat barrier (US 5,113,052) [V] |

- **Recommendation** [I]: a self-made slurry of a known oxide (Al₂O₃, Y₂O₃, MgO or ZrO₂) or BN in water with a little
  cellulose binder, burnt out in air before any vacuum or reducing step.
  - The oxides are stable mineral end states.
  - Respirable-dust capture is the only hazard.

### C.3 Auto-generating jigs from part geometry

- **Literature:**
  - Boyle, Rong & Brown, "A review and analysis of current computer-aided fixture design approaches", Robot.
    Comput.-Integr. Manuf. 27 (2011), strathprints.strath.ac.uk/id/eprint/40415: more than 75 computer-aided fixture
    design (CAFD) systems reviewed; research is "segmented" [D].
  - Hashemi, Shaharoun & Izman 2014 (case-based CAFD): poor fixturing causes about 40 % of dimension-related rejects [D].
  - Brost & Goldberg, IEEE Trans. Robot. Autom. 12(1), 1996: a complete algorithm for planar modular fixtures that
    enumerates and ranks every admissible design (goldberg.berkeley.edu/pubs/modular-fixturing-brost-goldberg.pdf) [D].
  - Nambiar et al., "AutoFix – automated design of fixtures", DESIGN 2022, doi:10.1017/pds.2022.56: knowledge-based
    design automation plus optimisation plus robot-weld simulation; no code released [D].
  - Trinckle fixturemate: fixture as the boolean negative of the part (proprietary) [V].
  - US 11,945,082: printed locating fixtures generated from part math data [V].
  - Markforged 17-4PH printed brazing jig (Nichirin case study) [V].
  - Binder-jetted 99.7 % alumina reached only 66.9 % sintered density (TU Delft thesis), so printed ceramic fixtures need
    shrink compensation. None has been demonstrated for brazing [D].
- **Open tools** (licences checked via the GitHub API on 2026-12-10):
  - CadQuery, **Apache-2.0**: OCCT kernel, STEP in. Best base for a part-negative jig generator.
  - pcb-jigify, **MIT**: a jig-from-outline pattern.
  - OpenFixture, **CC BY-SA 4.0**: model plus laser-cut DXF.
  - vibe-cading, **AGPL-3.0**: has a negative/cutter method; network clause applies.
  - **None models thermal clamping. That is our code.**
- **Proposed generator** [I], following the nut-jig rule:
  1. **Fold jigs:** from each fold line, emit a cut-plywood or steel locator plate with pins in tab or slot features, a
     clamp bar whose edge matches the fold line and the minimum radius, and a hinged leaf with a hard stop at the target
     angle plus springback overbend. The machine variant swaps the hand lever for a motor and keeps the same plates.
  2. **Merge jigs:** from the stack outline, emit:
     - platens slightly larger than the stack;
     - a frame (ceramic ring or posts, or CFC/graphite rods in inert gas);
     - a regulator (crushable stainless shim or spring) sized from P = σ_target × A against the regulator's hot yield;
     - stop-off zones wherever the jig touches the part;
     - vent paths for any internal channels.
     The hand variant uses torqued bolts plus the frame; the machine variant uses press platens.
  3. **Self-fixturing first:** tabs and slots or stamped interlocks pre-register the sheets, so the merge jig only
     presses (§A.5, §D.2).

---

## D. Precedents: laminated sheet-metal manufacturing

### D.1 Laminated tooling and sheet lamination

- **Standard.** ISO/ASTM 52900:2021 lists "sheet lamination" as one of seven additive-manufacturing categories
  (committee.iso.org/standard/74514.html).
- **Origin** [D]:
  - Nakagawa & Kunieda 1984: laser-cut laminated deep-drawing dies.
  - Nakagawa, Kunieda & Liu, "Laser cut sheet laminated forming dies by diffusion bonding", 25th MTDR 1985 (cited in
    Conner et al., SFF 2011, utw10945.utweb.utexas.edu/Manuscripts/2011/2011-11-Conner.pdf).
- **Toyota Technological Institute, 1997** [D]: an Nd:YAG cut-and-weld cell with an automatic sheet loader built
  laminated dies **fully automatically**. This is the direct precedent for our route.
  - Source: Himmer, Techel, Nowotny & Beyer, Fraunhofer IWS, SFF 2002,
    utw10945.utweb.utexas.edu/Manuscripts/2002/2002-53-Himmer.pdf.
- **Fraunhofer MELATO** (same paper) [D]:
  - Adaptive slicing; CO₂ laser cutting.
  - Joining by screws, cast conical anchors or adhesive.
  - Milling after groups of layers removes the stair-step. Laser cladding gives 0.3–0.6 mm edge accuracy.
  - Tools up to 430 × 430 mm.
  - Key rule: **injection moulding and die casting need the whole cross-section bonded, and only diffusion welding
    qualifies.** Screws and adhesive are fine for sheet-forming dies. Adhesive rules out later hardening.
  - The 1999 CIRP Annals paper "Lamination of metal sheets" (Himmer, Nakagawa, Anzai) is cited there; not retrieved.
- **Walczyk & Dolar 1997** (§B.1): brazing tolerates gaps but needs clearance control (and flux for steel in air).
  Soldering gave poor bonds. Edge welding was rejected [D].
- **Profiled edge laminations (PEL):** laminations stand on edge, and the profiled top edge is the die face.
  - Walczyk & Hardt, ASME J. Manuf. Sci. Eng. 1998; SFF 1996, utw10945.utweb.utexas.edu/Manuscripts/1996/1996-26-Walczyk.pdf.
  - Bevel cuts reduce the stair-step (SFF 1998, …/1998-13-Walczyk.pdf).
  - Cutting apparatus: US 5,793,015.
  - Laser metal deposition fills the steps on laminated bending dies (Int. J. Adv. Manuf. Technol. 2022,
    doi:10.1007/s00170-022-10697-z) [D].
- **Laminated injection moulds:**
  - Glozer & Brevick, Proc. IMechE B 207 (1993), doi:10.1243/PIME_PROC_1993_207_056_02: proof of concept (abstract not
    retrieved).
  - Bryden & Pashby, Rapid Prototyping J. 5(2):89–93, 1999, doi:10.1108/13552549910267470 [D]:
    - each layer brazed in turn on a heated platen, no furnace;
    - lap shear 4.7 kN (0.8 mm sheet, 120 s) and 9.3 kN (1.6 mm, 210 s).
  - Clamped, unbonded layers leak, so they cannot be used for injection moulds (review, core.ac.uk/download/144150315.pdf)
    [D].
  - Conformal cooling (AM or hybrid, not laminated): cooling time −56 %, cycle time −15 % (Prog. Addit. Manuf. 2024,
    doi:10.1007/s40964-024-00609-w) [D]. **No tool-life data for laminated conformal inserts** (gap).
- **CAM-LEM** (Case Western; Cawley, Heuer, Liu, Newman et al., SFF 1996–99, e.g. …/1998/1998-56-Cawley.pdf) [D]:
  - Cut-then-stack, unlike Helisys LOM's stack-then-cut. It separates geometry from material processing.
  - Green tapes of Al₂O₃, Si₃N₄ and stainless sintered to a monolith; automated handling with 5-axis tangent cutting.
  - No commercial status after 2000.
- **UAM:** see §B.5. Weak in Z without heat treatment.

### D.2 Motor lamination stacks

- Electrical steel is 2–5.5 wt % Si, 0.2–0.65 mm thick and coated on both sides. Interlocks and welds bridge the
  coating and raise eddy loss. Laser welds are porous from coating pyrolysis. (Xia, Wang, Wu & Wang, "Joining of the
  laminated electrical steels in motor manufacturing: a review", *Materials* 13 (2020) 4583,
  doi:10.3390/ma13204583) [D, review]
- **Interlocks:** iron loss and inverse permeability rise linearly with interlock count (Senda 2015,
  doi:10.1541/ieejjia.4.496) [D]. They are made inside the progressive die, so this is the cheapest fully automated stack
  process that exists.
- **Welding:** TIG gives higher shear than laser but more loss (Zhang 2017, doi:10.1016/j.jmatprotec.2017.04.010) [D].
  Pulsed or spot laser welds lose less than continuous ones (Vegelj 2014, doi:10.5545/sv-jme.2013.1407) [D].
- **Adhesive:** lowest loss penalty, cured at about 160 °C for 90 min; weak in hot fatigue; highest cost (Xia 2020) [D].
- **Bond-varnish (Backlack):** pre-coated sheets pressed and baked at about 230 °C / 3 MPa / 2 min (Quaker Houghton NGO
  coatings brochure) [V]. "Most non-damaging joining technique" (voestalpine isovac) [V].
- Processing alone can change machine iron loss by ≥ 2× (*Energies* 16 (2023) 7954, doi:10.3390/en16247954) [D].
- [I] **Lesson for us:** stamped or laser-cut interlocks (dimple-and-hole or tab-and-slot) pre-register sheets with no
  external jig. That makes the merge jig trivial. For magnetic parts, the merge method must keep interlaminar
  insulation, which rules out DB and brazing for cores.

### D.3 PCHE and microchannel diffusion-bonded laminates

- **Heatric (Parker)** [V]:
  - Fluxless, filler-free DB, commercial since the early 1980s.
  - 316/316L is the most-used alloy.
  - Ratings: cryogenic to about 900–980 °C; up to about 965 bar (operating-parameters page), "above 1000 bar"
    (brochure).
  - Etch depth 0.1–2.5 mm; ridge thickness set by design pressure (Heatric 2011 whitepaper).
  - Sources: parker.com/…/heatric-division/… diffusion-bonding, operating-parameters, whitepapers.
- **Alfa Laval:** up to 650 barG in 316L. Stacks are welded into larger blocks [V].
- **Code basis:** ASME BPVC VIII Div. 1 Mandatory Appendix 42 covers diffusion-bonded microchannel exchangers.
  Bonding parameters are proprietary, and header design governs integrity (Sandia, OSTI 1773600) [D].
- **INL Alloy 800H test cores:** 1.55 mm plates, 5 MPa, 750 °C (inldigitallibrary.inl.gov …/Sort_53472.pdf) [D].
- **Microlamination:**
  - Photochemically etched shims of 50–500 µm (US 6,192,596); 250 µm 316 shims (US 6,490,812) [V].
  - PNNL all-stainless devices with channels about 250 × 5000 µm (doi:10.1007/978-3-642-59738-1_6) [D].
  - **Core trade-off:** hotter or higher-pressure bonding gives strong joints but distorts channels; gentler bonding
    keeps the channels but leaks (Albany Research Center/DOE, osti.gov/biblio/897006) [D].
  - Joint strength falls as grooves multiply and lands shrink (Cu PCHE mock-ups, J. Eng. Baghdad) [D].

---

## E. Recommended routes (cut → fold → merge), hand and machine variants per D-plw-12

**Common to all routes** [I]:
- Fold lines are slotted or lanced to the §A.2 / §A.1 rules.
- Tabs and slots self-register the stack.
- Faces that bond are cut flat, deburred and cleaned (abrasive plus a water-based cleaner, or ethanol). Avoid
  chlorinated solvents.
- The merge jig is generated from the stack (§C.3), with water-borne oxide or BN stop-off on all jig contacts.
- **The fold-line design and the jig plates are identical in the hand and machine variants.** Only the actuator
  changes: lever vs motor, bolts vs press, kiln vs furnace.
- Every merge step has a closure line: what leaves the process and where it goes.

### E.1 Mild steel (0.1–2 mm laser with CO2 + O₂; thicker by CNC)

| Step | Hand variant (minimal workshop) | Machine variant |
|---|---|---|
| Cut | CO2 + O₂ ≤ ~2 mm (§7.5), or a hand shear for blanks | same laser; CNC plasma or mill for thicker |
| Fold | clamp-bar + leaf jig, 0.5 m lever: plain ≤ 1.7 mm, slotted ≤ ~3 mm (per 300 mm of fold) | same jig, motorised leaf with angle feedback; laser forming for touch-up |
| Merge, route 1: **Cu-braze** | Cu foil between layers, bolted jig in a sealed box with charcoal in a kiln at ~1100–1120 °C [I] | mesh-belt or batch retort furnace with N₂-H₂ or H₂ at 1100–1120 °C (core.ac.uk 334593866; CA 2,156,815) [D/V] |
| Merge, route 2: **DB** | DTE jig (ceramic frame + crushable shim) in a foil-wrapped or charcoal box in a kiln at ~1100 °C [I] | vacuum or retort hot press, 1100 °C / ~6 MPa / 1 h (Nakagawa, via Walczyk 1997) [D] |
| Merge, route 3: **forge weld** | canister (fluxless) or borax-fluxed billet in a charcoal or propane forge, hammer or lever press | hot press on a sealed can [I] |

- **Expected quality** [I, to measure]:
  - Cu-braze: shear about the filler strength; full-face, leak-tight; the part ends annealed.
  - DB: near parent strength (cf. 316L data [D]).
  - Hand versions: expect partial bonding at the edges. Inspect by sectioning coupons, or by ultrasound later.
- **Closure:** H₂O; flared H₂; CO₂ from charcoal; borate slag if borax is used. All pass.

### E.2 Stainless 304 / 316 (≤ 0.5 mm laser; thicker by CNC). 430 only by braze, not DB.

| Step | Hand | Machine |
|---|---|---|
| Cut | 1064 nm multi-pass ≤ 0.5 mm; CNC mill or router (carbide) above | same; a ~1 kW fibre would reach 4 mm (no open design) |
| Fold | jig + lever: plain ≤ 1.5 mm, slotted ≤ ~2.7 mm (0.5 m lever, 200 N) | motorised jig |
| Merge, route 1: **BNi-2 vacuum braze** | **no good hand route.** Cr₂O₃ needs vacuum or a very dry H₂ atmosphere [I] | vacuum furnace, 1050 °C, ~10⁻⁵–10⁻⁶ Torr (483 MPa on 304 [D]) |
| Merge, route 2: **DB** | tool-wrap + Ti getter + DTE jig in a kiln at ~1010–1050 °C: **experimental, expect patchy bonds** [V/I] | vacuum hot press, 1000–1050 °C, 10–25 MPa, 15–60 min (Liu 2024 [D]) |
| Merge, route 3: **laser seam / tack + mechanical tabs** | none | 75 W pulsed YAG tacks on ≤ 0.1–0.2 mm foil [D/I]; Cr(VI) capture and Fe²⁺ reduction required |

- **Expected quality:** DB 77–103 % of parent UTS across the bonds, with a ductility loss [D].
- **Gap:** stainless is the metal where the hand route is weakest. A minimal workshop gets tab-and-slot plus mechanical
  fasteners until it has a vacuum or dry-H₂ furnace.

### E.3 Aluminium (1xxx, 3xxx, 5xxx, 6061-O/T4; ≤ 0.5 mm laser, thicker by CNC)

| Step | Hand | Machine |
|---|---|---|
| Cut | 1064 nm ≤ 0.5 mm; CNC router above (Al cuts well on hobby CNC) | same |
| Fold | jig + lever: 5052 plain ≤ 2 mm, 6061-O ≤ 2.8 mm; slotted higher. **No slotted folds in 6061-T6.** Fold O/T4, age after | motorised jig |
| Merge, route 1: **friction-stir spot or lap weld** | none; it needs a rigid mill | CNC mill with a pinless convex tool; ≥ 3-sheet stacks of 0.3 mm shown (Cranfield) [D] |
| Merge, route 2: **vacuum Al brazing** with Al-Si-Mg clad or foil | none: it needs ≤ 10⁻⁵ mbar and an open pump | vacuum furnace, ~590–610 °C [I/V]; a 6061 laminate can be re-solutionised and aged to T6 afterwards [I] |
| Merge, route 3: **low-temperature Zn-interlayer DB** | experimental: Zn foil, bolted jig, argon bag in a kiln at ~360–400 °C [D mechanism; I for hand use] | hot press at ~400 °C |

- **NOCOLOK / CAB is excluded** (HF and leachable fluoride).
- [I, to verify] Zn-Al hand-brazing rods used fluxless by scratching the oxide are a hand candidate. No study was
  found, so the strength is unknown.
- **Gap:** aluminium has **no proven fluxless hand merge**. Its machine routes need a mill-mounted FSW tool or a
  high-vacuum furnace.

### E.4 Copper (CNC- or shear-cut; forbidden on 1064 nm)

| Step | Hand | Machine |
|---|---|---|
| Cut | shear, nibbler or CNC router with a single-flute carbide cutter | CNC router or mill |
| Fold | soft C110: plain ≤ 2.4 mm, slotted ≤ ~4.4 mm on a 0.5 m lever (0 r/t soft) | motorised jig |
| Merge, route 1: **DB** (best metal for it) | bolted jig in a charcoal box (reducing CO) in a kiln at 750–850 °C; low pressure, even dead weight [I] | vacuum or forming-gas furnace, ≥ 700 °C, ~3.45 MPa, 1 h (SLAC [D]); 500–700 °C at < 0.15 MPa on very fine faces (JWS [D]) |
| Merge, route 2: **BCuP braze** (self-fluxing Cu–Cu) | torch: good, fluxless [V] | furnace with BCuP foil preplaced |

- **Expected quality:** DB at base-metal strength [D], fully annealed. BCuP joints are strong but contain phosphide
  [V/I].
- **Closure:** CO₂ from charcoal; nothing else. **Copper is the easiest family to merge by hand.**

### E.5 Brass C260 (CNC- or shear-cut; forbidden on 1064 nm)

| Step | Hand | Machine |
|---|---|---|
| Fold | soft or H02: plain ≤ 1.8 / 1.5 mm, slotted ≤ ~3.4 / 2.8 mm (0.5 m, 200 N) | motorised jig |
| Merge, route 1: **low-temperature DB ≤ 650 °C** under Ar or a charcoal atmosphere, optionally with an Ag foil interlayer | bolted jig, Ar-purged box in a kiln [I] | furnace under an Ar partial pressure, with a cold trap for Zn [I] |
| Merge, route 2: **braze with borate-only flux** (no fluoride) | torch + BCuP or Ag filler with borax/boric flux [I, to test] | furnace under Ar/H₂, fluxless, ≤ 750 °C [I] |

- Avoid high vacuum above about 500 °C (dezincification [D]).
- **Closure:** condense and recover Zn/ZnO; borate glass residue.
- **Gap:** no measured brass laminate data.

---

## F. Gaps and next experiments

1. **Fold-line coupons:** for each metal × temper × t, plain / straight slot (φ 0.2, 0.3, 0.5) / smile lance:
   - measure fold torque on the hand jig with a torque wrench;
   - measure angle accuracy;
   - measure tensile and bending fatigue across the line.
   No measured lanced-line fatigue data exists.
2. **Hand-jig stiffness:** verify the §A.6 table on a real clamp-bar jig at 300 mm fold width.
3. **Kiln merge trials:**
   - Cu DB in a charcoal box;
   - mild-steel Cu-braze in a charcoal box;
   - stainless in tool-wrap.
   Section and shear-test each.
4. **DTE jig:** a pressure model with crushable-shim calibration (stainless shim yield vs temperature). Build a Si₃N₄
   or SiC frame, or a CFC/graphite version for inert gas.
5. **Open furnace:** an open vacuum or retort furnace for ≥ 1050 °C. It depends on the open vacuum-pump gap; a
   flowing-gas retort comes first.
6. **Aluminium hand merge:** test Zn-interlayer low-temperature DB and fluxless Zn-Al rods.
7. **Laser Cr(VI):** measure Cr(VI) from pulsed-YAG tacking of 304 and size capture and reduction.
8. **Stop-off disclosure:** request Wall Colmonoy and Grobet SDS §3, or use self-made oxide or BN slurries.
9. **Open hand brake:** design our own clamp-bar jig family. No usable open-licensed design exists at scale; the SBA
   design is CC BY-SA but toy-scale, and the MakerWorld design is NC.
10. **Not retrieved:**
    - CIRP 1999 "Lamination of metal sheets";
    - Glozer & Brevick 1993 results;
    - Shi/Gattas perforated-fold numbers;
    - ASTM A240 bend tables for 316 and 430;
    - VAB parameters from a primary source.
