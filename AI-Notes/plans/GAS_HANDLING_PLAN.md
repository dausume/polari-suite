# Gas handling: making, splitting, storing and using gases (arc `gas`), PLAN (being implemented)

Status: **being implemented** (D-gas-1 ruled 2026-12-16). Opened 2026-12-16 by isle-core at Dustin's direction.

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

### 4.1 What the outside research found (2026-12-16)

28 projects were found. All are openmachines rows with publisher `other`, named `other:<slug>`. 16 have a licence
we accept; 12 are reference only.

| category | count | examples |
|---|---|---|
| production | 9 | NREL high-pressure cell, Glasgow AEM cell, openGDE, Volks-Electrolyzer (CC BY-SA; buys its modules) |
| fuel use | 5 | ALÉR-ION PEM stack (CERN-OHL-P), Polimi and JRC fuel-cell test cells |
| storage | 4 | Sieverts hydride rig, MQ-8 H2 sensor board (TAPR), smallscaleH2 250 bar concepts (Unlicense) |
| separation | 5 | two oxygen concentrators as PSA references (OpenOx, M19O2); three CO2 direct-air-capture units |
| gasifier / biogas | 5 | APL GEK (licence unclear), FEMA/ORNL emergency gasifier, CE003 bag digester, two OHO digesters |

**Gaps: no open, licensed design was found for any of these:**
- hydrogen engine conversions;
- hydrogen burners or cookers;
- hydrogen compressors and hydride tanks;
- purification and drying;
- water-gas-shift reactors;
- membrane separation;
- PSA that splits H2 from CO;
- biogas upgrading;
- gasification aimed at hydrogen;
- kW-scale electrolyser stacks. ZSW has announced a 10 kW open AEM stack "available from 2027", with no licence
  stated.

Most of the open hydrogen hardware is lab test cells. The split, shift and storage steps of §3 would mostly have to
be designed here. That makes them candidates for our own open designs, not things to import.

### 4.2 OSE process pages to use as references (saved on isle-core, `~/mech-app/incoming/ose/wiki/pages`)

These are process or topic pages, not machines. Their figures still need citing one by one when the slices start.
- **Gases:**
  - Hydrogen and Hydrogen Production: colours, electrolysis, steam reforming, H from aluminium.
  - Electrolyzer: OSE's own notes, including the Volks-Electrolyzer.
  - Syngas: CO and H2 from gasification.
  - Biogas: cooking, an electric generator, cleaning and upgrading.
  - Fuel Cell.
  - Carbon Nanotubes: one paragraph only.
- **Chemistry:**
  - Polyethylene from Ethanol: through ethylene gas, with a fractionation condenser stage.
  - Polylactic acid: OSE names the fermentor and fluidized-bed reactor as its apparatus.
  - Cellulose acetate.
- **The wave-4 crawl is done (framework 65356761).** It found 66 gas process pages. The ones that matter most for
  the split chain:
  - **produce:** Steam Reforming, Hydrocarbon Reforming, Methane Pyrolysis, Plasma Gasification, Bio-Hydrogen,
    Supercritical Water Electrolysis, Thermochemical Water Splitting, Syngas Fermentation, Anaerobic Digestion,
    Carbureted Water Gas;
  - **convert / condition:** Water-Gas Shift Reaction, PROX, Methanation, Biological Methanation, Sabatier
    Reaction, Bosch Reaction, Fischer-Tropsch, Methane to Methanol, DME from Methanol, Hydrogen from DME, Gas to
    Liquids, R-CNG;
  - **store:** Hydrogen Storage, Cryogenic Liquid Energy Storage, Compression of Wood Gas Into Propane Bottles,
    LNG Train, Power-to-Gas / Power-to-X;
  - **use:** Fuel Cells, High Temperature Fuel Cell Combined Cycle, IGCC and IGFC, Chemical Looping Combustion;
  - **solids from gas:** Direct Reduced Iron, Reformer Sponge Iron Reaction, Kværner process (carbon black and H2).
    These sit next to CO → CNT.
  - The rest are fuels: Methanol, DME, Ethanol, Butanol, ABE fermentation, Fuel Alcohol, Pyrolysis Oil,
    Torrefaction and Staged pyrolysis, Algae to Fuel, Mycodiesel and the Power-to-* family.
