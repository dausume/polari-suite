# Long-term durability of wood and plywood clamped, bolted or bonded into steel or aluminium structures

Scope: the failure modes that limit service life in wood-metal hybrid joints, with mitigations backed by evidence. Design premise: maximum continuous service without failure, with long-term limits treated as hard limits.

Labels used below: **[MEASURED]** = a test result; **[MODEL]** = an extrapolation or fit from measurements; **[GUIDANCE]** = handbook, code or practice advice; **[PROPOSAL]** = an author's suggestion, not validated.

Licence and access of the main sources:
- USDA FPL Wood Handbook 2021 (FPL-GTR-282) and FPL GTR-220 and GTR-227: US federal government works, public domain, free PDF.
- Journal of Wood Science papers: CC BY 4.0 (commercial use and derivatives allowed).
- D'Antimo et al. 2020 (J. Constr. Steel Res.): Elsevier paywalled; the author copy is free to read on ORBi (Liège). It is not an open licence: cite it, do not copy it.
- Teranishi & Matsubara 2022 (Eur. J. Wood Prod.): Springer TDM licence, not open. Only the abstract was seen.
- BRANZ articles: free to read, copyright BRANZ. Not an open licence.
- FRA and RailTEC reports: US DOT reports are free; RailTEC conference papers are free to read but carry no stated licence.
- **No NC or ND licence was found on any source cited here.** Where a licence is unknown it is marked "licence not stated".

---

## 1. Bolt preload loss from wood creep and stress relaxation, and from moisture cycling

### Takeaway
Preload in a bolt clamping wood is not a stable quantity:
- **Elastic clamping, indoors:** the clamp force "virtually disappeared" over 5 years of indoor exposure, and the extrapolated retained force at 50 years is about 15%.
- **Partly plastic embedment of the washer into the wood:** the extrapolated retained force at 50 years is about 20–40%.
- **Moisture drives it:** drying shrinkage and humidity swings are the main accelerators. Wet, cold stress-laminated decks lose bar force (reversibly). Field decks have lost up to about two-thirds of bar force in 3 years.

Clamp force on wood must therefore be treated as a decaying quantity. A joint that relies on friction from preload in wood cannot meet a "no failure" long-term limit unless one of these holds:
- the preload is held by a compliant spring (disc springs) sized for the expected wood shrinkage plus creep, or
- the joint is designed to work with zero preload (bearing, not friction), or
- re-tightening is scheduled.

