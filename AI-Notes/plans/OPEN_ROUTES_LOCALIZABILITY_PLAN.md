# OPEN ROUTES AND LOCALIZABILITY — plan (arc `orl`)

**Status 2026-12-04: PLAN ONLY, nothing built. Decisions D-orl-1..13 await Dustin. Revised the same day with his
second message: separate material / part / tool chains (§2.1b), buy-origin tiers (§2.1), raw vs recycled as separate
routes plus open / mixed / closed per route (§2.2), and the end-of-life eco rule (§2.1c).**

Written from Dustin's notebook pages (photographed 2026-12-04, transcribed in Appendix A) and his request of the same day:

> "We are going to want to start towards being capable of defining the capabilities for refining materials and parts
> in terms of sanding them down to particular tolerances and refining them from other sources, and tie them to specific
> open source and/or affordable closed source machines. Being able to score the open-source and eco-friendly terms of a
> given product, by assessing which segments of it are open source, what open source routes exist machine wise for
> making the materials and parts, and being able to establish if localizable, easy-to-access-online, and open-source,
> apply to a particular material. [...] We are also going to want to cite the amount of open source tools and be able
> to track that. And different ways of developing open source tools, like although a pure open source method may exist
> it may be unrealistic and a mixed commercial and open source route may be more viable short term."

Second message, same day:

> "we should be differing between material, part, and tool supply chains. We will also want to differ between what is
> locally bought, bought from within your own country and certified from your own country, and what is just bought from
> online. We also want to differ between refining from raw materials and refining through recycling. Recycling and Raw
> material manufacturing routes should be different routes. We should also account for if materials are recyclable
> after being created, and account for if materials can be decomposed after creation if they cannot be recycled. Only
> if they are either recyclable or decomposable can they be considered eco-friendly. And we should differentiate on
> whether that route is open source or closed source as well"

His examples: the **OSE (Open Source Ecology) steel induction furnace** as the open route to low-carbon steel, and a
**ball-bearing manufacturing design** as the open route to bearing balls.

---

## Progress