- **Machines now in openmachines (80, notes say "Gas handling: relevant"):**
  - **gas making:**
    - gasifiers: charcoal, entrained-flow, gasifier stove, grate shaker, All Power Labs PP20, OpenFire;
    - pyrolysis: reactor and empirical model, auger pyroliser, molten-salt flash, batch kiln, Kon-Tiki kiln,
      earth pit kiln, charcoal devices, Charvester;
    - digesters: masonry anaerobic, thermophilic, 55-gallon fermenter;
    - other: the acetylene generator, alkaline electrolyser, agricultural CO2 generator, Electrilite.
  - **conditioning and splitting:** biogas upgrader, biofilter, the KIM reformer, gas odorizer, vapor recovery, a
    vortex tube.
  - **storage:** gas holder, compressed fuel gas, the FeF fuel tank farm, the hydrogen filling station.
  - **use:**
    - burners and stoves: Babington burner and prototype, universal burner unit, CEB masonry stove, rocket stove,
      Lucia and BioLite stoves, flame weeder, gas mantle, waste incinerator, foundry;
    - engines and turbines: micro and full gas turbines, free-piston and combined-cycle engines, linear generator,
      micropower genset, Power Cube flex-fuel;
    - fuel cells: direct-carbon, microbial, regenerative, EFOY methanol.
  - The machines are rows only. Their gas flows wait on the gas materials and processes in §3 (D-gas-1).

## 4.3 Shared names between econ and isle (proposed by isle 2026-12-16; econ may rename, isle follows)

The two sides meet only by name, the way ose-3 links work today. econ's `RefinementImplementation` rows name isle's
`ManufacturingCapability` rows (`ose-<slug>`).

- **Gas and fuel names**, used in isle's `OpenDesignGasRole.gas` and proposed as econ material names:
  - pure gases: hydrogen, oxygen, nitrogen, carbon-monoxide, carbon-dioxide, methane, water-vapour,
    hydrogen-sulfide, ozone, acetylene, propane;
  - mixtures, each with a cited composition only: syngas, producer-gas, biogas, pyrolysis-gas, natural-gas, lpg,
    flue-gas;
  - liquid fuels: gasoline, diesel, biodiesel, vegetable-oil, ethanol, methanol, dme, pyrolysis-oil, kerosene,
    waste-oil.
- **Physics names** for econ's `RefinementPhysics`. isle puts one in `OpenDesignGasRole.process_hint`:
  - produce: gasification, pyrolysis, anaerobic-digestion, fermentation, water-electrolysis, carbide-hydrolysis;
  - condition: gas-cleaning, gas-drying, h2s-removal;
  - convert: water-gas-shift, steam-reforming, methanation, co-disproportionation (exists), transesterification;
  - split: pressure-swing-adsorption, membrane-separation, absorption-scrubbing, cryogenic-separation;
  - store: compression, liquefaction, gas-holder;
  - use: combustion, fuel-cell-oxidation.
- **Process names** follow econ's form `<physics>:<input>-><output>`, e.g. `gasification:wood->producer-gas`,
  `water-electrolysis:water->hydrogen+oxygen`.

## 4.4 Built so far (isle side, gas-1 / gas-1b, framework a591a719, 2026-12-16)

- **`OpenDesignGasRole`** in openmachines: 204 stated gas / fuel streams on 80 projects. Each gives the role,
  direction, gas name (§4.3), feed and physics hint, with its exact page quote. A composition is recorded only where
  the quote states one; 5 do, and none gives fractions.
- **Gas capabilities econ can link** (`RefinementImplementation`, machine_kind 'manufacturing-capability'):

  | capability | process | stream on the page |
  |---|---|---|
  | ose-gasifier-burner | biomass-gasification | syngas / producer gas |
  | ose-biodigester | anaerobic-digestion | biogas (from black water) |
  | ose-acetylene-generator | carbide-hydrolysis | acetylene |
  | ose-agricultural-co2-generator | combustion | carbon-dioxide |
  | ose-hydrogen-filling-station | water-electrolysis | hydrogen |

  The pyrolysis and charcoal machines keep their own capabilities; their gas streams are rows too. Those machines
  are ose-charcoal-gasifier, ose-charvester, ose-kon-tiki-kiln and ose-pyrolysis-batch-kiln.
- **No capability:**
  - the nickel-iron battery: it states hydrogen from water, but the GVCS chart places it at Planning;
  - emissions, goals and outside designs.
- **Still to come (econ):** the gas materials, the processes, and D-mfr-9 closure for shift / reforming CO2.

## 5. Decisions to rule

- **D-gas-1: RULED 2026-12-16 by Dustin ("I agree with the split go ahead").**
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
