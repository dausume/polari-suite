# Robot arms, actuator group: OpenMANIPULATOR-X (ROBOTIS) + OpenArm (Enactic)

Arc kit-1e (robot handling of kit containers). Read 2026-12-12. Companion note: `robot_arms_servo.md` (SO-101, SO-ARM-102, Koch, ...) and `kit_robot_grip.md`.

Tags: **[V]** from a repo/maker file (path or URL given) · **[I]** third party · **[D]** derived by me (method given) · **[A]** assumption. Prices only where the maker states them.

## 0. Downloads (all under `~/mech-app/incoming/robot-arms/`)

| Dir | Source | Commit / tag | Size on disk | Notes |
|---|---|---|---|---|
| `open_manipulator/` | github.com/ROBOTIS-GIT/open_manipulator (main) | 1938884, 2026-12-01 | 73 MB | ROS 2 jazzy pkgs for OM-X, **OMX** (new 5-DOF successor), OMY. URDF/xacro/MJCF + mesh STLs only. **No printable CAD for OM-X** |
| `emanual_omx_sparse/` | github.com/ROBOTIS-GIT/emanual, sparse (`docs/en/platform/openmanipulator_x`, `_includes/...openmanipulator_x`, `docs/en/dxl/x/xm430-w350.md`, `xl430-w250.md`, `_data/dxl_x_info.yml`) | 0807b1b, 2026-08-10 | 7.7 MB | full repo is 1.5 GB (GH API size 1 545 038 KB), so sparse + blob filter |
| `robotis_web_snapshots/` | Wayback copy of en.robotis.com OM product page (snapshot 2025-10-10) | n/a | 64 KB | the live site returns HTTP 503 (also to us); used for the licence quote |
| `openarm/` | github.com/enactic/openarm (docs site source) | 8632ac3, 2026-12-08 | 509 MB | docs MDX + BOM TSX tables (v1.0 and v2.0) |
| `openarm_description/` | github.com/enactic/openarm_description | 1717c4f, 2026-12-08 | 131 MB | xacro + YAML joint configs, meshes (v1.0, v2.0, grippers, KER) |
| `openarm_hardware/` | github.com/enactic/openarm_hardware | eefc9fa | 308 KB | **repo holds only README + LICENSE + file-ID list**; CAD lives on Google Drive, mirrored as release tarballs |
| `openarm_hardware_release_2.0.0/` | release asset `openarm-hardware-2.0.0.tar.gz` (163 MB, sha256 OK) | 2.0.0, 2026-09-09 | 646 MB extracted | OpenArm 2.0 STEP (47.8 MB, SolidWorks 2025 AP214), BOM.xlsx, Cell, KER (+ PCB gerbers) |
| `openarm_hardware_release_1.1.0/` | release asset `openarm-hardware-1.1.0.tar.gz` (261 MB, sha256 OK) | 1.1.0, 2025-11-19 | 875 MB extracted | v1.1 STEP (leader + follower), STL (3d print), wiring PDFs, hub PCB. **6 of the casing STLs are Google-Drive "virus scan warning" HTML pages, not STL** (Chest_Cover_A/B, J4-J5_Cover_A, J4-J5_Cover_Leader_B, J6-J7_Cover_L_B, J6-J7_Cover_R_B) |
| `damiao/` | github.com/enactic/damiao (Enactic's English re-host of DAMIAO motor manuals) | 52f6c3e, 2026-12-08 | 32 MB | dimension drawings used below |

Tarballs are kept next to the extracted trees (about 420 MB, deletable). Helper scripts (not in the downloads): `<scratchpad>/arm_scripts/` (`xlsx_dump.py`, `step_header.py`, `step_products.py`, `stl_bbox_robust.py`, `fc_step_survey.py` run via `~/opt/freecad/bin/freecadcmd` on the STEP for part bboxes and hole patterns, `urdf_joints.py`). Raw outputs: `oa2_products.txt`, `oa2_fc.txt` in the same folder.

## 1. Licences

| Item | Licence file / statement (quoted) | Covers | Open by our rule (commercial + derivatives)? |
|---|---|---|---|
| OM-X ROS software | `open_manipulator/LICENSE`: "Apache License Version 2.0, January 2004" [V] | ROS 2 packages incl. URDF and mesh STLs in `open_manipulator_description/meshes/` | **Yes** (software + sim meshes) |
| OM-X e-manual repo | `emanual_omx_sparse/LICENSE.txt`: "The MIT License (MIT) Copyright (c) 2017 Michael Rose" [V] | this is the Jekyll **theme** licence (Minimal Mistakes), not a licence for ROBOTIS text or CAD | No statement for content |
| **OM-X hardware CAD/STL** | Site-wide footer of en.robotis.com, verbatim from the OpenMANIPULATOR product page (`https://en.robotis.com/model/page.php?co_id=prd_openmanipulator`, read via Wayback snapshot `http://web.archive.org/web/20251010091816/https://en.robotis.com/model/page.php?co_id=prd_openmanipulator`, saved in `robotis_web_snapshots/`): **"Copyright © robotis.com. All rights reserved. This work is licensed under a Creative Commons Attribution 4.0 International License"** [V, via archive]. The same footer appears on the unrelated download-center page (`.../service/downloadpage.php?ca_id=10`, snapshot 2026-10-23), so it is site boilerplate. Product page body: "Provide Open-Source CAD, Software, Hardware Design" and "Open Source Hardware (CAD) and Software (SDK)" [V, same snapshot]. The e-manual says "OpenMANIPULATOR-X (RM-X52-TNM) is an open source hardware oriented platform" (`docs/en/platform/openmanipulator_x/overview.md`) [V]. A reseller-hosted assembly guide reportedly carries "Copyright ⓒ by ROBOTIS Co., Ltd. and ALL RIGHTS RESERVED." [I, web search only] | CAD is on Onshape (`cad.onshape.com/documents/9442f03bd8ccac084fda9dd3`, `.../1535c2d7f05d4986e5ab539c`, found as redirect targets of robotis.com download.php?no=690 / no=767 in Wayback) and Thingiverse thing:3069574 (403 to us; licence field not read) | **UNCLEAR → treat as not verified.** The only CC BY 4.0 text is a website footer placed right after "All rights reserved", not attached to the CAD files. No LICENSE file ships with the CAD. Usable as *reference* (dimensions, kinematics from the Apache-2.0 URDF); do not copy ROBOTIS printed-part geometry into a published kit until ROBOTIS confirms (email) or the Onshape/Thingiverse page shows CC BY 4.0 |
| Dynamixel actuators, FR12 frames | closed commercial (ROBOTIS) | bought parts | fine as bought parts |
| OpenArm hardware | `openarm_hardware/LICENSE.txt`: "CERN Open Hardware Licence Version 2 - Strongly Reciprocal"; README: "Copyright 2025 Enactic, Inc." [V] | CAD (STEP/SLDPRT/STL), BOM, wiring, PCB gerbers for OpenArm 1.x/2.0, Cell, KER | **Yes.** CERN-OHL-S-2.0 allows commercial use and derivatives; modified designs we distribute must stay CERN-OHL-S with sources. Its "Available Component" clause lets closed bought parts (Damiao motors) sit inside |
| OpenArm docs, description, CAN, ROS 2 | `openarm/LICENSE` Apache-2.0; `openarm_description/LICENSE.txt` Apache-2.0 (README "## License [Apache License 2.0]") [V]. Repo table in `openarm/README.md` lists openarm_can, openarm_ros2, openarm_mujoco, dataset, KER firmware all Apache-2.0 [V] | software, URDF/meshes, docs site | **Yes** |
| OpenArm 2.0 README.docx | "Commercial components used in this project are represented by simplified models in the published CAD data ... to comply with the license terms of component manufacturers" [V] | motor/bearing/screw bodies in STEP are simplified | n/a |
| Damiao manuals (enactic/damiao) | page text: "This website is licensed under the Apache License 2.0. No license is granted for this documentation or the original documentation." [V `website/.../dm-j4310-2ec-v1.1.mdx`] | the motor manuals/drawings themselves are **not** licensed | Use as datasheet reference only |
| DAMIAO DM-J motors | closed commercial (Shenzhen DAMIAO), "Please do not disassemble the motor" [V] | bought parts | fine as bought parts |

Open actuator alternatives: neither OpenArm nor OM-X docs mention any (grep for moteus/ODrive/mjbots/"open source actuator" found nothing) [V negative]. Candidates for later: **moteus** (mjbots/moteus README: "All files contained in this repository, unless otherwise noted, are available under an Apache 2.0 License"; repo has `hw/` KiCad for r5, n1, c1, x1 [V GH API]) and **ODrive v3** hardware (odriverobotics/ODriveHardware, GH API licence MIT; ODrive firmware repo MIT, "compatible with the ODrive v3.x (NRND)") [V GH API]. Both are drivers, not geared actuators: a planetary/cycloidal reducer from our reducer kinds would complete them [D].

## 2. Bill of materials

### 2a. OpenMANIPULATOR-X (RM-X52-TNM)

Source: `emanual_omx_sparse/docs/en/platform/openmanipulator_x/assembly.md` (part list), `specification.md`, `_data/dxl_x_info.yml` [V].

| Group | Item | Qty | Notes |
|---|---|---|---|
| Actuators | **Dynamixel XM430-W350-T** | 5 (J1–J4 + gripper) | coreless motor, gear 353.5:1, stall 4.1 N·m @ 12 V 2.3 A (3.8 @ 11.1 V, 4.8 @ 14.8 V), no-load 46 rpm @ 12 V, 10.0–14.8 V (rec. 12 V), AS5045 12-bit absolute magnetic encoder (4096 /rev), backlash 15 arcmin, full metal gear, metal front/middle case, 82 g, 28.5 × 46.5 × 34 mm, radial 40 N @ 10 mm from horn, axial 20 N [V `_data/dxl_x_info.yml`] |
| Bus | TTL multidrop (3-pin), "TTL Level Multidrop BUS" [V spec]; XM430-T supports TTL half duplex, 9 600 bps–4.5 Mbps [V]; ROS 2 driver at **1 000 000 bps** [V `ros2_control/open_manipulator_x_position.ros2_control.xacro`] | | Protocol 2.0 [I] |
| Controller / power (optional) | OpenCR or U2D2 + U2D2 Power Hub; SMPS 12 V 5 A; Base Plate-02 [V assembly.md] | 1 each | |
| Cables | CABLE-X3P-100 ×1, -180 ×2, -240 ×2 [V] | 5 | |
| Frames (ROBOTIS moulded/bought) | FR12-S101-K ×1, FR12-S102-K ×2, FR12-H101-K ×2, FR12-H104-K ×1 [V] | 6 | Dynamixel X430 frame system |
| Chassis parts (printable from Onshape/Thingiverse) | LINK FRAME long ×1 / short ×1, RAIL BRACKET L/R ×2, PALM GRIPPER ×2, LINK ROD ×2, FLANGE BUSH ×4, CRANK ARM ×1, RAIL BLOCK ×2 [V] | 13 parts, 9 designs | material not stated (kit parts are supplied; STL for DIY) |
| Bearings / idlers | DC12-IDLER ×3, DC12-IDLER-CAP ×3, DC12-P-BEARING ×3 [V] | | ROBOTIS idler set; no ISO bearing designation given |
| Fasteners | X-SP ×24 (Dynamixel spacer), NUT-M2.5 ×16, NUT-M3 ×4, FHS-M2.5×14 ×12 (flat head), WB-M2×3 ×38, WB-M2×4 ×4, WB-M2.5×4 ×4, ×6 ×8, ×8 ×16, ×12 ×4, ×17 ×4, ×20 ×4, WB-M3×10 ×4 [V] | | "WB" = ROBOTIS wrench bolt (socket head) [A] |
| Other | RUBBER PAD ×2 [V] | | |
| Price | not stated in files read | | |

Successor **OMX (omx_f follower / omx_l leader)** is in the same repo: J1–J3 **XL430-W250-T** (258.5:1, 1.5 N·m stall @ 12 V, 1.4 @ 11.1 V, 6.5–12 V, TTL 5 V logic, plastic gears, 57.2 g), J4, J5 and gripper **XL330-M288-T** (288.4:1, 0.52 N·m @ 5 V, 3.7–6 V, 3.3 V logic, 18 g) [V `open_manipulator_description/mujoco/omx/omx.xml` classes + `_data/dxl_x_info.yml`]; 1 Mbps [V ros2_control]. Different voltage rails (12 V and 5 V) on one arm [D].

### 2b. OpenArm (2.0; arm structure, motors and electronics are the same as 1.0 [V `docs/hardware/openarm-2.0/upgrade-from-1.0.mdx`])

Sources: `openarm_hardware_release_2.0.0/.../OpenArm 2.0/OpenArm 2.0 BOM.xlsx` (dumped with `xlsx_dump.py`), `openarm/website/src/components/*Table.tsx` (v1 prices), `openarm/website/docs/hardware/openarm-2.0/motor.mdx` [V]. **Quantities are for a bimanual set (2 arms)**; per-arm = half. Prices in **JPY** ("All the prices are mentioned in Japanese Yen" [V `procuring-components.mdx`]). README: "At $6,500 USD for a complete bimanual system" [V].

Actuators (per arm: 2× 8009P, 1× 4340P, 1× 4340, 4× 4310; all 24 V, CAN, closed):

| Joint | Model | Ratio | Rated / peak torque | Rated / peak current | Speed rated / no-load | OD × H, mass | Encoders | Bimanual cost (JPY, total) |
|---|---|---|---|---|---|---|---|---|
| J1, J2 (shoulder) | **DM-J8009P-2EC** | 9:1 (QDD) | 20 / 40 N·m | 20 / 50 A | 100 rpm (24 V), 200 rpm (48 V) / 160, 320 | Ø98 × 61.7 mm, 896 g | 2 × 14-bit single-turn magnetic | 205 790 (4 pcs) |
| J3 (upper-arm roll) | **DM-J4340P-2EC** ("Cross roller bearing" version [V damiao page title]) | 40:1 (not QDD [V]) | 9 / 27 N·m | 2.5 / 8 A | 36 / 52 rpm | Ø57 × 53.3 mm, 362 g | 2 × 14-bit | 42 066 (2) |
| J4 (elbow) | **DM-J4340-2EC** | 40:1 | 9 / 27 N·m | 2.5 / 8 A | 36 / 52 rpm | Ø57 × 53.3, 362 g | 2 × 14-bit | 37 387 (2) |
| J5, J6, J7 (wrist) + J8 (gripper) | **DM-J4310-2EC V1.1** | 10:1 (QDD) | 3 / 7 N·m | 2.5 / 7.5 A | 120 / 200 rpm | Ø56 × 46 mm (drawing Ø57 × 46), 300 g | 2 × 14-bit | 112 113 (8) |

All: rated 24 V (8009P supports 24–48 V), phase R/L 650 mΩ/340 µH (4310), 760 mΩ/317 µH (4340), 90 mΩ/61 µH (8009); pole pairs 14/14/21 [V motor.mdx]. Actuator subtotal **397 356 JPY per bimanual set** [D sum of the four stated totals]. Mass of actuators per arm ≈ 2×896 + 2×362 + 4×300 = **3 716 g** [D].

Electronics / bus (v1 table, bimanual) [V `ElectricalTable.tsx`, `procuring-components.mdx`, `docs/api-reference/can/cli.mdx`]:

| Item | Qty | Unit JPY | Note |
|---|---|---|---|
| USB2CANFD converter (Pibiger) | 2 | 20 680 | one CAN-FD bus per arm |
| Power supply 24 V 15 A (AliExpress) | 2 | 14 634 | |
| Hub PCB (JLCPCB, gerber/BOM/CPL in release 1.1.0 `Wiring/`) | 2 | 520 | open (CERN-OHL-S) |
| Connector LCSC C19268029 | 12 | 60 | |
| Harnesses (LCSC custom, drawings in `Wiring/*.pdf`): J1/J2→hub ×4 (384), J3+J4→hub ×2 (806), J4–J7→hub ×2 (1 515), J7→J8 ×2 (256), communication ×2 (197), extension ×2 (197) | | | |
| Emergency stop (Monotaro) | 1 | 4 698 | |

Bus: **CAN-FD, 1 Mbps nominal / 5 Mbps data** default ("Default: 1Mbps nominal, 5Mbps data, CAN-FD"; classic CAN 1 Mbps optional) [V cli.mdx]. Motor connectors XT30(2+2) power + CAN, daisy-chainable; GH1.25 3-pin UART for config [V damiao manual]. MIT / position-speed / speed / force-position modes [V]. Cell: about 100 kg and 480 W per OpenArm Cell [V `openarm-cell/general.mdx`].

Off-the-shelf mechanical (arm, bimanual; v2 BOM = v1 table; unit JPY from v1 table) [V]:

| MISUMI no. | What | Qty | Unit JPY | Catalogue status |
|---|---|---|---|---|
| CBE3-6 / -8 / -15 / -18 | SHCS M3 × 6/8/15/18 | 146 / 38 / 24 / 12 | 44 / 56 / 52 / 54 | ISO 4762 **in catalogue** (MISUMI CBE ≈ ISO 4762 [I]) |
| CBE4-6 / -8 / -10 | SHCS M4 × 6/8/10 | 16 / 16 / 24 | 54 / 61 / 59 | in catalogue |
| CBE5-10 | SHCS M5 × 10 | 24 | 59 | in catalogue |
| AETTS8-61 / -74.2-SC0-M3-N3 | Ø8 circular post, M3 thread both ends (standoff) | 2 / 4 | 1 120 | **new family** (standoff / spacer post) |
| DBSY4-6-5 | step (shoulder) bolt | 4 | 425 | **new family** (shoulder screw, ISO 7379 class [A]) |
| MR106ZZ1 | 6 × 10 × 3 deep groove, shielded | 4 | 344 | same family (deep groove), **new size** |
| FL6700ZZ | 10 × 15 × 4 flanged, shielded (bbox Ø16.5 × 4) | 4 | 880 | **new family variant** (flanged 67xx) |
| FL6803ZZ | 17 × 26 × 5 flanged, shielded (bbox Ø28 × 5) | 2 | 1 950 | same 68xx thin-section series as our **6808**, **new size + flange** |
| SWSPS12-6-0.5 | ultra-thin resin washer 12/6 × 0.5 | 8 | 250 | **new family** (polymer shim washer) |

End effector 2.0 (bimanual) [V BOM]: CBE3-6 ×14, CBE3-8 ×56, CBE3-10 ×12, CBE3-20 ×12, **CBSTNR3-6** ultra-low-profile SHCS ×12 (new family, low-head SHCS), **SCB2-4** M2×4 ×8 (ISO 4762 family, new size M2), **SL-GEAHS1.0-36-6-A-17-QFC24-M3** spur gear module 1.0, 36 T, 6 mm face (bbox Ø38) ×4 (**new family**: spur gears), **B6802ZZ** 15 × 24 × 5 ×2 (68xx series, new size), **MSGS3-10 / MSGS4-8** g6 dowel pins ×2 / ×2 (×4 in upgrade list) (**new family**: dowel pins), Arducam B0495 USB camera ×2, UGREEN 20302 cable. Head option: ZED mini, SCB2-5.

v1 follower gripper (1.0 only) [V `GripperOffTheShelfTable.tsx`]: **RSE2B10-155** miniature linear guide, 2 blocks ×2 (14 940 JPY) (same family as our MGN7, size 10 [A from part code]); CBE3-5 ×8, CBE3-8 ×20, KBBS3-6 small-head M3×6 ×32, DBSY4-5-4 ×8, **MR126ZZ** 6 × 12 × 4 ×8. Leader EE adds SSE2BSZ-MX10-135 guide, M3/M4 heat-set inserts (uxcell), PLA prints [V].

Pedestal [V `PedestalOffTheShelfTable.tsx`, `PedestalManufacturedTable.tsx`]: **HFSB6-6060-750** 60×60 extrusion, 6 series, 8 mm slot, 750 mm (2 760 JPY) — same family as our 2020/3030 T-slot, **new size 6060**; HFBL30A6-3060-123-SSP 60° reinforcement bracket (4 069); HBLFSDW6-SEP angle bracket set ×2; CBM6-12 SHCS M6×12 ×8 (in catalogue); HNTP6-6 post-insertion spring nut ×8 (new family: T-slot nuts); base plate 250 × 190 Al6061 CNC (10 081). Shoulder-to-pillar parts SETS8-61/74.2 posts, SPWF6 washers, SHNTP6-6 also in STEP [V STEP product list].

### 2c. Not present in either arm (checked against our catalogue list)

No belts, GT2 pulleys, TR8 leadscrews, LM bushings, V-wheels, NEMA steppers, 608/624/625/686/696/6200/6201 bearings, or external reducers in OM-X or OpenArm. Reducers are inside the bought actuators (Dynamixel spur train; Damiao planetary [I, ratio only stated]). No ISO 4032 nuts or ISO 7089 washers itemised in OpenArm (tapped metal parts); OM-X uses M2.5/M3 nuts [V].

## 3. Manufactured parts

| Arm | Process | Count (per arm unless noted) | Material | Largest part bbox (mm) | Beds 120 / 180 / 250 / 350 |
|---|---|---|---|---|---|
| OM-X | FDM or supplied moulded (13 chassis parts) | 13 | not stated | printable STLs not downloadable (Onshape needs account; Thingiverse 403). **URDF meshes (include servo bodies, so upper bound)**: link3 67.3 × 52.0 × 171.5, link4 167.3 × 52.6 × 47.0, link5 (gripper) 88.4 × 128.6 × 62.8; base plate mesh 350 × 300 × 8 (Base Plate-02, bought) [D `stl_bbox`] | links ≤ 171.5 long: need **180** (lying flat); 120 no for link3/4 [D, upper bound] |
| OMX (successor) | FDM | 8 meshes | — | follower_04_middle_horizontal 181.2 × 53.5 × 32.9; follower_01_base 120 × 150 × 57.5 [D] | 250 (181.2 > 180 flat; diagonal on 180 is tight) |
| OpenArm 2.0 | CNC machined via MISUMI meviy (MVBLK = block, MVTUP = turned) | arm **13** (J1_A/B/C, J2_B, J4_B/C, J5_A_rotate90, J7_A, J7_B ×2, J7_C, J7_D L-or-R, J7_E) + EE **8** | **Al6061** (J7_D, J7_E **SUS304**) [V v1 table]; EE material not stated | J1_A 122 × 79 × 12; J1_C 63.5 × 62.2 × 14.4 [D STEP] | n/a |
| OpenArm 2.0 | sheet metal (MVSHM-3N0xxxx = thickness code [A]) | arm **11** (J1_D/E, J2_A/C, J4_A/D/E, J6_A/B, J6_C L-or-R, J6_D) + EE camera mount 1 | **SUS304** [V v1 table] | J4_A 182.5 × 65 × 62; J4_D 127 × 61.5 × 51 [D STEP] | n/a |
| OpenArm 2.0 | FDM | per arm: J1-J2 cover A+B, J2-J3 cover, J3-J4 cover v2.0, J4-J5 cover, J6-J7 cover, cable_holder_J4 A+B, end-efector_cover, finger L + R = **11**; body: chest cover (+ head cover option) | PLA used for v1 leader cost estimate [V `end-effector-leader.mdx`]; follower material not stated | **chest_cover 160.0 × 161.6 × 85.1**; J3-J4_cover_v2.0 124.0 × 65.7 × 47.3; J1-J2_cover_v1.1_A 108.5 × 99.6 × 61.6; cable_holder_J4 102 × 75.6 × 11.1; finger_R 83 × 55.5 × 38.9 [D FreeCAD STEP bbox] | chest cover: **180** and up (not 120). J3-J4 cover: 124 longest side → **180** (120 no). Every other arm print fits **120** [D] |
| OpenArm 1.1 | FDM (STL in release) | as above + v1 gripper jaws | — | leader rail-connector 162 × 142 × 74; wrist-camera_base 168.1 × 77 × 26; jaws 88.8 × 61 × 33.2 [D `stl_bbox_robust`] | 180 |

So OpenArm is **not a printer-first arm**: 24 metal parts per arm, ordered by MISUMI part number, plus about 11 cosmetic/cable prints. The STEP files are open (CERN-OHL-S) so the metal parts can be made locally ("Manufacture custom parts locally using the provided STEP files" [V procuring-components.mdx]) [D: needs a CNC mill and a sheet-metal brake; see `tool_routes_cnc.md`].

## 4. Interfaces

| Interface | OM-X | OpenArm |
|---|---|---|
| Actuator output flange | Dynamixel X430 horn + idler (HN12-I101 style) with M2 horn screws (WB-M2×3 ×38) [V BOM]; horn PCD not in any downloaded file [open] | **DM-J4310 / DM-J4340P: output 6 × M3 ↓6 (4340P) / ↓5 (4310) on Ø27 PCD**, 3 × Ø4 +0.02/+0.04 pin holes and Ø24.3 locating diameter on the 4310 [V drawings `damiao/website/static/img/products/dm-j4310-2ec-v1.1/image4.jpeg`, `dm-j4340p-2ec-v1.0/image4.jpeg`]. **Housing: 6 × M3 ↓5 on Ø50 PCD, 2 × Ø3 pin holes, Ø57 OD** (4310 and 4340P share it) [V same]. **DM-J8009P: output 6 × M5 ↓8 on Ø32 PCD, Ø4 and Ø3 pin holes; housing 6 × M4 ↓6 on Ø90 PCD (rear 6 × M4 ↓4 on Ø90), Ø98 OD, Ø70/Ø52.5 pilots** [V `dm-j8009p-2ec-v1.0/image5.jpeg`] |
| Wrist / EE mount | Tool replaces the stock gripper; mounts on the J4 XM430 via FR12 frames and M2.5 screws/nuts [V BOM, tool_modification.md]. Pen holder and vacuum holder examples (Thingiverse 3069574). Not ISO 9409-1 [D] | v1: "To mount a different end-effector, all you need to do is replace the part `J8_B`" [V `specifications/gripper.mdx`]. v2: J7 output carries **J7_E** (SUS304) whose 6 × Ø3.4 holes lie on **Ø27 PCD** = the DM-J4310 output pattern [D FreeCAD holes, `oa2_fc.txt`: centres at 13.5 mm radius, 60° pitch]. The EE base (`end-efector_base_4310`) carries the J8 gripper motor by its housing pattern **6 × Ø3.4 c'bore Ø6.5 on Ø50 PCD + 2 × Ø3 dowels on Ø50** [D same file]. URDF `ee_mount_point` 20.5 mm out from link7 along +x [V `assets/arm/openarm_v2.0/config/struct/reference_points.yaml`]. **Not ISO 9409-1** (no ISO pattern found; it is the motor's own 6 × M3 / Ø27 pattern) [D] |
| Gripper | Parallel; XM430 + crank + rail blocks; stroke **20–75 mm** [V spec] | v1: parallel linkage on RSE2B10 rails, max jaw gap **88 mm**, rotor 60° closed→open [V]. v2: compact pinch gripper, one DM-J4310, two rotating fingers 0 to −45° each (`pinch_gripper/config/joint/joint_limits.yaml`), spur gears m1 36 T, in-hand Arducam B0495; grasp frame 138 mm from EE base [V reference_points.yaml]; finger opening (mm) not stated [gap] |
| Camera | none | B0495 in gripper; ZED mini head option; v1 wrist D405 mount [V] |
| Base | Base Plate-02 (350 × 300 × 8 mesh) [V BOM, D bbox]; arm screws to the plate via FR12 frames | Pedestal: 60×60 extrusion on a **250 × 190 × 8 Al6061 plate**. Docs: "The base plate has evenly spaced M6 taps" [V]. STEP: **48 holes Ø5.5 on a 30 × 30 mm grid** (x = ±15, ±45, ±75; 8 rows 20…230) plus 4 × Ø10 at 180 × 240 mm [D FreeCAD]. Arm shoulder bolts to the pillar through J1 brackets with M6 T-nuts (8 mm slot) [V pedestal-assembly.mdx] |

