# Voron 0.2 and 2.4 full models, and the printer fleet (vtw) — sub-plan I of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** §3.1 and §3.2 are confirmed, with one correction of emphasis: the 0.2 chassis work (96 files) is Python and JSON outside the object tree, so vtw-1 is a promotion to rows; the printer splice was already specified as mxc-8 (`MECH_FREECAD_INTERCHANGE_PLAN.md` §9.3). vtw-0 is absorbed into dma-6; CoreXY ghost drives need a named sub-slice; ASA is not in the material model. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN.** The fleet capability rows (§2) are part of F2 / pfp-0, so they come NOW. The full models (§3)
come after the printed-furniture proof (G): **Voron 0.2 first, then Voron 2.4.** They are the first full
embedded-systems targets: frame, motion, electronics and firmware of real machines.

His words (2026-11-28): "the voron 0.2, and voron 2.4 we definitely need defined in detail we will have complete
simulations of those two and need to be able to manufacture equivalents of them as well eventually. And then we have
other less open source options we should have dimensions and capabilities recorded for but do not need complete
simulations of."

Clarified (2026-11-28): "We should just do the full voron 0.2, not the 2.4, it can come after furniture since we
already have a lot of it", then "we still want the full 2.4 simulation it is just 0.2 is priority since we already have
most of that simulation in terms of models." So both get full models; the **Voron 0.2 is first** because most of its
model already exists (§3.1). The 2.4 follows, reusing the 0.2's machinery.

## 1. Two tiers

| tier | machines | what we record |
|---|---|---|
| **Full** | **Voron 0.2** (priority; kit owned, unassembled), then **Voron 2.4** with our **Sovol SV08** as its variant (§3a) | ManufacturingCapability rows **and** a complete model of the machine itself: every part, the assembly, motion, electronics, firmware config, simulations, and a manufacturing route for building an equivalent |
| **Capability only** | the Nova Labs fleet and other closed or less open machines (§2) | ManufacturingCapability rows only: materials, dimensions, scales, tolerances, throughput, access. No internal model. |

## 2. Capability-only fleet (seed in pfp-0; every value cited from the maker's spec page at seed time)

Source for what Nova Labs (Fairfax, VA) has: portal.nova-labs.org class and sign-off listings, and the Nova Labs
Facebook page (as Dustin found them, 2026-11-28). Re-check on the portal before seeding; fleets change.

| machine | process | sign-off (access requirement) | usable now? (Dustin holds FDM 101 only, 2026-11-28) | expected build volume, mm (verify) |
|---|---|---|---|---|
| Prusa MINI | FDM | 3D Printer FDM 101 | **yes** | 180 × 180 × 180 |
| Prusa MK3S | FDM | FDM 101 | **yes** | 250 × 210 × 210 |
| Prusa MK4S | FDM | FDM 101 | **yes** | 250 × 210 × 220 |
| Prusa CORE One | FDM | FDM 101 | **yes** | 250 × 220 × 270 |
| Prusa XL (5-tool, multi-material) | FDM | FDM 101 + XL sign-off | no: needs the XL sign-off | 360 × 360 × 360 |
| Bambu Lab (model unknown) | FDM | per class listing (confirm) | unknown | model to confirm |
| Folgertech FT-6 (donated, large bed) | FDM | tested, status unknown | unknown | to confirm |
| Phrozen Sonic 4K (fleet) | resin LCD, ~50 µm XY | SLA-LCD High Resolution | no: needs the SLA-LCD sign-off | to confirm |
| Phrozen Sonic Mega 8K S | resin LCD | SLA-LCD | no | to confirm |
| Anycubic Photon Mono M7 Max | resin LCD | SLA-LCD | no | to confirm |

Sign-offs are data: a `held` list per person. A machine needing a sign-off not held is graded like a catalog tool, and
the gap names the sign-off to take ("printable on Prusa XL after the XL sign-off").

