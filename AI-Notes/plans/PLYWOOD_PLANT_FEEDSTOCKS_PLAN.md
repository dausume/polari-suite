# Plywood and plant feedstocks (arc `plw`)

Dustin, 2026-12-10:

> "something else to start accounting for are common plant materials as inputs for plywood, we want to start making
> plywood a standard material we use in a localizable anywhere economy as well, accounting for the fact that bamboo and
> other hydroponics and self watering pot oriented feedstocks only that are fast growing can also be used as a means to
> produce plywood. We will want to account for similarly behaving different kinds of critical wood or plant types with
> important properties like rubberwood trees or maple trees which we will want for syrup or pine trees which we will want
> for it's resins as well. Finding different kinds of important plants we already want to use and finding ways to
> utilize them in plywoods while compositing the plywoods with other things if needed to customize them as a material for
> special purposes"

Status: **plan only, nothing built**. Every number and claim about a species or process below is **from memory, to cite**
before any row holds it.

Builds on:
- arc mfr (`MATERIAL_FAMILIES_AND_REFINEMENT_PLAN.md`): class-first family tree, `MaterialRelation`, refinement physics → process → implementation;
- arc orl: localizable-anywhere, feedstocks per locality (D-orl-29), product / by-product outputs (D-orl-31);
- arc msd: material-use standards.

---

## 0. What exists (survey 2026-12-10)

| piece | state |
|---|---|
| plants | `PlantDefinition` rows exist only for growing herbs: sweet-basil and dwarf-pepper (aquaponics module, with PlantPart / PlantGrowthModel). No trees, bamboo or fibre crops |
| bamboo | named only in a shelved roster (`shelved/TOWER_LIFE_SUPPORT_PLAN.md` / `HOUSEHOLD_NUTRITION_PLAN.md` Appendix B), as mushroom substrate and a carbon-capture candidate |
| wood materials | `birch-plywood`, `mdf` (mech options, few properties); `wood-fibre` (constituent identity, no properties); `wood-pp-composite`, `wood-pe-composite` |
| plant products already present | `pine-rosin` (a wax additive: melt and smoke facts only); `natural-rubber`; `cork-flour`; `soy-wax`, `soy-lecithin` |
| adhesives | none as materials (epoxies exist: epoxy-832c, epoxy-xtc3d) |
| family tree (mfr-1) | woods, panels and plant products are among the unplaced materials; class `natural` exists in the vocabulary |

---

## 1. What plywood is, as rows

Plywood is a **composite**: odd-numbered veneer plies with alternating grain, bonded by an adhesive and hot-pressed. So a
plywood definition is made of:

- **veneer** plies: a wood species (or bamboo strips), thickness, grade;
- **adhesive**: the resin system (see 3);
- **layup**: ply count, orientation sequence, face / core species (faces and core may differ);
- **process**: peel or slice → dry → glue spread → lay up → (cold pre-press) → hot press → trim and sand. These become mfr-4
  `RefinementProcess` rows under the physics rows `veneer-peeling`, `wood-drying`, `adhesive-curing-hot-press`;
- **standards** (arc msd, editions only until read):
  - structural plywood: US PS 1, EN 636 use classes;
  - bond quality: EN 314;
  - formaldehyde emissions: TSCA Title VI / CARB, EN 717 / E1;
  - food contact where relevant.

**Family placement** (mfr-1, class first, under class `natural`):

```
wood-based-panel (natural)
├─ plywood                         veneer plies, cross-laminated
│   ├─ plywood-hardwood   ─ birch-plywood (existing), poplar-, eucalyptus-, rubberwood-, maple-faced …
│   ├─ plywood-softwood   ─ pine-plywood …
│   └─ plybamboo          (bamboo strip / mat plies)
├─ laminated-strip-panel           glued strips/lamellas (laminated bamboo lumber, strip-laminated fast-growing stems)
├─ strand / particle / fibre panel OSB, particleboard, mdf (existing), straw / kenaf / hemp-hurd boards
└─ composite plywood               a plywood + a functional layer (see 4)
wood (natural)
├─ hardwood  ─ birch, poplar, maple, rubberwood, eucalyptus, paulownia …
├─ softwood  ─ pine …
└─ grass-culm ─ bamboo   (botanically a grass; its own branch)
```