## 5. Kinematics

| | OM-X | OpenArm 2.0 (per arm) |
|---|---|---|
| Joints | 4 + gripper ("5 (4 DOF + 1 DOF Gripper)") [V spec] | 7 + gripper (J8) [V glossary] |
| Link lengths | J1→J2 59.5 mm up (J1 12 mm off base origin); J2→J3 130.2 (24 + 128 offset); J3→J4 124; J4→TCP 126 [V URDF `open_manipulator_x.urdf`] | J1→J2 60, J2→J3 66.25, J3→J4 153.75 (**shoulder→elbow 220**), J4→J5 95.5, J5→J6 120.5 (**elbow→wrist 216**), J6=J7 axis point; EE mount +20.5; grasp frame +138 [V `joint_origins.yaml`, reference_points] |
| Reach | **380 mm** [V spec]; URDF sum 130.2 + 124 + 126 = 380.2 [D] | not stated by maker; shoulder (J2) → grasp frame ≈ 220 + 216 + 20.5 + 138 = **594.5 mm** straight-arm [D] |
| Ranges | J1 ±180°, J2 ±86°, J3 −86/+80°, J4 −97/+113°; gripper −0.011…+0.020 m per finger [V URDF] | J1 −80…+200°, J2 −10…+190°, J3 ±90°, J4 0…+140°, J5 ±90°, J6 ±45°, J7 ±90° (rad in yaml); URDF effort 40/40/27/27/7/7/7 N·m [V `joint_limits.yaml`]. Mechanical stops on every joint [V] |
| Payload | **500 g** [V spec]; repeatability < 0.2 mm; 0.70 kg arm; 46 rpm joints [V] | **nominal 4.1 kg** (held 1 min, worst posture), **peak 6.0 kg** (3 s move + 1 s hold); payload includes the end effector [V `openarm-2.0/general.mdx`] |
| Leader | OMX leader (omx_l, XL330) | KER: motorless leader, same joints, links scaled 70 %, 1.7 kg, CFRP tubes [V glossary, ker/general.mdx] |

