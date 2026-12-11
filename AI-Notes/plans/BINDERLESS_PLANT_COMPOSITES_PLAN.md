# Binderless Plywood and Renewable Plant Composite Manufacturing Plan (arc `bpc`)

> **Source:** Dustin, 2026-12-10, pasted as a full plan (the text below, kept as given). This supersedes the adhesive-first
> parts of `PLYWOOD_PLANT_FEEDSTOCKS_PLAN.md` (arc plw): binderless hot pressing is the primary route, and bio and
> commercial adhesives fall back to intermediate solutions. The plw sheet-size standard (§7 there) and the plant roster still
> apply.
>
> **Arithmetic checked 2026-12-10 (Claude):**
> - the press-force table (5 MPa × area);
> - 1 m² × 1 mm veneer = 1 L ≈ 0.424 board feet;
> - the 20 mm layer stack;
> - ~10 % hardwood by volume.
>
> All correct. Added for the plw laser sheets at 5 MPa / 2 MPa:
>
> | sheet | at 5 MPa | at 2 MPa |
> |---|---|---|
> | PLY-S 380 × 380 | 73.6 tf | 29.4 tf |
> | PLY-M 580 × 380 | 112.4 tf | 44.9 tf |
> | PLY-L 1000 × 600 | 305.9 tf | 122.4 tf |
>
> **Research status:** §13 research requested; findings in `BINDERLESS_PLANT_COMPOSITES_RESEARCH.md` (written 2026-12-10; notes in `AI-Notes/research_notes/Binderless plant composite research/`),
> with demonstrated vs proposed kept apart.

---

## 1. Objective

Develop an open-source, locally manufacturable alternative to conventional plywood using binderless hot pressing, rapidly
renewable plant materials, agricultural waste, and abundant mineral resources.

The objective is to establish a family of engineered lignocellulosic composites that can be manufactured within
community-scale microfactories and used for furniture, shelving, machine structures, enclosures, and eventually
specialized mechanical components.

The manufacturing process should prioritize:
- Abundant and geographically accessible raw materials.
- Minimal dependence on slow-growing trees.
- Elimination of synthetic adhesives wherever feasible.
- Renewable and recyclable material compositions.
- Compatibility with automated manufacturing.
- Low environmental impact.
- Affordable production equipment.
- Open-source manufacturing processes and equipment designs.
- Predictable and experimentally validated mechanical properties.

Commercial plywood and other commercially available materials should remain acceptable intermediate solutions while local
manufacturing capabilities are developed.

## 2. Binderless Hot Pressing

The primary manufacturing approach should be binderless hot pressing, leveraging naturally occurring plant polymers rather
than externally supplied synthetic adhesives.

The relevant natural plant components include:
- Cellulose: Primary structural reinforcement.
- Hemicellulose: Contributes to fiber bonding and thermal bonding reactions.
- Lignin: Natural structural polymer that can soften and contribute to bonding under elevated temperatures and pressure.

Research should investigate how temperature, pressure, moisture, fiber preparation, and pressing duration influence the
natural bonding process.

An important distinction is that separated plant fibers are generally easier to bond without adhesives than intact wood
veneers. Consequently, the initial focus should be on binderless fiberboards and oriented strand composites, progressing
toward cross-laminated veneers and hybrid materials.

## 3. Raw Material Feedstocks

The manufacturing system should accommodate multiple locally available plant feedstocks rather than depend on a single
species.

| Feedstock | Intended role |
|---|---|
| Bamboo | Long structural fibers and aligned reinforcement |
| Hemp stalks | Tensile reinforcement |
| Kenaf | Structural fibers and binderless boards |
| Miscanthus | Rapidly renewable bulk material |
| Switchgrass | Locally renewable structural feedstock |
| Flax remnants | High-strength fiber reinforcement |
| Corn stalks | Agricultural waste core material |
| Wheat straw | General-purpose composite boards |
| ~~Rice husks~~ | ~~Naturally silica-rich filler~~ EXCLUDED (D-bpc-7: arsenic / cadmium accumulation; fumes) |
| Sugarcane bagasse | Fibrous bulk material |
| Coconut husks | Lignin-rich fibers |
| Sawdust and wood remnants | Fine fibers and potential bonding interfaces |

Feedstock selection should be based on local availability, growth rate, processing requirements, lignin content, fiber
strength, and environmental impact.

Agricultural remnants that would otherwise be discarded should be prioritized over dedicated agricultural production when
practical.

## 4. Composite Material Architectures

The system should support several different internal material architectures.

### 4.1 Random Fiber Composites
Randomly distributed plant fibers consolidated through hot pressing. Potential applications: storage containers;
decorative panels; machine enclosures; insulation panels; nonstructural furniture components.

### 4.2 Oriented Fiber Composites
Plant fibers or strands mechanically aligned before pressing to provide increased strength in specific directions.
Potential applications: shelving; furniture frames; structural panels; machine support components.

### 4.3 Cross-Laminated Plant Composites
Multiple layers of aligned fibers arranged at different orientations, similar to conventional plywood. Possible fiber
orientations include: 0° longitudinal reinforcement; 90° transverse reinforcement; ±45° diagonal reinforcement for shear
and torsional loads. Symmetrical layer arrangements should generally be investigated to reduce warping and residual
stresses.

### 4.4 Hybrid Mineral-Reinforced Composites
Plant fibers combined with abundant inorganic materials to produce specialized engineering properties.

| Additive | Property to investigate |
|---|---|
| Basalt fibers | Tensile strength and stiffness |
| Glass fibers | Structural reinforcement |
| Clay | Fire resistance and surface hardness |
| Silica | Wear resistance and hardness |
| Calcium carbonate | Compressive stiffness |
| Iron particles | Magnetic and thermal functionality |
| Graphite | Lubricity and electrical conductivity |
| Biochar | Thermal and electrical properties |
| Natural waxes | Moisture resistance through surface treatment |

