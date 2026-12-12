# Robot arms survey: servo-driven group (arc kit-1e, robot handling of kit containers)

Date read: 2026-12-12. Read from the downloaded repos only (nothing executed from them).
Tags: [V] read in a repo or maker file, [I] third party or from memory (not in repo), [D] derived by me (STL/3MF bbox, URDF arithmetic), [A] assumption.

## 0. Downloads

All are shallow clones (`git clone --depth 1`) under `~/mech-app/incoming/robot-arms/`.

| Dir | Source | Commit | GitHub API size | On disk |
|---|---|---|---|---|
| SO-ARM100/ | TheRobotStudio/SO-ARM100 (SO-100 + SO-101) | 141aea7 2026-11-20 | 198 MB | 351 MB |
| SO-ARM-102/ | roboninecom/SO-ARM-102 | ca6a9d2 2026-12-12 | 161 MB | 177 MB |
| SO-ARM100-101-Parallel-Gripper/ | roboninecom/SO-ARM100-101-Parallel-Gripper | 42b4e72 2026-11-18 | 57 MB | 108 MB |
| Grip4SO101/ | XiujinLiu/Grip4SO101 | 8dd3a23 2025-09-22 | 5 MB | 30 MB |
| koch-v1-1/ | jess-moss/koch-v1-1 | 1a553e1 2024-09-17 | 30 MB | 52 MB |
| low_cost_robot/ | AlexanderKoch-Koch/low_cost_robot (original Koch v1.0) | 0602b0c 2024-09-21 | 38 MB | 43 MB |

Nothing was over 1.5 GB, so nothing was skipped.
- **SO-ARM-102 STLs are git-LFS pointers** (41 files, `*.STL filter=lfs`). `git lfs` is not installed. Fetching them from media.githubusercontent.com returned 404 for every file. Instead I took the bounding boxes from the 3MF slicer projects, which are full meshes, and the STEP files are complete. An empty folder `SO-ARM-102_lfs-stl/` was left behind from that attempt; removing it was blocked by a safety check, so it is safe to delete by hand.
- Helper scripts are in `<scratchpad>/arm_scripts/`: `stl_bbox.py`, `tmf_bbox.py` (3MF zip mesh bbox), `urdf_joints.py` (URDF/MJCF joints), `fit.py`. All were run with `python3 -I`.
- Bed-fit rule [D/A]: a part fits bed b if all of its dimensions are ≤ b (Z height assumed equal to b [A]), or, marked "45deg", if it fits laid diagonally. Real beds: Voron 0.2 is 120×120×120. Prusa Core One is about 250×220×270 [I], so "250" is optimistic in Y. Voron 2.4 is 350.

## 1. Licences

