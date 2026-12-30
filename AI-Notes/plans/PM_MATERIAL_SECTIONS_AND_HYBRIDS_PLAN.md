# Permanent-magnet materials: sections, Fe16N2, hard–soft hybrids (arc pms)

2026-12-22 · framework worktree branch `motor-families-taxonomy` (local, unpushed)

## Rulings from Dustin (2026-12-22)

- Sintered hexaferrite is, for the most part, the only viable abundant permanent magnet today. Others meet the physics definition but are not yet viable.
- Permanent-magnet materials, switched-reluctance core materials and soft-magnetic core materials are each their own section.
- **Sections are a filing, never a gate.** A material outside its home section is used wherever its physics checks pass. A weaker material that is easier to make stays a full candidate, because some communities can make it when they cannot make the stronger one.
- Explore Fe16N2.
- Explore hybrids of SRM (soft) and PM (hard) materials, aligned and nanocomposite, to see whether they improve the magnet.

## pms-1 (built)

| What | Where |
|---|---|
| New sections `switched-reluctance-core` and `hybrid-magnetic`. `reference` is now only a flag (`is_reference_only`) and no row is filed under it. | `magnetics/objects/magnet/_shared.py` |
| Re-filed rows: NdFeB and the PM ring go to hard-magnetic; electrical steel and carbonyl iron go to switched-reluctance-core; the exchange spring goes to hybrid-magnetic. The family is code-owned (`_converge=('family',)`), so existing databases follow. | `magnet_seed.py`, `polariServer.py` seeding |
| Measured rows: `opt-fe16n2-sps-bulk`, `opt-sfo-bonded-aligned`, `opt-sfo-fe-dipolar-bonded` | `magnet_seed.py`, `material_core.py`, magnetic-class profiles |
| Cited SrFe12O19 intrinsics: B_s 0.48 T (was an uncited 0.45), K1 0.355 MJ/m³, M_s 74.5 Am²/kg, (BH)max ceiling 45 kJ/m³ | `opt-srfe12o19` |
| New vocabulary terms `massSaturationMagnetization` and `anisotropyConstantK1` | `materialsScience/material_vocabulary.py` |
| Hybrid ceiling analysis `magnetics-hybrid-bound` | `magnetics/custom/hybrid_bound.py` |
| Cards record each material's section (`magnet.section`, `steel.section`); nothing is refused because of it | `dspm.py`, `rsrm.py`, `axf_srm.py` |
| Selftest `magnetics/hybrid_bound_selftest.py` | 27 checks |

## Sources and licence verdicts

The downloads were read as untrusted text.

| Paper | Licence | Used |
|---|---|---|
| Topical review, J. Phys. D 54 (2021) 303001 (arXiv 2309.15680) | CC BY 4.0 | yes: Table 1 intrinsics; isotropic ≤ ~10, anisotropic 33.0–41.8, La-Co up to 44 kJ/m³; SiO2 1–1.8 wt% raises coercivity (Kobayashi 2013, via the review); CaO aids density but grows grains; platelets self-align under uniaxial pressing (shape-induced orientation, M_r/M_s up to ~0.9) |
| Grigoras et al., Crystals 15 (2025) 969 (Fe16N2, spark plasma sintering) | CC BY 4.0 | yes |
| Nanomaterials 13 (2023) 2097 (PMC10386164), SrFe12O19/Fe | CC BY 4.0 | yes |
| Ceram. Int. 47 (2021) 31765, SiO2 additive (arXiv 2309.15860) | CC BY-NC-ND | **no** (NC) |
| ACS FeCo nanowire / SrFe12O19 (arXiv 2309.13724) | non-commercial | **no** |
| arXiv 1607.05689, SrFe12O19/Fe3O4 powders | arXiv distribution licence only | **no** |
| Skomski & Coey, PRB 48 15812 (1993) | not open | equations only, stated as a model; an open restatement is owed |

## Findings

**Carbon nanotubes in a sintered magnet: no.**
- The literature is about microwave absorption, and saturation and coercivity fall.
- The tubes would burn out at the ~1200 °C sinter in air (general chemistry, not cited).
- They would also make the magnet conductive, adding eddy loss.
- `opt-ferrite-cnt-composite` stays what it is: a signal-conductor mortar.

**Alignment is the lever we already rely on.**
- `opt-sintered-hexaferrite` assumes B_r 0.39 T, which is an *aligned* grade.
- An isotropic kiln-sintered part would be about 0.2 T (≤ ~10 kJ/m³).
- Platelet self-alignment under uniaxial pressing is a no-field route worth a test row.

