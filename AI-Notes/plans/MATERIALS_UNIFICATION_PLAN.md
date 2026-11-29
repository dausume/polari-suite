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

## 4. Decisions for Dustin

- **D-mat-1 (decided 2026-11-28: yes)** core class: keep `MaterialsScienceMaterial` as the one core (41 rows, already the working root), and
  mark materials_science `Material` (0 rows) superseded. Recommended.
- **D-mat-2 (decided 2026-11-28: section + value rows)** sub-object shape: section rows + value rows keyed by the vocabulary (recommended: one schema for every
  module, values carry basis/condition/direction), vs one typed class per section.
- **D-mat-3** canonical names are kebab-case; old snake/opt ids become aliases.
- **D-mat-5** when to retire the mirrored `properties_json` (mat-10): his call, after parity is proven everywhere.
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
  - Still to do: motor_stress and tensormath fem_field read MagneticMaterialOption, waiting on mat-3.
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
  - mat-3: magnetics 33 options, appearance (RenderingMaterial / Material3D / finish profiles), MSM scale-row L0 values.
  - mat-4: process rows (casting, waxprint, printing) and the still-dangling names (tool-steel, borosilicate-glass,
    pei, zinc-metal).
  - mat-5: composite constituents for the materialsScience composites and wax formulations.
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
