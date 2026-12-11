# Origami energy absorbers and vibration isolators (with attention to wood, paper and natural-fibre versions)

Research date: 2026-12-11. Budget-limited sweep (about 18 tool calls). Each finding is marked **[MEASURED]** (physical test), **[SIM]** (simulation or analysis only), **[MIXED]** (test plus simulation, where the summary does not separate which number came from which), or **[CLAIM]** (stated without data seen). Licence or access is given where it was checked. "Licence not checked" means it was not verified in this session.

## 1. Origami crash boxes and tubes (Miura, Yoshimura, Kresling, waterbomb, Ma & You pre-folded tubes): SEA, CFE, peak-force reduction, materials

### Takeaway
A pre-folded diamond-mode ("origami crash box") pattern on a thin-walled metal tube reliably lowers the initial peak force (by about 14–68 % across the studies found) and usually raises energy per unit mass (by about 29–107 %). However, the gain depends on staying below a critical pre-fold angle, and one 2025 design cut the peak force while SEA and CFE fell. Every crash-box result found is in metal (brass, steel, aluminium) or CFRP. None of the crash boxes found was made of wood.

### Cited Findings
- **Ma J., Dai H., Shi M., Yuan L., Chen Y., You Z. (2019).** "Quasi-static axial crushing of hexagonal origami crash boxes as energy absorption devices." *Mechanical Sciences* 10, 133–143. doi:10.5194/ms-10-133-2019. **Licence CC BY 4.0 (open).** **[MEASURED + SIM]**
  - Brass CuZn40, 0.3 mm wall, H = 120 mm, side b = 40 mm, six diamond lobes per layer.
  - Quasi-static crush at 5 mm/min to 80 mm, three specimens per case, plus Abaqus/Explicit shells.
  - CB-30-155 compared with a plain hexagonal tube: initial peak force −19.02 %, SEA +29.27 %. Test and FE SEA agree within 8.11 % (plain tube) and 6.81 % (origami tube).
  - Optimal uniform case CB-24-168: SEA +68.29 %, peak force −13.91 %. The summary does not show whether this number is from the test or the FE model.
  - Absolute SEA (kJ/kg), mean force and CFE are in the paper's Tables 1–3 and XLSX files, which were not rendered when fetched.
  - [Copernicus](https://ms.copernicus.org/articles/10/133/2019/)
- **Ma & You pre-folded square tubes.**
  - Ma J. & You Z., "Energy absorption of thin-walled square tubes with a prefolded origami pattern — Part I: geometry and numerical simulation", *J. Appl. Mech.* 81(1):011003 (2014). ASME paywall; not fetched.
  - Jiayao Ma's Oxford thesis abstract: the complete diamond mode gives "over 50% increase in the mean crushing force and about 30% reduction in the peak force" in a single design, compared with a conventional square tube of the same surface area and wall thickness. [ORA / Oxford thesis](https://eng.ox.ac.uk/media/8615/ma.pdf); [ORA record](https://ora.ox.ac.uk/objects/uuid:e849f3a4-77f8-4342-9831-4bc35c7005a6)
  - Hou et al. (2015) quotes the same work as "peak force reduced over 20% and the mean crushing force increased over 50%". This is a secondary citation, and it conflicts slightly with the thesis's ~30 %. [Scribd copy of Hou 2015](https://www.scribd.com/document/733003684/hou2015)
  - The original 2014 Part I is mainly simulation. Tests appear in later work by the group.
- **"Quasi-static impact of origami crash boxes with various profiles"** (*Thin-Walled Structures*, 2019, ScienceDirect S0263823119300047; paywalled). The optimal design gives up to +107.1 % energy absorption per unit mass and up to −68.3 % initial peak force compared with a conventional crash box. **[SIM/MIXED; not verified from full text]** [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0263823119300047)
- **Octagonal multi-layered origami tubes** (*Int. J. Crashworthiness* 28(4), 2022; paywalled). At the SEA of a conventional octagonal tube, the initial peak force falls by about 55 %. **[SIM/MIXED]** [T&F](https://www.tandfonline.com/doi/abs/10.1080/13588265.2022.2109765)
- **Ning H., Chen X., Liu Z., Lei Z., Wang Q. (2025).** "Energy absorption of thin-walled tubes with a pre-folded origami-inspired structure." *Advances in Mechanical Engineering* (SAGE), doi:10.1177/16878132251330663. This SAGE journal is normally open access (CC BY), but the licence was not checked here. **[MEASURED + SIM]** [SAGE](https://journals.sagepub.com/doi/10.1177/16878132251330663)
  - Against a square tube of equal mass: peak force −41.09 %, mean crushing force +24.02 %, **SEA −1.57 %**, and the force-uniformity index (CFE) −52.52 %.
  - The trade-off is real: lowering the peak does not always raise SEA.
- **CFRP origami crash box for Formula Student** (*J. Compos. Sci.* 8(6):224, 2024, doi:10.3390/jcs8060224; MDPI, normally CC BY 4.0, licence not checked). Reported energy absorption capacity is 7400 J. The hybrid tube absorbs about 58.64 % more energy than the single composite tube. **[MEASURED + SIM]** [MDPI DOI](https://doi.org/10.3390/jcs8060224)

### Inferences
- In metal tubes, the origami pre-fold mainly works as a buckling trigger. It turns the first collapse into a geometric fold, which flattens the first force spike.
- Because the trigger lowers the peak, it also lowers the stiffness of the element right at the start of loading. For a plywood insert this is acceptable only if the insert sits **in parallel with** the steel/aluminium load path, not in series with it. This is my inference from the drop in initial peak force; the studies did not test this.
- None of the crash-box studies found used wood, plywood or natural fibre. Numbers for wood would have to come from tests.

### Gaps
- Original Ma & You 2014 Part I/II numbers (ASME, paywalled) were not retrieved first-hand.
- Absolute SEA (kJ/kg) and CFE for the Copernicus brass boxes sit in data tables that were not read.
- Kresling, Yoshimura and waterbomb crash-tube numbers with tests were not reached in this sweep.
- No measured SEA was found for an origami tube made of plywood, veneer or bamboo.

## 2. QZS and multistable origami vibration isolators: isolation band, transmissibility, load range

### Takeaway
Kresling and stacked-Miura quasi-zero-stiffness (QZS) isolators have been built and tested, almost always as **metal or 3D-printed truss-and-spring analogues** of the fold pattern, not as folded sheet. Reported benefits are a lower isolation onset frequency (on the order of a third lower) and lower peak transmissibility. A key measured caveat is that the isolation band depends on amplitude, and so does the payload window. QZS works only near one design load.

### Cited Findings
- **Ishida S. (PI), KAKENHI 17K18166 (2017–2021), Meiji University.** Final report: "Shape Optimization and Performance Evaluation of Vibration-proof Mechanism Using Origami-inspired Structures". **[MEASURED, no numbers in report summary]** [KAKEN](https://kaken.nii.ac.jp/en/report/KAKENHI-PROJECT-17K18166/17K18166seika)
  - Bistable Kresling-type (torsional buckling pattern) structures were built from **metallic trusses + coil springs** and tested by excitation.
  - "The effective isolation frequency range depended on the vibration amplitude."
  - Repositioning a central coil spring improved the payload range.
  - An air-spring variant was studied numerically only.
- **Earlier Ishida work** (*Trans. JSME*, 2014, DOAJ-indexed, open). Numerical study: a Kresling-type structure with added linear springs isolates vibration around the region where the total spring is near zero stiffness. **[SIM]** [DOAJ](https://doaj.org/article/1c8dc5716223441bb19765af1229032a)
  - A related 2017 *Smart Mater. Struct.* paper (doi:10.1088/1361-665X/ab143c is a different SMS paper hosted on NSF PAR; not parsed) was not read.
- **Ye K., Ji J.C., Fitch R. (2023).** "Further investigation and experimental study of an origami structure-based quasi-zero-stiffness vibration isolator." *Int. J. Non-Linear Mech.* 157, 104554. doi:10.1016/j.ijnonlinmec.2023.104554. **Closed access.** **[MEASURED prototype]** [UTS OPUS](https://opus.lib.uts.edu.au/handle/10453/173044)
  - Truss-spring stacked Miura-ori (TS-SMO).
  - The abstract claims high static stiffness with an ultra-low resonance frequency. A prototype was built and tested against a linear isolator.
  - Numeric transmissibility and payload values are not in the abstract.
  - Ye et al. 2021 (*MSSP*) is the predecessor. [search lead via UTS](https://opus.lib.uts.edu.au/bitstream/10453/158384/3/2-s2.0-85114020406%20%20AM.pdf)
- **Conical Kresling QZS isolator** (ScienceDirect S235201242401467X, 2024, paywalled). Two symmetric conical Kresling units plus an axial spring. Reported: initial isolation frequency 36.78 % lower than a non-QZS system, and peak transmissibility 3.81 dB lower. **[SIM/MIXED; not confirmed which]** [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S235201242401467X); [ResearchGate](https://www.researchgate.net/publication/384447966_A_quasi-zero-stiffness_vibration_isolator_inspired_by_Kresling_origami)
- **One/two-stage origami QZS isolator** (*Int. J. Mech. Sci.*, 2025, S0020740325001262, paywalled). Reported peak frequency as low as 4 Hz and "peak transmissibility below 0.38 dB". **[unverified whether measured]** [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0020740325001262)
- **Origami axial–torsional QZS isolator** (*Aerospace Sci. Technol.*, 2023, S1270963823003358). Harmonic-balance analysis plus rigid-body dynamics simulation. **[SIM]** [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S1270963823003358)
- **Kresling–Yoshimura hybrid meta-structure** (*MSSP*, 2024, S0888327024008859). Quasi-static compression tests show QZS, and a **friction mechanism** was added for isolation. **[MEASURED static]** [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0888327024008859)
- **Permanent-magnet hybrid Kresling isolator** (*Int. J. Struct. Stab. Dyn.*, World Scientific, 2025). Lower force transmissibility than a linear system over a wider band, but it "does not perform well under strong excitations". [World Scientific](https://www.worldscientific.com/doi/10.1142/S0219455425501214)
- **Zippo et al. (2024)**, *Vibration* (MDPI, open; licence not checked). Kresling-module suspension tested experimentally. [UNIMORE PDF](https://iris.unimore.it//retrieve/handle/11380/1370088/732150/vibration-07-00058-v2_red_siz.pdf)

### Inferences
- QZS isolators are tuned to one static load. A plywood insert inside a steel frame does not carry a defined isolated mass, so QZS isolation is probably a poor fit for anti-ringing inserts. The better fit is likely damping that dissipates energy (friction or viscoelastic loss in parallel with the frame) rather than isolation.
- The demonstrated isolators are metal truss + spring analogues. Folded sheet, and especially folded wood, has not been shown to hold a QZS plateau over repeated cycles.

### Gaps
- No measured transmissibility curve with numbers (Hz band, dB, payload in N or kg) was read first-hand in this sweep. Full texts are paywalled.
- No paper, cardboard or wood QZS isolator was found.

## 3. Tunable stiffness/damping metamaterials; how folding adds damping

### Takeaway
Folding adds energy loss mainly through **plastic or viscoelastic hysteresis concentrated in the creases**, and through **friction** where facets or added parts slide. Measured damping is often higher than models predict, and the hysteresis can be designed up or down through how the crease is made.

### Cited Findings
- **Compliant origami robot leg** (arXiv 1910.13584, 2019; arXiv licence not checked). Cyclic compression to 40 mm for 2000 cycles showed hysteresis: loading took more energy than unloading, and the difference was dissipated as heat. **[MEASURED]** [arXiv](https://arxiv.org/pdf/1910.13584)
- **TMP origami jumping robot** (arXiv 2010.13942; also core.ac.uk). Plastic deformation concentrated at creases causes "significant hysteresis". The PALEO creasing method reduces it by keeping creases stress-free and the material elastic. The crease-making method is therefore a design control for damping. **[MEASURED]** [arXiv](https://arxiv.org/pdf/2010.13942)
- **Waterbomb origami dynamics** (arXiv 2006.05968). Crease torsional stiffness and damping coefficients were identified from frequency-response tests. Measured damping was **higher than the model predicted**. **[MEASURED]** [arXiv](https://arxiv.org/pdf/2006.05968)
- **Tachi–Miura polyhedron bellows** (PMC3780822, open on PMC; licence not checked). The gap between compression work and crease bending energy is attributed to dissipation and modelled with an extended Hamilton's principle. **[MEASURED + analysis]** [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3780822)
- **Kresling–Yoshimura isolator.** An added friction mechanism is used for isolation (see §2). [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0888327024008859)
- **CF/Nylon origami hybrids.** Only a study plan to measure viscoelastic hysteresis at different strain rates; no results. **[CLAIM / proposal]** [Khazna](https://khazna.ku.ac.ae/en/publications/resilient-behavior-of-additive-manufactured-cfnylon-origami-hybri/)

### Inferences
- In folded plywood, the crease will usually be a glued flexible joint, a fabric/veneer living hinge, or a kerf. That joint is the natural place to put damping, for example a viscoelastic glue line or rubber/cork hinge. The rigid panels then keep their stiffness.
- Hysteresis from plastic crease yield is one-shot (crash). Viscoelastic or friction hysteresis repeats (anti-ringing).

### Gaps
- Not retrieved this session:
  - Zhai, Wang & Jiang 2018, "Origami-inspired, on-demand deployable and collapsible mechanical metamaterials with tunable stiffness", *Nat. Commun.* 9:3784 (believed CC BY; the fetch was blocked by a login redirect, so licence and numbers are unverified).
  - Yasuda/Yang Kresling/TMP metamaterials.
  - Filipov/Paulino tunable-stiffness tubes.
- No measured loss factor (tan δ or ζ) for a paper or wood crease was found.

## 4. Folded/origami structures in paper, cardboard, wood veneer, plywood, bamboo, natural-fibre composites; moisture

### Takeaway
Paper and paperboard origami cores have measured energy absorption, and they are the closest analogue to plywood found. Timber folded plates (CLT, Kerto-Q LVL) are an established **structural** (stiffness) topic at EPFL IBOIS but not an energy-absorption one. I found no measured crush or damping data for folded plywood or veneer origami. Moisture data found applies to corrugated board in general, not to origami. That data is large: half or more of box compression strength is lost going from 50 % to 90 % RH.

### Cited Findings
- **Hybrid-crease (curved + straight) origami paperboard sandwich core** (ResearchGate 401911235; venue and licence not checked). The paper reports high energy-absorption efficiency and specific energy absorption "approaching that of steel and aluminum". Tests ran at about 22 °C and 30–40 % RH, and humidity is listed as future work. **[MEASURED; numbers not extracted]** [ResearchGate](https://www.researchgate.net/publication/401911235_Energy-absorption_mechanics_of_a_hybrid-crease_origami_sandwich_core)
- **"Foldcore Structures with Origami Initiators for Energy-Absorbing Sandwich Panels"**, *Acta Mechanica Solida Sinica* (2023), doi:10.1007/s10338-023-00396-x. Paper-based Miura foldcores with origami initiators give "60% higher energy absorption and tunable load uniformity". **[MEASURED per abstract]** [ResearchGate PDF](https://www.researchgate.net/profile/Yang-Li-281/publication/370940225_Foldcore_Structures_with_Origami_Initiators_for_Energy-Absorbing_Sandwich_Panels/links/646b3d30ce39a956fbcecb4f/Foldcore-Structures-with-Origami-Initiators-for-Energy-Absorbing-Sandwich-Panels.pdf)
- **Cardboard Miura square column.** A search snippet claimed −96.82 % initial peak stress and +61.68 % energy absorption. **The primary source could not be located**, so treat this as unverified and do not use it. (Snippet seen via a [Journal of Engineering Sciences (Ukraine) 2025 PDF](https://essuir.sumdu.edu.ua/server/api/core/bitstreams/9f8b43d9-9b64-4909-bc69-e6940d3598a7/content).)
- **"Material selection for elastic energy absorption in origami-inspired compliant corrugations"** (ResearchGate 264674700). Relevant to choosing a material by merit index; not read. [ResearchGate](https://www.researchgate.net/publication/264674700_Material_selection_for_elastic_energy_absorption_in_origami-inspired_compliant_corrugations)
- **EPFL IBOIS timber folded plates.**
  - CLT and Kerto-Q LVL folded plate structures. "Thin surfaces can be stiffened by a series of folds… act as load bearing elements."
  - Load tests on plywood folded-plate prototypes were taken to rupture, with FE of the joints. These are stiffness and strength tests, **not** energy absorption or damping. [EPFL IBOIS](https://www.epfl.ch/labs/ibois/?p=833); [Integrally attached timber folded surfaces](https://www.epfl.ch/labs/ibois/research/previousresearch/integrally-attached-timber-folded-surf-structures); [Infoscience 213838](https://infoscience.epfl.ch/record/213838); [EPFL thesis 4714 (Scribd)](https://www.scribd.com/document/283556168/EPFL-TH4714)
- **"Superfoldable bamboo by microwrinkling engineering for 3D origami structures"**, *ACS Nano* 20(15):11843 (ACS, paywalled). Folding endurance of 24,793 cycles, ">24× higher than bamboo veneer", +59.18 % transverse tensile strength, and a Miura origami load-bearing demonstration in the SI. **[MEASURED]** [ACS](https://pubs.acs.org/ancac3/article-abstract/20/15/11843/5152746/Superfoldable-Bamboo-by-Microwrinkling-Engineering?redirectedFrom=fulltext)
- **USDA Forest Products Lab "moldable wood".** Water-shock treatment partly reverses hornification, which makes densified veneer foldable. The feature says the products are "resistant to humidity and fungus". This is a press claim; no test data was seen. **[CLAIM]** US-government work, generally public domain. [USDA FS](https://fs.usda.gov/about-agency/features/moldable-wood-endless-possibilities)
- **Moisture, corrugated board (general, not origami).**
  - "A corrugated box loses half or more of its short-term top load box compression strength when the relative humidity is increased from 50 to 90%." [Univ. Pretoria thesis](https://repository.up.ac.za/server/api/core/bitstreams/6f377e8a-42a7-4ffe-991b-0671f2d64b90/content)
  - Box compression test (BCT) loss factor about 32 % at 80 % RH. [Georgia Tech](https://research.gatech.edu/sites/default/files/2021-06/effects-of-moisture-content-on-box-compression-strength.pdf)
  - Strength falls rapidly above 70 % RH. [Korean J. Packaging Sci.](https://koreascience.or.kr/article/JAKO200603534494779.page)
  - Clemson thesis: compression strength varies linearly with moisture content over 30–90 % RH conditioning. [MSU/Clemson etd](https://d.lib.msu.edu/etd/43394/FULL_TEXT/view)
  - USDA FPL research note (public domain) on the same topic. [FPL](https://www.fpl.fs.usda.gov/documnts/fplrn/fplrn121.pdf)

### Inferences
- Paper origami shows the geometry works in cellulose. Plywood is far less moisture-sensitive than paperboard, but its creases cannot be plastically folded. A plywood "origami" element will be rigid panels joined by hinges, kerfs or glued joints (the timber-folded-plate approach). Its energy absorption will then come from the hinges or from crushing of the panels' cross-grain, not from metal-like plastic folding lines.
- A moisture sensitivity on the scale of corrugated board would be unacceptable in a damper. Plywood needs sealing, and its humidity effect on loss factor must be measured.

### Gaps
- No measured SEA, crush curve or loss factor was found for folded plywood, veneer origami or bamboo origami under impact.
- No moisture study on origami paper cores specifically was found.
- Natural-fibre composite (flax/jute) origami: not reached in this sweep.

## 5. Folded-core sandwich panels for impact or acoustic damping

### Takeaway
Foldcore sandwich panels (mostly aramid-paper Nomex cores, plus CFRP/GFRP, textile and kraft-paper cores) are well studied for impact. The work is centred on Heimbs, Airbus and EADS around 2007–2012. Impact damage is local, and the open, vented cells avoid the moisture trapping of honeycomb. Acoustic claims are mostly qualitative, except for newer curved-crease and bellow-foldcore metastructures.

### Cited Findings
- **Heimbs S. et al. (2009)**, "Sandwich structures with folded core: manufacturing and mechanical behavior", SAMPE Europe. Author-hosted PDF (licence not stated). Covers aramid-paper foldcore manufacture and quasi-static to high-velocity impact. [heimbs-online](http://www.heimbs-online.de/Heimbs_2009_SAMPE1.pdf); [ResearchGate](https://www.researchgate.net/publication/260023291_Sandwich_Structures_with_Folded_Core_Manufacturing_and_Mechanical_Behavior)
- **Heimbs S., "Foldcore sandwich structures and their impact behaviour: an overview"** (Springer chapter, about 2013).
  - Drop-tower tests on aramid-paper foldcore panels with CFRP skins.
  - Textile-composite foldcores show "very localised" impact damage.
  - Foldcores are described as having thermal insulation and acoustic damping similar to honeycomb. This is qualitative. [ResearchGate](https://www.researchgate.net/publication/278719000_Foldcore_Sandwich_Structures_and_Their_Impact_Behaviour_An_Overview)
- **"Mechanical tests for foldcore base material properties"** (*Composites Part A*, 2009, paywalled). Characterises aramid paper for FE, from core crush up to dynamic loading. [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S1359835X09000724)
- **Honeycomb drawback.** Closed honeycomb cells trap moisture, which motivates vented origami cores. [ResearchGate 401911235](https://www.researchgate.net/publication/401911235_Energy-absorption_mechanics_of_a_hybrid-crease_origami_sandwich_core)
- **Curved-crease origami foldcore sandwich** with combined sound absorption and load-bearing (*Thin-Walled Struct.* 2025, S0263823125011930, paywalled). Reports "excellent acoustic absorption" and better low-velocity-impact energy absorption than honeycomb sandwich. **[MEASURED per abstract; numbers not seen]** [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0263823125011930)
- **Origami-bellow foldcore honeycomb acoustic metastructure**, low-velocity impact (*Thin-Walled Struct.* 2024, S0263823124000521). [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0263823124000521)
- **Kraft-paper related (not a foldcore).** Cardboard honeycomb + perforated 2 mm kraft paper panels absorbed more sound than commercial gypsum board. *Polymers* 18(13):1623 (MDPI, normally CC BY; licence not checked). [MDPI DOI](https://doi.org/10.3390/polym18131623)
- **Patent:** US 8,450,225, "Structural composite material with improved acoustic and vibrational damping properties". Its expiry status was **not checked**; it was granted around 2013, so it is likely still in force until about 2029–2031. Do not treat it as expired. [USPTO PDF](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8450225)

### Inferences
- A plywood or veneer foldcore between steel or aluminium skins is the closest form to the end use. It would follow the Heimbs foldcore architecture with a different core material, and its open cells drain and vent better than honeycomb.

### Gaps
- No kraft-paper or wood-veneer foldcore impact or acoustic data with numbers was found.
- Expired foundational foldcore patents (Kling, Kehrle, Basily & Elsayed) were not searched in this session.

## 6. Design rules for sizing a fold pattern to target stiffness, stroke and energy

### Takeaway
Concrete, test-backed rules exist only for metal diamond-mode crash boxes: pre-fold angle cap, layer height, and lobe geometry. QZS rules are about matching the negative stiffness of the bistable unit to a positive spring at one design load. Rules for wood or plywood would have to be derived.

### Cited Findings
Rules from Ma et al. (2019), CC BY 4.0. [Copernicus](https://ms.copernicus.org/articles/10/133/2019/)
- **Geometric validity:** c ≤ b, equivalently h·tan(θ/2) ≤ b·tan(π/12) for the hexagonal box.
- **Pre-fold angle:**
  - Increase the pre-fold angle θ up to a critical value to raise SEA, but not past it.
  - Critical values: about 170° for h = 30 and 40 mm, and 168° for h = 24 mm. Past these, the tube stops following the crease pattern.
- **Layer height:**
  - Smaller layer height h gives more layers, more energy, and lower, more uniform local peaks.
  - Grading θ or h controls the crush sequence and local peaks but barely changes SEA.
- **Model accuracy:** the analytical mean-force model (basic folding element) overestimates energy absorption, so check it against FE or tests.
- **Peak vs SEA trade-off:** pattern-induced peak reduction can come with a lower SEA and CFE (Ning et al. 2025: peak −41 %, SEA −1.6 %, CFE −52.5 %). [SAGE](https://journals.sagepub.com/doi/10.1177/16878132251330663)
- **Amplitude and payload sensitivity (QZS):**
  - The isolation band depends on excitation amplitude.
  - The payload window can be moved by repositioning the central spring. [KAKEN 17K18166](https://kaken.nii.ac.jp/en/report/KAKENHI-PROJECT-17K18166/17K18166seika)
  - Strong excitation degrades magnet-hybrid QZS. [World Scientific](https://www.worldscientific.com/doi/10.1142/S0219455425501214)
- **Crease fabrication sets hysteresis.** Stress-free (PALEO) creases cut hysteresis; plastically yielded creases add it. [arXiv 2010.13942](https://arxiv.org/pdf/2010.13942)

### Inferences
- **For "don't soften the main load path":**
  - Put origami absorbers in parallel with the metal members, preloaded lightly, so that they carry no static load.
  - Use crease-located viscoelastic or friction loss for ringing, and a diamond-mode (crash-box style) collapse only as a one-shot shock fuse.
- **Sizing chain for a plywood element.** Pick stroke = layer count × layer height. Then pick the pre-fold angle below the critical value to set the trigger (peak) force. Finally, confirm SEA by a physical crush test, because no wood data exists.

### Gaps
- No published closed-form rule for origami loss factor versus crease geometry was found.
- No rule set for wood was found.
- Rules from the Filipov/Paulino and Schenk/Guest stiffness scaling literature were not retrieved this session.