Each species is its own material row because the properties differ (density, stiffness, rot resistance, glueability).
**Similarly behaving species** are grouped under a shared intermediate family, for example "light fast-grown hardwoods":
poplar, paulownia, rubberwood. A locality then substitutes within the group (`substitutes-for` relations, mfr-2), which is
how plywood stays localizable anywhere while the species varies per place (D-orl-29).

---

## 2. Plants: what each one gives (multi-output, D-orl-31 roles)

Many plants we want are **multi-product**. Plywood takes the wood; the other outputs are separate products of the same
plant, recorded as `product` / `by-product` per use. Candidate roster (each to cite):

| plant | plywood role | other products we want | notes (from memory, to cite) |
|---|---|---|---|
| rubber tree (Hevea brasiliensis) | rubberwood veneer / core | **latex → natural rubber** (main product over the tapping life) | timber usually comes when tapping ends (~25–30 years); rubberwood needs treatment against fungi and borers |
| sugar / red maple | hardwood face veneer | **sap → maple syrup** | tapping and timber compete on the same tree; tap holes stain the wood. Usually separate stands or end-of-life timber |
| pine (various) | softwood plywood | **resin tapping → rosin + turpentine** (`pine-rosin` exists); bark tannin (adhesive feedstock, 3) | resin-tapped stands can still be logged later |
| bamboo (clumping and running species) | plybamboo, laminated strips | shoots (food), mushroom substrate, fibre | fast: harvestable culms in ~3–5 years. A grass: no rotary veneer; strips, mats, or peeled culm |
| poplar / aspen | fast-grown core and face veneer | biomass | fast temperate plywood species |
| paulownia | very light cores | — | very fast; low density |
| eucalyptus | veneer (large plywood industries) | oil | fast; invasive / water use concerns in places |
| birch | face veneer (`birch-plywood`) | sap (syrup, minor) | existing material |
| cork oak | cork core / damping layers (`cork-flour` exists) | cork bark (harvested without felling) | slow; harvested every ~9 years |
| hemp / kenaf / flax | not plywood: hurd / fibre boards, fibre-reinforced faces | fibre, seed oil (linseed oil = a wood finish) | annual crops |
| tung | — | tung oil (wood finish) | |
| soy | — | **soy-protein adhesive** feedstock (`soy-wax`, `soy-lecithin` exist) | |
| wattle / quebracho / pine bark | — | **tannin** adhesive feedstock | |

**Pots, hydroponics and fast growth.** Dustin wants pot- and hydroponic-grown fast crops counted as plywood inputs. Plant
size is the limit:
- **Rotary veneer needs logs.** Trees do not reach peelable size in pots, so pot and hydroponic crops cannot give
  classic veneer plywood.
- **What pot-grown crops can feed:**
  - **strip-laminated panels**: bamboo strips from smaller clumping species, giant reed (Arundo), and similar stems;
  - **mats and woven plies**: bamboo mat plywood, which uses thin slivers;
  - **fibre faces and fibre boards**: hemp, kenaf, flax, straw.
  These count as plywood-like panels (`laminated-strip-panel`, `plybamboo`) in the family above.
- **To rule (D-plw-5):** whether these are "plywood" for the localizable-anywhere standard, or a sibling panel family that
  can stand in for plywood in named roles.

Plant rows:
- **D-plw-3:** reuse the aquaponics `PlantDefinition` for trees, bamboo and fibre crops (one plant record across the app).
  A tree needs no growth-model rows at first.
- The output side links each plant to its product materials, through the mfr-4 process `harvest:<plant>→<product>` with
  `product` / `by-product` roles.
- Pot and hydroponic suitability is a field on the plant, cited.

---

## 3. Adhesives: the localizability question

The adhesive is the hardest part to localize:
- **Commercial plywood resins are formaldehyde-based:** urea-formaldehyde (interior), phenol-formaldehyde (exterior and
  structural), melamine-urea-formaldehyde. Formaldehyde and phenol come from petrochemicals or methanol, and emissions are
  regulated.
- **Plant- or animal-based adhesives** (each to cite for strength and water resistance):
  - **soy-protein adhesive:** commercial formaldehyde-free plywood exists. It usually needs a crosslinker (PAE resin, which
    is synthetic: a partly commercial input);
  - **tannin adhesives:** from pine, wattle or quebracho bark, cured with a hardener. Exterior grade is possible;
  - **lignin-substituted phenolic:** lignin from pulping replaces part of the phenol;
  - **casein:** from milk. Historic, interior;
  - **natural rubber / latex contact layers:** for damping layers, not structural bonds.
