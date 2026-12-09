# One material model for every module (arc `mat`) — sub-plan A of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** built as claimed; selftests pass. For the furniture proof only the printing part of mat-4 is needed (slice dma-8, R-16); printed conditions exist only for `pla` and `petg`, spelled `printed-XY` / `printed-Z`. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

(Moved here from `~/mech-app/MATERIALS_UNIFICATION_PLAN.md`, which now only points here. Code paths refer to the econ
mech-app tree, `~/mech-app/framework`.)

Goal (Dustin, 2026-11-28): "a single material model for everything where only particular sub-objects need to be loaded
per module but the relation to the core material is consistent across them". Any part, profile, fitting or beam can be
made in any material defined anywhere, including our custom wax composites, plastic composites and bio-steel. Mech's
structural, mechanical and rendering properties become sub-objects of the overall definition. Migration and rework
are accepted.

## 1. What exists today (survey, file:line in the session notes)

Eleven material roots that don't know about each other:
- **MaterialsScienceMaterial (MSM)** (`materialsScience/materials_basis.py:115`): 41 rows, kebab names, identity only.
  Its properties live in `MaterialScaleDefinition.parameters_json`, with the unit in the key name.
- **materials_science `Material`**: 0 rows. Its property and resolution trees: 0 rows. RawMaterial: 31 rows.
  ReferenceMaterial: one class per material (PLA, PETG...). Formulation / FormulationComponent: 0 rows.
- **MechMaterialOption** (53 rows): `properties_json {value, unit, provenance}`, E in GPa. Only 1 of 53 links to MSM.
- **MagneticMaterialOption** (33 rows): the same shape, but E is in MPa. 4 link to MSM.
- **Appearance**: RenderingMaterial (mech, 0 rows), Material3DDefinition (20), MaterialPhaseAppearance, and the
  finish profiles in `material_finish_binding`.
- **Process**: CastingMaterialThermalProfile, MasterFeedstockDefinition, WaxFeedstockDefinition, ThermalProcessingProfile,
  DeviceMaterialDefinition (all 7 of its material names resolve to nothing), PrintProfile (free text).
- **FEM**: the solver is isotropic 2-D and takes only E and nu. Its callers read MagneticMaterialOption
  `youngs_modulus_mpa`. No mech row reaches FEM.

## 2. Target model

```
MaterialsScienceMaterial  (THE core: one row per material; kebab name; identity, kind, category, aliases)
 ├─ MaterialConstituent      constituents of a mixture or composite: constituent_ref (another core material), role
 │                           matrix|fibre|filler|additive|coating, volume/weight fraction, form (fibre length, orientation)
 ├─ MaterialSection          one per (material, section, condition): section ∈ physical | elastic | strength |
 │                           tribology | thermal | electrical | magnetic | appearance | process:<kind> | environment |
 │                           sourcing; model (e.g. isotropic | orthotropic | transversely-isotropic); condition
 │                           (temper T5/T6, printed-XY, 50% RH, finish 'anodised-black', ...); completeness and status
 │   └─ MaterialPropertyValue  one value: property key (vocabulary below), value or range, canonical SI unit, direction
 │                             (1/2/3, L/R/T), temperature, basis cited|measured|derived|knob|undetermined, source
 └─ (module facets, by name)  MechMaterialOption, MagneticMaterialOption, and Casting/Wax feedstock rows keep only
                             module-specific facets (roles, preferences, realization) plus `material_ref` to the core.
                             Their properties_json becomes a mirror, then is retired after parity (Dustin's call).
MaterialPropertyMeaning   (exists) becomes the vocabulary: key, section, canonical unit, accepted aliases with
                          conversion (youngs_modulus_gpa / _mpa / youngsModulus Pa -> elastic.E_Pa), meaning
```

The engine is pure python, wrapped as analyses, in materialsScience:
- `material_view(manager, material, sections, condition)` returns per-section values in canonical SI with their basis.
- `require(...)` refuses honestly, naming each missing property and its section.
- `derive(...)` fills gaps from constituents (Voigt/Reuss, Halpin-Tsai for fibres) and tags them `derived`.

Each module loads only its sections:

| module | sections |
|---|---|
| mech | elastic, strength, tribology, appearance, physical |
| magnetics | magnetic, elastic, physical |
| casting | process:cast, thermal |
| waxprint | process:fdm-wax, thermal |
| printing_suite | process:fdm |
| FEM | elastic, thermal |

**Assigning a material to anything** (beam, fitting, part): `material_ref` points at the core material. The process
the part needs (extrude, pultrude, print, cast, machine) must exist as a `process:<kind>` section for that material, or
the check refuses and names it. Properties come from `material_view`; missing ones refuse, or are derived and tagged.