This needs a third **availability** value besides `owned` and `catalog`: **`shared-access`**. That covers a tool at a
makerspace, with the access requirement (sign-off class), location and booking notes as data. Feasibility can then
answer "makeable with our own tools", "makeable at Nova Labs after sign-off X", or "needs a tool we cannot reach".
Dustin holds the FDM 101 sign-off only (2026-11-28).

Owned machines also need a **state**, separate from availability: `unassembled` / `commissioning` / `operational` /
`down`. Feasibility uses operational tools by default. It can also run a "once built" scenario that includes
unassembled owned machines, which answers "what could we make after finishing the Voron builds".

Resin machines bring their own limits: XY pixel size, layer height, vat footprint, minimum wall, drain holes, supports.
Post-processing is required (wash, UV cure), with an effect on material condition. Their materials (standard,
tough, ABS-like resins) need core material rows; until then, resin parts are graded invalid for structure.

## 3. Full models: Voron 0.2, then Voron 2.4

Licence: the Voron design repos are GPL-3.0 (copyleft, not NC), so they are allowed sources. The existing 0.2 work
imports the pinned upstream CAD as the **reference** (source-bound identities, hashes). Our families reproduce the
parts from cited dimensions, and the source CAD checks them. Anything we redistribute that is derived from the source CAD
carries GPL-3.0; family-generated parts are our own.

**Owned, not yet assembled** (Dustin, 2026-11-28: "the voron machines are not put together"). So:
- the Voron capability rows are `owned` with state `unassembled`;
- the full models are also the **build guides**: the existing staged-assembly, checklist and tree work for the 0.2 is
  the assembly sequence for the real kit;
- parts in the kit can be measured now; machine behaviour (travel, resonance, accuracy) is measured after
  commissioning, and goes back into the model and the capability row as measured facts;
- the build instructions (animations and sheets) are generated by sub-plan J from this model;
- the twin can check the build: kit inventory against the source BOM, and assembly steps against the model.

### 3.1 What exists for the Voron 0.2 (the reason it is first; review must inventory it)

- **Source pin:** VoronDesign/Voron-0 commit `a4d02db92a7dd71e8f2c72d6f74f6bc3b9d020c8` (GPL-3.0). The full upstream
  CAD document has its SHA-256 pinned, and is imported to FCStd / STEP (`~/collab/voron-full-source-20261121`).
- **Assembly model:** `mech/custom/chassis/` (96 files). It holds:
  - assembly inventory, tree and staged assembly;
  - the Voron checklist and tree (`voron_checklist.py`, `voron_tree.py`: structure, motion, bed, toolhead,
    enclosure);
  - frame joint plan and frame hardware;
  - rail capture, mounting and module recipes; XY module recipe; idler stack recipe;
  - heat-insert, square-nut, shim and spacer catalogs;
  - prescribed motion, helical dynamics, rigid mass properties;
  - geometry proof gate, physics readiness.
- **Specimen:** `mech/custom/voron/` holds the A-idler specimen: 38 rows, a bearing revolute reduction on the
  `mech-motion-run` analysis, and the Blender scene. Commits 5f3ee52a5 and 70c175c35.
- **Packages:** `~/collab/voron-*` (2026-11-17..22) hold the phased visualization, staged assembly, render modes and
  video. Note that Phase 0 is display only: parts may pass through each other.

What is missing for "full": native-solid final poses, the complete joint network, CoreXY / Z kinematics on the real
joints, materials bound to the core model, electronics placement and wiring, firmware in the loop, and the
make / procure build report.

### 3.2 What exists for the Voron 2.4 (`modules/voron`)
- **Firmware side:** PrinterDefinition with models voron-2.4 / voron-trident / voron-0 / equivalent-corexy, and bed_x/y/z;
- PrinterBoard (Octopus, EBB36, Linux host MCU) and PrinterState;
- Klipper printer.cfg generation (board pins, Z drive per model, leveling section);
- the Debian guest provisioner;
- one seed, `voron-2.4-350`, in mode `sim`: the firmware stack runs on the host MCU **with no motion physics** and no
  mechanical model. The `voron-0` model value, its single Z and TR8x8 Z drive already exist; a voron-0 seed does not.