| Repo | LICENSE file(s), quoted name | Covers | Open by our rule? |
|---|---|---|---|
| SO-ARM100 | `LICENSE`: "Apache License Version 2.0, January 2004" [V] | the whole repo: STL, STEP, URDF/MJCF, docs (single licence, no split) | **Yes** (commercial use and derivatives allowed; Apache-2.0 is a software licence applied to CAD, with the same ambiguity Robonine notes) |
| SO-ARM-102 | `HARDWARE-LICENSE.txt` "CERN Open Hardware Licence Version 2 - Permissive"; `SOFTWARE-LICENSE.txt` Apache-2.0; `DOCS-LICENSE.txt` "Attribution 4.0 International" [V] | CERN-OHL-P-2.0 covers `models/` STEP/STL/3MF. Apache-2.0 covers .github and config. CC-BY-4.0 covers docs, images **and simulation/ (URDF, MJCF, meshes)**. Machine-readable map in REUSE.toml [V] | **Yes** (all three permissive). The GitHub API reports only "CC-BY-4.0" |
| SO-ARM100-101-Parallel-Gripper | same three-file split: CERN-OHL-P-2.0 hardware, Apache-2.0 software **including the robot descriptions**, CC-BY-4.0 docs [V] | `RELICENSING.md` says "Status: IN PROGRESS" and three contributor acks are _pending_. History: MIT (2025-06-27), then GPL-3.0-only (2025-07-01), now the split. Releases v0.1.0–v0.3.1 stay GPL-3.0-only. `link5_1.stl` (fused SO-101 wrist + main frame) is Apache-2.0 only [V] | **Yes either way**: GPL-3.0, MIT and CERN-OHL-P all pass. Cite the commit used (42b4e72). The community histology-slide gripper is authored by M. Viacheslavov, ack pending. Prefer Robonine-owned `models/parts/` |
| Grip4SO101 | `LICENSE`: "MIT License, Copyright (c) 2025 Xiujin Liu" [V] | whole repo (STL, STEP, images) | **Yes** |
| koch-v1-1 | `LICENSE`: "Copyright 2024 The Hugging Face team … Apache License" [V] | whole repo (STL, STEP, SolidWorks, wiring PDF) | **Yes** |
| low_cost_robot | `LICENSE`: "MIT License, Copyright (c) 2024 Alexander Koch" [V] | whole repo (STL/STEP, MJCF, Python) | **Yes** |

Caveat [A]: the vendor-supplied servos, Waveshare boards and Robotis FPX330 frames are bought parts. Their own designs are not covered by these licences. Feetech's FD.exe tool is closed source; an open alternative is FT_SCServo_Debug_Qt [V gripper repo].

## 2. Arm overview

