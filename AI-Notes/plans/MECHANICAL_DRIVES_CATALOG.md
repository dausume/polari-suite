# Mechanical drives catalogue (started 2026-12-01)

Dustin's ask: catalogue these four videos to start a profile of mechanical drives we can use. This is a source list
and a first profile only; no rows are seeded and nothing was downloaded. Drive types map onto `GearTypeDefinition`
rows in `GEARS_PLAN.md` §2 (which already has planetary and cycloidal; capstan, wave-with-rollers and belt are new).

Figures below are the authors' own, read from their pages or READMEs on 2026-12-01. They are single-build hobby
measurements on printed parts, not ratings.

## 1. The four sources

| # | Drive | Video | Author | Files offered | Licence found | Passes our rule |
|---|---|---|---|---|---|---|
| 1 | Capstan (rope) | https://youtu.be/MwIBTbumd1Q | Aaed Musa | 9 STEP + assembly zip + BOM xlsx, github.com/aaedmusa/Capstan-Drive | none (no licence file, none in README) | no |
| 2 | Wave drive with rolling elements | https://youtu.be/zOLQw-TxE7s | Mishin Machine | Onshape parametric gearbox, NEMA 17 housing, gear generator; Python profile script (gist); urals.co/mshn/wgwr | none stated | no |
| 3 | Cycloidal vs belt vs planetary | https://youtu.be/9CDH4NMT_Pc | How To Mechatronics | Onshape links; STL "available soon" on the article | site footer "All rights reserved" | no |
| 4 | Planetary gearbox | https://youtu.be/Ho4AniHtgxM | How To Mechatronics | STEP (1.08 MB) + STL behind an "unlock" step; Onshape document | site footer "All rights reserved" | no |

**FreeCAD or FreeCAD-convertible files:** none of the four offers FreeCAD files. STEP (which FreeCAD imports) exists
for 1 and 4, and Onshape documents (2, 3, 4) can export STEP with an Onshape account. None carries an open-source
licence, so under the source licence rule they are reference only: take the principle and the published numbers,
generate our own geometry.

## 2. What each source gives us

### Capstan drive (source 1)
- Rope wrapped between a small and a large drum; helical grooves on both drums guide the rope; a lead screw tensions it.
- Test stand, per README: PLA, 852 g, 120 degrees of rotation, 8.55:1 (quasi-direct drive), ODrive S1 controller,
  Eagle Power 90KV BLDC motor.
- Claimed character: low backlash, low inertia, low noise, high torque transparency. Limited rotation range.
- Ratio law: drum diameter ratio (to confirm against the article, aaedmusa.com/projects/capstandrive, not read).

### Wave drive with rolling elements (source 2)
- Presented as an alternative to cycloidal and harmonic drives, suited to 3D printing. Chapters: main parts, building,
  second stage and counterbalance, backlash measurement, parametric model.
- The page states no ratio, backlash or sizes. The video itself was not transcribed. **Gap.**

### Cycloidal vs belt vs planetary (source 3), all on the same stepper, author's measurements

| | Cycloidal | Planetary | Belt (GT2) |
|---|---|---|---|
| Ratio | 15:1 | 16:1 (two 4:1 stages) | 16:1 (two 4:1 stages) |
| Efficiency | about 60-66% | about 78-95% depending on fit | about 70% loose, 95-97% tensioned |
| Backlash | about 60 arcmin tight, 150 loose | about 60, 30 with tighter printing | about 45, 25 with more tension |
| After endurance run | failed at about 2 h, visible disk wear | backlash 30 -> 60 arcmin | backlash 25 -> 35 arcmin, belt back wear |
| Mass with motor | about 710 g | about 600 g | about 550 g |
| Bought parts cost | about $28 | about $23 | about $7.50 |

- Author's conclusion: the belt drive performed best overall.
- Bought parts named: 6 mm steel pins, 6x10 bushings, bearings 6807 / 6803 / 6802 / 6801 / 686, GT2 226 mm belts,
  M3 screws. These overlap with the bearing and fastener rows we already hold.