These additives should be treated as experimental candidates. Their incorporation may weaken the natural bonding
mechanism if concentrations or interfaces are unsuitable.

### 4.5 Functionally Graded Composites
Different layers should be optimized for different mechanical or physical functions. For example, a panel could have hard
external surfaces, high-strength aligned reinforcement layers, and a lightweight agricultural waste core. This would allow
material to be distributed according to anticipated stress tensors rather than requiring uniform composition throughout
the entire component.

## 5. Hardwood Veneer Surface Layers

A major objective is to manufacture composite panels that retain the appearance and surface characteristics of traditional
hardwood furniture while substantially reducing hardwood consumption. Thin hardwood veneers should be applied to the
external surfaces of the composite panel.

Candidate hardwoods include: Cherry; Oak; Maple; Walnut; Birch; Beech.

The initial target should be approximately 1 mm thick hardwood veneers, with thicker veneers available for applications
requiring increased wear resistance or refinishing.

**Example 20 mm Panel Architecture**

| Layer | Thickness | Purpose |
|---|---|---|
| Cherry hardwood veneer | 1 mm | Decorative and functional surface |
| Fine lignocellulosic interface | 0.5 mm | Natural bonding interface |
| Longitudinal bamboo reinforcement | 3 mm | Directional strength |
| Transverse plant reinforcement | 3 mm | Cross-directional strength |
| Agricultural waste composite core | 5 mm | Bulk structural material |
| Transverse plant reinforcement | 3 mm | Cross-directional strength |
| Longitudinal bamboo reinforcement | 3 mm | Directional strength |
| Fine lignocellulosic interface | 0.5 mm | Natural bonding interface |
| Cherry hardwood veneer | 1 mm | Balancing and decorative surface |
| Total | 20 mm | |

This is a proposed experimental architecture, not a validated material specification.

The panel would contain approximately 10% hardwood by volume, representing a 90% reduction in hardwood consumption compared
with an equivalent solid hardwood panel.

Research should investigate whether fine lignin-rich fibers can facilitate direct bonding between intact hardwood veneers
and the underlying composite during hot pressing.

Hardwood edge banding should also be investigated to conceal the internal composite structure where desired.

## 6. Manufacturing Equipment

The long-term objective is to develop a modular, open-source manufacturing equipment ecosystem.

### 6.1 Plant Preparation Equipment
Plant stalk cutting machines. Mechanical shredders. Fiber separation and refining machines. Crushing and rolling machines.
Particle size sorting equipment. Fiber drying equipment. Moisture measurement systems.

### 6.2 Hardwood Veneer Manufacturing Equipment
Log preparation equipment. Precision veneer slicing machines. Rotary veneer peeling machines. Veneer flattening equipment.
Controlled drying equipment. Thickness measurement systems.

Producing veneers locally could substantially reduce costs compared with purchasing finished decorative veneers.

### 6.3 Composite Preparation Equipment
Fiber orientation mechanisms. Automated layer deposition systems. Mineral powder dispensers. Fiber and powder mixing
systems. Material weighing systems. Adjustable panel molds.

### 6.4 Binderless Hot Press
A heated hydraulic press should provide: adjustable pressing pressure; independently controlled heating surfaces;
temperature sensors; pressure and force sensors; adjustable panel thickness; controlled heating and cooling cycles; safe
steam and moisture release; automated process logging; appropriate mechanical, thermal, and pressure safety systems.

An initial experimental parameter range could include:

| Parameter | Initial investigation range |
|---|---|
| Temperature | 160–220°C |
| Pressure | 2–8 MPa |
| Pressing duration | 5–30 minutes |
| Panel density | 600–1,200 kg/m³ |
| Veneer thickness | 0.5–3 mm |

These ranges are experimental starting points and should be refined through literature review and material testing.

**Press Scaling.** At an applied pressure of 5 MPa:

| Panel dimensions | Required pressing force |
|---|---|
| 100 × 100 mm | 5.1 metric tonnes-force |
| 200 × 200 mm | 20.4 metric tonnes-force |
| 300 × 300 mm | 45.9 metric tonnes-force |
| 500 × 500 mm | 127.5 metric tonnes-force |
| 1,000 × 1,000 mm | 509.9 metric tonnes-force |

These values exclude equipment safety margins.

Initial development should therefore focus on small standardized material samples before attempting full-sized furniture
panels.

Continuous roller pressing, segmented pressing, and other scalable consolidation methods should also be investigated,
although their ability to achieve equivalent bonding must be demonstrated.

## 7. Manufacturing Process

The general manufacturing workflow should be:
1. Collect locally available plant materials.
2. Clean and sort the feedstocks.
3. Separate, shred, or refine plant fibers.
4. Classify fibers according to length and diameter.
5. Adjust moisture content.
6. Apply steam or thermal pretreatment where beneficial.
7. Prepare hardwood veneers if required.
8. Mix selected fibers with mineral additives.
9. Deposit and orient individual composite layers.
10. Consolidate the material using controlled hot pressing.
11. Cool under controlled pressure where appropriate.
12. Condition the material under controlled humidity.
13. Trim, machine, and finish the panel.
14. Perform quality assurance and mechanical testing.
15. Record the manufacturing parameters and resulting material properties.

## 8. Material Testing and Validation

The material development process should emphasize experimentally validated properties rather than assuming equivalence
with conventional plywood.

Testing should include: tensile strength in multiple orientations; compressive strength; flexural strength; Young's
modulus; shear modulus; interlayer shear strength; internal bond strength; screw withdrawal resistance; surface hardness;
abrasion resistance; impact resistance; fatigue resistance; long-term creep; moisture absorption; thickness swelling;
thermal expansion; thermal conductivity; fire resistance; biological degradation; delamination resistance; freeze-thaw
resistance; machinability.

