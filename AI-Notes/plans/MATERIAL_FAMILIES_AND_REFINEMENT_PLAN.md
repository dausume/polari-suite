# Material families, material relations and refinement process families (arc `mfr`)

Dustin, 2026-12-10:

> "we should specify relations between materials, and we should have definitions for specific processes that define more
> specific materials within more generic material forms like how Aluminum (or really Aluminum-dominant material) would be
> the more generic material, and then certain standard-meeting forms of materials like those that meet certain
> structural or food safety standards might be other material definitions related to it as children, and then specific
> process-refinement objects with exact machines and/or generic refinement physics processes leading to a family of
> specific refinement processes"

Status: D-mfr-1..8 **ruled 2026-12-10** (Dustin: "yes to all", with D-mfr-3 changed to sole-precursor children and D-mfr-2 changed to class first). Build starts at mfr-1.

Related plans:
- `OPEN_ROUTES_LOCALIZABILITY_PLAN.md`: the scorecard, D-orl-24..31, feedstock routes per locality (§2.10).
- `MATERIAL_USE_STANDARDS_PLAN.md`: arc msd, the standard editions and requirements.
- `MATERIALS_UNIFICATION_PLAN.md`: one core material with section, value and constituent sub-objects.

---

## 0. What exists (survey 2026-12-10)

| piece | where | state |
|---|---|---|
| core materials | `MaterialsScienceMaterial` (181 live) | **flat**. No parent link: `aluminium`, `aluminium-6061-t6`, `aluminium-6063`, `aluminium-diecast` and `aluminium-a390` are siblings. `reference_material_name` is a loose family hint used by 2 rows (geopolymer-waterproof → geopolymer, ceramic-glazed → alumina-ceramic) |
| material states | `MaterialSection.condition` (temper, printed-XY, process@cure, porous …) | a condition is a *state of one material*, not a new material |
| constituents | `MaterialConstituent` (constituent_name, role, fractions); `composition` section with `massFraction` per element (msd-0) | the composition data exists; there is no family rule built on it |
| forms you buy | `MaterialFeedstock` `<material>@<form>[-spec]` (29) | e.g. `pom@rod-food-contact` already carries a *standard* in its spec |
| standards | `material_standards` (14 standards, 8 requirements, contexts, assignments) | checks a material against requirements; does not define standard-meeting materials |
| refining | `sifet` `RefinementStep` (11) + `RefinementRoute` (3) | **silicon only**. Each step has typed chemistry, inputs and outputs, temperature, pressure, energy, model_kind, openness and `equipment_class` (text) |
| generic processes | `pspp` `MaterialProcessDefinition` (59) | shaping and transformation (grinding, sintering, casting, cure …), with an energy-deposition model and an input-constraint schema |
| routes as text | Codex's localizable-routes catalogue (8 families × raw / recycled / commercial) | one-line outlines; Codex owns the files, so reference them and do not edit |
| biological routes | `BiomineSystemDefinition` (15) and `BioextractionAgent` (14) | not linked to core materials |
| machines | `ManufacturingCapability`, `ToolAccess` (mech), `EngineeredItem` (648) | no process links to them |

---

## 1. Material families and relations

### 1.1 The family tree (one parent per material)

Proposed:
- add an additive field `parent_ref` on `MaterialsScienceMaterial`;
- add `defining_rule_json`: what makes a row a member of its parent.

A child is a **narrower definition** of its parent:

```
aluminium-dominant            (family root: Al is the largest mass fraction; rule {"dominant": "Al"})
├─ aluminium                  (commercially pure, >= 99 % Al: 1xxx series)
│   └─ aluminium-conductor    (EC grade, conductivity floor)
├─ aluminium-wrought-6xxx     (Mg + Si alloyed, AA designation window)
│   ├─ aluminium-6061 ─ aluminium-6061-t6   (child: sole precursor 6061 + heat treatment, D-mfr-3)
│   ├─ aluminium-6063
│   └─ aluminium-6060, aluminium-6105
├─ aluminium-cast             (diecast, A390: Si-rich casting alloys)
│   └─ aluminium-a390
└─ aluminium-food-contact-*   (standard-meeting children; see 1.2)

iron-dominant
├─ carbon-steel ─ steel-s235, steel-s355, steel-sphc, tool-steel …
├─ stainless-steel (>= 10.5 % Cr) ─ stainless-304, -316 ─ -316l, -420, -430, -440c
├─ electrical-steel
└─ iron-aluminide (Fe3Al: Fe still dominant)
```

