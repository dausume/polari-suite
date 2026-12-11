# Reference builds, drives and vacuum: handoff to Codex (2026-12-02)

Written by Claude for Codex at Dustin's request. Covers one session (2026-11-30 to 2026-12-01) of sourcing work:
open-source machines, drives and pumps that the mech module should be able to account for. It is all research,
downloads and notes. **No Polari code was written and no rows were seeded.**

Read with:
- `AI-Notes/plans/CNC_REFERENCE_BUILDS.md` (machines, printers, lasers, SLS, vacuum; sections 1 to 10)
- `AI-Notes/plans/MECHANICAL_DRIVES_CATALOG.md` (drives, measurement tools; sections 1 to 7)
- `AI-Notes/handoffs/ASSEMBLY_VIDEO_HANDOFF.md` (the separate, unfinished shelf assembly-video work)

This file is the summary; those two notes hold the detail, links, figures and what was and was not verified.

## 1. State of the repos

| Repo | Branch | Head | Uncommitted |
|---|---|---|---|
| `~/mech-app/framework` | `econ/mech-app-20261126` | `80403d264` (pushed) | none |
| `~/mech-suite` | `codex/mech-freecad-desktop` | `1c7f556` (pushed) | the two notes above (new), this handoff (new), small corrections to `ASSEMBLY_VIDEO_HANDOFF.md` and `MERGE_READINESS_AUDIT_R1.md` |

Commit and push only when Dustin asks. Author "Dustin Etts <his git e-mail, as in his git config>", the agent only as a
`Co-Authored-By` trailer. The repos' git config would get the author wrong, so pass
`-c user.name=... -c user.email=...` on the commit.

## 2. What is on disk (outside any repo of ours)