For food-contact applications, separate testing and regulatory assessment would be required. A material being natural or
binderless does not automatically make it food-safe.

Conventional plywood, MDF, OSB, solid hardwood, and commercially available fiber composites should be used as comparison
materials.

Relevant ASTM, ISO, EN, and other established testing standards should be identified and incorporated where practical.

## 9. Integration with Polari

The research and manufacturing process should be integrated into Polari's materials science, simulation, CAD, assembly,
and manufacturing capabilities.

Each material formulation should have a standardized digital definition containing: feedstock species and origin; chemical
composition where known; fiber dimensions; fiber orientation distributions; layer architecture; mineral additive
concentrations; moisture content; pretreatment parameters; pressing temperature; pressing pressure; pressing duration;
cooling conditions; final density; manufacturing energy consumption; manufacturing cost; experimental mechanical
properties; property uncertainty and variability; applicable testing standards; environmental impact; recycling and
end-of-life options.

Polari should eventually support: composite layer architecture design; orthotropic and anisotropic material models; stress
tensor analysis; finite element analysis; thermal and moisture diffusion simulation; interlayer bonding and delamination
models; manufacturing process simulation; material cost optimization; experimental design and parameter optimization;
automated manufacturing instructions; comparison of locally available feedstocks; distributed materials research across
multiple microfactories.

Experimental data should progressively improve the accuracy of material models and manufacturing recommendations.

## 10. Economic Objectives

The long-term objective is to produce hardwood-looking composite panels at costs competitive with conventional plywood.

Approximate retail comparison values for 19 mm panels:

| Material | Estimated cost per square meter |
|---|---|
| Construction plywood | $12–$22 |
| Sanded pine plywood | $18–$30 |
| Birch plywood | $25–$45 |
| Cherry-faced plywood | $40–$75 |
| Solid cherry | $65–$110 |

Purchased 1 mm cherry veneer may cost approximately $27–$38 per square meter before bulk discounts.

However, one square meter of 1 mm veneer requires only one liter of hardwood, equivalent to approximately 0.424 board feet.

Local veneer manufacturing could therefore reduce the raw material cost substantially, although slicing, drying, grading,
waste, labor, and equipment costs must be included.

A preliminary aspirational production cost model for a 20 mm cherry-faced binderless panel is:

| Component | Target cost per square meter |
|---|---|
| Renewable plant feedstock | $2–$5 |
| Locally manufactured cherry veneers | $6–$12 |
| Energy and consumables | $2–$5 |
| Labor and equipment depreciation | $5–$10 |
| Total target | $15–$32 |

These figures are preliminary estimates and economic targets, not verified manufacturing costs.

## 11. Progressive Microfactory Capability Levels

- **Level 0 — Commercial Materials.** Use commercially available plywood, hardwood, and engineered boards while developing
  manufacturing capabilities.
- **Level 1 — Binderless Fiberboards.** Produce small panels from agricultural remnants and randomly distributed plant fibers.
- **Level 2 — Oriented Fiber Composites.** Introduce controlled fiber alignment, density, and directional mechanical properties.
- **Level 3 — Cross-Laminated Composites.** Produce multilayer structural panels with independently controlled fiber orientations.
- **Level 4 — Hardwood-Faced Composites.** Introduce locally manufactured decorative hardwood veneers and natural bonding interfaces.
- **Level 5 — Mineral-Reinforced Composites.** Introduce basalt fibers, glass fibers, clay, silica, and other abundant mineral materials.
- **Level 6 — Functionally Graded Engineering Composites.** Manufacture application-specific materials with spatially
  varying mechanical, thermal, electrical, and surface properties.

Each capability level should be experimentally validated before being relied upon for safety-critical or load-bearing
applications.

## 12. Initial Research Priorities

1. Review existing research on binderless lignocellulosic composites.
2. Identify open-source equipment suitable for plant fiber processing and heated hydraulic pressing.
3. Manufacture small binderless samples using bamboo, hemp, grasses, and agricultural waste.
4. Establish repeatable baseline manufacturing parameters.
5. Compare random and aligned fiber architectures.
6. Investigate natural bonding between cross-laminated layers.
7. Investigate direct bonding of 1 mm hardwood veneers.
8. Test moisture resistance and long-term dimensional stability.
9. Introduce mineral and basalt-fiber reinforcement.
10. Develop standardized material definitions and simulation models within Polari.
11. Investigate economical methods of scaling panel production.

## 13. Research Requested from Claude

Using this plan as the starting point:
- Identify relevant peer-reviewed research and existing open-source manufacturing equipment.
- Distinguish experimentally demonstrated processes from proposed research directions.
- Identify the most promising binderless bonding mechanisms for different plant feedstocks.
- Investigate binderless bonding of intact hardwood veneers to plant-fiber substrates.
- Evaluate compatibility with basalt fibers, glass fibers, mineral powders, sol-gel materials, and geopolymer composites.
- Identify appropriate Python libraries for composite mechanics, material simulation, and experimental optimization.
- Propose standardized experimental procedures and digital material representations for Polari.
- Identify equipment requirements and realistic cost estimates for each microfactory capability level.
- Investigate scalable alternatives to large-area hydraulic pressing.
- Prioritize abundant, locally accessible materials and open-source technologies.

The overarching objective is not simply to reproduce conventional plywood, but to establish an open-source manufacturing
platform for renewable, locally sourced, customizable engineering composites that can progressively replace more
resource-intensive materials wherever their validated properties permit.

---

## 14. Rulings after the research (Dustin 2026-12-10)