- **Proposed D-plw-2:**
  - localizable-anywhere plywood targets a **bio-based adhesive** (soy or tannin first);
  - formaldehyde resins stay a **commercial fallback**, checked against the emission standards (arc msd) when used
    indoors or near food.

---

## 4. Composite plywoods for special purposes

A composite plywood is a plywood plus a functional layer or treatment. Each is a material row with `MaterialConstituent` rows
(the plywood and the layer) and its own family node:

| purpose | layer / treatment | localizable inputs |
|---|---|---|
| wet / exterior | tannin or phenolic bond + oil or resin finish | tannin, linseed / tung oil, pine rosin |
| wear / forming faces | resin-impregnated paper or film face | paper (plant fibre) + resin |
| stiffness | fibre-reinforced faces (glass, flax, hemp) | flax / hemp fibre + bio-resin; `glass-fibre` exists |
| vibration damping | natural-rubber or cork core layer | rubberwood plantation latex (Hevea); cork oak |
| fire resistance | geopolymer or borate-treated face | geopolymer (existing material family), borates |
| hardness / density | densified wood (heat + compression, "compreg" with resin) | the wood + heat; resin optional |
| electrical / EMI | metal foil or conductive layer | aluminium foil (`aluminium@foil` exists) |
| food-zone surfaces | sealed face with a food-contact finish | arc msd: food-contact finishes (to read) |

---

## 7. Standard sheet sizes for open laser cutters, and thickness by lamination and folding

Dustin, 2026-12-10: "for plywood we will want to standardize on plywood sheet sizes that can be feasibly cut by easy to
make open source laser cutters using fiber, CO2 and led lasers. This way we can make parts using them of arbitrary
thicknesses using cheap laser cutters and use advanced folding methods to achieve larger thicknesses as needed."

### 7.1 What limits a sheet