**Family roots** are materials defined only by a rule: "X-dominant", meaning element X has the largest mass fraction, derived from composition. The membership check is computed: a child's composition windows must lie inside its parent's. A child that breaks its parent's rule is a finding, not a silent pass.

**Inheritance** (proposed, read-time only): `material_view` falls back to the parent's values when a child holds none. Every inherited value is marked `inherited-from:<parent>`. It grades provisional, because the parent's range is wider. Nothing is copied into the child.

### 1.2 Standard-meeting children

A **standard-meeting material** is a child defined by a requirement set it must meet. Examples:
- `stainless-304-nsf51`;
- `pom-food-contact-177.2470`;
- `aluminium-6061-astm-b221`.

Proposed fields on the child:
- `meets_json`: the `MaterialUseRequirement` names, and so the editions and years, that define it.
- The membership check reuses `material_standards.check_material`. The child is valid only when every listed requirement gives `meets`; anything else is shown as the verdict.

**Child or feedstock?** It is a **child material** when the standard narrows *composition or properties*, such as a food-contact resin grade or a structural grade with strength floors. It is a **feedstock spec** when only the *supply paperwork* differs: the same material sold with a declaration. Today `pom@rod-food-contact` is the second kind, and it stays a feedstock, with the declaration as `MaterialUseEvidence`.

### 1.3 Other relations: `MaterialRelation` rows (a graph, not the tree)

| kind | meaning | example |
|---|---|---|
| `refines-to` | a process family turns A into B (the process row is named) | alumina → aluminium (carbothermic / Hall–Héroult) |
| `recycles-to` | the end-of-life stream of A is a feedstock for B | aluminium-6061 scrap → aluminium-cast (remelt raises Si / Fe) |
| `substitutes-for` | B can replace A in a named role, with conditions | stainless-304 for stainless-316 (no Mo, D-orl-30) |
| `by-product-of` | B leaves a source or process that is run for A (D-orl-31) | molybdenite ← copper porphyry |
| `constituent-of` | already `MaterialConstituent`; not duplicated | |
| `downgrades-to` | the processing limit: a remelt of A yields B, not A | stainless-316l remelt → stainless-316 (carbon pickup) |

Each relation row carries:
- `basis` and `source`;
- `conditions_json`;
- `decision_ref` where a ruling made it.

---

## 2. Refinement process families (three levels)

```
RefinementPhysics          generic physics / chemistry, no materials named
  e.g. carbothermic-reduction, molten-salt-electrolysis, aqueous-leaching, remelting, directional-solidification,
       vacuum-distillation, CO-disproportionation, calcination, biomining (abstract, D-mfr-8)
   └─ RefinementProcess    the physics applied to named inputs → named outputs (the FAMILY member)
        e.g. carbothermic-reduction:quartz→mg-si, carbothermic-reduction:alumina→aluminium (two-stage),
             carbothermic-reduction:alumina→aluminium (vacuum), molten-salt-electrolysis:alumina→aluminium
             (Hall–Héroult), remelting:aluminium-scrap→aluminium-cast, CO-disproportionation:co→cnt (Fe catalyst)
        └─ RefinementImplementation   an exact machine or method doing it
             e.g. "20 kW induction furnace + graphite crucible" (an EngineeredItem / ManufacturingCapability),
                  "OSE arc furnace (research)", "commercial Hall–Héroult cell (buy the metal)"; no biomining implementations yet (D-mfr-8)
```

| level | carries |
|---|---|
| **RefinementPhysics** | the reaction or physical law (equation refs to `EquationDefinition`); the model kind (thermodynamic equilibrium, Scheil, first-order removal …); its *typical* temperature and pressure window; the engine refs that can simulate it |
| **RefinementProcess** | the physics ref; inputs, each `{material/feedstock, role: feed / reagent / catalyst / energy-carrier}`; outputs, each `{material, role: product / by-product / waste, grade}`; temperature, pressure and energy per kg (cited or prior); reagents; hazards; maturity (`concept` … `production`); openness; the **output grade it can reach** (e.g. a remelt cannot reach 316L carbon → `downgrades-to`) |
| **RefinementImplementation** | the process ref; the machine (`EngineeredItem` / `ManufacturingCapability` ref) or "commercial service"; capacity and batch size; measured parameters where held; licence / openness of the machine design (orl-5 tool openness); which **microfactory level** it needs |

