# Binderless plant composites: evidence for the process rules (D-bpc-4, D-bpc-5)

Research note, 2026-12-10. It supports §14 of `BINDERLESS_PLANT_COMPOSITES_PLAN.md`:
- D-bpc-4: the temperature ceiling (220 °C operating, 235 °C hard abort, nothing at 250 °C or above);
- D-bpc-5: the fume chain (capture, condense, biofilter, char polish, monitor);
- bio-glue and feedstock-exclusion facts that feed both rules.

The plan file itself is not edited here.

**Labels used throughout**
- **[D]** demonstrated: a measured result in the cited source. I read the abstract or full text, or quote a
  regulator text directly.
- **[R]** regulatory text, quoted from the legal or agency document.
- **[I]** inference: my reasoning from the cited data, or general chemistry not tied to one measurement. Treat it
  as a hypothesis to test.
- **[U]** unverified: from memory or a secondary summary, and not checked against the primary source in this pass.
  Confirm it before ruling.

Heating-rate caveat: TGA onsets move up 10–40 K with faster heating, so different papers' numbers don't compare
exactly. A press platen heats the mat surface almost instantly but holds it for minutes, which is closer to
isothermal torrefaction than to a 10 K/min TGA ramp.

---

## 1. Thermal degradation onsets, tar/smoke and PAH temperatures

### 1.1 Polymer decomposition windows

| Material / component | Window (main mass loss) | Conditions | Source | Label |
|---|---|---|---|---|
| Hemicellulose (xylan model) | 220–315 °C | TGA, N2 | Yang, Yan, Chen, Lee, Zheng 2007, *Fuel* 86:1781–1788, doi:10.1016/j.fuel.2006.12.013 | [D] |
| Cellulose (model) | 315–400 °C | same | same | [D] |
| Lignin | slow, broad mass loss from about 160 °C up to 900 °C | same | same | [D] (abstract figure recalled from the paper; the snippet confirmed hemicellulose and cellulose) |
| Bamboo (*Phyllostachys pubescens*) hemicellulose fractions | major pyrolysis **187–346 °C**, Ea 24–45 kJ/mol | TG-DTG, N2, 10 K/min | Peng et al. 2012, *BioResources* 7(1):374–390 (bioresources.cnr.ncsu.edu, BioRes_07_1_0374) | [D] |
| Bamboo (whole) | cellulose and hemicellulose 220–390 °C; lignin mainly above 400 °C. Moso bamboo fibre 232–390 °C | TGA | secondary search snippets (BioResources / Springer); primary papers not opened | [U] |
| Wood, torrefaction regimes | below 250 °C: "limited devolatilisation and carbonisation" of **hemicellulose** only. Lignin and cellulose change chemically but lose little mass. Above 250 °C, hemicellulose decomposes extensively and lignin and cellulose start to devolatilise. Lignin softens (regime B) below that | review plus own experiments | Bergman, Boersma, Zwart, Kiel 2005, ECN-C--05-013, §2.1 (publications.tno.nl/publication/34628503/1cn2B7/c05013.pdf) | [D] |
| Torrefaction products | water dominates. The organics are mostly **acetic acid, methanol and 2-furaldehyde (furfural)**, plus "lipids" (waxes, fatty acids) that evaporate unchanged | 250–300 °C runs | Bergman et al. 2005, §2.1.2 | [D] |
| Deciduous wood and straw vs conifer | beech, willow and straw give **more volatiles** (more methanol and acetic acid) than larch at 225–300 °C | torrefaction | Prins, Ptasinski, Janssen 2006, *J. Anal. Appl. Pyrolysis* 77:35–40, doi:10.1016/j.jaap.2006.01.001 (Part 2) | [D] (from a record summary; full text not opened) |
| Pine, ash, miscanthus, **wheat straw** condensables | quantified at 250, 280 and 300 °C; mass balance 96–103 % | torrefaction | Lê Thành, Commandré, Valette, Volle, Meyer 2015, *Fuel Process. Technol.* 139:226–235, doi:10.1016/j.fuproc.2015.07.001 | [D] (scope only; numbers not read) |
| Rice husk / straw / bagasse | DTA exotherm peaks at 350 °C and 475 °C (1985 study) | DTA | secondary snippet | [U] |

Straw and other grasses are more reactive than wood [I]. Straw carries more hemicellulose (bagasse up to 34 %:
Kusumah 2018 thesis abstract, *Sustainable Humanosphere* 14:23) and more potassium, which catalyses early
breakdown. Prins 2006 also reports straw giving more volatiles. Expect straw boards to emit more at the same
setpoint than wood boards.

### 1.2 Tar, smoke and ignition

- **Condensable "tar" in the pyrolysis sense** comes from cellulose depolymerising (anhydrosugars, then aromatics).
  - Cellulose's window starts at about 315 °C (Yang 2007) [D].
  - Below 250 °C the condensables are reaction water, small acids, methanol, furfural, and evaporated
    extractives ("lipids") (Bergman 2005) [D].
  - The extractives and heavier organics condense on cold surfaces "similar to tar in biomass gasification"
    (Bergman 2005, §2.3) [D]. So fouling condensate forms even in the low regime.