**Bed size.** The open machines already surveyed (CNC_REFERENCE_BUILDS §9, authors' stated specs):

| machine | bed | source | licence |
|---|---|---|---|
| Lasersaur | 1220 × 610 mm | 120 W CO2 | CC BY-SA 4.0 / GPL-3 |
| Fabulaser Mini V3 / OLSK Small | 600 × 400 mm | 40 W CO2 | CERN-OHL-W-2.0 |
| OLSK Large V3 | 1000 × 700 mm | 60 / 40 W RF CO2 or 40 W diode | CERN-OHL-W-2.0 (+ one licence to read) |

Open diode machines are commonly ~400 × 400 mm (to survey).

**Cut depth by source** (single or multiple passes in plywood; from memory, to measure or cite per machine):
- **CO2, 10.6 µm:** the best wood cutter. ~40 W cuts roughly 6 mm plywood; ~100–120 W roughly 10–15 mm.
- **Diode, ~450 nm blue:** cuts thin plywood (~3–6 mm) in several passes at ~10–20 W optical, with more charring. Dustin
  said "LED lasers"; LEDs themselves do not cut, so these are read as **laser diodes**, the cheap blue modules (to confirm).
- **Fibre, ~1064 nm:** a metal cutter and marker. It is poor on wood. In this arc it is for the **metal layers of
  composite plywoods** (foils, thin sheet, §4), not the wood.

**Glue lines.** Formaldehyde and protein adhesives cut differently. Some glues char or give off fumes (to check per
adhesive), so the adhesive choice (§3) is also a laser-cutting choice.

### 7.2 Proposed standard sheet set (D-plw-7)

- **Tile the commercial sheet.** Standard sheets subdivide the common full sheet, 1220 × 2440 mm (4 × 8 ft), so commercial
  stock and local stock share one size system.
- **Fit the beds.** Each standard size fits a named open bed, with a working margin of ≥ 10 mm a side (to rule).

| standard | size | fits | per full sheet |
|---|---|---|---|
| **PLY-Q** (quarter) | 1220 × 610 | Lasersaur (exactly; edge margin from the bed's own overtravel, to check) | 4 |
| **PLY-L** | 1000 × 600 | OLSK Large (1000 × 700) | 2 + offcut, or from local panels pressed to size |
| **PLY-M** | 580 × 380 | Fabulaser Mini / OLSK Small (600 × 400) | 12 (a 2 × 6 grid of 600 × 400 cells; each sheet trimmed to 580 × 380 for bed margin) |
| **PLY-S** | 380 × 380 | common diode beds (~400 × 400, to survey) | 18 |

- **Thickness set:** 1.5 (thin aircraft-style ply), 3, 4 and 6 mm. Thicker is built up (7.3), never cut in one pass on a
  cheap machine. Every grade is matched to the cut-depth table per source: 3 mm for diode, ≤ 6 mm for 40 W CO2.
- **Locally pressed plywood** (plw-4) is pressed **directly at a standard size**, so a local press needs only a
  PLY-M or PLY-L platen, not a 4 × 8 press. That makes local plywood far more feasible.

### 7.3 Arbitrary thickness from thin sheets (D-plw-8)

- **Stacked lamination:** a part is cut as N layers and glued with alignment pins or dowel holes cut in the same job.
  Thickness = N × sheet thickness (+ glue lines). Grain can alternate layer to layer, which makes the stack itself a
  plywood: a **laser-laminated plywood**.
- **Folding to thickness:**
  - **kerf-bend living hinges** fold one sheet back onto itself: two- and three-fold laminates from one cut, so no
    registration is needed;
  - **folded box sections:** thin sheets folded into hollow beams and plates, stiff for their weight;
  - **origami / folded-plate cores:** corrugated or Miura-style cores between flat faces, giving a thick, light sandwich.
  The kerf-hinge rules (kerf pattern vs bend radius per species and thickness) are design data to measure.
- **Tab-and-slot and finger joints** connect layers and plates into 3-D parts; the joint clearance depends on the
  laser's kerf width.
- **Design rule:** a laser-plywood part's thickness is generated as a stack or fold of standard sheets. This follows
  part-math-models: the part generator takes target thickness → layer count / fold pattern → per-layer cut files.

### 7.4 Rows (proposed)

- **Each laser cutter** becomes a `ManufacturingCapability` + mfr-4 `RefinementImplementation`:
  - fields: bed size, source type, wavelength, power, cut depth per material and thickness (measured or cited), kerf width;
  - all three surveyed open machines first; licences as already read.
- **Standard sheet sizes:** `MaterialFeedstock` forms, e.g. `birch-plywood@sheet-ply-m-3mm` (FEEDSTOCK_FORMS gains `sheet`
  variants if needed).
- **A `laser-cuttable` check:** for a plywood × thickness × adhesive × machine → cuts in N passes / does not cut.
  It reads the cut-depth rows, never an assumed default.

### 7.5 Decisions to rule (proposed)

- **D-plw-7 Standard sheet set:** PLY-Q 1220 × 610, PLY-L 1000 × 600, PLY-M 580 × 380, PLY-S 380 × 380, tiling the
  1220 × 2440 sheet; thicknesses 1.5 / 3 / 4 / 6 mm. Recommended: yes; the margin and the diode bed size are checked first.
- **D-plw-8 Thickness by lamination and folding:** thicker parts are stacks or folds of standard sheets, generated from
  the target thickness. Recommended: yes.
- **D-plw-9 Laser sources:** CO2 for wood, diode for thin wood, fibre for the metal layers of composite plywoods.
  "LED" is read as laser diode. Recommended: yes, confirm the wording.

## 5. Slices (proposed)

| slice | content |
|---|---|
| plw-1 | species and panel rows: wood family (hardwood / softwood / grass-culm), species materials for the roster, `wood-based-panel` family with plywood / laminated-strip / fibre-panel; place `birch-plywood`, `mdf`, `wood-fibre`, `cork-flour`, `pine-rosin`, `natural-rubber` in the tree. Properties start as cited priors (density, MOE, MOR per species, from wood handbooks to cite) |
| plw-2 | plant rows for the roster (trees, bamboo, fibre crops) on `PlantDefinition`; plant → product links with product / by-product roles (latex, syrup, resin, timber, veneer, fibre, tannin, oil) |
| plw-3 | adhesives: soy-protein, tannin, lignin-phenolic, casein, plus UF / PF / MUF as commercial references; their feedstocks and the formaldehyde-emission standards (edition rows) |
| plw-4 | processes (mfr-4): veneer peeling / slicing, bamboo strip processing, drying, glue spread, hot press; plywood routes per origin (raw from local stands / recycled panels / commercial sheet) |
| plw-5 | composite plywoods (section 4) as constituent-based materials |
| plw-6 | localizability: species substitution groups per locality, adhesive term on the scorecard |
| plw-7 | laser cutters as capabilities (bed, source, power, measured cut depth, kerf); standard sheet feedstocks; `laser-cuttable` check; lamination and fold generators for thickness (§7) |

## 6. Decisions to rule (proposed)

- **D-plw-1 Scope of "plywood":** veneer plywood plus plybamboo, with laminated-strip and fibre panels as sibling families in
  `wood-based-panel`. Recommended: yes.
- **D-plw-2 Adhesive policy:** bio-based (soy / tannin) is the localizable-anywhere target; formaldehyde resins are a
  commercial fallback, checked for emissions. Recommended: yes.
- **D-plw-3 Plant records:** reuse `PlantDefinition` for trees, bamboo and fibre crops. Recommended: yes.
- **D-plw-4 First roster:** rubber tree, maple, pine, bamboo, poplar, birch, paulownia, eucalyptus, cork oak, hemp, soy.
  Tannin sources come with pine. Recommended: start with these.
- **D-plw-5 Pot- and hydroponic-grown feedstocks:** they feed strip-laminated, mat and fibre panels (not peeled veneer), and
  those panels count toward the localizable-anywhere plywood standard where a role allows them. Recommended: yes, role by
  role.
- **D-plw-6 Multi-product plants:** wood and the other products (latex, syrup, resin) are recorded as separate outputs of the
  same plant, each scored in its own strategy. This is the same rule as D-orl-31. Recommended: yes.

### 7.5 Thickness limits come from the best open tools we have (D-plw-10, RULED 2026-12-10)

Dustin: "our limits on plywood and metal sheet thickness should be based on the current best available open source
tools we currently have. So Plywood limit would likely be 18mm plywood. Metal limits likely vary per metal".

- **Rule:** the maximum single-sheet thickness is **derived, not fixed**. It is the deepest cut that the best open
  machine we have (a licence we accept, buildable from its files) can make in that material.
  - It is stored as capability rows: machine × material → max thickness, passes, speed, kerf, label (measured / vendor /
    inferred) and source.
  - When a better open tool arrives or our own measurements come in, the limit moves with it.
  - Anything thicker is reached by lamination or folding (§7.3).
- **Plywood: 18 mm** (ruled as the working limit).
  - Basis: LaserDuo (CERN-OHL-W, 130 W CO2). 100–120 W CO2 cuts about 13 mm in one pass (Epilog, vendor), so 18 mm is
    about 2 passes at 130 W [inferred, to measure].
  - Per machine: 40 W CO2 (Fabulaser / OLSK Small) about 6 mm in one pass; 60 W (OLSK Large) about 10 mm. The 40 W diode
    cut 18 mm poplar ply in 6 passes (xTool, vendor; not an open machine). 18 mm is therefore a LaserDuo-class limit,
    and each smaller machine has a lower one.
  - Unmeasured: our dense binderless boards (1,000–1,400 kg/m³) and bio-glued boards. Their limit is set by measurement
    (first experiments).
- **Metals: per metal, per source**, from `LASER_CUTTERS_SURVEY.md` §2.3 (planning values; vendor claims or inferred
  until measured):

  | metal | best open route we have | planning limit |
  |---|---|---|
  | mild steel | CO2 + oxygen assist (LaserDuo 130 W; needs a gas-tight nozzle, O2 supply, fire-safe bed) | ~2 mm (150 W reports 2–3.2 mm) |
  | stainless steel | 1064 nm (LaserDuo 75 W YAG) or fibre galvo, multi-pass; CO2 needs N2 fusion and far more power | ~0.5 mm slow; ≤ 0.2 mm routine |
  | aluminium | 1064 nm multi-pass (CO2 reflects; no O2 exotherm) | ~0.5 mm slow; ≤ 0.2 mm routine |
  | copper / brass | **forbidden on 1064 nm lasers** (YAG / fibre). Dustin 2026-12-10: "if copper and brass reflect [1064] nm strongly just make it forbidden for that laser". Reason: strong back-reflection risks the source and optics and stray beams. Better absorbed at 450 / 515 nm, so a blue-diode route may exist; no open data. CO2 also reflects | none on 1064 nm and CO2; blue diode to measure (foil only at most) |
  | galvanised (zinc-coated) | **forbidden** (zinc oxide fume) | none |

  - **Gaps:** no controlled study of 75 W YAG or 20–100 W fibre cut limits. No open fibre gantry exists (about 1 kW
    would cut stainless 4 mm / aluminium 2 mm, vendor).
  - Thicker metal layers go to other processes (CNC, shear and press) and are not laser-cut.

### 7.6 Foldable cut metal sheets and merged sheet stacks (D-plw-11, RULED 2026-12-10)

Dustin: "Our goal would be to find fully automated process routes for parts so I think laser and cnc cut foldable metal
sheets being identified would be ideal, and then a post processing step for the part for merging the sheets into a
single part, possibly with some kind of jig for compression if needed".

- **Goal: fully automated process routes for parts.** A part is cut, folded and merged with no skilled hand work.
- **Step 1: foldable cut sheets.** Laser- or CNC-cut metal sheet carries designed fold lines: slots or perforations,
  lanced slots, bend reliefs, tabs and slots.
  - For each metal × temper × thickness, record which fold-line pattern works, the minimum bend radius, the strength
    and fatigue penalty of the fold line, and the cutting machine (within the §7.5 limits; copper and brass by CNC, not
    laser).
  - Folding is automated, e.g. a bending bar or a jig.
- **Step 2: merge the sheets into a single part.** A post-processing step turns stacked or folded sheets into one
  solid part, possibly in a **compression jig**.
  - Candidate processes to survey: diffusion bonding, furnace brazing, resistance or laser welding, forge welding.
  - Each must pass the byproduct closure rule (D-mfr-9). Fluxes are suspect (fluoride brazing fluxes in particular).
    Fluxless routes (vacuum or inert atmosphere, diffusion bonding) are preferred.
- **Jigs are auto-generated** like the nut jigs: a printed or cut jig for folding and for compression, as optional tool
  steps generated from the part (same rule as the nut-jig rule).
- **Research:** `METAL_FOLD_AND_MERGE_SURVEY.md`.
- **D-plw-12 (RULED 2026-12-10): every fold step has both a hand route and a machine route.** Dustin: "It should be
  possible for bending to be done by hand with a jig as well as by a machine with a jig, so that progressive improvement
  of workspace is possible and so it is also possible to do work with a minimalistic workshop".
  - Each fold step carries two implementations that share the same fold-line design:
    - (a) **by hand with a jig:** a printed or cut bending jig with a hand lever or bending bar, so the right angle and
      position come from the jig, not from operator skill;
    - (b) **by machine with a jig:** an automated folder or bending bar driven by the same jig geometry.
  - **Fold-line patterns are chosen so the hand route is feasible.** The fold force must stay within hand or lever range.
    That is a design limit per metal × thickness, stated alongside the machine-only limit.
  - **Progressive workshop:** a minimal workshop runs the hand routes, and adding machines upgrades steps one at a time
    without redesigning the part. The same applies to the merge step: a hand-tightened compression jig first, an
    automated press or furnace later, wherever the process allows.
- **Survey done (2026-12-10):** `METAL_FOLD_AND_MERGE_SURVEY.md`.
  - The Industrial Origami family has lapsed (two fee-lapsed patents to recheck once at USPTO).
  - 6061 folds in O / T4 and is aged afterwards.
  - Hand-fold limits at a 0.5 m lever: about 1.5 mm stainless to 2.8 mm 6061-O, and roughly double with 30 % bridges.
  - Diffusion bonding is the best fit for the byproduct rule. Fluoride fluxes (NOCOLOK) fail it.
  - No open vacuum hot press exists.
  - Open for Dustin:
    - routes per metal family;
    - a flowing-gas retort first;
    - our own hand brake jig.
- **D-plw-13 (RULED 2026-12-10): fold-line geometry uses only the EXPIRED (full-term) patents.** Dustin: "use the
  expired ones only".
  - **Allowed:** the 2000-priority Durney / Industrial Origami family, expired 2020–2021 per Google Patents status
    (US 6,481,259; 6,877,349; 7,032,426; 7,152,449; 7,152,450; 7,263,869; 7,374,810; 8,505,258), plus plain slot or
    perforation rows, which are prior art.
  - **Not used:**
    - US 8,377,566 and US 8,438,893, which lapsed only for unpaid fees and could in theory be revived;
    - Stilfold's curved-fold patents, which are live.
  - Before commercial use, check once at USPTO that the allowed patents' status is still "expired".
  - Every fold-pattern row cites the patent or prior-art basis it is drawn from.
- **D-plw-14 (RULED 2026-12-10): we design our own fold and compression jigs, generated the same way as the existing
  jigs.** Dustin: "we should design our own we already have defined autogeneratable jigs for other purposes as math
  definitions we should continue to build on the existing way we do that".
  - The survey's CadQuery suggestion is **not** taken. The pattern to extend is `mech/custom/assembly_jigs.py` (T-nut
    combs, through-hole pins, saddles):
    - geometry as **MathShape primitive + csg rows**, built by the existing FreeCAD interpreter;
    - every dimension a **stated knob** (a `JIG`-style dict with a basis), or read from the part rows;
    - **one design per hash**, so identical folds share a jig;
    - the jig added as a temporary **tool body** (`role='tool'`) in the assembly model, with its own jig steps;
    - a **strategy REGISTRY** entry per jig form, carrying its datums, proof checklist, the physics it does and does
      not cover, and its generator (None until built). Selection records each strategy tried and its verdict.
  - **New jig forms to add** (proposed ids):
    - `fold-clamp-leaf`: a clamp bar on the fold line plus a hinged leaf with an angle stop, generated from the sheet's
      fold-line rows. The **hand variant** has a lever arm. The **machine variant** is the same jig with a motor mount
      and an angle-sensor datum (D-plw-12).
    - `merge-compression`: a frame plus a pressure regulator (spring or crushable shim; thermal expansion alone
      overshoots about 100×), with stop-off faces. Frame materials are ruled molybdenum-free: Si3N4 / SiC in
      compression, or graphite in inert gas.
  - **Proofs:**
    - fold path free of interference;
    - the fold angle stop matches the design angle plus springback;
    - hand force within the D-plw-12 hand limit;
    - jig withdrawal after folding;
    - for compression: the regulated pressure window per merge process.
  - **The fold physics are math-model rows** (part-math-models rule): EquationDefinition rows for bend force,
    springback and minimum radius, reused by the jig generator and the hand-limit check. No inline formulas.
- **D-plw-15 (direction 2026-12-10): modular joined sheet structures, and dedicated modules for material origami and jig
  generation.** Dustin: "I will want to potentially separate out generic material-origami and jig generation for
  specific purposes into their own dedicated modules that have more robust and specific data structures".
  - The aim is arbitrarily large shapes from cut-and-folded units joined by fold-formed joints (tab locks, seams,
    clinches).
  - **Proposed** module split (to rule after the research):
    - (a) a generic **material-origami** module: fold lines, fold patterns, units, joints, for sheet metal and plywood;
    - (b) a **jig-generation** module: generic generators and proofs, with purpose-specific jig families.
    - `mech/custom/assembly_jigs.py` is not moved until the new module is tested (keep-old-code rule).
  - **Research:** `MODULAR_SHEET_JOINING_SURVEY.md`.
- **Correction to D-plw-13 (2026-12-10), from `MODULAR_SHEET_JOINING_SURVEY.md`:**
  - Of the 8 "allowed" Durney patents, only **US 6,481,259** shows "Expired – Lifetime" on Google Patents. The other seven
    show "Expired – Fee Related", even though their anticipated full-term dates (2020–2021) have passed.
  - Under the strict rule (cited, fully lapsed, cannot be reopened), only US 6,481,259 plus plain slot rows qualify
    **until D-msj-1 is ruled.**
  - **D-msj-1 (proposed):** count a patent as fully lapsed once its anticipated full-term date has passed, whatever the
    lapse reason. Our reasoning (not a legal opinion): revival can only restore a patent up to its term end. One USPTO
    check per patent is needed.
- **D-msj-1..7 RULED 2026-12-10** (Dustin: "yes go with recommendations"; see `MODULAR_SHEET_JOINING_SURVEY.md` §5):
  - **D-msj-1:** a patent counts as fully lapsed once its anticipated full-term date has passed. This restores the
    seven fee-related Durney patents under D-plw-13, plus US 8,377,566 and US 7,640,775. A one-time USPTO check is
    still required.
  - **D-msj-2:** fold-formed joints come first.
  - **D-msj-3:** joints must be at least 2× the member demand; stretch-dominated layouts are preferred.
  - **D-msj-4:** self-location, with an error budget and a closure member.
  - **D-msj-5:** the §X exclusions stand.
  - **D-msj-6:** the module split into `material_origami` and `jig_generation`, with FOLD as the interchange format.
  - **D-msj-7:** open hand-cranked seam former and clinch jig, after the first joint tests.
