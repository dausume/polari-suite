# Radial + axial SRMs and the first hybrid (arc srx)

Dustin, 2026-12-22: "I think a first hybrid design would be ideal. That and ensuring we have both radial and axial
variants for the switch reluctance only."

This follows SOLENOID_REFINEMENT_PLAN.md §6 (survey: the axial SRM is mature; the radial one exists only as M1 on the
old linear designer) and §7 / §8 (taxonomy, open bases).

Framework branch: `motor-families-taxonomy` (local commits, unpushed).

## srx-0: the planar FEM solves radial machines (5315d320)

`fem_planar_magnetostatic_nl` gains these options:
- **`coords='log-polar'`:** x = ln(r / r_ref), y = θ. Two-dimensional magnetostatics is conformally invariant apart
  from two metric factors, applied per quadrature point: |B| = |∇A| / r, and dA = r² dx dy. An annular sector is
  then exactly a rectangle, so wedge teeth, slots and gaps need no approximation. The tensor mesh that is aligned to
  feature edges is kept.
- **`periodic_y`:** the whole machine at any rotor angle.
- **Linear magnets with remanence:** the term -∫ ν B·Br.
- **Arkkio band torque:** torque from a band inside the air gap.
- **Flux linkage:** computed from the turns density, so it works with zero current when magnets are present.

The Cartesian path is unchanged: planar 8/8, including the GetDP cross-check; axial flux 143/143.

`selftest_planar_logpolar`, 10/10:
- ferrite ring against the analytic 1-D circuit: 0.17 %;
- rotating the magnet pattern changes the energy by < 0.03 %;
- with linear materials, energy = ψI/2;
- Arkkio torque against dW/dθ: 1.5 % at refine 80 (the gap closes as the mesh refines);
- saturating M400-50A in log-polar at r = 2 m matches the Cartesian solve to 5e-5.

## srx-1: radial SRM on the axial card pipeline

- **`motors.custom.rsrm`:** the geometry, the log-polar section of the whole machine, flux linkage (cached) and
  the analysis `motors-rsrm-card`.
- **`axf_srm.srm_card` takes topology `radial-dual-salient`:** only the geometry hooks change. These are the coil
  window (half-slot sector), mean turn, coils per phase (one ring), cooling surface (cylinder + end faces), steel
  volumes and part thicknesses, mass and inertia. The winding fit, rating, co-energy torque, regime edges,
  eddy/hysteresis and waveform are shared code, so the two topologies are scored identically. The axial conduction
  network (`thermal_path`) is refused for radial designs; they use the lumped surface.
- **Rows (`motors.rsrm_seed`):** `rsrm-6s4r-steel`, `-lam05-mild`, `-lam05-m400`. They share the axial set's
  envelope: 80 mm OD, a 30 mm stack (a 43 mm body against the axial 41 mm), 0.5 mm gap, AWG 24, fill 0.5,
  PLA formers at 50 °C, 24 V.
- **Proportions are knobs:**
  - split ratio 0.5;
  - yoke 6 mm;
  - pole depth 7 mm;
  - shaft 8 mm;
  - arcs 30° / 32°.

| design (same envelope, 24 V, 50 °C) | turns/coil | rated A | mean torque N·m | La / Lu | valid to rev/s |
|---|---|---|---|---|---|
| axf-srm-6s4r-lam05-mild | 82 | 1.50 | 0.0265 | 5.3 | 4.08 |
| rsrm-6s4r-lam05-mild | 177 | 1.20 | 0.0537 | 6.0 | 2.10 |
| rsrm-6s4r-steel | 177 | 1.20 | 0.0549 | 6.1 | 0.24 (eddy) |
| rsrm-6s4r-lam05-m400 | 177 | 1.20 | 0.0635 | 6.8 | 1.84 |
| axf-srm-6s4r-lam05-m400 | 82 | 1.50 | 0.0301 | 5.8 | 3.70 |

**Reading (CORRECTED by srx-3):**
- This table is NOT a fair comparison. It gives the radial STATOR the axial machine's CASE diameter (80 mm), so the
  radial machine gets the 6 mm case wall as extra iron and copper. It is also flat-top card torque, not the driven
  torque at speed.
- At the same task and the same 80 mm case (srx-3, the campaign), the radial machine is BEHIND the axial one. See
  srx-3 below.
- Its half-slot sectors hold more turns; its higher inductance halves the flat-top speed edge.
- Both are flat-top cards, simulated, not measured.

`rsrm_selftest`: 20/20.

## srx-2: first hybrid, doubly-salient PM (DSPM) 6/4

- **Base:** US5304882 (Lipo & Liao, 1994, EPRI; expired). It is a doubly-salient VRM with permanent magnets in the
  stator: six stator poles at π/3 with π/6 arcs, four rotor poles, and "a linearly increasing flux linkage over the
  entire area of pole overlap". Read from the kept PDF (pdftotext, untrusted copy).
- **Machine:** the radial SRM stator and rotor, plus two ferrite magnets through the full yoke depth at the slot
  centres, half a turn apart, magnetised tangentially. The yoke splits into two halves with three teeth each. Every
  phase has one tooth in each half, so it links the magnet flux, and the rotor saliency switches it.
- **New kind row:** `doubly-salient-pm` (principle hybrid-pm-reluctance, radial).
- **Model (`motors.custom.dspm`, analysis `motors-dspm-card`):**
  - phase A is solved with log-polar FEM over one rotor pitch, at 0, +I and -I;
  - phases B and C are phase A shifted by the stroke; mutual coupling is not modelled;
  - one phase on at a time at the SRM card's thermal rating;
  - reported: mean, minimum and maximum torque, cogging, back-EMF constant, base speed, eddy edge, and a
    demagnetisation check (least H along M against 0.9 Hc);
  - a reference run of the same stator without magnet slots, by the same method, gives what the magnets add.
- **Rows:** all variants are kept.
  - `dspm-6s4r-sintered-lam05-mild`
  - `-bonded-lam05-mild`: the fully local magnet route
  - `-sintered12-lam05-mild`: twice the magnet length
  - `-sintered-lam05-m400`
- **Magnet values:** from the MagneticMaterialOption rows, which are literature estimates (sintered: Br 0.39 T,
  μrec 1.1, Hc 260 kA/m; bonded: 0.12 T, 1.15, 200 kA/m). There is no temperature coefficient.

**First result** (coarse: refine 2, 6° steps), sintered, mild steel:
- **Torque:** mean 0.063 N·m (minimum 0.047, never reverses). The same stator without magnets gives 0.048 N·m,
  so the magnets add 33 % at the same current and copper loss.
- **Cogging:** 0.0015 N·m.
- **Back-EMF:** k_e 0.042 V·s/rad. The base speed is 75 rev/s, below the eddy edge (120 rev/s).
- **Demagnetisation:** the magnets are driven to H = -75 kA/m, a 71 % margin to Hc.
- **Card results:** see §5.

`dspm_selftest`: 16/16.

## srx-3: radial SRM campaign at the axial pilot's task

- **`motors.custom.campaign_rsrm`:** campaign_srm takes a radial design through topology hooks (`_geo`, `_flux_fn`,
  `_Mgr`) reading `campaign_rsrm.view()`: the radial geometry under the axial key names, one coil per tooth, the
  yoke as the flux return. The task is the axial pilot's, unchanged: driver, load, cooling, conditions, control
  policy, drive simulation and hot-spot derating.
- **Campaign row `exp:rsrm-6-4-pilot`:** envelope (matched / full) × split 0.45 / 0.5 / 0.55 × teeth A / B × the two
  steels × potting × AWG 24 / 22, at the axial pilot's conditions.
  - matched: stator 68 mm in an 80 mm case, the axial baseline case;
  - full: stator 80 mm in a 92 mm case.
- **Same 80 mm case, screen fidelity, simulated:**

| machine | 1500 rpm, 24 V, 25 °C | 3000 rpm, 21.6 V, 40 °C |
|---|---|---|
| axial, teeth A (control) | 0.0186 N·m | 0.0070 N·m |
| axial, teeth B | 0.0170 N·m | 0.0065 N·m |
| radial matched, teeth B | 0.0137 N·m | 0.0055 N·m |
| radial full (92 mm case) | 0.0325 N·m | |

- **Radial hot spot:** at its mean rating the radial winding's hot spot is 66.6 °C, so the chop level is derated
  from 1.21 A to 0.94 A at 1500 rpm.
- **The full sweep has not run:** it is held for pol-core's "107 done".
- `campaign_rsrm_selftest`: 15/15. Axial campaign 92/92 and experiment optimisation 51/51 are unchanged.

## srx-4: axial DSPM (the hybrid's axial variant)

- **`motors.custom.dspm_axial`:** the axial SRM with four magnets, two per back disc, at the slot centres a quarter
  turn either side of A+.
  - Magnet sense: the top disc points INTO the A+ half and the bottom disc OUT of it.
  - With both discs alike, the phase links no magnet flux (checked).
- **Section:** axf_srm's unrolled section turned so the circumference runs along y, periodic, with six air layers
  per gap.