| | SO-101 follower (SO-ARM100 repo) | SO-ARM-102 follower | Koch v1.1 follower |
|---|---|---|---|
| DOF | 5 + gripper (6 servos) [V] | 5 + parallel gripper (6 servos) [V] | 5 + gripper (6 servos with elbow-to-wrist extension) [V] |
| Actuators | 6× Feetech **STS3215 7.4 V, 1/345 gear (C001)** [V]. A 12 V 30 kg·cm variant is optional [V] | J1 base **STS3235** 12 V; J2 shoulder, J3 elbow **STS3250** 12 V 50 kg·cm brushless; J4 wrist flex **STS3235**; J5 wrist roll + J6 gripper **ST-3215-C049** 12 V 30 kg [V bom.md] | J1, J2 **Dynamixel XL430-W250-T** (2×); J3–J6 **XL330-M288-T** (4×) [V] |
| Leader | 6× STS3215 7.4 V: 3× 1/147 (C046), 2× 1/191 (C044), 1× 1/345 (C001), sold as a bundle [V]. Per-joint mapping is not in the repo; LeRobot docs: pan 1/191, lift 1/345, elbow 1/191, wrist flex/roll/gripper 1/147 [I, unverified] | 6× ST-3215-C066 7.4 V 1:191, run at 5 V. A gearless passive C066 is allowed on the leader [V] | 6× XL330-M077-T [V] |
| Bus | Feetech STS serial bus, TTL half-duplex, 1 Mbps, 3-pin servo cable [V gripper spec: "RS485/TTL up to 1 Mbps", "Feetech STS protocol"] | same, TTL [V "All are Feetech TTL serial bus servos"]. 5264 3-pin cables, 17 cm (STS3215) / 22 cm (STS3250) [V] | Dynamixel Protocol 2.0, TTL half-duplex 3-pin [I]; ID 1..6, 1 Mbps [V original README] |
| Driver board | "Motor Control Board" = Waveshare Bus Servo Adapter (Amazon B0CTMM4LWK), 1 per arm, USB-C [V] | Waveshare Bus Servo Adapter, 1 per arm; DC jack 5.5×2.1 [V] | Waveshare Serial Bus Servo Driver Board, the same board family, used for Dynamixel TTL [V] |
| Supply | 5 V DC brick for 7.4 V servos (the Facmogu listing is a 5 V adapter [I from link title]); 12 V if the 12 V servos are used [V] | follower **12 V 5 A (60 W)**, measured peak 3.28 A, average 1.26 A under 300 g; leader 5 V 2 A [V] | follower 12 V + buck "voltage reducer" to 5 V for the XL330s (XL430 on 12 V); leader 5 V [V] |
| Encoders | in-servo 12-bit magnetic absolute (4096 counts) [V gripper spec for STS3215]; no external encoders | same | in-servo absolute contactless 12-bit [I] |
| Bearings | none [V BOM] | **6812-2RS 60×78×10**, 1 per arm (base rotation); **MF106ZZ 6×10×3 flanged**, 2 (gripper) [V] | none; Robotis idler wheels FPX330-H101 (3 used) + HN11-I101 (XL430) act as the passive output-side support [V] |
| Shafts / guides | — | 2× Ø6×125 mm rod: stainless, or Al tube Ø6×4, or carbon tube Ø6×4 (gripper guides) [V] | — |
| Fasteners | not itemised. Servo-kit screws only; README says PH0 and PH1 screwdrivers [V]. Optional add-ons quote M2 "smaller servo screws", "6× M3 screws front and back of the servo" [V] | itemised per kit (leader + follower): ISO 4762/DIN 912 M2×6 ×28, M2×8 ×12; DIN 7991 (ISO 10642) M3×10 ×64, M3×16 ×36; DIN 913 (ISO 4026) M3×4 ×4; DIN 934 (ISO 4032) M2 nut ×12, M3 nut ×36; servo kit: M3×6 Phillips ×16, self-tapping 2×6 ×20 [V] | M2 through holes are 2.4 mm [V]. Leader platform: 4× M2×5 + 4× M2 nuts [V]. Others come with the Dynamixel kits (not listed) |
| Other | 2× table clamp (C-clamp), USB-C cable [V] | 4× 3-inch C-clamp (2 per arm); O-ring 8×2 ×10 (leader friction); OV2735 UVC wrist camera [V] | 1× table clamp per arm, jumper wires [V] |
| Stated price | follower $121.94 / €124.3; pair $229.88 / €226.3 / ¥1343.16 (servos $13.89 each) [V] | kit (leader + follower) $342.4 components, $388.4 with filament [V] | follower $278 / 368 € / £285; leader $199 [V v1.1]; original $258 + $183 [V] |
| Payload | 150 g, as stated in the SO-ARM-102 comparison table [V (Robonine)] | **300 g rated**; repeatability ~0.1 mm; tip deflection 3.4 mm at 300 g [V] | not stated |
| Reach | horizontal 441 mm [V Robonine]. Link sum from URDF [D]: pan→lift 64.8, upper 116.0, forearm 135.0, wrist→roll 63.7, roll→gripper frame 98.4 mm | horizontal 483 mm, up to 544 mm high [V]. Axis to axis: 85 / 119 / 139 / 62 / 132 mm (base→shoulder, shoulder→elbow, elbow→wrist, wrist flex→roll, roll→tip) [V] | MJCF (original, short arm) [D]: shoulder→elbow 114.4 mm, elbow→wrist 46.9 mm (v1.1 adds a 90 mm extension part [D bbox]) |
| Joint ranges | URDF [V]: pan ±110°, lift ±100°, elbow ±97°, wrist flex ±95°, wrist roll −157..+163°, gripper −10..+100° | spec [V]: base ±176°, shoulder −43..+181°, elbow −166..+77°, wrist flex −85..+111°, roll −165..+163°, gripper 0–85 mm. URDF limits use a different zero (lift −133..+91°, elbow −90..+153°) [V] | MJCF: joints 1–4 ±180° (unbounded), gripper −140°..+2° [V] |
| Sim files | URDF + MJCF (onshape-to-robot), STS3215 MJCF class: kp 998, forcerange ±2.94 N·m; actuator forcerange ±3.35 [V] | URDF/Xacro + MJCF + ROS 2 MoveIt config [V] | URDF + MJCF (original repo only) [V] |

