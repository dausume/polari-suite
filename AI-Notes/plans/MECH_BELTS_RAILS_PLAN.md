# Belts, pulleys, chains and rails as dedicated modules (arcs mbl + mrl)

Dustin, 2026-12-12: "Should we perhaps have something dedicated to belts and pulleys. All of these look like valid
things we need, especially the pulleys and belts and rails, it may be worthwhile to look for more broad open standards
of those while we are at this and try to pull more of those in all at once."

## 1. What exists (survey 2026-12-12)

- **mech:**
  - GT2 belt rows: 6 / 9 mm wide, 1000 / 2000 mm long;
  - GT2 pulley rows: 16T / 20T, 5 / 8 mm bore;
  - belt analyses in mech/custom: belt_drive (two-pulley GT2 pitch-line), belt_duty, belt_motor, belt_search;
  - MGN7 rail and its mount pattern, LM bushings, V-wheels, 2020 / 3030 extrusion;
  - bench_rail_interfaces.
- **gears:** gear types, meshes, trains, kinematics and planetary (its own module).
- **mech_screw:** lead / ball screws, threads.
- **Arms surveyed** (ROBOT_ARM_STANDARDS_PLAN.md) need, beyond these: HTD3M, T5 16 mm, MGN7C carriages, 6 mm rods,
  4040 / 6060 extrusion, flanged idler bearings.

## 2. Shape (proposed; adopt by judgement)

- **mech_belts:** synchronous belt profiles, V / ribbed / flat / round belts, roller chain, and pulleys / sprockets /
  idlers as profile-family rows. Each family holds its profile geometry, standard widths, lengths and tooth counts,
  minimum teeth, and rating method, all with sources.
  - Parametric pulley and sprocket generators come from openly licensed generators only.
  - The belt-length and drive analyses move here from mech.
- **mech_rails:** profile rail guides (MGN / MGW / HGR / HGW...), round shafts + linear ball bushings + supports,
  V-slot wheels on extrusion, drawer slides, dovetail / crossed-roller slides.
  - Load ratings (C, C0, moments) and the rated-life formula, so a rail is checked like any part.
  - Interchangeability across makers is recorded.
- **Old code stays until a tested replacement exists.** mech's belt analyses keep working, and its GT2 / MGN7 rows get
  aliases into the new families (object-rename arc, queued migration) rather than a hard move.
- **Licensing:** dimensions with citations from any source; designs and generator code only under open licences;
  profiles under patent only once the patent is past its full term (e.g. GT2 / PowerGrip GT: check).

## 3. Evidence

- research_notes/transmission_belts_pulleys_chains.md
- research_notes/linear_motion_rails_guides.md

## 3a. Rulings (adopted by judgement 2026-12-12, D-mbl-1..4)

- **D-mbl-1 Generic names:** rows use generic profile codes (2M curvilinear, T5, 5M, 08B). GT, HTD, PowerGrip, Micro-V
  and Taper-Lock are Gates / maker trade names and stay aliases only.
- **D-mbl-2 Tables verbatim:**
  - the research seed blocks are copied unchanged into code-owned rows;
  - a second source for the same size is a second row (suffix -b), never merged or averaged;
  - OCR? tables need a digit check before being treated as exact.
- **D-mbl-3 Pulley minimum vs idler rule:** a pulley's minimum teeth comes only from a stated pulley minimum
  (min_teeth) or the ISO 606 sprocket range, never from the idler rule. For GT2 / HTD no pulley minimum is held, so
  the verdict is unknown.
- **D-mbl-4 Patents:** GT-like curvilinear tooth patents found are past full term (US 4,515,577 2002; US 4,605,389
  2005; HTD US 3,756,091 ~1990), per Google Patents estimates. A one-time USPTO check is owed (as D-msj-1).

## 3b. Findings the checks now make

- **Idlers:** a 10 mm smooth F623 idler running on the tooth side of a 2 mm curvilinear (GT2) belt is below Gates'
  smooth-idler rule (25.5 mm). The common printer practice fails mbl-drive-check, so existing designs using it should
  be re-checked.