### Planetary gearbox (source 4)
- Two stages of 4:1 = 16:1. Sun 15, planets 15 (three), ring 45, module 1.5. Ratio = 1 + Zring / Zsun.
- Design rules stated: Zring = Zsun + 2 x Zplanet; (Zsun + Zring) / planets must be a whole number; co-prime tooth
  counts recommended for even wear (not done in this build).
- Print settings: 0.1 mm backlash offset in the profile, PLA, 0.02 mm horizontal and 0.04 mm hole expansion.
- Backlash about 18 arcmin (author asks for the method to be confirmed).
- **Do not use the torque figures:** the page reports 20 N at 10 cm as "around 200 Nm"; that is 2 N m. Internally
  inconsistent.

## 3. Openly licensed sources found for the same drive types (GitHub licence field only; licence files NOT yet read)

| Repo | Licence field | What |
|---|---|---|
| looooo/freecad.gears | GPL-3.0 | FreeCAD gear workbench (375 stars, active Nov 2026) |
| Widdi97/FreeCAD-Cycloid-Macro | GPL-3.0 | FreeCAD macro: sketch of a cycloidal disk |
| Source-Robotics/Faze4-Robotic-arm | CERN-OHL-S-2.0 | 6-axis printed arm with cycloidal gearboxes (930 stars, active) |
| timxuti/Integrated-Joint-Actuator | MIT | printed BLDC actuator with internal cycloidal gearbox |
| okanyyurt/Fusion360_Planetary_Gearbox_Generator | MIT | planetary / Wolfrom / cycloidal generator (Fusion, not FreeCAD) |
| tmpk13/Strain-Wave-Gear | MIT | strain wave gear (0 stars, contents not looked at) |

- No openly licensed capstan drive design was found in this search.
- Aaed Musa's OpenQDD-V1 README calls itself open source but the repo has no licence file; his 3D-Printed-Robot-Dog is
  CC0-1.0 (whether it holds a drive of interest was not checked).

## 4. First drive profile (fields to carry per drive type)

ratio law and practical ratio range, stages, backlash, efficiency, back-drivability, rotation range (capstan is
limited), torque limit and what sets it, wear mode, mass, bought parts, printability, and the source of every number.

## 5. Open