**Fe16N2: iron and nitrogen only, but not yet a torque magnet.**
- Measured bulk value: B_r 0.71 T derived from M_r × density, isotropic.
- H_c is 86.5 kA/m and (BH)max 15.7 kJ/m³.
- H_c is below the torque-magnet predicate (100), so it is alnico-like: a real demagnetisation risk.
- The phase decomposes above ~523 K, so it can't be kiln-sintered. The paper consolidates it with spark plasma sintering, a pulsed-DC hot press.
- Nitriding runs at ~110–180 °C (NH3, after reducing the oxide in H2), which is low-tech friendly. Open full text for that step is still owed: the AIP Advances papers were blocked to the fetcher.
- Recoil permeability and long-term service temperature are not held, so the DSPM card refuses the row honestly.

**Hard–soft hybrids, ceiling against achieved.** Inputs: SrFe12O19 and iron (J_s 2.15 T cited); exchange-coupled, aligned.

| Soft fraction f | J_s (T) | H_N (kA/m) | Ideal (BH)max | Ideal gain | (BH)max with knobs 0.95 / 0.93 / 0.169 † |
|---|---|---|---|---|---|
| 0 | 0.48 | 1479 (= H_A, check) | 45.8 | 1.00 | 35.8 |
| 0.05 | 0.56 | 1197 | 63.2 | 1.38 | 49.3 |
| 0.10 | 0.65 | 988 | 83.3 | 1.82 | 60.4 |
| 0.20 | 0.81 | 698 | 131.8 | 2.88 | 67.3 |
| 0.30 | 0.98 | 507 | 191.5 | 4.18 | 65.0 |

† The knobs are scenario values, not data:
- density 0.95 (the review reports ~97 %);
- alignment 0.93 (the review reports M_r/M_s 0.93);
- coercivity fraction 0.169 (= `opt-sintered-hexaferrite` H_c 250 / the ideal 1479).

They assume the composite keeps the same fraction of its ideal coercivity, which is optimistic.

**Measured** (`opt-sfo-fe-dipolar-bonded`, 10 vol% Fe, aligned, bonded):
- J_R 0.255 T against 0.248 T for the pure twin (+2.8 %);
- H_c 144.8 against 219.6 kA/m (−34 %);
- ≈ 12.9 kJ/m³ on the same straight-line formula.

It is not exchange-coupled: the hard and soft particles don't touch, and only ~4 % of the Fe spins align. The physics allows roughly 2× at 10 % iron. What has been made so far gains a few percent of remanence and loses a third of the coercivity. The whole gap is microstructure: soft regions must be ≲ 2 × the hard domain-wall width π√(A/K1), in atomic contact, and surviving the sinter (iron oxidises and grains grow at 1200 °C).

## Owed (pms-2…)