A **route** stays an ordered chain of `RefinementProcess` rows from a source to a material, with origin raw / recycled / commercial. It generalises `RefinementRoute`, which lists step names. Each route's outputs keep the product / by-product roles (D-orl-31). The localizability scorecard then reads, from the processes on a route:
- the pending terms `route-origins`, `local-makeability` and `tool-openness`;
- the proposed terms for temperature tier, reagents and energy.

### 2.1 Porting what exists

- **Silicon:** each `sifet` `RefinementStep` becomes a `RefinementProcess` under a physics row. For example, `carbothermic-reduction` → physics `carbothermic-reduction` + process `…:quartz→mg-si`. `equipment_class` becomes a first `RefinementImplementation`. The sifet rows stay until parity is shown (keep-old-code rule).
- **Localizable-routes catalogue:** each outline becomes a route whose process rows are `concept` / uncited. It refers to Codex's catalogue entries by id; Codex's files are not edited.
- **Gear notes, the aluminium routes (§2.9) and CO → CNT:** become processes. Every figure is marked "to cite".
- **Biomining (D-mfr-8, RULED 2026-12-10):** biomining stays **abstract for now**. It is a refinement route/process kind for certain materials, at the physics and process level:
  - a physics row `biomining`, with no sub-mechanisms split out yet;
  - processes such as `biomining:<source>→<material>`, with maturity `concept`.
  Where a `BiomineSystemDefinition` already exists for a material, the process **references it as is** as its implementation (a plain ref, no new modelling). No time goes into working biomining out further for now; deeper machine-level detail comes later. Dustin: "If we have existing systems to reference we can just do that I am saying do not spin time on it trying to work it out further for now". Dustin: "biomining remains abstract as a route for refining certain materials as a process for now" and "we do eventually want machine level implementations i was just saying we do not want to immediately go to that level of detail right now".

---

## 3. Slices (proposed)

| slice | content |
|---|---|
| mfr-1 | `parent_ref` + `defining_rule_json` on the core material; dominance rule from composition; family roots (`aluminium-dominant`, `iron-dominant`, `copper-dominant`, `silicon-dominant` …); parent links for the existing 181 rows where clear; membership check (child windows inside parent); read-time inheritance marked `inherited-from` |
| mfr-2 | `MaterialRelation` rows + the six kinds; the first relations from this week's notes (316l → 316 downgrade, 304 for 316 substitute, Mo by-products) |
| mfr-3 | standard-meeting children: `meets_json` checked through material_standards; first rows: `pom-food-contact-177.2470`, `stainless-304-nsf51` |
| mfr-4 | `RefinementPhysics` / `RefinementProcess` / `RefinementImplementation`; silicon ported with parity against sifet |
| mfr-5 | routes as process chains; the catalogue, aluminium and CNT routes ported; product / by-product outputs |
| mfr-6 | the scorecard reads routes: route-origins, temperature tier, reagents, energy, tool openness from the implementations |

## 3a. Built: mfr-1 (2026-12-10, uncommitted)

- **`MaterialLineage` rows** (`materialsScience/material_families.py`), one per material: parent, material class, defining rule, and `via_process` for sole-precursor children.
  - This is a row rather than a field on the core material because the existing core rows are seeded insert-only, so a new field would never reach the live rows.
- **Family rows (`material_kind='family'`):**
  - metal families: aluminium-metal (with wrought-6xxx and cast-alloy under it), iron-metal, copper-metal (with brass-family), and the zinc, nickel, lead and tungsten families;
  - silicon-semimetal;
  - oxide ceramics: aluminium-oxide-ceramic, iron-oxide-ceramic (with ferrite-family), silicon-oxide;
  - silicate-glass;
  - polymer families: polyamide, polylactide, thermoplastic-polyurethane, polyethylene.
