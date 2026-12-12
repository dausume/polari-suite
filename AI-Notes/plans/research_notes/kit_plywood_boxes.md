# Kit boxes and cubbies: plywood vs printed PLA (arc kit)

Date read: 2026-12-12. Tags: [V] source's own page/paper, [I] third party / search-surfaced summary not read in full, [D] derived here, [A] assumption.
Scope: kit boxes of about 200-400 mm holding Gridfinity bins, kept in cubbies, gripped and pulled by people and robot arms, long service life. Rules applied: prefer binderless or bio adhesives; byproduct closure; stay under long-term limits (creep, fatigue, moisture cycling); open licences only for copied designs.

## 0. Headline findings

- **Commercial plywood already contains synthetic resin.** Birch plywood is usually phenol-formaldehyde (WBP) or UF/MUF bonded. The plywood used by Grasos 2026 is EN 636-2S with phenolic adhesive [V]. "Plywood instead of PLA" therefore does not satisfy the binderless/bio preference unless the sheet's own glue is chosen too: a bio-glued plywood, a binderless or densified veneer laminate, or solid wood. This matters more than the joint adhesive.
- **No source found gives a fatigue life (cycles to failure) for kerf/living hinges in plywood**, or for textile-hinged veneer. The best kerf study (Grasos 2026) is static only and says cyclic testing is future work [V]. Under the long-term-limits rule, folded or kerf hinges cannot be designed as repeated-use hinges.
- **Sol-gel is not a demonstrated wood-to-wood adhesive.** It is documented as wood modification (impregnation), as coatings, as an adhesion-promoter primer, and as a silica filler in organic glues. No sol-gel-only wood-wood lap-shear result was found.
- **Epoxy fails the byproduct-closure rule.** Cured epoxy does not biodegrade in practice, and the end-of-life routes are landfill, incineration or solvolysis. Commercial "bio-epoxies" are 28-50 % bio-carbon and still use epichlorohydrin chemistry and synthetic amines.
- **The best fit is mechanical integral joinery** (tab-and-slot / through-tenon with wedges or cross-pins, in the IBOIS style), optionally with a bio glue (casein-lime or soy-tannin) where a sealed joint is wanted. Add a replaceable hardwood or PLA grip-lip insert.

## 1. Folded plywood / plywood origami

### 1a. Kerf (living-hinge) bending: demonstrated statically, fatigue unknown

- **Grasos, Ntalos, Ninikas 2026**, Appl. Sci. 16(8):3897, doi:10.3390/app16083897, CC BY 4.0 [V]
  - Material: 56 laser-cut kerf patterns in Russian birch plywood, 3 mm (3 plies) and 4 mm (5 plies), EN 636-2S, phenolic glue, 0.70 g/cm³, 12 % MC. Laser kerf 0.15 mm.
  - Dense linear kerfs at about 3 mm pitch reach a bend radius of about 50 mm. Pitch above 6 mm loses flexibility.
  - 3-point bending, Fmax mean 211 N (3 mm) and 172 N (4 mm). CoV above 80 %; Weibull β ≈ 1.3, which is very scattered.
  - Baseline MOE about 8000 MPa (3 mm) and 9000 MPa (4 mm). Post-kerf stiffness not reported.
  - No cyclic, humidity or wear tests; these are listed as future work.
  - Status: static and exploratory. Read the Weibull β ≈ 1.3 as "kerf parts are unreliable".
- **Practitioner design rules** (Instructables "Developing Kerf Hinges" [I]; Make 2012 "plywood living hinge" [I]; Hackaday 2017 two-piece flex-hinge boxes [I]):
  - Leave solid material at the hinge edges.
  - Wood hinges must be long (large) to bend.
  - None of these report cycle counts.
- **Indirect fatigue anchors** (none are kerf-specific):
  - Plywood under cyclic rolling shear shows a linear S-logN relation up to 10^6 cycles (Sugimoto & Sasaki, J Wood Sci 2006, doi:10.1007/s10086-006-0855-7 family [I]).
  - Furniture panels (particleboard, OSB, MDF, hardwood plywood) all survived ≥10^6 cycles at 30 % of mean MOR (Purdue dissertation AAI9622662, about 1996 [I]).
  - [D] A kerf web flexed to a 50 mm radius is strained near its limit on every cycle. That is far above 30 % of MOR, so a kerf hinge used as a lid hinge is expected to crack within few-to-hundreds of cycles [A, unmeasured].