Dustin: "high density or steam treatment are both acceptable if we can get to higher load bearing grades, and water
resistance can be avoided with sol-gel coatings I believe"

- **D-bpc-1 (RULED):** high density (~1,000–1,400 kg/m³) and steam pretreatment (steam explosion or steam-injection
  pressing) are both accepted routes. The target is **load-bearing grades** (EN 312 P4 / P5 or equivalent).
  - No binderless board has claimed P4/P5 yet.
  - Some demonstrated boards look strong enough on paper. For example, steam-exploded wheat straw at 1,200 kg/m³ reached
    MOR 27.5 MPa, IB 1.45 MPa and TS 6 %.
  - Next step: read the EN 312 P4/P5 tables (their thresholds are still unverified) and test against the full grade,
    including wet-condition requirements and creep, not just dry MOR/IB.
  - Consequence: the press must reach the pressures that high density needs, and a steam-treatment step joins the
    microfactory Level 1–2 equipment.
- **D-bpc-2 (RULED as the hypothesis to test):** water resistance comes from a **sol-gel coating**, not from the board
  alone. What the research shows:
  - TEOS sol-gel improves water repellency and anti-shrink efficiency in solid wood;
  - water glass leaches;
  - no sol-gel coating on a binderless board has been tested.
  The test plan must cover:
  - **Edges and cut faces.** Every laser cut opens an uncoated face, so the coating step comes after cutting, or the cut
    edges get their own seal.
  - **Damage.** Scratches, screw holes and fastener sites breach the coat.
  - **Vapour.** Slow moisture uptake through the coat under cyclic humidity (EN 318 / EN 321-style cycling, to read).
  - **Bonding the coat.** Adhesion of the coat to a lignin-rich, high-density surface.
  - **Standards.** Standard tests (EN 317 swelling) run on cut, uncoated specimens. So a coated product either still has
    to meet the board limits uncoated, or is qualified as a coated system with its own stated test.
  Polari records both: board-only properties, and coated-system properties, the latter as a separate standard-meeting
  child material (D-mfr-5).
- **D-bpc-3 (2026-12-10, RULED): veneer lathes are optional, not critical.** Dustin: "veneer lathes are not critical, they
  are optional".
  - The missing open veneer-lathe design is **not** a gap that blocks any capability level.
  - Hardwood faces (Level 4) can use bought veneer, sliced veneer, or no veneer at all.
  - §6.2 veneer equipment moves to an optional add-on.
- **D-bpc-4 (2026-12-10, RULED in principle; numbers proposed, to cite): a process temperature ceiling well below
  tar, smoke and PAH formation.** Dustin: "we should have a process restriction to stay a good bit under the temp where
  PAHs and tar and smoke form".
  - **Context** (background knowledge, to cite):
    - hemicellulose degrades from about 200 °C;
    - torrefaction-type tars and smoke begin in about the 250–300 °C range;
    - cellulose pyrolysis runs about 300–350 °C;
    - PAH formation is mainly above about 400 °C.
  - **Proposed limits:**
    - **operating ceiling 220 °C** (platen setpoint);
    - **hard limit 235 °C** on any measured platen or mat temperature, which aborts the cycle;
    - nothing at 250 °C or above without a reviewed exception.
  - **Effects on the research findings:**
    - the 250 °C intact-veneer self-bonding regime and the 260 °C bagasse optimum are **outside** the limit. Those results
      count only as references.
    - Veneer faces use the powder interlayer at 200–220 °C, or a bio-glue (citric acid / tannin-soy).
  - **Enforcement:**
    - The limit is a field on the hot-press `RefinementProcess` (mfr-4) and on each press implementation.
    - The press logs platen and mat-core temperature. A run that exceeds the hard limit is flagged and its product is not
      qualified.
    - Time at temperature is recorded too, because long cycles near the ceiling also discolour and degrade.
    - A smoke or CO sensor on the extraction duct acts as a second interlock.
  - **Still to do:** cite the onset temperatures (TGA / pyrolysis literature for wood and straw) before the numbers are
    ruled final.
- **D-bpc-5 (2026-12-10, RULED): capture and treat press fumes, aiming for no short-term harm around the microfactory.**
  Dustin: "fume handling to ensure the capture of it so it breaks down more efficiently and without harming the
  environment around it even short term is ideal".
  The chain (proposed design; each stage to cite and size):
  1. **Capture at the source.** An enclosed or hooded press opening, with extraction running during the whole cycle:
     loading, pressing, the degassing release, unloading, and cooling. Capture efficiency is a measured target, not
     assumed.
  2. **Condense.** Cool the exhaust to drop out water, acetic and formic acid and furfural as a condensate.
     The condensate is treated biologically (composted or bio-treated), never drained untreated.
  3. **Biofilter or biotrickling filter.** A bed of compost, bark or wood chips whose microbes digest the remaining VOCs
     (terpenes, methanol, aldehydes) into CO2 and water. It is buildable from local materials, and its bed media is our
     own feedstock.
  4. **Polishing stage.** Activated carbon or **biochar**, which can be made from our own residues, catches peaks and
     what the filter breaks through. Spent char is regenerated or composted.
  5. **Monitor the outlet.** VOC / CO / particulate sensors on the stack, logged per run. An alarm on breakthrough
     interlocks the press, alongside the D-bpc-4 temperature interlock.
  Fallback where a biofilter cannot keep up: a thermal or catalytic oxidiser. It works, but costs energy, so it is
  second choice.
  Rows: the treatment chain becomes part of the press `RefinementImplementation` (mfr-4). A press without a qualified
  fume chain cannot produce qualified boards. Emission limits follow the occupational exposure and local air rules
  (material_standards editions, to read).