- **New designation rows** `aluminium-6061` and `aluminium-6105` are the sole precursors of the existing T6 and T5 rows (D-mfr-3).
- **About 85 lineage rows**; everything else is reported as unplaced:
  - not yet placed: magnets, platings, waxes, woods, composites, clays and most polymers;
  - the brass family root is `brass-family`, because `brass` is already an alias of brass-leaded.
- **Check** (`material-family-check`):
  - the parent exists, there is no cycle, and the class matches the parent's;
  - the dominant element is computed from composition;
  - designation minimums hold (stainless Cr ≥ 10.5 %);
  - the child's composition windows sit inside the parent's;
  - sole-precursor children name their process.
  What cannot be checked is listed as `unchecked`.
- **Inheritance** (`material-family-value`, `value_inherited`): the material's own value, else the nearest ancestor's, marked `inherited_from` and provisional. Existing `material_view.value` callers are **not switched yet**.
- **Read-only analyses:** `material-family-tree`, `material-family-check`, `material-family-value`.
- **Selftest** `materialsScience.selftest_material_families`: 20/20.
- **Known alias overlap:** `aluminium-6061-t6` carries the aliases `aluminum-6061` / `al_6061`, which name the untempered alloy. Left as is; the aliases may be worth moving to `aluminium-6061` (D-mfr-9, open).

## 3b. Built: mfr-2, mfr-3, mfr-4 (2026-12-11, uncommitted)

- **mfr-2 `MaterialRelation`** (`materialsScience/material_relations.py`): kinds refines-to, recycles-to,
  substitutes-for, by-product-of, downgrades-to; `constituent-of` is refused with a pointer to MaterialConstituent.
  - Endpoints are typed material / feedstock / source. A source (ore body) has no table yet, so it reads `unchecked`.
    Molybdenite stays a source (D-orl-31).
  - Process kinds must name their process. Substitutions need a role, by-products the main products.
  - A temper's refines-to must name the same process as its lineage row (D-mfr-3).
  - Rows may carry a `warning`, which every check shows.
  - 10 seeded relations, including: 316L → 316 downgrade; 304 for 316 (D-orl-30); molybdenite by-product of copper
    porphyry; the two tempers; alumina → aluminium and silica → silicon; three scrap streams.
  - Analyses `material-relations`, `material-relation-check`. Selftest `selftest_material_relations` 27/27.
- **mfr-3 standard-meeting children** (lineage rule `{"meets": [requirement names]}`):
  - `material-family-check` judges each requirement through material_standards. It uses the child's own value, else
    the parent's, marked `via_parent` (sound because the child's windows lie inside the parent's).
  - Status is `valid` only when every requirement gives meets; otherwise `fails` or `not-yet-shown`.
  - Rows: `stainless-304-nsf51` (valid: Cr 18–20 % from 304) and `pom-food-contact-177.2470` (needs-evidence until a
    supplier declaration is held). New family `acetal-family` with `pom` under it.
  - The bought rod / pellet stay feedstock specs (D-mfr-5). Selftest `selftest_material_families` 24/24.
- **mfr-4 `RefinementPhysics` / `RefinementProcess` / `RefinementImplementation`**
  (`materialsScience/refinement_processes.py`):
  - **14 physics rows**, biomining abstract (D-mfr-8).
  - **Silicon port:** all 11 sifet steps, built from sifet's own seed list. Parity: identical numbers, models and
    citations, and sifet's `apply_step` gives the same impurity output. The sifet rows stay.
  - **Byproduct closure (D-mfr-9)** per output: treatment + fate gives closed / undeclared / fails /
    fails-accepted-with-warning. The ported silicon steps read `undeclared`; sifet never held closure, and none is
    invented.
  - **Aluminium and CNT processes:**
    - carbothermic alumina (concept; CO closed by feeding CNT growth);
    - Hall–Héroult: commercial-only, fails closure, kept with the D-ose-3 warning;
    - scrap remelt (dross undeclared);
    - CO → CNT.
  - **Implementations:** sifet equipment classes; "buy primary aluminium"; isle's OSE rows by name
    (`ose-aluminum-extractor` with the warning, `ose-induction-furnace` → remelt, `ose-welder-arc-furnace` →
    carbothermic as a research link).
  - Analyses `refinement-family`, `refinement-check`. Selftest `selftest_refinement_processes` 26/26.