## 6. Catalogue overlap (what Polari already models)

| Bought part | Arm | Status |
|---|---|---|
| ISO 4762 SHCS M3/M4/M5/M6 (MISUMI CBE/CBM) | OpenArm | **in catalogue** |
| M2 SHCS (SCB2-4/2-5), WB-M2/M2.5 (ROBOTIS) | both | same family, M2 / M2.5 **new sizes** [A if M2.5 absent] |
| FHS-M2.5×14 flat head | OM-X | ISO 10642 family, new size M2.5 |
| Low-profile SHCS CBSTNR3-6, small-head KBBS3-6 | OpenArm | **new family** (DIN 7984-like low head [A]) |
| Shoulder/step bolts DBSY4-6-5, DBSY4-5-4 | OpenArm | **new family** |
| Threaded posts AETTS8 / SETS8, Dynamixel X-SP spacer | both | **new family** (standoffs) |
| M2.5 / M3 nuts | OM-X | ISO 4032 **in catalogue** (M2.5 new size) |
| Deep groove MR106 (6×10×3), MR126 (6×12×4), B6802 (15×24×5) | OpenArm | same family, **new sizes** |
| FL6700ZZ, FL6803ZZ flanged | OpenArm | same family (68xx like our 6808), **new flanged variant** |
| Resin shim washer SWSPS12-6-0.5 | OpenArm | **new family** (ISO 7089 is metal) |
| Dowel pins MSGS3-10, MSGS4-8 (g6) | OpenArm | **new family** |
| Spur gear m1.0 36T | OpenArm 2.0 gripper | **new family** (spur gears; our reducer kinds are planetary/cycloidal/strain-wave/capstan) |
| Miniature linear guide RSE2B10 / SSE2BSZ-MX10 | OpenArm 1.x gripper | same family as **MGN7**, new size (10) [A] |
| 60×60 T-slot, 8 mm slot (HFSB6-6060) + brackets + spring nuts | OpenArm pedestal | same family as 2020/3030, **new size 6060**; brackets/nuts new |
| Cross-roller bearing | inside DM-J4340P (and 8009P? not stated) | not a separate part [V title] |
| Dynamixel XM430-W350-T, XL430-W250-T, XL330-M288-T; FR12 frames; idlers | OM-X / OMX | **new family** (smart serial-bus servo; none modelled) |
| DAMIAO DM-J4310-2EC V1.1, DM-J4340(-P)-2EC, DM-J8009P-2EC | OpenArm | **new family** (geared BLDC actuator with driver + dual encoder; QDD for 4310/8009) |
| USB2CANFD, 24 V 15 A PSU, hub PCB, E-stop; U2D2/OpenCR, 12 V 5 A SMPS | both | **new family** (bus adapters, PSUs) |
| Cameras (Arducam B0495, ZED mini) | OpenArm | **new family** |
| Steppers / NEMA frames, TR8, GT2, LM, V-wheels, 608…6201, MGN7 itself | — | **not used** by either arm |