- **Evidence for D-bpc-4/5 and the glue / feedstock rules:** `BINDERLESS_PROCESS_RULES_EVIDENCE.md` (2026-12-10).
  - **220 / 235 °C holds:** 65–95 K below tar onset and ≥ 165 K below PAH formation. The binding margin is wood glowing
    ignition, about 250 °C.
  - **Biofilters are a regulator-recognised press control** (40 CFR 63 DDDD). Methanol is the compound that gets through.
  - **Citric acid + sucrose** reached MOR 20.6 MPa and IB 1.6 MPa at 200 °C for 10 min.
  - **Open for Dustin:**
    - biochar making (300–600 °C) as a separately governed process;
    - a time-at-temperature cap, and a 200–210 °C straw setpoint;
    - rice-straw cut-offs (As 2 mg/kg, Cd 1 mg/kg proposed).
- **D-bpc-6 (2026-12-10, RULED): biochar making is its own process with its own rules.** Biochar runs at 300–600 °C,
  above the D-bpc-4 limit and inside the PAH window, so it is a separate `RefinementProcess` with its own temperature,
  emission and fume rules. Those rules are written when biochar is taken up. The press rules do not cover it.
- **D-bpc-7 (2026-12-10, RULED): rice straw and rice husk are EXCLUDED as feedstocks.** Dustin: "If it is potentially
  carrying/causing problems and is an outlier we would be better off just leaving it out and explicitly stating the
  reason is to not produce unneeded bad fumes due to those potential/likely contaminants".
  - **Stated reason:** rice concentrates arsenic, and cadmium tracks the grain. Rice shoot/soil As ratio is about 0.8,
    against 0.2 for barley and 0.1 for wheat (Williams 2007); straw As reached up to 91.8 mg/kg, and husk As rises with
    it (Abedin 2002). Arsenic oxide can volatilise from about 200 °C (Helsen 2003). Excluding rice avoids producing
    unneeded harmful fumes from these likely contaminants.
  - **A second reason:** native silica lowers self-bonding (research report).
  - No cut-off or source declaration is offered instead. The plan's "rice husks: silica-rich filler" row in §3 is
    struck.
  - **The rule for the future (general form):** a feedstock that is an outlier for a likely contaminant is left out,
    with the reason stated, rather than admitted under a limit.
- **D-bpc-8 (2026-12-10, RULED): limits are PROCESS limits, never "acceptable fume" limits; byproducts must be
  breakable.** Dustin: "it can be limited if that limit is a process limit and not an 'acceptable amount of fumes'
  limit. We want genuinely healthy processes and/or eco-friendly processes, we want to ensure we are only ever creating
  byproducts if we are capable of breaking them back down to a non-harmful state and/or in the case where leaks occur
  the environment is still capable of breaking it down or it is non harmful".
  - **The test for each byproduct:**
    - (a) our own treatment chain breaks it down to a non-harmful state; **and/or**
    - (b) if it leaks, the environment breaks it down, or it is non-harmful as is.
    A byproduct that fails both may not be produced. The prevention is a process limit (temperature, time, feedstock,
    recipe), never an emission allowance.
  - **Applied to the press, per the evidence file:**

    | byproduct | (a) treatment | (b) fate if leaked | verdict |
    |---|---|---|---|
    | acetic / formic acid, methanol, furfural, natural formaldehyde, terpenes | biofilter (methanol slips most: sized to it) | break down in hours to ~12 days; biodegradable | allowed, captured |
    | citric-acid anhydrides | hydrolyse to the acids → biofilter / condensate | hydrolyse in moist air → biodegradable acids | allowed, under the process limit ≤ 200 °C, ≤ 10 min, fume chain on (sensitisers: protect workers) |
    | chloromethane (heated straw) | biofilter removal unknown | natural breakdown ~1 year (OH radicals); an ozone-depleting gas | **unproven**: measure in straw trials; straw stays under its process limits until it passes |
    | PAHs, tars, dioxins, arsenic oxide | not reliably | persistent / toxic | **must not be produced**: prevented by the temperature ceiling, time caps, no hot-stacking and the feedstock exclusions |

  - **The three press limits are adopted as PROCESS limits** (they prevent the bottom row):
    - a **time-at-temperature cap** per recipe;
    - **no hot-stacking** (Dustin confirmed 2026-12-10: "sure no stacking of hot boards"): cool boards before stacking, logging the core temperature at unloading. This prevents
      smouldering, i.e. uncontrolled pyrolysis;
    - a **straw / grass setpoint of 200–210 °C**, until trials show chloromethane and charring stay absent at higher
      temperature.

---

## 15. Built: bpc-1 (2026-12-11), module `plant_composites`

Data and read-only checks only; no hardware. Framework `modules/plant_composites/`, selftest 52/52.

**Rows** (treeObject classes, auto-registered):
- `PlantCompositeFeedstock`: 16 feedstocks, each with its binderless evidence label and setpoint family.
  - Rice straw and rice husk are `excluded`, with the D-bpc-7 reason.
  - Switchgrass and the hemp / flax / kenaf bast fibres are named gaps.
- `PlantCompositeBenchmark`: 15 published results from the research table and the evidence file.
  - Each carries its conditions, MOR / MOE / IB / TS, source, primary-source year and evidence label.
  - 0 means "not reported"; nothing is filled in by estimate.
- `PlantCompositeProcessLimit`: the D-bpc-4 / D-bpc-8 process limits.
  - Temperatures: 220 °C setpoint, 235 °C abort, 250 °C review exception, straw / grass 200–210 °C.
  - Flags: no hot stacking, fume chain required.
  - Citric-acid glue: ≤ 200 °C, ≤ 10 min.
  - The **time-at-temperature cap is `open`** (value not set). Until a recipe sets it, no press run can qualify:
    the check says `unknown`, never `passes`.