- **Torque:** the lower-gap band force minus the upper-gap band force, times the mean radius.
- **Engine:** in Cartesian the band integral now gives `bandForceN`, with several weighted bands. The sign is fixed
  against energy, (I/2) dψ/dφ at linear iron: 0.2 % at refine 3.
- **Rows:** `dspm-axial-6s4r-sintered-lam05-mild`, `-bonded-lam05-mild`, `-sintered-lam05-m400`.
- **Coarse result** (refine 2, 6°), sintered on mild steel:
  - mean 0.035 N·m against 0.023 N·m for the same axial stator without magnets (+49 %);
  - cogging 0.0025 N·m;
  - k_e 0.019 V·s/rad;
  - demagnetisation margin 0.75.
  - The refine-3 run is held for "107 done".

## srx-5: M1's cast core on the radial card

- **Linear-core path in `axf_srm.srm_card`:** `core_material` names a MagneticMaterialOption. The card reads μr,
  B_sat, density and resistivity from it (each None when not held) and uses a constant-μ core with no laminations.
  - No resistivity held: no eddy edge and no eddy loss, both stated UNKNOWN.
  - Peak B above B_sat: flagged, with the current where the linear model ends.
- **Row `rsrm-6s4r-geoferrite`:** cast geopolymer-ferrite (μr 2.2) at the rsrm envelope.
  - This is NOT M1's own geometry: the M1 row holds lumped values only.
  - 0.00009 N·m, against 0.054 N·m for laminated mild steel. La / Lu is 1.04, so there is almost no saliency.
  - It stays as a variant.

## srx-6: DSPM steel loss and derating

- **Eddy and hysteresis:** classical eddy plus hysteresis (cited grades only) from the region-mean B at the
  aligned, rated field. The DC magnet bias is counted as alternating, so this is an upper estimate.
- **Derating:** copper alone fills the cooling allowance, so the current is derated along the curve until
  copper + steel = the allowance. Torque is taken in proportion to current, an upper estimate.
- **The curve ends at the thermal edge**, where steel loss alone uses the allowance.
- **Radial sintered, coarse:**
  - mild steel: ends at about 65 rev/s; hysteresis is unknown, so the loss is a lower bound there;
  - M400: 0.035 N·m at 70 rev/s, about 75 % efficiency.
- **Ferrite temperature:** not modelled. The rows hold no Br or Hc temperature coefficient, and no open source has
  been found yet.

## srx-7: hand-build assemblies with jigs (radial SRM and radial DSPM)

- **`motors.motor_build_data` + `motors.custom.motor_build` (analysis `motors-motor-build`):** in the clock
  builds' form, reusing clock_build's step checks, feasibility and routing rows.
- **Jigs (JigStrategy rows, family `jig-family:motor-build`, not built):** 8 for the SRM, 9 for the DSPM (adds the
  magnet insertion guide). They are:
  - lamination template;
  - stacking jig;
  - winding arbor;
  - rotor-shaft fixture;
  - bearing press;
  - air-gap shims;
  - sensor timing ring;
  - board holder.
- **Derived numbers:**
  - 54 sheets per stack;
  - 6 × 177 turns of AWG 24, about 116 m;
  - winding about 18 min by hand crank, 3.5 min on a winder (crank-rate knob).
- **Converters:** SRM 6 switches; DSPM 12 switches (full bridges).
- **Steps:** SRM 42; DSPM 47 (magnets inserted and their sense checked by compass before the coils).
- **Feasibility:** both viable now for one person (hand nibbler as a hand tool, knob) and for a microfactory.
  Dominant labour: 108 / 162 sheets cut by hand. A laser or waterjet is a route.
- **Gaps:**
  - stacking factor (knob);
  - air-gap budget;
  - PLA creep;
  - no open magnetiser, so the bonded route cannot be magnetised in place.
- `motor_build_selftest`: 20/20.

## 4. Open / next

- **After "107 done":**
  - the exp:rsrm-6-4-pilot sweep;
  - refine-3 axial DSPM cards;
  - the solenoid cell-lever4 run.
- **DSPM:**
  - a drive with two phases conducting at I/√2;
  - mutual coupling between phases;
  - a ferrite temperature model, which needs a cited, open Br(T) / Hc(T) source;
  - a time-domain bipolar drive simulation (the SRM drive sim is unipolar).
- **Assemblies:**
  - jig geometry generators (all build_status not-built);
  - an axial DSPM build;
  - a measured stacking factor replacing the knob.

## 5. Card results (refine 3, 3° steps, 2026-12-22; simulated)

All at 24 V, the same stator rating (1.20 A, one phase at a time), 80 mm OD. "SRM ref" is the same stator with no
magnet slots, by the same method.

| design | mean N·m | min / max | SRM ref | magnet gain | cogging N·m | k_e V·s/rad | base rev/s | demag margin |
|---|---|---|---|---|---|---|---|---|
| dspm-6s4r-sintered-lam05-mild | 0.0639 | 0.039 / 0.090 | 0.0489 | +31 % | 0.0032 | 0.042 | 75 | 0.69 |
| dspm-6s4r-sintered12-lam05-mild | 0.0653 | 0.038 / 0.094 | 0.0489 | +34 % | 0.0037 | 0.046 | 69 | 0.81 |
| dspm-6s4r-sintered-lam05-m400 | 0.0698 | 0.044 / 0.097 | 0.0586 | +19 % | 0.0037 | 0.044 | 72 | 0.69 |
| dspm-6s4r-bonded-lam05-mild | 0.0341 | 0.017 / 0.053 | 0.0489 | **-30 %** | 0.0003 | 0.013 | 245 | 0.74 |

- **Mesh:** from refine 2 to refine 3 the sintered mean moved only 1 % (0.0633 to 0.0639).
- **Sintered ferrite works:** it adds 19–34 %. Doubling the magnet length gains only 2 % more (the magnet MMF is
  not the limit; the gaps and the teeth are).
- **Bonded ferrite is WORSE than the plain SRM.** Its Br of 0.12 T does not pay for the two slots it cuts in the
  yoke, which put the coil flux through near-air magnets. The fully local magnet route therefore needs a better
  bonded magnet before a DSPM pays. The row stays, as a variant.
- **Electrical steel** lifts both machines. The magnets' share falls (+19 %) because the steel carries more coil
  flux.

## srx-6 (proposed 2026-12-22): two pushed hybrid campaigns, one per purpose

Ruling (Dustin, 2026-12-22): the hybrid (DSPM) is the leading option. Axial is pushed for torque and radial for speed. Don't sweep everything: only the levers that obviously push each design toward its purpose. Runs are held until pol-core sends "107 done".

- **exp:dspm-axial-torque** (dspm_axial card, 6/4 only, fixed 80 mm case, 300 rpm, 24 V)
  - Levers:
    - magnet: sintered ferrite 6 / 12 mm, and Fe16N2 at 12 mm (gated by the demagnetisation limit);
    - inner/outer radius ratio, 3 levels;
    - potting: air vs alumina-epoxy (raises the current allowed by the hot spot);
    - AWG 24 / 22.
  - Objective: maximise continuous torque at the 50 °C hot spot.
  - Gates: demagnetisation at 0.9 Hc, saturation, winding fit.
- **exp:dspm-radial-speed** (dspm card, 6/4, matched 80 mm case, 24 V)
  - Levers:
    - turns per coil, 3 levels (lower k_e gives a higher base speed);
    - lamination: 0.5 mild / M400-50A / 6.5 % Si (raises the eddy edge);
    - rotor split 0.45 / 0.50 (smaller, plain-steel rotor);
    - magnet: sintered vs geopolymer-bonded ferrite (a weaker magnet lowers k_e).
  - Objective: maximise the valid speed, min(base speed, eddy edge).
  - Torque floor: at least the plain radial SRM at the same envelope.
  - Gate owed: a rotor mechanical speed limit.
- New core rows without B-H numbers (GO, NO20, amorphous, nanocrystalline, SMC) are not sweepable until their curves are held.

### srx-6 revised (Dustin 2026-12-22): SRM and hybrid both, small pieces

Solve both the pure SRM and the hybrid for each purpose, so there is a fallback if the ferrite routes stall. A B-H curve, once solved, becomes a reusable material property. Keep the study small and go one piece at a time.

1. **Piece 1 (built, not run).** Two pure-SRM campaigns of 8 designs each, on the existing adapters. Held choices go through fixed_json `design_defaults`. All 16 designs pass the gates.
   - `exp:srm-axial-torque`: radii baseline/wide × potting air/alumina-epoxy × AWG 24/22, at 300/600 rpm.
   - `exp:srm-radial-speed`: split 0.45/0.50 × mild/M400 × AWG 24/22, at 3000/6000 rpm.
   - Score: torque at the worst corner.
2. **Piece 2.** The hybrid pair on the same levers plus the magnet (sintered ferrite 6/12 mm). It needs a DSPM drive simulation: bipolar current plus the magnet flux in the psi map.
3. **Piece 3.** A 6.5 % Si recipe row on the frohlich-fesi-6.5 curve, so the radial speed sweep can take it. After that, B-H curves for the new core rows as reusable material properties, one material at a time.
4. **Piece 4.** A rotor mechanical speed limit as a gate on the radial card.

