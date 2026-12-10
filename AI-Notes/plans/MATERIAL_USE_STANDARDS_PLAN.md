# Material-use standards (arc msd)

Dustin 2026-12-10: "I think we need a materials use standards dedicated module probably. And for that to be something we
interrelate when designing our parts. We will need cited years for when the standards came from and a source for those
standards."

## Progress

- **msd-0 BUILT 2026-12-10 (uncommitted).**
  - Module `modules/material_standards` with six row classes.
  - First set of standards seeded: 13 standards, 19 editions, 6 contexts and 7 requirements.
  - Three read-only analyses and solutions.
  - Material model: a `composition` section with `massFraction` values, where the direction is the element symbol.
    Stainless Cr/Ni/Mo windows are held as priors to verify.
  - Selftest `material_standards_selftest` passes 29/29. The manifest check shows only the two known pre-existing failures.

## 1. The model (msd-0)

| Row | What it is |
|---|---|
| `MaterialUseStandard` | the document: designation, issuer, kind (regulation / consensus standard / material specification / guideline / code), jurisdiction, home URL |
| `MaterialUseStandardEdition` | one dated edition: **year**, exact date when known, status (current / superseded / withdrawn / draft / unverified) **as of `status_checked`**, `supersedes_ref`, **source URL + what it states**, and `read_status` (full-text / excerpt / summary-only / not-read) |
| `MaterialUseContext` | where a material sits: food-contact, food-zone (implies food-contact), splash-zone, non-food-zone, incidental-food-contact, sealed-enclosure; optional pspp `ExposureScenario` ref for the environment |
| `MaterialUseRequirement` | one checkable demand: composition-min/max (element, mass %), property-min/max (vocabulary key), use-max/min (a stated use condition such as temperature_c), declaration, listed/prohibited, process, qualitative. It has `applies_json` (materials / tags / categories / all), a clause, the standard's own exemption, wording quoted or paraphrased, `edition_ref` = the edition the wording was **read** from, and `confirm_in_ref` = the current edition to confirm it against |
| `MaterialUseEvidence` | a supplier declaration, test report or registration on a material or a feedstock; it turns `needs-evidence` into `meets` |
| `MaterialUseAssignment` | **the part link**: any part row (`target_class` / `target_ref`: EngineeredItem, MechPartFamily, MechPartInstance ...) + material + context + use conditions + role |

The verdicts are derived and never stored. They are `fails`, `not-guaranteed` (the grade window straddles the limit), `unknown` (a value or use condition is missing), `needs-evidence`, `needs-review`, `meets` and `not-applicable`. The overall verdict is the worst of them. `no-requirements` means the seeded rows say nothing about this material here. It is not permission.

Analyses (all read-only, so they run lease-free):
- `msd-check-material(material, context, use_conditions)`
- `msd-candidates(context, tag, use_conditions)`, used by part design to list materials for a context
- `msd-check-assignment(assignment)`

## 2. Seeding rules (honesty)

- Every edition has a year and a source URL that states it, plus the date it was checked.
- Requirement wording comes only from an edition that was actually read, and often that is an older one. The selftest enforces both of these:
  - The NSF/ANSI 51 chromium floor was read from the 2009 tracking draft; confirm it in 51-2025.
  - The Food Code § 4-101.11 wording was read from the 2001 edition; confirm it in the 2022 edition.
- A standard whose text was not read gets edition rows only. That covers EU 1935/2004, EU 10/2011, EN 1672-2:2020, ISO 14159:2002 and the CoE metals resolution and guide.
- Material compositions are priors (VERIFY) until the ASTM A276-25 / A240-26 tables are read.
- Not legal advice. A `meets` verdict means the seeded rows agree; it is not certification.

## 3. What msd-0 says about the gear shortlist (food zone)

- **420 fails:** Cr 12–14 % is below NSF/ANSI 51's 16 % food-zone floor. Its cutlery/blade exemption is shown with the verdict.
- **440C, 430, 316, 316L and 304 meet the Cr floor.** Their overall verdict is `needs-review`, because of the Food Code wording checks.
- **Acetal:**
  - With no use temperature it is `unknown`.
  - Without a supplier declaration it is `needs-evidence`.
  - Above 121 °C it fails the copolymer use limit (250 °F).
  - A food-contact pom feedstock with a declaration on file meets.
- **Carbon steel in a sealed enclosure** gives `no-requirements`. The sealed-gearbox option moves the requirements onto the seals and lubricant: ISO 21469 for incidental contact.

**Element policy (D-orl-24, 2026-12-10).** The internal-policy standard `polari-element-policy` (edition 2026-12-10, source: the plan decision) has the context `any-use`, which every context implies, and one requirement: `no-molybdenum` (composition-max Mo 0 %), applied only to materials that hold a Mo value. Effect in a food zone:
- 316 and 316L now fail.
- 440C is not-guaranteed: its Mo is optional (0–0.75 %), so it needs a Mo-free heat.
- 420 fails on Cr.
- 430 and 304 need review.
Selftest 31/31.

## 4. Slices

- **msd-1, part-design link.** Proposed:
  - An `EngineeredItemFacet` aspect `material-use` under the mechanical discipline, pointing at the item's `MaterialUseAssignment` rows.
  - The mech part generators accept an optional `use_context` and return the `msd-candidates` answer beside the part.
  - The assembly checks fail a part whose assignment fails.
- **msd-2, read and seed the unread standards.** Add the EU 10/2011 declaration of compliance and overall migration limit, the 1935/2004 Art. 3 general requirement, EN 1672-2 / ISO 14159 material clauses, CoE metal release limits, and the NSF/ANSI 2 zone definitions, quoted from the read text.
- **msd-3, configured page** (no custom Angular). Shows standards with their editions, years and sources, and a check form over `msd-run-check-material` / `msd-run-candidates`.
- **msd-4, evidence intake.** Declarations attach to feedstocks (food-contact grades) and to supplychain price rows, with expiry.
- **msd-5, more domains** beyond food: potable water (NSF/ANSI 61), RoHS / REACH for electronics, and children's products. Each starts with editions, then requirements once read.
- **msd-6, ASTM composition read.** Replace the stainless priors with cited windows, and add C / Mn / Si / P / S where a standard checks them.

## 5. Decisions for Dustin

- **D-msd-1:** Is `MaterialUseAssignment` the right part link, a separate row per part × material × context? The alternative is a `use_context` field on the part rows themselves. The row approach keeps mech, engineered items and others untouched and lets one part carry several contexts.
- **D-msd-2:** Should `no-requirements` block a part in a food-adjacent context, or only warn? Proposed: warn, and block only on `fails`.
- **D-msd-3:** Which jurisdictions come first? msd-0 seeds US and EU editions but EU requirements only after reading them. Proposed: US first (NSF, FDA), EU next.
- **D-msd-4:** Should paid standards that cannot be read in full (NSF, ASTM, ISO) stay at excerpt or summary level with a `confirm_in` flag, or should copies be bought for the core ones (NSF/ANSI 51, ASTM A276)?

## 6. Related

- Ruling D-orl-23 (2026-12-10): nickel is not rare; chromium is handled like lithium. See `OPEN_ROUTES_LOCALIZABILITY_PLAN.md` §3.6, which covers the gear shortlist that prompted this arc.
- bizops `ComplianceRequirement` gates *selling* a product in a context; this arc gates *materials in a use*. The two stay separate, and a later slice can link a product's compliance to its parts' material-use verdicts.