- `PlantCompositeByproduct`: the D-bpc-8 closure table, each row naming the limits that prevent it.
- `PlantCompositeLevel`: L0–L6 with the research verdict and the gate for each. Only L0 is validated.
- `PlantCompositeLayup` / `PlantCompositePly` / `PlantCompositePressRun`: the formulation (plan §9), its plies and
  logged press cycles. Qualification is derived, never stored.
- Test methods are rows of material_standards (`MaterialUseStandard` + `MaterialUseStandardEdition`):
  - EN 310:1993, EN 319:1993, EN 317:1993, EN 312:2010, EN 314-2:1993, ISO 16985:2003, ASTM D1037-12 (2020);
  - all `summary-only`;
  - no EN 312 requirement rows, because the P-type thresholds are unread.

**Read-only analyses and solutions** (`bpc-run-*`):
- `bpc-press-force`: reproduces the §6.4 table and the plw sheet forces.
- `bpc-press-run-check`
- `bpc-layup-check`: excluded / gap feedstocks, mid-plane symmetry, ply thickness sum, temperature vs the family
  limit, density without steam, degassing at high density, citric-acid limits, coated system (D-bpc-2), areal mass,
  press force.
- `bpc-feedstock-rank`
- `bpc-benchmark-limits`: which published results are usable positive controls under our limits.
  - Coconut husk at 180 °C qualifies.
  - Bagasse at 260 °C and the rice results are reference only.
  - The steam-exploded hemp at 220 °C exceeds the straw / grass setpoint.
- `bpc-coupon-plan`: EN 310 strip 20t + 50 mm, 50 mm squares. Specimen counts (EN 326-1) are unread, so it reports
  only what fits.
- `bpc-factorial`: two-level full factorial; the default is the research 2³.

**bpc-2, first part (2026-12-11, uncommitted): the press and the pretreatment as refinement rows**
- Built on mfr-4's core classes, seeded by plant_composites. Two physics rows: `self-bonding-hot-pressing` and
  `steam-explosion` (with the severity formula log R0).
- **Three processes, all `lab`** (published boards exist; none have been made here):
  - **wood-like mat press at 220 °C:** the `platen_setpoint_max_C` limit row. Press VOCs are captured and break down,
    so closure is closed;
  - **straw / grass press at 200 °C:** the family limit row. Chloromethane stays undeclared until straw trials
    measure it;
  - **steam explosion at 220 °C, 2 min, log R0 3.83:** the Tupciauskas 2022 condition. Pressure is not entered;
    condensate closure is undeclared.
- No energy, pressure or time figure is entered without a source.
- PAH / tar is not an output: the limit rows prevent it (D-bpc-8), so it is never accepted with a warning.
- **Implementations:** the L1 coupon press, the L3 multi-opening press, and a pressure-cooker class steam vessel
  (no open design yet).
- `plant_composites_selftest` 62/62 (10 new checks).

**bpc-2, second part (2026-12-11, uncommitted): test results feed back to the formulation**
- **New row `PlantCompositeTestResult`:** press run, layup, method edition, property, mean, unit, specimen count,
  standard deviation, conditioning. A standard deviation of 0 means "not stated", never zero spread.
- **Read-only analysis `bpc-layup-results`** (solution `bpc-run-layup-results`):
  - **Per result:** it counts only when the method edition exists and measures that property (EN 310 → MOR / MOE,
    EN 319 → IB, EN 317 → TS, ASTM D1037 → all) and the specimen count is stated.
  - **Notes on a result:** a result from an unqualified press run still counts as a measurement, but is marked "not
    a qualified product". A summary-only method edition is noted, because its specimen rules are not checked.
  - **Per property:** results are pooled by specimen count, with units converted (N/mm² = MPa, GPa → MPa).
  - **Coverage:** the L1 test set still unmeasured (density, MC, MOR, MOE, IB, TS / WA 24 h).
  - **Reference:** the same feedstock's published benchmarks, as a ratio (ours / published). This is a reference,
    never a pass mark.
- **No grade is judged:** the EN 312 thresholds are unread.
- `plant_composites_selftest` 74/74.

### bpc-3: laminate estimate (built 2026-12-11)

- **Wood rows:** yellow birch (`birch-yellow`) is a core material from the USDA FPL Wood Handbook, FPL-GTR-282 (2021),
  ch. 5 (public domain), read from the chapter PDF.
  - Cited: Table 5-3a bending MOE (13.9 GPa, held as `flexuralModulus:L`), MOR 114 MPa, and the Table 5-2 Poisson's
    ratios.
  - Derived: E_L = 1.10 × the bending MOE (footnote c: shear correction), then E_T, E_R, G_LR, G_LT and G_RT from the
    Table 5-1 ratios, and density from SG 0.62 × 1.12 = 694 kg/m³.
  - The keys use material_view's wood directions (L / R / T). The orthotropic coverage slots now also accept those
    keys, as the FEM reader always did.
- **`PlantCompositePly.material_ref`:** names the core material a ply's stiffness comes from.
- **Read-only `bpc-layup-clt`** (solution `bpc-run-layup-clt`), in `custom/clt.py`:
  - **Ply stiffness:** an oriented ply or face veneer of wood reads the L-T plane; another orthotropic material
    reads its 1 / 2 / 12 keys; a random ply reads its undirected E and ν.
  - **No silent fallbacks:** a value counts only for the exact direction asked (material_view would fall back to an
    undirected value). Missing stiffness makes the result incomplete and unknown, with nothing assumed.
  - **Output:** the A / B / D matrices, effective Ex, Ey, Gxy, ν_xy and bending Ef_x / Ef_y, and the symmetry flag
    (B ≠ 0 warns of warping).
  - **Measured MOE:** compared as a ratio to both axes, because the test direction is not held. Never a pass mark.