## 7. Standardization candidates (OM-X, OpenArm, SO-101, PAROL6)

SO-101 / PAROL6 facts below come from the sibling note `robot_arms_servo.md` and the PAROL6 repo `BOM/README.md` in this folder.

| # | Candidate | Evidence | Proposal |
|---|---|---|---|
| C1 | **Actuator flange family "6 × M3 on Ø27 output / 6 × M3 on Ø50 housing / Ø57 OD"** | shared by DM-J4310 and DM-J4340P drawings [V]; OpenArm wrist J7_E and EE base use exactly these [D CAD] | Model one `mech actuator flange` row per pattern (Ø27-6×M3, Ø50-6×M3 + 2×Ø3 pins, Ø32-6×M5, Ø90-6×M4). Our own BLDC/cycloidal joint designs can copy the Ø57 envelope + Ø27/Ø50 patterns so they swap with DM-J43xx [D] |
| C2 | **Tool flange: adopt ISO 9409-1-31.5-4-M5 as the kit "arm-class" flange, with printed adapters down to servo horns** | none of the four arms uses ISO 9409 [D: OpenArm custom Ø27 6×M3; OM-X FR12 frames; SO-101 horn Ø14 PCD 4×M3 per `robot_arms_servo.md`; PAROL6 none found in repo text (open)] | Two printed/machined adapters: (a) DM-J4310 output Ø27 6×M3 → ISO 31.5 4×M5 [D fits: 31.5 PCD > 27, Ø57 body]; (b) servo horn Ø14 4×M3 → same ISO plate. Then one container-gripper design fits OpenArm, SO-101 and PAROL6 [D]. ISO numbers from `robot_arms_servo.md` S1 [I] |
| C3 | **Bus: CAN-FD (1 M / 5 M) for "arm-class", TTL 1 Mbps half-duplex for "servo-class"** | OpenArm CAN-FD [V]; OM-X/OMX/SO-101 TTL 1 Mbps [V]; PAROL6 drives steppers with on-board TMC5160 (step/dir) and has a CAN test folder (`PAROL6 control board test code/can_12_12`) [V file names] | Polari `mech bus` rows: `ttl-halfduplex-1M-3pin` and `canfd-1M5M-xt30`. Kit containers' robot-handling features must not depend on which bus [D] |
| C4 | **Supply rails: 24 V (arm-class), 12 V (OM-X, SO-ARM-102), 5 V (XL330 / SO-101 leaders)** | [V each arm] | Kit electrical standard: 24 V main + DC-DC to 12/5 V; matches Voron 24 V printers [D] |
| C5 | **Fasteners: M3 SHCS dominates** | OpenArm uses 146+38+24+12 (+94 EE) M3 per bimanual set, M4/M5 few, M2 in gripper [V]; OM-X M2/M2.5; SO-101 M2/M3 [V sibling] | Kit fastener bag = ISO 4762 M3 × 6/8/10/15/20 + M2 × 4/6 + M2.5 nuts; add rows: shoulder bolt Ø4, threaded standoff Ø8-M3, dowel Ø3/Ø4 g6, flanged 67xx/68xx bearings |
| C6 | **Base: 30 mm hole grid** | OpenArm base plate Ø5.5 holes on 30 × 30 grid (docs: M6 taps) [D/V]; our 3030 extrusion has 30 mm module | Define a robot base plate standard: M6 on 30 mm grid, bolts straight to 3030 T-slot or a shelf; printed adapters for SO-101 clamps (Ø5 holes, M4/M5) [D] |
| C7 | **Joint encoder: absolute single-turn magnetic** | Damiao 2 × 14-bit; Dynamixel 12-bit AS5045 / AS5601 [V] | Model `encoder` as a sub-row of the actuator (bits, single/multi-turn, input/output side) |
| C8 | **Payload classes for kit containers** | OM-X 500 g, SO-101 150 g (rated, third party), PAROL6 0.5–1 kg, OpenArm 4.1 kg nominal incl. EE [V/I] | Two container classes: ≤ 300 g "servo-class lift", ≤ 2 kg "arm-class lift" (OpenArm minus a ~1.5 kg EE margin) [D] |

