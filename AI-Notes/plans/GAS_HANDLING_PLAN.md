# Gas handling: making, splitting, storing and using gases (arc `gas`), PLAN, not built

Status: **needs implementing.** Opened 2026-12-16 by isle-core at Dustin's direction. This is a note of what we will
need, not a design that has been agreed.

> "make a note we will need to implement the gas functionality. I think finding and pulling in Hydrogen Gas
> production open source projects and engine should be something we do alongside that, this way we can better form
> a generalized handling of gasses and splitting them along the way. CO is useful for Carbon NanoTube production,
> Hydrogen is useful for storage as a fuel in itself for long term energy storage, Biofuel can also be kept as it's
> own fuel stock but would likely be used rarely and only in winter." (Dustin, 2026-12-16)

Related plans:
- `MATERIAL_FAMILIES_AND_REFINEMENT_PLAN.md` (arc mfr; econ owns materials science);
- `OSE_MACHINES_SURVEY.md` (arc ose; isle owns openmachines);
- `OPEN_ROUTES_LOCALIZABILITY_PLAN.md`.

## 1. Why

Several machines we catalogue make gas mixtures, not single gases:
- OSE's gasifier and charcoal-gasifier pages: producer gas / syngas, mostly CO and H2 plus CO2 and N2;
- the biodigester: biogas, methane and CO2;
- electrolysers: H2 and O2, in separate streams when the cell separates them.

Today materials science has refinement routes for solids only. It has no notion of a gas stream with a composition,
or of a step that splits one gas into several.

## 2. The three destinations Dustin named

Each destination is a use for one component of a split stream.

| component | destination | existing hook |
|---|---|---|
| CO | carbon nanotube production | econ's `co-disproportionation:co->carbon-nanotube` RefinementProcess (D-orl-27 / D-orl-30) |
| H2 | a fuel in itself, kept for **long-term energy storage** | none yet |
| biofuel (biogas / methane; liquid biofuels) | its own fuel stock, used **rarely, mainly in winter** | none yet |

The split between these is a **policy**, not a constant. One gasifier's CO can go to nanotubes or be shifted into
more H2, and the system should show that choice rather than hard-code it.

## 3. What we will need (proposed shape; owners to agree)

Each step is a `RefinementProcess`, as arc mfr already defines them: inputs and outputs with roles, and byproduct
closure D-mfr-9. Gases are materials like any other, so every gas has to be a material we can name:
- **Gas materials.** Each pure gas (H2, CO, CO2, CH4, O2, N2, H2O vapour) is a core material.
- **Mixtures.** A mixture is a material with a cited composition (mole fractions, each with its source), for example
  producer gas from the OSE gasifier or biogas from a digester. A composition that nobody has measured or cited
  stays unknown; no typical values are filled in.
- **Process families** (physics rows), of five kinds:
  - produce: gasify, digest anaerobically, electrolyse, pyrolyse;
  - condition: clean tar and particulates, cool, dry, remove H2S;
  - convert: water-gas shift, steam reforming, methanation, CO disproportionation (already exists);
  - **split**: pressure-swing adsorption, membrane, absorption / scrubbing, cryogenic;
  - store / compress.
  - A split process has one input mixture and several outputs. Each output has its own purity grade, so the
    "output grade it can reach" field (plan §2) is the purity limit.
- **Byproduct closure (D-mfr-9) applies.** Shift and reforming emit CO2, and splitting leaves tail gas. Each needs a
  closed destination before the route counts: methanation, CO2 capture into a material, or a recycle loop. Otherwise
  the process is kept with a warning, as the D-ose-3 pattern does.
- **Storage as a holding state.** Long-term H2 storage and winter-only biofuel need stock that is *held over time*:
  capacity, standing losses, seasonal draw. This is new; nothing models stock over a season today.
  - Candidates are a gas-storage row type, or an extension of the energy / microgrid work.
  - Hydrogen-only constraints become limits on the storage and use equipment: embrittlement, leaks, compression,
    and engine suitability.
- **Machines.** Machines link in as `RefinementImplementation` rows through openmachines `ManufacturingCapability`,
  as the extractor and furnaces already do. A gas-making machine does make something, so it gets a capability once
  its process exists. Today ose-4 gives the gasifier and biodigester none, because there is no process to name.
- **Engines and burners.** These are the use end: Power Cube engines, Stirling engines, micro gas turbines, the steam
  engine burner, hydrogen engine conversions and fuel cells. Each states which gases it can burn, at what purity.

## 4. Work running alongside (2026-12-16)

- **OSE wiki, all machines:** isle-core is crawling every OSE wiki category and pulling every machine page. This
  includes machines off the GVCS list, such as the charcoal gasifier, Troy Martz gasifier, gas holder, hydrogen
  compression, hydrogen filling station, methanation, syngas fermentation, bio-hydrogen, Stirling engine and micro
  gas turbine. The pages become openmachines OpenDesignProject / OpenDesignSpec rows, the same as the GVCS machines.
- **Open hydrogen projects outside OSE:** electrolysers, hydrogen engines and fuel cells, storage, gas separation,
  open gasifiers and biodigesters. They are added with their own licence, and only licences that allow commercial
  use and derivatives (no NC / ND). Projects without a licence are kept as references only.

## 5. Decisions to rule

- **D-gas-1:** who builds which part. Proposed:
  - econ (materials science) builds the gas materials, processes and the split family;
  - isle (openmachines) builds the machines and their capabilities;
  - storage over time goes wherever the energy / microgrid rows live.
- **D-gas-2:** CO allocation. Nanotubes come first and shift second, or a per-site policy row. Recommended: a
  policy row, with no default.
- **D-gas-3:** the winter biofuel stock. A seasonal draw rule on the store, or a scheduling concern outside
  materials. Recommended: a rule on the store, with the season as data.

## 6. Not done here

Nothing in this note is built yet. No compositions, efficiencies or storage figures are seeded. Each will come
from a cited page once the slices start.
