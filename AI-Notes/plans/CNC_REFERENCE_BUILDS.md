# CNC reference builds (noted 2026-11-30)

Dustin's ask: note the build in the video below, plus one or two open-source CNC machines, as reference builds the
mech module should be able to account for if models of their parts can be found. Nothing has been downloaded or
modelled; this is a pointer list only.

## 1. The video Dustin linked

- "This Worked SO MUCH Better Than Expected", Know Art (Aldo), published 2026-07-07, 19 min.
  https://youtu.be/hQMCz1pG2Ns
- The machine is the **Makera Carvera Air**, a commercial desktop CNC mill (sponsored video).
  https://www.makera.com/products/carvera-air
- **Not open source.** No design files or licence are offered in the description. It is a reference build only, like
  the 8020 cabinet playlist: watch for what it does, take no dimensions or files from it.
- **Gap:** the transcript could not be fetched, so what he machines in the video is not recorded here. Only the title,
  channel and description were read.

## 2. Open-source CNC machines (licence read from each repo's GitHub licence field)

| Machine | Repo | Licence | Part models in the repo |
|---|---|---|---|
| Voron Cascade | https://github.com/VoronDesign/Voron-Cascade | GPL-3.0 | 10 STEP (machined plates, mounts), 97 STL, 14 DXF panels, 9 PDF drawings, one Fusion assembly (`CAD/Voron_Cascade_Assembly.f3d`, 51 MB), a BOM spreadsheet |
| Millennium Machines Milo v1.5 | https://github.com/MillenniumMachines/Milo-v1.5 | GPL-3.0 | 56 STL, 2 STEP (XY plate, Z mounting plate), 1 DXF, a `CAD/` folder and 2 zip archives (not opened) |

- Both licences allow commercial use, so both pass the source licence rule. GPL-3.0 is copyleft: anything derived from
  their files carries the same licence and attribution.
- **Ruled by Dustin 2026-11-30: both machines are in scope**, for more reference mechanisms and for the overlaps
  between the two builds (shared bought parts and mechanism types are the first thing to map).
- Voron Cascade fits the existing order of work (Voron is already the next target after furniture).
- Checked and dropped: V1 Engineering MPCNC / LowRider (non-commercial licence, not verified here, excluded on that
  basis until read), Maslow 4 (no licence stated on the repo checked).

## 3. Open point for Dustin

The standing rule is "no pulled design files; generate designs from scratch from cited numbers". Using these builds'
own part models conflicts with that as written. Options: (a) keep the rule and regenerate each part from its
drawings / BOM dimensions, citing the repo; (b) allow GPL-3.0 files from these two repos as reference geometry with
provenance recorded. No files are fetched until this is ruled.

## 4. What "account for" would need (not started)

- BOM rows for each machine's bought parts (extrusion, linear rails, ballscrews, spindle, steppers) mapped onto existing
  catalogue rows where they exist.
- Part rows for the machined plates and printed parts.
- The same step / proof / video pipeline as the shelf unit, once the r13 faults in
  `handoffs/ASSEMBLY_VIDEO_HANDOFF.md` are fixed.

## 5. Diffraction Limited (GitHub user 0x23): downloaded 2026-11-30 on Dustin's instruction

Dustin: "we definitely need their projects downloaded and referenced, we will need them." This is an explicit
exception to "no pulled design files" for this source only; the open point in §3 still stands for the CNC repos.

- Video: "Micro-Fabrication with a Fiber Tip" (fibre immersion 3D printing), https://youtu.be/UvV2CH5il3Q
- Local copy: `~/mech-app/incoming/diffraction-limited/<repo>/` (shallow clones, 200 MB, outside any repo of ours).
  Commit hashes, licence lines and file counts: `PROVENANCE.json` in that folder.
- All ten are MIT (licence file read in each clone). MIT needs the copyright and licence notice kept with copies.