### Cited findings
- **[MEASURED] Wakashima, Shimizu, Kitamori, Matsubara, Ishikawa & Fujisawa (2019).** "Stress relaxation behavior of wood in the plastic region under indoor conditions." *Journal of Wood Science* 65:23. CC BY 4.0. [Crossref/OpenAlex record, abstract](https://doi.org/10.1186/s10086-019-1802-8).
  - Method: wood specimens clamped with bolts for **up to 5 years under indoor conditions**. Initial stress was applied by displacement control, with a steel plate or washer embedded in the radial direction.
  - In the elastic region, the clamp force "virtually disappeared".
  - In the plastic region, the higher the initial stress, the higher the stress kept.
  - **Estimated stress ratio after 50 years: 15% (elastic) and about 20–40% (plastic).**
  - The authors attribute the difficulty of keeping elastic-region stress to humidity fluctuation. Their proposal: hold stress long-term with "partial plastic embedment with sufficient extra end distance" [PROPOSAL].
  - Not seen (only the abstract was read): species, moisture content (MC) and RH history.
- **[MEASURED, field, second-hand] Bar tension in a timber structure fell 67% over a 3-year monitoring period**, partly from moisture loss. This is quoted in the J. Wood Sci. literature as summarised by a search tool (the Wakashima et al. 2019 context). The original citation was not retrieved, so confirm it before use. [J. Wood Sci. 2019](https://doi.org/10.1186/s10086-019-1802-8)
- **[GUIDANCE] Wood Handbook 2021, Ch. 5 (Senalik & Farber), "Creep and Relaxation".** USDA FPL FPL-GTR-282, public domain. [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)
  - Under a constant imposed deformation, stress in wood "relaxes at a decreasing rate to about **60% to 70% of its original value within a few months**".
  - This is based on limited bending tests at 18–49 °C over 2–3 months, at initial stresses up to about 50% of bending strength.
  - Relaxation "is markedly affected by fluctuations in temperature and humidity".
- **[GUIDANCE] Wood Handbook 2021, Ch. 5, on creep:**
  - After several years at typical design levels, creep may roughly equal the initial elastic deformation.
  - **A rise of about 28 °C can cause a two- to threefold increase in creep.**
  - **Green wood may creep 4–6 times the initial deformation as it dries under load.**
  - Climatic variation increases creep.
  - [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)
- **[GUIDANCE] Wood Handbook 2021, Ch. 8 Fastenings (Rammer):**
  - Connector joints made with green or inadequately seasoned lumber shrink and open the joints. Maintenance "should include inspection of the structural units and **tightening of all bolts as needed** during the time the units are coming to moisture equilibrium, which is normally during **the first year**."
  - Members should be seasoned before fabrication to the MC they will reach in service.
  - [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[GUIDANCE] Wood Handbook 2021, Ch. 8:** if drying happens after assembly, "the proportional limit load for snug-fitting bolts will be considerably less due to the effects of shrinkage." [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[MEASURED] Wacker, FPL RP-605 (2003), stress-laminated timber decks, laboratory.** Public domain.
  - Bar-force losses were significant when lamination MC was **≥30%** and deck temperature reached **−18 °C or below**.
  - At −34.4 °C, losses were high above fibre saturation and moderate to low **below 18% MC**.
  - "In all cases, bar force loss was **fully recovered** after temperatures rose to 21.1 °C."
  - Taken from search-result summaries of the [RP-605 archive copy](https://webarchive.library.unt.edu/web/20090304232657/http://www.fpl.fs.fed.us/documnts/fplrp/fplrp605.pdf); the full text was not read.
- **[GUIDANCE] The Ontario Highway Bridge Design Code adopted a 50% loss of prestress from wood creep** for stress-laminated decks. As stated in US patent 6,170,209 ("Prestressing system for wood structures and elements"), public record. [USPTO PDF](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6170209)
- **[GUIDANCE] AASHTO practice for stress-laminated decks prescribes MC below 19%** (search summary of FPL/ROSA-P material). Confirm against the original. [ROSA-P](https://rosap.ntl.bts.gov/view/dot/41251/dot_41251_DS1.pdf)
- **[MEASURED] Field monitoring exists but magnitudes were not retrieved:**
  - Seven Pennsylvania stress-laminated deck bridges, Aug 1997 – Jul 2001: [Treesearch 7042](https://research.fs.usda.gov/treesearch/7042).
  - Spirit Creek, Georgia: bar stress tracked for 30 months. High initial MC is linked to greater transverse stress relaxation.
- **Washer embedment, open access (CC BY 4.0):**
  - **[MEASURED] Matsubara & Teranishi (2022).** "Evaluation of elastic stiffness in bolted timber joints for applying turn-of-nut method." *J. Wood Sci.* 68:32. The washer embedment spring constant "varies greatly with timber species". A series-spring model (bolt + washer embedment) predicted the tightening stiffness of four species well. [DOI](https://doi.org/10.1186/s10086-022-02038-1)
  - **[MEASURED] Teranishi & Matsubara (2022).** "Pretension loss in bolted timber joint under external tensile load." *Eur. J. Wood Wood Prod.* 80:817–827 (Springer, not OA). External tensile load causes pretension loss. Magnitudes were not retrieved. [DOI](https://doi.org/10.1007/s00107-022-01827-1)
- **[MEASURED, steel-on-steel, not wood] Disc springs:** D'Antimo, Latour, Ferrante Cavallaro, Jaspart, Ramhormozian & Demonceau (2020). "Short- and long-term loss of preloading in slotted bolted connections." *J. Constr. Steel Res.* 167:105956. Elsevier; author copy on [ORBi](https://orbi.uliege.be/bitstream/2268/244980/1/1-s2.0-S0143974X1931185X-main.pdf).
  - Bolt assemblies (target preload 120 kN) on steel friction dampers were tested short-term (18 h), mid-term (30 days) and long-term (5 months).
  - Four washer layouts: flat washer (FW), pre-set customised Belleville washer (BW), stack of 3 disc springs (3DS), and 3DS pre-set (3DSps).
  - Mean 18-h loss without external load: FW 3.49%, BW 2.98%, 3DS 3.97%, 3DSps 3.20%.
  - Loss grows logarithmically with time. External load increases it. Pre-set Belleville washers gave the lowest loss.
  - [MODEL] 50-year regression estimates from the external-load short-term tests: FW about 12.8–13.2%, BW about 6.3–9.9%, 3DS about 12.6–15.2%, 3DSps about 11.2–12.3%.
  - Relevance: this is the best open measured evidence that **pre-set** disc springs reduce relaxation. The steel stack creeps far less than wood, though. In wood, the spring's job is to stay on its flat working range while the wood shrinks or creeps by a known amount.
- **[GUIDANCE/PATENT] US patent 5,097,558, "Prestress retention system for stress laminated timber bridge".** A spring-based retention device for timber prestress. Its filing date implies it has expired (a 1990s US patent with a 20-year term). Content not reviewed. [USPTO PDF](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5097558)
- **[MEASURED, metal bolts, general] Context for metal-only relaxation:**
  - A TU Delft thesis (Nijgh) estimates 20–31% preload loss over 20 years for pretensioned steel bolts, all relaxation effects included. [TU Delft](https://repository.tudelft.nl/file/File_67134636-2162-44c0-b9a2-6942597a1e4b)
  - NUREG/CR-3853 reports a 2–11% (mean 5%) immediate drop after tightening, and suggests assuming 20–50% relaxation under cyclic loading. [copy](https://www.athomeprep.com/wp-content/uploads/pdfs/Preloading%20of%20Bolted%20Connections%20in%20Nuclear%20Reactor.pdf)
  - These describe the metal side only.
- **Densified wood:**
  - [MEASURED] Densified poplar CLT (25% and 50% densification) with GFRP reinforcement had significantly higher lag-screw embedment strength than controls. [Applied Sciences 2023, 13(22):12249, MDPI CC BY](https://www.mdpi.com/2076-3417/13/22/12249/html)
  - [MEASURED] A 2026 KIT paper reports that long-term duration-of-load tests showed stable frictional performance for inclined screws in densified veneer-wood connectors. Only fragments were seen. [KIT repository](https://publikationen.bibliothek.kit.edu/1000194925/184411874)
  - [PROPOSAL/pilot] Densified wood dowels as reinforcement perpendicular to grain: [University of Galway pilot study](https://ucg.ie/media/timberengineeringresearchgroup/Densified-wood-dowel-reinforcement-of-timber-perpendicular-to-the-grain-a-pilot-study.pdf).

### Inferences
- The two measured anchors are Wakashima 2019 (5 years indoors, 15% or 20–40% retained at 50 years) and the Wood Handbook figure (60–70% retained within months). For design, assume **at least 30–40% preload loss within the first months** and **60–85% loss over the service life** for bolts clamping wood across the grain.
- Friction-grip or preload-dependent stiffness in wood-to-metal joints should therefore be designed out. Alternatives:
  - make the joint a bearing joint (the dowel bears on wood, and any clearance is designed in), or
  - put a compliant spring in series whose deflection reserve exceeds the expected wood thickness change. A rough estimate of that change: (across-grain shrinkage coefficient × ΔMC × clamped thickness) + creep.
- Large washers and steel plates lower the bearing stress. Wakashima's result suggests that tightening into partial plastic embedment, with extra end distance, is the open-literature route to keeping the most preload.
- Metal sleeves or densified-wood inserts under washers should reduce embedment creep, but **no measured long-term preload data were found** for them.

### Gaps
- No open long-term (≥1 year) test of **disc springs on wood** was found. Disc-spring data above are steel-on-steel.
- No measured preload loss in **plywood** clamped between metal plates (cross-laminated veneers swell less in-plane but fully through the thickness) was found.
- No quantified re-tightening schedule beyond "as needed during the first year" (Wood Handbook) was found.
- Wakashima 2019: species, MC and time-history curves not read (abstract only). Teranishi & Matsubara 2022: magnitudes not read. The 67% / 3-year field figure has no primary citation in hand.
- No measured data were found for metal sleeves through wood as a preload-retention measure.

---

## 2. Fretting and wear at wood-metal interfaces under vibration

### Takeaway
No study was found that measures fretting or fretting wear at a wood-metal interface. Related evidence:
- **Railway timber sleepers:** spike and screw fastenings loosen, holes enlarge and plates cut into the tie under repeated loading.
- **Nailed joints:** wetting and drying cycles cut nail withdrawal resistance to about 25% of the initial value.

Wood-metal fretting is a real but unquantified failure mode. It should be designed out with positive bearing, no slip at the interface, or a sacrificial or elastomer interlayer.

### Cited findings
- **[MEASURED, field] FRA field evaluation of alternative fasteners:** additional screw loosening was observed after **170 MGT** (million gross tons) but was not quantified. The authors suggest periodic screw maintenance may be needed [PROPOSAL]. A tension-clamp plus spring-washer system gave lower and more consistent gauge widening than the control. [FRA report](https://railroads.dot.gov/sites/fra.dot.gov/files/2021-06/Field%20Eval%20of%20Alternative%20Fastener.pdf). US government report.
- **[MEASURED, field] FRA, timber crosstie spike failures:** at least 10 mainline derailments since 2000 came from wide gauge due to broken cut spikes or screw spikes. Broken spikes often stay in the hole, so visual inspection cannot find them. [FRA Phase I](https://railroads.dot.gov/sites/fra.dot.gov/files/2024-02/Crosstie%20Spike%20Fastener%20Failures%20%E2%80%93%20Phase%20I.pdf); [FRA spike failure](https://railroads.dot.gov/sites/fra.dot.gov/files/fra_net/18591/Timber%20Crosstie%20Spike%20Failure.pdf)
- **[MEASURED/MODEL] RailTEC (University of Illinois):** longitudinal loading is more harmful to spikes in premium fastening systems than in traditional cut-spike fastenings. [Dersch et al. 2019](https://railtec.illinois.edu/wp/wp-content/uploads/Dersch-et-al-2019-Investigation-into-the-effect-of-lateral-and-longitudinal-loads.pdf); [Dersch et al. 2020 mitigation FE](https://railtec.illinois.edu/wp/wp-content/uploads/Dersh-et-al-2020_Mitigation_Methods_Finite_Element_Analysis.pdf). Licence not stated.
- **[GUIDANCE] FRA screw-spike resiliency report (2022):** a hold-down system needs enough resilience to accommodate normal wear such as **plate cutting and tie thread wear**. [FRA](https://railroads.dot.gov/sites/fra.dot.gov/files/2022-10/Screw%20Spike%20Resiliency%20Investigation.pdf)
- **[PATENT, expired by age] US 5,593,089, "Crosstie plug for a railroad spike":** repeated loading enlarges the spike hole, especially at the top, and loose spikes lean and widen the gauge. [USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5593089)
- **[GUIDANCE/MEASURED summary] Wood Handbook 2021 Ch. 8:**
  - For nails in wood that goes through moisture changes, "withdrawal resistance ... may be as low as **25%** of the values for nails tested soon after driving."
  - Joints that have gone through MC changes behave erratically. "Structural joints should be inspected at intervals, and if it is apparent that the joint has loosened during drying, the joint should be reinforced."
  - [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[GUIDANCE] Wood Handbook 2021 Ch. 8:** smooth, well-drilled bolt holes give higher bearing values and less deformation than rough holes. A twist drill at about 38 m/min peripheral speed gives uniformly smooth holes. [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[GUIDANCE] Wood Handbook 2021 Ch. 8:** organic coatings on fasteners are damaged on insertion, and pitting or crevice corrosion then starts at the damage. This links wear at installation to corrosion. [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)

### Inferences
- The likely sequence in a vibrating wood-in-metal joint is: preload decays (section 1), micro-slip starts at the wood-metal interface, the hole ovalises and fibres crush, and slip grows further. The FRA "plate cutting" and hole-enlargement field observations match this sequence.
- Mitigations consistent with the evidence:
  - keep preload with springs;
  - transfer load by positive bearing (shear plates, tight-fit dowels in smooth holes);
  - set a sacrificial or elastomer isolation layer between the metal and the wood;
  - inspect periodically, especially in the first year.

### Gaps
- No measured fretting wear rates, friction coefficients or slip-amplitude thresholds were found for wood on steel or aluminium. The searches returned only metal-metal fretting literature.
- No data were found on fretting of plywood edges or faces against metal frames.

---

## 3. Corrosion: tannin and acid attack, galvanic and crevice corrosion of aluminium, coatings, isolation, moisture thresholds

### Takeaway
- **Below about 15–16% wood MC, embedded metals essentially do not corrode.** FPL found no corrosion over 20 years at about 12% MC. The rate climbs steeply between about 16% and 27% MC and plateaus near fibre saturation. The best open model puts the midpoint at about 24% MC.
- Tannins (e.g. oak) **inhibit** steel corrosion at a given pH. Acidity (acetic acid) drives it.
- Aluminium in wet wood corrodes about as fast as or faster than steel in copper-treated wood, and suffers galvanic attack when coupled to zinc or steel fasteners.
- Stainless steel (300 series) corroded at rates "statistically indistinguishable from zero" in the FPL tests.

### Cited findings
- **Moisture threshold [MEASURED + MODEL].** Zelinka (2014), *Corrosion of Fasteners in Wood Treated with Newer Wood Preservatives*, FPL-GTR-220. Public domain. [PDF](https://research.fs.usda.gov/download/treesearch/43848.pdf)
  - Short & Dennis (1997), electrochemical data: corrosion rate has a "sigmoidal dependence ... on moisture content **between 15 and 27% MC**". Below 15% MC "there was no corrosion and above 27% MC, the corrosion rate was constant at its maximum value."
  - FPL fit, R = A/(1+exp(−B(M−C)))-type sigmoid: **B = 0.83, C = 24% MC** (the MC at half-maximum rate), A = 52.3 µm/y (hot-dip galvanised steel in ACQ extract).
  - Baechler (1949): **no corrosion of metals embedded in wood at 27 °C, 65% RH (~12% MC) for 20 years.**
  - The model assumes no corrosion below 0 °C, because the mechanism is aqueous.
  - The simulated corrosion profile is more sensitive to the threshold C than to the transition width B.
- **[MODEL] Zelinka (2013), *Guide for Materials Selection and Design for Metals Used in Contact with Copper-Treated Wood*, FPL-GTR-227. Public domain. [PDF](https://research.fs.usda.gov/download/treesearch/44873.pdf)**
  - For galvanised steel in ACQ-treated wood, the rate climbs "from less than **1 µm/y at 16% MC** to more than **40 µm/y at 26% MC**."
  - "Measured corrosion rates in wood are on the steepest part of this curve. Therefore, even small changes in the wood moisture content can have potentially large effects in the service life."
  - "If the wood is kept dry, both the wood and the fasteners can last for centuries."
- **[GUIDANCE] BRANZ (New Zealand):** threshold about 18% timber MC. Above 20% MC (rain, moist air, wet soil) the risk "is significantly increased." [BRANZ, Why timber eats metal](https://www.branz.co.nz/design-build/articles/why-timber-eats-metal); [BRANZ Facts Metal Corrosion 2](https://www.branz.co.nz/documents/1208/BRANZ-Facts-Metal-Corrosion-2-In-built-environment.pdf). Copyright BRANZ, free to read.
- **[MEASURED] Rates in untreated vs treated wood, 1 year, 27 °C, 100% RH (wood at 24.6% MC).** Zelinka et al. 2010, *Corrosion Science* 52(12):3943–3948, tabulated in GTR-227 Table 2:

  | Treatment | Plain carbon steel (µm/y) | Hot-dip galvanised (µm/y) |
  |---|---|---|
  | Untreated | 0.7 | 4.4 |
  | DDAC | 1.9 | 5.5 |
  | CCA | 9.4 | 16.1 |
  | CA-B | 11.1 | 28.9 |
  | mCQ | 12.5 | 19.4 |
  | ACQ | 16.8 | 32.5 |

  - Pitting was seen on steel in untreated wood (GTR-220 Ch. 1).
  - In untreated wood, **galvanised corroded faster than plain steel** (4.4 vs 0.7 µm/y).
- **[MEASURED] Five metals in ACQ-D wood (4 kg/m³), 1 year, 27 °C, 100% RH** (Zelinka & Rammer 2009, via GTR-227):

  | Metal | Rate (µm/y) |
  |---|---|
  | Hot-dip galvanised | 62 |
  | Carbon steel | 34 |
  | Aluminium | 22 |
  | Electroplated galvanised | 21 |
  | Stainless steel | about 1, "statistically indistinguishable from zero" |

- **[MEASURED] 17-year exposure at 27 °C, 100% RH** (Baker 1992, via GTR-227 Table 2):

  | Treatment | Hot-dip galvanised (µm/y) | Stainless (µm/y) | Aluminium (µm/y) |
  |---|---|---|---|
  | CCA I | 9 | <1 | 3 |
  | CCA II | 6 | <1 | 4 |

- **[MEASURED] "Moisture-saturated air", 1 year** (Kear et al. 2009, via GTR-227):

  | Metal | CCA (µm/y) | ACQ-B (µm/y) |
  |---|---|---|
  | Plain steel | 62 | 176 |
  | Hot-dip galvanised | 26 | 113 |
  | Stainless | ≤1 | ≤1 |

- **[MEASURED, industry bulletin, conflict of interest noted by FPL] AWPA E12 tests on aluminium:** ACQ 185 µm/y, CCA 7.6, waterborne copper naphthenate 1.8, oilborne copper naphthenate 0. Micronised copper formulations were *more* corrosive to aluminium in one protocol. (GTR-227)
- **[MEASURED] Tannins vs pH, steel in wood water extracts** (Zelinka & Stone 2011, *Materials and Corrosion* 62(8):739–744, GTR-220 Table 3-1):

  | Extract | pH | Tannin (mg/L) | Steel rate (µm/y) |
  |---|---|---|---|
  | White oak | 4.3 | 1,020 | 279 ± 10 |
  | Southern pine | 4.5 | 340 | 334 ± 26 |
  | Black locust | 5.1 | 990 | 74 ± 24 |
  | Elm | 6.5 | 40 | 159 ± 33 |

  - Pine with tannin added to 1,000 mg/L (pH 4.2): 285.
  - Locust acidified to pH 4.3: 198.
  - Conclusion: "at a given pH, increasing the tannin content inhibited corrosion." A blue-black iron-tannate film formed, which is known to passivate (GTR-227).
  - Caveat: extract tests greatly **over-predict** corrosion in solid untreated wood, and extract and solid-wood results do not correlate for untreated wood (GTR-220 Ch. 2). Use them only for ranking.
- **[GUIDANCE] Acid source:** water extracts of nearly all woods are acidic, because acetyl and formyl groups in hemicellulose hydrolyse. Over 90% of the acid is acetic (GTR-227, citing Packman 1960; Balaban & Uçar 2003). BRANZ notes that acetic acid is volatile, so in poorly ventilated enclosures wood can corrode metal it does not touch. [BRANZ](https://www.branz.co.nz/design-build/articles/why-timber-eats-metal)
- **[MEASURED field case + GUIDANCE] Galvanic corrosion of aluminium:**
  - Wisconsin DOT (Wilson 2004, via GTR-227): aluminium signs fixed to treated-wood posts with galvanised lag screws corroded excessively around the screws and some fell off. Aluminium was the anode, galvanised steel the cathode, and wet wood the electrolyte.
  - FPL fix: electrically isolate the parts, with a non-conductive washer under the head ("better"), plus a coated hole edge where clearance is tight ("best").
  - GTR-227 also warns that galvanic series tabulated for seawater do not transfer to treated wood. Metal positions "can change dramatically", and both metals corrode.
- **[GUIDANCE] Wood Handbook Ch. 8:**
  - Hanger and fastener should be the same metal type to avoid galvanic attack.
  - Copper, silicon bronze and 300-series stainless nails performed well in CCA and ACA wood; 300-series stainless performed well in CA and ACQ.
  - Polymer-coated fasteners rely on isolation, and coating damage on insertion leads to pitting or crevice corrosion.
  - Extractive staining is avoided with stainless, aluminium or hot-dip galvanised fasteners.
  - [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[MEASURED] Coating damage:** screws with a non-metallic coating performed much worse once driven into wood or through a hanger (Zelinka et al. 2009, via GTR-227). A coated lamp post corroded at coating defects within 5 years (GTR-227 Fig. 11).
- **[GUIDANCE] Crevice geometry:** a fastener in timber sits in what behaves like a deep, narrow pit, with differential oxygen concentration along it. BRANZ also advises caution where stainless touches aluminium or zinc. [BRANZ](https://www.branz.co.nz/design-build/articles/why-timber-eats-metal)
- **[GUIDANCE] Design for dryness (GTR-227):** keep end grain away from water, avoid joints that trap water, use roof overhangs, and use end caps or impermeable coatings on posts.
- **Note on thermally modified wood:** FPL found a threshold "below 15%" in that context. [Treesearch 59609](https://research.fs.usda.gov/download/treesearch/59609.pdf). Not read in full.

### Inferences
- For a "no failure" design, **hold wood MC ≤ ~15% at the metal interface.** That is below the lowest measured onset and matches Baechler's 20-year zero-corrosion result at about 12% MC. Treat 16–19% as the start of the cliff, not as a safe limit.
- Fastener choice for wet or uncertain exposure: **300-series stainless** (the only metal at about zero in every FPL dataset).
- Aluminium frames should not touch wet wood directly. If they must, isolate them electrically and against moisture, for example:
  - non-conductive washers and sleeves;
  - a coated or sealed wood face at the contact;
  - avoid copper-based preservative-treated wood next to aluminium.
- Oak's tannin is not the main problem; its acidity is. Untreated oak's real-wood corrosiveness relative to pine was not measured in solid wood in these sources.

### Gaps
- No solid-wood (not extract) corrosion rates for aluminium in **untreated** wood were found.
- No quantified data were found on crevice corrosion of aluminium under bonded or clamped plywood.
- No open data were found on corrosion under adhesive-bonded wood-aluminium joints.

---

## 4. Moisture movement mismatch against metal, and the stresses or cracking it causes at fastener groups

### Takeaway
Wood's moisture movement across the grain is orders of magnitude larger than any thermal movement of steel or aluminium:
- Tangential shrinkage from green to oven-dry is typically several percent (species tables in Wood Handbook Ch. 4). Longitudinal shrinkage is only 0.1–0.2%.
- Thermal expansion of dry wood is about 3–4.5 × 10⁻⁶/K along the grain and roughly 5–10 times larger across it.

Shrinkage across the grain under restraint from metal fastener groups or side plates loosens joints and can split the wood. The evidence-backed mitigation is to fabricate at the in-service MC and inspect and re-tighten during the first year.

### Cited findings
- **[GUIDANCE/MEASURED compilation] Wood Handbook 2021, Ch. 4 "Moisture Relations and Physical Properties of Wood".** FPL-GTR-282, public domain. [PDF](https://research.fs.usda.gov/download/treesearch/62243.pdf)
  - Longitudinal shrinkage from green to oven-dry is "between **0.1% and 0.2%**" for most species. Reaction wood and juvenile wood shrink "excessively" lengthwise and can cause warp and cross-breaks.
  - Shrinkage variability: coefficient of variation about 15%.
  - Estimated shrinkage S_x = S₀(1 − x/MC_fs). Use 30% MC for MC_fs if it is not known, and tangential S₀ for mixed ring orientation.
  - Thermal expansion of oven-dry wood parallel to grain: **3.1 to 4.5 × 10⁻⁶ K⁻¹**, independent of species and specific gravity.
  - Across grain: α_r = (32.4·G₀ + 9.9)×10⁻⁶ K⁻¹ and α_t = (32.4·G₀ + 18.4)×10⁻⁶ K⁻¹, valid from −51 to 54 °C.
  - Moist wood heated tends to shrink net, because moisture loss beats thermal expansion, unless it is very dry (≤3–4% MC). Wood at 8–20% MC first expands, then shrinks.
- **[GUIDANCE] Wood Handbook Ch. 8:**
  - Drying after assembly greatly lowers the proportional-limit load of snug-fitting bolts.
  - Green-lumber connector joints open as they dry, and bolts need re-tightening during the first year.
  - Smooth-shank nails in wood that cycles wet and dry may keep only 25% of their withdrawal resistance.
  - Joints should be fabricated at the MC they will reach in service.
  - [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[GUIDANCE] Wood Handbook Ch. 8, steel side plates and spacing:** the across-grain spacing of bolts in metal side plates loaded parallel to grain "need only be sufficient to permit the tightening of the nuts". This is a strength rule; it does not address shrinkage restraint. [PDF](https://research.fs.usda.gov/download/treesearch/62253.pdf)
- **[MEASURED] Moisture effect on bolted connections:** a PMC open-access study (2020) on squared and round timber bolted joints tested the effects of loaded end distance and MC. [PMC7731337](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7731337/). Numbers not extracted.

### Inferences
- **Worked example (wood numbers from Wood Handbook equations; aluminium α ≈ 23 × 10⁻⁶ K⁻¹ is a general reference value, not from these sources).** A row of bolts spread 200 mm across the grain of a softwood with about 7% tangential shrinkage (green to dry), in wood whose MC swings 8% → 16%:
  - Wood movement ≈ 7% × 8/30 ≈ 1.9% ≈ **3.7 mm**.
  - Steel over a 50 K swing: ≈ 0.12 mm. Aluminium over 50 K: ≈ 0.23 mm.
  - Moisture dominates by more than an order of magnitude. A rigid metal plate that restrains this movement either loses clamp (wood shrinks away) or splits the wood (wood shrinks against fixed bolts).
- Plywood is much more stable in-plane than solid wood across the grain, because cross-laminated veneers restrain each other. Its through-thickness swelling still changes clamp preload directly.
- Mitigations:
  - fabricate at equilibrium MC;
  - slot the holes in the metal across the grain, or limit the across-grain spread of fastener groups;
  - use one-bolt-per-plate details;
  - use plywood or LVL instead of solid wood where in-plane movement matters;
  - seal or coat to slow MC swings.

### Gaps
- No open-access measured data on splitting at restrained fastener groups (the NDS "group" splitting concern) were retrieved.
- No plywood in-plane dimensional-change coefficients were retrieved. Wood Handbook Ch. 11–12 (wood-based composites) likely has them but was not read.

---

## 5. Fatigue of wood and plywood under cyclic load (S-N data, endurance ratios)

### Takeaway
- Wood fatigue strength falls roughly linearly with log(cycles). There is no true endurance limit; the curves keep falling to at least 10⁹ cycles.
- Clear wood at R = 0.1, 12–15% MC, keeps about 40–60% of static strength in bending and tension and about 75% in compression at 2–30 × 10⁶ cycles.
- Fully reversed bending (R = −1) falls to about 28–30% at 4–30 × 10⁶ cycles.
- Plywood in reversed bending is reported at about 27% of MOR at 50 × 10⁶ cycles.
- Ultrasonic tests to 10⁹ cycles give about 36% of compressive strength in solid wood.
- Fatigue heating (about 15 °C rise at 40 Hz) and moisture also lower life.

### Cited findings
- **[MEASURED compilation] Wood Handbook 2021, Ch. 5, Table 5-17 "Summary of reported results on cyclic fatigue"** (initial MC about 12–15%; max stress as % of estimated static strength). Public domain. [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)

  | Property | Range ratio | Hz | Max stress (%) | Life (10⁶ cycles) |
  |---|---|---|---|---|
  | Bending, cantilever, clear | 0.45 | 30 | 45 | 30 |
  | Bending, cantilever | 0 | 30 | 40 | 30 |
  | Bending, cantilever | −1.0 | 30 | 30 | 30 |
  | Bending, centre-point | −1.0 | 40 | 30 | 4 |
  | Bending, rotational | −1.0 | — | 28 | 30 |
  | Bending, third-point, clear | 0.1 | 8⅓ | 60 | 2 |
  | Third-point, small knots | 0.1 | 8⅓ | 50 | 2 |
  | Third-point, 1:12 slope of grain | 0.1 | 8⅓ | 50 | 2 |
  | Third-point, knots + 1:12 slope | 0.1 | 8⅓ | 40 | 2 |
  | Tension ∥, clear | 0.1 | 15 | 50 | 30 |
  | Tension ∥, clear | 0 | 40 | 60 | 3.5 |
  | Tension ∥, scarf joint | 0.1 | 15 | 50 | 30 |
  | Tension ∥, finger joint | 0.1 | 15 | 40 | 30 |
  | Compression ∥, clear | 0.1 | 40 | 75 | 3.5 |
  | Shear ∥, glulam | 0.1 | 15 | 45 | 30 |

  (The handbook's PDF prints the reversed-loading ratios as "1.0"; the text makes clear these are negative ratios, i.e. −1.)

  - Text: "fatigue strength decreases approximately linearly as the logarithm of number of cycles increases."
  - Also from the text: "At stresses that cause failure in about 10⁶ cycles at 40 Hz, a temperature rise of **15 °C** has been reported" in compression, tension and reversed bending. Moisture content drops, probably from that heating.
- **[GUIDANCE] Wood Handbook Ch. 5, duration of load:** a member under continuous bending load for 10 years "may carry only **60% (or perhaps less)**" of its short-term (a few minutes) strength. Intermittent load time is cumulative. [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)
- **[MEASURED] Ultrasonic fatigue to 10⁹ cycles, solid wood:**
  - Schönbauer et al., "Fatigue testing of wood up to one billion load cycles," *Holzforschung* (2022), DOI 10.1515/hf-2022-0111. [De Gruyter](https://www.degruyterbrill.com/document/doi/10.1515/hf-2022-0111/html?lang=en). Licence not verified; check before reuse.
  - 50% fracture probability at 10⁹ cycles at **29 MPa = 36% of ultimate compressive strength**.
  - Normalised lifetimes are largely species-independent.
  - Companion paper on R-ratio effects at 50 Hz vs 20 kHz: *Materialwiss. Werkstofftech.* 2022. [Wiley](https://onlinelibrary.wiley.com/doi/10.1002/mawe.202100280)
- **[MEASURED, secondary summary] Plywood:**
  - "Fatigue strength for 50 million cycles of reversed stress is approximately **27 percent of the static MOR**" (reported in search snippets of plywood fatigue literature; primary source not confirmed).
  - An Indian study reports LVL and structural plywood surviving more than 600,000 cycles at 30% and 27% of average MOR. [ResearchGate: Fatigue strength properties of LVL and structural plywood](https://www.researchgate.net/publication/344160613_FATIGUE_STRENGTH_PROPERTIES_OF_LAMINATED_VENEER_LUMBER_AND_STRUCTURAL_PLYWOOD). Licence not stated; full text not read.
  - In panel shear, plywood fatigue life depended strongly on loading frequency above a 0.5 stress level.
- **[MEASURED] Birch plywood cyclic bending:** mean cycles to rupture **123 to 3,490 at 85% of ultimate strength**, varying with thickness and lay-up. [Academia.edu](https://www.academia.edu/104328315/Birch_plywood_sample_cyclic_bending_property_investigation_and_analysis). Licence not stated.
- **[GUIDANCE from MEASURED] Furniture-type cyclic stepped loading, edgewise bending:** allowable design stress no more than **54% (plywood), 64% (OSB) and 68% (particleboard) of MOR**. "Fatigue performance of wood composites subjected to edgewise bending stresses," *Wood and Fiber Science* (via Gale). [Gale record](https://link.gale.com/apps/doc/A172382661/AONE?u=googlescholar&sid=AONE&xid=4af20c01). Paywalled. These figures are for low-cycle stepped tests, not 10⁷+ cycles.
- **[MEASURED] Wood-epoxy laminates:** reversed loading (R = −1) is the most damaging. At low stress and long life, compression-compression outlasts tension-tension. [ResearchGate](https://www.researchgate.net/publication/225829557_Fatigue_damage_and_hysteresis_in_wood-epoxy_laminates)

### Inferences
- For continuous vibration service (10⁸–10⁹ cycles), conservative working levels drawn from the above: about **25% of static MOR for reversed bending** of plywood or solid wood, and about **35% of compressive strength** for compression-dominated loading. Then reduce further for knots or slope of grain (about −10 to −20 points in Table 5-17), moisture, and heating.
- Damping inserts should be kept in compression-compression (R > 0) where possible. Compression has the highest fatigue ratio and avoids the reversed-bending penalty.
- Self-heating from hysteresis matters for damping elements, because the energy they dissipate becomes heat. The 15 °C rise at 40 Hz near the 10⁶-cycle stress level is a measured warning.

### Gaps
- No primary open-access plywood S-N curve with R ratio, MC and frequency fully stated was retrieved. The "27% at 5 × 10⁷" figure needs its primary source.
- No fatigue data were found for wood in bolt bearing (dowel embedment under cyclic load) against steel side plates.

---

## 6. Fire and temperature limits of wood inside metal assemblies

### Takeaway
- **Long-term thermal limit: keep wood surfaces below about 80 °C.** This is FPL's figure for avoiding incipient degradation and lowered ignition temperature under prolonged exposure. Repeated heating is cumulative.
- Strength losses at elevated temperature are partly irreversible. The Wood Handbook figures go to 66–82 °C.
- In fire, char advances about 0.8 mm/min at first, then about 0.6 mm/min. The char base is at about 300 °C.
- Metal parts conduct heat into the wood; no quantified data on this were retrieved here.

### Cited findings
- **[GUIDANCE] Wood Handbook 2021, Ch. 18 "Fire Safety of Wood Construction" (Dietenberger & Hasburgh).** Public domain. [PDF](https://research.fs.usda.gov/download/treesearch/62268.pdf)
  - In prolonged exposure, wood "has been known to ignite at temperatures much lower than" normal ignition. A safe margin is gained "if surface temperatures of heated wood are maintained **below approximately 80 °C**." 80–100 °C has been recommended as a safe surface temperature.
  - **[MEASURED compilation]** Pyrolysis regimes:
    - 100–200 °C: dehydration.
    - 200–300 °C: some components start to pyrolyse.
    - 300–450 °C: main pyrolysis.
    - Unpiloted ignition by convective heating has been reported as low as 270 °C and as high as 470 °C.
  - Under ASTM E119 exposure, ignition takes about 2 min. Char then advances about **0.8 mm/min for 8 min**, then about **0.6 mm/min**. A char depth of 38 mm at 1 h is used for design. The char base is taken as 300 °C (288 °C).
- **[MEASURED compilation] Wood Handbook Ch. 5, temperature effects:**
  - Immediate, reversible property changes: Table 5-16 gives equations for MOE and MOR versus temperature.
  - Irreversible degradation at elevated temperature depends on MC, heating medium, time and species.
  - Residual MOR of lumber was measured after long exposure at 66 °C (75% RH) and 82 °C (80% RH) (Green et al. 2005).
  - "Repeated exposure to elevated temperature has a **cumulative** effect ... the property loss will be about the same after six 1-month exposures as it would be after a single 6-month exposure."
  - [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)
- **[GUIDANCE] Wood Handbook Ch. 5:** creep roughly doubles to triples for a 28 °C rise (see section 1). [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)

### Inferences
- For continuous service next to metal that may be heated (motors, enclosures in sun), adopt **≤ ~60–80 °C at the wood surface** as a hard long-term limit, with the lower end where creep and preload matter.
- Metal frames conduct heat. Exposed steel or aluminium connectors in fire are expected to char the wood locally faster around the fasteners, but no measured rate was retrieved.

### Gaps
- The Eurocode 5 Part 1-2 (EN 1995-1-2) rules for unprotected steel connectors (fire resistance of steel-to-timber dowelled connections) were not retrieved from an open source. EN standards are copyrighted and not open.
- No measured char-depth increase around embedded steel fasteners was retrieved.
- No data were found on wood-aluminium assemblies in fire. Aluminium loses strength at much lower temperatures than steel, but no source was retrieved here.

---

## 7. Long-term behaviour of wood in vibration-damping roles: does the loss factor drift with age or moisture?

### Takeaway
- **Moisture and temperature strongly change wood's loss factor.** Damping is lowest at about 6% MC at room temperature and rises toward both oven-dry and fibre saturation. Above about 10% MC it rises steeply with temperature.
- Logarithmic decrement ranges from about 0.02 (hot, dry wood) to about 0.1 (hot, moist wood).
- **Ageing:** heating at low humidity (a proxy for natural ageing) leaves tan δ unchanged or slightly lower. Heating at high humidity raises tan δ "drastically" through hemicellulose breakdown.
- No direct measured long-term drift of the loss factor for wood in a metal-frame damper was found.

### Cited findings
- **[GUIDANCE/MEASURED compilation] Wood Handbook 2021, Ch. 5, "Internal Friction".** Public domain. [PDF](https://research.fs.usda.gov/download/treesearch/62244.pdf)
  - There is an MC at which internal friction is a minimum. Away from it, internal friction rises toward 0% and toward fibre saturation.
  - The minimum is at about **6% MC at 23 °C**, about **14% at −20 °C**, about **4% at 70 °C**, and near 0% at 90 °C.
  - Above 0 °C and above about 10% MC, "internal friction increases strongly as temperature increases, with a strong positive interaction with moisture content." Very dry wood tends to the opposite.
  - Logarithmic decrement ranges from "about **0.1 for hot, moist wood** to less than **0.02 for hot, dry wood**."
- **[MEASURED] Spruce (Picea abies) damping versus MC,** time-scale decomposition (2024). Damping first falls, then rises, as MC increases; it is about 9% higher radially than tangentially in mode 1. [PMC11125050](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11125050/) (MDPI *Polymers*, open access CC BY).
- **[MEASURED] Hygrothermal "ageing" treatments of spruce** (Endo, Obataya et al., *Wood Science and Technology*; University of Tsukuba repository):
  - After treatment at **≤80% RH, tan δ decreased** and E′/ρ increased, "mainly because of the reduction in EMC".
  - High-humidity heating raised tan δ, linked to depolymerisation of hemicelluloses.
  - [Tsukuba repository PDF](https://tsukuba.repo.nii.ac.jp/record/39814/files/endo_WST.pdf)
- **[MEASURED] Zeniya, Matsuo & Obataya (2016 symposium):** "By heating at low HRH, the tanδ remains unchanged or slightly decreases." Under high humidity, tan δ "increased drastically". [Tsukuba repository](https://tsukuba.repo.nii.ac.jp/record/39720/files/wsc_nanami.pdf)
- **[MEASURED] Hygrothermal treatment of green wood** raised tan δ and lowered E′/ρ, through release of locked-in growth stress. *J. Mater. Sci.* 2018. [DOI](https://www.doi.org/10.1007/S10853-018-3082-X)
- **[GUIDANCE/review] Obataya's review:** "aging is believed to improve the stability and acoustic quality" of instrument wood; the mechanism "is still under debate". [Aussois 2013 slides](https://mecamat.ensma.fr/Aussois/2013/Conferences/Obataya.pdf)
- **[MEASURED, not read] 130-year-old vs new spruce damping:** *Acta Physica Polonica A* 133(5) (2018). [PDF](https://przyrbwn.icm.edu.pl/APP/PDF/133/app133z5p20.pdf). Results not extracted.
- **[MEASURED] Csoka (2003):** temperature and MC influence logarithmic decrement significantly; excitation frequency had little effect (search summary). [FAO AGRIS record](https://agris.fao.org/search/en/records/647242432c1d629bc9790cd9)

### Inferences
- In a metal frame, the "drift" of a wood damper will be dominated by **seasonal MC and temperature swings**, not by slow ageing. Holding MC near the damping minimum (about 6% at room temperature) gives the *lowest* damping. A wood damper therefore has its highest and most stable loss factor away from that minimum, but higher MC also brings creep, preload loss and corrosion risk (sections 1 and 3). This is a direct design tension.
- Sealed or MC-stabilised wood (coated plywood, or thermally modified wood) should give the most repeatable loss factor over life. Damping performance should be specified as a band over the expected MC and temperature range.
- Hysteretic self-heating (section 5) raises temperature and, at MC above 10%, raises internal friction further. That is a positive feedback to bound with a temperature limit.
- Joint damping in a bolted wood-metal assembly (interface friction) will fall as preload decays (section 1). This is a separate and likely larger drift than the material loss factor, but it was not quantified in the sources found.

### Gaps
- No time-series of loss factor for wood or plywood under continuous vibration in service, at constant or cycling MC, over months to years, was found.
- No data were found on how adhesive or glue lines in plywood change damping with age or moisture.
- The 130-year spruce results were not read.