- **Use:** bend-once-and-fix only, for example rounded box corners, glued or pinned after bending. Never use it as an opening hinge.

### 1b. Textile or other interlayer hinges between veneers/plates

- **Maleczek, Bernhard, Maderebner, Preisinger, IASS 2024 "Fold and Snap"**, https://app.iass2024.org/files/IASS_2024_Paper_447.pdf [V]
  - Curved-folded timber beam demonstrator, 10 m span, two layers of 19 mm OSB.
  - Hinges were tried as silk-screen-printing textile, "Gripmetal" press-in, and thin sheet metal, laminated between two glued sheets on the zero-thickness plane.
  - The textile hinge works "if mounted properly". Glue must not reach the hinge zone: hardened fibres break when folded, and a local break starts disintegration of the whole hinge.
  - Cold-deformed metal hinges "cannot be applied in case of repeated unfolding and refolding due to fatigue".
  - Status: demonstrated as a one-time deploy. No cycle data.
- **Kaya, Hauptmann, Stegmaier, Gresser 2026 "flexwood"**, Front. Biosci.-Elite 18(2):44411, doi:10.31083/FBE44411, CC BY 4.0 [V]
  - Build: 0.6 mm walnut veneer + 420 g/m² hemp canvas + lignin thermoplastic film (Tecnaro), 120 °C, 40 s, 5 N/mm². Laser-engraved softening texture.
  - Tear strength 60 N. 180° peel 178.8 ± 24.5 N, similar to a PU-bonded reference.
  - 70 °C humid ageing: tear about −30 % by day 28; fibre pull-off 100 % → 0 % by day 28.
  - Soil burial: near-complete degradation in 211 d.
  - No fold-cycle data.
  - Fit: rules-compliant (bio, compostable) but not durable in humid heat.
- **Commercial or proprietary products**, none with published cycle data:
  - WoodSkin: wood/HPL triangles on a textile mesh, patented, CNC-cut [I].
  - Horm fabric-laminated veneer, laser-etched to fold [I].
  - Formfurnier "Origami veneer": about 1 mm, recycled cotton backing + upcycled plywood strips [I].
  - STFI "Holz-Textil-Faltwerke": the textile acts as a 2-D hinge between rigid wood elements [I; PDF link now 404].
  - Being patented or proprietary, these are not copyable designs. The principle (rigid plates on a fabric) is old and generic.
- **Robotic quilting** (CMU 2025): plywood or acrylic panels sandwiched between fabric layers. Demonstrated for furniture [I].
- **Collapsible commercial plywood crates** (Nefab ExPak, Zamko, Rajapack folding export box):
  - Nail-less, foldable, flat-pack, 10 % storage volume when flat [I].
  - The hinges and closures are metal clips or wire edges, not wood hinges [A].
  - Designed for shipping cycles, not daily robot pulls.

### 1c. Folded-plate timber with integral joints (EPFL IBOIS)

- **Robeller 2015 PhD thesis**, "Integral Mechanical Attachment for Timber Folded Plate Structures", doi:10.5075/epfl-thesis-6564, open access [V/I]
  - Moves from hybrid (joint + adhesive) to fully integral joints: single-DOF dovetails and through-tenons that both locate and lock the plates.
  - Geometry and G-code are generated by algorithm.
- **Robeller & Weinand 2016**, Rob|Arch 2016: double through-tenon joints for two-layer doubly-curved CLT/LVL folded shells. Prototypes were made by both 5-axis CNC and laser cutting [I].
- Status: demonstrated at building scale (Vidy theatre 2017, [A] from memory) and as laser-cut models.
- Relevance: this is the directly transferable idea. A box is a small folded plate. Joints cut at the edges both fix the geometry and carry load without glue.

## 2. Plywood + epoxy

