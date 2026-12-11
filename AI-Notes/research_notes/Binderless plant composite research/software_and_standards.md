# Software and testing standards for binderless plant-fibre panels and hardwood-veneer-faced composites

Research date: 2026-12-10. The library data (licence, latest version, last release, last push, archived flag) was pulled directly from the PyPI JSON API (`https://pypi.org/pypi/<name>/json`) and the GitHub REST API (`https://api.github.com/repos/<owner>/<repo>`) on that date. Each row links its PyPI or GitHub page. Standards editions come from catalogue or national-body pages where possible. Rows marked **UNVERIFIED** come from domain knowledge and were not confirmed against a catalogue page in this pass.

Licence rule applied (see memory "Source licence rule"): open licences that allow commercial use and derivatives are acceptable, including GPL/LGPL/AGPL/MPL. Flagged = no SPDX licence detected, or licence unclear.

## Q1. Composite/laminate mechanics, micromechanics, FEM and wood-specific models in Python

### Takeaway
No single Python package covers "layered natural-fibre panel" mechanics. A workable stack is: **composipy** or **lamipy** or **saullocastro/composites** for CLT/ABD; **homopy** (Mori–Tanaka / Halpin–Tsai) and **mechkit** (tensor algebra) for micromechanics; **scikit-fem / SfePy / dolfinx** for orthotropic elasticity plus coupled moisture/heat diffusion; and **gmsh** for layered geometry. All of these are permissive or (L)GPL. Wood-specific moisture-dependent orthotropic models are essentially missing as maintained libraries, so they should be built as Polari material rows (property tables or equations).

### Cited Findings

**CLT / laminate libraries**