- **MGN7 at 200 mm** (the MSG gripper's long rail) has no hole layout meeting E_min 5 <= E <= P/2 = 7.5. E_min is
  third-party evidence (NopSCADlib); HIWIN does not print it.
- **HIWIN ratings change by edition** (HGH15CA C 11.38 kN in 2005, 14.7 kN in 2023), so each row keeps its edition.

## 3c. Open

- **D-mbl-5 (RULED by Dustin 2026-12-12): curvilinear pulley grooves are self-made, not bought.** Dustin: "no we are
  not buying it. We are only going to use either open source or expired patents that we adapt to our use".
  - ISO 13050 is a sold, copyrighted standards document, not open. The profile itself is free to implement: its
    dimensions are facts, and the tooth-form patents have expired (D-mbl-4).
  - We generate grooves from the open rack parameters already held (h, H, r0, r1, rs per profile; FreeCAD Gears
    workbench GPL-3.0 and Gates figures).
  - We prove them by test: print pulleys, mesh real belts, and measure fit, backlash and wear.
  - Rows carry evidence I / D until those tests pass, then a test-result basis.
  - Paid standards (ISO 13050 and the like) are not bought or used, not even to cross-check. Open sources and expired
    patents only.
- **Not held:**
  - pulley minimum teeth for GT / HTD;
  - power and tension rating;
  - chain length and chain power;
  - THK / NSK / Misumi / Bosch block tables;
  - T-nut tables;
  - V-wheel load ratings.

## 3d. Correction: primary open basis (Dustin 2026-12-12)

Dustin: "the whole point of this project is an open source economy, we have to have primary open source options for
everything" (and: open source or expired patents adapted to our use only; no paid standards).

My research brief for mbl-1 / mrl-1 said dimensions were usable "from any source with citation". That breaks the
rule. Audit of the merged rows (be70a373):

| module | rows | open basis | catalogue / no-licence only |
|---|---|---|---|
| mech_belts | 96 | 19 open + 7 open-and-catalogue | 32 catalogue (Gates, BRECOflex, Optibelt, Pfeifer, Texas Belting, Tameson); 26 law.resource.org IS copies (no open licence); 12 derived / other |
| mech_rails | 159 | 40 (NopSCADlib, BOSL2, bd_warehouse, OpenBuilds, ExtrusionWB) | 109 catalogue (HIWIN, THK, Samick, Ewellix, Misumi, Accuride) |

**Source classes:**
- **Open (primary allowed):**
  - S-NOP NopSCADlib GPL-3.0; S-FCG FreeCAD Gears GPL-3.0; S-BDW bd_warehouse / cq_warehouse Apache-2.0;
  - BOSL2 BSD-2; MCAD LGPL / CC BY-SA;
  - ExtrusionWB and FastenersWB LGPL-2.1; openscad-v-slot and eraga vslot wheels MIT; OpenBuilds CC BY-SA 4.0;
  - S-WIKI-RC Wikipedia CC BY-SA;
  - our own math (PD = z p / pi, OD = PD - 2 PLD, sprocket PD = p / sin(180 / z), the rail E rule as geometry).
- **Expired patent (primary allowed once cited):** HTD US 3,756,091; curvilinear US 4,515,577; tractrix US
  4,605,389.
- **Not open (secondary reference only, like the commercial checklist):**
  - catalogues: S-LPP / S-HDV Gates, S-BRECO, S-OND, S-OPTI-STD, S-PFE, S-TXB, S-TAM, HIWIN, THK, Samick, Ewellix,
    Misumi, Accuride, Motedis;
  - other: RS listings, iTeh samples, S-DROF;
  - S-IS* (BIS copies on law.resource.org: readable, but no open licence).

**mbl-1b / mrl-1b, adopted by judgement:**
1. Every reference row gets a basis: primary-open | expired-patent | derived-math | catalogue-reference. The
   per-source classes are as above.
2. Checks use only primary rows by default. A catalogue-reference row is shown as a secondary cross-reference,
   flagged, and never gives a pass on its own.
3. Re-base from open sources:
   - mech already vendors NopSCADlib: MGN rails, LM bushings, SK / SCS / SBR, GT2 / T5 / T2.5 belts and pulleys;
   - FreeCAD Gears: GT / HTD rack parameters;
   - the expired patents: HTD, curvilinear and tractrix tooth geometry, read from the patent drawings and claims;
   - Wikipedia: the ANSI roller chain table;
   - bd_warehouse: keys and sprockets.
4. **Values with no open source become math definitions we write ourselves** (Dustin: "more math definitions to
   flush out"):
   - load ratings C / C0 for ball guides and bushings, from published contact-mechanics theory (Hertz;
     Lundberg-Palmgren, published science) applied to our own geometry, proven by test;
   - V-belt and ribbed groove geometry from first principles;
   - belt tooth shear and power ratings from material data plus test.

   Until then those values are unknown, never borrowed from a catalogue.

### D-mbl-6 (RULED, Dustin 2026-12-12): "remove the not open ones completely"

This supersedes the "secondary reference" idea in mbl-1b point 2 above. Catalogue, distributor and no-licence data is
**removed**, not kept as a flagged cross-reference. A value with no open source stays unknown until our own math
replaces it.

**What mbl-1b / mrl-1b did (built 2026-12-12, branch econ/mbl1b-20261212):**
- **Belts.** Live rows are now 57, from:
  - FreeCAD Gears timinggear.py, vendored at 1c27042 (GPL-3.0): G 1.5-8M and H 3/5/8M;
  - NopSCADlib belts.scad / pulleys.scad: T2.5 / T5 / GT strips, 16 pulleys and idlers;
  - Wikipedia: ANSI chain;
  - bd_warehouse: keys and flanged idlers;
  - our PD / OD math;
  - open generators.

  The 76 old rows with no open basis are emptied stubs.
- **Rails.** Live rows are now 74, from:
  - NopSCADlib rails.scad: MGN5-15, SSR15, HGH15/20 and 11 carriages;
  - NopSCADlib linear_bearings.scad: 17 LM bushings;
  - SK / SCS supports;
  - V-slot / T-slot (NopSCADlib, ExtrusionWB LGPL, bd_warehouse);
  - V-wheels (MIT, OpenBuilds CC BY-SA);
  - open generators.

  The 121 old rows are emptied stubs. Brand names remain only as compatibility notes, never as a value source.
- **Stubs.** Seeding never deletes, so a row an instance already holds converges to an empty stub: family
  `removed`, data `{}`, no source. The checks ignore stubs.
- **Checks now:**
  - **Pulley PD / OD:** kept, open.
  - **Minimum teeth and idler rules:** unknown. The Gates 25.5 mm smooth-idler rule and the BRECOflex T5 minimum
    are gone.
  - **Rail length:** our rule on NopSCADlib P / Emin. As many holes as fit, centred; no upper E limit held. MGN7
    200 mm is now 13 holes at E 10 mm, where the old HIWIN E <= P/2 rule said no valid layout.
  - **Life:** exponent 3 / 3.33 from Wikipedia (CC BY-SA). No open C is held for any guide, so life is unknown.
- **Owed (our own math):**
  - load ratings from Hertz / Lundberg-Palmgren theory on our own geometry;
  - minimum pulley and idler size from belt bending;
  - tooth shear and power ratings;
  - V / poly-V grooves;
  - patent tooth geometry;
  - all proven by test.

## 4. Phases

- **mbl-1 (built and merged be70a373, 2026-12-12):** 96 reference rows, mbl-pulley + mbl-drive-check, page
  /display/mech-belts; selftest 16/16. Was planned as: families + seed rows (synchronous, V / ribbed, chain), with pulleys / sprockets from formulas.
- **mbl-2:** move the belt drive analyses here, behind aliases; generators.
- **mrl-1 (built and merged be70a373, 2026-12-12):** 159 reference rows, mrl-life + mrl-rail-length, page /display/mech-rails;
  selftest 13/13. Was planned as: rail families + rows with load ratings and life check.
- **mrl-2:** carriage / bushing / wheel geometry generators, and fit checks against arms and gantries.
