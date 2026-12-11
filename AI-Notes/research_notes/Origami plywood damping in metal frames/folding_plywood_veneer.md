# Folding plywood and wood veneer: origami / folded-plate methods and folded-ply laminates

Researched 2026-12-11. End use in view: folded wood elements bound into steel or aluminium frames as damping and shock-absorbing parts.

Each finding is marked **[measured]** (a test result in the source), **[demonstrated]** (built or shown working, no numbers), **[claim]** (stated without a test, including patents and maker guides) or **[snippet]** (seen only in a search-result snippet, not read in full; treat as unverified).

Licences are given where checked. "Not stated" means I did not see a licence on the page I read.

## 1. Kerf-cut / living-hinge plywood

### Takeaway
The best open data is a 2026 CC BY study of 56 laser-cut kerf patterns in 3 mm and 4 mm birch plywood:
- Dense linear kerfs at about 3 mm spacing reached a radius of about 50 mm, roughly 12 to 17 times the sheet thickness.
- Strength is defect-controlled and very scattered.
- No peer-reviewed fatigue data for kerfed plywood hinges was found. The cycle counts in circulation come from uncited maker guides.

### Cited Findings
- **Citation:** Grasos, E.; Ntalos, G.; Ninikas, K. (2026). "Parametric Design Investigation and Mechanical Performance of Laser-Cut Kerf Bending in Plywood Sheets." *Applied Sciences* 16(8), 3897. doi:10.3390/app16083897. **Licence: CC BY 4.0.** — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897)
- **Material:** Russian birch plywood, EN 636-2S, bonded with phenolic WBP resin, so the adhesive is synthetic. Thicknesses were 3 mm (3 plies) and 4 mm (5 plies), at 0.70 g/cm³ and 12 % moisture content. Kerf width was 0.15 mm. — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897)
- **Patterns:** 56 patterns in six families: linear (1–5), wave/zigzag (6–11), perforated/cut-out (12–26.2), offset (27–34), meander (35–41.2) and parametric (42–42.3). Patterns 32, 35, 38, 40 and 42–42.3 were flagged as the best double-curvature candidates. — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897)
- **Radius [measured]:** "Linear kerfs with dense spacing (≈3 mm) achieved a bending radius as low as 50 mm." Radii for each pattern are only in Supplementary Table S1, which I did not read. — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897); [Preprints.org v1](https://www.preprints.org/manuscript/202603.1396)
- **Strength [measured]:** Peak force Fmax across all patterns:
  - 3 mm: mean 211.16 N, SD 175.15, range 26.80–765.61 N, CV 82.9 %.
  - 4 mm: mean 172.16 N, SD 138.27, range 19.10–587.47 N, CV 80.3 %.
  - Weibull β was about 1.3 for both thicknesses, which the authors read as defect-controlled failure.
  - Thickness had no significant effect (Mann–Whitney p = 0.216).
  - The authors conclude kerf geometry, not thickness or percentage of material removed, is the main factor.
  - Only one destructive specimen was tested per pattern. — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897)