| Library | What it computes | Licence | Latest version / last release | Activity (last push) | Notes |
|---|---|---|---|---|---|
| composipy | CLT ABD matrices; plate buckling and stiffness via Rayleigh–Ritz | MIT | 1.7.5 / 2026-09-29 | active, 2026-09-29, 48 stars | [PyPI](https://pypi.org/project/composipy/), [GitHub](https://github.com/rafaelpsilva07/composipy) |
| lamipy (joaopbernhardt) | "Composite laminates engineering simulations": CLT, ply stresses, failure criteria | MIT | not on PyPI | active, pushed 2026-09-24, 49 stars | [GitHub](https://github.com/joaopbernhardt/lamipy). The PyPI name `lamipy` does not exist |
| composites (saullocastro) | "Methods to calculate composite plate properties": ABD, lamination parameters, laminate optimisation | BSD-3-Clause | 0.10.7 / 2026-12-01 | active, 2026-12-01; PyPI says "Production/Stable" | [PyPI](https://pypi.org/project/composites/), [GitHub](https://github.com/saullocastro/composites) |
| panels (saullocastro) | Semi-analytical plates, shells and stiffened panels, single or multi-domain (buckling, vibration) | BSD-3-Clause | n/a | active, 2026-12-01 | [GitHub](https://github.com/saullocastro/panels) |
| lamprop (rsmith-nl) | Laminate properties from fibre and resin data (rule-of-mixtures plies, then CLT) | **Flag: GitHub reports NOASSERTION.** Check LICENSE file before use | not on PyPI | pushed 2026-02-22 | [GitHub](https://github.com/rsmith-nl/lamprop) |
| Classical-Composite-Laminate-Theory-Calculator (AJJLagerweij) | Script collection: CLT, failure | MIT | n/a | dormant, 2023-04-17 | [GitHub](https://github.com/AJJLagerweij/Classical-Composite-Laminate-Theory-Calculator) |
| py.CLT / tompouce (wjbg) | Small CLT implementations | MIT | n/a | dormant, 2022 and 2023 | [GitHub](https://github.com/wjbg/py.CLT) |
| FeCLAP | FE analysis of composite laminate plates | GPL-3.0 | n/a | dormant, 2021 | [GitHub](https://github.com/azzeddinetiba/FeCLAP) |
| pyclt (PyPI) | CLT | AGPL-3.0 (allowed, but network copyleft) | 0.7.5 / 2017 | abandoned | [PyPI](https://pypi.org/project/pyclt/) |
| clt (PyPI) | unrelated or unknown | licence UNKNOWN, **flag** | 1.1 / 2014 | abandoned | [PyPI](https://pypi.org/project/clt/) |
| wrinkleFE | Strength of wrinkled laminates | MIT | n/a | active, 2026-12-08, 7 stars | [GitHub](https://github.com/elhajjar1/wrinkleFE) |

The names "CompositesPy", "pyCLT" and "laminate" in the brief map to the entries above. No package called "laminate" with CLT content was found on PyPI.

**Micromechanics, homogenisation and tensor tools**

| Library | What it computes | Licence | Version / last release | Activity | Link |
|---|---|---|---|---|---|
| homopy | Mori–Tanaka and Halpin–Tsai homogenisation for short-fibre composites, plus laminate stiffness plots ("Your solution for stiffness problems") | MIT | 1.1.0 / 2023-07-01 | low, pushed 2025-04-05 | [PyPI](https://pypi.org/project/homopy/), [GitHub](https://github.com/Extraweich/homopy) |
| mechkit | Continuum-mechanics toolkit: Mandel/Voigt notation, isotropic and orthotropic stiffness tensors, fibre orientation tensors | MIT | 0.4.1 / 2023-02-06 | dormant, pushed 2023-07-06 | [PyPI](https://pypi.org/project/mechkit/), [GitHub](https://github.com/JulianKarlBauer/mechkit) |
| fiberpy | "Computational methods for fiber-reinforced composites": orientation, Mori–Tanaka, thermo-elastic homogenisation | MIT | 0.2.3 / 2025-11-24 | low | [PyPI](https://pypi.org/project/fiberpy/), [GitHub](https://github.com/tianyikillua/fiberpy) |
| fiberoripy | Fibre-orientation evolution models and closures | MIT | 1.4.0 / 2026-09-16 | active | [PyPI](https://pypi.org/project/fiberoripy/), [GitHub](https://github.com/meyer-nils/fiberoripy) |
| continuum_mechanics | Continuum-mechanics utilities (SymPy) | MIT | n/a | dormant, 2022 | [GitHub](https://github.com/nicoguaro/continuum_mechanics) |

**FEM, meshing and solver wrappers** (orthotropic elasticity, moisture/heat diffusion)

| Tool | Role | Licence | Version / last release | Activity | Link |
|---|---|---|---|---|---|
| FEniCSx / dolfinx | General FEM in weak form. Orthotropic elasticity and coupled hygro-thermal diffusion are written as UFL forms; MPI-parallel | LGPL-3.0 | distributed through conda/spack; not on PyPI as `fenics-dolfinx` | very active, pushed 2026-12-10, 1271 stars | [GitHub](https://github.com/FEniCS/dolfinx) |
| scikit-fem | Lightweight pure-Python assemblers; any anisotropic constitutive tensor; diffusion | BSD-3-Clause | 12.0.2 / 2026-06-05 | very active, 2026-12-08 | [PyPI](https://pypi.org/project/scikit-fem/), [GitHub](https://github.com/kinnala/scikit-fem) |
| SfePy | FEM with built-in terms for anisotropic linear elasticity, diffusion, multiphysics and homogenisation (periodic-cell micro/macro) | BSD-3-Clause | 2026.3 / 2026-09-29 | active, 2026-11-28 | [PyPI](https://pypi.org/project/sfepy/), [GitHub](https://github.com/sfepy/sfepy) |
| gmsh (Python API) | Geometry and meshing for layered plates; physical groups per ply or interface | GPLv2+ | 4.15.2 / 2026-03-24 | active | [PyPI](https://pypi.org/project/gmsh/) |
| pyccx | Builds and runs CalculiX 3-D FEA from Python | BSD-2-Clause (pyccx); CalculiX itself is GPL | 0.2.0 / 2025-08-17 | low, 2025-08-19 | [PyPI](https://pypi.org/project/pyccx/), [GitHub](https://github.com/drlukeparry/pyccx) |
| pycalculix | CalculiX automation | Apache-2.0 | 1.1.4 / 2019-11-30 | **archived** (2024) | [GitHub](https://github.com/spacether/pycalculix) |
| ccx2paraview | CalculiX .frd to VTU | GPL-3.0 | 3.2.0 / 2024-12-19 | active, 2026-09-21 | [GitHub](https://github.com/calculix/ccx2paraview) |
| TFEL/MFront + MGIS | Constitutive-law code generator (anisotropic, damage, cohesive behaviours); MGIS couples it to dolfinx/Python | **Flag: GitHub reports NOASSERTION for TFEL and no detected licence for MGIS.** See Inferences | n/a | very active, 2026-12-08 and 2026-12-10 | [TFEL](https://github.com/thelfer/tfel), [MGIS](https://github.com/thelfer/MFrontGenericInterfaceSupport) |

**Wood-specific models**
- The only Python repository found for moisture-dependent orthotropic wood properties is chesali/wood-rheology. It is MIT-licensed, has 0 stars and was pushed 2026-11-03; its description is "Provides mechanical data and exporting tools of the orthotropic moisture-depende[nt]…" — [GitHub API search](https://api.github.com/search/repositories?q=wood+moisture+orthotropic) / [repo](https://github.com/chesali/wood-rheology)

**Delamination / cohesive-zone modelling**
- A GitHub search for "cohesive zone fenics" returned no relevant maintained Python package — [GitHub search](https://api.github.com/search/repositories?q=cohesive+zone+fenics)

### Inferences
- For a digital material definition, the CLT layer is cheap to implement natively as Polari equation rows (Q, Q-bar, ABD). composipy (MIT) or saullocastro/composites (BSD-3) can serve as reference oracles for cross-checking. Both are maintained in 2026.
- Moisture/heat diffusion through a panel, coupled to swelling strain, fits the existing multiphysics plan (scikit-fem / SfePy / dolfinx tiers, memory "Multiphysics engine plan"). No new engine is needed; only orthotropic diffusion tensors and a hygro-expansion strain term would be added.
- Cohesive-zone delamination (veneer–core interface) has no off-the-shelf maintained Python package. The realistic routes are (a) cohesive interface elements written in dolfinx/UFL, (b) MFront cohesive behaviours through MGIS, or (c) CalculiX via pyccx. This should be treated as a build item.
- TFEL/MFront is, to my knowledge, dual-licensed GPL-3 / CeCILL-A, both of which would be acceptable. GitHub's NOASSERTION means this was **not verified** here; read the LICENCE file before adopting it.
- The Halpin–Tsai and Mori–Tanaka in homopy and fiberpy assume synthetic short fibres in a polymer matrix. For binderless panels (lignin self-bonding, no matrix phase in the usual sense), they serve only as bounding estimates, so measured EN/ASTM data should dominate.

### Gaps
- I did not confirm whether homopy and mechkit include orthotropic Halpin–Tsai specifically, beyond their descriptions.
- I found no maintained Python library implementing standard wood moisture models (for example a Siau or Hailwood–Horrobin sorption isotherm combined with moisture-dependent elastic constants). Literature-based tables would be needed.
- I did not survey OpenSees, PyMAPDL or similar for cohesive elements. PyMAPDL needs a commercial ANSYS licence and is out of scope.

## Q2. Experiment design, Bayesian optimisation and sensitivity analysis

### Takeaway
**BoTorch/Ax, Optuna, BayBE and SALib** are the maintained, commercially usable core (MIT or Apache-2.0). scikit-optimize and GPyOpt are **archived**, and **pyDOE3's GitHub repository was archived in Feb 2026** despite a Jan 2026 release. Classical DOE therefore needs a fallback (see Inferences).

### Cited Findings

| Library | What it does | Licence | Version / last release | Activity | Link |
|---|---|---|---|---|---|
| BoTorch | Bayesian-optimisation primitives on PyTorch/GPyTorch (multi-objective, constrained, batch) | MIT | 0.18.1 / 2026-06-08; PyPI "Beta" | very active, pushed 2026-12-08 (repository now under meta-pytorch) | [PyPI](https://pypi.org/project/botorch/), [GitHub](https://github.com/meta-pytorch/botorch) |
| Ax | Adaptive experimentation platform over BoTorch; manages trials and data | MIT | 1.3.1 / 2026-06-09; "Production/Stable" | very active, 2026-12-08 | [PyPI](https://pypi.org/project/ax-platform/), [GitHub](https://github.com/facebook/Ax) |
| Optuna | General black-box/HPO optimisation (TPE, GP, NSGA-II) | MIT | 5.1.0 / 2026-11-16 | very active, 15k stars | [PyPI](https://pypi.org/project/optuna/), [GitHub](https://github.com/optuna/optuna) |
| BayBE (Merck KGaA) | "Bayesian Optimization and Design of Experiments" for chemistry/materials; handles categorical and substance parameters, transfer learning | Apache-2.0 | 0.15.2 / 2026-11-13; Beta | very active, 2026-12-10 | [PyPI](https://pypi.org/project/baybe/), [GitHub](https://github.com/emdgroup/baybe) |
| SALib | Sensitivity analysis: Sobol, Morris, FAST, and others | MIT | 1.6.0 / 2026-09-19 | active, 2026-12-06 | [PyPI](https://pypi.org/project/SALib/), [GitHub](https://github.com/SALib/SALib) |
| pyDOE3 | Classical DOE: full/fractional factorial, Plackett–Burman, Box–Behnken, CCD, LHS | BSD-3-Clause | 1.6.2 / 2026-01-12 | **GitHub repo archived** (last push 2026-02-09) | [PyPI](https://pypi.org/project/pyDOE3/), [GitHub](https://github.com/relf/pyDOE3) |
| dexpy (Stat-Ease) | DOE: factorial, CCD, optimal designs, power | PyPI says Apache; **GitHub NOASSERTION** | 0.12 / 2017; "Pre-Alpha" | dormant, 2020 | [PyPI](https://pypi.org/project/dexpy/), [GitHub](https://github.com/statease/dexpy) |
| scikit-optimize | Sequential model-based optimisation | BSD-3-Clause | 0.10.2 / 2024-06-04 | **archived** | [GitHub](https://github.com/scikit-optimize/scikit-optimize) |
| GPyOpt | GP-based BO on GPy | BSD-3-Clause | 1.2.6 / 2020 | **archived** | [GitHub](https://github.com/SheffieldML/GPyOpt) |
| pymoo | Multi-objective evolutionary optimisation | Apache-2.0 | 0.6.2 / 2026-06-28 | active | [PyPI](https://pypi.org/project/pymoo/) |
| Trieste | BO on TensorFlow/GPflow | Apache-2.0 | 4.6.1 / 2026-10-02 | active | [PyPI](https://pypi.org/project/trieste/) |
| Emukit | Emulation, BO, experimental design, multi-fidelity | Apache-2.0 | 0.5.1 / 2026-02-22; "Alpha" | low-moderate | [PyPI](https://pypi.org/project/emukit/) |
| Summit | Reaction/process optimisation benchmarks plus strategies | MIT | 0.8.9 / 2023-02-14 | low, pushed 2024-09 | [PyPI](https://pypi.org/project/summit/), [GitHub](https://github.com/sustainable-processes/summit) |
| Gryffin | BO for categorical variables (Aspuru-Guzik group) | Apache-2.0 | 1.0.0 / 2022-08-03 | dormant | [PyPI](https://pypi.org/project/gryffin/) |
| Dragonfly | Scalable BO | MIT | 0.1.7 / 2022 | dormant | [PyPI](https://pypi.org/project/dragonfly-opt/) |
| Olympus | Benchmarking for noisy optimisation and experiment planning | MIT | (PyPI `olympus` is an unrelated 2017 package) | low, pushed 2024-11 | [GitHub](https://github.com/aspuru-guzik-group/olympus) |
| Honegumi | Generates skeleton code for Ax/BO setups (self-driving-lab education) | MIT | 0.4.3 / 2025-06-11 | active, 2026-12-01 | [PyPI](https://pypi.org/project/honegumi/), [GitHub](https://github.com/sgbaird/honegumi) |
| Bluesky | Experiment orchestration and data acquisition (NSLS-II; used in self-driving labs) | BSD-3-Clause | — | active, 2026-12-03 | [GitHub](https://github.com/bluesky/bluesky) |

### Inferences
- For distributed panel experiments (press temperature, time, pressure, moisture, particle size, veneer species, as mixed continuous and categorical inputs, with multiple objectives such as MOR, IB and TS), the best fits are **BayBE** (designed for categorical/"substance" parameters plus transfer learning between campaigns or sites) or **Ax+BoTorch** (mature multi-objective, batch). Both are permissive.
- A bespoke DOE generator for factorial, CCD, Box–Behnken and LHS designs is small, so it can be implemented as Polari rows or analysis definitions instead of depending on archived pyDOE3. `scipy.stats.qmc` (BSD) covers LHS and Sobol sampling. That scipy coverage comes from general knowledge and was not verified in this pass.
- SALib is the obvious choice for ranking which process parameters drive panel properties before spending experimental budget.
- Self-driving-lab tooling (Bluesky, Honegumi, Olympus) targets automated instruments. For multi-site human-run panel pressing, the useful piece is the BO "ask/tell" loop with a shared data store (Ax or BayBE service APIs), not instrument orchestration.

### Gaps
- I did not find a self-driving-lab framework aimed specifically at distributed, multi-site material experiments with human-in-the-loop steps. "Atlas" (Aspuru-Guzik) was not located by its GitHub path in this pass.
- I did not check Ax's current status (Production/Stable on PyPI) against any breaking 1.x API changes.

## Q3. Testing standards for wood-based panels and fibre composites

### Takeaway
The core European panel test methods (EN 310, 317, 319, 322, 323) are all still the **1993 editions** and remain current. **EN 310 has NOT been replaced** by EN 326 or EN 789; EN 326 is the sampling/cutting/inspection standard. ISO equivalents (ISO 16978/16983/16984/16985) are 2003 first editions that ISO has reconfirmed. ASTM wood-panel methods were mostly reapproved in 2020–2025. JIS A 5905 and A 5908 have 2022 editions.

### Cited Findings

**Edition and status table** (catalogue-verified unless marked)

| Designation | Current edition (status) | Property measured | Specimen notes | Source |
|---|---|---|---|---|
| EN 310 | EN 310:1993, current/active | MOE and MOR in 3-point bending | 50 mm wide strip, flatwise, span = 20 × nominal thickness (with min/max limits). Length formula 20t + 50 mm **UNVERIFIED** | [NBS: BS EN 310:1993 "Current"](https://www.thenbs.com/PublicationIndex/documents/details?Pub=BSI&DocID=285168); [GlobalSpec: active](https://standards.globalspec.com/std/308168/en-310); [daksystem EN 310](https://daksystem.com/standards/method/en-310) |
| EN 310 caveat | The WPIF says the 1993 version is not listed in the EU Official Journal for CE/UKCA marking and points to a 2004 version for that purpose | — | — | [WPIF standards page](https://wpif.org.uk/Standards_and_Codes_of_Practice.html) |
| EN 319 | EN 319:1993, current (BSI lists BS EN 319 "under review") | Internal bond (tensile strength perpendicular to plane), particleboard and fibreboard | 50 × 50 mm, bonded to 50 × 50 mm metal blocks; failure in 60 ± 30 s; glue-line failures rejected and repeated | [NEN-EN 319:1993](https://www.nen.nl/en/nen-en-319-1993-en-10374); [daksystem EN 319](https://daksystem.com/standards/method/en-319) |
| EN 317 | EN 317:1993, current; reconfirmed 2025-05-06 | Thickness swelling after water immersion | 50 × 50 mm, 24 h at 20 °C: **UNVERIFIED** | [NEN-EN 317:1993](https://www.nen.nl/en/nen-en-317-1993-en-10328); [Genorma EN 317](https://genorma.com/en/project/show/cen:proj:2840) |
| EN 322 | EN 322:1993, **UNVERIFIED** status | Moisture content (oven-dry, 103 °C) | — | not found in catalogue this pass |
| EN 323 | EN 323:1993, **UNVERIFIED** status | Density | 50 × 50 mm: **UNVERIFIED** | not found in catalogue this pass |
| EN 320 | EN 320:1993 withdrawn effective 2011-04-27; replaced by EN 320:2011 (replacement edition **UNVERIFIED**) | Resistance to axial withdrawal of screws, particleboard/fibreboard | — | [Genorma EN 320:1993 withdrawn](https://genorma.com/en/standards/en-320-1993) |
| EN 326-1 / -2 | EN 326-2:2010(+A1:2014) listed by WPIF; iTeh marks EN 326-2:2010 withdrawn with date 29-Sep-2026 (successor not identified) | Sampling, cutting, inspection; initial type testing / FPC | — | [iTeh EN 326-2](https://standards.iteh.ai/catalog/standards/cen/b10ffd87-5484-4dc7-b687-f675ee28c28d/en-326-2-2010); [WPIF](https://wpif.org.uk/Standards_and_Codes_of_Practice.html) |
| EN 314-1 / EN 314-2 | EN 314-2:1993 (confirmed 2013). EN 314-1:2004: **UNVERIFIED** | Plywood bond quality: test methods (-1); requirements, 3 bonding classes dry/humid/exterior (-2) | — | [APA Europe EN 314-2](https://apawood-europe.org/official-guidelines/european-standards/individual-standards/en-314-2/); [Hanson](https://hanson-plywood.co.uk/specification-plywood-performance-criteria/) |
| EN 636 | EN 636:2012+A1:2015 (cited as current by industry guide; CEN page not checked) | Plywood specifications; use classes dry/humid/exterior map to EN 314-2 bond classes 1/2/3 | — | [Hanson Plywood Specifier's Guide 2019](https://hanson-plywood.co.uk/wp-content/uploads/2019/07/The-Plywood-Specifiers-Guide-2019.pdf) |
| EN 312 | EN 312:2010, current; supersedes EN 312-1…-7 | Particleboard specifications (types P1–P7) | — | [EVS-EN 312:2010](https://www.evs.ee/en/evs-en-312-2010); [Intertek Inform](https://www.intertekinform.com/en-us/standards/en-312-2010-345622_saig_cen_cen_790557/) |
| EN 622 | EN 622-4:2024 (softboards) is a new edition. Other parts (-1:2003, -2, -3, -5:2009 MDF): **UNVERIFIED** | Fibreboard specifications | — | [iTeh EN 622-4:2024](https://standards.iteh.ai/catalog/standards/cen/d0db328a-1831-4cb2-b584-5ffad054b6d7/en-622-4-2024) |
| ISO 16978 | ISO 16978:2003, Ed. 1, confirmed | MOE and MOR in bending (ISO counterpart of EN 310) | — | [ISO 16978](https://www.iso.org/standard/32836.html) |
| ISO 16983 | ISO 16983:2003, confirmed 2025 | Thickness swelling after water immersion (counterpart of EN 317) | — | [ISO 16983](https://www.iso.org/standard/32840.html) |
| ISO 16984 | ISO 16984:2003, confirmed | Tensile strength perpendicular to plane (counterpart of EN 319) | — | [ISO 16984](https://www.iso.org/standard/32841.html) |
| ISO 16985 | ISO 16985:2003, confirmed 2026 | Dimensional change with relative humidity | — | [ISO 16985](https://www.iso.org/standard/32842.html) |
| ASTM D1037 | D1037-12 (Reapproved 2020) | Wood-base fibre and particle panels: bending, IB, TS/WA, screw withdrawal, hardness, etc. | Static bending span = 24 × nominal thickness (per a patent citing the 2012 edition). Other sizes **UNVERIFIED** | [iTeh D1037-12(2020)](https://standards.iteh.ai/catalog/standards/astm/0112d9b4-84fb-41c9-adb8-1365bca15ef4/astm-d1037-12-2020); [normsplash sample](https://www.normsplash.com/Samples/ASTM/138827698/ASTM-D1037-12-(R2020)-en.pdf) |
| ASTM D3043 | D3043-17 (Reapproved 2025) | Structural panels in flexure (methods A–D, incl. large panel) | — | [BSI Knowledge: D3043-17(2025)](https://knowledge.bsigroup.com/products/standard-test-methods-for-structural-panels-in-flexure-1_hard-copy); [ASTM D3043](https://astm.org/Standards/D3043.htm) |
| ASTM D3044 | D3044-16 (Reapproved 2023) | Shear modulus of wood-based structural panels (plate twist) | — | [ASTM BOS vol 04.10 listing](https://store.astm.org/products-services/standards-and-publications/standards/bos-standards.html?volume=04.10&year=2025&month=july) |
| ASTM D1761 | D1761-20 (Reapproved 2025) | Mechanical fasteners in wood and wood-based materials (nail/screw withdrawal, lateral) | — | [ASTM BOS vol 04.10 listing](https://store.astm.org/products-services/standards-and-publications/standards/bos-standards.html?volume=04.10&year=2025&month=july) |
| ASTM D4442 | D4442-20 (Reapproved 2025) | Direct moisture content of wood and wood-based materials | — | [ASTM BOS vol 04.10 listing](https://store.astm.org/products-services/standards-and-publications/standards/bos-standards.html?volume=04.10&year=2025&month=july) |
| JIS A 5908 | JIS A 5908:2022 (published 2022-11-21; 2015 edition withdrawn) | Particleboards: spec plus test methods | — | [standards.ie JIS A 5908:2022](https://shop.standards.ie/en-ie/standards/jis-a-5908-2022-624657_saig_jsa_jsa_3208442/) |
| JIS A 5905 | JIS A 5905:2022 (revised 2022-11-21; English edition March 2023) | Fibreboards: spec plus test methods | — | [JSA preview PDF](https://webdesk.jsa.or.jp/preview/pre_jis_a_05905_000_000_2022_e_ed10_ch.pdf); [standards.ie](https://shop.standards.ie/en-ie/standards/jis-a-5905-2022-625224_saig_jsa_jsa_3208441) |
| EN 13823 (SBI) | EN 13823:2020+A1:2022 (2020 base superseded). A1 changed the duct probe and added a CO2 correction to HRR, so record which edition a test report used | Reaction to fire, single burning item (Euroclass A2–D via EN 13501-1) | — | [iTeh EN 13823:2020+A1:2022](https://standards.iteh.ai/catalog/standards/cen/f56004bc-5670-4b11-9e87-b4b9b6a5dc42/en-13823-2020a1-2022); [Fire Testing Technology](https://www.fire-testing.com/sbi-standard-en-13823-change/) |
| ASTM E84 | Sources conflict: NBS lists E84-25; another summary reports E84-26 / E84-26a (2026). **Verify on the ASTM store** | Surface burning (Steiner tunnel): flame spread index, smoke developed index | — | [NBS E84-25](https://www.thenbs.com/publicationindex/documents/details?Pub=ASTM&DocId=351763); [document-center history](https://www.document-center.com/standards/show/ASTM-E84/history/) |
| ISO 9705-1 | ISO 9705-1:2016: **UNVERIFIED** | Room-corner fire test | — | not checked |
| EN 717-1 | EN 717-1:2004: **UNVERIFIED**. E1 ≤ 0.1 ppm is stated in a vendor blog only | Formaldehyde emission, chamber method | — | [vietnamplywood blog (weak source)](https://vietnamplywood.com.vn/en/2026/european-plywood-standards-en-314-2-en-636.html) |
| ASTM D6007 | D6007-22: **UNVERIFIED** | Formaldehyde, small-scale chamber | — | not checked |

Other context:
- Natural-fibre-board producers reference the same EN panel test methods. See the standards page of the Natural Fibre Board association — [naturalfiberboard.eu](https://naturalfiberboard.eu/technical-information/standards)

### Inferences
- **EN 310 status answer:** the brief's hypothesis that EN 310 was "replaced by EN 326/EN 789" is not supported. EN 310:1993 is listed current/active. EN 326-1 governs sampling and cutting (and specimen counts), while EN 789 is the structural-panel test method for characteristic values (EN 789:2004, **UNVERIFIED** edition). For structural design values of veneer-faced panels, EN 789 together with EN 1058 (characteristic values) would apply; this was not catalogue-checked.
- For binderless (formaldehyde-free) panels, the formaldehyde tests (EN 717-1 / ASTM D6007 / the EN 16516 emission chamber) are mainly relevant as a **marketing claim of near-zero emission**, not as a pass/fail risk.
- Minimum practical lab test set for the digital material definition: density (EN 323 / ISO 9427), MC (EN 322 / ASTM D4442), MOR/MOE (EN 310 / ISO 16978 / ASTM D1037), IB (EN 319 / ISO 16984), TS and WA 24 h (EN 317 / ISO 16983), dimensional change with RH (ISO 16985). For veneer-faced: bond quality (EN 314-1/-2), plate-twist shear modulus (ASTM D3044) and flexure (ASTM D3043). Specification targets come from EN 312 (P-types) and EN 622-5 (MDF), or JIS A 5908 / A 5905.
- Specimen sizes I believe from domain knowledge, all **UNVERIFIED** and to be checked against the standard texts before writing procedures:
  - EN 317, EN 319 and EN 323 specimens are 50 × 50 mm; EN 310 length is 20t + 50 mm; EN 326-1 sets specimen counts (typically ≥ 6 per board per property for FPC).
  - ASTM D1037 static bending specimens are 76 mm wide with span 24t; IB 50 × 50 mm; WA/TS 152 × 152 mm at 2 h and 24 h.
  - ASTM D3044 uses a square plate under twist.
  - EN 314-1 uses 25 mm-wide notched shear specimens with a 25 mm shear area.

### Gaps
- I could not confirm the catalogue status of EN 322, EN 323, EN 314-1, EN 622-1/-2/-3/-5, EN 789, EN 717-1, ASTM D6007 or ISO 9705-1 within the tool-call budget.
- The EN 326-2 withdrawal (29-Sep-2026) shown on iTeh has no successor identified. A CEN or BSI check is needed.
- The current ASTM E84 edition is contested (E84-25 vs E84-26a).
- Specimen dimensions and counts are mostly paywalled. Only EN 319 (50 × 50 mm, 60 ± 30 s) and the EN 310 width/span were sourced.
- I did not find a review paper on wood-composite test methods for binderless panels in this pass.

## Q4. Digital representation: schemas and ontologies for layups and test data

### Takeaway
**EMMO** (CC-BY-4.0, very active) and its mechanical-testing domain ontology are the main alignment target for test-data semantics. MDF and NIST MDCS are data-sharing infrastructure rather than layup schemas. **No open, maintained composite-layup schema was found.**

### Cited Findings
- EMMO (Elementary Multiperspective Material Ontology): CC-BY-4.0, pushed 2026-12-10, 103 stars — [GitHub](https://github.com/emmo-repo/EMMO)
- emmo-repo/domain-mechanical-testing: "A domain ontology for mechanical testing"; no licence detected; last push 2024-03-04, 1 star (low maturity) — [GitHub](https://github.com/emmo-repo/domain-mechanical-testing)
- Materials Data Facility connect_client (Python client for submitting datasets): Apache-2.0, pushed 2026-06-22 — [GitHub](https://github.com/materials-data-facility/connect_client)
- NIST MDCS (Materials Data Curation System, XML-schema-driven curation): GitHub reports NOASSERTION (NIST public-domain style licence, **flag/verify**), pushed 2026-11-17 — [GitHub](https://github.com/usnistgov/MDCS)

### Inferences
- In Polari, ply, layup and test-result rows can carry optional EMMO IRIs (for example for "TensileTest", "ModulusOfElasticity") as alignment metadata, without adopting EMMO's full OWL stack.
- MDCS is a good model for capturing test data against an XML schema per test standard (one template per EN/ASTM method). That approach matches "one standard → one test-procedure row type".
- MatML (the older NIST/ASM XML material-property schema) and CEN CWA 17815 / the MODA templates (EMMC) were not looked up in this pass. From domain knowledge, MODA is a documentation template for simulation workflows, useful for describing the CLT → FEM chain.

### Gaps
- MatML and MODA/CHADA: not verified (no source fetched).
- I found no open standard for composite layup definitions. Vendor formats (for example Fibersim, ANSYS ACP) are proprietary and were not checked.
- I did not check the EMMO mechanical-testing ontology's coverage of panel-specific tests (IB, thickness swelling).