## 3. Slices (each with parity selftests; nothing removed without a tested replacement)

- **mat-0** vocabulary: MaterialPropertyMeaning gets a section, a canonical unit and unit-aware aliases. This also
  closes the GPa vs MPa split.
- **mat-1** core sub-objects (MaterialConstituent, MaterialSection, MaterialPropertyValue), the material_view /
  require / derive engine and analyses, and a selftest.
- **mat-2** migrate mech: 53 options get core rows (kebab names, snake aliases) and their values become sections.
  Parity: material_view == the old properties_json for every key. Fill msci_material_ref on all of them.
- **mat-3** migrate magnetics (33 options), appearance (RenderingMaterial, Material3D, finish profiles) and the
  MSM scale-row L0 values.
- **mat-4** process sections: printable reference classes, MasterFeedstock, WaxFeedstock, CastingThermal,
  ThermalProcessingProfile, DeviceMaterial. Fix the 8 dangling names (brass, tool-steel, aluminum-6061, zinc-metal...).
- **mat-5** composition: MSM composites get structured constituents, from scale-row parameters and the standard
  composites. Link to Formulation. Rules-of-mixtures derivation.
- **mat-6** FEM: `composition.data_refs.material_prop`, motor_stress and fem_field read through material_view.
  fem_engine gets an orthotropic plane-stress/strain constitutive path (isotropic results unchanged).
- **mat-7** new materials:
  - wood/PP (item KH 8, anthracite = finish);
  - wood/PE (WFC 8);
  - glass/PU pultruded (80/20 FRP);
  - 304, 316L;
  - 6060-T66, 6063-T5/T6, 6105-T5;
  - S235/S355/SPHC;
  - PA-GF30;
  - printed PLA/PETG (layer direction).
- **mat-8** assignment: beams, fittings and parts take material_ref with the process check; mass and EI come from the
  view; page tables.
- **mat-10** (Dustin, D-mat-5) retire the mirrored properties_json and the 0-row `Material` trees. (Renumbered in
  review R1: mat-9 is the coverage slice in §5.)
- **mat-11** interactions between materials (2026-11-29; structure only, see §5 mat-11). Dustin: physics inputs for
  assembly steps "should be based on material properties, we already have an accountability system for credibility
  levels for properties based on how they are made", and "they should be based on the material property object and
  something that is derived as a physics interaction, perhaps relational material interactions of different kinds of
  physics can be something we record and materials can use those relational objects to derive more detailed
  interaction physics over time, but self-interactions of a material against itself should be inherent material
  properties I believe." Scope ruling the same day: "do not focus too much on flushing that out right now though ...
  just keep it in mind for data structuring."

## 4. Decisions for Dustin

- **D-mat-1 (decided 2026-11-28: yes)** core class: keep `MaterialsScienceMaterial` as the one core (41 rows, already the working root), and
  mark materials_science `Material` (0 rows) superseded. Recommended.
- **D-mat-2 (decided 2026-11-28: section + value rows)** sub-object shape: section rows + value rows keyed by the vocabulary (recommended: one schema for every
  module, values carry basis/condition/direction), vs one typed class per section.
- **D-mat-3** canonical names are kebab-case; old snake/opt ids become aliases.
- **D-mat-5** when to retire the mirrored `properties_json` (mat-10): his call, after parity is proven everywhere.
- **D-mat-6** (mat-11, open) naming and placement: (a) class name `MaterialInteraction` (sub-object family) vs
  `MaterialsScienceMaterialInteraction`; (b) a non-default contact state of a SELF interaction lives in the section
  condition (`carbon-steel#tribology@rolling`, combined `printed-XY+lubricated`), while pair rows carry it in a `state`
  field; (c) plan-knob friction tags migrate as basis `knob` (material_core's `basis_of()` maps the same tag to
  `cited`, which overstates it; both grade provisional because they are priors).
- **D-mat-4** core seeds move from the hard-coded tuples in polariServer.py to a materialsScience seedPairs manifest
  entry.

## 5. Progress (2026-11-28)

- **mat-0 done.**
  - `materialsScience/material_vocabulary.py`: about 70 canonical keys, each with a section, an SI unit and unit-aware aliases.
  - MaterialPropertyMeaning gains section, canonical_unit, directional and unit_aliases_json. Seeds are merged;
    existing rows are upgraded additively (schedule_persist, no direct DB writes).