- **Checked against hand calculations** in the selftest (one ply = E_L / E_T; [0/90/0] D-matrix and A-matrix
  closed forms).
  - composipy cross-check: done (2026-12-11, see §16): A / B / D agree with composipy 1.7.5 to ~1e-9 relative, and
    `layup_clt` now reports `composipy_cross_check` and previews the laminate_mechanics rows of the layup.
- **Not covered:** through-thickness shear (the bending estimate is high for thick plies), the bond line,
  densification and moisture, lathe checks, strength.
- **Selftest:** `plant_composites_selftest` 85/85.

**Next (bpc-3 onward, not started):**
- starter plant set rows (pine, maple, rubberwood, laminated bamboo, bamboo scrimber, cork, hemp, flax, kenaf, coir,
  bagasse), 2026-12-11; see below;
- the wood moisture model and the cohesive-zone interface;
- a BayBE campaign.

## 16. Built: lmc-1 (2026-12-11), module `laminate_mechanics` (composipy as reference rows)

Dustin 2026-12-11: "installs are fine especially if they are python and can just be directly integrated by wrapping
the objects as tree objects so we can make them into reference objects".

- **Engine:** composipy 1.7.5 (MIT, pure python), pinned in framework `requirements.txt` with matplotlib 3.10.9 (its
  one compiled dependency chain; cp312 musllinux wheels exist for matplotlib, contourpy, kiwisolver, pillow,
  fonttools, so the Alpine image builds nothing from source). numpy / scipy / pandas unchanged.
- **Rows, one per composipy class** (fields = constructor arguments): `LaminateOrthotropicMaterial`,
  `LaminateIsotropicMaterial`, `LaminateProperty` (stacking + ply material names, `source_layup_ref`),
  `LaminatePlateStructure` (a, b, constraints, Nxx/Nyy/Nxy, m, n), `LaminateStrengthCase` (N and M).
  `custom/composipy_bridge.py` builds the library objects from rows on demand; rows stay the reference objects.
- **Read-only analyses + solutions:** `lmc-laminate-property` (A / B / D, symmetry, lamination parameters, effective
  moduli; verdict unknown: properties only), `lmc-plate-buckling` (lowest factor, converged between (m, n) and
  (m+4, n+4), > 1 holds the load, no knock-down), `lmc-strength-case` (max-stress margins).
- **Honesty fixes over the raw library:**
  - an allowable not held (0) gives margin None, never composipy's -1; a loaded mode without its allowable keeps
    the verdict unknown;
  - round-off stresses (< 1e-9 of the peak) are 'unloaded', not 1e18 margins;
  - composipy 1.7.5's margin table swaps the top / bottom labels; z and position are taken from its stress table.
- **Worked example rows:** yellow birch 1 mm veneer ply (Wood Handbook FPL-GTR-282 ch. 5, the birch-yellow core
  values; c1 56.3, t2 6.3, s 13.0 MPa cited, t1 / c2 not held), [0/90/0] 3 mm laminate, 300 x 300 pinned plate:
  critical Nxx 5.20 N/mm; 10 N mm/mm bending case: unknown (tension parallel not held).
- **Checked against independent closed forms** (`laminate_mechanics_selftest` 24/24): A / B / D vs the bpc-3 CLT on
  four stackings, 4π²D/b² isotropic buckling, the specially orthotropic buckling formula, σ = Q̄ z κ by hand.
  `plant_composites_selftest` 87/87 (with the composipy cross-check and the row preview).
- **Not covered:** imperfection knock-down, post-buckling, transverse shear, bond lines, failure criteria other
  than max stress, fatigue and creep (long-term limits stay hard).

**Starter wood species (2026-12-11).** Dustin: not a catalogue of plywood variants; take only the starter set of
plants wanted anyway (bamboo composite, pine, maple, rubberwood, and other plants with unique properties or that a
closed economy wants regardless). These are in `mech.custom.material_woods`, from Wood Handbook ch. 5, the same
source and derivation as birch-yellow:
- `pine-loblolly`: Table 5-2 gives no mu_RL or mu_TL (dashes), so they are not held;
- `maple-sugar`: Table 5-1 gives no G_RT (dash), so it is not held.

Dustin then added hemp + flax, cork oak, coconut coir, kenaf + sugarcane bagasse. The rest of the set is in
`mech.custom.material_plants`, every value read from the source PDF, all sources CC BY 4.0:
- `rubberwood`: Lima et al. 2020 (Scientia Forestalis, five clones at 33 years, about 12 % MC, NBR 7190): density 610,
  MOR 75.76 MPa, bending MOE 10043 MPa (held as flexuralModulus, not converted to E_L), compression parallel
  43.23 MPa. No orthotropic constants in any CC BY source, so rubberwood cannot be a CLT ply yet (ply_constants
  refuses). Rahin et al. 2026 (J Wood Sci, CC BY) has more, but Springer's site gates it from here: unread, unused.
- `bamboo-laminated`, `bamboo-scrimber`: Sharma et al. 2015 Table 2 (Moso; laminated = soy-resin sheets +
  polyurethane; scrimber = phenol formaldehyde). Neither is binderless; they are reference points, not routes.
  Strengths parallel and across, shear, bending strength and modulus. No E across, G or Poisson.
- `cork`: Sergi et al. 2022 review: density 120-400 kg/m3, k 0.045 W/m.K, Gibson compressive moduli R 20 / L 13 /
  T 13 MPa and Fortes Poisson ratios (R/NR 0.097, NR/R 0.064, NR/NR 0.26) under condition `compression`.
- Fibres (`hemp-bast-fibre`, `flax-bast-fibre`, `kenaf-bast-fibre`, `coir-fibre`, `bagasse-fibre`): ranges along
  the fibre from McKay 2024 (tensile, modulus, elongation), density and moisture from Zwawi 2021, cellulose /
  hemicellulose / lignin wt % from Kumar 2021 (new vocabulary: moistureContent, celluloseContent,
  hemicelluloseContent, ligninContent). Single vs technical fibre is not stated in the reviews. No bagasse moisture.