## 3. Printed parts

| Arm | Count | Material / settings (stated) | Largest part [D] | Fits 120 / 180 / 250 / 350 [D] |
|---|---|---|---|---|
| SO-101 follower | 11 (9 common + Moving_Jaw + Wrist_Roll_Follower) [V README table] | PLA+, 0.4 nozzle at 0.2 mm or 0.6 at 0.4 mm, **15 % infill**, supports everywhere except >45° slopes [V] | Upper_arm_SO101 142.1×24.5×67.3; Under_arm 130.7×24.0×64.4; Base 110.9×72.0×87.0 | 120: no for the two arm links (not even at 45°); everything else yes. 180/250/350: all. One-plate layouts: Ender 216×215, Prusa 243×205 → 250/350 only |
| SO-101 leader | 12 (9 common + Handle, Trigger, Wrist_Roll) [V] | same | same links | same |
| SO-ARM-102 follower | 22 lines (25 pieces, counting 2× clamp, 2× rack, 2× washer, 2× nail) [V printing.md] | links + servo holders **PET-CF17**, annealed if possible; gripper + base **PETG-CF**; 0.2 mm, 6 walls, 6/6 top/bottom, 30 % cubic; gear and racks **100 %** [V]. 394 g / 15.5 h links; 287 g / 14 h gripper + base [V] | Base 160.0×20.0×112.5 (maker: "160 × 112.5") [D from 3MF + V]; upper arm 152.6×41.5×55.2; main frame 128.0×59.5×24.0 | maker: "All parts fit a 180 × 180 mm bed" [V]. 120: **no** for base, upper arms, main frame [D] |
| SO-ARM-102 leader | 18 [V] | PLA+, 3 walls, 15 % gyroid, 457 g / 23 h [V] | same base and upper arm | as above |
| Robonine parallel gripper | 7 types / 9 pieces (main frame, 2 clamps, 2 racks, gear, holder or camera holder, spacer, 2 nails) [V] | PLA/PETG, 0.2 mm (0.15 for gears), 20 % (30 % gears), 3–4 perimeters [V] | Main frame 128.0×59.5×24.0; one-plate file 154×154 | 120: main frame does not fit [D]; 180+: yes |
| Grip4SO101 | 11 (6 at 100 % infill: 4 printed GT2-style pulleys/gears + 2 jaw attach; 5 at 15 %: bottom, 2 fingers, front/back panels) [V file names] | PLA or similar, Bambu A1, 15 % / 100 % infill [V] | panel_back 62.3×157.9×22.5; bottom 41.0×133.6×28.3 | 120: no (panels, bottom); 180+: yes |
| Koch v1.1 follower | 7 [V] | PLA+/ABS/PETG, ≤0.2 mm layers, ≤0.4 mm nozzle, ~30 % infill (author used 37 %) [V] | Follower_Base 158.5×80.0×9.0; Shoulder_To_Elbow 131.9×44.0×26.0 | 120: no (base, upper link); 180+: yes |
| Koch v1.1 leader | 8 (incl. printed Robotis FPX330-S101 frame) [V] | same | Leader_Shoulder_To_Elbow 120.0×35.0×15.5 | **all fit 120** [D] (the 120 mm link is exactly 120) |

## 4. Interfaces