- **Stiffness:** The estimated MOE of the uncut reference was about 8,000 MPa (3 mm) and 9,000 MPa (4 mm). No MOE was reported for the kerfed specimens. The paper states that some patterns kept "60–70 % of the original strength" but gives no uncut load reference. — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897)
- **Fatigue:** None tested. Cyclic loading, humidity and wear are listed as future work. — [MDPI](https://www.mdpi.com/2076-3417/16/8/3897)
- **[snippet] Second study:** Kerfed "lightweight" plywood lost 33–57 % of its MOR and 13–43 % of its MOE against solid plywood. Its minimum bend radius changed by only 1–35 %. — snippet attributed to [ResearchGate: "A Proposed Method to Evaluate the Effect of Changing the Kerfing Parameters upon the Static Bending Behavior of Flexible Plywood Panels Cut by Laser"](https://www.researchgate.net/publication/360168041_A_Proposed_Method_to_Evaluate_the_Effect_of_Changing_the_Kerfing_Parameters_upon_the_Static_Bending_Behavior_of_Flexible_Plywood_Panels_Cut_by_Laser). The page was not readable (403), and the snippet's attribution is uncertain.
- **[snippet] Pattern genealogy:** A kerf-pattern genealogy for single and double curvature exists. — [ResearchGate](https://www.researchgate.net/publication/345391743_Kerf_Bending_A_Genealogy_Of_Cutting_Patterns_For_Single_And_Double_Curvature)
- **[claim] Maker fatigue figures, uncited and conflicting:**
  - "1,000–10,000 cycles depending on bend angle and material quality." — [Handyloom](https://handyloom.com/laser-cutting-living-hinges/)
  - "500–1000+ bending cycles." — [Handyloom](https://handyloom.com/how-to-use-living-hinges/)
  - Living hinges are "not structural and not fatigue-proof." — [StudioMatrx](https://www.studiomatrx.org/students/digital-fabrication-robotics/living-hinges-and-joints)
  - None of these gives a test method.
- **[claim] Trade-off:** Tighter bends need more, closer and longer slots. That leaves thinner bridges, which flex more easily but fatigue faster. — [Laserbeamforge](https://laserbeamforge.com/living-hinge-laser-cut-design/)
- **Solid-wood baseline, for comparison:** USDA Agriculture Handbook 125, *Bending Solid Wood to Form* (1957, US government, public domain), rates hardwoods by the radius at which steamed 1-inch stock breaks at no more than 5 % under end pressure. [snippet] It also says thick wood must be steamed, boiled or chemically plasticised before bending. — [issuu copy of AH-125](https://issuu.com/alonsiu/docs/bending_solid_wood_to_form)
  - The rule "radius ≥ 20–30× thickness without steam or end pressure" is attributed to Gene Wengert on a forum [snippet, secondary].
  - "About 16× thickness for 75 % yield" is attributed to a USFS study [snippet, secondary]. — [FineWoodworking forum](https://www.finewoodworking.com/forum/bending-radius-of-curvature)

### Inferences
- 50 mm on 3–4 mm plywood is about R/t 12–17, so kerfing does not beat steam bending by much in R/t terms. Its advantage is that the bend is made cold and works in plywood.
- Peak force varies about 80 % between patterns, and the Weibull modulus is low (about 1.3). A kerfed hinge used as a cyclic damper would need its own fatigue programme. No published S–N data exists to design against.
- Off-the-shelf plywood uses PF or UF glue lines. A kerf hinge in commercial plywood is therefore never resin-free unless the plywood itself is self-bonded or bio-bonded.

### Gaps
- No peer-reviewed cycles-to-failure data for kerfed plywood hinges was found.
- No per-pattern minimum radius tables: the MDPI supplementary Table S1 was not read.
- No energy-dissipation or damping (loss factor) data for kerfed plywood was found.
- The current FPL Wood Handbook (FPL-GTR-282) bending chapter was not read directly.

## 2. Textile, film or elastomer hinge interlayers laminated with veneer

### Takeaway
Veneer on a flexible backing (fabric, leather, polyester film, paper, PVC) is an established patented and craft technique:
- Folds of 180° are claimed in patents.
- The only fatigue number found is about 4,436 folds before cracking, for alder veneer on PVC film, and that came from a search snippet.
- No peer-reviewed data was found on wood-on-textile hinge fatigue or the adhesives used.

### Cited Findings
- **[claim] US 5,194,310 A, "Wood surfaced foldable flexible sheet":** A thin veneer is bonded to a tear-resistant foldable backing such as polyester film or paper. The sheet "can be folded at intervals through 180 degrees." The backing carries the cross-grain tension that is the main failure mode at a fold.
  - Granted 1993, so it is now expired; I did not confirm the expiry or maintenance status on USPTO.
  - The backing is a synthetic film in the examples. — [Google Patents US5194310A](https://patents.google.com/patent/US5194310A/en)
- **[claim] US 6,254,951 B1, "Flexible wood fabric and method of manufacture" (2001):**
  - The veneer is treated, then attached "by sewing, adhesive or the like" to leather or fabric.
  - It is repeatedly creased along a line parallel to the grain, so it moves without the fibres splintering.
  - Suggested uses are hinges, wallets and shoes.
  - No cycle counts are given.
  - Term status not checked: it was filed about 1999, so it has most likely expired; verify on USPTO. — [Google Patents US6254951](https://patents.google.com/patent/US6254951)
- **[snippet] Fatigue number:** Alder veneer bonded to PVC film showed "cracks and signs of fatigue in the folding groove only … after on average 4,436 repetitions of the folding process." This is a TH Rosenheim publication record from 2021. I could not open the full text, so the title, authors and licence are unknown. — [OPUS Rosenheim export record](https://opus4.kobv.de/opus4-rosenheim/citationExport/index/download/year/2021/docId/1806/output/ris)
- **[claim] Perforated birch veneer:** Perforating birch veneer increases its deformability. Some modifications give "living hinge materials" fatigue-resistant enough for moving parts. This is from a 2020 Slovak journal issue (Acta Facultatis Xylologiae Zvolen 62(1)). — [issuu, AFXZ 62-1-2020](https://issuu.com/www.tuzvo.sk/docs/afxz_62-1-2020/s/16166517)
- **[demonstrated] Groove-fold veneer over corners:** A triangular groove that leaves a thin uncut layer of wood acts as the hinge and prevents cracking. — [US 6,214,148 (USPTO PDF)](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6214148)
- **[demonstrated] Craft and material-library examples:**
  - Foldtex: plywood laminated to canvas, scored by CNC so the canvas acts as the hinge. — [MaterialDistrict Foldtex](https://materialdistrict.com/material/foldtex/)
  - Veneer tiles glued to painted linen with 2–3 mm gaps left so the textile can fold. — [CraftHub laminated textiles](https://www.crafthub.eu/material/laminated-textiles/)
  - Wood textile tiles on fabric. — [MaterialDistrict wood textile](https://materialdistrict.com/material/wood-textile/)
  - No numbers in any of these.
- **Non-wood hinge benchmarks:** 3-D-printed multimaterial origami hinges (EPFL) were fatigue-tested, and some lasted up to several million cycles. This is useful only as a benchmark for a polymer or fibre hinge strip. — [EPFL Infoscience 276486](https://infoscience.epfl.ch/record/276486?ln=en)

### Inferences
- A "rigid veneer facets + compliant interlayer hinge" design moves fatigue out of the wood and into the interlayer and its bond line. Hinge life is then set by the textile or film and the adhesive, not by the wood.
- The documented backings are polyester, PVC, paper, leather or fabric. The adhesives are either unspecified or pressure-sensitive (synthetic). No source showed a bio-adhesive bonding veneer to textile.

### Gaps
- No peer-reviewed cycles-to-failure data for veneer on textile, or veneer on elastomer, was found.
- No data on which adhesives survive cyclic folding.
- No damping or loss-factor data for these laminates.
- The full text of the Rosenheim alder/PVC study was not obtained.

## 3. Softened, moisture-shocked, plasticised and moulded veneer

### Takeaway
The 2021 *Science* "moldable wood" work is the key measured result:
- Basswood is partially delignified with NaOH/Na₂SO₃, dried, then given a 3-minute "water shock". It then folds up to 180° without cracking and is set by air drying.
- It survived 100 fold/unfold cycles; an Al-5052 control broke after 3.
- The dried material reaches about 300 MPa tensile.
- It was moulded into a honeycomb core that, sandwiched between Al plates, carried a car.

The 2024 *Nature Communications* transparent-wood-film origami is thin-film electronics. No structural folding-cycle data was obtained for it.

### Cited Findings
- **Citation:** Xiao, S., Chen, C., Xia, Q., Liu, Y., Yao, Y., Chen, Q., Hartsfield, M., Brozena, A., Tu, K., Eichhorn, S. J., Yao, Y., Li, J., Gan, W., Shi, S. Q., Yang, V. W., Lo Ricco, M., Zhu, J. Y., Burgert, I., Luo, A., Li, T., Hu, L. (2021). "Lightweight, strong, moldable wood via cell wall engineering as a sustainable structural material." *Science* 374(6566), 465–471. doi:10.1126/science.abg9556.
  - Access: the journal version is paywalled. An accepted manuscript is on Empa DORA (green open access); no licence is stated in the PDF.
  - All numbers below are read from that manuscript. — [Science](https://www.science.org/doi/10.1126/science.abg9556); [Empa DORA accepted manuscript](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Process [measured]:**
  1. Basswood at 0.43 g/cm³ is boiled in 2.5 M NaOH plus 0.4 M Na₂SO₃ for 48 h. This removes about 55 % of the lignin and about 67 % of the hemicellulose.
  2. The wood is rinsed (about 300 wt % water), then air dried for about 30 h to the "Shrunken Wood" state (about 12 wt % water).
  3. It is immersed in water for 3 min (the "water shock"), giving "Moldable Wood" at about 100 wt % water.
  4. It is folded or moulded, then set by air drying.
  - The process was also shown on balsa, walnut, elm and paulownia.
  - No adhesive is involved in the forming. — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Folding [measured]:**
  - The material can be "folded, even up to 180˚ without cracking" when the fibres run parallel to the fold direction.
  - A control without the water shock, at the same water content, fractures when folded.
  - The shape holds after drying. Corrugated, honeycomb and star shapes are shown.
  - After 100 fold/unfold cycles, no fibres peeled away from the folded corners; Al-5052 broke after 3 cycles.
  - No bend radius is given numerically in the text I read.
  - The 100 cycles were done in the wet, mouldable state. This is a forming-durability test, not fatigue of the dried part. — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Properties after drying [measured]:**
  - Tensile strength about 300 MPa and compressive strength 60 MPa along the grain, about 6× and 2× the raw wood.
  - Density about 0.75 g/cm³.
  - Specific tensile strength about 5× that of Al-5052, which is 84.4 MPa/(g/cm³). — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Honeycomb core and Al sandwich [measured]:**
  - The moulded wood honeycomb unit reached a specific compressive strength of 51.6 MPa/(g/cm³), against 46.8 for an Al-5052 honeycomb unit.
  - Sandwiched between two Al plates, the core gave 9.1 MPa compressive strength and 91.0 MPa/(g/cm³) specific compressive strength. The Al-5052 honeycomb sandwich gave 70.9.
  - The sandwich supported a 1,588 kg car, which is 1,526× the core's own weight.
  - The core was made from rotary-cut veneer. The sandwich was 82 × 75 × 17 mm.
  - How the core was bonded to the Al plates was not found in the text I grepped. — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Moisture [measured]:** A polyurethane surface coating was used to stabilise the parts against moisture. The test was 20 °C and 95 % RH for 2 months (fig. S18). Uncoated moisture stability is therefore a concern, and the stabiliser is a synthetic coating. — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Correction to the brief:** The search found no 2024 Nature paper on water-shocked wood. The water-shock work is the 2021 *Science* paper above. — [UMD MSE news](https://mse.umd.edu/release/moldable-wood-from-water-shock-process); [Wikipedia: Moldable wood](https://en.wikipedia.org/wiki/Moldable_wood)
- **Transparent wood film origami [demonstrated]:**
  - Citation: Ma, H., Liu, C., Yang, Z., Wu, S., Jiao, Y., Feng, X., Xu, B., Ou, R., Mei, C., Xu, Z., Lyu, J., Xie, Y., Fu, Q. (2024). "Programmable and flexible wood-based origami electronics." *Nature Communications* 15. doi:10.1038/s41467-024-53708-1. Nature Communications is fully open access, normally CC BY 4.0, but I did not confirm this article's licence.
  - Wood veneer is turned into a transparent wood film with 393 MPa tensile strength and folded into set shapes for sensors and electronics.
  - The search summary described the process as delignification, hemicellulose removal (softening) and densification.
  - No folding-cycle count was obtained; the full text did not load. — [RePEc record](https://ideas.repec.org/a/nat/natcom/v15y2024i1d10.1038_s41467-024-53708-1.html); [Nature](https://www.nature.com/articles/s41467-024-53708-1)
- **[claim] Ammonia plasticising:** Wood must be impregnated with substantially anhydrous ammonia. Aqueous ammonia and gaseous ammonia at atmospheric pressure are not effective. — [US 3,282,313 A (expired)](https://patents.google.com/patent/US3282313); see also [US 3,788,929 A, "Method for plasticizing wood" (expired)](https://patents.google.com/patent/US3788929A/enExample)
- **Steaming time conflict:** Lee Valley says 1 h per inch of thickness; a USFS study used 20 min per inch. — [Lee Valley booklet](https://assets.leevalley.com/Original\10105\31161-steam-bending-instruction-booklet-c-01-fr.pdf); [snippet via search, USFS]

### Inferences
- Moldable wood is the most direct route to binder-free folded wood plies. It uses no adhesive, takes 180° folds and holds shape after drying, so it suits making folded or corrugated cores.
- Its chemistry (hot NaOH/Na₂SO₃) is pulping chemistry, and its moisture stability relied on PU. These need checking against the project's byproduct-closure and resin-avoidance rules before adoption.
- None of these sources tests dried folded parts under cyclic or impact loads. Damping behaviour is unknown.

### Gaps
- No numerical minimum bend radius for moldable wood was found in the main text. It may be in supplementary figs. S9–S10, which were not read.
- No fatigue data for the dried, folded state.
- No impact or energy-absorption data for the honeycomb.
- The Nature Comms 2024 licence and folding-cycle data were not confirmed.
- No measured radii for steam-bent or ammonia-plasticised veneer specifically.

## 4. Timber folded-plate structures (EPFL IBOIS)

### Takeaway
IBOIS built and load-tested folded-plate structures from 21 mm Kerto-Q LVL and 12 mm birch plywood using CNC integral joints (dovetail, tab-and-slot, through-tenon), with and without adhesive:
- Adhesive joints were the stiffest.
- Closed-slot tab-and-slot joints were the strongest and more ductile.
- Spans were 3 m and 3.25 m for the tested prototypes.

### Cited Findings
- **Large-scale test citation:** Stitic, A., Robeller, C., Weinand, Y. (c. 2018). "Experimental Investigation of the Influence of Integral Mechanical Attachments on Structural Behaviour of Timber Folded Surface Structures." Hosted on Infoscience as "Stitic et al. TWST 2018"; I did not confirm the venue or DOI from the PDF. Licence not stated. — [EPFL Infoscience PDF](https://infoscience.epfl.ch/record/233017/files/Stitic%20et%20al.%20TWST%202018.pdf?version=1)
- **Test set-up [measured]:**
  - The structures spanned 3 m transversely and were 1.5 m long.
  - Panels were 21 mm Kerto-Q LVL: seven 3 mm spruce peeled-veneer plies, with one fifth of them cross-laminated.
  - Load approximated a uniformly distributed surface load. 10 kN total was equivalent to 2.63 kN/m².
  - Three groups were tested: mitre joint with adhesive, open-slot multiple tab-and-slot joints (MTSJ), and closed-slot MTSJ. — [Infoscience PDF](https://infoscience.epfl.ch/record/233017/files/Stitic%20et%20al.%20TWST%202018.pdf?version=1)
- **Results, Table 2 [measured]:** The column order is inferred as adhesive / open slot / closed slot. That order matches the abstract's statement that adhesive was stiffest and closed slot strongest.

  | Quantity | Adhesive | Open slot | Closed slot |
  |---|---|---|---|
  | Linear-region stiffness (kN/mm) | 3.67 | 1.65 | 2.69 |
  | Load at SLS (kN) | 35.44 | 15.97 | 25.99 |
  | Load at elastic limit (kN) | 58.51 | 38.46 | 68.44 |
  | Mean maximum strength (kN) | 79.45 | 61.86 | 100.91 |

  - Closed slot MTSJ "provide additional ductility to the global system" by transferring edge forces mainly in compression.
  - Open slot joints "cannot provide sufficiently reliable structural behaviour."
  - The type of adhesive used was not extracted. — [Infoscience PDF](https://infoscience.epfl.ch/record/233017/files/Stitic%20et%20al.%20TWST%202018.pdf?version=1)
- **Double through-tenon citation:** Robeller, C., Weinand, Y. (2016). "Fabrication-Aware Design of Timber Folded Plate Shells with Double Through Tenon Joints." In Reinhardt, D., Saunders, R., Burry, J. (eds.), *Robotic Fabrication in Architecture, Art and Design 2016*, Springer, doi:10.1007/978-3-319-26378-6_12. Licence not stated. — [Infoscience PDF](https://infoscience.epfl.ch/record/215833/files/Double-Layered-Folded-Plate-Shell.pdf?version=1); [Springer](https://rd.springer.com/chapter/10.1007/978-3-319-26378-6_12)
- **Arch prototype [measured]:**
  - Span 3,250 mm, width 295 mm, weight 82 kg.
  - 9-layer 12 mm birch plywood, double-layer with offset 4t, span-to-rise ratio 9.
  - Assembled only with through-tenon joints, with no adhesive.
  - Load test: 0.84 kN was applied in eight 120 N steps and removed, in two cycles. At 0.8 kN, about the structure's self-weight, midspan deflection was 12.1 mm in cycle 1 and 12.3 mm in cycle 2.
  - Small-scale laser-cut prototypes were also made.
  - The method allows LVL up to t = 38 mm and 3-D plate rotations up to 45°.
  - A design study used a 10 m span with span-to-rise 3. This is a design, not a build. — [Infoscience PDF](https://infoscience.epfl.ch/record/215833/files/Double-Layered-Folded-Plate-Shell.pdf?version=1)
- **Integral joints thesis:** Robeller's 2015 EPFL thesis on CNC integral joints started from a hybrid of integral joints plus adhesive and moved to fully integral attachment with no adhesive. The funder was NCCR Digital Fabrication. — [IBOIS research page](https://www.epfl.ch/labs/ibois/research/previousresearch/integral-mechanical-attachment); [Infoscience record 205759](https://infoscience.epfl.ch/record/205759)
- **[snippet] Interlocking Folded Plate paper:** A 21 mm Kerto-Q LVL folded plate with single-degree-of-freedom dovetail joints and no adhesive, with a span over 3 m. This was in *International Journal of Space Structures* 30(2) (2015); it also cites the IBOIS Curved Folded Wood Pavilion 2013 (CLT with dovetails). — [ResearchGate](https://www.researchgate.net/publication/282420154_Interlocking_Folded_Plate_-_Integral_Mechanical_Attachment_for_Structural_Wood_Panels)
- **[snippet] Built projects:** The Chapelle St-Loup folded-plate structure is described as 9 m span in CLT panels. A 16–20 m span figure circulates for the Vidy theatre (double-layer system), but I could not verify it. — [fourthdoor review](http://www.fourthdoor.co.uk/unstructured/unstructured_09/extra/ibois_vidy_theatre.php)
- **Hani Buri's origami thesis:** His 2010 EPFL thesis, *Origami – Folded Plate Structures*, supervised by Weinand, is the geometric basis for this work. I did not read it, so no prototype numbers are given. — [IBOIS thesis list](https://www.epfl.ch/labs/ibois/publications/thesis/)
- **Joint-level work:** There are also through-tenon flatwise-load tests (Rezaei Rad et al.) and a 2019 EPFL report on tension, shear and compression tests of through-tenon joints. These were not read. — [Infoscience report](https://infoscience.epfl.ch/record/265676/files/ReportFinal_15052019.pdf?version=1)

### Inferences
- These structures are rigid plates joined at fixed dihedral angles, not folding hinges. Their relevance to damping is the integral wood–wood joint: closed-slot MTSJ showed ductility and a progressive failure.
- The panels are LVL and plywood, so they still contain PF or MUF glue lines inside each panel, even where the joints themselves use no adhesive.
- I found no IBOIS demonstration of a true Miura or Yoshimura pattern in plywood with measured stiffness. Buri's thesis is the likely place to look.

### Gaps
- Buri thesis prototypes (Miura or Yoshimura in plywood, scale) were not read.
- No damping, cyclic or dynamic data was found for any timber folded plate.
- The Chapelle St-Loup and Vidy theatre spans are unverified.

## 5. Layering or nesting folded plies into thicker laminates; folded, corrugated and honeycomb wood cores

### Takeaway
Corrugated veneer cores and veneer honeycomb cores with wood faces are demonstrated and tested. Moulded-wood honeycomb has also been sandwiched between aluminium plates (section 3).

All the wood-core sandwiches found rely on a resin: epoxy or an unspecified cold-set resin. I found no paper that nests several folded veneer plies into one thicker folded laminate.

### Cited Findings
- **Corrugated veneer core [measured]:**
  - Citation: Mohammadabadi, M., Miller, J., Street, J., Kim, Y., Ragon, K. (2023). "Wood-based corrugated core sandwich panels manufactured using a wooden mold." *BioResources* 18(2), 3033–3043. doi:10.15376/biores.18.2.3033-3043. Licence not stated on the page; BioResources is free to read.
  - Veneers were brushed with a cold-setting resin (type not given) and cold-pressed in a matched-die mould of MDO plywood cut on a table saw.
  - The mould was designed for 6.35 mm wall thickness. Faces were cross-laminated veneer.
  - Four-point bending stiffness was 272 % higher than flat panels from the same veneer stacking. No absolute values were in the text read. — [BioResources](https://bioresources.cnr.ncsu.edu/resources/wood-based-corrugated-core-sandwich-panels-manufactured-using-a-wooden-mold/)
- **[snippet] Second corrugated-core study:** Using veneers gave a 107 % higher normalised maximum bending moment than flat panels. It is unclear whether this is the same group's study. — [Semantic Scholar entry](https://www.semanticscholar.org/paper/Wood-based-corrugated-core-sandwich-panels-using-a-Mohammadabadi-Miller/d2fdbbc1cc48a1507bd384098759a056078c5112)
- **[snippet] Corrugated plywood core:** Plywood faces were epoxy-bonded along the contact lines and tested in flatwise compression and bending. — [ResearchGate](https://www.researchgate.net/publication/327876293_Experimental_investigation_of_the_static_behaviour_of_a_corrugated_plywood_sandwich_core)
- **[snippet] Prismatic beech core:** Faces of three 1.4 mm beech veneers with two glue lines, with a beech core, studied for "energy absorbing capabilities." The page returned 403, so no numbers. — [ResearchGate](https://www.researchgate.net/publication/336283027_Wooden_sandwich_panels_with_prismatic_core_-_Energy_absorbing_capabilities)
- **[snippet] Hollow 3-ply veneer core:** Core density 118 kg/m³, a 77 % reduction from the veneer density, optimised for out-of-plane shear and bending. — [ScienceDirect, Composites Sci. Tech. (2010)](https://www.sciencedirect.com/science/article/abs/pii/S0266353810004793)
- **[snippet] Spruce veneer honeycomb:** A 2015 *Mokuzai Gakkaishi* paper corrugated thin spruce veneer into honeycomb elements. A finer wave gave higher core density and compressive strength, and higher strength came from smaller curvature with thicker veneer. — [J-STAGE, Mokuzai Gakkaishi 61(4)](https://www.jstage.jst.go.jp/article/jwrs/61/4/61_268/_article/-char/en)
- **[snippet] Review and impact absorption:** A review states that the energy absorption of wood-based sandwich structures was comparable with aluminium honeycomb sandwich. Another study found sandwich panels absorb impact energy better than solid panels because of the corrugated core geometry. — [ResearchGate: Wood-based sandwich panels: a review](https://www.researchgate.net/publication/355879946_WOOD-BASED_SANDWICH_PANELS_A_REVIEW); [NSF PAR](https://par.nsf.gov/servlets/purl/10077609)
- **[measured] Wood honeycomb in an aluminium sandwich:** See section 3 (Xiao et al. 2021): 9.1 MPa compressive strength, carrying a 1,588 kg car. This is the closest match found to "wood in an aluminium assembly". — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)

### Inferences
- The corrugated veneer core is in effect a stack of plies folded together in one mould. Multi-ply corrugation is therefore the nearest demonstrated form of "layered folded plies". Separately folded plies nested afterwards were not found.
- The matched wooden mould with cold-set resin could take a moldable-wood or self-bonding route instead, but no source shows that.

### Gaps
- No demonstrated Miura-ori or other origami folded core made of wood veneer was found.
- No nested multi-layer folded veneer laminate.
- No crush, specific-energy-absorption or damping-loss data for wood folded cores was read in full.
- No bio-adhesive or binderless wood sandwich core was found.

## 6. Binderless and bio-adhesive bonding for hinges and laminates

### Takeaway
Self-bonding of veneers by hot pressing and wood welding (friction or ultrasonic) are demonstrated adhesive-free routes. Both rely on lignin and hemicellulose softening and on furfural or phenolic chemistry at the bond line.

Neither produces a flexible hinge. Both give rigid, densified bonds. No source was found on lignin, protein, tannin or starch adhesives bonding veneer to a textile hinge.

### Cited Findings
- **Self-bonding of beech veneers:** Cristescu, C., doctoral thesis, Luleå University of Technology, available on DiVA. Hot-pressing five veneer layers gives a self-bonded, compressed, densified board, with lignin fragments enriched in the bond line. The full text timed out, so no MPa values were obtained. — [DiVA PDF](https://www.diva-portal.org/smash/get/diva2:991322/FULLTEXT01.pdf)
- **[snippet] Birch self-bonding:** For birch veneer, hot-pressing temperature and time had a substantial effect, and longer pressing raised tensile-shear strength. This is from an Aalto University thesis. — [Aaltodoc](https://aaltodoc.aalto.fi/server/api/core/bitstreams/31a8a862-ca67-44a6-8100-e65f5a6d8af2/content)
- **Bond chemistry:** Furfurals and phenols in self-bonded laminated boards were measured by Cristescu and Karlsson in *BioResources* 8(3), 4056 (2013). — [BioResources](https://bioresources.cnr.ncsu.edu/resources/changes-in-content-of-furfurals-and-phenols-in-self-bonded-laminated-boards/)
- **[snippet] Review of adhesiveless bonding:** In both hot pressing and wood welding, lignin melts and resolidifies to form durable bonds. Frictional heat melts lignin and hemicellulose into a matrix that sets on cooling. Ultrasonic welding of thin veneer filaments is described as recent and promising. — [BioResources review: Adhesiveless bonding of wood – a review with a focus on wood welding](https://bioresources.cnr.ncsu.edu/resources/adhesiveless-bonding-of-wood-a-review-with-a-focus-on-wood-welding/)
- **Friction welding of wood:** There is an early paper on joining wood by friction welding. — [ResearchGate: "Joining wood by friction welding"](https://www.researchgate.net/publication/37453584_Joining_wood_by_friction_welding)
- **Adhesive-free folding:** Moldable wood (section 3) folds and sets with no adhesive. — [Empa DORA](https://www.dora.lib4ri.ch/empa/islandora/object/empa:27644/datastream/PDF2/Xiao-2021-Lightweight,_strong,_moldable_wood_via-(accepted_version).pdf)
- **Adhesive-free joints:** IBOIS integral joints need no adhesive at the plate joints (section 4). Adhesive mitres were stiffer, but closed-slot joints were stronger. — [Infoscience PDF](https://infoscience.epfl.ch/record/233017/files/Stitic%20et%20al.%20TWST%202018.pdf?version=1)

### Which methods depend on synthetic resins
- Commercial kerf plywood: PF (WBP).
- Kerto LVL: PF.
- Corrugated-core sandwiches: epoxy, or an unspecified cold-set resin.
- US 5,194,310: polyester-film backing.
- Rosenheim study: PVC film.
- Moldable wood: polyurethane coating used for moisture stability.

### Inferences
- A fully resin-free folded damper seems possible only by combining existing pieces:
  - self-bonded or welded veneer stacks for rigid facets,
  - moldable or steam-softened veneer for the folds,
  - integral (geometric) joints to the metal frame.
- No source demonstrates that combination.
- A flexible hinge interlayer without synthetics, such as natural-fibre textile with a protein or starch glue, is undocumented in what I found.

### Gaps
- Not searched in depth for lack of tool budget: lignin, protein (soy), tannin and starch adhesive data for veneer laminates. A follow-up search is needed.
- No measured MPa values for self-bonded veneer were obtained. The Cristescu thesis full text timed out.
- No cyclic or water-soak durability of welded or self-bonded veneer under flexing.
- Patent expiry for US 5,194,310 and US 6,254,951 was not checked on USPTO.