- **Piece 2 (built, not run; local commit after 04c627d5):** `motors/custom/campaign_dspm.py`.
  - `exp:dspm-axial-torque`: magnet 6 / 12 mm × radii × AWG.
  - `exp:dspm-radial-speed`: sintered / bonded ferrite × mild / M400 × AWG.
  - `exp:srm-radial-speed` is repointed to the same adapter with hybrid off. It now scores the uncapped reach of the SRM card.
  - Dustin, 2026-12-22: no torque floor and no rotor speed gate before seeing the hybrids' realistic best. Piece 4 is dropped until then. Only the hard limits stay: the hot spot and demagnetisation.

## srx-6 piece 3/4: starting points from the indicators, then small searches from each (2026-12-22)

Dustin 2026-12-22: "not a joint search but looking at the existing indicators and creating starting points based on
them from all of those and then using those as a basis for potential starts to searches". Materials, shapes and
the other factors are all set together in each start; the searches then move from the starts.

### Indicators (what each lever did when varied from the base; all SIMULATED)
| lever | indicator | evidence |
|---|---|---|
| motor family | 100 C family >> 50 C PLA family | control design 0.0072 -> 0.0370 N m (exp:srm-axial-torque vs -best, 2026-12-22); wide/A/M400/AWG18 0.0192 -> 0.068 (rerun/hot vs hot30) |
| radii (axial) | wide ~2x baseline | 0.0215 vs 0.0101 (alumina, AWG 22), exp:srm-axial-torque |
| potting (50 C) | alumina-epoxy +40 % over air | 0.0215 vs 0.0153 (wide, AWG 22) |
| potting (100 C) | open: air vs epoxy-832ht | in exp:srm-axial-torque-best |
| wire | AWG 22 > 24 by 2-15 %; 20 / 18 open | exp:srm-axial-torque; -best |
| teeth | A > B at wide radii | 0.0213 vs 0.0173 (M400), exp:srm-6-4-pilot |
| steel | M400 > mild | 0.0213 vs 0.0178 (wide, A), pilot |
| former | only geopolymer tried at 100 C; al-6061 untested | gap |
| conductor | Cu(Cr)-CNT bulk: ~10 % lower hot resistance at 100 C (ESTIMATE: TCR 0.00145 vs 0.00393, sigma 5.49e7 vs 5.8e7; rows pms-4) | needs the adapter lever (see below) |
| radial levers | NO data yet: split / steel / wire indicators are physics expectations only | exp:srm-radial-speed-best gives the first |
| hybrid levers | NO data yet (stub cards only) | exp:dspm-*-best give the first |

### Starting points per purpose (each a full design: materials + shape + winding + family)
- S1 all-winners: 100 C family, geopolymer former, M400, teeth A, wide (axial) / full envelope (radial), best wire
  and potting from -best; hybrids + sintered ferrite at the better magnet length. = the -best campaigns' leader.
- S2 fully-local: S1 with the materials most likely to be made locally: mild steel, bonded geopolymer ferrite
  (hybrids), air potting, geopolymer former. The fallback if M400 / sintering stall.
- S3 budget: 50 C PLA family winner (pilot finalist: wide, A, M400, alumina-epoxy, AWG 22). Already solved; kept as
  the start for the extreme-budget family.
- S4 advanced (when its rows are usable): S1 with 6.5 % Si steel (needs its recipe row on frohlich-fesi-6.5) and the
  Cu(Cr)-CNT conductor (needs conductor as a campaign lever). Not run until both exist.

### Search from each start (small)
Coordinate moves: change ONE lever of the start to each neighbouring level, screen those designs, move to the best
if it beats the start, repeat. Stop when a full pass finds no gain over 2 %, or at 12 screens per start. FEM-refine
the top 2 of each purpose. Every design stays a row with its status. Purposes: axial SRM torque, radial SRM speed,
axial hybrid torque, radial hybrid speed: 4 purposes x S1-S3 (S4 later) = 12 starts, <= 144 screens worst case.
Neighbour levers: family's former (geopolymer <-> al-6061), potting, wire +-1 step, teeth, steel, radii / envelope,
split +-0.05 (radial), magnet length 6 <-> 12 and magnet route (hybrids).

Order (Dustin 2026-12-22): the four combined-winner campaigns (-best) run FIRST as the initial guess points; the
searches then "gradually shift towards optimizing all levers we have seen, starting with the largest first": levers
are moved one at a time in order of their measured effect, re-ranked after each step from the new results.
Current order (axial torque evidence): family (~3.5-5x) > radii (~2x) > potting (+40 % at 50 C) > teeth / steel
(~+20 %) > wire (2-15 %) > former, conductor (untested / estimate). Radial and hybrid orders come from their -best
results. A lever whose move gains < 2 % is settled and the next one is tried; settled levers are revisited once at
the end.

### -best results (2026-12-22/23, SIMULATED; outputs scratchpad srx6/best; commit 7f03a25c)
| purpose | leader | score | what binds | lever findings |
|---|---|---|---|---|
| SRM axial torque | air, AWG 20 | 0.0468 N m (refined) | driver 3 A cap (below the thermal rating) | potting no effect (heat no longer binds); AWG 18 0.0187 (fewer turns at a capped 3 A) |
| SRM radial speed | split 0.5, AWG 22 | 99.8 rpm = MODEL EDGE | srm_card's flat-topped-current regime ends; holding 0.176 N m | real top speed unknown: needs the drive time-sim (successor model) |
| hybrid axial torque | 6 mm, AWG 18 | 0.1195 N m worst corner; 0.117 at 1443 rpm | none at 300/600 | magnet 6 vs 12 mm < 1 %; wire < 2 % |
| hybrid radial speed | sintered, AWG 20 | 5773 rpm = steel eddy edge (model edge) | curve 0.1355 N m at 0, 0.113 at 2887 | bonded ferrite: 0.088 at 0 but 0.059 at 5773 (holds better); sintered AWG 22 stops at 5090 (back-EMF) |
Radial hybrid (92 mm case) out-torques the axial hybrid (97 mm) up to ~3000 rpm: the "axial = torque" split is not
supported by these cards. Re-ranked next levers: pure SRM - driver current cap / turns (AWG 22 at 100 C);
hybrids - teeth, steel, size (magnet and wire settled); radial SRM - switch to the drive-sim screen first.

### Output power tracked for every design (Dustin 2026-12-23)
"track overall mechanical watt-hours ... or watts ... the raw potential ... if we had perfect geartrains".
srx6/search/power.py: P = T x omega at each evaluated speed (worst corner), peak W and its rpm, J/rev there, W/kg,
Wh per hour = W (all ratings continuous; transient/peak power not modelled). Hybrids use the card curve to its
validity edge; pure SRM only the evaluated speeds, so its peak is a LOWER BOUND until a potential pass evaluates the
end designs at 1500 / 3000 / 5400 rpm. Ideal gearing: output torque = P_peak / omega_out.
First table (2026-12-23 morning): hybrid axial 54 W at 5773 rpm (the eddy model edge, curve still rising); hybrid
radial 42 W at 4330 rpm; pure SRM radial >= 19 W at 3000 rpm; pure SRM axial >= 8.9 W at 600 rpm (only 300/600 run).

### Motor + reducer + gang co-selection: method sources (licence-checked 2026-12-23)
Usable (open): Cusimano & Casolo 2021, Machines 9(8) 159 (MDPI, CC BY 4.0 per page summary - re-verify on fetch):
transmission-by-transmission feasibility, motor torque peak vs inertia-dependent load curve. Urs, Adu, Rouse, Moore
2022, arXiv 2202.12365 (CC BY 4.0): motor metrics invariant to gear ratio. Sim & Ramos 2022, arXiv 2203.00644 (CC BY
4.0): cooperative actuation (several motors combined, torque ~ count, reflected inertia linear). Annaz 2025, Aerospace
Sci. Tech. 168 111129 (CC BY 4.0): torque-summed vs velocity-summed multi-motor lanes, equalisation laws. Krantz,
Rashidi, Kish 1992, NASA-TM-105884 (US Gov work, public use): split-torque gear load sharing.
NOT usable (NC): Meoni & Carricato 2018 Mechatronics 56 postprint (CC BY-NC-ND 4.0); Meoni PhD thesis Bologna 2017
(CC BY-NC-ND 3.0). Unverified: Roos et al. 2006 Mechatronics 16(1) (publisher), Roos KTH thesis (record unreachable);
Pasch & Seering 1984 inertia matching (cited by others; licence unknown).

### "Every trick in the book" (Dustin 2026-12-23): levers not yet in the search, rough size order (my judgement)
1. high-speed control angles: cards use reference angles at every speed (torque a LOWER BOUND at high speed)
2. thinner laminations (0.2 mm NO20 row): the 5772 rpm eddy edge caps every design; the hybrid power curve still rises there
3. driver: current cap (pure SRM is driver-bound at 3 A) and bus voltage (back-EMF caps speed at 24 V)
4. cooling: h 10 W/m2K natural convection held; shaft fan / forced air raises the heat limit
5. pole/tooth count: only 6/4 so far
6. winding fill: process (orthocyclic, pressed coils, rectangular wire); conductor Cu(Cr)-CNT (~10 % hot R, estimate)
7. steels with higher saturation (6.5 % Si, FeCo): need B-H curves first
8. air gap: fixed; the smallest buildable gap is a manufacturing-level question
then system level: ganging + reducer co-selection by the methods above.