## 8. Gaps / open items

1. **OM-X hardware licence unclear**: only a website-wide CC BY 4.0 footer next to "All rights reserved"; no licence on the CAD; Onshape (account needed) and Thingiverse (403) not readable by us. Action: ask ROBOTIS, or read the Thingiverse licence field in a browser.
2. OM-X printable part geometry not downloaded (Onshape docs `9442f03bd8ccac084fda9dd3`, `1535c2d7f05d4986e5ab539c`). Bed fit above is an upper bound from URDF meshes.
3. Dynamixel X430 horn / frame hole pattern (PCD, thread) not in any downloaded file.
4. OpenArm 2.0 gripper finger opening (mm) and grip force not stated; v2 EE material not stated; printed-part material for the follower not stated.
5. OpenArm reach not stated by maker (594.5 mm is my straight-arm sum).
6. Six OpenArm 1.1 casing STLs in the GitHub release are HTML stubs; use the 2.0 STEP (covers present there) or Google Drive.
7. DM-J8009P cross-roller bearing not confirmed (only 4340P says it); internal reducer type of Damiao motors not stated (ratios only).
8. OpenArm v1 docs link the hardware CAD to GitHub, but the repo has no CAD; Google Drive is the source of truth [V README].
9. PAROL6 wrist flange pattern not found in repo text; needs STEP measurement.