- **Strength**
  - Epoxy-wood joints generally fail in the wood when dry.
  - Bio-modified epoxy on beech (EN 205): 5.6-11.0 MPa tensile shear, 100 % wood failure (Gavrilović-Grmuša et al. 2024, Polymers 16:2602, doi:10.3390/polym16182602 [V]).
  - After 24 h water immersion on ash veneer (EN 314-1): epoxy 2.35 (SD 0.78) MPa vs PVAc-D4 0.45 MPa (Schwarzenbrunner et al. 2020, Polymers 12:1745, doi:10.3390/polym12081745 [V]).
  - Stitch-and-glue boatbuilding (thickened-epoxy fillets + glass tape on 4-6 mm ply) is long-proven practice. No fetched quantitative source here [A].
- **Moisture cycling is the weak point**
  - Some commercial epoxies kept < 50 % of dry strength after severe cycling. "Starved" joints were the main cause [I] (FPL/Forest Service: https://research.fs.usda.gov/treesearch/30498, /24719, /27043).
  - Epoxy-FRP-wood bonds lost about 50 % after humidity cycling [I].
  - One humidity cycle cost > 30 % shear on plywood-to-lumber joints. A modified epoxy beat rigid resorcinol [I].
  - Proposed explanation: interfacial strain from wood swelling against rigid epoxy [I].
  - Pacas, Tesařová, Mishra 2026, BioResources 21(2):3753, doi:10.15376/biores.21.2.3753-3770 [V abstract]. Cycles were 30 × (−30 °C / 25 °C / 50 °C); the climate cycling "significantly" reduced strength. The resin's rated thermal resistance is only 40 °C.
- **Creep:** epoxies creep-rupture less than GFRP/AFRP [I]. Above Tg (often 50-60 °C for room-cure epoxies [A]) they creep strongly.
- **Byproducts and end of life**
  - Uncured: BPA/epichlorohydrin-based resin and amine hardeners. These are skin sensitisers and the uncured resin is aquatic-toxic [A, standard SDS content].
  - Cured: cannot be remelted. End of life is grinding to filler, incineration, landfill (most common) or lab solvolysis. Biodegradation research is "limited to a few studies" (reviews: PMC9570833 2022; PMC10305103 2023; PMC11767016 2025 [I]).
  - Vitrimer epoxies are recyclable by design but are research-stage [I].
  - Verdict: **fails byproduct closure.**
- **Bio-based epoxies**
  - Commercial products [I]:
    - Sicomin GreenPoxy/InfuGreen 810: 38 % plant carbon, up to just over 50 % across the range.
    - Entropy Resins: about 37 %.
    - Wessex Pro-Set: > 30 %.
    - Imperial review: commercial bio-epoxies at 28-43 % bio-based match conventional epoxies in strength and Tg.
  - Lab lignin epoxy: Li et al. 2018, Green Chem 20:1459, doi:10.1039/C7GC03026F [I]. Kraft lignin + glycerol-derived epoxide, cured with no catalyst, comparable to formaldehyde resins. The crosslinker type is not verified.
  - Epoxidised lignin is made with epichlorohydrin, and the study's hardener was a petro IPDA/TMD amine (Gavrilović-Grmuša 2024 [V]).
  - Cardanol-epoxy-modified soy adhesive: plywood wet shear 1.11 MPa at 4 wt % (Polymers 2022, PMC9316010 [I]).
  - Verdict: "bio-epoxy" is partly bio-carbon in a still non-degradable thermoset. **It does not pass the byproduct rule either.**

## 3. Plywood + sol-gel

| Category | What is documented | Status / numbers |
|---|---|---|
| Wood-to-wood bonding with a pure sol-gel (TEOS/silane/alumina) adhesive | **Nothing found** in four targeted searches | Not demonstrated [I search result] |
| Sol-gel silica as filler in an organic glue | Stöber SiO₂ (TEOS + APTES) in gelatin/PVA: wood lap shear 735 ± 25 kPa, +71 % vs unfilled (RSC 2026, doi:10.1039/d6lf00152a [I]) | Demonstrated, but weak (< 1 MPa; PVA is synthetic). Nano-SiO₂ in starch: +50 % dry, +84 % wet [I, secondary] |
| Silane coupling agent as glue crosslinker | Soy flour + 3 wt % KH560 (GPTMS-type epoxy silane): plywood water-resistant bond 0.98 MPa (BioResources 2014, 9(3):5448 [I]). Silane wood-surface treatment reduces hygrothermal loss of a starch-API adhesive (PMC9962796 [I]) | Demonstrated as additive/primer |
| Hybrid geopolymer/silane/waterborne-PU plywood adhesive | Interface bonded stronger than the wood after modification (BioResources ?p=31807 [I]) | Demonstrated in lab; contains PU |
| Water glass (sodium silicate) adhesive | Low strength. Improved with PVA and fillers (BioResources ?p=2839 [I]). 1920s patents for veneer gluing (US1489991A [I]) | Old practice, weak, water-soluble unless chemically set |
| Sol-gel / silicate wood modification (impregnation) | Mai & Militz 2004, Wood Sci Technol 37:339, doi:10.1007/s00226-003-0205-5 (inorganic Si) and 37:453 (organic Si). Unger et al. 2013 review (sol-gel silica). Silica-sol-impregnated Chinese fir gains mechanical, hydrophobic and thermal properties (Polymers 2020, 12(8):1632 [I]). Fire, decay and moisture resistance [I] | Well demonstrated. Note: the JSMS 1995 "water glass + boron" glue-joint data (44-65 % of untreated wood strength, high wood failure) is about gluing mineralised wood with conventional glue, not water glass as the glue [I] |
| Sol-gel coatings | TEOS + GPTMS silane nanofilms raise PU/alkyd coating adhesion on wood (Holzforschung 2015/16, doi:10.1515/hf-2015-0072 or hf-2016-0151 [I]). Hybrid films cut veneer moisture uptake [I]. Superhydrophobic sol-gel coatings review 2023, PMC10253335 [I] | Demonstrated |

- **Byproducts**
  - TEOS: Si(OC₂H₅)₄ + 2 H₂O → SiO₂ + 4 C₂H₅OH. Per 208 g TEOS: 60 g SiO₂ + 184 g ethanol [D, stoichiometry]. Ethanol is readily biodegradable, and silica is inert. This passes byproduct closure.
  - TMOS releases methanol (toxic). Prefer TEOS.
  - Organo-silanes (APTES, GPTMS) leave Si-C organics. Biodegradability unknown [A].
- **Verdict:** sol-gel is a candidate edge or face **sealer/modifier** for plywood: moisture, fire and abrasion at the grip lip. It is **not a joint adhesive**. A proposal to use it as a box joint glue would be new research.

## 4. Rules-fitting alternatives

### Bio adhesives (values are wood or plywood shear; standards differ)

| Adhesive | Strength (cited) | Moisture | Byproduct / EoL | Source |
|---|---|---|---|---|
| Casein-lime (Casein 3: 24 % casein, 59 % water, 17 % lime) | 1.20 (SD 0.04) MPa after 24 h water, ash veneer, EN 314-1. Epoxy 2.35 MPa; PVAc-D4 0.45 MPa | Water resistant (ASTM D4689 class B) | Protein + lime, biodegradable | Schwarzenbrunner 2020 doi:10.3390/polym12081745 [V]; FPL-280 [I] |
| Soy + larch tannin (10 wt %) | Plywood wet 1.04 MPa (pure soy 0 MPa); meets GB/T 9846.3 exterior | Exterior per Chinese standard | Bio; some formulations add PAE or epoxides | PMC review set (PMC10221317 etc.) [I] |
| Soy + valonea tannin | 1.07 MPa water-resistant (Class II ≥ 0.7) | Class II | Bio | [I] |
| Soy + quebracho tannin (no formaldehyde) | 0.81 MPa after 24 h cold water (control 0.62) | Interior/humid | Bio | [I] |
| Hide glue (hot) | About 25 MPa dry on maple (3600 psi, Franklin/Titebond trade test). Slightly weaker than PVA, stronger on oak (FWW 2007) | Hygroscopic; redissolves in humidity extremes; reversible with heat and water | Protein, biodegradable; repairable | FWW 1998, 2007 [I]; JAIC 2004 [I] |
| Lignin thermoplastic film | Peel 179 N (veneer-textile) | Lost bond by 28 d at 70 °C humid | Bio | Kaya 2026 [V] |

- **Laser char effect.** Laser-cut oak glued with PVA reached 75 % of sawn-joint strength (McMillin & Huber 1985, Forest Prod J 35(1):23 [I]). Laser-cut beech also lost strength significantly (J Renew Mater 2023 11(8) [I]). Light sanding or cleaning is needed before gluing laser edges.
- **Laser-cut finger joints in plywood** are glued mostly on end grain and plies. No quantitative glued-vs-unglued study was found.

### Mechanical joinery with no glue

- **IBOIS integral joints** (§1c): dovetails and through-tenons with one degree of freedom, locking all but the assembly direction. The final key is a wedge or cross-pin [V/I].
- **Laser-cut one-piece wedge tenon** (Hackaday 2023) [I] and CNC panel joinery patterns such as bulbed snap joints (Make "CNC Panel Joinery Notebook") [I]. These are geometry ideas; reimplement rather than copy, and check licences.
- **Dowels, pins, keys:** hardwood, or bamboo for a bio pin.
- **Linear friction or vibration wood welding (binderless)**
  - Meets EN 205-D1, interior only, low water resistance. Higher pressure (2.75 → 3.75 MPa) improves it (Gfeller et al. 2004 Holzforschung; Pizzi reviews; https://www.research.unipd.it/bitstream/11577/2573973/1/Gfeller%20et%20al_2004.pdf [I]).
  - It needs solid wood and a welding rig. It is unproven on thin plywood whose glue lines are thermoset [A].
- **Strength vs epoxy:** no head-to-head test was found. [A] Unglued tab-and-slot strength is set by bearing and shear-out of the tab, not by bond area. With wedges, it carries the low loads of a kit box. Its stiffness depends on fit tolerance, and laser kerf about 0.15 mm must be compensated.

## 5. Plywood vs PLA box (about 300 × 200 × 100 mm open tray; 0.16 m² of wall + base) [D unless noted]

| Property | Birch plywood 6 mm (4 mm) | PLA printed, 2-3 mm solid walls | Notes |
|---|---|---|---|
| Density | 680-700 kg/m³ [V Grasos 0.70 g/cm³] | 1240 kg/m³ [V NatureWorks 4043D TDS 2015] | |
| Mass | 0.65 kg (0.44 kg) [D] | 0.40 kg (2 mm) to 0.60 kg (3 mm) [D] | Similar mass |
| E (bending) | About 8-9 GPa along the face grain [V Grasos]; lower across the grain | 3.6-3.8 GPa moulded [V TDS]; printed about 2.5-3.5 GPa, anisotropic [A] | |
| Wall bending stiffness ∝ E·t³ per width | 6 mm: 8e9·216e-9 = 1730 N·m | 3 mm: 3e9·27e-9 = 81 N·m | Plywood about 20× stiffer at about the same mass [D] |
| Impact / drop | Cross-laminated veneers resist crack running; damage is local edge crush or splinter [A] | Notched Izod 16 J/m (moulded, brittle) [V TDS]. Printed PLA is brittle out of plane and splits along layers [I TMU 2020] | Plywood is better [A]; no drop-test data for either box type |
| Wear at the robot grip lip | Laser-cut edge is charred end grain with glue lines, which crush and fray [A]. Sol-gel or wax edge treatment helps [A] | Printed lip wears and can be reprinted; brittle chipping risk [A] | **Unknown for both**; make the lip a replaceable insert |
| Moisture | Swells; plywood kdef 0.8 in service class 1 (EN 1995-1-1 Table 3.2) [A from memory, unverified]. Glue type limits exterior use | Hydrolyses: at 25 °C / 98 % RH over 130 d, 75 % decrease (likely molecular weight) and 45 % tensile loss; small effect at lower RH [I agris packaging-film study] | Both fine indoors at ≤ 60 % RH [A] |
| Creep under stacking | kmod 0.60 for permanent load (plywood, SC1) [I Galway EC5 handbook]. Fatigue anchor ≥ 10^6 cycles at 30 % MOR [I] | Tg 55-60 °C, HDT 55 °C at 0.45 MPa [V TDS]. Measurable flexural creep below Tg; aging-dependent [I Fischbach & Weinberg 2023, doi:10.1007/978-3-031-39070-8_7] | Stack stress is tiny: 10 boxes × 5 kg on a 6 mm × 1 m perimeter ≈ 0.08 MPa [D]. Wall buckling and lip bending govern. PLA must stay well below 40 °C (no hot vans or attics) [A] |
| Fabrication time | Laser: about 5-6 m of cut incl. finger joints. 6 mm at 6-10 mm/s is about 10-16 min; 3-4 mm at 20-30 mm/s is about 4 min. Plus engraving 2-10 min [D from 60 W speeds: Thunder table 3 mm at 30 mm/s; softsolder 7.7 mm at 6 mm/s, I] | 0.4-0.6 kg at about 20-40 g/h is about 10-30 h [A/D] | Laser is about 50-100× faster |
| Material cost | About 0.16 m² of a US$40-70 1525² sheet is about US$3-5 [A prices] | 0.4-0.6 kg at about US$20/kg is about US$8-12 [A] | |
| End of life | Wood biodegrades. The PF/UF sheet glue does not; burning or landfill [A]. Bio-glued ply is fully bio | Industrially compostable; slow in soil or ambient [A]. Recyclable as thermoplastic | |

## 6. Recommendation

- **Kit boxes**
  - Laser-cut glue-free joinery: IBOIS-style tab-and-slot or through-tenon panels, locked with wedges or hardwood/bamboo pins.
  - Optional casein-lime or soy-tannin glue on the joints that seal the base. Sand or clean laser char first.
  - Sheet: 4-6 mm. Ideally bio-glued or binderless veneer laminate (link the plywood-plant arc plw); otherwise accept PF-glued birch ply as an interim, flagged.
  - Laser-engrave IDs.
  - Replaceable grip-lip insert (hardwood, or a printed PLA/PETG clip) at the robot contact.
  - Optional TEOS sol-gel or wax edge sealer at the lip and base edges.
- **Cubbies / shelf units:** same joinery at 9-12 mm. Their loads are static, so a plywood carcass with kmod 0.6 and kdef 0.8 design values is straightforward.
- **PLA:** keep it for Gridfinity bins, small inserts, grip clips and parts needing complex geometry. Avoid PLA for the load-bearing box shell: it is brittle on drops and creeps or softens near 40-55 °C.
- **Folded or kerf construction:** use only for bend-once corners. Do not use kerf hinges, or textile hinges until tested, as lids that open repeatedly.
- **Epoxy and bio-epoxy:** exclude under byproduct closure.
- **Sol-gel:** coating or modification only, not glue.

### Unknowns (test before committing)

1. Fatigue life of kerf and textile-veneer hinges. No published cycles; would need an in-house flex rig.
2. Wear and edge crush of a laser-cut plywood lip under repeated robot gripping. No data.
3. Strength and creep of unglued wedged tab-and-slot in 4-6 mm ply, including laser-kerf fit tolerance and humidity-driven loosening.
4. Availability and cost of bio-glued or binderless plywood. Commercial "formaldehyde-free" soy plywood (e.g. PureBond) uses soy + PAE, which is synthetic [A].
5. Drop tests on box geometry for both materials.
6. Whether a sol-gel edge sealer survives abrasion.
7. EN 1995-1-1 plywood kdef to be checked against the standard text.
8. Gridfinity licence: believed MIT [A, re-check before copying].

Licence flags:
- No NC designs used.
- WoodSkin and Formfurnier are patented or proprietary: principle only.
- IBOIS and Grasos are papers: facts are fine, geometry is to be regenerated.
- Hobby joint patterns (Hackaday, Make, Instructables): check each licence before copying files.