| Repo | What | Sources |
|---|---|---|
| MicroManipulatorStepper | Open Micro-Manipulator: sub-micron XYZ stage, hardware v4.0, G-code over USB, 2 PWM tool outputs | 26 FreeCAD, KiCad boards, firmware, BOM, build guide |
| OpenMicroManipulatorGUI | Python control program with camera view and G-code runner | Python |
| FiberCoupledLaserModule | Fibre-coupled laser diode module | 11 FreeCAD |
| FiberImmersion-Micro3DPrinting | The printing method in the video | README only ("under construction") |
| nmWave-Interferometer | Interferometer for distance measurement | 20 FreeCAD, 4 STEP, KiCad parts, firmware |
| BallJointEmbossingMachine | Makes the stage's ball joints | 31 FreeCAD, 2 STEP, firmware |
| MicroManipulator | Earlier manipulator design | 16 FreeCAD |
| open-air-bearings | Air bearing design and simulation | 4 Fusion files, Python |
| CableRobot3DPrinter | Cable-driven parallel printer | 19 STEP, 43 STL, firmware |
| SFPModuleTester-Esp32S2 | SFP fibre module tester | one Arduino sketch |

- Not fetched: QuietAirCompressor and WaveSimulator2D (no licence file), Smoothieware and PoissonRecon (forks of
  other people's work).
- Compatibility idea, untested: carry the micro-manipulator as a fine tool head on a coarse gantry (Voron Cascade or
  Milo); both sides speak G-code.

## 6. Resin printers checked (not downloaded)

- Pass the licence rule: Prusa SL1 parts (MSLA, GPL-2.0, github.com/prusa3d/Original-Prusa-SL1), LittleRP2 (DLP,
  CC BY-SA 3.0+, github.com/goopyplastic/littlerp2), bq Sunrise (DLP, CC BY-SA 4.0, FreeCAD sources,
  github.com/bqlabs/Sunrise).
- Fail (non-commercial hardware): Lite3DP S1 and Gen 2 (CC BY-NC-SA 4.0), Prometheus MSLA (CC BY-NC 4.0 per its
  project page).
- Neither DLP repo is active: LittleRP2's last design upload was 2020 (README edit 2024); Sunrise's last commit was
  March 2016.
- Parts overlap with our extrusion work (from each README / file list, 2026-11-30):
  - **bq Sunrise:** frame is 20x20 and 30x30 aluminium extrusion (1958 mm and 1378 mm), hammerhead nuts (about 196
    and 52), DIN912 M4x8 and M6x10 bolts, smooth rods, a NEMA motor, printed joints; GRBL on an Arduino CNC shield;
    Optoma ML750 projector with modified focus. FreeCAD sources (Assembly 2 workbench) and STEP per part.
  - **LittleRP2:** no extrusion. Laser-cut flat panels (41 DXF), 15 printed parts, one `assembly.STEP`; MGN12 rail and
    TR8x2 leadscrew options; 25 micron XY with two named projectors; build up to 120 x 80 x 200 mm with add-ons.

## 7. Rulings 2026-11-30 (Dustin)

- **bq Sunrise is the DLP option we use.** Downloaded to `~/mech-app/incoming/bq-sunrise/Sunrise/` (shallow clone,
  246 MB; 30 FreeCAD, 26 STEP, 27 STL; `PROVENANCE.json` beside it). CC BY-SA 4.0: attribution, and anything derived
  from its files carries the same licence. Its GRBL firmware fork is a separate repo, not fetched.
- **The Diffraction Limited set is required** (§5, already downloaded).
- **Pull the Milo and Voron Cascade** (closes the open point in §3 for these two repos). Shallow clones with a
  `PROVENANCE.json` beside each:
  - `~/mech-app/incoming/voron-cascade/Voron-Cascade/` (240 MB, commit 6e6f5ed2d5), GPL-3.0 licence file read;
  - `~/mech-app/incoming/milo-v1.5/Milo-v1.5/` (503 MB, commit cecc5a616a), GPL-3.0 licence file read. Its `CAD/`
    folder holds two zip archives, listed but not extracted.
  GPL-3.0: commercial use allowed; anything derived from these files carries the same licence.

## 8. SLS (laser sintering) candidates and a proposed machine checklist (2026-12-01)

Dustin shared a screenshot of a ChatGPT answer. Its claims were checked against the repos; the checklist is its
proposal, **not yet adopted by Dustin**. Nothing downloaded.

### Proposed minimum requirements for any machine in Polari's manufacturing ecosystem (from the screenshot)
1. Unrestricted commercial and noncommercial use.
2. Permission to manufacture and sell machines.
3. Permission to modify and redistribute designs.
4. Accessible, editable mechanical CAD files.
5. Accessible PCB schematics and layouts.
6. Open-source firmware and control software.
7. No mandatory proprietary cloud services.
8. Independently obtainable or locally replicable replacement parts.

Items 1-3 are what the source licence rule already requires. Items 4-8 are new and stricter than anything ruled so
far (Milo, Voron Cascade and bq Sunrise would each need checking against 4-6).

### The three repos named, as verified (GitHub licence field + licence file header + file listing)

| Repo | Licence | Last push | Mechanical CAD | Electronics / firmware | Notes |
|---|---|---|---|---|---|
| github.com/MillerLabFTW/OpenSLS | GPL-3.0 | 2020-10 | SolidWorks (111 SLDPRT, 2 SLDASM), 88 STL, 34 DXF; no STEP | firmware source in repo (C / C++); no PCB design files found in the listing | Rice University; R1-R3 for nylon / wax, R4 for carbohydrate powders; PLOS ONE paper (2016) with BOM and wiring in the supporting info |
| github.com/andreasbastian/openSLS | GPL-3.0 | 2013-12 | SolidWorks (110 SLDPRT), 34 STL, 11 DXF | none | the original R1 / R2 designs, superseded by the Miller Lab repo |
| github.com/qiayuanl/OpenMGSLS | GPL-3.0 | 2022-04 | SolidWorks (796 SLDPRT, 99 SLDASM), 9 STL | an `Eagle` folder (PCB), Arduino firmware, Matlab | README: "developed in high school, is very naive and low reference value, please refer to it with caution" |

- The screenshot's statements hold: all three are GPL-3.0, and the OpenMGSLS author does warn against relying on it.
- Against the checklist: all three pass 1-3 and 6. All three fail "FreeCAD-readable" as they stand: the CAD is
  SolidWorks with no STEP, so only STL / DXF open in our toolchain without a conversion step. OpenSLS shows no PCB
  files (item 5).
- OpenSLS is a laser-cutter-based design (the laser cutter's gantry and laser do the sintering), per its paper title;
  the build details were not read here.

**Pulled 2026-12-01** (Dustin: "I think we can pull all 3"): shallow clones under `~/mech-app/incoming/sls/`
(`MillerLabFTW-OpenSLS/`, `andreasbastian-openSLS/`, `qiayuanl-OpenMGSLS/`), `PROVENANCE.json` there, GPL-3.0 licence
file read in each. The 8-point checklist is still not adopted.

## 9. Laser cutters / engravers: overlap with what we have built (2026-12-01)

Dustin shared two ChatGPT screenshots naming four open laser cutters and asked which are most compatible with, and
overlap most with, what we have built (extrusion frames with slot nuts and screws, printed parts, FreeCAD, KiCad,
G-code machines). Checked against the repos; nothing downloaded.

| Machine | Repo | Licence (as read) | Frame | CAD we can open | Control | Last push |
|---|---|---|---|---|---|---|
| Lasersaur | github.com/nortd/lasersaur | design CC BY-SA 4.0, software GPL-3 (stated on the project wiki; the repo has no LICENSE file); name and logo CC BY-NC-ND | T-slot aluminium extrusion for frame AND gantry; carriages roll directly on the extrusions; XL timing belts, NEMA steppers; Misumi BOM | FreeCAD (5 FCStd), STEP zips, DXF, Rhino | own DriveBoard + LasaurApp / DriveboardApp | 2025-04 (latest model file v17.03) |
| Fabulaser Mini V3 | github.com/fab-machines/Fabulaser-Mini | CERN-OHL-W-2.0 hardware, CC BY-SA 4.0 manual, GPL-3 firmware | interlocked aluminium plates; linear rails and shafts | one STEP (65 MB) + Fusion | grblHAL on Teensy 4.1 | 2026-01 |
| OLSK Small Laser V2 | github.com/Open-Lab-Starter-Kit/OLSK-Small-Laser | CERN-OHL-W-2.0 | the Fabulaser Mini design | STEP + Fusion | grblHAL on Teensy 4.1; PCB in OLSK-Electronics | 2025-08 |
| OLSK Large Laser V3 | github.com/Open-Lab-Starter-Kit/OLSK-Large-Laser | CERN-OHL-W-2.0 hardware; LICENSES folder also lists AGPL-3.0, GPL-3.0, CC0 and a "LicenseRef-Magenta" (not read) | enclosed housing (frame material not stated in README) | STEP zip + Fusion | grblHAL Teensy 4, own OLOS V2 software, tool changer | 2025-05 |
| Buildlog.net 2.x | buildlog.net (no canonical repo found) | CC BY-SA 3.0 per the screenshot, **not verified** (site pages returned 404 / 403) | aluminium extrusion per the screenshot | not verified | not verified | old; third-party forks 2013-2021 |

Stated specs (authors'): Lasersaur 1220 x 610 mm, 120 W CO2, 0.03 mm/step theoretical; Fabulaser Mini 600 x 400 mm,
40 W CO2, 0.05 mm; OLSK Large 1000 x 700 mm, RF CO2 60 W / 40 W or 40 W diode.

### Overlap ranking
1. **Lasersaur: most mechanical overlap.** Extrusion frame and gantry, slot fasteners, belts and steppers, and it
   ships FreeCAD and STEP models. Weak points: custom controller (not GRBL), licence stated on a wiki not in the
   repo, design last revised 2017, 120 W CO2 is a large and hazardous machine.
2. **Fabulaser Mini / OLSK Small: most complete and current package.** Approved licence, STEP, BOM, wiring schematic,
   PCB files, grblHAL (same G-code family as bq Sunrise's GRBL), and an interactive step-by-step 3D assembly manual
   (the same kind of output as our assembly-step work). Frame is aluminium plate, so little extrusion overlap.
3. **OLSK Large:** same family, more features (tool changer, multiple laser sources); unknown licence item to read.
4. **Buildlog 2.x:** unverified; skip unless a source with files and a readable licence is found.

The OLSK organisation also publishes a small and large CNC, 3D printers, a vinyl cutter and a 3D scanner under the
same licences, with shared electronics (OLSK-Electronics, CERN-OHL-W-2.0).

**Pulled 2026-12-01** (Dustin: "yes pull those two you suggested"): Lasersaur and Fabulaser Mini, shallow clones
under `~/mech-app/incoming/laser/` with `PROVENANCE.json`. Lasersaur's licence page was saved from the project wiki
beside the clone, since the repo carries no licence file. OLSK Large and Buildlog 2.x were not pulled.

## 10. Vacuum pump: flagged critical by Dustin (2026-12-01)

Dustin: "open source vacuum pump is critical" (it gates the PVD device). Nothing downloaded. Status: **no openly
licensed, FreeCAD-usable vacuum pump design has been found yet.**

### The video
- "Can You 3D Print an Air Compressor?", Canocholic, 2025-02-07, https://youtu.be/zIAosF5hnVg
- A mostly 3D-printed air compressor; the video has a pressure test and a short "Vacuum Pump" chapter (9:32) running it
  as a vacuum pump. Files: https://www.printables.com/model/1175682-mostly-3d-printed-air-compressor
- **Licence not read**: Printables refused automated access (HTTP 403). Printables models are often non-commercial,
  so this must be read by a person before use. Figures (pressure, vacuum reached) were not transcribed.

### What a PVD system needs (general knowledge, not from a cited source here)
Two pump stages: a roughing pump (rotary vane, scroll or diaphragm) down to rough vacuum, then a high-vacuum pump
(diffusion or turbomolecular) backed by it. A printed piston compressor run in reverse is at best a weak roughing
stage; printed plastic also outgasses and leaks. The diffusion pump is the high-vacuum type with no moving parts,
which makes it the realistic one to build ourselves.

### Candidates found
| Candidate | What | Licence | Files | Verdict |
|---|---|---|---|---|
| github.com/rolypolytoy/diffusion_pump | compact diffusion pump, 250 mm tall x 200 mm diameter, for CNC machining in aluminium or stainless | **none in the repo** | FreeCAD (2 FCStd) + STEP | not usable as it stands; also its jet assembly is adapted from a GrabCAD model of unknown licence, and the author says it is unbuilt ("There's only one way to find out") |
| github.com/MRCSTJM/BlockVacPump | medical suction pump from bought blocks | LGPL-2.1 (GitHub field) | not looked at | low vacuum, not relevant to PVD |
| github.com/0x23/QuietAirCompressor (Diffraction Limited) | small quiet air compressor | no licence file | not fetched | reference only |
| turbo pump controllers (0xDBFB7/varian-turbo-controller MIT; lucysrausch/stm32-turbotronik no licence) | controllers for bought turbomolecular pumps | as listed | n/a | useful only with a second-hand pump |

A MDPI paper (mdpi.com/1820476) reports heat-treated, 98 % infill printed parts sealing for vacuum use; not read in
full. The OHO wiki has a vacuum pump category (en.oho.wiki/wiki/Category:Vacuum_pumps) that could not be reached.

### Open
- Read the Printables licence by hand.
- Ask the diffusion pump author for a licence, or design our own from the open-access paper they cite.
- Decide whether the roughing stage is bought (the common route) and only the high-vacuum stage is open.

### Deeper search for open ROUGHING pump designs (2026-12-01): none found

Searched: four extended web searches (rotary vane; scroll; diaphragm / membrane incl. HardwareX and Journal of Open
Hardware; generic DIY roughing pump with licence terms), a homemade-build search, and 14 GitHub searches by pump type
(rotary vane, scroll, diaphragm, membrane, liquid ring, Roots, piston, sorption, Tesla, FreeCAD / OpenSCAD, topic
open-hardware). Printables and Thingiverse could not be searched directly (automated access refused), so a design
may exist there unseen.

| Type | Closest thing found | Why it does not serve |
|---|---|---|
| Rotary vane | Ben Jacobs' machined pump (benjacobs.me/rotary-vane-pump-1): Teflon vanes milled to +-0.0005 in, cast aluminium housings | no files, no licence, no measured vacuum; drawings only as images |
| Rotary vane | GrabCAD / TraceParts models | vendor or unlicensed uploads |
| Scroll | github.com/padithya1122-bot/scroll-compressor-design | a slide deck, no licence, a refrigerant compressor |
| Diaphragm | github.com/iLikeTrioxin/DiaphragmPump (16 OpenSCAD files) | no licence, no README, 0 stars |
| Liquid ring | github.com/smwrdthing/lirics (MIT) | design / modelling SOFTWARE for liquid ring pumps, no hardware; could help us design one |
| Piston | the Canocholic printed compressor (video above) | licence unread; printed, weak vacuum |
| Peristaltic (HardwareX papers) | open, some CC BY-SA | liquid pumps, not gas vacuum pumps |

- A home-machinist forum thread advises against building a rotary vane pump (tight tolerances, grinding needed) and
  gives single-stage oil-sealed pumps about 100 mTorr and two-stage about 10 mTorr (forum figures, commercial pumps).
- **What the open fab community does: buys the pumps.** Hacker Fab (CMU and partner universities,
  docs.hackerfab.org, github.com/hacker-fab) publishes open thermal evaporator, DC / RF sputtering and ALD builds
  and uses a bought rotary vane roughing pump plus a bought turbo pump (their evaporator guide names a Pfeiffer
  Hi-Cube 80; their sputter guide gives a base pressure of 5 to 10 mTorr on the roughing pump alone).

### Hacker Fab: directly relevant to the PVD goal (not downloaded)
- Default licence CERN-OHL-S-2.0 (approved); their docs describe a licence stack that also names MPL and CC BY, and
  some repos carry extra NOTICE files or no licence at all, so each repo needs reading.
- `hacker-fab/thermal-evaporator`: CERN-OHL-S-2.0, vacuum chamber CAD, SolidWorks only (35 SLDPRT), last push 2023.
- `hacker-fab/gitbook`: CERN-OHL-S-2.0, the build documentation (3 GB, mostly images).
- `hacker-fab/RF-sputtering-chamber-CMU-version-` (licence file points at the standard stack plus a NOTICE),
  `Sputtering-Controls` and `ald` (no licence file), `uw-p901-reader` (CERN-OHL-S-2.0, vacuum gauge reader PCB),
  `QCM_Controller` (no licence; film thickness monitor), `stepper` (MIT; DLP photolithography stepper software).
- They maintain a fork of Diffraction Limited's MicroManipulatorStepper, so their toolchain already overlaps ours.

### Position after the search
No open roughing pump design is available to adopt. Options: (1) buy the roughing pump, as every open deposition
build found does, and keep the rest open; (2) design our own, most plausibly a diaphragm or liquid ring type, since
rotary vane needs ground tolerances; (3) keep watching. Dustin to choose.

### Rulings 2026-12-01 on the pump search (Dustin)

**Ben Jacobs' rotary vane pump: wanted; needs a licence from him.** "Ben Jacob's looks good, we will need to reach out
to him for a license and he left contact information."
- Page: https://benjacobs.me/rotary-vane-pump-1 (machined pump, Teflon vanes to +-0.0005 in, sand-cast aluminium
  bearing housings; drawings shown as images; no files, no licence, no measured vacuum).
- His contact details (an email address and a phone number) are on that page; they are not copied into this note.
- **Outreach not sent.** To ask for: (1) a licence on the design and drawings that allows commercial use and
  derivatives (MIT, CC BY, CC BY-SA or CERN-OHL would all pass our rule), (2) the CAD or drawing files, ideally STEP,
  (3) any measured ultimate vacuum and pumping speed.

**Peristaltic pump kit: adopted and pulled.** "this looks modular and very useful although it is different from what
I was looking for, we do also need that."
- Ching et al., "Highly-customizable 3D-printed peristaltic pump kit", HardwareX 10 (2021) e00202,
  doi 10.1016/j.ohx.2021.e00202; files at doi 10.17605/OSF.IO/EX29V.
- Licence: CC-BY-SA 4.0 per the paper's specification table; the OSF record is tagged CC BY 4.0. Both pass; treated
  as CC BY-SA 4.0. The paper's text itself is CC BY-NC-ND and was not copied.
- Authors' figures: flow 0.02 to 727.3 microlitres per minute; smallest pump 20 x 50 x 28 mm; cost about 51 USD;
  SLA-printed parts, Arduino, a small geared stepper (not NEMA), no ball bearings; modular standardised units.
- It is a LIQUID pump (microfluidics), not a gas vacuum pump: it does not serve the PVD roughing stage.
- Local copy: `~/mech-app/incoming/pumps/peristaltic-pump-kit-ching2021/` (`PROVENANCE.json`, three OSF zips, not
  extracted): 22 STL parts, the design in Rhino 3DM, one laser-cut file, two Arduino sketches. No STEP or FreeCAD
  source; the 3DM needs converting to be editable in our toolchain.