- **Next:** mfr-5 (MaterialRoute.steps_json → process chains) and mfr-6 (scorecard reads routes).

## 3c. Built: mfr-5 (2026-12-11, uncommitted)

- **All 24 catalogue routes are step chains** (`MaterialRoute.steps_json`, `materialsScience/route_chains_seed.py`).
  A step is `{stage, text, process?, alternatives?, optional?, feedstock?}`:
  - `stage` is one of sort / reuse / refine / buy / fabricate / qualify;
  - only refine steps name a `RefinementProcess`. Shaping and testing (rolling, drawing, machining, coupons) stay
    text: they belong to the part, not to refinement;
  - Codex's outline text is unchanged; the steps are added structure.
  - Instances seeded before mfr-5 hold `'[]'`; the route rows converge `steps_json` (`_converge`).
- **10 new generic physics rows:**
  - oxidative-refining, melt-alloying;
  - beneficiation;
  - solid-state-reaction, sintering, calcination;
  - alkali-activation, alkaline-digestion;
  - metal-leaching, aqueous-electrolysis.
- **17 new process rows** for iron, electrical steel, the magnetite concentrate, MnZn / NiZn ferrite, fired ceramic,
  metakaolin and geopolymer, Bayer alumina, and the copper oxide-ore and scrap chains.
  - All are `concept`, source "to cite" (§2.1), even where the technique is an old industrial one.
  - No temperature or energy figure is entered, so 0 = unknown.
  - By-products are listed with no fate (red mud, slag, tailings, anode slimes), so closure reads `undeclared`. The
    one exception is dehydroxylation water (breaks down).
- **Chain check** (`materialsScience/route_chains.py`, analysis `material-route-chain`, solution
  `material-route-run-chain`, read-only):
  - **Links:** each refine step must take an earlier product or bought feedstock, or feed a later step; otherwise it
    is a chain break. A feedstock counts as its core material. A link that rests only on equal free text is listed
    unchecked.
  - **Final product:** the last non-optional refine step's product must sit under the candidate's `family_ref`. Not
    yet placed in the tree, or a candidate with no family → unchecked.
  - **Roll-up for mfr-6:**
    - weakest maturity;
    - known maximum temperature, with the steps where it is unknown;
    - energy summed only when every step is cited, else "unknown (uncited: …)";
    - worst closure;
    - every by-product with its verdict;
    - implementations and licences per process;
    - warnings, including those of alternatives (Hall–Héroult → D-ose-3).
- **Results:** 24 routes, 0 findings.
  - 7 routes have no refine step: they only buy or reuse.
  - Aluminium raw: Bayer → carbothermic, with Hall–Héroult as an alternative carrying the D-ose-3 warning. Energy is
    unknown, and closure is undeclared because of red mud.
  - Electrical steel raw: the mfr-4 quartz → MG-Si step feeds the alloy step.
- **Gaps left open, named in the rows:**
  - sulfide copper (smelting chain);
  - MnZn / NiZn oxide purification;
  - a local alkali-activator route;
  - the families of fired ceramic and geopolymer.