| Interface | SO-101 | SO-ARM-102 | Robonine gripper | Grip4SO101 | Koch |
|---|---|---|---|---|---|
| Servo output | STS3215 spline + servo disc horn, centre screw M3×6 (servo kit) [V] | same; J2–J4 get horns on both sides (double-sided output) [V] | gear clamped to the STS3215 servo disc with 4× M3×4 set screws + M3×6 centre screw [V] | gear_motor (printed pulley) on the horn with M3×6 bolts [V image] | Dynamixel XL330 / XL430 horns + idler (FPX330-H101, HN11-I101) on the opposite side [V]; spline details not in repo |
| **Horn / tool flange pattern** | Wrist_Roll_Follower (fixed jaw + gripper servo pocket) screws to the wrist-roll horn [V] | gripper assembly onto the wrist with 4× 2×6 self-tappers; camera holder 5× M3×10 [V] | **Ø20 flange, Ø7 centre bore, 4× Ø3.2 holes on a Ø14 PCD; 4× M3 screws** [V spec + drawing 03-mounting-interface.jpg]. Holder plate to wrist-roll horn: 4× M3×6; gripper to holder: 4× self-tapping [V] | adapter bracket to the wrist-roll horn: 4× M3×6 (step 10); gripper to bracket: M3×12 + M3 nuts [V image] | gripper static part carries the XL330 gripper motor and mounts to the wrist XL330 horn, M2 class [V hole size] / [I] |
| Servo body mounting | M2 self-tapping servo screws into plastic; "6 M3 screws front/back" at the wrist [V] | servo IDs 1–5: M2×6 (ISO 4762) into printed parts, 4 per servo [V] | servo into the main frame with 3× self-tappers [V] | M2×6 [V] | M2 (through holes 2.4 mm), v1.1 "removed screws fastening into plastic" [V] |
| End effector standard | none; integral jaw | none; Robonine RB9 flange | own Ø14/4×M3 flange; "custom adapter plates available for other arms" [V] | none | none |
| ISO 9409-1? | no | no | no | no | no |
| Camera | UVC 32×32 module (M2 ×4), RealSense D405/D435, webcam [V Optional/] | OV2735 UVC, **28×28 mm hole pattern**, 4× M2×8 + M2 nuts [V] | UVC with 28×28 holes, M2×8; D405 holder [V] | — | — |
| Cable routing | 3-pin daisy chain; SO-101 changed "improved wiring" [V] | servo-to-servo daisy chain, 2 long cables (J1→J2, J3→J4), "cable snap" printed clip [V] | gripper cable to servo 5 [V] | — | daisy chain: driver → shoulder → …; buck between XL430 and XL330 segment [V] |
| Base mounting | table clamps on the printed base flange [V]. Optional **4040 extrusion adapter**: 1× M4×16 + M4 T-nut (8 mm slot), base held by **4× M4×30 + wing nuts through Ø5 holes** (M5 also fits) [V] | 2× 3-inch C-clamps on the base [V]. Base rotation on a 6812 bearing [V] | n/a | n/a | 1 table clamp on a flat printed base plate (158.5×80×9) [V/D] |

## 5. Catalogue comparison (bought parts)