- **mat-1 done.**
  - `materialsScience/material_sections.py`: MaterialConstituent, MaterialSection, MaterialPropertyValue. They are
    registered in polariServer defClassList and seed tuples.
  - MSM gains aliases_json.
  - `materialsScience/material_view.py`: resolve, view, value, require, derive (Voigt/Reuss/Halpin-Tsai),
    fem_elastic, normalize_properties, section_seed_rows.
- **mat-2 done (mech).**
  - `mech/custom/material_core.py` contributes 66 core materials (the 53 migrated plus 13 new), 331 sections and
    697 values through mech's seed pairs.
  - msci_material_ref is filled on all 53 options. MSCI_REFS = CORE_NAMES; the seed was regenerated by build_seed.
  - Parity: `mech/custom/material_core_selftest.py` checks every numeric property, converted, and every alias.
- **mat-6 partly done.**
  - `fem_engine.solve_elasticity_2d(orthotropic={E1,E2,nu12,G12,[E3,nu13,nu23],angle_deg})`, plane stress and
    plane strain. Isotropic results are unchanged.
  - `composition.data_refs.material_prop` falls back to the core model, and condition values come from the core.
  - **Done with mat-3:** motor_stress (`_prop`, via `magnetics.custom.material_core.option_value`) and tensormath
    (`tensor_ops.fem_case_solution`, `fem_field.seed_field_rows`) read through `material_view.facet_value`, core
    first, the option row when the core holds nothing. Mirror phase: only a value the option itself contributed is
    taken. Parity: `motors.motor_stress_core_selftest` (198 reads; failure_criterion x 33, load_cases x 4,
    part_stress x 22 unchanged) and `tensormath.fem_field_core_selftest`.