- No 2.4 mechanical model yet. It reuses the 0.2's chassis machinery (inventory, tree, rails, frame joints), on 2020
  extrusion, with a flying gantry on four belted Z motors and quad gantry leveling.

**What the full model adds** (each part a mech family or a library part, so sizes vary by function):

| layer | Voron 0.2 (first) | Voron 2.4 (second) | reuses |
|---|---|---|---|
| Frame | 1515 extrusion cube, panels (from the pinned source) | 2020 extrusion cube, panels; sizes 250 / 300 / 350 | chassis frame joint plan; extrusion lattice / beams (1515 profile to add) |
| Motion | CoreXY on small linear rails; single-Z bed on a TR8x8 leadscrew | CoreXY; flying gantry on four belted Z motors (80:16), quad gantry leveling | chassis rail / XY recipes, prescribed motion, MechJoint, motion engine |
| Toolhead | Mini Stealthburner class | Stealthburner + Clockwork 2 | printed-part families, hotend as library part |
| Electronics | main board, PSU, wiring (from the source BOM) | Octopus, EBB36 over CAN, PSU, wiring | PrinterBoard rows → board placement (B), wiring (D) |
| Firmware | Klipper config (voron-0 branch) | Klipper config (existing 2.4 seed) | printer_cfg.py, linked to the model's joints and pins |