- Gaps: rubberwood and bamboo orthotropic constants; any binderless / bio-adhesive engineered bamboo with
  structural values; transverse fibre moduli.

plant_composites selftest: 98/98.

## 17. Built: bpc-4 (2026-12-11), layup moisture movement (branch econ/bpc-moisture-20261211)

- **Read-only `bpc-layup-moisture`** (solution `bpc-run-layup-moisture`), `clt.layup_moisture`. It computes the free
  strain and curvature of a layup for a uniform moisture-content change by hygral CLT:
  - N^H = Σ Q̄ β̄ ΔMC t and M^H = Σ Q̄ β̄ ΔMC (z₁² − z₀²)/2;
  - [ε; κ] = ABD⁻¹ [N^H; M^H].
- **Coefficients:** `moistureExpansion` at condition `moisture-6-14`.
  - Wood Handbook ch. 13 Table 13-5, per 1 % MC between 6 and 14 % MC: R and T for birch-yellow, maple-sugar and
    pine-loblolly.
  - L comes from the ch. 4 shrinkage range, and both of its bounds are run.
  - A rotary veneer lies in the L-T plane.
- **Output:** movement and cup sagitta (κ S²/8) over an optional span. The verdict is unknown unless a limit is given.
  A ΔMC above 8 % warns that it leaves the 6–14 % MC range of the table.
- **Example:** birch [0/90/0] at 4 % MC gives ε 0.083 % / 0.171 %, which is 1.6 mm over 950 mm. An unsymmetric
  [0/90] cups.
- **Not covered:** moisture gradients through the thickness, the bond line, mechano-sorptive creep, and restraint.
- **Selftest:** 104/104. A single ply equals β ΔMC exactly, and [0/90/0] equals a hand 2×2 solve.

**BayBE: ruled 2026-12-11 (Dustin): "optional local-only engine".** Built as module `experiment_optimization`
(arc exo-1, branch econ/experiment-opt-20261211):
- **Rows:** ExperimentCampaign, ExperimentParameter, ExperimentTarget and ExperimentMeasurement, mirroring BayBE's
  Campaign, parameters, NumericalTarget and measurements.
- **`exo-campaign-check`:** pure python, runs everywhere. It checks the rows and gathers measurements, including from
  PlantCompositePressRun + PlantCompositeTestResult through each row's `source_field`.
- **`exo-recommend`:** BayBE 0.15.2 (Apache-2.0). Where baybe or torch is missing (the Alpine image) it answers
  available False / unknown. It is not in requirements.txt.
- **Example `exp:binderless-press`:**
  - platen 110–210 °C: the lowest benchmark temperature up to the straw-grass limit row;
  - pressure 14–25.5 MPa: the benchmark span, from two rows;
  - six feedstocks;
  - MOR + IB desirability over the benchmark spans.
  Press time is not a parameter because no row states a range for it.
- **Selftest:** 16/16.

**Torch note (2026-12-11):** tensormath already used PyTorch before BayBE arrived; the two do not conflict.
- tensormath runs torch as a compute device for its tensor implementations. It resolves the engine through a ladder:
  first the polari-torch-tools worker (TORCH_ENGINES_URL), then a local torch import, then a refusal.
- experiment_optimization uses torch only inside BayBE (botorch / gpytorch), and only when it is installed locally.
  The worker does not serve BayBE.
- Local torch is pinned to the worker's 2.14.0.
- The difference is stated in the tensormath README, the exo `_shared` docstring and the manifest's
  `requires.engines`.

## 18. Built: bpc-5 (2026-12-11), bond line as a cohesive zone (branch econ/bpc-cohesive-20261211)

- **Source:** Camanho & Dávila, NASA/TM-2002-211737 (2002). It is a US Government work, public use permitted. The PDF
  is a scan, so the equations were read off the page images, eq. (24)–(41).
- **`PlantCompositeInterface` row:** one bond line, sitting on top of ply `below_order`.
  - Fields: N, S, G_Ic, G_IIc, the B-K exponent η and the penalty stiffness K. A 0 means not held; nothing defaults.
  - `strength_source='results'` takes N from the layup's IB mean (EN 319) and S from its face-bond mean (EN 314-2).
- **`bpc-bondline-law`:** the bilinear law in mode I, in shear and at a given mixity β.
  - Onset follows eq. 33 (quadratic, S = T) and the final displacement follows B-K, eq. 40.
  - It can return traction-separation points.
  - Verdict is always unknown: the law is input for a decohesion element, not a check.
  - Missing toughness leaves the result incomplete, though the onset values are still given.
- **`bpc-bondline-bending`:** interlaminar shear at every bond line in three-point bending (V = P/2).
  - Uses composite-beam shear flow over the plies' rotated E_x, checked against eq. 27, which reduces to (τ/S)² in a
    beam.
  - A bond line with no row or no S gives unknown.
- **Not covered:**
  - free-edge stresses;
  - propagation, which needs the FEM element;
  - moisture and temperature dependence of the bond;
  - fatigue.
- **Data owed:** no plant-composite G_Ic / G_IIc / η / K is held. The law stays incomplete until DCB / ENF / MMB
  tests or an open source supply them.
- **Selftest 114/114, checked by hand:**
  - eq. 33 onset satisfies eq. 27 at β = 1;
  - the area under the law equals B-K G_c;
  - three equal plies reproduce 1.5V/(bh)(1 − (2z/h)²);
  - for [0/90/0], τ = V E_L Q/(b EI*) is higher than the homogeneous value, because the core is soft.