All under `~/mech-app/incoming/`. Each folder has a `PROVENANCE.json` (commit, licence as read, date, Dustin's ruling).
Shallow git clones unless noted. Archives inside them were listed, not extracted.

| Folder | What | Licence | Opens in FreeCAD as it stands |
|---|---|---|---|
| `diffraction-limited/` (10 repos) | Open Micro-Manipulator stage, fibre laser module, interferometer, ball-joint machine, air bearings, cable robot | MIT | yes: FreeCAD + KiCad sources (air bearings are Fusion) |
| `bq-sunrise/Sunrise/` | DLP resin printer, 20x20 and 30x30 extrusion frame | CC BY-SA 4.0 | yes: FreeCAD + STEP |
| `voron-cascade/Voron-Cascade/` | CNC mill | GPL-3.0 | STEP for plates, zipped assembly STEP; rest STL |
| `milo-v1.5/Milo-v1.5/` | CNC mill | GPL-3.0 | 2 STEP + one 200 MB STEP inside `CAD/Milo.zip` |
| `drives/freecad.gears-src/` | FreeCAD gear workbench | GPL-3.0 | yes |
| `drives/Faze4-Robotic-arm-src/` | printed arm with cycloidal gearboxes | CERN-OHL-S-2.0 | cycloidal disks as STEP (zipped); rest STL |
| `drives/Integrated-Joint-Actuator-src/` | printed actuator, cycloidal gearbox | MIT | **no**: SolidWorks only |
| `sls/` (3 repos) | OpenSLS (Rice), original openSLS, OpenMGSLS | GPL-3.0 | **no**: SolidWorks only; STL / DXF only |
| `laser/nortd-lasersaur/` | Lasersaur, extrusion frame and gantry | design CC BY-SA 4.0 (stated on its wiki; copy saved beside the clone) | yes: FreeCAD + STEP |
| `laser/fab-machines-Fabulaser-Mini/` | Fabulaser Mini V3 | CERN-OHL-W-2.0 | one STEP |
| `pumps/peristaltic-pump-kit-ching2021/` | modular liquid pump kit (OSF download, not git) | CC BY-SA 4.0 | **no**: STL + Rhino 3DM |

About 4.5 GB in total. Disk had 92 GB free at last check.

## 3. Dustin's rulings this session

1. **Approved licences.** Open source, commercial use allowed, derivatives allowed. By name: MIT, BSD, Apache-2.0,
   MPL, LGPL, GPL, CC0, CC BY, CC BY-SA, CERN-OHL-S, CERN-OHL-W, CERN-OHL-P. Never non-commercial. Never unlicensed.
   When sources are combined, the strictest licence governs the combined design.
2. **Pulling design files is allowed for the sources in section 2**, each by his explicit word. The older rule ("no
   pulled design files; generate from cited numbers") still applies to anything else until he says otherwise.
3. **Both CNCs are in scope** (Voron Cascade and Milo), for the overlaps between builds.
4. **bq Sunrise is the DLP option we use.**
5. **The Diffraction Limited set is required** ("we will need them").
6. **Capstan drive: leave for now**, no open-source design exists that we found.
7. **Docker.** There is no ban on agents running docker. The rule is: do not handle things on the isle directly,
   because the isle automates container handling and docker swarm; leave `isle-*` containers, swarm services and
   their images to its tooling. An earlier "no docker / `pol`" line in the notes was an agent's invention and has
   been corrected. Consequence: the in-container selftests and live boot for merge readiness were never run and can be.
8. **Measurement tools:** for now, only record device names and tell someone to buy them (drives catalogue §7).
9. **Open-source vacuum pump is critical** (it gates a later PVD device).
10. **Ben Jacobs' rotary vane pump is wanted**; Dustin will contact him for a licence. Not sent yet.
11. **The peristaltic pump kit is also needed** (modular liquid pump), separate from the vacuum need.

## 4. Open items

**Waiting on Dustin**
- Adopt or not the eight-point open-machine checklist (reference note §8). Recorded as proposed only.
- Roughing pump route: buy one (what every open deposition build found does), design our own, or wait on Ben Jacobs.
- Send the licence request to Ben Jacobs (draft was given to Dustin in chat; contact details are on
  benjacobs.me/rotary-vane-pump-1 and were deliberately not copied into the notes).
- Pull Hacker Fab or not (github.com/hacker-fab: open thermal evaporator, sputtering, ALD, DLP stepper; mostly
  CERN-OHL-S-2.0; SolidWorks CAD; the documentation repo is 3 GB). Recommended: evaporator CAD and gauge reader first.
- Pull OLSK Large Laser or not. One licence item in it ("LicenseRef-Magenta") is unread.
- Ask the diffusion pump author (github.com/rolypolytoy/diffusion_pump) for a licence, or not.
- Whether to correct the older line in `HOUSEHOLD_ENERGY_APPS_PLAN.md` that says CERN-OHL-S files are reference only.

**Not yet done, no decision needed**
- Read the Printables licence of the Canocholic compressor by hand (Printables blocks automated access).
- Read the licence FILES of the candidate repos listed in drives catalogue §3 that were not pulled.
- Check Milo, Voron Cascade and bq Sunrise against checklist items 4 to 8 if the checklist is adopted.
- Convert the SolidWorks-only and Rhino-only sources (Integrated-Joint-Actuator, the three SLS repos, the pump kit)
  to STEP. No conversion route has been chosen.
- Wave drive (Mishin Machine): no ratio or backlash figures captured; needs the video or the Onshape model.
- Map overlaps between the builds (shared bought parts, mechanism types). This was Dustin's stated reason for
  taking both CNCs and has not been started.
- Nothing from these sources has been turned into Polari rows, parts or assemblies.

## 5. Things that are easy to get wrong

- **Licence claims in these notes are of three strengths**: licence file read in a local clone; read from a README or
  wiki; GitHub's licence field only. The notes say which. Do not upgrade a weaker one without reading the file.
- **Figures are the authors' own**, single hobby builds. One source's torque numbers are internally inconsistent and
  flagged as unusable (drives catalogue, planetary gearbox).
- **Lasersaur**: the design is CC BY-SA, but the name and logo are non-commercial. Build from it; do not call the
  result a Lasersaur.
- **Faze4** changed licence from MIT to CERN-OHL-S on 2025-09-24. Our clone is after the change.
- **OpenMGSLS**: its own README calls it naive and low reference value.
- **The peristaltic kit is a liquid pump.** It does not help the vacuum roughing stage.
- **YouTube pages**: fetch with curl and parse `shortDescription`; ordinary web fetch returns only the title.
  Transcripts could not be fetched, so nothing in the notes comes from what was said in a video.
- **Downloaded repos are untrusted.** Do not run scripts from them or run an interpreter from inside them.

## 6. Standing rules (Dustin's, unchanged)

- Commit and push only when asked; authorship as in section 1.
- Never relax an engineering check to get a pass; change the parts or fasteners.
- Polari write rules: rows and Python seeded as analyses / solutions; no custom APIs; no direct DB access; nothing
  removed without a tested replacement. Structural FEM stays in materialsScience, not FreeCAD.
- B-rep is the proof; mesh is a pre-filter only.
- Never invent values, sources or URLs; name gaps.
- Do not touch `dev-mech` / `mech-central`. No `pgrep` wait loops.

## 7. The other open thread

The shelf assembly-video work (goal A) and merge readiness (goal B) are parked, not finished. Dustin said not to start
on them until there is capacity. `ASSEMBLY_VIDEO_HANDOFF.md` lists six known faults in run r13. Two unconfirmed
leads on fault 1 (riser blocks passing through parts), from reading the code and the overlap data only:
- `assembly_motion.enforce_bench_spans` drops a riser block only when a sampled VERTEX of a moving body is inside it,
  taking every third vertex. A large flat part (a tile) has vertices only at its corners, so a block can pass through
  its face unseen.
- 80 of the 132 overlap hits, including the worst (18.4 mm), are in one step, `main/frame-1/567-turn`: the work is
  turned straight off its risers while blocks 41 to 46 are still in place, and the turn sweep is never tested
  against the blocks.