**Simulations** (all as analyses, bound to the twin by F7):
- **kinematics:** CoreXY belt math (motor angles → XY), Z lift (and quad gantry leveling on the 2.4), travel envelope = build volume (this
  *derives* the capability row's envelope from the model instead of only citing it);
- **dynamics:** moving mass of the toolhead and gantry, belt stiffness, resonance estimate vs Klipper
  input-shaper values, max acceleration;
- **structure:** frame and gantry deflection (FEM in materialsScience, gated by material coverage);
- **thermal:** heated bed and chamber, at first as tracked gaps;
- **firmware in the loop:** the existing sim-mode Klipper drives the motion model, so a G-code move produces joint
  motion. This is the electronics/mechanics merge on a real machine.

**Manufacturing equivalents.** Every part of the twin gets a route through the same feasibility analysis (F §1a):
- printed parts on our SV08 (ABS/ASA, as the Voron specifies) or on Nova Labs machines;
- extrusions, rails, motors, boards and fasteners as `procure` steps;
- frame cut / tap as post-processing.

The output is a build report: what we can make, what we order, what we need access to, total cost and time. A Voron
made this way is also the recursive test: our printers printing parts of a printer.

## 3a. Sovol SV08 (owned; variant of the full 2.4 model; Dustin 2026-11-28)

Dustin's words: "we have an sv08 which is a voron 2.4 really".
- **What it is:** Sovol's Voron 2.4-based printer, with Klipper, CoreXY and four Z motors with quad gantry leveling.
  Sovol says its software, firmware and hardware are open source, and publishes its mechanical and electrical designs
  and its Klipper config on GitHub.
- **Build volume:** **350 × 350 × 345 mm** on Sovol's product page, and the same in MatterHackers', 3DJake's and Tom's
  Hardware's listings. It is a 350-class 2.4; the existing seed `voron-2.4-350` has Z 340, so the SV08 gets its own row.
  Do not confuse it with the SV08 Max (500-class).
- **Variant of the 2.4 model** (D-vtw-5): same frame / gantry / quad-gantry-level machinery, with Sovol's boards,
  toolhead and dimensions. Its PrinterDefinition gets model `equivalent-corexy` (or a new `sovol-sv08` value), and the
  Sovol boards are added to BOARD_MODELS. Its capability row is seeded now (vtw-0). It is the main owned printer, so most
  furniture-proof parts are checked against it.
- **Licence:** the licence of Sovol's GitHub repo is not yet confirmed (the search did not name it). Until it is
  checked, take dimensional facts only, as for every source; record the licence once read.
- **Measured values:** it is a machine we can measure, so its capability row can hold measured facts (actual
  travel, dimensional accuracy from a calibration print, hole shrinkage per material) next to the cited spec values.

## 4. Slices

- **vtw-0** (NOW, with pfp-0): Voron capability rows in `voron` (the mainstay catalog: Voron 0.2 as the default
  starter machine, 2.4 sizes, the SV08 variant); Nova Labs fleet rows and access in a separate sample-profile module
  (F §1a), with `shared-access` and the access requirement; Voron 0.2 and 2.4 capability rows linked to PrinterDefinition by name; voron-0 seed added.
- **vtw-1** (after G) Voron 0.2 inventory: reconcile the existing chassis / specimen / collab work against "full" (§3.1
  gaps); native-solid final poses; frame as families (1515 profile in the extrusion lattice) checked against the source; envelope derived from the frame and motion travel, checked against the cited build volume.
- **vtw-2** Motion: CoreXY and Z kinematics as joints, driven by ghost actuators (F9) before the real steppers are
  modelled; their reported torque and speed are checked against the Voron's motor specs; animation labelled "ghost actuation,
  not firmware-driven" until vtw-5 replaces it with Klipper-driven motion (labelled as such); derived envelope.
- **vtw-3** Dynamics and structure: moving mass, belt stiffness, resonance, frame / gantry deflection.
- **vtw-4** Electronics placement and wiring on the frame (needs B and D), linked to the existing PrinterBoard rows.
- **vtw-5** Firmware in the loop: sim-mode Klipper drives the motion model.
- **vtw-6** Build report for a Voron 0.2 equivalent (make / procure / access per part).
- **vtw-7** Voron 2.4: frame, gantry and quad-gantry-level kinematics on the same machinery; vtw-3..6 repeated for the
  2.4; the SV08 variant, whose measured values check the 2.4 model. Dustin owns no stock 2.4 kit; the stock 2.4 is
  model-only.

## 5. Decisions for Dustin

- **D-vtw-1** RESOLVED 2026-11-28: the owned printer is a Sovol SV08 (350 × 350 × 345); capability row now.
- **D-vtw-2** RESOLVED 2026-11-28: after the furniture proof (G), full Voron 0.2 first, then full Voron 2.4.
- **D-vtw-5** RESOLVED 2026-11-28: the SV08 is a **variant of the full 2.4 model** (Sovol's boards, toolhead and
  dimensions on the 2.4's frame, gantry and quad-gantry-level machinery). It is the only 2.4-class machine Dustin has,
  so it is the measured check for the 2.4 model.
  - **Licence:** SimplyPrint reports Sovol published the SV08's structure, hardware and firmware files on GitHub under
    GPL-3.0. Confirm the LICENSE file in Sovol3d/SV08 before use. Newer Sovol repos (SV08 Max) reportedly have none.
  - **State:** whether the SV08 is assembled and running is still to confirm.
- **D-vtw-4** RESOLVED 2026-11-28: yes, the Voron kits are owned but **not assembled**. Capability rows are `owned` /
  `unassembled`; the models double as build guides; machine values are measured after commissioning. (Confirm the
  2.4 kit is owned too, and its size.)
- **D-vtw-3** RESOLVED 2026-11-28: Dustin holds the Nova Labs **FDM 101** sign-off only (Prusa MINI / MK3S / MK4S /
  CORE One usable; XL and resin need further sign-offs). No other owned tools (Dustin 2026-11-28); other shops may be reachable at Nova Labs after sign-offs (F D-dma-3).