| slice | state (2026-12-04) |
|---|---|
| orl-feed (D-orl-16) | **built 2026-12-08, uncommitted, registered** (Dustin: "go ahead on building that out first"). `materialsScience/material_feedstocks.py` (MaterialFeedstock: `<material>@<form>`, closed FEEDSTOCK_FORMS, aliases_json = the names modules use, each stated in `source`; `feedstock_problems`), `material_feedstocks_seed.py` (14 rows: pla@filament, 4 wax feedstocks, 5 powders, copper@magnet-wire, + silicon@wafer / aluminium@foil / borosilicate-glass@sheet as Dustin's ruling; phosphate-glass sheets PENDING until a core row exists; NiZn powder NOT aliased to the MnZn price), `material_view.feedstocks()` / `feedstock()` (additive), `selftest_material_feedstocks` 11/11. polariServer: import + defClassList + seed pair. Engineered items: feedstock items (level `feedstock`, parent = material item) + rules; material items reach prices / components / motor parts through feedstock aliases (eit selftest 32/32). Dry run on live rows: PLA now priced (Prusament via pla@filament), copper reaches its 4 magnet-wire prices, 2 components, the coil motor parts; materials priced 15 -> 17; 6 of 14 feedstocks priced. Next: D-orl-17/20 feedstock routes with machines per step. |
| orl-0 | **built, uncommitted, NOT registered.** `materialsScience/material_notes.py` (row + `note_problems`), `material_notes_seed.py` (4 seeded notes on `electrical-steel` and `iron`; 3 pending until `low-carbon-steel` / `peo-ceramic-composite` exist), `material_view.notes()` (additive), `selftest_material_notes.py` 25/25; `selftest_material_model` still 13/13. Owed: three additive lines in `polariApiServer/polariServer.py` (import, defClassList, seed pair `('MaterialNote', MaterialNote, SEED_MATERIAL_NOTES)`), which wait for Codex because that file has uncommitted edits; then the notes table on the material page; migration of old `notes` strings. |

Collaboration: local Codex (same machine, same `~/mech-app/framework` checkout) briefed via
`~/collab/codex-inbox/2026-12-04-claude-econ-material-notes-and-data-model.txt`; reply expected in `~/collab/codex-outbox/`.
Codex owns the solenoid actuator (motors / magnetics engines / mech belt + motion); Claude owns materialsScience notes.

## 0. What this plan answers

For any product, part or material, Polari should be able to say:

1. **How can it be made?** Every route: make (which processes, on which machines), refine (sand, grind, lap, heat-treat
   to a stated tolerance or condition), or buy. Routes recurse: the machine has its own route, and so does the
   material it consumes.
2. **How open is each piece?** For every element of every route (the part design, the material, each machine, each
   process document), whether it is open source under an approved licence, how complete its files are, and how mature
   it is.
3. **How localizable is it?** Whether it can be made with tools the user can reach (owned, makerspace, self-made), where
   it can be bought (local / domestic-certified / domestic / online), and whether the inputs are common. Material,
   part and tool supply chains are reported separately.
4. **Is it eco-friendly?** Only if it is recyclable after it is made, or, failing that, decomposable. Raw-material and
   recycling routes are separate routes, each open, mixed or closed.
4. **How many open-source tools do we have, and how is that changing?** Counted per user profile and per product, kept
   as dated snapshots.
5. **Which route is realistic now, and what is the path to a more open one?** A pure open route may exist but be
   research-grade. A mixed commercial + open route may be the right choice for now. The plan shows both side by side,
   and ranks which closed element to replace next for the most gain.

The answer is never one opaque number. It is a **profile** (shares of each class, by count, mass and cost), plus the
**weakest link** (the single closed or unreachable element that gates the route), plus an optional weighted score whose
weights are a row the user can edit.

---

## 1. What already exists (anchors; do not duplicate)

| need | existing row / engine | where | gap |
|---|---|---|---|
| A tool's limits (materials, dimensions, scales, tolerances, rate) | `ManufacturingCapability` + `ManufacturingLimit` | `mech/objects/manufacturing/` (DATA_MODEL_ALIGNMENT §1a) | no **material-transforming** kind (melt, alloy, refine); post-process **effects** (tolerance in → tolerance out) specified in §1a but not yet a field set |
| Who can use a tool | `ToolAccess` + `AccessProfile`, scenarios now / after sign-offs / after making tools / after buying / once built | `mech/objects/access/`, samples in `shopprofiles` | none for this plan; reused as the **local** test |
| Can our tools make this part | `part_feasibility`, `profile_feasibility` | `mech/custom/` | reports feasibility only, not openness |
| A route = ordered operations | `RoutingDefinition` / `RoutingOperation` (ruled 2026-11-05, R-1..R-3) | `composition/objects/routing/` | `variant_ref` names a part variant only; a **material** cannot be a route output. The layered stator already runs its routing **per layer** (`per_unit='layer'`), which is the laminated-core case below |
| Supplier openness flags | `SupplySourceProfile` (`is_open_source`, `is_commercial`, `is_local`, `is_polari`, `is_eco_friendly`, availability) | `supplychain/objects/sourcing/` | flags are booleans on a **supplier**, not graded, not on machines or designs |
| Ranking sources by openness | `SourcePreferencePolicy` `polari-preference-ladder-v1` (Dustin 2026-07-28: polari open local > polari open > open eco > local closed > commercial) | `supplychain/sourcing_seed.py` | ranks one source; does not roll up over a route tree |
| Material from inputs (formulas, yields, costs) | `ProductFormula`, `ProductInputRequirement`, `formula_analysis` (cascaded cost) | `supplychain` | material routes exist as **formulas**, not tied to machines |
| Licence findings on a source file | `DimensionSource` (SPDX, licence URL, publisher's words, verification method), `MeshAssetSource` | `mech/objects/catalog/`, `meshassets` | file-level, not machine/design-level |
| Older open-source sourcing model | `OpenSourceLocalSourcing` (project URL, licence, docs quality, build difficulty/cost, skills) | `materials_science/objects/materialSourcing/` | older module, free-text fields; keep, link by name (no removal without tested replacement) |
| Reference machine designs on disk | Voron 0.2/2.4, Voron Cascade, Milo v1.5, Lasersaur, Fabulaser Mini, bq Sunrise, Diffraction Limited set, three SLS repos, freecad.gears, Faze4, peristaltic pump | `~/mech-app/incoming/*/PROVENANCE.json`, `CNC_REFERENCE_BUILDS.md` | no rows; the 8-point open-machine checklist (§8 there) not adopted |
| Tech-tree "can we do this yet" | `TechNode`, `RoutingOperation.capability_rung_ref` | `techtree`, `composition` | rungs are not linked to machine designs |

**Rule this plan follows:** rows + python analyses seeded as `AnalysisDefinition` / `SolutionDefinition`, pages as
`DisplayDefinition` rows; no custom API, no direct DB calls; cross-module references by name.

---

## 2. The model

### 2.1 Elements and their classes

Every route is a tree of **elements**: the product design, each part design, each material, each machine (with its own
design), each consumable, each process document. Each element gets one **assessment** on three axes.

**Openness** (per element):

| field | values | notes |
|---|---|---|
| licence class | `approved-open` (MIT, BSD, Apache, MPL, LGPL, GPL, CC0, CC BY, CC BY-SA, CERN-OHL-S/W/P) / `open-not-approved` (any NC) / `proprietary` / `none-stated` / `unverified` | per `source-licence-rule`; `none-stated` is a finding, not a blank |
| file completeness | the 8-point checklist (CNC_REFERENCE_BUILDS §8: commercial use, may sell, may modify, editable CAD, PCB files, open firmware, no cloud lock-in, replaceable parts), each yes / no / n-a / unverified | D-orl-2 |
| maturity | `concept` / `research` / `prototype` / `built-once` / `replicated` (others have built it) / `production` | D-orl-8; OSE's furnace is `research` per its own wiki |
| commodity | `true` for unpatented generic stock (mild steel sheet, IPA, sandpaper) | a commodity is **not** closed: nobody owns a design for sandpaper. It is scored on availability, not licence |

**Localizability** (per element, per user profile):

| field | values | how it is derived |
|---|---|---|
| makeable-local | the feasibility scenario that first makes it: `now` / `after-signoffs` / `after-making-tools` / `after-buying` / `once-built` / `unreachable` | existing feasibility + `ToolAccess` (no new logic) |
| buy origin | best tier any dated offering reaches (ladder below) | `SupplySourceProfile` + `PriceCitation`, one tier per offering |
| feedstock | `abundant` / `common` / `specialist` / `scarce` | cited per material (e.g. "pure iron is much harder to source despite it being an abundant material", notebook) |

**Buy-origin ladder** (Dustin 2026-12-04; per supplier offering, compared against the user profile's locality and
country):

| tier | meaning | evidence needed |
|---|---|---|
| `local` | bought locally: a seller the user can reach in person (store, yard, makerspace shop) | seller location within the profile's locality |
| `domestic-certified` | made in the user's own country **and certified as such** (a country-of-origin certification or label) | the certification named and cited |
| `domestic` | sold by a seller inside the user's country; origin of manufacture not certified | seller country |
| `online` | just bought online; seller or origin outside the country, or unknown | none (the default) |

`local` and the origin tiers answer different questions (where you buy it vs where it was made), so an offering keeps
both facts: a local store selling certified domestic steel is `local` **and** `domestic-certified`. The ladder shown
is the best tier reached; both facts are kept on the row. Existing `is_local` maps to `local`; nothing is removed.

### 2.1b Three supply chains: material, part, tool

Dustin 2026-12-04: material, part and tool supply chains are **separate**. Every element and every route carries
`chain_kind`:

| chain | output | examples | route ends in |
|---|---|---|---|
| `material` | a material in a form (stock): sheet, bar, pellet, powder, resin, filament | low-carbon steel sheet, PLA filament, epoxy | a core `MaterialsScienceMaterial` + form (§2.4) |
| `part` | a part variant that goes into a product | bearing ball, lamination, shelf bracket | a part variant |
| `tool` | a machine, jig or hand tool used to make other things, not shipped in the product | induction furnace, Lasersaur, flash-removal tube, compression jig | a tool assembly + its `ManufacturingCapability` |

The roll-up keeps the three chains apart. A product's report shows three sections: materials it consumes, parts it
contains, and tools needed to make them. The same physical thing can appear in two chains (a steel plate bought as
material stock, also used as a clamping plate in a jig). It is then scored once per chain it plays in, by its role.

### 2.1c End of life: recyclable, decomposable, or neither (the eco rule)

Dustin 2026-12-04: **a material is eco-friendly only if it is recyclable or decomposable after it is made.** Every
core material (and every composite or bonded part, since joining can destroy recyclability) carries an end-of-life
record:

| field | values | notes |
|---|---|---|
| `recyclable` | `yes` / `with-separation` (only after taking apart or stripping) / `no` / `undetermined` | `yes` needs a **recycling route** to exist: one of our recycling routes (§2.2) or a cited recycling service; otherwise it is `claimed`, graded provisional |
| `decomposable` | `yes` / `industrial-only` (needs industrial composting) / `no` / `undetermined` | checked only when `recyclable` is `no`; conditions and time cited (soil, compost, water) |
| `eco_friendly` | **derived**, never typed: `recyclable ∈ {yes, with-separation}` **or** `decomposable ∈ {yes, industrial-only}` | `undetermined` on both → `undetermined`, never eco by default |

This replaces the hand-set `is_eco_friendly` boolean as the source of truth. `SupplySourceProfile.is_eco_friendly` is
kept and reported against the derived value until parity, with no removal (standing rule). The preference ladder's
rank 3 (open-source eco-friendly) then reads the derived value.

A part's end of life is its materials' **plus its joins**: epoxy-bonded laminations are not recyclable as steel until the
epoxy is burned or stripped, so they are `with-separation` at best. A sol-gel coated stack stays steel scrap. The
recycling route that separates them must exist for the `with-separation` grade to count.

### 2.1d Notes attached to materials (Dustin 2026-12-04)

His words: "we should be capable of having notes attached to materials."

**Today:** `MaterialsScienceMaterial`, `MaterialSection`, `MaterialConstituent` and `MaterialPropertyValue` each have one
free-text `notes` string. Nothing else exists: no generic note row anywhere in the framework (the only near matches
are `bizops.BusinessRiskNote` and a cmod annotation helper). A single string cannot hold several dated, authored notes,
cannot be filtered by kind, and gets overwritten.

**Proposal:** a `MaterialNote` sub-object in `materialsScience`, alongside the D-mat-2 section and value rows, so every
module sees the same notes through `material_view`:

| field | meaning |
|---|---|
| `name` | `<material>:note:<n>` (stable id) |
| `material_name` | core material it is attached to |
| `section_name` / `condition` / `grade` | optional narrower scope, e.g. only the `electrical-steel` non-oriented 0.35 mm grade, or only `stress-relieved` |
| `kind` | `ruling` (a decision of Dustin's) / `warning` / `usage` / `process` / `sourcing` / `end-of-life` / `observation` / `open-question` |
| `body` | the note, plain words |
| `author` / `created` | who and when (ISO date) |
| `basis` / `source` | derive-or-cite as everywhere: `cited` / `measured` / `ruling` / `notebook` / `undetermined`, plus the citation |
| `related_refs_json` | other rows it concerns, by name: routes, design sources, parts, plans (e.g. `D-orl-14`) |
| `status` | `open` / `resolved` / `superseded`, plus `superseded_by`. Notes are never deleted: history is kept |

The old `notes` strings stay (standing rule). A migration slice copies each non-empty one into a `MaterialNote` with
kind `observation` and basis `undetermined`, and reports parity. The material detail page shows a notes table, open
warnings first. Route and swap reports (§3.4) show the warnings of every material they touch, so a reader sees, for
example, "PEO composites only work at room temperature" wherever that electrolyte appears.

First notes to seed (from this conversation and the notebook):
- `electrical-steel` (ruling): modelled for comparison; bought online when truly needed; our open route is mild steel (D-orl-14).
- `electrical-steel` (open-question): open routes catalogued as `concept` (§3.4).
- `low-carbon-steel` (usage): fine for DC or slowly pulsed solenoids; eddy loss grows with thickness² × frequency².
- `low-carbon-steel` (process): anneal after laser cutting to recover edge damage (`prior`).
- `pure-iron` (sourcing): "much harder to source despite it being an abundant material" (notebook p4).
- `peo-ceramic-composite` electrolyte (warning): "only work at room temperature" (notebook p7).

### 2.2 Routes: feedstock, openness and viability

A route is a `RoutingDefinition` with its `RoutingOperation`s. This plan adds, per route:

- **feedstock:** `raw` (from raw material or ore: mine, smelt, reduce, synthesise) or `recycled` (from scrap, offcuts,
  used product). Dustin 2026-12-04: these are **different routes**, never one route with a mixed input. If a real
  process takes both (an induction furnace melting scrap plus fresh pig iron), seed two routes and report the blend
  separately. Parts and tools also get this field: a part machined from recycled bar is on a `recycled` route.
- **openness:** `open` (every non-commodity element `approved-open`), `mixed` (some open, some closed), `closed` (no open
  element). Derived, never typed by hand. A route is a design too, so the **process documentation** for the route is
  itself an element with a licence.
- **viability now:** derived from the weakest element's maturity and the user's scenario (a `research` furnace makes a
  route `not-viable-now` however open it is).
- **cost, time, skill:** rolled up from operations; priors labelled.

So every output can have up to six route kinds, **raw × recycled** by **open / mixed / closed**. They are shown as a grid,
with the realistic choice and the more open or more circular target both visible:

| | open | mixed | closed |
|---|---|---|---|
| **raw** | route(s) or "none known" | ... | ... |
| **recycled** | ... | ... | ... |

An empty cell is a finding ("no open raw route to low-carbon steel known"), not a blank.

### 2.3 Refining to a tolerance (sanding, grinding, lapping, heat-treat)

These are post-process `ManufacturingCapability` rows (already planned in §1a). This plan fixes their **effects** as
limit rows, so a route can say "this step takes the ball from ±0.1 mm to ±0.002 mm":

| limit key (group `tolerance` / `scale`) | meaning |
|---|---|
| `input_tolerance_max` | the worst tolerance the step accepts (a lapping step cannot start from a rough pressing) |
| `output_tolerance` | the tolerance it delivers, per dimension kind (diameter, roundness, flatness) |
| `output_roughness_ra` | surface finish delivered |
| `removal_per_pass` / `removal_rate` | how much stock it takes off, so the route can size the previous step's allowance |
| `condition_out` (text) | material condition after the step (e.g. `hardened`, `annealed`) |

Feasibility then checks the chain: each step's input tolerance must be met by the previous step's output. A gap is a
refusal naming the missing step ("roundness 50 µm from pressing > 20 µm accepted by lapping: add a rough-grind step").

### 2.4 Material-making routes (refining from other sources)

A route whose **output is a material**, not a part: scrap steel → induction furnace → low-carbon steel → (cast / roll)
→ sheet. Two additions (both decisions):

- operation kind **`transform`** (inputs become a different material; melt, alloy, reduce, sinter, sol-gel) next to
  `shape / join / condition-change / promote / procure` (D-orl-3);
- `RoutingDefinition` may name a **material output** (core `MaterialsScienceMaterial` name plus form, e.g.
  `low-carbon-steel@sheet-0.5mm`) instead of a part variant (D-orl-4). The mass balance comes from the existing
  `ProductFormula` (yield fraction), so cost and yield are not modelled twice.

### 2.4b Feedstocks, three origins, and substitutions (Dustin 2026-12-08; PROPOSED, D-orl-16..19)

Dustin 2026-12-08: "Should we differ between materials and material feedstocks so we can derive ways to make materials
in particular prepared forms? ... specify whether something is makable via open source from raw materials or open
source from recycled materials, or open source from commonly available commercial feedstock ... commercial feedstocks
that are down the road interchangeable with [recycled] or plausible open source feedstocks are preferable ... if we
have comparable materials we can swap things out with down the road we can record those as a kind of object as well.
Like swapping epoxy with sol-gel for magnetic metal coatings."

Why it matters (found by the engineered-item survey, ENGINEERED_ITEM_PLAN §7/§9): modules already name FEEDSTOCKS,
not materials, and that is the name split - supplychain `filament-pla` / casting `pla-filament` /
MasterFeedstockDefinition / WaxFeedstockDefinition / MagneticPowderDefinition / `magnet-wire-copper` are each "a
material in a prepared form" with no shared row. PLA has no price because the price is on the FEEDSTOCK.

- **D-orl-16 MaterialFeedstock row** (materialsScience, a sub-object of the core like MaterialSection; replaces the
  "core name + form" string of D-orl-4): name `<material>@<form>` (`pla@filament-1.75`, `carnauba-wax@pellet`,
  `low-carbon-steel@sheet-0.5`, `copper@magnet-wire-32awg`, `magnetite@powder`); fields material_ref, form
  (filament / pellet / powder / sheet / bar / wire / resin / ingot / scrap / solution), form_params_json (diameter,
  thickness, particle size, cited), condition, aliases_json (the supply / module names it already has: these are the
  stated identities that join prices). Module feedstock rows stay as facets with a feedstock_ref (keep-old rule).
  Engineered items: a feedstock is an item at level `feedstock`, child of its material item.
- **D-orl-17 three feedstock origins per route**, extending §2.2's raw / recycled: `raw`, `recycled`, and
  `commercial-feedstock` (buy the prepared feedstock - filament, sheet, epoxy kit - then make openly). Each with derived
  openness open / mixed / closed, so the grid is 3 x 3. A feedstock production route is a RoutingDefinition whose
  output is a MaterialFeedstock (OSE induction furnace: steel@scrap -> recycled, open, research maturity -> steel@ingot).
- **D-orl-18 MaterialSubstitution row** (materialsScience): from_ref -> to_ref (material OR feedstock), application
  (e.g. `lamination-insulation-coating`), kind (`commercial-to-local`, `closed-to-open`, `interim-to-target`,
  `like-for-like`), status (proposed / cited / tested-here), process change (epoxy brush + cure -> sol-gel dip + bake),
  source. Property, cost, openness and end-of-life DELTAS are derived from the two materials' rows, never typed
  (epoxy stack `with-separation` -> sol-gel silica `recyclable: yes`, to cite). Seed example: epoxy-832c /
  epoxy-xtc3d -> sol-gel-silica for magnetic-steel lamination coating (both cores exist). MechMaterialPreference
  alternative lists stay; a substitution may cite one.
- **D-orl-19 preference order (derived):** open route from recycled or raw > commercial feedstock WITH an open
  successor (a substitution or route to the same feedstock from an open recycled/raw route) > commercial feedstock
  with none > closed. `has_open_successor` is derived from the rows, so recording a substitution raises the rank of
  the commercial route it can later replace.

**Feedstocks made from feedstocks, with their machines (Dustin 2026-12-08, second message; PROPOSED D-orl-20/21):**
"we should also determine material feedstocks derived from other material feedstocks, and what machines are required
for that process as part of the route."
- **D-orl-20 feedstock graph:** every route step takes feedstocks in and puts feedstocks out (`steel@scrap ->
  steel@ingot -> steel@sheet-0.5`; `si@wafer + al@foil -> si@wafer-pn`). Each step names the ManufacturingCapability
  rows it needs (furnace, press, lapping plate, PVD chamber, laser). Each capability names its tool design (§2.5), and
  that tool has its own route in the TOOL chain, so the report can say "this feedstock is open except the vacuum
  pump". The route's openness and viability roll up from both the feedstocks and the machines (weakest link).
- **D-orl-21 route succession:** D-orl-18 substitution rows may name ROUTES as well as materials and feedstocks
  (`subject_kind` material | feedstock | route), with kind `interim-to-target`. "Sandwich diffusion now, PVD later" is
  then one row like "epoxy now, sol-gel later", and D-orl-19 ranks the interim route up because it has a successor.

**Rare materials: no open-from-raw route (Dustin 2026-12-08, RULED D-orl-22):** "for materials that are rare anyways
just don't bother and go with commercial and recycled feedstocks open source feedstocks would not help". A material
whose element is crustally rare (e.g. lithium ~20 ppm; cobalt; gallium) gets only `commercial-feedstock` and
`recycled` origins; no `raw` (open refining) route is planned, and the viability score must not count the missing raw
route against it. Not rare (zirconium ~165 ppm, sodium, aluminium, iron, silicon) keeps all three origins. Where a
rare material can be REPLACED by an abundant one, that stays a D-orl-18 substitution (e.g. LiPON -> NaPON, battery
plan §10-11). The rarity threshold and per-element basis are to cite (crustal abundance table), not invent.

### 2.5 Machines as designs with their own routes

A machine is two things that must stay separate:
- its **capability** (what it can do; already `ManufacturingCapability`), and
- its **design source** (who published it, licence, files, maturity, the checklist) — a new row, one per published
  design (Voron 0.2, Milo v1.5, Lasersaur, OSE induction furnace, ...). A capability names its design by name.

A self-made machine is an assembly with its own route, so its openness rolls up recursively. Cycles are real (a Voron
prints Voron parts; a lathe makes lathe parts). The roll-up stops at a cycle and marks the element **self-reproducing**,
which is a strength, not an error.

### 2.6 Counting open-source tools

A dated **snapshot** row per user profile (and per product on request), never overwritten (`<profile>@<date>`):
- open-source tools: owned / reachable (makerspace) / makeable now / catalog only, split by maturity;
- closed tools in use, and how many of them have an open replacement at `prototype` or better;
- the **replacement ranking**: closed elements ordered by how much replacing them would raise the open share of the
  products that use them (the "what to build next" list).

A page charts the snapshots over time.

### 2.7 Score shape (D-orl-5)

Per product: shares by **count**, **mass** and **cost** of elements in each class (approved-open / commodity /
proprietary / unverified), the strategy of the best viable route and of the most open route, the weakest link, and the
localizability scenario. An optional composite score uses a `OpennessWeights` row (editable knob, never hard-coded).
Grading follows material coverage: `valid` / `provisional` (any `unverified` or uncited value) / `invalid`.

### 2.8 Material localizability scorecard (Dustin 2026-12-10; orl-card BUILT, uncommitted)

Dustin: "we should have a Scorecard system for Material Localizability". This is §2.7's score shape (D-orl-5) applied to
materials. There is one card per core material: every term is listed, the weakest link is named, the grade follows
coverage, and the optional composite uses the editable `LocalizabilityWeights` row (`default`).

**Element terms** (`ElementAvailabilityMetric` rows, one per element and metric, each with source, edition and year):

| term | metric | score | status |
|---|---|---|---|
| crustal abundance | ppm by mass, continental crust: all 92 values from CRC Handbook 97th ed. (2016–2017), read through Wikipedia rev. 1389721172 | log scale: 1 ppm → 0, the **30 ppm cutoff → 0.5** (ruled, D-orl-25), 10 000 ppm → 1 | seeded |
| geographic concentration | Herfindahl-Hirschman index of country shares (0..1; 1 = one country) | 1 − HHI | **no data yet**: the USGS MCS PDFs refuse automated fetches (HTTP 403, 2026-12-10) |

- **Element composite:** the weighted mean of the held terms. The proposed weights are 0.7 abundance and 0.3 concentration. When a term is missing, the weights are renormalised and the card says so.
- **Element tier:** ruled where Dustin ruled (D-orl-24). Otherwise it is derived from abundance: ≤ 30 ppm is pseudo-abundant, above that localizable. Only a ruling makes an element too-rare-to-use.

**Material card** (`localizability-material-scorecard`; also `-element-card` and `-scorecards`, all read-only, solutions `localizability-run-*`):
- **element-availability:** each element in the composition (massFraction windows) with its composite and tier. Both aggregates are reported: the weakest element (default) and the mass-weighted mean.
- **element-policy gate:**
  - It fails on a required too-rare element: 316 (Mo 2–3 %) scores 0.
  - It is *conditional* on an optional one: 440C's Mo window runs from 0, so the card is scored as a Mo-free heat.
  - It lists pseudo-abundant elements with "recycling + commercial routes" as their focus.
- **Not built, shown as missing and never scored:** route-origins (D-orl-17), local-makeability (orl-6), tool-openness (orl-5), end-of-life (orl-3c). Every card stays *provisional* until they exist.

First readings (element terms only):

| Material | Score | Weakest link |
|---|---|---|
| iron-aluminide | 1.0 | — |
| alumina | 1.0 | — |
| pom | 0.66 | C |
| 420 / 430 / 440C (Mo-free) | 0.61 | Cr |
| A390 | 0.56 | Cu |
| 316 | 0 | Mo gate |

Composition for the shortlist was added as derived values: iron as the balance in the steels, and stoichiometry for Fe3Al, Al2O3 and (CH2O)n.

### 2.9 Aluminium routes and the CO → carbon-nanotube pairing (Dustin 2026-12-10; recorded, nothing built)

Every figure in this section is **from memory, to cite**. Each one becomes a cited `MaterialNote` before any row uses it.

**Aluminium routes**, from the most local to the commercial fallback:

| route | feed | peak temp | reagents | hazards | maturity |
|---|---|---|---|---|---|
| scrap remelt | aluminium scrap | ~700–750 °C | salt flux | salt slag waste | production |
| carbothermic reduction (target primary route) | alumina + carbon | > 2,000 °C (two-stage pilot ~1,900–2,100 °C) | carbon only | CO, aluminium carbide, aluminium vapour | pilot (Alcoa/Elkem, ~2000–2010, US DOE; never commercial) |
| vacuum carbothermic | alumina + carbon | ~1,400–1,700 °C under vacuum | carbon only | CO, vacuum | research |
| Hall–Héroult | alumina | ~950 °C bath | cryolite / AlF3, carbon anodes | HF and fluoride emissions, perfluorocarbons (CF4, C2F6), spent pot lining, anode CO2 | production (commercial fallback) |

- The **vacuum carbothermic** route shares the open vacuum pump gap with the PVD device (see the vacuum-pump note).
- **Alumina feed:**
  - The Bayer process (caustic digestion of bauxite) leaves red mud.
  - A more local route leaches aluminium from clay (kaolin) with HCl or H2SO4.
- **Making the fluoride salt locally** needs HF, which is not suitable for a microfactory. If Hall–Héroult is used, buy the salt commercially.

**CO → carbon nanotubes.** Carbothermic reduction gives off about 1.56 kg of CO per kg of aluminium (stoichiometric: 3 CO per 2 Al). The CNT tree needs CO as a growth atmosphere, so the two routes are paired:
- **Iron-catalysed high-pressure CO process (the HiPco type).** Iron pentacarbonyl catalyst; CO disproportionation 2CO → C + CO2; roughly 900–1,100 °C at tens of atmospheres. Iron is abundant, but Fe(CO)5 is very toxic and volatile.
- **Cobalt–molybdenum catalyst on CO (CoMoCAT).** Not excluded (D-orl-30). It is a partly commercial or locality-exception route; Mo keeps it out of localizable-anywhere.
- **Carbon ceiling.** At most 12/56 ≈ 0.21 kg of carbon per kg of CO, so about 0.33 kg per kg of aluminium. The per-pass conversion is low, so the gas is recycled.
- **The by-product CO2** can be turned back into CO over hot carbon (2CO ⇄ C + CO2 runs back at high temperature) and returned to either furnace.
- **Off-gas cleanup.** The furnace off-gas carries aluminium fume and dust, so it needs cleaning before it reaches the CNT reactor.
- **Safety.** CO is toxic but is ordinary furnace gas: it needs monitoring and ventilation.
- **Rows when built:**
  - CO becomes a `MaterialFeedstock` (`carbon-monoxide@gas`) that one route outputs and the other takes in (D-orl-4: a route can output a material).
  - Carbon dioxide (CO2) becomes a recycle stream.

### 2.10 Feedstocks per locality, and the global localization score (Dustin 2026-12-10; planned)

Dustin: "the specific material feedstocks may need to vary per locality so we may want to find a few high abundance
feedstocks so we can increase the score we should develop eventually which will indicate the amount of places globally
that can have a fully localized modern economy."

**1. Alternative feedstocks per element.** Each element gets several feedstock routes, one per reservoir or ore type, so that a place without one of them can use another. For example:

| element | feedstock routes |
|---|---|
| Al | clay (kaolin) leach, bauxite (Bayer process), anorthosite, scrap |
| Fe | hematite/magnetite ore, laterite, bog iron, scrap |
| Mg | seawater/brine, dolomite |
| N, Ar | air |

Each route row carries:
- its reservoir (crust ore type, air, seawater, brine, biomass, scrap);
- its typical grade;
- the process it needs (temperature tier, reagents, energy).

The work prioritises **high-abundance, widely spread feedstocks** (D-orl-28 bands: > 1,000 ppm abundant), so that most places have at least one route for every element they need.

**2. Locality profiles.** A `Locality` row (a named region) records which reservoirs and feedstocks it can reach:
- ore occurrences, coast or brine access, biomass, scrap stream;
- energy available.

Each entry is cited (geological survey maps, USGS/BGS deposit databases) or marked unknown. This extends the access-profile locality from D-orl-6.

**3. Localized-economy check per locality.** Take the material set of a modern-economy bill of materials. The first seed is the techtree's material nodes: steel, aluminium, copper, glass, silicon, cement, polymers, CNT, battery materials. For each element in that set, the check asks whether there is a route from a feedstock the locality holds, at a temperature tier and with reagents it can reach.
- **Result:** fully localizable, localizable except for named elements (the weakest links), or not.
- Pseudo-abundant and rare elements count as covered by recycled + commercial supply (D-orl-22); the card shows how much of the economy depends on that.

**4. Global localization score.** The share (and count) of localities that pass the check, weighted by land area or population (the weighting is a knob). The score goes up when a new high-abundance feedstock route opens a route to an element for more places. That shows which feedstock or process research raises it most: for each candidate route, compute the gain in places that pass.

Data still needed:
- a global locality grid (country or sub-national);
- deposit-occurrence data per element per locality (USGS MRDS / Mineral Resources Data System, BGS world mineral statistics; check licences);
- the bill of materials for a "modern economy".

The geographic-concentration term (§2.8) is the coarse country-level stand-in until locality data exists.

---

## 3. Worked examples (seeded with the slices; each becomes a selftest)

### 3.1 Low-carbon steel sheet (Dustin's OSE example)

Chain: `material` (the sheet). The furnace, rolling mill and laser are in the `tool` chain; the cut laminations are
in the `part` chain (§3.3).

| feedstock | openness | route | today |
|---|---|---|---|
| **recycled** | open | scrap steel (commodity, `abundant`) → OSE induction furnace (`research` per [OSE wiki](https://wiki.opensourceecology.org/wiki/Induction_furnace); licence **unverified**: no licence statement found 2026-12-04) → casting → rolling mill (open design: to survey) → sheet | `open` once the licence is read; **not viable now** (research maturity, no rolling mill) |
| **raw** | open | iron ore → reduction (e.g. bloomery or direct reduction) → steelmaking → rolling | **none known**: no open design surveyed yet (a finding) |
| raw or undeclared | mixed | buy uncoated low-carbon mild steel sheet (commodity; suppliers in Dustin's notes: Tasharina Corp, ACT Test Panels LLC; notebook prices 12×12 in: $5–10 at 0.5 mm, $8–18 at 1 mm, undated → `prior`) → laser cut on Lasersaur / Fabulaser Mini (on disk, open) | `mixed`, viable after a laser is reachable. Feedstock is whatever the mill declares; most mill steel has recycled content, but undeclared is reported as `undetermined`, not guessed |
| raw or undeclared | closed | buy pre-cut parts from a laser-cut service | `closed`, viable now |

Note that Dustin's OSE furnace example is a **recycling** route: an induction furnace remelts scrap. The open raw
route (from ore) is the empty cell the plan must surface.

Buy origin for the bought sheet: Tasharina and ACT sell online in the US. For a US profile that is `domestic` at best,
and `domestic-certified` only if a country-of-origin certification is found and cited. Neither is `local` until a
nearby steel yard is entered.

End of life: plain low-carbon steel is `recyclable: yes` (the recycled route above is its own recycling route), so it is
eco-friendly by the §2.1c rule.

Weakest link of the open recycled route: furnace maturity, then the missing rolling-mill design. That is the line the
replacement ranking should surface.

Notebook gauge table, checked against the Manufacturers' Standard Gauge for sheet steel: 26 ga 0.455 mm, 25 ga
0.531 mm, 20 ga 0.912 mm, 19 ga 1.062 mm (all agree). Seed as cited stock sizes.

### 3.2 Bearing balls (Dustin's notebook route, Appendix A pp. 9–10)

| step | kind | capability (tool) | effect | openness of the tool |
|---|---|---|---|---|
| 1 rough balls by pressing (heading) | shape | press + ball die | rough sphere with a flash ring | press design: to survey |
| 2 flash removal in an abrasive tube | refine (post-process) | **flash-removal tube**: laser-cut sheet, rolled into a tube, welded, then grit-blasted or laser-textured inside to make an abrasive bore | removes flash; diameter to rough tolerance | self-manufacturable tool (route: laser cut → roll → weld → texture), so it rolls up through the laser, a slip roll and a welder |
| 3 heat-treat | condition-change | furnace / kiln | `hardened` (high-carbon grades only; mild steel cannot be through-hardened, only case-hardened) | furnace design: OSE or a kiln, to survey |
| 4 final grind and lap | refine | grinding + lapping plates | roundness and size to a ball grade (ISO 3290 grades, e.g. G100 down to G10; cite at seed time) | lapping rig: to survey |

Materials per the notebook: standard = mild steel; heavy duty = high-carbon hardened steel; stainless-equivalent =
chromium-coated high-carbon steel. The **mixed** route is the notebook's buy option: McMaster-Carr metric bearing balls,
Bearings Direct loose balls, bearings.net, a Tasharina variety pack. Expected result: the buy route is viable now; the
make route is `concept` until the press die, tube and lapping rig exist as families.

Chains: balls are `part`; wire or bar stock for pressing is `material`; the press die, flash-removal tube, furnace and
lapping plates are `tool`, each with its own route and score. A recycled variant (balls pressed from remelted
bearing-steel scrap) is a separate `recycled` route. End of life: steel balls are `recyclable: yes`; chromium-coated
balls are `with-separation` until a cited recycler accepts coated steel.

### 3.3 Laminated solenoid core (Appendix A pp. 1–3, 5)

The notebook already describes the whole route, and it maps cleanly onto the existing per-layer routing (the layered
stator in composition runs `per_unit='layer'`):

1. laser-cut sheets (shape) — mild steel sheet, 0.5 mm or 1 mm;
2. sand 400–600 grit + wipe with acetone or IPA (refine; effect: surface prepared for bonding);
3. warm low-viscosity epoxy (West System 105/206 or BSI 30-min finish cure, notebook), brush or foam-roll both faces;
4. clamp between waxed-paper plywood or steel plates (join; jig = a self-manufacturable compression jig);
5. squeeze-out leaves a 10–30 µm bond line (notebook claim → `prior`, to measure);
6. verify: two sheets, multimeter across them reads open circuit (qualifying act);
7. long term: sol-gel or enamel acrylic instead of epoxy (alternative routes, same output).

Rules from the notebook, recorded as limits on the part family:
- marking (ink, laser marking, laser engraving) is allowed on the **lamination face**, never on the edge that carries
  flux across the stack;
- maximum engraving depth = 1 % of sheet thickness (0.5 mm → 5 µm, 1 mm → 10 µm); Dustin's rule, `knob` basis;
- marks say purpose, build intent, build location and part number, readable by people and cameras.

One honest flag for the magnetics side: plain mild steel has higher core loss than silicon electrical steel. It is fine
for a DC or low-frequency solenoid, and the magnetics module should report the loss when the drive frequency rises
rather than silently accept it.

### 3.4 Silicon (electrical) steel: modelled, bought if needed, not our open route (Dustin 2026-12-04)

His ruling: keep silicon steel **as a material for modelling**, so swapping materials shows its effect. Accept that
**the main open route is mild steel**, with its real limits. If silicon steel is truly needed, **buy it online**. An open
route may come later.

**What exists:** core material `electrical-steel` (magnetics `material_core.py`), with option row `opt-electrical-steel`
(reference only, `literature-est` mechanical values, mu_r 4000, Bsat 2.0 T, Hc 0.06 kA/m). Gaps: no electrical resistivity,
no core-loss data, no thickness grades, no route, and `forms_json` says `sintered-part`, which is wrong for a rolled
sheet (a finding to fix in orl-9). Mild steel exists only as structural rows (`carbon-steel`, `steel-s235`,
`steel-sphc`), none with magnetic or resistivity values.

**What to add (orl-9):**
- `low-carbon-steel` sheet (cold-rolled, uncoated, e.g. 1008/1010 class) with magnetic and resistivity values: the
  material of the open lamination route.
- Grades of `electrical-steel` as `MaterialSection` rows: non-oriented (motor/solenoid laminations) and grain-oriented
  (transformers), per thickness (e.g. 0.35 / 0.50 mm), each with resistivity, Bsat, Hc and core loss at stated B and
  frequency. All cited at seed time from a datasheet or standard (e.g. IEC 60404-8-4 / ASTM A677 grade tables);
  nothing typed from memory.
- An annealed variant of the mild-steel lamination (`condition = stress-relieved`): the realistic open upgrade (below).
- Routes: silicon steel gets a `procure` route (online, closed, `domestic` or `online` tier). Its open raw and open
  recycled cells stay empty as findings. Mild steel keeps the open routes in §3.1.

**Material-swap comparison (an analysis, orl-7):** for a given core (thickness, frequency, peak flux), show mild steel,
annealed mild steel and each silicon grade side by side:
- **eddy loss**, derived from the classical thin-sheet formula P ∝ t²·f²·B²/ρ (derive-or-cite: formula cited, inputs
  from the rows). Si steel's resistivity is roughly three times mild steel's (cite), so eddy loss at the same thickness
  is roughly a third;
- **hysteresis loss**, from Hc / measured loss curves where cited, otherwise refused (no invented curves);
- **saturation**: silicon slightly lowers Bsat, so mild steel can carry a little more flux before saturating;
- **cost, buy tier, openness, end of life**: both are recyclable steel. The epoxy or coating join decides `with-separation`.

The comparison states when the choice matters. A DC-held or slowly pulsed solenoid loses little to eddy currents, so
mild steel is a fair choice. A coil driven fast or by PWM pays more, so thinner laminations (0.5 mm instead of 1 mm
cuts eddy loss to about a quarter) or bought silicon steel become worth it. That is the "accept the real-world
limitations" answer, as data.

**Possible future open routes (catalogue only, no design work now; all `concept`/`research`):**
1. Melt route: scrap + ferrosilicon in the induction furnace (§3.1). Blocked by decarburising to very low carbon and by
   cold-rolling brittle high-silicon steel to under 0.5 mm.
2. Siliconizing finished mild-steel sheet: diffuse silicon into the surface at high temperature (pack cementation or
   vapour, as JFE does commercially for 6.5 % Si). Research-grade, with hazardous chemistry (halide activators or
   SiCl4) and inert atmosphere.
3. Near-term and realistic: **anneal the laser-cut mild-steel laminations** (stress relief, ideally decarburising, in
   an inert or controlled atmosphere). This recovers the edge damage from cutting and lowers coercivity. It is not
   silicon steel, but it is the cheapest open improvement. Effect values are `prior` until measured on our sheets.

End of life (§2.1c): the epoxy-bonded stack is `recyclable: with-separation`. The epoxy must be burned off or
stripped before the steel goes back to scrap, and it only counts as eco-friendly once that separation route exists as
a row. The sol-gel route (silica-type coating on steel, remelts with the scrap) is expected to be `recyclable: yes`;
cite before seeding. So the notebook's "epoxy short term, sol-gel long term" also reads as "less circular now, circular
later", and the report should show it that way.

### 3.5 Doped silicon wafers (Dustin 2026-12-08; PROPOSED, nothing seeded)

Dustin: "Silicon wafers ... will in the short term only be feasible from commercial feedstock, and we will want to
use, and then using other open materials to dope them. In the shorter term sandwiching the wafer and using a simpler
process will be ideal, in the longer term using PVD with silicon wafer feedstocks leveraging laser ablation generated
nanoparticles to perform doping may be better. And then eventually we will want to refine our own silicon but that
is very long term." His earlier plan (shown from another chat 2026-12-08; recorded as HIS INTENT, every chemistry
claim to be cited before seeding): solid-source thermal diffusion instead of ion implantation or dopant gases; low
technology, locally reproducible, ABUNDANT feedstocks (hard processes are acceptable, rare feedstocks are not);
standardisable solid dopant SHEETS placed directly against the silicon. Candidate sources:

| source feedstock | intended doping | active element | status |
|---|---|---|---|
| aluminium@foil | p | Al | proposed |
| borosilicate-glass@sheet | p (experimental) | B | proposed |
| aluminium-metaphosphate-glass@sheet | n (experimental) | P | proposed; check: its Al is itself a p-type dopant (compensation) - cite before use |
| phosphate-glass@sheet | n | P | proposed |

Sequence (his): undoped wafer feedstock -> thin by grinding / lapping / polishing if needed (§2.3 refine capabilities,
tolerance chain) -> clean -> sandwich between p and n source sheets under compression plates -> controlled
high-temperature environment (dual-sided diffusion). Temperatures, times, atmosphere and cleaning chemistry: none
typed here; cite (sifet holds the device-side doping models - SiliconDopingProfile.method 'diffusion').

Three horizons, as routes on one feedstock graph:

| horizon | route | origin / openness | machines (tool chain) | gate |
|---|---|---|---|---|
| short | buy si@wafer -> refine (optional) -> sandwich solid-source diffusion -> si@wafer-pn | commercial-feedstock / mixed (wafer closed; dopant sheets open; process open) | lapping/polishing (§2.3), compression jig, high-temperature furnace + atmosphere control | dopant-sheet routes (glass sheets: make or buy?), a furnace design with an open route |
| mid (successor, D-orl-21) | si@wafer -> PVD doping with laser-ablation-generated nanoparticles -> si@wafer-pn | commercial-feedstock / mixed | PVD chamber, open vacuum pump (NONE found, vacuum-pump note), laser (Lasersaur class), controls | the open vacuum pump; BLCNC/PVD roadmap is SHELVED (plans/shelved/BLCNC_PVD_ROADMAP.md) - revival is Dustin's call; Hacker Fab (CERN-OHL-S, buys its pumps) is the nearest open reference |
| long | own silicon: sifet RefinementRoute (MG-Si -> UMG -> SoG) -> crystal growth -> wafering -> si@wafer | raw (and recycled, separately) / open-research for PV grade | furnaces, crystal puller, wire saw ... (per sifet steps' equipment_class) | sifet's own finding: semiconductor grade (B/P to 9N-11N) has NO open route ('novel-needed'); PV grade is reachable |

**Recorded as a REQUIRED process (Dustin 2026-12-08: "solid-source semiconductor doping as a process is something
we need to record as something we need achievable as a process to produce the solid-source-semiconductor
materials"):** techtree electronics node `silicon-solid-source-doping` (Shell: no route, rig or validation; consumes
supply `silicon-supply-commercial-wafer`, produces `silicon-supply-solid-source-doped`, which `battery-semiconductors`
consumes; LASiS cross-ref as the successor's nanoparticle source); output feedstocks `silicon@wafer-p`, `-n`, `-pn`
(basis ruling, condition states solid-source diffused; dopant level and depth undetermined); MaterialNote
`silicon:note:1` (ruling). When routes land (D-orl-17/20), the process becomes a route step naming its machines
(furnace + atmosphere control, compression jig, lapping) and the node's "Shell" is replaced by that route's
viability.

Not duplicated: sifet's SiliconGrade / RefinementStep / RefinementRoute stay the refinement model; a feedstock route
names them by row name (keep-old rule; unify only with a tested replacement). Substitution rows seeded with the
slice: sandwich-diffusion -> PVD-nanoparticle (route, interim-to-target); bought wafer -> own wafer (feedstock,
commercial-to-local).

---

### 3.6 Rust-resistant gear materials for food equipment (Dustin 2026-12-10; rows SEEDED, routes as notes)

Dustin: "record these as more materials we could potentially use and try to find ways we could refine them from commercial
and/or local feedstocks". The shortlist (table forwarded from another AI chat; its ratings are UNVERIFIED and kept as
candidate notes, never as property values) and the stated aims: manufacturable from relatively abundant raw materials,
machinable and heat-treatable locally. Al-Si-coated steel was set aside there because gear contact can wear through the
coating.

Recorded (provenance `orl-gear`): core rows `stainless-420`, `stainless-440c`, `stainless-430`, `stainless-316`,
`iron-aluminide`, `aluminium-a390` (mech/custom/material_gears.py, density only, as priors to verify, except 316, which is
cited); notes on those six plus the existing `alumina-ceramic`, `pom` and `stainless-316l`; and 12 feedstocks
(materialsScience/gear_materials_seed.py). Route rows wait for D-orl-17, so each route is a `sourcing` note on its
material.

| Material | Commercial-feedstock | Recycled | Raw | Most local route / gate |
|---|---|---|---|---|
| 420 | stainless-420@bar → machine → harden + temper | sorted 400-series scrap → induction remelt under argon, trim Cr (LC ferrochrome) + C | chromite → ferrochrome (submerged arc): Cr is localizable (D-orl-24), so this is a gap to close | remelt with assay; **food zone excluded** (12–14 % Cr < NSF/ANSI 51 16 % floor) |
| 440C | stainless-440c@bar | grade-pure 440C scrap (races, knife stock) remelt; C + Cr trimmed to assay | as 420; Mo too rare to use (D-orl-24): Mo-free heats only | bought bar; remelt needs chemistry check |
| 430 | stainless-430@bar/sheet | direct reuse of known-grade 430 (most common magnetic scrap); a remelt raises C above 0.12 % (needs AOD, not local) | as 420 | direct reuse; low gear rating (not quench-hardenable) |
| 316 | stainless-316@bar | grade-pure 316 only (Ni/Mo unremovable); the remelt is 316 not 316L | Ni and Cr localizable (gaps to close); **Mo 2–3 % is too rare to use (D-orl-24), so 316 is OUT** | bought bar or grade-pure remelt |
| Fe-Al (iron-aluminide) | buy steel + Al feedstock, same melt | carbon-steel@scrap + aluminium@scrap → air induction melt, Exo-Melt charge order, dry charge, argon cover → cast | Fe via §3.1; Al has no local smelting | **most localizable on the list**; gate = crucible/coil safety with Al-rich charges, porosity, moist-air embrittlement, unqualified wear |
| Al-Si (A390) | aluminium-a390@ingot → cast → machine | sorted Al-Si cast scrap + silicon@granule + Cu, P-refined primary Si | no local Al smelting; Si via sifet | casting from scrap; Fe pickup hurts wear; caustic/acid sanitisers attack Al |
| Dense alumina | alumina-ceramic@powder + MgO → press → sinter ~1600 °C → grind | Al scrap/dross → NaOH → sodium aluminate → CO2 → Al(OH)3 → calcine; alumina scrap SPS 1450 °C | kaolin acid leach (research) | gate = a ~1600 °C kiln; brittle, low impact only |
| Food-contact acetal (pom) | pom@rod/pellet-food-contact with 21 CFR 177.2470/2480 declaration | non-food parts only (no recycled food-contact clearance found) | methanol → formaldehyde → trioxane: industrial, no open route | commercial only for food contact |

Sources:
- Fe-Al: ORNL Exo-Melt (ornl.gov/news/exo-melt-process-could-put-amiable-alloy-auto-steel-plants; osti.gov/biblio/78422).
- Stainless remelting: US3615348, US1825463, US5047081.
- Alumina: doi 10.2495/WM140031, US4797270, US4045234, Open Ceramics 2021 (SPS of alumina scrap).
- A390: SAE 1999-01-0350, US10190535.
- Food contact: NSF/ANSI 51 (2009 tracking draft; confirm the 2025 text) and 21 CFR 177.2470/177.2480.
- Composition windows and densities are as remembered (ASTM A276/A240); they are marked VERIFY on the rows.

**Microfactory stages (same chat, Dustin 2026-12-10).** Each stage widens what is made locally; the levels map onto the origins above:

| Level | Material strategy | Origin / routes it exercises |
|---|---|---|
| 1 | Commercial food-contact stainless and compliant polymer gears | commercial-feedstock, bought finished or near-finished (stainless-*@bar, pom@*-food-contact) |
| 2 | Locally machine purchased stainless stock | commercial-feedstock + local machining and heat treatment (420/440C hardening) |
| 3 | Locally recycle and refine known stainless grades | recycled: stainless-steel@scrap sorted by grade, induction remelt, assay (420/440C/316 rows) |
| 4 | Develop iron-aluminium alloys and dense ceramic components | recycled/raw-adjacent: Fe-Al scrap melt; alumina via sodium aluminate + ~1600 C kiln |
| 5 | Qualify abundant-material alternatives through corrosion, fatigue, wear and food-contact testing | qualification gates (localizable_routes `output_qualification`) |

The same chat also suggested sealed gearboxes: ordinary carbon-steel gears inside a sealed box, which substantially cuts the
stainless needed. Only food- and washdown-exposed parts need the shortlist materials, and the seals and lubricant become
the qualified parts (note `carbon-steel:note:gear-1`). It also flagged alumina: suited to low-speed, predictable-load
mechanisms with oversized teeth, but brittle fracture can put ceramic fragments into food (warning on `alumina-ceramic`).

**Next:**
- Qualification tests per candidate: tooth bending fatigue, wear against the mating gear, and corrosion in the actual sanitiser chemistry.
- The Fe-Al melt as the first local trial: it needs the induction furnace from §3.1.
- Prices for the commercial feedstocks, as supplychain rows.
- Route rows when D-orl-17 lands.

## 4. Slices

| slice | what | depends on |
|---|---|---|
| orl-0 | `MaterialNote` row in `materialsScience` (§2.1d); `material_view` reads notes; migration of existing `notes` strings with a parity report; notes table on the material detail page; seed the first six notes; selftest | D-orl-15 (independent of the rest, can go first) |
| orl-1 | vocabularies (licence class, maturity, checklist items, feedstock abundance, route feedstock raw/recycled, route openness, chain kind, buy-origin tier, end-of-life values) in one `_shared.py`; `DesignSource` row (publisher, URL, commit, licence findings in `DimensionSource`'s field names, checklist JSON, maturity, cited) | D-orl-1, 2, 8 |
| orl-2 | seed `DesignSource` rows for every reference build already on disk (read each `PROVENANCE.json`), the OSE induction furnace (licence `unverified`), and link existing `ManufacturingCapability` rows to them by name | orl-1 |
| orl-3 | `transform` operation kind; material output on `RoutingDefinition` (additive field, old `variant_ref` untouched); tie to `ProductFormula` for yield | D-orl-3, 4 |
| orl-4 | refine capability rows (sanding by grit, grinding, lapping, heat-treat, laser marking/engraving) with the effect limits in §2.3; tolerance-chain check added to part feasibility | orl-3 |
| orl-3b | route fields `chain_kind`, `feedstock` (raw / recycled), derived `openness`; raw and recycled routes seeded as separate rows; selftest refuses a route whose inputs mix virgin and scrap feed | orl-3 |
| orl-3c | `EndOfLife` row per core material and per joined part (recyclable / decomposable, recycling-route ref, cited conditions); derived `eco_friendly`; parity report against `SupplySourceProfile.is_eco_friendly`; ladder rank 3 reads the derived value | orl-3b, D-orl-12 |
| orl-5 | `element_openness` + `route_openness` analyses: recursive roll-up kept apart per chain (material / part / tool), cycle detection, weakest link, profile by count/mass/cost, grading | orl-2, 3b |
| orl-6 | localizability: feasibility scenarios + buy-origin tier per supplier offering (`local` / `domestic-certified` / `domestic` / `online`, with locality and country on the access profile); feedstock rows on core materials | orl-5, D-orl-11 |
| orl-7 | route grid (raw/recycled × open/mixed/closed, empty cells as findings) + replacement ranking | orl-5, 6 |
| orl-8 | `OpenToolSnapshot` rows + snapshot analysis + page with a time chart | orl-5 |
| orl-9 | seeds + selftests for the three worked examples in §3; pages (DisplayDefinition rows) | all |

Selftests are hand-computed per the standing rule (final `X/Y checks passed` line).

---

## 5. Out of scope now

- Full life-cycle (carbon, energy) assessment. Eco-friendliness is decided only by the end-of-life rule (§2.1c);
  carbon and energy figures can be cited on rows but do not change that verdict.
- The solenoid gauntlet screwdriver, solid-state batteries (NZSP, LiPON, PEO composites) and capacitor microdriver chips
  from the same notebook: recorded in Appendix A for their own plans later.
- Designing the press die, abrasive tube, lapping rig or rolling mill; this plan only gives them a place and a gap.

---

## 6. Decisions for Dustin

- **D-orl-1 Where the new rows live.** Recommended: openness and localizability rows + analyses in `supplychain`
  (it already owns the open/local/eco flags and the preference ladder); refine capability rows stay `mech` classes;
  `DesignSource` rows for machines seeded next to their machine module (`voron`) or in a new optional sample module
  `opendesigns` for the rest, referenced by name.
- **D-orl-2 Adopt the 8-point open-machine checklist** (CNC_REFERENCE_BUILDS §8) as the file-completeness criteria,
  with the licence test from `source-licence-rule` as a gate in front of it. Recommended: yes.
- **D-orl-3 Add operation kind `transform`** for material-making steps (melt, alloy, sinter, sol-gel). Recommended: yes.
- **D-orl-4 Let a route output a material** (core material + form) as well as a part variant. Recommended: yes,
  additive field.
- **D-orl-5 Score shape:** profile + weakest link + optional weighted composite with an editable weights row (no single
  hard-coded number). Recommended: yes.
- **D-orl-6 What "local" means for making:** recommended = reachable inside the user's access profile (owned,
  makerspace, self-made). For buying, see D-orl-11.
- **D-orl-11 Buy-origin tiers (ruled in substance 2026-12-04; detail to confirm):** `local` / `domestic-certified` /
  `domestic` / `online`. Two details to confirm: (a) "bought in your country" and "certified as made in your country"
  are read as **two** tiers, with certified ranked higher; (b) `local` is where you buy, origin is where it was made,
  and both are kept per offering. Locality is set on the access profile as a named region (no distance model yet).
- **D-orl-12 What counts as recyclable:** recommended = `yes` only when a recycling route exists (ours or a cited
  service reachable by the profile); a bare claim is `claimed` and graded provisional. Same for `decomposable`:
  conditions (soil / home compost / industrial compost / water) and a cited time.
- **D-orl-14 Silicon steel (RULED 2026-12-04):** modelled as a material with grades for swap comparisons; the open route
  is mild steel and its limits are accepted; silicon steel is bought online when truly needed; open routes are
  catalogued as `concept` for later. Remaining choice: whether the annealed-lamination variant (§3.4 item 3) becomes a
  slice now. Recommended: yes, as a seeded variant with `prior` values plus a measurement owed.
- **D-orl-25 (2026-12-10, RULED):** "Let's define 30 or below as the cut-off for pseudo-abundant" (ppm crustal abundance). Element availability is two separate terms, abundance and geographic concentration, "weighted and combined into a composite term". Every earlier tier ruling agrees with the cutoff, and Mo is ruled stricter (§2.8).
- **D-orl-26 (2026-12-10, proposed):** the scorecard knob. Proposed values:
  - weights: 0.7 abundance, 0.3 concentration;
  - abundance scale: 1 ppm → 0, 30 → 0.5, 10 000 → 1 (log);
  - element aggregate: the weakest element;
  - concentration measure: HHI of **reserves** where available (closer to how a deposit is distributed), else of mine production;
  - source: USGS Mineral Commodity Summaries, from copies downloaded by hand (automated fetch refused).
  Open question: should a very concentrated supply also be able to move an element's *tier*, i.e. tier from the composite instead of from abundance alone?
- **D-orl-28 (2026-12-10, RULED):** element bands on reservoir abundance, with rulings overriding:
  - abundant: > 1,000 ppm (the geochemical trace / Skinner line);
  - localizable: > 30–1,000 ppm;
  - pseudo-abundant: 5–30 ppm;
  - rare: < 5 ppm. Rare follows D-orl-22 (commercial + recycled only). Sn, W and Ag land in rare.
  Abundance is rated on the element's best accessible reservoir (air, seawater, brine), not only the crust. Dustin approved: "That sounds good".
- **D-orl-32 (2026-12-26, RULED): seawater-common sources are their own class.** Dustin: "I think seawater common sources can be their own thing because that is another abundant source despite not being localizable anywhere". Consequences:
  - A seawater (and, by the same logic, sea-derived brine) source is **abundant where there is sea access**, a reach class separate from localizable-anywhere: an element whose best reservoir is seawater does not pass localizable-anywhere on that source, and is not demoted to its crustal band either.
  - Worked case: boron, 10 ppm crust (CRC 97th, seeded) = pseudo-abundant on crust; seawater value and route rows still owed (cited value needed; ~4.5 mg/L is from memory, not a source). Boron-bearing materials stay usable (Dustin 2026-12-26: boron does not fully rule a material out) and always get B-free alternatives alongside.
  - Rows (not built): a reservoir reach field on ElementAvailabilityMetric (crust / air / seawater / brine) and a scorecard reach class `seawater-common` next to `localizable-anywhere`, reporting the share of places with sea access as its own coverage term.
- **D-orl-33 (2026-12-26, RULED): two reach layers.** Dustin: "let's make air and crust common the localizable anywhere section, and then Freshwater and Saltwater the secondary layer where although they are not naturally localizable anywhere their resources are abundant and accessible enough that processes for them pseudo-localizable since people will need to create those locally to survive and produce their own resources." Consequences (refines D-orl-32):
  - **Layer 1, localizable-anywhere:** air and common crust (D-orl-28 bands on crust, air for N / O / Ar / C as CO2).
  - **Layer 2, pseudo-localizable:** freshwater (rivers, freshwater lakes, groundwater; lake and bog iron and lake sediments ride here) and saltwater (seawater, salt and soda lakes, sea-derived brines). Not present everywhere, but water handling is a survival process every locality builds, so routes from these reservoirs count as pseudo-localizable. D-orl-32 seawater-common is the saltwater half.
  - **Not ruled (locality-specific until a ruling):** limestone / dolomite, basalt / volcanic, laterite, geothermal brine, biomass climate bands; urban scrap stays the recycled route.
  - Name check owed: "pseudo-localizable" (layer 2 reach) is distinct from the "pseudo-abundant" tier (5-30 ppm band).
  - Rows (not built): reservoir reach field on ElementAvailabilityMetric (air / crust / freshwater / saltwater / other); scorecard reports layer-1 score, layer-2 score, and availability_score; each layer value needs a cited concentration per reservoir.
- **D-orl-34 (2026-12-26, RULED): made reservoirs vs land features.** Dustin: "biomass we can artificially make work anywhere that is not something i woumd consider a land feature, freshwater and saltwater aources we can also make artificially". Consequences:
  - **Land features** (geology a place has or lacks: limestone / dolomite, basalt / volcanic, laterite, geothermal brine, ore bodies) are the locality-specific class.
  - **Made reservoirs** are not land features: biomass (cultivated; controlled-environment growing works anywhere) and freshwater / saltwater (made artificially, e.g. water harvested from air, desalination, brine made up from salts). Each made reservoir carries a route row whose inputs trace back to layer-1 reservoirs (air, crust) and its energy / time basis (surplus rule applies).
  - Biomass joins the reach set as a made reservoir (C, K, P, Si from ash).
- **D-orl-35 (2026-12-26, RULED): water is localizable-anywhere.** Dustin: "localizable anywhere is fair, because it is a fundamental need to make localizable anywhere feasible and it is abundant regardless". Supersedes the layer-2 placement in D-orl-33:
  - **Localizable-anywhere reservoirs:** air, common crust, freshwater, saltwater (natural or made), and cultivated biomass (D-orl-34).
  - **Locality-specific:** land features only (limestone / dolomite, basalt / volcanic, laterite, geothermal brine, ore bodies).
  - The "pseudo-localizable" layer is retired (no name clash with the pseudo-abundant tier left).
  - **Boron = pseudo-abundant** (Dustin 2026-12-26: "lets not put boron as localizable anywhere then but pseudo-abundant"): crust 10 ppm sets the tier; natural seawater / salt-lake boron may still be listed as a route (cited value owed) but does not lift it to localizable-anywhere. Boron-bearing materials stay usable (not a rule-out) with boron-free alternatives alongside; pseudo-abundant handling applies (recycling + commercial routes first).
  - **Natural vs artificial kept apart** (Dustin 2026-12-26: "we should differ between artificial and natural ones and note differences"). Every reservoir row carries `origin` = natural | artificial, and the two are separate rows, never merged. Differences each row states (unknown stays unknown):
    - *element content:* a natural reservoir carries what nature put in it (seawater: Na, Cl, Mg, K, Br, B ...); an artificial one carries only what its route put in. Water harvested from air or distilled is nearly mineral-free; brine made up from salts holds only the salts added. So an artificial water reservoir is a process medium (solvent, coolant, electrolyte), NOT a source of dissolved elements: an element counts toward localizable-anywhere only through a natural reservoir or a route from air / crust.
    - *energy and time per unit* (artificial: the making route's kWh and duration, surplus-deferrable or not; natural: extraction only).
    - *dependencies:* what the artificial route needs (humidity for air water, light / nutrients / water for cultivated biomass, a natural reservoir or crust salts for made brine).
    - *throughput / capacity* per installation, *purity and contaminants* (natural: site-dependent contaminants; artificial: set by route), and *variability* (natural: by site and season; artificial: by design).
    - Biomass: natural (wild / field) vs artificial (controlled environment) the same way; ash content depends on the growing medium, so cultivated biomass supplies K / P / Si only as far as its nutrient inputs do.
    - **Artificial seawater = a habitat, not an element source** (Dustin 2026-12-26: "The artificial seawater is moreso meant for enabling the survival of seawater life, since those are fundamentally needed for fulfilling some localized needs"). Its row's purpose is to host marine life anywhere (land-based mariculture): seaweeds / algae, shellfish, fish. Those organisms are their own cultivated-biomass rows (marine), feeding localized needs, e.g. food, alginate / agar / carrageenan, chitin, shell CaCO3, iodine-rich kelp (candidate products; each needs its own cited row). The same content rule holds: an organism concentrates only what the made water is dosed with, so the dosing salts and trace elements are inputs traced to air / crust / natural reservoirs. Water chemistry per species (salinity, trace dosing) is a property of the habitat row, unknown until cited.
- **D-orl-29 (2026-12-10, direction):** several feedstock routes per element, varying by locality, favouring high-abundance widely spread feedstocks. The eventual headline score is the number and share of places worldwide that could run a fully localized modern economy (§2.10).
- **D-orl-31 (2026-12-10, RULED): rare elements are never core materials; multi-metal sources still qualify.** Dustin: "molybdenum should not be a core material, but as a source being split into multiple kinds of metals it is fine to have natural resources that have non-abundant materials so long as the abundant materials in them are going into the localized economy, it still qualifies." Consequences:
  - **No core material for a too-rare element.** No `MaterialsScienceMaterial` row for a too-rare-to-use element itself; none exists today. The scorecard selftest guards this.
  - **A source qualifies by its abundant outputs.** A feedstock source (an ore, a brine, a scrap stream) qualifies for localizable-anywhere when its **abundant** outputs feed the local economy. Non-abundant co-products are allowed in it, for example molybdenite in a copper porphyry, cobalt in nickel laterite, or Mo in mixed stainless scrap. They are recorded as **by-products**: sold into the commercial economy, stockpiled, or used where a locality chooses. They are never inputs the localized economy depends on.
  - **Two separate questions.** Is a *source* usable? Its abundant outputs decide (D-orl-31). Does a *material* depend on a rare element as an ingredient? D-orl-30 decides that: 316 needs Mo, so it fails localizable-anywhere and stays usable partly commercially.
  - **Feedstock route rows (§2.10)** each list their outputs with a role per element: `product` or `by-product`. Only products count toward that element's locality coverage.
  - **A source is scored in the strategy of the element it serves** (Dustin: "we care about that as a source of aluminum, the fact we also get molybdenum for that particular local business does not impact that it is part of the larger scale aluminium focused strategy").
    - Example: an aluminium source that also yields Mo is scored only as an **aluminium** source. The Mo neither adds to nor subtracts from its score.
    - A local business that sells or uses that Mo is a locality exception. It does not make Mo part of any localizable-anywhere strategy.
- **D-orl-30 (2026-12-10, RULED): localizable-anywhere is a criterion, not a ban.** Dustin: "I don't think we should exclude cobalt-molybdenum if as an individual source that is compatible it is comparatively abundant. A local business could just be partially localized and partially commercialized into the global economy. And local economies can have exceptions and things that are localizable to them, but for the localizable-anywhere criteria, we should try to have some kind of somewhat abundant source, or collection/set of sources that are abundant when grouped together." Consequences:
  - **Scope of D-orl-24.** It now applies only to the localizable-anywhere criterion: Mo (and anything ruled too-rare-to-use) fails *that* criterion and nothing else. It stays usable commercially, recycled, or where a locality has its own deposit (a locality exception, §2.10).
  - **The scorecard** reports two things: `score` (localizable-anywhere; 0 when a required element fails) and `availability_score` (usable, partly commercial), with `usable_via` listing the routes.
  - **material_standards.** The Mo requirement moved from `any-use` to a new `localizable-anywhere` context. Contexts now join with `+` (e.g. `food-zone+localizable-anywhere`). In a plain food zone, 316 is now needs-review instead of fails.
  - **CNT routes.** CoMoCAT is **not excluded**; it is a partly commercial / locality-exception route. The iron-catalysed HiPco-type route remains the localizable-anywhere candidate. D-orl-27(a) is resolved this way.
  - **"A set of sources abundant when grouped".** An element passes localizable-anywhere when the union of its feedstock routes covers enough localities. This is measured by the §2.10 locality coverage once it exists; until then, by the element's band (abundant / localizable). The coverage threshold is a knob, to be ruled.
- **D-orl-27 (2026-12-10, direction from Dustin; details proposed):** the target primary aluminium route is carbothermic reduction, with vacuum carbothermic reduction alongside it. Its off-gas CO feeds carbon-nanotube growth, so the two routes are paired (§2.9). Near term, aluminium is scrap remelt; Hall–Héroult is the commercial fallback; making fluoride salt locally is excluded because it needs HF. Still to rule:
  - (a) the iron-catalysed high-pressure CO process (HiPco type) as the CNT route, (CoMoCAT kept as a partly commercial route; resolved by D-orl-30);
  - (b) whether clay (kaolin) leaching replaces the Bayer process for alumina.
- **D-orl-24 (2026-12-10, RULED): element sourcing tiers** (rows: materialsScience `ElementSourcingTier`).
  - **Too rare to use:** molybdenum ("let's try to treat molybdenum as too rare to use"). A material that holds Mo fails the `polari-element-policy` check in material_standards in every context. 316 and 316L are out; 440C qualifies only from Mo-free heats.
  - **Pseudo-abundant:** lithium and cobalt ("not abundant to that extent everywhere … focus on recycling capabilities and commercial routes"), plus gallium carried over from D-orl-22. D-orl-22's "rare" treatment is now this tier.
  - **Localizable:** copper, nickel and chromium ("complexity of refinement is not something I am concerned about, we can overcome those"). Their missing raw routes are gaps to close, not reasons to downgrade.
  - **Context:** crustal abundance is about 100 ppm Cr, 84 ppm Ni, 60 ppm Cu, 25 ppm Co, 20 ppm Li and 1 ppm Mo (CRC table as remembered; verify).
- *D-orl-23 (2026-12-10) is SUPERSEDED by D-orl-24 for chromium.* Its nickel half stands (nickel is not rare).
- **D-orl-23 (2026-12-10, RULED):** nickel is abundant enough NOT to count as rare: its routes are scored normally, and a missing local ore route is a real gap. Chromium is handled like lithium: prefer more locally sourceable options, but accept that some chromium may still be best supplied partly commercially and partly recycled, with local steps wherever they can be used. Dustin: "i think nickel is abundant enough to not count as rare but unsure about chromium, we can treat it like we do lithium". Mo stays read as rare under D-orl-22, but that is not ruled.
- **D-orl-22 (2026-12-08, RULED):** rare materials get commercial + recycled origins only; no open-from-raw route; no score penalty for its absence (§2.4b).
- **D-orl-20/21 (2026-12-08, proposed):** feedstock graph with machines per step; substitution rows may name routes (succession). Worked example §3.5 doped silicon wafers.
- **D-orl-16..19 (2026-12-08, proposed):** MaterialFeedstock row; third origin `commercial-feedstock`; MaterialSubstitution row; derived preference order (§2.4b).
- **D-orl-15 Material notes:** a `MaterialNote` sub-object in `materialsScience` (§2.1d), not a framework-wide note row.
  Recommended: material-only now. A generic "note on any row" can be raised separately if other row types need it.
- **D-orl-13 Industrial-only composting:** recommended = counts as decomposable (eco) but is shown as
  `industrial-only` so it is not mistaken for home-compostable.
- **D-orl-7 Commodities** (sheet steel, sandpaper, IPA, epoxy) count as their own class, not as closed. Recommended:
  yes; otherwise every route reads "closed" because of sandpaper.
- **D-orl-8 Maturity ladder:** concept / research / prototype / built-once / replicated / production. Recommended: yes.
- **D-orl-9 Affordable closed machines:** counted as `proprietary` with a price and a flag `affordable` under a
  price-ceiling knob on the profile, so "mixed but cheap" is visible. Recommended: yes.
- **D-orl-10 `OpenSourceLocalSourcing`** (older `materials_science` model): keep, link from the new rows by name,
  mark superseded only after parity (standing rule). Recommended: yes.

---

## Appendix A. Notebook transcription (Dustin, photographed 2026-12-04)

**p1 Solenoid linear actuator to solenoid engine.** Spool core with precision grooves to ensure wire placement. Thin,
magnetically permeable concentric spool segments with interlocks and wire exits; make as thin as possible while keeping
the grooves deep enough to assist precise placement. Laser-cut standard iron sheets, laminated with epoxy short term and
sol-gel long term, so eddy currents circulate per sheet. The same iron sheets should be the core material for both the
core and the enclosure, to prevent magnetic flux leakage.

**p2 Lamination by compression jig.** Paint low-viscosity epoxy on with a fine-hair brush; compressing in a jig gives a
10–30 µm epoxy layer, or compress between two steel plates or thick plywood wrapped in wax paper.
(1) Lightly sand the iron (400–600 grit), wipe with acetone or isopropyl alcohol so the epoxy bonds and does not
delaminate under vibration. (2) Use a thin, slow-curing epoxy (e.g. West System 105/206, Bob Smith Industries 30-min
finish cure); warm the bottles in warm water so it runs like water. (3) Brush or foam-roll a thin wet coat; both faces
fully wet. (4) Clamp between two steel or waxed-paper plywood sheets with C-clamps or a bench vise.

**p3** (5) Squeeze-out: clamping pressure squeezes out ~95 % of excess epoxy until the surface roughness of the sheets
touches, locking in 10–30 µm ("valleys within mountains" at micro-scale), and the epoxy holds until it hardens.
(6) Verify insulation: stack two sheets, multimeter on resistance/continuity across them should read open circuit.
Alternatives to epoxy: (a) enamel acrylic, (b) sol-gel coating.

**p4 Raw iron sheet costs.** (1) Commercially pure soft iron sheet (more expensive); (2) uncoated low-carbon mild steel
sheet (cheaper, starred). Uncoated steel sheet: 12×12 in $5–10 (0.5 mm) / $8–18 (1 mm); 12×24 in $10–18 / $15–25;
24×24 in $15–30 / $20–40; 48×96 in $50–90 / $70–130. Sellers: Tasharina Corp, ACT Test Panels LLC. Pure iron is much
harder to source despite being abundant. US sheet gauges: 26 = 0.455 mm, 25 = 0.531 mm, 20 = 0.912 mm, 19 = 1.062 mm.

**p5 Marking sheets for usage guidance.** (1) permanent ink marker, (2) laser surface marking, (3) laser surface
engraving. Mark purpose, build intent, build location and part number (if wanted), so people and cameras can tell where
it goes. Mark the face; do NOT mark the edge (it would block flux). Maximum engraving depth: 0.5 mm sheet → 5 µm;
1 mm → 10 µm.

**p6 Solenoid gauntlet.** Electric screwdrivers deliver 1.5–8 N·m (everyday handheld); 12–18 V drill/drivers reach
30–60 N·m. Hard with a solenoid motor in a handheld; idea: a gauntlet with multiple solenoids arrayed around the wrist,
the mechanical motor in front of the hand next to where torque is applied, a screw mount, and a trigger.

**p7 Solid-state batteries.** Sol-gel based Li-ion solid-state for the lightweight portable solution; Na-ion with
geopolymer for the heavyweight solution. Also define capacitor-oriented microchip dies and cells for energy and battery
management. Heavyweight candidate: NZSP (sodium zirconium silicon phosphate, Na-ion ceramic); can develop sol-gel or
geopolymer equivalents or just make the ceramic. Mid-weight option: polymer-ceramic composites (PEO + lithium salts +
ceramic particles); warning: only work at room temperature.

**p8** Lightweight candidate: LiPON (lithium phosphorus oxynitride), an established thin-film electrolyte usually
deposited by RF sputtering; a reference material for the PVD process. Microdriver chips: capacitor arrays for fast,
precise charge/discharge; handle variable input smoothly with transistor and die systems across a wide range of input
voltages.

**p9 Ball bearings.** Standard: mild steel. Heavy duty: high-carbon hardened steel. Stainless-equivalent:
chromium-coated high-carbon steel. Refining: (1) rough balls by pressing; (2) laser-cut similar or tougher sheet that
can be rolled into a tube and welded; before rolling, either blast with abrasives to embed them and make a sanding
surface, or laser-texture the steel itself into an abrasive surface; cut a hole for the balls to go in for sanding them
down. This is the core "flash removal" apparatus.

**p10** (3) Heat-treat the sanded balls. (4) Final grinding and lapping for roundness and dimensional consistency.
Also buy by exact metric size: McMaster-Carr (metric bearings, bearing balls), Bearings Direct (loose balls),
bearings.net; variety pack: Tasharina Corp.