- **mat-3 done (magnetics, appearance, L0 values).**
  - `magnetics/custom/material_core.py` + `magnet_core_seed.py` (manifest seedPairs): 33 options -> 32 cores
    (23 new, 9 reused: geopolymer-ferrite, sol-gel-ferrite, ferrite-ceramic, wax-ferrite, sol-gel-silica, geopolymer,
    alumina-ceramic, galvanized-bio-steel, mech's ndfeb). 216 entries: 191 numeric, 24 text, 1 declared n/a.
  - All values are priors; source `magnetics MagneticMaterialOption <id> (<tag>)`. msci_material_ref is filled on
    all 33. opt-alumina is corrected from alumina-geopolymer to alumina-ceramic.
  - Where the reused core's default state is another contributor's (L0 values, or mech's ndfeb), the option's
    section sits under condition = its id. The new field `MagneticMaterialOption.msci_condition` records it, and
    value / fem_elastic read it first. This applies to 4 options: fired-ferrite-ceramic, ndfeb, plain-geopolymer,
    alumina.
  - Parity: `magnetics.material_core_selftest`.
  - `materialsScience/scale_l0_values.py`: 14 L0 rows -> 57 values (32 ranges, 24 converted).
    - Composition facts, nulls, a reference material and a unit-less value are skipped, each with its reason (22).
    - Conditions: xerogel / aerogel / densified / porous, soft-grades / hard-grades, bulk-stand-in, process@cure /
      sol-gel.
    - Parity: `selftest_scale_l0_values`.
  - Appearance:
    - `materialsScience/material_appearance.py`: of 59 Material3D rows, 9 depict a substance (finish / phase =
      condition) and 50 are declared display colours. New cores: water-ice and lead. Material3DDefinition gains
      msci_material_ref / msci_condition, filled on seeded copies.
    - `mech/custom/material_appearance.py`: 5 resolve_render finishes (6061 brushed / polished / anodised-black,
      304 brushed / polished), and the 2 cited property profiles under condition = the profile id.
    - RenderingMaterial has 0 rows; `rendering_material_sections` maps future rows.
  - Coverage: soft-magnetic-core, permanent-magnet, core-loss, failure-criterion added; electrical-conduction
    accepts electricalConductivity.
- **mat-4 done (process sections, dangling names).**
  - Process sections (condition = the process): `fdm-print` (existing), `casting`, `lost-wax-cast`, `wax-print`,
    `melt-process`. On a material another module owns, a contributor's physical / thermal values sit under its
    process name as condition; its mirror row records it in the new `msci_condition`, read first by `value`.
  - `mech/custom/material_printing_more.py`: the Nylon / TPU / PHA reference classes -> process@fdm-print of pa6
    (default grade PA6; 'nylon' is not an alias), new `tpu` (Shore 95A, not merged with tpu-mdi / tpu-tdi) and new
    `pha`. 24 values + TPU hardness and elongation; all undetermined priors. Parity:
    `mech.custom.material_printing_more_selftest`.
  - `casting/custom/material_process.py` (rides seed_casting): 2 CastingMaterialThermalProfile + 5
    MasterFeedstockDefinition rows -> 63 values (48 numeric, 15 text; 5 zero columns = not stated, left out).
    New cores: machinable-wax, wax-filament, jojoba-oil. MasterFeedstockDefinition gains `material_ref`. Parity:
    `casting.material_process_selftest`.
  - `waxprint/custom/material_process.py` (WAXPRINT_CORE_SEED_PAIRS): 4 WaxFeedstockDefinition + 8
    DeviceMaterialDefinition rows -> 75 values. A blend is its own core (mvw-natural-blend, carnauba-rich-blend,
    candelilla-blend); beeswax-pure is beeswax. New cores: tool-steel, borosilicate-glass, pei.
    WaxFeedstockDefinition gains `material_ref`. Parity: `waxprint.material_process_selftest`.
  - `materialsScience/material_process_seed.py`: 23 ThermalProcessingProfile rows -> meltingPoint / smokePoint
    (+ meltFlowNote). Fillers declare meltingPoint not-applicable; the 400 C inert smoke point is a knob.
    18 profile names had no core and are now cores (grog-1um, pine-rosin ...; old names and RawMaterial ids are
    aliases). zinc-metal is a new core. `thermal_windows.profiles_from_core` rebuilds the gate's input from the core
    (equal for all 23).
  - Dangling names: brass and aluminum-6061 were already aliases (mat-2). tool-steel, borosilicate-glass, pei,
    zinc-metal, the 18 profile names and graphite (= graphite-powder) now resolve. Casting stage names
    geopolymer-slurry and plastic-clay are fill states, not core materials. The scan is in
    `materialsScience.selftest_material_process`.
  - `material_view.FACET_CLASSES` adds the four process tables, so their row names resolve. Vocabulary: 13 process
    keys and smokePoint. solidificationShrinkage now means linear, as both casting rows state.
  - Coverage: wax-auger-printing, lost-wax-master and melt-processing-window added. Of 31 graded pairs:
    - 24 moved from invalid / unknown to provisional (priors);
    - 3 became valid: the melt-processing window of beeswax, carnauba-wax and pine-rosin (cited notebook values);
    - 4 were already provisional and are unchanged (pla, petg, abs and asa for fdm-printing).
  - Not done: asa stays out of printing_suite PRINTABLE_FEEDSTOCKS. The pipeline matches casting-chain mold
    materials and reads nothing from the core; no ASA master feedstock or lost-wax-cast section exists. The
    printable reference classes gain no field (no rows).
- **mat-5 done (composition, rules of mixtures).**
  - MaterialConstituent rows: 15 materialsScience (beeswax-carnauba-blend 0.8/0.2 vol from its L0; the four
    ferrite / alumina composites from their FEM models' inclusion fraction, basis knob, matrix = complement;
    ferrite-ceramic, nanoparticle-wax-composite and CNT record the stated filler only; galvanized-bio-steel
    unquantified). 6 waxprint: MVW 0.70 / 0.10 / 0.175 / 0.025 by mass, beeswax the balance.
  - No Formulation rows exist to link (0 seeded).
  - `material_view.rule_of_mixtures`: density (linear), E Voigt (upper) / Reuss (lower) with every input, mass ->
    volume fractions through densities. It refuses an incomplete sum and never replaces a stated value.
    `refresh_derived` (solution `mech-run-material-derive`) writes derived values only where none is stated.
    Hand check in `selftest_material_process`.
  - Today it writes one value: glass-pu-pultruded density. The rest refuse, naming the constituent density or E
    they lack.
- **mat-7 done for the mech list.**
  - wood-pp-composite (KH 8, anthracite = appearance condition)
  - wood-pe-composite (WFC 8)
  - glass-pu-pultruded (80/20 FRP, orthotropic derived)
  - stainless-304 / stainless-316l
  - aluminium-6060 (T5, T66), 6063 (T6), 6105-t5
  - steel-s235 / s355 / sphc
  - pa6-gf30 (dry / conditioned)
  - PLA / PETG printed-XY / printed-Z (knobs)
  - Values marked `is_prior` carry a "verify against the table" note.
- **mat-8 done for extrusions.** Profiles, beams and fittings take any core material plus a process; mass and E*I
  come from the material; the process route is reported. Material pickers are on /display/mech-beams.
- **Next:**
  - mat-3 follow-ups: Steinmetz coefficients (core-loss is invalid for all 33 options); aliases for reused
    materialsScience cores (they resolve through the facet today); wax RawMaterial L0 values (not scale-row params).
  - mat-4 / mat-5 follow-ups:
    - Casting fill-state priors (FILL_MATERIAL_PRIORS pot life) are not yet values.
    - Constituent densities and E for the ferrite / wax composites: RoM refuses until they are held.
    - The process readers still read their mirrors; switching them to `facet_value` is the next step, as
      motor_stress did.
  - Then flip the option tables to core-first and retire properties_json (D-mat-5).

### mat-9 coverage (2026-11-28; Dustin: "not everything has to exist for a material definition, but we do need to track everything not accounted for")

- **Every vocabulary property of every material is one of three states:**
  - held (with its basis);
  - not-applicable (declared: a value of kind `not-applicable`, or a MaterialSection with status `not-applicable`, with
    the reason in its notes);
  - unaccounted (a gap, listed by section).
- **MaterialPhysicsRequirement rows** state what each physics needs: 20 seeded, including linear-elastic (iso and
  orthotropic), thermal, thermoelastic, strength, fatigue, magnetostatic, electro, casting, fdm-printing, extrusion,
  rendering-pbr, fire and hazard. A slot lists alternatives, the preferred one first.
- **`materialsScience/material_coverage.py`** grades a material against a physics:
  - valid: trusted values;
  - provisional: derived / knob / prior / stand-in values, each listed;
  - invalid: missing properties, named;
  - excluded: declared not-applicable.
- **`assert_valid()`** is the program gate. `fem_elastic` returns the grade, and refuses when elasticity is declared not
  applicable. Extrusion material checks report it too.
- **`refresh_coverage`** (solution `mech-run-material-coverage`) writes MaterialCoverage rows per material, physics and
  held condition, plus a `<material>@*` row listing the gaps. Page: `/display/materials`.
- **Declared n/a so far:** coatings and additives have no bulk elastic / strength section; glass-PU pultrusion has no
  casting / fdm / extrusion route.
- **First full grading (66 mech-contributed materials):** mostly provisional (textbook priors) or invalid for thermal,
  printing, casting and rendering. Those values live in the tables mat-3 / mat-4 migrate.

### mat-11 interactions (2026-11-29; data structure only, by Dustin's scope ruling)

- **Model.** A material against ITSELF is an inherent property: `frictionStaticSelf` / `frictionKineticSelf` in its
  tribology section (vocabulary, condition = the material state such as `printed-XY`; a non-default contact state is
  appended, `@rolling`). Two materials are a relational `MaterialInteraction` row (materialsScience/material_interaction.py,
  registered in polariServer like the other core rows): pair stored sorted (`material_a_ref <= material_b_ref`,
  conditions follow their material), one `kind` of physics and one `property` per row, `state`, value / range / text,
  unit, `basis`, `is_prior`, `source`, `derivation_json`, notes. Name `<a>~<b>#<kind>:<property>[@<ca>|<cb>][[<state>]]`.
- **Kinds** (`material_vocabulary.INTERACTION_KINDS`, open): friction (mu_static, mu_kinetic: populated), restitution,
  adhesion, thermal-contact, galvanic, mold-metal (documented, no data).
- **Reader** `material_view.interaction(manager, a, b, kind, property=None, condition_a='', condition_b='', state='')`:
  (a) a == b in one condition -> the self property; (b) the pair row, order-independent, most specific conditions
  first, state exact; (c) derived: no rule implemented, `derived` is always False for now; (d) value None and a named
  gap. Credibility uses material_coverage's own rule (TRUSTED, prior, condition fallback -> provisional; missing -> invalid).
- **Data.** mech's 65 `friction_json` entries migrated with their existing basis (mirror kept; parity in
  `selftest_material_interaction`): 9 self entries -> 18 self values, 56 pair entries -> 40 pairs (80 rows; 16 entries were
  the same pair written from the other side, all agreeing). All are priors, so all grade provisional. PLA on PLA,
  stainless on PLA: named gaps.
- **Later work** (not started): cite better friction values (PLA on PLA printed, PLA on steel, steel thread in PLA,
  steel on steel) under the licence rule; derivation rules (only cited ones, inheriting the weakest input's
  credibility); coverage reporting of interactions per material; other kinds (thermal contact conductance, galvanic
  tables, casting mold-metal, electronics contact resistance, magnetics); switching the remaining mech friction readers
  (motion_runs, joint_fastening, beam_splice, contact_forces) to `interaction()`; the `frictionTable` /
  `frictionCoefficient` mirror retirement (mat-10, Dustin's call).