### Comparison metric (Dustin 2026-12-23): geared potential at 300 rpm
T_eq = P_peak / omega(300 rpm), ideal reduction, the SAME rule for our designs and catalogue motors
(srx6/search/compare.py over motor_catalog_data curves). Ours SIMULATED continuous at 21.6 V / 3 A / 40 C; catalogue
DATASHEET pull-out at each maker's drive (often 48-120 V). First table: hybrid radial S1 41.3 W -> 1.31 N m,
level with Oriental PKP268D28A2 (NEMA 23, 1.1 kg, 24 V 2.8 A: 42.1 W -> 1.34 N m) - the closest drive match;
below Nanotec ST5918 (24 V 4.2 A, 53 W -> 1.70) and high-voltage drives (Anaheim 23Y206 at 80 V: 91 W -> 2.90).
Power density is the gap: ours 42 W/kg vs NEMA 17 at 24 V ~105 W/kg.
Ruling (Dustin 2026-12-23): W/kg is not a target against commercial motors (exotic materials vs our cheap abundant
ones); it is tracked to improve our own designs against each other. Commercial comparison = geared potential at
300 rpm at a comparable drive.
Queued (Dustin 2026-12-23): higher bus voltages (feasibility, e.g. the 48 V class the steppers use) - only AFTER the
current 21.6-24 V / 3 A parameter search is judged thorough.
Ruling (Dustin 2026-12-23): voltage levels are legitimate differing USE CASES, each evaluated in its own right (a
row per voltage class, its own best design and search), not one lever to maximize. The current 21.6-24 V search is
the first use case; others (e.g. 60 V, 90 V, 120 V classes) follow it.
Voltage use-case classes (Dustin 2026-12-23): 24 V (current search), then 60 V, 90 V, 120 V - each its own search.
Checks owed per class before results count: insulation (wire enamel class, and the geopolymer former/spool route -
motor_families notes damp geopolymer at 1e4-1e5 ohm cm), driver switch ratings, touch protection above the
extra-low-voltage line (commonly cited as 60 V DC; the governing standards are paid, so the basis must come from an
open or public-domain source before it is used as a limit).
Within a class the bus voltage may vary slightly as a search lever near the nominal (Dustin 2026-12-23: "slight
variation from them in search for optimizations near them is perfectly fine"); the class stays the use case.

### Priorities (Dustin 2026-12-23: "maintain what our current priorities were")
1. Finish the 24 V class search thoroughly: axial SRM + hybrid chains running; then re-run S1 of both axial purposes
   with the fixed driver (the pre-fix S1 skipped 'promoted' designs, e.g. epoxy-832ht at 0.134 N m); potential pass
   (1500 / 3000 / 5400 rpm) for the pure-SRM axial ends.
2. Remaining 24 V levers, largest first: high-speed commutation angles, 0.2 mm laminations, forced-air cooling,
   pole / tooth count, winding fill + conductor, higher-saturation steels.
3. gmp (geartrain + gang pairing): gmp-1 source rows onward.
BACKLOG (not run, Dustin: "keep them on the backlog"): voltage classes 9 V (SRM / hybrid floor, ruled) and 12 V,
each checked for where the minimum useful designs actually are (Dustin: "dont just take my word"; no runs below
9 V - Dustin 2026-12-23); then 36, 48, 60, 90, 120 V. Run configs ready: srx6/search/v9, v12 (plan.json each;
9 V and 12 V radial S1 had started and were stopped 2026-12-23; their checkpoints keep what solved).
Voltage ladder order (Dustin 2026-12-23): after the 24 V search is thorough, parameter-search 9 V and 12 V (the
minimum tests), then escalate up the ladder 36 -> 48 -> 60 -> 90 -> 120 V to find stronger motors, one full search per
class.

### Future foundational route: PVD-printed motors handled like microchips (Dustin 2026-12-23; NOT planned yet)
"eventually ... converting over to PVD based printing of engine equivalents handling them as though they are
microchips ... much smaller wires and many more turns and much more accurate dimensions ... track that as a future
foundational change ... built in a way to account for."
What it changes in the parameter space: conductor cross-section far below AWG 24 (thin-film traces), turn counts far
above today's window fill, gaps and tooth tolerances set by deposition / patterning, not FDM (0.15-0.20 mm) or hand
work; insulation as deposited layers; layer count as a lever.
Physics that must be carried as regime edges, not assumed away: deposited-film resistivity above bulk; current
density / electromigration limits; heat removal from thin layers; at small sizes electrostatic forces become
competitive (a different motor family); skin / eddy behaviour of thin films.
Built-in requirement (do in the next refactor of the adapters, before PVD is needed): every geometry and winding
choice comes from ROWS supplied by a fabrication route, not code tuples. Today campaign_srm RADII / TEETH / SCALES /
WIRE_AWGS and campaign_rsrm ENVELOPES / SPLITS are module literals (they predate the no-code-literals rule): move
them to route-capability rows (min conductor width / thickness, min gap, tolerance, max layers, conductor film
properties, insulation layer) so a PVD route adds its own levels without code changes. Gate: the open vacuum pump
(vacuum-pump-critical) still gates the PVD device itself.

### srx-6b / 6c: equal limits, commutation angles, the hybrid drive simulation (2026-12-23/24; SIMULATED)
Code (branch motor-families-taxonomy, local commits 08323487, 32715b84, 5b5bf2a7, f737c006; not pushed):
- srx-6b `campaign_dspm.limited`: the hybrid card under the same 3 A driver cap + 100 C winding hot spot as the SRM.
- srx-6 `campaign_srm._angle_search` + shared `grid_search`: turn-on / turn-off searched per corner, each pair judged
  after the hot-spot derate; grid = seed row ANGLE_SEARCH; campaigns exp:srm-*-best-angles.
- dds-1 `dspm_drive_sim`: bipolar full-bridge hybrid drive in time (co-energy torque, cogging once, magnet back-EMF
  over the bus counted, energy closure, periodicity); analytic selftest 9/9.
- srx-6c `campaign_dspm.drive_screen`: full-pitch FEM flux table (3 deg x 0, +/-0.35/0.7/1.0/1.3 of the chop
  ceiling; seed DRIVE_SIM), hot-spot derate by bisection, hybrid angle grid HYBRID_ANGLE_SEARCH (off >= on: the two
  current signs never overlap); campaigns exp:dspm-*-best-drive. Axial map ~2.3 h per design with 4 lanes busy.

Results, every finalist on its step-by-step drive with angles searched, worst corner 21.6 V / 40 C
(scratchpad srx6/dds, srx6/srmang):

| case | start | card (hybrid) / reference angles (SRM) | angles searched | note |
|---|---|---|---|---|
| SRM axial (worst of 300/600) | S1 | 0.134 | **0.155** | off 3-6 deg later |
| | S2 | 0.109 | 0.135 | al-6061 former: rating an upper bound |
| | S3 (PLA, 50 C) | 0.026 | 0.029 | |
| hybrid axial | S1 | card 0.135 | 0.101 | card 35 % optimistic |
| | S2 | card 0.079 | 0.030 | best on the grid edge both ways |
| | S3 (PLA, 50 C) | card 0.044 | **0.043** | beats SRM S3 |
| SRM radial (5400 / 3000 rpm) | S1 | 0.033 / 0.044 | 0.039 / 0.044 | |
| | S2 | 0.034 / 0.035 | **0.043 / 0.046** | |
| | S3 | 0.017 / 0.021 | 0.017 / 0.021 | |
| hybrid radial | S1 | card 0.069 / 0.091 | **0.057 / 0.084** | ~32 W at 5400 |
| | S2 | card 0.025 / 0.033 | 0.016 / 0.018 | best on the 24 deg edge |
| | S3 | card 0.012 / 0.017 | 0.0085 / 0.012 | |

Readings: axial leader = pure SRM S1 (0.155 N m); radial leader = hybrid S1 (0.057 N m at 5400 rpm, geared
potential ~1.0 N m at 300 rpm, ideal gear, upper bound). The card overstated the hybrid because it rates one phase's
I^2 R while the bipolar drive keeps all three phases conducting; the gap is small at low speed with a clean route
(axial S3 3 %) and large for bonded magnets (S2 40-60 %). Bonded-magnet (S2) angle searches end on the grid edge:
the reference windows from the magnet flux crossings likely suit weak magnets badly (reluctance torque dominates) -
proposed, not run: a wider / reluctance-referenced hybrid grid for the S2s. Map check (band vs co-energy torque)
5-6 % rms axial, 14-16 % radial; timestep within 1 % except radial S1 at 5400 (1.6 %).

### srx-6c: 9 V class, thorough search then drive replays (2026-12-25, SIMULATED)

Worst corner 8.1 V / 40 C, driver cap 3 A. SRMs with the per-corner angle search; hybrids on the step-by-step
bipolar drive with the seed angle grid (turn-on 12 late to 12 early, turn-off 6 late to 30 early).

| case | S1 | S2 | S3 |
|---|---|---|---|
| SRM axial, worst of 300/600 rpm (N m) | 0.0875 | 0.0746 | 0.0302 |
| hybrid axial, worst of 300/600 rpm (N m) | **0.0957** | 0.0309 | 0.0423 |
| SRM radial, 3000 / 5400 rpm (N m) | 0.0185 / 0.0172 (9.7 W) | 0.0159 / 0.0150 (8.5 W) | 0.0153 / 0.0136 (7.7 W) |
| hybrid radial, 3000 / 5400 rpm (N m) | **0.0565 / 0.0315 (17.8 W)** | 0.0178 / 0 (5.6 W) | 0.0208 / 0 (6.5 W) |

- At 9 V the axial lead passes to the hybrid S1 (0.096 vs 0.088): the hybrid is hot-spot limited, not voltage
  limited, and barely moves from 24 V (0.101); the pure SRM loses 44 % (0.155 to 0.088).
- Radial hybrid S1 still leads (about 1.8x the SRM's power). S2 / S3 hybrids are refused at 5400 rpm: steel loss
  alone puts the hot spot over the limit (S3 also past the back-EMF edge).
- The quick card overstates the bonded-magnet hybrids most (radial S2 card 0.066 vs drive 0.018 at 3000 rpm).
- Geared potential at 300 rpm (ideal gear, upper bound): radial hybrid S1 about 0.57 N m, radial SRM S1 about 0.31 N m.
- Map check 5-6 % axial, 11-16 % radial; timestep within 0.4 % except the refused 5400 rpm S2 point.

### srx-6c: 12 V class, thorough search, cross-check, drive replays (2026-12-25, SIMULATED)

Worst corner 10.8 V / 40 C, driver cap 3 A; replays as the 9 V class. A cross-check (each start's end shape with each
other start's materials, one screen each) found two searches stopped at a local best (coordinate search: wire gauge
and turns pay only together): SRM axial S1 (S2's shape with M400 + geopolymer: 0.064 -> 0.089 quick) and hybrid
radial S2 (S1's shape with the bonded magnet: 14.1 -> 18.4 W quick). Both replace their start's finalist below.

| case | S1 | S2 | S3 |
|---|---|---|---|
| SRM axial, worst of 300/600 rpm (N m) | **0.103** (old S1 design 0.089) | 0.094 | 0.030 |
| hybrid axial, worst of 300/600 rpm (N m) | 0.101 | 0.036 | 0.042 |
| SRM radial, 3000 / 5400 rpm (N m) | 0.036 / 0.020 (11.5 W) | 0.024 / 0.023 (12.9 W) | 0.018 / 0.015 (8.6 W) |
| hybrid radial, 3000 / 5400 rpm (N m) | **0.079 / 0.048 (26.9 W)** | 0.020 / 0.015 (8.5 W; old design 6.4 W) | 0.021 / refused (6.5 W) |

- Axial: SRM S1 and hybrid S1 nearly tie at 12 V (0.103 vs 0.101); the SRM leads at 24 V, the hybrid at 9 V.
- Radial: hybrid S1 leads, about 2x the best SRM; geared to 300 rpm (ideal, upper bound) 0.86 vs 0.41 N m.
- SRM radial S1 at 3000 rpm took turn-on 10 deg early, the edge of the SRM angle grid (ANGLE_SEARCH 0..10).

### srx-6c follow-ups (2026-12-26, SIMULATED)

- SRM turn-on grid widened to 16 deg early (seed ANGLE_SEARCH, 66a9b3b6). 12 V radial S1 rerun: unchanged
  (11.5 W); every turn-on past 10 deg is refused by the rotor geometry check, so 10 deg is that design's limit.
- 9 V cross-check (18 screens): one quick-search winner, SRM radial S3 with S1's shape (7.3 vs 6.6 W). On the replay
  it gives 7.3 W at 5400 rpm, below the S3 finalist's 7.7 W: the S3 finalist stands. 9 V table unchanged.

## srx-7 (proposed, 2026-12-26): the higher-power class - speed route and torque route

Dustin 2026-12-26: at higher voltages test higher tooth counts, expand size and teeth together, remodel the whole
design at each tooth-count step (from published high-tooth-count work where open), aim past 10,000 rpm; better
electrical steel, thinner layers, heat-handling materials, required fans at stated ratings, thermal channels; accept
harder manufacturing, encoder difficulty and higher turn counts. 16-tooth cases may need fine printed conductors;
PVD for insulating / heat-conducting layering in the core.

- Physics note: the switching rate is f = Nr x rpm / 60, so more rotor teeth LOWER the top speed at a given voltage and
  steel (6/4 at 10,000 rpm = 667 Hz; 12/8 = 1,333 Hz). Two routes, both searched:
  - Route A, power through speed (> 10,000 rpm): low tooth count (6/4, 8/6), voltage + thin steel + cooling spent on rpm;
    rotor stress, bearings, balance and windage enter as limits (DSPM: magnets on the stator, an advantage here).
  - Route B, power through torque: size and tooth count together (8/6, 12/8, 16-tooth; hybrids 12/10-type), a fresh
    search of the whole design at each count.
- Levers to add (rows, each with its basis): forced cooling h (fan rating in W, so the BTU figure follows), cooling
  channels, potting / coating heat conductivity, steel grade (6.5 % Si) and gauge (0.2 mm and foil), PVD-coated
  laminations (AlN / Al2O3 / DLC: coating thickness -> stacking factor and through-stack conductivity), litz / flat /
  printed conductors at kHz (printed: lower conductivity as a named penalty), encoder resolution / sensorless timing.
- Route rows include slow, energy-heavy makes (PVD-deposited multilayer cores, PVD-coated foil stacks): scored on kWh
  per part, duration and whether they can be deferred to seasonal renewable surplus, never dropped as impractical
  (Dustin 2026-12-26). PVD stays gated by the open vacuum pump.
- Code: topology_support(ns, nr, phases), PMFluxMap nr and _angles_ok take counts already; the adapters (srm-6-4,
  rsrm-6-4) and geometry are wired for 6/4 - a bounded build.
- Order: (1) this plan, (2) open-licence literature survey, (3) cheap levers on the 6/4 at 36-48 V (cooling h, steel,
  rpm corners to 15,000), (4) tooth-count lever, (5) Route B searches.

### srx-7 step 2: open-licence literature survey (2026-12-26)

Four surveys, 64 sources (CC BY / CC BY 3.0 papers with the licence read on the publisher page, and expired patents
with the status read on patents.google.com). Source lists with numbers and where each is stated:
AI-Notes/plans/srx7-survey/1-topology.md, 2-steel-coatings-conductors.md, 3-thermal-diamond.md, 4-diamond-families.md.

- Topology (12): above ~10 krpm the papers use low rotor counts (4/2, 6/4, 6/5); higher counts are a torque play at
  moderate speed (12/16 best of 12/8 / 12/16 / 12/20 at 5.5 krpm). Remodelling rules for a new count:
  bs + br <= 360/Nr, bs + br >= 720/(m Nr), back-iron >= 1/2 stator pole width (Watthewaduge & Bilgin 2023).
  100 krpm 6/4: filled cylindrical rotor halves windage and holds stress. Sensorless above a few kHz.
  Gaps: no open 16-tooth head-to-head; no open ferrite hybrid tested above 10 krpm.
- Steel / cores / conductors (21): at 1 T / 1 kHz 0.35 mm ~60 W/kg, 0.2 mm ~25 % lower, 6.5 % Si class 25 W/kg; a
  built stator ~70 W/kg (NO20, 1 kHz); cutting damage 1.7-2 mm from the edge (narrow teeth suffer). Amorphous /
  nanocrystalline ribbon cuts motor core loss 60-86 % but needs boron (NANOMET also 4 % Co), EDM / waterjet cutting
  (stacking 0.98 waterjet vs 0.58 laser). PVD: only CrAlN 1.9 um on GO steel has open data (loss -2 to -6 %); no open
  data for AlN / Al2O3 / DLC on electrical steel - a measurement gap our own PVD work would fill. Through-stack k
  ~1.5-2.5 vs 21-36 W/m K in-plane (model values); coating thickness adds linearly to the interlaminar resistance.
  Conductors at kHz: solid flat AC/DC 4.4 at 1 kHz, 14 at 2 kHz -> stranded / litz; printed L-PBF copper 73-87 % IACS.
- Cooling (13 incl. diamond-polymer): measured still-air h on a 10 kW frame 5-6 convective, 7-8 with radiation; ours
  is h = 10 W/m2K "assumed, as the lumped card" (axf_thermal._h) with radiation not modelled - likely 10-20 %
  optimistic for an 80-100 mm case (inference: size scaling of the frame data, not measured). Rotor-blade / fan
  air on end windings 30-90 W/m2K at 1000-3000 rpm with a closed form h(rpm, blades, height) (Vukotic 2023).
  axf_thermal already carries a forced-air path (air_speed_m_s, laminar flat plate) and a fan-failed allowance.
- Diamond (13 thermal + 18 by purpose): diamond dust in polymers at practical fill does NOT beat BN / alumina (ABS
  40 vol % 0.55 W/m K vs BN/PLA 2.46); interface resistance limits it. Diamond approximates solid diamond only where
  particles bond to each other (leached sintered PCD substrate, US4104344A expired: 920 W/m K and insulating; needs a
  press) or in coated-diamond metal matrices (Cu/diamond 600-940 W/m K, CTE ~7 ppm/K, melt infiltration 1-15 MPa;
  conducts, so heat spreaders only). Modest-equipment families for the motor: electroless Ni-P / Ni-B diamond plating
  (US3936577A expired; shaft / bearing-seat wear), nanodiamond epoxy (potting strength), nanodiamond + h-BN oil
  (bearing friction), Pb-free vitrified bond <= 750 C, resin bond 160 C. Press / vacuum: metal-bond SPS, brazed (H2 or
  vacuum), diamond-SiC (kbar, or vacuum Si infiltration 1600 C - tied to the open vacuum pump, as PVD).
- Rows to propose (step 3 input): cooling h by mode (still air with radiation, rotor-blade fan, ducted fan) with
  their sources; steel rows 0.2 mm NO20 and 6.5 % Si class at kHz; coated-stack rows (coating, thickness ->
  stacking factor, through-stack k); potting rows BN/AlN epoxy, Al2O3+BN epoxy; diamond-family material rows above,
  each with its make route, equipment tier and energy/time basis.

## srx-6 36 V results: drive and angle replays (2026-12-26)

SIMULATED, worst corner 32.4 V / 40 °C, angles searched (hybrid dds-1 + HYBRID_ANGLE_SEARCH; SRM per-corner ANGLE_SEARCH). Axial = worst of 300/600 rpm (N·m); radial = peak of P = T·2π·rpm/60 over 3000/5400 rpm.

| Case | S1 | S2 | S3 |
|---|---|---|---|
| SRM axial (N·m) | **0.153** (on 0 / off -6) | 0.132 | 0.028 |
| Hybrid axial (N·m) | 0.100 (-3/6) | 0.036 | 0.043 |
| SRM radial (W) | 30.8 @5400 | **35.5 @5400** (2/-3) | 10.9 @5400 |
| Hybrid radial (W) | 28.2 @3000 (26.0 @5400) | 9.9 @3000; refused @5400 | 6.5 @3000; refused @5400 |

- Leaders flip back to the pure SRM in both shapes at 36 V. Hybrid radial S1 is heat-capped at 5400: chop 3.0 → 0.95 A (steel loss); hybrid S2/S3 at 5400 refused: steel loss alone over the limit.
- Quick-search card numbers overstated the hybrid radial (41.6 W card vs 28.2 W replay).
- Geared potential at 300 rpm (P_peak/ω300, ω300 = 31.4 rad/s): SRM radial S2 1.13 N·m, SRM radial S1 0.98, hybrid radial S1 0.90; axial direct SRM S1 0.153.
- Grid edges: SRM axial bests all at on-advance 0 (lowest point of ANGLE_SEARCH on); hybrid radial S2 @3000 at off 30 (top of HYBRID off grid). Both are edge results: true optimum may lie outside.
- Flags: SRM radial S2 reports "current above the limit" in 1349 (3000) / 564 (5400) samples — cap overshoot in the chopper, to inspect before trusting 35.5 W. S2 axial carries the al-6061 conductive-former upper-bound note. Hybrid radial S3 @3000 timestep convergence 0.53 %.

## srx-7 step 2b: DRAFT rows from the survey (2026-12-26, Dustin "Go ahead on all 3"; drafts only, nothing seeded)

Every value below is quoted from the srx7-survey files (source tag in brackets = file:entry); "unknown" stays unknown.
Energy per part (kWh) is unknown for every make route below: no open source states it. Each route row carries the
temperature x duration it states, as the basis for a later kWh estimate, plus whether it can wait for seasonal surplus.

### A. Cooling modes (replace the single assumed h = 10 W/m2K, axf_thermal._h)
| row | h basis | values | evidence |
|---|---|---|---|
| still-air-convection | Nu = 0.525 Ra^0.25 laminar horizontal cylinder [3:S1] | computed per case OD and dT; 80-97 mm case, dT 30 K -> 5.6 W/m2K | correlation (estimate: air props at 25 C) |
| still-air-radiation | eps x sigma x (Ts^2+Ta^2)(Ts+Ta) | eps 0.8 painted frame [3:S1]; our printed / bare / oxidised surfaces: unknown | radiation ~28 % of passive total [3:S1] |
| shaft-blade-end-winding | closed form h(rpm, blades, height), R 26-78 mm [3:S2 Eq 13] | 30/59/90 W/m2K measured at 1000/2000/3000 rpm (R 52 mm, 12 blades 18 mm) | measured |
| shaft-fan-fin-channel | fin-channel correlation [3:S3 Eqs 1-2] | 2.6-4.65 m/s channel air | measured |
| forced-flat-plate | existing h_forced (laminar plate) | unchanged | correlation |
| outrunner-forced | Nu = 0.01 AR^1.56 Re_w^0.66 Re_inf^0.39 [3:S4] | +-41 % | fit |
Fan-driven rows keep the existing fan-failed allowance (fan = wear part).

### B. Electrical steel grades (kHz switching: f = Nr x rpm / 60)
| row | thickness | loss | source |
|---|---|---|---|
| m235-35a | 0.35 mm | ~60 W/kg at 1 T 1 kHz | [2:2] |
| no20 | 0.20 mm | ~25 % below M235-35A at 1 T 1 kHz; 12.1 W/kg 1 T 400 Hz, 30.1 at 1.5 T 400 Hz | [2:2], [2:4] |
| fe-6.5si-class (JNEX900) | 0.10 mm class | 25 W/kg at 1 T 1 kHz | [2:2]; make route unknown (6.5 % Si too brittle to cold roll [2:7]) |
| fe-6.5si-melt-spun ribbon | 35 um | B50 ~1.55 T; loss unknown | [2:7] |
| amorphous-2605sa1 (Fe78Si13B9) | 25 um | 10.0 W/kg 1 T 1 kHz waterjet-cut (stacking 0.98) vs 17.4 laser (0.58) | [2:15]; contains B |
| nanomet (Fe-Co-Si-B-P-Cu) | 30 um | 0.51 W/kg 1.5 T 50 Hz; Bs 1.80 T | [2:12]; B + 4 % Co; EDM cut |
| cut-edge damage (applies to every grade) | - | damaged zone 1.74 mm (0.2 mm sheet), 2.04 mm (0.35 mm) per cut edge; cutting +200 % loss at 50 Hz, +50 % at 400 Hz | [2:5], [2:4] |
Stack thermal: 1.52-2.5 W/mK through-stack vs 21-36 in-plane (model inputs) [2:16, 2:17].

### C. Lamination coatings (incl. PVD routes, slow / energy-heavy variants kept per D surplus rule)
| row | thickness | route | basis | source |
|---|---|---|---|---|
| phosphate / forsterite | 4-8 um | mill coat | stacking ~96 % | [2:8] |
| C-5 | 1.5-3.0 um | coat | - | [2:9] |
| TiC | 1 um on 0.23 mm GO | PVD | 0.586 W/kg | [2:8] |
| CrAlN | 1.9 um | EB-PVD 350-450 C, ~6 h | loss -2 % as coated, ~-6 % after 800 C anneal (source inconsistent by 4 %) | [2:10]; deferrable to surplus: yes (batch, no deadline) |
| AlN on electrical steel | unknown | PVD | unknown | no open source: OUR measurement to make |
| Al2O3 on electrical steel | unknown | PVD | unknown | no open source |
| DLC on electrical steel | unknown | PVD | unknown | no open source (DLC patents' status unverified) |

### D. Potting / former fillers (through-thickness k, W/mK)
| row | k | source |
|---|---|---|
| epoxy (neat) | 0.22 | [3:S9] |
| epoxy + Al2O3 80 wt % | 1.51 (viscosity 0.105 -> 1069 Pa s) | [3:S9] |
| epoxy + BN 40 wt % | 1.19 | [3:S9] |
| epoxy + Al2O3 + BN 80 wt % | 1.72; all > 1e9 ohm cm | [3:S9] |
| epoxy + h-BN/AlN 4:1 25 wt % | 1.182; 1.87e11 ohm cm | [3:S5] |
| silicone + Al2O3 70 wt % | 1.242 | [3:S10] |
| PLA + BN 50 wt % | 2.463 | [3:S8] |
| PLA + AlN 70 wt % | 1.543 | [3:S8] |
| ABS + diamond 16.7 um | 0.20 / 0.35 / 0.55 at 2 / 23 / 40 vol % (printed 260 C) | [3:S7] |
| PDMS + diamond 2-4 um | 0.15 / 0.20 / 0.27 / 0.45 at 0 / 15 / 30 / 60 wt % | [3:S6] |

### E. Diamond families (material + make route + equipment tier + stated process conditions)
| row | use | route conditions | tier | source |
|---|---|---|---|---|
| ni-p-diamond electroless | shaft / bearing-seat wear | Ni-P or Ni-B bath 50-80 C, 1-50 vol % 1-12 um diamond | modest | US3936577A (expired) |
| ni-diamond electro-co-deposit | wear | Watts Ni / Cr bath | modest | US3762882A, GB1391001A (expired) |
| ni-nanodiamond plate | wear, friction ~0.12 vs ~0.3 | electroplate, 5 nm ND | modest | Liu 2019 [4] |
| nd-epoxy | potting strength | 0.1 phr ND: bend 85 -> 110 MPa | modest | Mostovoy 2024 [4] |
| nd-hbn-oil | bearing lubricant | PAO + 0.5 wt % h-BN + 0.2 wt % ND: friction 0.043 -> 0.017 | modest | Raina 2021 [4] |
| resin-bond | abrasive tooling | Ni-coated diamond, phenolic + SiC, 160 C 30 min | modest | US3904391A |
| vitrified Pb-free | abrasive tooling | SiO2-B2O3-Al2O3-Li2O + BaO, 750 C 2 h Ar | modest-atmosphere | Guo 2024 [4]; Pb-frit US2495607A excluded by byproduct rule |
| brazed | tooling | Ni/Co + 6-26 % Cr, 1093-1160 C dry H2 / vacuum | atmosphere | US3894673A |
| metal-bond | tooling | Fe-Mn-Cu-Sn-C SPS 900 C 35 MPa | press | Cygan-Baczek 2023 [4] |
| diamond-SiC | wear / thermal | carbonise 1100 C Ar, vacuum Si infiltration 1600 C 0.01 Pa (no press) | vacuum | Xing 2023 [4]; US4151686A |
| cu-diamond | heat spreader (CONDUCTS) | coated diamond, melt infiltration 1-15 MPa; 600-940 W/mK | press-lite | [3:S11-S13] |
| pcd-infused insulating substrate | insulating heat spreader | leached sintered PCD + Cu/Ag/glass; 9.2 W/cmK, 1e11-1e12 ohm cm | high press | US4104344A |
All long-duration / high-temperature routes (vitrified, brazed, diamond-SiC, PVD) are surplus-deferrable batch work; kWh per part unknown.

### F. Conductors at kHz
| row | value | source |
|---|---|---|
| printed Cu L-PBF | ~80 % IACS as built, 87 % heat-treated; fill 79 % square | [2:20] |
| printed Cu L-PBF (88 % dense) | 73 % IACS; Cu-Ag10 58.1 % | [2:21] |
| hairpin AC/DC | 4.4 at 1 kHz, 14 at 2 kHz; Al 4.79 at 2 kHz | [2:18] |
| fill by winding | round 35-45 %, litz 35-40 %, hairpin 60-70 % | [2:19] (source text inconsistent) |

Boron (Dustin 2026-12-26): boron does not fully rule a material out, but boron-free alternatives are wanted alongside: the amorphous 2605SA1 and NANOMET rows stay as variants (B; NANOMET also 4 % Co, pseudo-abundant), paired with B-free rows: fe-6.5si melt-spun ribbon (B-free, loss unknown), the 6.5 % Si class (make route unknown), thin 0.1-0.2 mm Si steel, and the alloy-designed 0.35 mm grade [2:6] (composition to read). Not yet surveyed B-free options: soft magnetic composites (iron powder), Fe-Si-Al (Sendust-type), ferrite cores. Open question left:  whether still-air rows should require an emissivity row per surface finish (radiation off when unknown, as the still36 rerun does).

### A2. Conductive fins and fin skins (Dustin 2026-12-26: "thermal conducting materials can be attached to fins to accelerate cooling from a fan")
Fin efficiency tanh(mL)/(mL), m = sqrt(2h / k t) (axf_thermal.sink_resistance), 15 mm x 1.5 mm fin, k from the
thermal table / survey (computed, SIMULATED):
| h W/m2K | PLA 0.18 | geopolymer 0.64 | BN/PLA 2.46 | low-C steel 52 | Al-6061 154 | Cu/diamond ~600 |
|---|---|---|---|---|---|---|
| 5.6 still air | 0.31 | 0.55 | 0.81 | 0.99 | 1.00 | 1.00 |
| 30 | 0.14 | 0.25 | 0.48 | 0.94 | 0.98 | 0.99 |
| 60 | 0.10 | 0.18 | 0.35 | 0.89 | 0.96 | 0.99 |
| 90 shaft blades, 3000 rpm | 0.08 | 0.15 | 0.29 | 0.84 | 0.94 | 0.98 |
Reading: the stronger the fan, the more the fin's conductivity matters; printed / cast fins lose most of a fan's
gain unless a conductor carries the heat along them. Proposed rows / code (not built):
- fin-skin layers: sink gets a layer list (core + attached conductor: Al / Cu strip or foil, Ni-P plate, Cu/diamond
  spreader, BN-filled print); effective in-plane k = sum(k_i t_i) / sum(t_i) (parallel conduction along the fin height),
  plus each layer's bond line (existing bond row) as a series resistance at the base.
- heat-spreader rows (section E cu-diamond, pcd-infused) as base spreaders under the fins; insulating ones where they
  touch the winding.
- every fan design keeps the fan-failed allowance (the conductive fin still helps at still-air h).

## srx-6 36 V follow-ups (2026-12-26, Dustin "Go ahead on all 3")
a. SRM radial S2 "current above the limit": the chop band (+-5 %) is centred on i_ref; when i_ref = driver cap 3.0 A the
   band top reaches 3.15-3.17 A (probe srx6/ovs). Model artefact of the cap, not a fault. Fix (not built): cap
   i_ref at driver_i_max / (1 + band) = 2.86 A. Estimated effect on S2: ~35.5 -> ~33.5 W (basis: 3000 rpm probe, i_ref
   3.0 -> 2.91 A cost 5.4 % torque). Applies to any design whose chop level reaches the cap.
b. Edge reruns (on-advance widened to -6): SRM axial S1 0.153 -> 0.162 (-2/-6), S2 0.132 -> 0.142, S3 0.028 -> 0.031
   (S3 sat on the -6 floor; edge36b rerun over -14..-2 kept -6 / -4: interior, 0.031 confirmed). Hybrid radial S2 off 30 confirmed interior (33-39 lose).
   The on-advance floor 0 was used at 9/12/24 V too: those SRM axial results may also rise (not rerun).
c. Still-air h lower bound (convection only, Nu = 0.525 Ra^0.25, case OD from gates, dT 30 K; radiation omitted):
   h 5.57 (axial, 97 mm) / 5.64 (radial, 92 mm) instead of 10. Hybrid S1 36 V:
   | case | h = 10 | still-air LB | change |
   |---|---|---|---|
   | axial (worst 300/600) | 0.100 N m | 0.076 N m | -24 % |
   | radial 3000 | 0.0896 N m = 28.2 W | 0.0640 N m = 20.1 W | -29 % |
   | radial 5400 | 26.0 W | refused: steel loss alone over 100 C | - |
   The SRM leaders were not rerun at this h (needed for a fair comparison).

### B2. Boron-free cores (srx7-survey/5-boron-free-cores.md, 21 sources, Dustin 2026-12-26 go-ahead)
| row | loss | make route | note |
|---|---|---|---|
| smc-epoxy-1wt | 92.4 W/kg 1 T 400 Hz; 300 W/kg 1 T 1 kHz; B 1.32 T at 5000 A/m | press 800 MPa, cure 150 C 6 h | modest tier (press); Poskovic, Appl. Sci. 12(17):8756 |
| smc-silica-lbl | 76.1 W/kg 1 T 400 Hz; mu_r max 418 | press 800 MPa, cure 180 C 1 h | weak: TRS 27-36 MPa vs 117 epoxy |
| smc-phosphatised (commercial class) | 223.5 W/kg 1 T 400 Hz; 635 at 1 kHz | press, 530 C air | SRM 12/8 Somaloy: 71 % vs 63 % laminated at 4400 rpm, ran to 9800 rpm (Sensors 20(11):3065) |
| fe-6.5si-melt-spun | 17.95 W/kg (W10/400), 46.38 W/kg (W10/1000) as spun | induction melt 1650 C, Cu wheel 20 m/s | "W10" = 1.0 T by convention (paper does not define); thickness not given |
| fe-4.5si-high-mn 0.35 mm | > 25 % below M250-35A at 1 T 3 kHz | hot + cold rolled | sister alloy has 0.4 % Mo (exclude that variant from localizable-anywhere) |
| fe-6.5si-lpbf | figures only; slotted sections cut eddy to 4-10 % of solid | L-PBF ~170 W 0.7 m/s, anneal 1150 C 1 h | cracks |
| sendust-powder | inductor grades only (mu ~35, >= 50 kHz) | press 1800-1860 MPa, anneal 760 C 40 min | no 1 T data: unknown for motors |
| mnzn-ferrite (Co-free grade) | no 0.2-2 kHz loss open; Bs ~0.5 T class | sinter 1310 C 2 h | Curie "typically < 250 C"; low Bs = 1/3 of steel (US 4,935,656, expired) |
Reading: SMC is 3-5x the loss of thin laminations at 1 T, but is press-formable into 3-D shapes and has an open SRM result that beat laminations at 4400 rpm; melt-spun Fe-6.5Si is the best B-free loss figure (comparable to 0.2 mm NO20 class). Mo traces flagged: MoS2 lubricant (Materials 18(18):4405) and AncorLam 0.05 wt % Mo.

## srx-6 36 V cooling cases (2026-12-26, SIMULATED, 32.4 V / 40 °C corner)

Cooling as cooling.py (scratch srx6/cool36): still = Nu 0.525 Ra^0.25 on case OD, ΔT 30 K (h 5.57 axial / 5.64 radial);
fan = 2.6 m/s laminar flat plate + al-6061 fins 15/1.5/5 mm, h_eff over the whole lumped surface (optimistic), h 134 / 138;
fan-failed h ≈ 37 (not run). Axial = worst of 300/600 rpm; radial P = T·ω.

| Case | Still air | h=10 (earlier) | Fan + Al fins | Limit under fan |
|---|---|---|---|---|
| SRM axial S1 | 0.094 N·m (hot 99 °C, 1.83 A) | 0.162 | 0.267 N·m (hot 57 °C) | 3 A cap |
| Hybrid axial S1 | 0.076 | 0.100 | 0.206 N·m (hot 81 °C) | 3 A cap |
| SRM radial S1 3000 / 5400 | 13.5 / 21.9 W | — / 30.8 | 26.2 / **39.9 W** (hot 85 / 75 °C) | 3 A cap |
| SRM radial S2 3000 / 5400 | 14.7 / 21.4 W | — / 35.5 | 22.2 / 37.5 W (hot 48 °C) | 3 A cap |
| Hybrid radial S1 3000 / 5400 | 20.1 W / refused | 28.2 / 26.0 | not qualified (flux left the solved map 2824 / 52 times) | map edge |

Notes:
- Still air ranks SRM above hybrid in both classes (axial 0.094 vs 0.076; radial 5400: 21.9 W vs refused).
- Under fan every design hits the 3 A driver cap, hot spots 48–85 °C: the driver, not heat, is the limit. Cap-hit rows carry the
  chop-band artefact (~5 % high, see overshoot analysis); S1 radial 5400 fan peaks at 2.93 A so it is clean.
- Fan failure: an estimate scaling the whole rise by h (rise ∝ 1/h; basis: lumped card, upper bound since internal resistance does
  not scale) puts SRM radial S1 5400 at ~165 °C at h 37: a fan design needs a thermal cutback to the fan-failed rating
  (long-term limits are hard). Not run.
- Angle-grid edges hit (rerun wanted): SRM axial S1 300 fan on=+6 (top of widened grid); radial still S1/S2 3000 on=0 (bottom);
  radial S2 5400 still off=+6 (top); radial S2 3000 fan on=+6 interior of [0..16] (ok).
- Hybrid radial fan: angle search found ~0.13 N·m but the result is unqualified; needs a larger flux map (i_top > 3.9 A or wider psi).

## srx-6 36 V cooling reruns (2026-12-27, SIMULATED, 32.4 V / 40 °C; commit d73ab324 chop-reference cap 2.857 A)

Fins are always fitted; the fan may or may not run (ruling 2026-12-26). Fins without fan = finned(h_still) ≈ 37 W/m²K,
an UPPER bound (flat-plate still air on every fin face; 5 mm pitch chokes natural convection). Grids widened; no best
angle on a grid edge. Axial = worst of 300/600 rpm.

| Design | Still air (5.6) | h 10 | Fins, no fan (≈37) | Fins + fan (≈135) | Binding limit with fins |
|---|---|---|---|---|---|
| SRM axial S1 | 0.094 N·m* | 0.162* | **0.242 N·m** (80 °C) | 0.244 (55 °C) | driver 3 A |
| Hybrid axial S1 | 0.076* | 0.100* | **0.174** (100 °C) | 0.196 (77 °C; demag flag is a card artefact, see below) | hot spot (no fan) / driver (fan) |
| SRM radial S1 3000 / 5400 | 13.9 / 21.9 W | — / 30.3 | 23.7 / **40.3 W** (85 °C) | 23.9 / 39.9 | driver 3 A |
| SRM radial S2 3000 / 5400 | 14.8 / 20.9 W | — / 33.3 | 20.2 / 34.3 W (58 °C) | 20.3 / 34.3 | driver 3 A |
| Hybrid radial S1 3000 / 5400 | 20.1 W* / refused* | 28.2* / 26.0* | 40.1 / 55.4 W (88 °C) NOT driver-qualified | same | phase peak 4.09 / 3.29 A > 3 A |

(*) earlier runs, before the chop fix.

- The chop fix moved the old headline (SRM radial S2 at 5400, h 10) from 35.5 to 33.3 W, as estimated (33.5).
- Fins without a fan give almost all of the fan's gain: every SRM design is driver-limited at ≈37 W/m²K already.
- Hybrid axial demag flag under fan: the card checks demagnetisation at its own thermal rating (9.13 A under fan, 4.80 A
  fins-only), not at the drive current. It fails at 9.13 A and passes at 4.80 A (margin +0.31); the drive peaks at 3.01 A,
  so the fan result is very likely demag-safe (assumes H falls monotonically with current; not run at 3 A). Proposed:
  check demag at min(card rating, driver cap) or at the drive's peak.
- Hybrid radial: the bigger map (current_top_factor 1.25, top 4.875 A) clears the out-of-domain refusal, but the phase
  current peaks at 4.09 A (3000 rpm) / 3.29 A (5400) above the 3 A driver, and campaign_dspm does not list driver-peak
  misses as a limit (SRM does). Cause not yet traced.

## tsc-fin: general fins, and the still-air channel correction (2026-12-27)

Fins are now general (thermal_schematics ThermalFinShape / ThermalFinArray / ThermalFinWrap rows, element kind
finned-surface, law in materialsScience/engines/fin_array.py; motors axf_thermal.sink_resistance goes through it,
numbers unchanged). The vertical fin-channel correlation (Bar-Cohen & Rohsenow via Kirincic et al., Appl. Sci. 2025,
CC BY) shows the fins-only figure used in the cooling reruns (h ≈ 37, plate h on every fin face) is far too high for
the 5 mm pitch:

| Fin pitch (15 mm / 1.5 mm fins, Al) | h_eff, fins 60 mm tall | fins 100 mm tall |
|---|---|---|
| 5 mm (the cards' default) | 10.7 W/m²K | 6.5 |
| 6.5 mm | 21.5 | 14.1 |
| 8 mm | 27.3 | 20.5 |
| 10 mm | 26.8 | 22.4 |

(ΔT 30 K at 40 °C ambient; vertical fins; optimum gap 6.5 mm at 60 mm, 7.4 mm at 100 mm.) So every "fins, no fan"
result in the cooling reruns is an upper bound by roughly 1.4–3.5x in h; the safe rating must be rerun at the
channel h, and fins meant to work without a fan want a ~8 mm pitch. Horizontal-axis motors (fins round a horizontal
cylinder) have no open correlation held yet; forced flow through the channel (Kirk & Hodes, JFM 2025, CC BY) not built.

## srx-6 36 V fins-only reruns at the channel h (2026-12-27, SIMULATED, 32.4 V / 40 C, vertical fins)

Replaces the "fins, no fan" (h 37) column above. h_eff: 5 mm pitch 6.4-7.8, 8 mm pitch 20-22.5 W/m2K. 20 of 20 runs done.
Axial = worst of 300 / 600 rpm.

| Design | 5 mm fins, no fan | 8 mm fins, no fan | 5 mm fins + fan | Limit at 8 mm |
|---|---|---|---|---|
| SRM axial S1 | 0.107 N m | **0.242** (95 C) | 0.244 | driver 3 A |
| Hybrid axial S1 | 0.082 | 0.137 (100 C) | 0.197 | hot spot |
| SRM radial S1 3000 / 5400 | 15.6 / 24.7 W | 23.5 / **40.5 W** (97 C) | 23.9 / 39.9 | driver 3 A |
| SRM radial S2 3000 / 5400 | 17.6 / 25.8 W | 20.2 / 34.4 W (70 C) | 20.3 / 34.3 | driver 3 A |
| Hybrid radial S1 3000 / 5400 | 22.4 / 9.0 W | 38.3 / **50.7 W** (100 / 99 C) | 40.1 / 55.4 (over the driver) | hot spot |

- 8 mm pitch gives every SRM its full driver-limited output with no fan; 5 mm pitch without a fan is little better than a bare case.
- Hybrid radial at 5400 rpm, 8 mm, no fan: phase peak 2.85 A, inside the 3 A driver (the earlier fan runs peaked at 3.29 A);
  at 3000 rpm 3.04 A, slightly over, as the SRM chop band. Demag margin positive.
- 95-100 C hot spots leave no margin over 40 C air, and a horizontal shaft (fins not vertical) is not covered.