- **Visible haze does not prove degradation.** US EPA AP-42 §10.6.1 (3/2002) says that from wood dryers, "the
  condensible PM and a portion of the VOCs leave the dryer stack as vapor but condense at normal atmospheric
  temperatures to form liquid particles or mist that creates a visible **blue haze**. Both the VOCs and
  condensible PM are primarily compounds evaporated from the wood"
  (https://www.epa.gov/sites/default/files/2020-10/documents/c10s06-1.pdf) [R].
  - Consequence [I]: a smoke or opacity sensor on the press duct will see haze at 200–220 °C from extractives,
    acetic acid and furfural mist.
  - Its alarm threshold must be set from a baseline run, not at "any visible smoke".
- **Ignition of wood:** "the ignition temperature is around **250 °C** for wood exposed to the minimum heat flux
  possible for ignition, and … it invariably ignites, at least initially, in a **glowing mode**". Piloted
  flaming ignition happens at surface temperatures of 300–365 °C (Babrauskas 2002, *J. Fire Prot. Eng.*
  12:163–189, doi:10.1177/10423910260620482) [D]. The review says panel products behave like solid wood.

### 1.3 PAH formation temperature

- **Keiluweit, Kleber, Sparrow, Simoneit, Prahl 2012**, *Environ. Sci. Technol.* 46:9333–9341,
  doi:10.1021/es302125k [D]. Grass and wood chars were made in 100 °C steps from 100 to 700 °C.
  - Solvent-extractable PAHs in chars from 400 and 500 °C "greatly exceed those observed at higher and lower
    temperature".
  - Peak values: 22 µg/g for grass at 500 °C, and 5.9 µg/g for wood.
  - So the PAH maximum is 400–500 °C, and chars made at 300 °C or below carry much less.
  - **Grass makes about 4× more PAH than wood.**
- **Hale et al. 2012**, *Environ. Sci. Technol.* 46:2830–2838, doi:10.1021/es203984k [D].
  - About 50 slow-pyrolysis biochars held 0.3–45 µg/g total PAH, and PAH fell with longer time and higher
    temperature.
  - The maximum PCDD/F in a 300 °C char was 12.2 pg/g (as summarised by a USDA compilation).
- **Gas-phase PAH in pyrolysis vapours** rises steeply only at 700–900 °C (several fast-pyrolysis studies seen in
  search; not cited individually) [U].
- **Long holds at 200–260 °C: the one positive finding.** Kamdem, Pizzi, Triboulot 2000, *Holz Roh- Werkst.*
  58:253–257, doi:10.1007/s001070050420 [D].
  - Solvent extracts of mildly heat-treated (retified) timber held "**derivatives of phenanthrene** as well as
    other classes of polyaromatic compounds".
  - These were **not quantified**: "the lack of quantification … does not allow to ascertain if the final product
    is toxic or not".
  - Retification runs at roughly 180–260 °C for hours. The exact temperature of their sample was not confirmed.
  - Peters, Fischer, Fischer 2008 (*BioResources* 3(2):491–502) repeat this concern. They note such products
    occur "in low concentrations and cannot be properly analyzed" by headspace GC.
  - I found **no quantitative benzo[a]pyrene or PAH16 measurement in thermally modified wood** (gap) [D: absence
    in search].
- **Dioxins at torrefaction temperature from contaminated feedstock.** These also bear on §5.
  - Edo, Skoglund, Gao, Persson, Jansson 2017, *Waste Manag.* 68:646–652, doi:10.1016/j.wasman.2017.06.017 [D].
    They torrefied demolition and construction wood, MSW and RDF at **220 °C for 90 min**. PCDD/F appeared in
    the process **emissions**, and chlorine migrated from the feedstock to the gas.
  - Gao, Edo, Larsson, Jansson et al. 2017, *J. Anal. Appl. Pyrolysis* 123:126–133,
    doi:10.1016/j.jaap.2016.12.015 [D]:
    - torrefying **particle board** formed 7,200 ng/kg PCDD, against 13–27 ng/kg for stemwood, bark and cassava;
    - a treated **telephone pole** showed a 44-fold rise in PCDF.
    - Their torrefaction temperature was not confirmed here [U].

### 1.4 Are 220 °C and 235 °C "a good bit under"?

| Hazard onset | Typical onset | Margin vs 220 °C operating | Margin vs 235 °C abort |
|---|---|---|---|
| Hemicellulose devolatilisation (acetic acid, methanol, furfural, CO2) | about 190–220 °C | **none.** Binderless bonding relies on this | none |
| Bergman's "high regime" (vigorous hemicellulose loss, start of lignin and cellulose devolatilisation) | 250 °C | 30 K | 15 K |
| Glowing ignition of wood at minimum heat flux | about 250 °C | 30 K | 15 K |
| Cellulose depolymerisation (true tar, anhydrosugars) | about 300–315 °C | 80–95 K | 65–80 K |
| PAH maximum in chars | 400–500 °C | 180 K or more | 165 K or more |
| Gas-phase PAH growth | 700 °C or more | 480 K or more | 465 K or more |

### What this means for the rule

- **Keep 220 °C operating and 235 °C abort.** Both sit far below cellulose tar (about 300 °C) and PAH formation
  (400 °C or more). But they are **not** below hemicellulose breakdown, so the press **will** always emit acetic
  acid, formic acid, methanol, furfural and extractive haze. That is the job of D-bpc-5, not something the ceiling
  can remove.
- **The margin that matters is the 15 K between the 235 °C abort and the 250 °C glowing-ignition and
  high-torrefaction threshold.** Proposed additions [I]:
  - **Never raise the abort.** The "≥250 °C needs a reviewed exception" line is correct, and 250 °C should be
    treated as a fire limit, not just a chemistry limit.
  - **Add a time-at-temperature cap**, because the only PAH-type evidence at these temperatures comes from long
    holds (Kamdem 2000). Example: cumulative mat-surface minutes above 210 °C per cycle, set from the longest
    cycle in the qualified recipe. Each feedstock recipe states its own cap.
  - **Hot boards out of the press are a smouldering risk.** Cool them before stacking; don't hot-stack. Log the
    board-core temperature at unloading. [I, by analogy with panel-industry practice; not sourced here]
  - For **straw and grass feedstocks**, consider a lower operating setpoint (about 200–210 °C), because they are
    more reactive and make about 4× more PAH than wood at equal char temperature (Keiluweit). [I]
- **Record platen and mat-surface temperature.** The mat core sits near a steam plateau of about 100–130 °C for
  much of the cycle (Zombori, Kamke, Watson 2004, *Wood Fiber Sci.* 36:195–209; Rofii et al. 2014, *J. Wood Sci.*
  60:414–420, doi:10.1007/s10086-014-1418-y [U: plateau values not read]). So a core thermocouple alone
  under-reads the surface exposure.
- **Before ruling the numbers final,** commission one GC-MS PAH16 analysis (board extract plus condensate) on the
  first qualified recipe at its longest cycle. This closes the quantification gap left by Kamdem 2000.

---

## 2. VOCs from hot pressing and drying: compounds, amounts, fate, exposure limits

### 2.1 What is emitted

- **From wood itself, no resin:** formaldehyde, acetaldehyde, acetic and formic acid, methanol, furfural and
  5-methylfurfural, HMF, terpenes (α-pinene, β-pinene, camphene, limonene in softwoods), and hexanal and other
  aldehydes from extractive oxidation.
  - Bertheau, Simon, Raynaud 2024, *Appl. Sci.* 14:1266, doi:10.3390/app14031266, a review aimed at binderless
    boards [D].
  - Example in that review: birch particles bonded with suberinic acid and pressed at 226 °C for 9.5 min emitted
    49 VOCs. **Furfural (21 % of peak area), acetic acid (14 %) and 5-methylfurfural (13 %)** dominated.
- **Natural formaldehyde from heated wood:**
  - Wood emits formaldehyde from polysaccharide degradation even without resin, and emission rises steeply with
    processing heat (Salem & Böhm 2013, *BioResources* 8(3):4775–4790, doi:10.15376/biores.8.3.4775-4790) [D].
  - Primary studies: Schäfer & Roffael 2000, *Holz Roh- Werkst.* 58:259–264, doi:10.1007/s001070050422; Roffael
    2006, *Holz Roh- Werkst.* 64:144–149, doi:10.1007/s00107-005-0061-0 [D: titles and scope; numbers not read].
- **Press VOCs rise with platen temperature and press time.**
  - Barry, Corneau, Lovell 2000, *Forest Prod. J.* 50(10):35–42 [D]. Formaldehyde, methanol, phenol and TVOC
    ("mainly terpenes") from UF/PF particleboard all increased with platen temperature, pressing time and resin
    content.
  - Furnish species and mat moisture changed both the nature and the amount.
- **Thermally modified wood:** after treatment, the board emits less TVOC than untreated pine. TVOC was 1,486,
  828 and 235 µg m⁻² h⁻¹ for untreated, 180 °C-treated and 230 °C-treated Scots pine. The emissions moved from
  terpenes to acids and furans (Mayes & Oksanen, as tabulated in Bertheau 2024) [D, secondary]. Also Manninen et
  al. 2002, *Atmos. Environ.* 36:1763 [U].

### 2.2 How much: concentrations at a real press

**Full-scale press exhaust, inlet to the biofilter** [D]. Source: Bureau Veritas for Decorative Panels
International, Alpena MI, hardboard press plus cooler, 12 Oct 2017, three 60-min runs. Michigan EGLE file B1476
(https://www.deq.state.mi.us/Aps/downloads/SRN/B1476/B1476_TEST_20171012.pdf).
- Formaldehyde 25 ppmv (wet), or 6.7 lb/h.
- Methanol 46.5 ppmv, or 13.2 lb/h.
- Total hydrocarbon (as C) 404 ppmv.
- This is a resin and oil-tempered hardboard line, so it is an **upper-bound analogue** for a binderless press of
  much smaller throughput [I].

**EU benchmark for what a treated press stack should achieve** [R]. Source: BAT conclusions, Commission
Implementing Decision (EU) 2015/2119, Table 3 (https://www.legislation.gov.uk/eudn/2015/2119/data.html). BAT-AELs
for **press** emissions, averaged over the sampling period:

| Pollutant | BAT-AEL (mg/Nm³) |
|---|---|
| Dust | 3–15 |
| TVOC (as C) | 10–100 |
| Formaldehyde | 2–15 |

For dryers (Table 1), PB TVOC is <20–200 mg/Nm³ and formaldehyde <5–10.

**Lumber-drying HAP factors** (Milota, Oregon State, methanol and formaldehyde lb/MBF) were found only by title
in this pass [U].

### 2.3 Atmospheric fate, biodegradability and bioaccumulation

| Compound | Main atmospheric sink | Lifetime | Readily biodegradable? | log Kow / bioaccumulation |
|---|---|---|---|---|
| Methanol | OH | about 12 d [D: Atkinson & Arey 2003, *Chem. Rev.* 103:4605, doi:10.1021/cr0206420, lifetime table] | yes [U: OECD SIDS] | −0.77, none |
| Formaldehyde | photolysis and OH | about 4 h photolysis, about 1.2 d OH [D: Atkinson & Arey 2003] | yes [U] | 0.35, none |
| Acetaldehyde | OH | about 9 h [D: Atkinson & Arey 2003] | yes [U] | about 0.45, none |
| Acetic acid | wet and dry deposition plus OH | **2.3 d** global mean [D: Paulot et al. 2011, *Atmos. Chem. Phys.* 11:1989, doi:10.5194/acp-11-1989-2011] | yes [U] | −0.17, none |
| Formic acid | deposition plus OH | **3.2 d** [D: Paulot 2011] | yes [U] | −0.54, none |
| Furfural | OH | about 4–8 h [I: calculated from k_OH ≈ 3.5×10⁻¹¹ cm³ s⁻¹ (Bierbach, Barnes, Becker 1995, *Atmos. Environ.* 29:2651, doi:10.1016/1352-2310(95)00096-h) at [OH] 1–2×10⁶ cm⁻³] | yes [U] | 0.41, none |
| α-Pinene | O3, OH, NO3 | hours (about 2.6 h OH, about 4.6 h O3, minutes NO3 at night) [D: Atkinson & Arey 2003] | ECB PBT fact sheet: turpentine α-pinene fraction "**not considered as a PBT substance**"; no measured BCF for α- or β-pinene [D: ECHA/ECB document] | about 4.4–4.8 (screening flag only). Fast metabolism, not PBT [D/U] |
| **Chloromethane (CH3Cl)** from straw | OH | **about 1 yr** [U] | n/a | low. **The one long-lived product.** Formed from chloride and plant pectin, with emissions that "rose dramatically when temperatures increased" (Hamilton, McRoberts, Keppler, Kalin, Harper 2003, *Science* 301:206–209, doi:10.1126/science.1085036) [D] |

Confirmation asked for:
- **None of the main press VOCs is persistent or bioaccumulative** [D/I]. They live hours to days and are readily
  biodegraded.
- **Caveats:**
  - α-Pinene and terpenes are **ozone and secondary-organic-aerosol precursors** on a sunny day. They are short-term
    local air-quality contributors, not persistent [I].
  - **Chloromethane from chloride-rich straw** is long-lived and ozone-depleting. The amount at 220 °C is unknown;
    measure it in straw trials [I].
  - **Furfural** is classified EU CLP Carc. 2 (suspected carcinogen) [U: Annex VI entry not fetched]. Bertheau 2024
    also lists it among CMR-type compounds.

### 2.4 Occupational exposure limits for the main compounds

| Compound | OSHA PEL (8 h TWA) | NIOSH REL | ACGIH TLV | EU limit |
|---|---|---|---|---|
| Formaldehyde | 0.75 ppm; STEL 2 ppm [R: NIOSH NPG npgd0293] | Ca, 0.016 ppm TWA; C 0.1 ppm (15 min) [R] | 0.1 ppm TWA, 0.3 ppm STEL [U] | **Binding 0.37 mg/m³ (0.3 ppm) TWA, 0.74 mg/m³ (0.6 ppm) STEL**. Directive (EU) 2019/983 amending 2004/37/EC; a 0.5 ppm transitional limit applied only to health care, funeral and embalming until 11 Jul 2024 [R] |
| Furfural | 5 ppm (20 mg/m³), skin [R: NPG npgd0297]; IDLH 100 ppm | see App. D | **0.2 ppm, skin (2016)** [D: OSHA chemical data page / WorkSafeBC] | no EU IOELV found. EU-LCI (indoor, not an OEL) 10 µg/m³ [U] |
| Acetic acid | 10 ppm (25 mg/m³) [R] | 10 ppm; ST 15 ppm [R]; IDLH 50 ppm | 10 / 15 ppm [U] | **IOELV 25 mg/m³ (10 ppm), STEL 50 mg/m³ (20 ppm)**, Directive (EU) 2017/164 [R] |
| Formic acid | 5 ppm (9 mg/m³) [R]; IDLH 30 ppm | 5 ppm [R] | 5 / 10 ppm [U] | IOELV 9 mg/m³ (5 ppm) [R: Directive 2006/15/EC annex] |
| Methanol | 200 ppm (260 mg/m³) [R] | 200 ppm, ST 250 ppm, skin [R] | 200 / 250 ppm [U] | IOELV 260 mg/m³ (200 ppm), skin [R: 2006/15/EC] |
| Acetaldehyde | 200 ppm [R] | Ca [R] | C 25 ppm [U] | — |
| **Hardwood dust** (shop, not press) | — | — | — | **Binding 2 mg/m³**. It was 3 mg/m³ until 17 Jan 2023, and applies to all wood dust in a hardwood mix (Directive (EU) 2017/2398) [R] |

### What this means for the rule

- The fume chain's target compounds are confirmed: acetic and formic acid, methanol, furfural, natural
  formaldehyde, and terpenes, plus haze-forming extractives.
- **Set the workshop alarm on formaldehyde and furfural.** They have the lowest limits: formaldehyde 0.3 ppm EU;
  furfural 0.2 ppm ACGIH.
- **Benchmark the stack against the EU press BAT-AELs:** TVOC ≤100 mg/Nm³ and formaldehyde ≤15 mg/Nm³ as upper
  bounds, aiming for the low end.
- None of these compounds persists. The rule should add a **chloromethane check for straw feedstocks**, the one
  long-lived product.
- The shop also needs **dust** control at the 2 mg/m³ hardwood limit. That is outside D-bpc-5, but it is the larger
  chronic hazard in a woodshop [I].

---

## 3. Fume treatment

### 3.1 Biofilters on wood-panel presses: demonstrated performance

**US regulation already accepts biofilters for press exhaust** [R].
- 40 CFR 63 subpart DDDD (Plywood and Composite Wood Products MACT), Table 1B, covers "reconstituted wood product
  presses" and "board coolers".
- To comply, an add-on control system must do one of these: reduce THC by 90 %; reach 20 ppmvd THC; reduce
  methanol by 90 % (or reach ≤1 ppmvd); or reduce formaldehyde by 90 % (or reach ≤1 ppmvd).
- "Biofilter" is defined as an enclosed system that contacts emissions "with a solid media (**such as bark**)"
  using microbes to make CO2, water and salts.
- §63.2262(m): an operating limit on **bed temperature** is set from the performance test, monitored as 15-minute
  averages (eCFR, Title 40 Part 63 Subpart DDDD).

**AP-42 §10.6.1** [R]: "Biofiltration systems are also used effectively for control of … organic compounds, NOx, CO,
and PM from press exhaust streams".
- Media: "bark, wood chips, or synthetic media".
- Bed: "three- to six-foot deep" (0.9–1.8 m).
- Caveat: "less water soluble compounds (such as **pinenes**) are generally more difficult to control using a
  biofilter than are the more water-soluble compounds (such as formaldehyde)".

**Full-scale measured removal**, Michigan EGLE test reports [D]:

| Site / test | Media and setup | Formaldehyde | Methanol | THC |
|---|---|---|---|---|
| Decorative Panels Intl., Alpena, No. 1 Biofilter, 12 Oct 2017 (file B1476_TEST_20171012) | press in a permanent total enclosure → water scrubber with NaOH to neutral pH, humidifying → 6-cell **Douglas-fir bark** biofilter, bed at 83 °F (28 °C) | **90 %** (25 → 2.1 ppm) | **61 %** (46.5 → 15.6 ppm) | **81 %** |
| Same unit, later test 2017 (search summary) | same | 81–86 % | 31–54 % (the press was "not operating properly") | — |
| Same unit, 2014 (search summary) | same | 86–87 % | 60–62 % | — |
| Michigan press biofilter No. 3, 2015 (search summary) | — | about 94 % | about 72 % | — |

The rows marked "search summary" came from WebSearch extracts of EGLE files B1476_TEST_20140411 and _20150917 and
were not opened [U]. The Alpena row is [D].

**Lab and pilot rates for the hard compounds:**
- Kong, Farhana, Fulthorpe, Allen 2001, *Environ. Sci. Technol.* 35:4347–4352, doi:10.1021/es010639i [D]. These are
  **thermophilic biotrickling filters** aimed at forest-products VOCs. Methanol removal exceeded 100 g m⁻³ h⁻¹ up to
  **70 °C**. α-Pinene was removed up to 60 °C, best at **55 °C (up to 60 g m⁻³ h⁻¹)**. The filters recovered within
  days after a 2-week shutdown.
- Dhamwichukorn, Kleinheinz, Bagley 2001, *J. Ind. Microbiol. Biotechnol.* 26:127–133, doi:10.1038/sj.jim.7000079
  [D], thermophilic at 55 °C, inlet 110 ppmv methanol and 15 ppmv α-pinene:
  - methanol over 98 % at 10.9 min residence;
  - **α-pinene only 23–26 %** at 6–11 min, but 95 % or more at 18 min, or with a surfactant at 6 min.
- Leson & Winer 1991, *J. Air Waste Manage. Assoc.* 41:1045–1054, doi:10.1080/10473289.1991.10466898 [D]: control
  efficiencies "more than 90 percent … for many common air pollutants" in German and Dutch full-scale filters,
  cheapest for "readily biodegradable pollutants in low concentrations". The paper cites surface loadings of about
  275 m³ m⁻² h⁻¹, which is roughly 13 s empty-bed residence time (EBRT) for a 1 m bed [I: my arithmetic].

**EBRT and media** [I with support]:
- Agricultural and odour biofilters use EBRT of 3–10 s on a 70:30 wood-chip:compost mix (Kansas State MF3387;
  Hood et al. 2011, ASABE paper doi:10.13031/2013.37394, 7.6 s).
- VOC filters for methanol and formaldehyde need tens of seconds (AP-42 bed depth 0.9–1.8 m at normal face
  velocities).
- **Terpenes need minutes**, or a trickling filter or surfactant (Dhamwichukorn 2001).
- Size for the terpene-rich case only if softwood is pressed. Binderless straw, bamboo and hardwood are low in
  terpenes, so methanol, acids, furfural and formaldehyde dominate, and those are the easy, water-soluble ones.

**EU BREF / BAT** [R]:
- **Bioscrubbers** are listed techniques for the press (BAT 19e) and dryer (BAT 17g).
- Description: "a biofilter combined with a wet scrubber that preconditions the waste gas by removing dust and
  lowering the inlet temperature".
- Biofilters are "sensitive to dust, high temperatures or high variation in the waste gas inlet temperature"
  (Decision (EU) 2015/2119, §1.4.1).

### 3.2 Condensate handling

- What full-scale practice does [D]: Alpena drains scrubber water partly to recirculation and partly "to the onsite
  water treatment system" (EGLE B1476 report §2.3).
- What the EU expects for wet abatement water [R]: settling, flotation and biological treatment (BAT conclusions,
  water section).
- The condensate is dilute acetic and formic acid, methanol and furfural in water, with an acidic pH; it is the
  "reaction water plus organics" of Bergman 2005 [I].
- These are all readily biodegradable, so **co-composting or an aerobic bio-treatment step is chemically sound**.
- Furfural is a microbial inhibitor at high concentration [U], so dilute or meter the condensate into compost
  rather than dumping it in slugs [I].
- Neutralise with lime or ash if the biofilter is fed with condensate-wetted media [I].

### 3.3 Activated carbon and biochar polishing

- Zhang, Gao, Zheng, Hu, Creamer, Annable, Li 2017, *Bioresour. Technol.* 245:606–614,
  doi:10.1016/j.biortech.2017.09.025 [D]:
  - 15 biochars from 5 feedstocks, made at **300, 450 and 600 °C**;
  - sorption capacity of **5.6–91 mg/g** for acetone, cyclohexane and toluene;
  - **removal fell with higher pyrolysis temperature**; governed by surface area and the non-carbonised organic
    fraction (partitioning);
  - reusable over 5 sorption–desorption cycles.
- **Small polar molecules (methanol, formaldehyde, formic acid) adsorb poorly on carbon and char** [I/U: general
  adsorption knowledge, not sourced here]. Expect char to polish **terpenes, furfural and odour**, and the biofilter
  to do the methanol and formaldehyde work.
- **Conflict to flag** [I]: making biochar needs 300–600 °C. That is above the D-bpc-4 limit and inside the PAH
  window (Keiluweit 2012). So biochar production must be a separate, separately governed process: a closed retort
  with afterburner and its own fume rule. It is not a by-product of the press.
- **Spent char** that has adsorbed terpenes and furfural can be composted or regenerated [I]. Composting is fine
  for these readily degradable sorbates.

### 3.4 Thermal and catalytic oxidisers as fallback

AP-42 §10.6.1 [R]:
- **RTO**: 788–871 °C combustion chamber, ceramic beds, heat recovery up to 98 % (95 % typical).
- **RCO**: 316–538 °C.
- **TCO**: about 480 °C.
- All are used on panel dryers and presses.

Subpart DDDD credits them at a 90 % reduction like biofilters [R]. Destruction efficiency for well-run RTOs is
commonly 95–99 % (US EPA fact sheet EPA-452/F-03-021) [U].

### What this means for the rule

- **The D-bpc-5 chain matches demonstrated practice**: an enclosure, then a wet scrubber or condenser that also
  humidifies and cools, then a bark biofilter, then monitoring.
- **Stage 2 (condense) is the industry's wet-scrubber step; keep it.** It cools the gas below about 40 °C, or about
  55 °C if going thermophilic, takes out dust and acids, and protects the bed (BREF warning).
- **Expect around 90 % for formaldehyde and 55–70 % for methanol at full scale on bark.** Methanol is the
  breakthrough species, not terpenes, for a non-softwood feedstock.
  - So size the bed for methanol: deeper bed or longer EBRT, and keep it moist and above 20 °C.
  - Or use a thermophilic biotrickling filter if the exhaust arrives hot.
- **Adopt the DDDD metrics as the qualification test:** 90 % reduction of methanol **and** formaldehyde, measured
  inlet and outlet, plus a logged bed-temperature operating window.
- **Ruling needed:** biochar polishing is fine, but char-making is a separate >300 °C process outside D-bpc-4.

---

## 4. Bio-based glues for the same press

### 4.1 Citric acid (CA), alone and with sucrose or glycerol

| Study | Feedstock | Press | Adhesive | Results |
|---|---|---|---|---|
| Umemura, Sugihara, Kawai 2013, *J. Wood Sci.* 59:203–208, doi:10.1007/s10086-013-1326-6 [D] | wood particles, 0.8 g/cm³ | **200 °C, 10 min** | CA:sucrose **25:75**, 30 wt % | MOR **20.6 MPa**, MOE 4.6 GPa, **IB 1.6 MPa**, TS (24 h, 20 °C) **11.9 %**. "Did not decompose even under more severe accelerated treatments". Meets JIS A 5908 type 18 |
| Umemura et al. 2014 (part II), *J. Wood Sci.* 61:40–44, doi:10.1007/s10086-014-1437-8 [D: abstract via search] | same | density and press-temperature series | 25:75 | ester linkages (FTIR) are the bond mechanism. Temperature-series numbers not read [U] |
| Kusumah, Umemura et al. 2017, *J. Wood Sci.* 63:161–172, doi:10.1007/s10086-016-1605-0; thesis abstract *Sustainable Humanosphere* 14:23 (2018) [D] | sweet-sorghum bagasse | tested **140–220 °C**, 2–15 min. **Effective: 200 °C, 10 min** | CA 20 wt % | dry bending, IB and TS met JIS type 18. Wet bending measured. Screw-holding failed type 18. "Low formaldehyde emission", good termite and decay resistance. 20 wt % CA made the board brittle. **CA:sucrose 15:85 or 10:90** gave the best boards, comparable to PF |
| Widyorini, Nugraha, Rahman, Prayitno 2016, *BioResources* 11(2):4526–4535 [D: full text read] | teak | 180 and **200 °C**, 10 min | CA–sucrose, 10 % resin | 200 °C needed for water resistance. Wet test = **2 h boiling** then 1 h in 20 °C water: **wet/dry MOR 0–56 %**, and sucrose-only boards pressed at 180 °C fell apart. Best IB 0.37 MPa with 100 % CA. Binderless control MOR only 3.1 MPa at 200 °C |
| Widyorini, Umemura et al. 2016, *Eur. J. Wood Prod.* 74:57–65, doi:10.1007/s00107-015-0967-0 | bamboo | 180–200 °C | CA | properties not read [U] |
| Nitu, Rahman, Islam, Ashaduzzaman, Shams 2022, *J. Wood Sci.* 68, doi:10.1186/s10086-022-02039-0 [D] | jute stick | **200 °C** | CA:glycerol 40:60 | MOR **19.7 MPa**, TS **9 %**; meets JIS type 18 |
| Sun, Zhao, Umemura 2019, *Polymers* 11:1875, doi:10.3390/polym11111875 [D] | plywood | — | pre-reacted sucrose–CA 75:25 (100 °C, 2 h) | wet shear met GB/T 9846-2015. **Furan rings form** (caramelisation and dehydration) |

**What heated citric acid emits:**
- Wyrzykowski, Hebanowska, Nowak-Wiczk, Makowski, Chmurzyński 2011, *J. Therm. Anal. Calorim.* 104:731–735,
  doi:10.1007/s10973-010-1015-2 [D], TG-MS, TG-FTIR and DSC under argon, 20–400 °C:
  - citric acid loses water to form **cis-aconitic anhydride**;
  - the decomposition is multi-step;
  - final volatile products include **itaconic and/or citraconic anhydride** (m/z 112), plus CO2 and water.
- Onset of decomposition with CO2 loss is "above about 175 °C" [U: Wikipedia-level figure]. Anhydride-producing
  distillation patents run at 190–270 °C [D: patent claims].
- So at 200 °C some CA is lost as **water (intended esterification), CO2 and cyclic anhydride vapour** [I].
- Cyclic anhydrides as a class are **respiratory and skin sensitisers** (maleic anhydride is the classic case)
  [I/U: citraconic and itaconic anhydride classifications not checked].
- **Sucrose at 200–220 °C caramelises to 5-HMF, furfural and furans** (Sun 2019; Xiao et al. 2023, *Forests*
  14:1250, doi:10.3390/f14061250, which found 5-HMF by GC-MS) [D]. That adds furfural load to the fume chain.

### 4.2 Tannin without formaldehyde or hexamine

- **Autocondensation:**
  - Pizzi, Meikleham, Dombo, Roll 1995, *Holz Roh- Werkst.* 53:201–204, doi:10.1007/BF02716424 [D: summary of the
    paper's opening].
  - Polyflavonoid tannins harden **without any aldehyde**. The trigger is the lignocellulosic substrate itself or a
    weak Lewis acid such as **dissolved silica** (and boric acid in later work). Both resin and catalyst are natural
    and non-toxic.
  - A more alkaline extract gives a higher ceiling IB.
  - IB values were not read [U]. Overview: Pizzi 1999, in *Plant Polyphenols 2*, pp. 805–821,
    doi:10.1007/978-1-4615-4139-4_45.
- **Boric acid catalysis:** Efhamisisi, Thévenon, Hamzeh, Karimi, Pizzi, Pourtahmasi 2016, *ACS Sustain. Chem.
  Eng.* 4:2734–2740, doi:10.1021/acssuschemeng.6b00230 [D: search summary].
  - 2–4 % boric acid on tannin solids speeds quebracho autocondensation and lowers its hardening temperature and
    time.
  - Poplar plywood with 50 % quebracho and 2–4 % boric acid met **interior** requirements.
  - Boiling-water data for particleboard: **not found**.
  - Boric acid is EU-classified Repr. 1B [U]. That is a handling issue for a community shop; prefer silica [I].
- **Tannin plus sucrose** (Kyoto group): Zhao & Umemura 2015, *BioResources* 10(2):2444–2460,
  doi:10.15376/biores.10.2.2444-2460 [D].
  - Tannin:sucrose 25:75; the optimum is **220 °C, 10 min**.
  - Meets JIS A 5908 type 18. The board survived a cyclic accelerated-ageing test (dry at 105 °C, **4 h boil**, dry
    at 105 °C).
  - The adhesive's TGA weight loss and endotherm occur at **204 °C and 215 °C**. Cured adhesive contains furan
    rings.
  - Adding CA lowers the optimum to 200 °C (Zhao, Umemura, Kanayama 2016, *BioResources* 11(1):1319–1333,
    doi:10.15376/biores.11.1.1319-1333) [D: search snippet].

### 4.3 Laccase-oxidised tannin plus soy

- Zhang, Liu, Ding, Yao, Essway, Chen 2026, *Polymers* 18:954, doi:10.3390/polym18080954 [D]:
  - waxberry tannin oxidised by laccase (10 % dose, 6 h), giving quinones;
  - blended with soybean meal, oxidised tannin:SM 0.5:1, which crosslinks by Michael and Schiff-base reactions;
  - hot-pressed at **160 °C**;
  - plywood wet shear **0.85 MPa** after the 63 °C soak, +136 % over neat soy;
  - "slightly higher bonding performance than commercial UF resin under **boiling-water** conditions".
- Related non-enzymatic soy plus tannin:
  - larch tannin resin at 5 wt % in soy isolate gave 1.13 MPa wet shear (PMC6418718) [D: search summary];
  - Ghahri, Mohebby, Pizzi et al. 2017, *J. Polym. Environ.* 26:1881–1890, doi:10.1007/s10924-017-1090-6.
- Xiao et al. 2023 (above): tannin–sucrose–soy isolate; high bonding and water resistance [D].

### What this means for the rule

- **Citric-acid systems already sit at 200 °C, inside the ceiling.** Rule them at **≤200 °C platen and ≤10 min**.
  Every Kyoto optimum is 200 °C/10 min except tannin–sucrose at 220 °C.
  - Above 200 °C, CA increasingly decomposes to cyclic anhydrides (sensitisers) and sucrose to furans, so the
    "no harmful fumes" claim holds only with the fume chain running.
  - Prefer **CA:sucrose around 15:85 to 25:75**, or CA:glycerol 40:60, over high-CA mixes. They are less brittle
    and send less CA to decompose.
- **Water resistance is real but partial.** Documented values:
  - wet/dry MOR up to 56 % after a 2 h boil (Widyorini 2016);
  - "no decomposition" after accelerated tests (Umemura 2013);
  - survival of a 4 h boil cycle (Zhao 2015).
  - None proven to EN 312 P5 / EN 321 yet. Keep the sol-gel hypothesis (D-bpc-2).
- **Tannin:** prefer silica-triggered autocondensation (no CMR hardener). Boric acid works but is Repr. 1B [U].
- **Laccase–tannin–soy at 160 °C is the coolest bio-glue route.** It is plywood-proven (veneer faces); particleboard
  data are missing.

---

## 5. Feedstock exclusion facts

### 5.1 Urushiol plants (poison ivy, poison oak, poison sumac, mango)

- NIOSH (*Fast Facts: Protecting Yourself from Poisonous Plants*, DHHS (NIOSH) 2010-118,
  https://www.cdc.gov/niosh/docs/2010-118/; Poisonous Plants topic page) [R]:
  - "Burning these poisonous plants can be very dangerous because the allergens can irritate lungs."
  - Inhaling urushiol carried on smoke particles is a listed exposure route.
  - Recommended protection is at least an R95/P95 respirator, and the guidance excludes wildland firefighters, who
    may need more.
- Mango: Hershko, Weinberg, Ingber 2005, *Contact Dermatitis* 52:3–5, doi:10.1111/j.0105-1873.2005.00454.x [D].
  17 American workers sensitised to poison ivy or oak developed mango dermatitis on **first** contact while picking.
  This shows cross-reacting urushiol-type allergens in mango sap and peel.
- Mango **wood** is widely used in furniture. The allergen is concentrated in sap, bark, peel and leaves [I/U].

### 5.2 Oleander, yew, rhododendron

- **Oleander** (cardenolides, e.g. oleandrin): Langford & Boor 1996, *Toxicology* 109:1–13,
  doi:10.1016/0300-483X(95)03296-R [D].
  - Toxic by ingestion; human mortality "generally very low".
  - Smoke poisoning is "suggested" but there is "a paucity of documented cases". J. Med. Toxicol. 2024,
    doi:10.1007/s13181-024-00993-3, treats casual-contact and skewer poisoning as an **urban legend** [D: title and
    secondary text].
  - Evidence for smoke or dust harm is **weak, not zero**. The glycosides are heat-stable steroids [I].
- **Yew** (*Taxus*; taxine alkaloids, cardiotoxic): Wilson, Sauer, Hooser 2001, *Toxicon* 39:175–185,
  doi:10.1016/S0041-0101(00)00146-X [D: scope]. Lethal by ingestion of foliage. Dust and smoke toxicity were **not
  quantified** in the sources found [I/U].
- **Rhododendron and other Ericaceae** (grayanotoxins: sodium-channel openers, "mad honey"): Jansen et al. 2012,
  *Cardiovasc. Toxicol.* 12:208–215, doi:10.1007/s12012-012-9162-2 [D]. Ingestion toxicity only. **No data** on
  dust or smoke [gap].

### 5.3 Arsenic and cadmium in rice straw and husk

- Abedin, Cresser, Meharg, Feldmann, Cotter-Howells 2002, *Environ. Sci. Technol.* 36:962–968,
  doi:10.1021/es0101678 [D], greenhouse, irrigation water up to 8 mg As/L:
  - **straw As up to 91.8 mg/kg**, the same order as roots (107.5 mg/kg);
  - husk As also rose significantly;
  - grain stayed below 1 mg/kg.
- Williams et al. 2007, *Environ. Sci. Technol.* 41:6854–6859, doi:10.1021/es070627i [D], field survey of 173
  sample sets:
  - **rice shoot/soil As ratio about 0.8, against 0.2 for barley and 0.1 for wheat**;
  - field rice shoots spanned **1–20 mg/kg As**.
- Cadmium: He et al. 2006, *J. Plant Nutr. Soil Sci.* 169:711–716, doi:10.1002/jpln.200525101 [D]. On Cd-contaminated
  Yangtze-delta paddies, brown rice held 0.06–0.99 mg/kg; **straw Cd was highly correlated with grain Cd**.
  Indica cultivars accumulate more. Straw values were not read [U].
- **Release on heating:** see 5.4. Arsenic in its As(III) oxide form can volatilise from about 200 °C (Helsen 2003).
  The bigger exposure routes are dust in the shop and ash or smoke at end of life [I].

### 5.4 Treated wood: CCA, creosote, PCP

- **CCA:** Helsen, Van den Bulck, Van Bael, Mullens 2003, *J. Anal. Appl. Pyrolysis* 68–69:613–633,
  doi:10.1016/S0165-2370(03)00055-X; Helsen & Van den Bulck 2000, *Environ. Sci. Technol.* 34:2931–2938,
  doi:10.1021/es991102w [D]:
  - As release is "inconclusive" at **300 °C** (20 min) and **clear at 320 °C**;
  - **As2O3 "is already released at temperatures as low as 200 °C"**;
  - mechanism: As(V) is reduced to As(III), then volatilises as As4O6;
  - CCA also **lowers** the wood's pyrolysis onset.
- **Creosote:** ATSDR *Toxicological Profile for Creosote* (2024, https://www.atsdr.cdc.gov/toxprofiles/tp85.pdf)
  [R]. Coal-tar creosote is a coal-tar distillate that is **at least 75 % PAHs**, with about 300 compounds. Its
  distillation cut is commonly given as about 200–400 °C [U]. So heating it at 220 °C evaporates naphthalene and
  other light PAHs directly [I].
- **PCP and other treated or recovered wood:**
  - torrefying a treated **telephone pole** raised PCDF 44-fold;
  - **particle board** gave 7,200 ng/kg PCDD (Gao et al. 2017, above) [D];
  - demolition wood at **220 °C, 90 min** emitted PCDD/F (Edo et al. 2017) [D].
  - Technical PCP contains PCDD/F impurities [U: ATSDR PCP profile, not fetched].

### 5.5 Straw chlorine and dioxins at end of life

- Chlorine content [D: secondary, UNEP Stockholm Convention POPs Toolkit, Annex 45, biomass burning,
  https://toolkit.pops.int/Publish/Annexes/A_45_Annex45.html]:
  - **wheat straw about 0.8 % Cl (spring) and 0.08 % (winter)**;
  - **rice straw 0.33 %**;
  - wood is typically about 0.01 % [U].
  - Jenkins, Baxter, Miles, Miles 1998, *Fuel Process. Technol.* 54:17–46, doi:10.1016/S0378-3820(97)00059-3, is
    the standard composition source [values not read].
- **Chlorine release on heating:** Björkman & Strömberg 1997, *Energy Fuels* 11:1026–1032, doi:10.1021/ef970031o
  [D]:
  - **less than 10 % of straw chlorine leaves at 200 °C**;
  - **20–50 % leaves by 400 °C**;
  - 30–60 % is still in the char at 900 °C.
  - Also: CH3Cl from pectin (Hamilton 2003, §2.3) [D].
- **Open burning of straw:** Gullett & Touati 2003, *Atmos. Environ.* 37:4893–4899,
  doi:10.1016/j.atmosenv.2003.08.011 [D: abstract via search]. PCDD/F emission factor about **0.5 ng TEQ/kg**
  for both wheat and rice straw residue. The authors call it a minor US source, about 1 g TEQ/yr.
  - Boards at end of life should go to controlled combustion (proper burnout, flue-gas cleaning) or composting,
    not open fires [I]. Chlorine-rich straw boards resemble the straw case.

### What this means for the rule

**Exclusion list, with grounds:**

| Feedstock | Ground | Strength of evidence |
|---|---|---|
| Urushiol plants (poison ivy, poison oak, poison sumac) | smoke carries the allergen into the lungs (NIOSH) | [R/D] |
| Mango sap, bark and leaves | urushiol-type allergens (Hershko 2005). Clean, debarked mango wood may be re-admitted after review | [D/I] |
| Yew, oleander, rhododendron and other Ericaceae | toxic by ingestion; dust and smoke data absent or weak. Exclusion is precautionary | [D/I] |
| CCA-, creosote- and PCP-treated wood | arsenic and PAH release at or near press temperatures; dioxin formation at 220 °C | [D] |
| **Recovered resin-bonded panels and demolition wood** | dioxin formation at 220 °C (Edo 2017; Gao 2017) | [D] |

- **Rice straw and husk:** admit only with a source declaration. Proposed cut-offs [I] to rule in
  `material_standards`:
  - total As ≤ 2 mg/kg and Cd ≤ 1 mg/kg;
  - reject straw from As-irrigated (South Asian groundwater) or Cd-contaminated paddies.
- **Straw boards:**
  - record Cl content per batch;
  - label boards "**no open burning**" (end of life = compost or controlled combustion);
  - monitor CH3Cl and HCl in early straw trials. Below 10 % of the chlorine leaves at 200 °C, so this is a
    low-level but nonzero emission.

---

## Open items and gaps found

1. No quantitative PAH16 or BaP data for wood or straw held at 200–235 °C. Kamdem 2000 is qualitative only. Run one
   GC-MS PAH16 analysis on board and condensate from the qualified recipe.
2. No binderless-press stack measurements. The concentrations here are from a resin hardboard press (upper bound).
   Measure the first press's inlet and outlet methanol, formaldehyde, furfural, acetic acid and TVOC.
3. Citric-acid decomposition products at 200 °C: their quantity in press exhaust is not measured. Itaconic and
   citraconic anhydride classifications are not checked [U].
4. Michigan press biofilter tests from 2014 and 2015 were seen only as search summaries. Open those PDFs if their
   numbers matter.
5. Numbers marked [U] in the OEL table (ACGIH values) need a licensed TLV booklet or an OSHA chemical-data page
   check.
6. The EN 312 / EN 321 thresholds and the material_standards editions are still owed (from D-bpc-1 and D-bpc-5).