1. Exchange stiffness A of SrFe12O19 and Fe from an open source, so the regime edge (soft-region size) becomes a number.
2. An open restatement of the two-phase nucleation field, or a micromagnetic run on the planar FEM engine, to replace the Skomski–Coey basis.
3. Fe16N2: recoil permeability, long-term service temperature, and an open nitriding-route paper. Then a DSPM card on it.
4. A DSPM card with a hybrid magnet row. This is a FEM run, so it waits until release 107 is done.
5. An open source for the SiO2/CaO additive route (only an NC paper is held; the review's statement is used for now).
6. Rows for no-field platelet self-alignment and an aligning press tool (the magnetiser already exists in the motor build).
7. Ferrite temperature data. The review states that H_c rises with temperature up to a peak (≈250 °C for polycrystalline BaM), which is qualitative only.
8. `OPTION_FAMILIES` is still a code tuple that predates this work; converting it to section rows is owed under the no-literals rule.

## Proposed (pms-3, 2026-12-22): powder-consolidation presses as a machine category, and the materials they unlock

Dustin: the sintering press these magnets need may be a new category of machines to look for, creating a new category of materials.

**The search (2026-12-22).** No open design was found for spark plasma sintering (FAST, field-assisted sintering), a high-temperature or vacuum hot press, or a field-aligning magnet press. The search covered the web, HardwareX, OSHWA and GitHub. What exists is commercial machines, patents (field-aligned die feeding, US 7344606 and others, not expired) and lab papers with no licence.

**One open base found:** "Open-source cold and hot scientific sheet press" (Pearce group, HardwareX 2024, PMC11647965, CC BY paper). isle-core added it as `other:fast-open-hot-sheet-press` (openmachines, local f7030115), read independently, with corrections applied here.
- Licences: hardware CERN-OHL-S-2.0 (the OSHWA CA000055 certificate names the S variant), designs GPL-3.0; files on OSF (osf.io/wqne2, file list unread).
- PID-controlled from room temperature to 350 °C; two 929 cm² platens.
- Force: 4 t (3628 kg) bottle jack as a standalone machine, or 8 t (7258 kg) in a hydraulic press. My earlier "8-ton long-ram jack" quote came from the paper's background on a different 1 m² press; that was my error.
- "Pressures up to 0.38 MPa are reached in the standalone press" (paper §6.1.2), which equals 4 t over 929 cm².
- Parts cost in Canadian dollars: 652 + 364 + 505 + 77 + 104.

It is built for polymer sheets. 60 MPa needs a die of at most 5.9 cm² under 4 t (Ø ≈ 27 mm) or 11.9 cm² under 8 t (Ø ≈ 39 mm), which is derived.

The published Fe16N2 point (548 K, 60 MPa; range 498–598 K, 40–80 MPa) is a **P4 spark-plasma result under vacuum (~10⁻² Pa), 3–8 min** (Crystals 2025). A P2 heated press reaching it is **untested**, for three reasons:
- this press has no vacuum or inert atmosphere;
- its heating is slower, which may decompose the phase;
- the die material is still owed.

Tier names (isle-core): `press-tier:p0-cold-uniaxial-die`, `press-tier:p1-field-aligning-die`, `press-tier:p2-low-temp-hot-press`, `press-tier:p3-graphite-die-hot-press`, `press-tier:p4-pulsed-current-sps`. K keeps the existing kiln's own name. isle-core builds each tier as a requested capability (process powder-consolidation, with temperature / pressure / atmosphere / field limits). Machines are matched against those limits, and a tier no open machine meets is reported as a named gap.

### The category: tiers by what each press does to a powder

| Tier | Machine | Unlocks | Open base | Status |
|---|---|---|---|---|
| P0 | Cold uniaxial die press (room temperature) | green compacts for kiln sintering (sintered ferrite); platelet self-alignment (J. Phys. D review, Fig. 2) | the mech_press family (hand / electric) and the OSE Press Forge for force | have the force; a die is owed |
| P1 | Field-aligning die press: a P0 press plus an aligning coil (our solenoid generators) and the magnetiser | aligned sintered ferrite (B_r ~0.39 instead of ~0.2 T) | none found; it is built from P0 and our own coil designs | to design |
| P2 | Low-temperature hot press (≤ 350 °C), with a sealed or inert-gas die | Fe16N2 bulk; thermoset- and polymer-bonded aligned magnets; warm-pressed SMC cores | Pearce sheet press (other:fast-open-hot-sheet-press), CERN-OHL-S-2.0 | open base exists; die + atmosphere owed |
| P3 | High-temperature hot press (graphite die, induction or resistive, vacuum or inert) | dense nanostructured ferrite; hard–soft hybrids sintered without grain growth | none found | commercial only (no open alternative, as D-mbl-7) |
| P4 | Pulsed-current (FAST / SPS) press | the Fe16N2 route exactly as published; exchange-coupled hybrids, which need minutes at temperature | none found | commercial only; an open design is a gap worth searching for again |
| (K) | Kiln (exists in the product routes) | conventional ferrite sintering at 1200–1250 °C | existing | have |

### The material category it creates

**Pressure-consolidated powder solids:** materials whose useful state exists only in powder form and survives only a short or low-temperature consolidation. These are metastable phases (α″-Fe16N2, MnAl-τ), nanostructured and exchange-coupled hybrids (ferrite + Fe), and bonded / warm-pressed composites. Each such material row would name the lowest press tier that makes it, so a community can see which materials its machines reach. Where each piece goes:
- **pspp process rows** (shaping): consolidation by tier, with window (T, p, time, atmosphere).
- **Refinement process rows** (making a different material): the Fe16N2 nitriding step, H2 reduction then NH3 at ~110–180 °C.
- **The press tiers:** openmachines is isle-core's module, so its category rows are proposed to isle-core, not written here. Until then the tiers are `equipment-class` implementations on the process rows.

## pms-4 (2026-12-22): advanced SRM cores, nanocomposite conductors, swappable winding conductor

Two research sweeps were run, open licences only: CC BY, CC BY 3.0, US government works, and expired patents. Values were spot-checked against the downloaded texts. Rows were added to `magnetics/magnet_seed.py`.

- **switched-reluctance-core:**
  - `opt-go-steel-hi-b`: anisotropic. Worst direction is about 55° from the rolling direction, not 90°. Layout: segmented teeth with the rolling direction along each tooth. Carries no B-H numbers, so it is catalogue-only.
  - `opt-fesi-6p5`: 6.5 % Si. Js 1.79 T, 83.5 µΩ·cm.
  - `opt-feco-49-2v`: Fe-49Co-2V. Bs 2.3 T. Cobalt fails the abundant tiers.
  - `opt-amorphous-fesib`: 1.56 T, 1.6 W/kg at 1 T / 400 Hz, from an expired patent.
  - `opt-nanomet`: 1.80 T, 0.51 W/kg W1.5/50. In a motor it took efficiency from 85 % to 91 %.
  - `opt-finemet-type`: 1.2 T.
  - `opt-smc-iron-epoxy`: 1.33 T at 5000 A/m, 89 W/kg at 1 T / 400 Hz. Isotropic, can be made locally at P0.
  - `opt-no20-thin-steel`: 12.1 W/kg at 1 T / 400 Hz. Laser cutting adds up to 200 % loss on an SRM stack.
  - `opt-anisotropic-smc`: field-aligned SMC, d/q ratio 12, from an expired patent. No numbers: an aspiration row.
- **electric-conductor:**
  - The copper row is now IACS 5.8e7 (it was 5.96e7, the pure-copper figure). It also gains a TCR of 0.00393 and a density of 8890, sourced to NBS Handbook 100.
  - The aluminium row is now EC-H19 at 3.538e7, TCR 0.00403, sourced to NBS Handbook 109.
  - The CNT yarn row now uses the measured commercial yarn: 2.78e5 S/m, failing at about 1 A.
  - `opt-cu-cnt-cucr-bulk`: 94.66 % IACS, but its TCR is 0.00145, so it beats copper above about 60 °C. It is a bulk disc, not a wire.
  - `opt-cu-graphene-wire`: 101.03 % IACS. Its TCR is NOT held, so cards refuse it.
  - `opt-cu-cnt-wire-commercial`: 5.02e7 S/m, below copper.
- **Finding:** no open source shows a nanocomposite winding wire beating annealed copper by more than about 1–3 %. The real lever is a low TCR for hot windings, plus mass and strength. No open measured motor demonstration was found.
- **Swappable conductor:** `motor_winding.conductor_props(manager, ref)` reads σ, TCR and density from the row. It refuses honestly if any of the three is missing.
  - The axial SRM card uses it through `P['conductor_material']`, for both resistance and copper mass.
  - Selftest: `motors/conductor_swap_selftest.py`, 12 checks.
  - Owed: the rsrm, dspm and Lavet cards still use the constants.
- **Owed data:**
  - direction-resolved B-H for GO steel;
  - numeric B-H tables for every new core row;
  - the GO, 6.5 % Si and Fe-Co loss at 400 Hz – 1 kHz;
  - TCR for graphene and Cu-CNT wire;
  - Curie temperatures, left as None;
  - an open axial-SRM GO paper.

### pms-3 isle-core tier rows (isle local commit 4c13d21f, openmachines_press_tiers, 2026-12-22)

isle-core checked every tier value against its source. My corrections are econ a23971fb:
- K: 1100–1350 °C, atmosphere unknown;
- SiO2: 1–1.8 wt% is the coercivity range;
- B_r: 0.32–0.44 T aligned, 0.2–0.21 isotropic;
- Fe16N2: ~523 K, quoted from the Crystals abstract.

The FAST hot press is a cited reference machine, not a capability row: outside designs get no capability.

Results: **no tier is met by an open machine yet.**
- **P0 and P1:** green-compact pressure not stated; for P1, field strength not stated either.
- **P2:** the FAST press meets temperature, pressure (die ≤ 8.9 cm² at 40 MPa) and heating. Atmosphere and hold time are unknown.
- **P3:** temperature and pressure are gaps.
- **P4:** unmet, because heated platens are not joule heating.
- **K:** no open kiln with a stated temperature; atmosphere is a gap.

The first open-machine targets these point to:
1. an open kiln with a stated temperature of at least 1100 °C;
2. a stated green-compact pressure for the P0/P1 die.