| Part | Used by | Polari catalogue status |
|---|---|---|
| Feetech STS3215 (C001 1/345, C044 1/191, C046 1/147, C066 1:191, C018/C049 12 V 30 kg) | SO-101, SO-ARM-102, both grippers | **New family**: serial-bus smart servo (hobby servo class); none modelled |
| Feetech STS3235 (12 V 30 kg, low backlash), STS3250 (12 V 50 kg, brushless, 75 rpm) | SO-ARM-102 | **New family** (same as STS3215, larger and brushless variants) |
| Dynamixel XL330-M077 / -M288, XL430-W250 | Koch | **New family** (Robotis smart servos) |
| Robotis FPX330-H101 idler / FPX330-S101 frame, HN11-I101 | Koch | **New family** (servo-system frames; S101 can be printed) |
| Waveshare Bus Servo Adapter / Serial Bus Servo Driver | all three | **New family** (servo bus interface electronics) |
| DC bricks 5 V 2 A, 12 V 5 A, 5.5×2.1 jack; buck to 5 V | all | new (power, outside the mech catalogue) [A] |
| 6812-2RS 60×78×10 | SO-ARM-102 base | **Same family** (deep groove 68xx; we have 6808), **new size** |
| MF106ZZ 6×10×3 flanged | SO-ARM-102, Robonine gripper | **New family** (flanged miniature MF series) |
| 6701-2RS 12×18×4 (x5) | Grip4SO101 | **New series** (67xx thin section) [V size; designation from the Amazon link title] |
| 623 (3×10×4) ×4 | Grip4SO101 | **Same family** as 624/625 (62x miniature), **new size** [D: 3×10×4 = 623] |
| MGN7C rail 150 mm + carriage ×2 | Grip4SO101 | **In catalogue** (MGN7); check the C carriage and 150 mm length |
| GT2 belt 6 mm | Grip4SO101 | **In catalogue** (GT2); pulleys are printed, not bought |
| Ø6×125 rod (steel / Al tube / carbon tube) | SO-ARM-102, Robonine gripper | same family as LM linear shafts if we model shafts [A]; **new size Ø6** (bushings are printed or MF106) |
| ISO 4762 (DIN 912) M2×5, M2×6, M2×8 | SO-ARM-102, Robonine, Koch | **In catalogue** (family); M2 sizes may be new |
| ISO 10642 (DIN 7991) M3×10, M3×16, M4×8 | SO-ARM-102, Robonine | **In catalogue** |
| ISO 4026 (DIN 913) M3×4 | SO-ARM-102, Robonine | **In catalogue** |
| ISO 4032 (DIN 934) M2, M3 nuts | SO-ARM-102, Robonine, Koch, Grip4SO101 | **In catalogue** (M2 may be a new size) |
| M3×6/12/15/18/20 socket bolts | Grip4SO101 | **In catalogue** (ISO 4762 assumed [A]: the image shows socket heads) |
| Servo-kit self-tapping 2×6 (Phillips, pan head) | SO-101, SO-ARM-102, Robonine | **New family**: thread-forming screw for plastic (e.g. ISO 7049 / DIN 7981 class) [A]; standard not stated by Feetech |
| Servo-kit M3×6 Phillips horn screw | all Feetech | **New family**: ISO 7045 pan head Phillips [A] |
| M4 T-nut (8 mm slot), M4×16, M4×30, M4 wing nut | SO-101 4040 mount | T-nut: same family, **new size (4040 / slot 8)**. Wing nut (DIN 315 [A]): **new family**. We have only 2020/3030 extrusion |
| C-clamp / table clamp | all | **New** (workholding fixture) |
| O-ring 8×2 NBR | SO-ARM-102 leader | **New family** |
| UVC camera module (OV2735 / 32×32 board, 28×28 holes) | SO-101 opt., SO-ARM-102, Robonine | **New family** (sensor) |
| NEMA steppers, TR8, V-wheels, LM bushings, planetary/cycloidal/strain-wave/capstan reducers | — | **Not used by any servo arm**. The reducer sits inside the servo (spur gear train) [I] |

## 6. Standardization candidates