- Licence files of the §3 repos to be read before any is used or fetched.
- Wave drive numbers (source 2) need the video or the Onshape model.
- Ask the authors of sources 1 and 2 for a licence? (Dustin's call.)

## 6. Pulled 2026-12-01 on Dustin's ruling ("These sound good")

Shallow clones under `~/mech-app/incoming/drives/`, with `PROVENANCE.json` there. Licence FILES read in each clone.

| Repo | Licence (file read) | Usable in FreeCAD | Size |
|---|---|---|---|
| looooo/freecad.gears | GPL-3.0 | yes: it is a FreeCAD workbench, with 10 FCStd examples | 39 MB |
| Source-Robotics/Faze4-Robotic-arm | CERN-OHL-S-2.0 (strongly reciprocal; README says it was MIT until 2025-09-24) | cycloidal disks as STEP (in a zip, not extracted), rest of the arm as STL; BOM, assembly PDF, URDF | 75 MB |
| timxuti/Integrated-Joint-Actuator | MIT, (c) 2024 Tim Xu | **no**: SolidWorks only (61 SLDPRT, 10 SLDASM), no STEP; needs converting outside FreeCAD | 401 MB |

- Obligations: GPL-3.0 and CERN-OHL-S both require derived designs to be released under the same licence; MIT needs
  the notice kept.
- **Capstan drive: left for now** (Dustin 2026-12-01), no open-source design found. Source 1 stays reference only.
- The other §3 candidates (Widdi97 macro, Fusion generator, tmpk13 strain wave) were not pulled.
- **CERN-OHL-S approved** (Dustin 2026-12-01): "so long as commercial is allowed and it is open source and derivatives
  are good, we can keep it, this should be added to our approved licenses". Faze4 is kept. Obligation carried: a
  design of ours that incorporates its files is published as a whole under CERN-OHL-S, with modification notices and
  a source location, when the design or products made from it are distributed.
- **CERN-OHL-W and CERN-OHL-P also approved** (Dustin 2026-12-01, after a review of both v2.0 texts). P: keep
  notices, note modifications, may relicense, no source duty on products. W: changes to the covered design are shared
  under W; our material that only uses a documented interface described in that design stays ours. When variants are
  combined, the strictest governs.

## 7. Measurement tools needed (Dustin 2026-12-01)

Requirement: we need tools for measuring **backlash** and **torque** of mechanical drives and gearboxes, so drive
profile numbers can be ours rather than the authors'. Nothing is designed or sourced yet; this lists what the
catalogued sources used and what a rig would need. Methods beyond the sources' are general practice, unsourced here.

### What the sources used
- How To Mechatronics (sources 3 and 4): a hand force meter pulled at a lever arm (10 cm or 20 cm) for output torque;
  a digital dial indicator at the same arm for backlash and repeatability, converted to arcminutes. Efficiency was
  taken as measured output torque against motor torque x ratio.
- Their weak points, visible in their own pages: a units slip in the torque figures (source 4), a backlash method the
  author asks viewers to confirm, and motor torque assumed rather than measured.

### Backlash
| Method | Needs | Gives |
|---|---|---|
| Dial indicator at a known radius, input locked, output loaded both ways | indicator, lever arm, a lock for the input, a known reversing load | backlash angle = atan(travel / radius); the load must be stated |
| Encoder on input and output, slow reversal | two rotary encoders, logging | backlash and lost motion, plus torsional stiffness from the slope under load |

### Torque
| Method | Needs | Gives |
|---|---|---|
| Lever arm on a load cell or force gauge, output stalled | arm of known length, load cell, amplifier | static / stall output torque |
| Reaction torque: motor or gearbox body held through a load cell arm | bearing-mounted cradle, load cell | input or output torque while running |
| Brake or second motor as a load, with speed measured | brake or driven motor, speed sensor | torque-speed curve and efficiency (output power / input power) |

Efficiency needs input torque measured, not assumed: either a reaction cradle on the motor or motor current with a
calibrated torque constant.

### What we already hold that could serve
- Diffraction Limited set (`~/mech-app/incoming/diffraction-limited/`, MIT): MT6835 magnetic encoder boards with the
  "magnetic gearing" resolution trick (MicroManipulatorStepper) and the nmWave interferometer for distance.
- The step / proof / jig pipeline, for generating the rig's fixtures and arm as parts.

### Open
- Rig design: one bench rig for both measurements, or separate fixtures.
- Sensor choice and calibration source (load cell range, encoder resolution, reference weights).
- Stated loads and procedures per measurement, so numbers are comparable between drives.
- Where results live: measured values as rows against each drive type, each with its method and load.

### Buy list for now (Dustin 2026-12-01: record the device names and tell someone to buy them)

No rig design for now. Device types only: no makes, models, ranges or prices are chosen here, and none is sourced.

**To measure backlash**
- Digital dial indicator (also sold as a digital dial gauge), with a magnetic indicator stand.
- Lever arm of known length clamped to the output shaft (can be printed).
- A way to lock the input shaft (shaft clamp or the motor held energised).

**To measure torque**
- Digital force gauge (push-pull force meter), used at the same lever arm: torque = force x arm length.
- Or, read directly: a digital torque wrench or torque screwdriver (hand-applied static torque), or a
  torque meter / rotary torque sensor (in-line, for torque while running).

**Useful to both**
- Digital calipers, to measure the lever arm length.
- Calibration weights, to check the force gauge.

The force gauge and dial indicator are the two instruments the How To Mechatronics videos used.
Still to decide when buying: force range and torque range to cover (depends on the motors and ratios we test), and
indicator resolution.