- **Selftests:**
  - `selftest_route_chains` 40/40.
  - Shared world `selftest_world` (the boot's seed lists). `selftest_refinement_processes` now uses it (26/26).
  - `selftest_material_routes` 11/11 and `selftest_localizable_routes` OK.

## 3d. Built: mfr-6 (2026-12-11, uncommitted)

- **The scorecard reads the routes** (`materialsScience/scorecard_route_terms.py`, called from
  `material_scorecard`). `route-origins` and `tool-openness` leave `PENDING_TERMS`; `local-makeability` and
  `end-of-life` stay pending.
- **What counts as a route:**
  - **Direct:** the route's last refine step, or one of its alternatives, makes the material. Intermediates do not
    count, so carbon steel on the way to electrical steel is not a carbon-steel route.
  - **Family:** a buy or reuse route with no refine step, whose candidate's family holds the material. Kept apart and
    never counted as direct.
- **The three terms:**
  - **`route-origins`:** direct and family origins per raw / recycled / commercial-feedstock. Status is held,
    family-only or missing.
  - **`tool-openness`:** each process's implementations (machine kind, licence, warning), plus the processes with
    none. Listed, not scored: the orl-5 openness score is not ruled.
  - **`process-conditions`:** the proposed terms. Per direct route: maturity, known temperature, energy, reagents,
    closure and warnings. Shown, not scored: no temperature tier or energy band is ruled.
- **The score is unchanged:** element terms still set it, and every card stays provisional. `scorecards` lists the
  direct origins per material.
- **Examples:**
  - Carbon steel: raw and recycled direct; the bought bar at family level only.
  - Aluminium: raw direct. Tool openness is partial because the Bayer step has no implementation. Energy unknown;
    the Hall–Héroult warning is carried.
  - Stainless steel: family-only.
- **Selftest:** `selftest_localizability_scorecard` 26/26 (9 new checks).
- **To rule next:** temperature-tier and energy bands, and the orl-5 openness score, before the route terms can carry
  a score.

## 4. Decisions to rule (proposed)

- **D-mfr-1 (2026-12-10, RULED yes) Tree shape:** one parent per material (a tree) plus `MaterialRelation` rows for everything else. Recommended: yes. Multi-parent families get confusing (a 6061 is both "wrought" and "Mg-Si"); the second axis becomes a tag or a relation.
- **D-mfr-2 (2026-12-10, RULED yes, class first) Family root rule:** roots split by **material class first** (metal / oxide ceramic / non-oxide ceramic / polymer / glass / composite / natural), then by the dominant element within the class. So alumina sits under `aluminium-oxide-ceramic`, not `aluminium-metal`, even though Al is 53 % of its mass. Original proposal: "X-dominant" = the largest mass fraction is X. Recommended: yes. Alternative: a fixed threshold (≥ 50 %), which fails for some multi-component alloys.
- **D-mfr-3 (2026-12-10, RULED): tempers and treatments are children of their sole precursor.** Dustin: "T6 would have the original 6061 as the parent in that case since it is purely refined from 6061 and that is the sole precursor". The rule:
  - A material made from exactly one precursor material by a process that keeps its composition (heat treatment, temper, cold work, annealing) is a **child** of that precursor: `aluminium-6061` → `aluminium-6061-t6`. A `refines-to` relation names the process (solution treat + artificial age).
  - A process that changes the chemistry (alumina → aluminium, quartz → silicon) is a `refines-to` **relation** only, never a parent link.
  - `MaterialSection.condition` stays for measurement states that are not separate materials (printed-XY / printed-Z, porous, test temperature).
- **D-mfr-4 (2026-12-10, RULED yes) Inheritance:** read-time fallback, marked and graded provisional, never copied. Recommended: yes.
- **D-mfr-5 (2026-12-10, RULED yes) Standard-meeting child vs feedstock spec:** child when the standard narrows composition or properties; feedstock spec + evidence when only the paperwork differs. Recommended: yes.
- **D-mfr-6 (2026-12-10, RULED yes) Where the process classes live:** `materialsScience` core (new), with sifet kept until parity. Alternative: generalise sifet's classes in place. Recommended: core, because refinement serves every material.
- **D-mfr-7 (2026-12-10, RULED yes) How the generic physics level relates to pspp `MaterialProcessDefinition`:** keep them separate, because pspp covers shaping and transformation of a material state while refinement changes *which material* you have. A `RefinementPhysics` may name a pspp process it shares physics with. Recommended: yes.
- **D-mfr-8 (2026-12-10, RULED):** biomining is an abstract refinement route/process for certain materials for now (physics + process rows). Existing BiomineSystemDefinition rows are referenced as-is where they match. No further biomining work for now; machine-level detail comes later.
- **D-mfr-9 (2026-12-10, RULED, from D-bpc-8): byproduct closure for every refinement process.** Each `RefinementProcess`
  output with role `by-product` or `waste` (and every emission) declares two things:
  - (a) the treatment that breaks it down to a non-harmful state;
  - (b) its environmental fate if it leaks (breaks down naturally / non-harmful / persistent).
  A process whose byproduct fails both cannot be qualified. Its limits are process limits (temperature, time,
  feedstock, recipe) that keep that byproduct from forming, never an "acceptable emission" amount. Dustin: "we want
  to ensure we are only ever creating byproducts if we are capable of breaking them back down to a non-harmful state
  and/or in the case where leaks occur the environment is still capable of breaking it down or it is non harmful".