| # | Candidate | Evidence | Proposal |
|---|---|---|---|
| S1 | **STS3215 horn as the micro tool flange**: Ø20 boss, Ø7 bore, 4× M3 on Ø14 PCD | The Robonine gripper states it [V]. SO-ARM-102 gripper, Grip4SO101 adapter (4× M3×6) and SO-101 Wrist_Roll all bolt to the same wrist-roll horn [V] | Adopt it as the "servo-class tool flange" (Ø14 PCD, 4×M3, Ø7 pilot) for every small arm and gripper [D]. Pair it with a printed adapter plate to **ISO 9409-1-31.5-4-M5** (smallest ISO flange: Ø31.5 PCD, 4× M5, Ø20 H7 pilot [I]) so the same grippers fit the stepper/BLDC arm group. Pull the exact horn PCD from the STEP to confirm Ø14 [open] |
| S2 | **One actuator family: Feetech STS (3215 / 3235 / 3250)** | 3 of 5 designs; same bus, same IDs, same LeRobot `so101` drivers [V] | Model one `mech servo` row family: model, voltage, gear ratio, stall torque, rpm, encoder bits, bus. Model Dynamixel XL330/XL430 as a second vendor in the same family |
| S3 | **One bus: 3-pin TTL half-duplex 1 Mbps + Waveshare adapter, USB-C** | all three arms use the same Waveshare board, including Koch with Dynamixel [V]. Protocols differ (Feetech STS vs Dynamixel 2.0) [I] | Standard electrical interface: 3-pin 5264 cable (GND/V/Data), 12 V follower / 5 V leader rail, 5.5×2.1 DC jack |
| S4 | **Fastener set: M2 + M3 only** (plus servo-kit self-tappers) | SO-ARM-102 uses M2×6/8 SHCS, M3×10/16 CSK, M3×4 set, M2/M3 nuts; Robonine adds M4×8 CSK; Grip4SO101 uses M3×6–20 + nuts; Koch uses M2 [V] | Kit fastener bag = ISO 4762 M2×6/8, ISO 10642 M3×10/16, ISO 4026 M3×4, ISO 4032 M2/M3; add a "servo self-tapper 2×6" row and an "ISO 7045 M3×6" row. Hex keys 1.5 / 2 mm + PH1 |
| S5 | **Camera mount 28×28 mm hole pattern, M2** | SO-ARM-102, Robonine, SO-101 32×32 UVC mounts [V] | Standard wrist-camera pad |
| S6 | **Base mounting** | everyone uses C-clamps [V]; SO-101 has a 4040 adapter (Ø5 holes, 4× M4/M5) [V]; SO-ARM-102 base 160×112.5 with a 6812 bearing ring [V] | Define a printed base adapter to our **2020/3030 T-slot** (bolt pattern taken from the SO-101 base Ø5 holes; spacing not stated, so measure it from the STEP [open]). That lets kit-container handling cells bolt arms to extrusion instead of clamps |
| S7 | **Gripper drive on Ø6 guides** | Robonine and SO-ARM-102 use rack-and-pinion with Ø6×125 rods + MF106; Grip4SO101 uses GT2 belt + MGN7 [V] | Two parallel-gripper archetypes: (a) printed rack/pinion on Ø6 rods (cheap, 84–85 mm stroke, 120 N max [V Robonine spec]); (b) belt + MGN7 (catalogue parts). Both take the S1 flange |
| S8 | Leader/follower kinematic sameness | SO-ARM-102 keeps the SO-101 joint layout for LeRobot [V NOTICE] | Treat SO-101/102 as one kinematic archetype with variant link lengths |

## 7. Gaps and open items

- The SO-101 BOM lists **no fasteners or bearings**; everything comes from the servo kits [V]. Counts per joint have to be read from the STEP or the HF assembly guide (not in repo).
- STS3215 horn spline (tooth count) and horn PCD are not written in any repo except the Robonine Ø14/4×Ø3.2 drawing. Dynamixel horn patterns are not in the Koch repos (Robotis e-manual needed) [open].
- Discrepancy [V]: SO-ARM-102 bom.md says ST-3215-C049 "1:191". The linked Alibaba title says "12V 30KG 1/345". The specs page also says "six STS3250" for the current test, while the BOM lists 2× STS3250. Treat ratios as unconfirmed.
- No stated payload for Koch. The SO-101 payload (150 g) comes only from Robonine's comparison.
- SO-101 servo torque derating at 5 V is "likely slightly less" [V]. No measured torque.
- SO-ARM-102 STLs are LFS-only (404 on media). The 3MF and STEP files are complete.
- The SO-101 4040 base adapter needs 4040 extrusion (not in the catalogue). No 2020/3030 adapter exists in any repo.
- Prices are USD/EUR/RMB/GBP/JPY as stated, dated by the repos (Robonine gripper: "as of January 2026").
