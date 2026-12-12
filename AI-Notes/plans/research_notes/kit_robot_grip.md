# Kit containers: robot + human grip research (arc kit-1d)

Date read for every source: **2026-12-12**. Evidence tags: **[V]** maker/vendor/repo own page or file, **[I]** third party, **[D]** derived by me (method stated), **[A]** assumption / unverified.
Licence verification method key: **GH-API** = `gh api repos/<repo>` `.license.spdx_id` (GitHub's detection of the LICENSE file); **LIC-FILE** = I read the LICENSE file text; **README** = licence section of the repo README.

Scope: the containers are PLA-printed or plywood boxes and Gridfinity bins on shelves/cubbies. Two access modes per part. **TOP-LIFT** means a tray or part lifted straight up. **SIDE-DRAWER** means a small-parts drawer pulled out horizontally from the side of a box. Robots must pull, carry and re-insert. Humans must be able to do the same with one hand.

---

## Part 1: Open robot arms and grippers

### 1a. Arms that are open by our rule (commercial use and derivatives allowed)

| # | Arm | Repo | Licence (how verified) | DOF | Reach | Rated payload (conditions) | Stock gripper | Hobby-printable |
|---|---|---|---|---|---|---|---|---|
| A1 | **SO-101** (TheRobotStudio / LeRobot) | https://github.com/TheRobotStudio/SO-ARM100 | Apache-2.0 (GH-API) [V] | 5 + gripper (6 STS3215 servos; gripper = motor id 6) [V] https://github.com/huggingface/lerobot/blob/main/src/lerobot/robots/so_follower/so101.md | 441 mm horizontal / 377 mm behind base (Robonine's measurement of SO-101) [I] https://github.com/roboninecom/SO-ARM-102 ; "~500 mm" [I] https://www.roboticscenter.ai/en/hardware/so-101/specs | **150 g rated** (Robonine table, rated value) [I] same SO-ARM-102 README. Conflicting third-party values: ~500 g [I] roboticscenter.ai, 500 g [I] Seeed SO-ARM101 Pro sheet https://files.seeedstudio.com/Bazaar/product_pdf/100046482.pdf. Maker repo: not stated | Rotary (angular) jaw: one fixed jaw and one servo-driven moving jaw [V] repo STL `Moving_Jaw_SO101.stl` | Yes: Prusa MINI+, Ender 3, Bambu listed; 0.4 mm nozzle, 0.2 mm layers [V] README |
| A2 | **SO-ARM-102** (Robonine, SO-101 derivative) | https://github.com/roboninecom/SO-ARM-102 | Hardware CERN-OHL-P-2.0, software Apache-2.0, docs CC BY 4.0 (README licence table + LICENSING.md); GH-API reports CC-BY-4.0 for the repo [V] | 5 + gripper [V] | 483 mm horizontal / 473 mm behind base [V] | 300 g rated [V] | Parallel, two jaws, 85 mm span; sim jaw span 0 to 0.083 m [V] | Yes. Parts fit a 180 × 180 mm bed. Frame is PET-CF17, so the printer needs a hardened nozzle [A] [V] |
| A3 | **Koch v1.1** | https://github.com/jess-moss/koch-v1-1 (original: https://github.com/AlexanderKoch-Koch/low_cost_robot) | Apache-2.0 (v1.1) / MIT (original) (GH-API) [V] | 5 + gripper (follower: 2 × XL430-W250 + 4 × XL330-M288) [V] README BOM | not stated | not stated | Rotary jaw: `Follower_Gripper_Static_Part` + `Follower_Gripper_Moving_Part` [V] | Yes, printed parts with STL and STEP in repo [V] |
| A4 | **BCN3D Moveo** | https://github.com/BCN3D/BCN3D-Moveo | MIT (GH-API) [V] | 5 + gripper [A] (from the common description; the README does not state it) | not stated in README | not stated in README (the user manual PDF in the repo was not read) | Servo two-finger gripper, rotary linkage: `Gripper Left/Right.STL` [V] | Yes. "Its structure is fully printed" [V] README |
| A5 | **Thor** (AngelLM) | https://github.com/AngelLM/Thor | CC-BY-SA-4.0 (GH-API + README licence section) [V] | 6 [V] README | not stated (height 625 mm stretched, without end effector) [V] | **750 g max including end effector** [V] README | Servo gripper; parts GripperFinger / ActiveArm / PassiveArm, which suggests a linkage rotary-to-parallel finger [A] | Yes. "3D printed" [V] |
| A6 | **PAROL6** (Source Robotics) | https://github.com/Source-Robotics/PAROL6-Desktop-robot-arm | Hardware CERN-OHL-S-2.0 (GH-API + README). Firmware GPL-3.0 (README). Whole repo was GPL-3.0 until 2026-11-04 [V] | 6 [V] | 408 mm [V] | 0.5 to 1 kg [V] (pose not stated) | None built in. Add-on SSG-48, MSG, or pneumatic/vacuum [V] | Yes, STL + print table [V] |
| A7 | **OpenManipulator-X** (ROBOTIS) | https://github.com/ROBOTIS-GIT/open_manipulator | Software Apache-2.0 (GH-API). **Hardware CAD licence not verified**: the repo licence covers the ROS code. Treat it as open for software only until the CAD terms are read [A] | 4 + 1 gripper [V] https://emanual.robotis.com/docs/en/platform/openmanipulator_x/specification/ | 380 mm [V] | 500 g [V] | Parallel, two fingers on a mimic joint [V] | Printed frame links are published by ROBOTIS, but the servos (Dynamixel XM430) are bought [A] |
| A8 | **OpenArm** (Enactic) | https://github.com/enactic/openarm (hardware: openarm_hardware) | Umbrella repo Apache-2.0 (GH-API). Hardware CERN-OHL-S-2.0 per README table [V] | 7 per arm [V] README | not stated on the page read | **4.1 kg nominal** ("held for one minute in the worst posture"). 6.0 kg peak. Both include the end effector [V] https://docs.openarm.dev/hardware/openarm-2.0/general | Own parallel gripper (separate docs page, not read) | Not a hobby print: machined/bought parts, about $6,500 bimanual [V] |

### 1b. Open grippers (usable on several arms)

| Gripper | Repo | Licence (how) | Type | Stroke / opening | Grip force | Finger / jaw size | Printable |
|---|---|---|---|---|---|---|---|
| G1 **SO-101 stock jaw** | TheRobotStudio/SO-ARM100 | Apache-2.0 (GH-API) [V] | Rotary jaw | mm opening not stated. URDF joint `gripper` range −0.1745 to +1.745 rad (−10° to +100°) [D from `Simulation/SO101/so101_new_calib.urdf`] | not stated. Servo STS3215 7.4 V stall 16.5 kg·cm at 6 V [V] README (gripper uses the 1/147 gear servo) | Moving jaw STL bounding box 22.3 × 92.0 × 48.0 mm [D, STL bbox, not a functional finger dimension] | Yes [V] |
| G2 **SO-101 compliant TPU gripper** (old + "new") | same repo, `Optional/Compliant_Gripper` | Apache-2.0 (in repo) [V] | Rotary jaw with TPU 95A finger | not stated | not stated | not stated | Yes, TPU [V] |
| G3 **Robonine SO-100/101 parallel follower gripper** | https://github.com/roboninecom/SO-ARM100-101-Parallel-Gripper | CC-BY-4.0 (GH-API) [V] | Parallel, rack and pinion on Ø6 mm rods | **84 mm full stroke** [V] docs/specifications.md | **120 N max** [V] | Envelope 128 × 109 × 130.5 mm. Finger size not stated [V] | Yes, "one cycle on consumer FDM", PLA/PETG [V] |
| G4 **Grip4SO101** | https://github.com/XiujinLiu/Grip4SO101 | MIT (GH-API) [V] | Parallel. Belt (GT2 6 mm) + 2 × MGN7C 150 mm rails [V] | not stated (rail 150 mm) | not stated | not stated | Yes [V] |
| G5 **SSG-48** (Source Robotics) | https://github.com/Source-Robotics/SSG-48-adaptive-electric-gripper | CERN-OHL-S-2.0 (GH-API + README badge) [V] | Parallel, electric, force-controlled | **48 mm stroke** [V] | **8 to 80 N** adjustable [V] | not stated in README | Yes, "3D-printed" [V] |
| G6 **MSG** compliant stepper gripper (Source Robotics, beta) | https://github.com/Source-Robotics/MSG-compliant-AI-stepper-gripper | CERN-OHL-S-2.0 (GH-API) [V] | Parallel, compliant, FOC stepper | **55 to 155 mm** (rail 100/150/200 mm sets span) [V] | **31 to 76 N** (stepper length sets it) [V] | not stated | Printed + rails [V] |
| G7 **OpenManipulator-X gripper** | ROBOTIS e-manual | see A7 [A] | Parallel | **20 to 75 mm** [V] emanual spec page | not stated | not stated | n/a |
| G8 **Thor gripper** | AngelLM/Thor | CC-BY-SA-4.0 [V] | Servo linkage | not stated | not stated | `GripperFinger.stl` bbox 18.5 × 60.0 × 15.5 mm [D, STL bbox] | Yes |
| G9 **Moveo gripper** | BCN3D/BCN3D-Moveo | MIT [V] | Servo two-finger | not stated | not stated | `Gripper Left.STL` bbox 71.5 × 18.0 × 21.0 mm [D, STL bbox] | Yes |
| G10 **Koch gripper** | jess-moss/koch-v1-1 | Apache-2.0 [V] | Rotary jaw (XL330) | not stated | not stated | Moving part bbox 63.9 × 35.5 × 21.0 mm. Static part 29.5 × 68.9 × 37.8 mm [D, STL bbox] | Yes |

[D] Summary for design: the smallest finger section seen is about **15 to 22 mm** thick (Thor 15.5, Moveo 18 to 21, Koch 21, SO-101 22, all bboxes). Parallel gripper usable spans are OM-X **20 to 75**, SSG-48 **≤48**, Robonine **≤84**, SO-ARM-102 **≤85** (0 to 83 sim), and MSG **up to 155** mm.

### 1c. Not open by our rule (or licence unverified)

| Arm / gripper | Licence found | How checked |
|---|---|---|
| **Annin AR4** (MK3 to MK5) | Reported as "educational, research, personal non-commercial use" for hardware and "Open Source – Non-Commercial Use Only" for software [I] (awesome-open-source-robots list mirror https://gitea.unpythonic.net/adafruit-mirror/awesome-open-source-robots/commit/fe6c7fee30048ed46943f0f8ca30c9d8855aa5e0). The primary page https://www.anninrobotics.com/downloads sits behind a Vercel bot checkpoint (curl) and returns 429 (WebFetch), so it is **not verified at source**. No GitHub repo under Chris-Annin/AR4. Specs for reference: 6 DOF, reach 629 mm, payload 1.9 kg [I] https://wiki.opensourceecology.org/wiki/AR4_Robot_Arm. Third-party ROS drivers (Ekumen ar4, MIT/BSD) cover software only. | search + failed fetch |
| **Arctos** | CAD files sold (€50). Personal non-commercial licence, commercial licence extra [I] Hackster news article (403 on fetch; via search summary). Hackster project page marked **CC BY-NC-ND** [I] https://www.hackster.io/arctosrobotics/arctos-3d-printed-robotic-arm-8fc666. Only open pieces are Arctos-Robotics/ROS (MIT, software) and MarginallyClever/Arctos (GPL-3.0, a visual model for Robot Overlord, not the build CAD) | GH-API + search |
| **Yale OpenHand** (grablab/openhand-hardware) | **CC BY-NC 3.0** | LIC-FILE (`LICENSE.md` read) |
| Robotiq, OnRobot, Schunk WSG | proprietary | excluded per brief |
| UMI gripper (real-stanford/universal_manipulation_interface) | MIT (GH-API) for the code; the robot side used a commercial WSG-50 [A] | not listed as an open robot gripper |

### 1d. Payload at reach → what counts as "robot-heavy" ([D] unless stated)

| Tier | Arms | Rated payload source | Suggested container + contents mass limit (incl. gripper margin) |
|---|---|---|---|
| T0 micro | SO-101 stock, Koch | SO-101 150 g rated [I]; Koch not stated | **≤ 150 g** total for the robot to lift. These arms should mostly *slide/pull* drawers, not lift trays [D] |
| T1 light | SO-ARM-102, OM-X, PAROL6 low end | 300 g [V], 500 g [V], 0.5 kg [V] | **≤ 300 g** to fit all three; ≤ 500 g for OM-X/PAROL6 [D] |
| T2 medium | Thor, PAROL6 high end | 750 g incl. EE [V]; 1 kg [V] | **≤ 500 g** after a ~250 g gripper on Thor [D; gripper mass A] |
| T3 heavy | OpenArm | 4.1 kg nominal incl. EE [V] | ≤ 2.5 kg after a 1.5 kg EE (vendor example: 1.5 kg EE → 2.6 kg nominal) [V/D] |

Gripper masses (eat into payload): Robonine parallel 170 g [V], SSG-48 440 g [V], MSG 380 g (150 mm rail) [V]. So **an SO-101 with an SSG-48 has no payload left** [D].

### 1e. Horizontal pull force a small arm can exert (for drawers)

- **No arm in Part 1 documents a horizontal pull force.** (gap)
- [D] SO-101 rough bound: STS3215 7.4 V stall 16.5 kg·cm = 1.62 N·m [V README]. With a horizontal pull at the gripper about 0.15 to 0.25 m vertically/radially from the loaded joint, F ≈ 1.62/0.2 ≈ **8 N at stall**. Design for **≤ 3 to 4 N** (50% derate, no stall).
- [D] Gripper holding force limits a *pinch*-pull: with friction μ ≈ 0.3 to 0.5 [A, PLA on PLA/TPU, uncited], a pinch pull holds F_pull ≈ 2·μ·F_grip. SSG-48 at 80 N gives roughly 48 to 80 N, Robonine 120 N gives about 72 N. So the *arm*, not the gripper, sets the limit on small arms. A **hook** pull (form-closed) does not depend on grip force at all.
- [D] Design target: **drawer breakaway + running force ≤ 3 N** (micro arms). That is far below the human limits below, so a drawer a robot can pull is easy for any person.

---

## Part 2: Grip features (documented practice)

### 2a. Human-hand references (cited)

| Item | Value | Source |
|---|---|---|
| Minimum handle dims, bare hand (X, Y, Z in mm). Reading of figure axes: X = hand clearance, Y = handle width, Z = depth [A] | Two-finger bar 32/65/75. One-hand bar 48/111/75. T-bar 38/100/75. J-bar 50/100/75. **Two-finger recess 32/65/50. One-hand recess 50/110/90. Finger-tip recess Ø19, depth 13. One-finger recess Ø32, depth 50** | MIL-STD-1472F Fig. 42, p.147 [V, US DoD standard] (copy via https://denix.osd.mil/soh/references/military-standards/mil-std-1472f-human-engineering ; I read the figure as a page image) |
| Minimum handle/edge curvature diameter | item ≤ 6.8 kg: **D ≥ 6 mm**. 6.8 to 9 kg: 13 mm. 9 to 18 kg: 19 mm. > 18 kg: 25 mm. Grip best if fingers curl ≥ 120° round the edge | same Fig. 42 [V] |
| Handles required? | Items **< 4.5 kg** whose form permits easy handling are exempt from the two-handle rule. Handles go above the CG with **≥ 5 cm clearance** from obstructions. If the bottom surface is used as a handhold, it needs a non-slip (grooved/knurled) surface | MIL-STD-1472F §5.9.11.5.1, .5.2, .5.4 [V] |
| One-person lift / carry limits (male + female population) | Lift floor → ≤152 cm: **16.8 kg**. Floor → ≤91 cm: 20.0 kg. Carry ≤10 m: **19.0 kg** (also applies to a top-handle toolbox carried with one hand) | MIL-STD-1472F Table XVII, §5.9.11.3.5 [V] |
| Static one-hand pull strength (5th percentile, women) | Standing one-handed pull at 100 cm: mean **103 N**, peak 132 N. Seated one-hand centreline 45 cm: mean 106 N | MIL-STD-1472F Table XIX [V] |
| Horizontal push/pull, male, low traction | 100 N (both hands). Females ≈ 2/3 of that | MIL-STD-1472F Table XVIII [V] |
| Accessible operating force | Operable parts "operable with one hand", no tight grasping/pinching/wrist twist, **≤ 22.2 N (5 lbf)** | 2010 ADA Standards §309.4 [V] https://www.access-board.gov/files/ada/ADA-Standards.pdf |
| NIOSH lifting equation | Load constant **LC = 23 kg**. RWL = LC·HM·VM·DM·AM·FM·CM, HM = 25/H (cm). **Two-handed lifts only** | [I] search summaries of Waters et al. 1993 / NIOSH 94-110 (CDC pages returned empty to fetch): https://stacks.cdc.gov/view/cdc/205542 , https://cdc.gov/niosh/ergonomics/about/RNLE.html |
| ISO 11228-1:2021 | Scope: objects **≥ 3 kg**. Reference mass max **25 kg**. Quick-assessment bands start at 3 to 5 kg. Pushing/pulling is in ISO 11228-2 | [V] ISO sample pages https://cdn.standards.iteh.ai/samples/76820/f0ddadd06e294d45838da9dce4820fa5/ISO-11228-1-2021.pdf |

[D] Every kit container in the robot tiers (≤ 2.5 kg) is below ISO 11228-1's 3 kg threshold and MIL's 4.5 kg handle exemption. **Human limits never bind; robot limits do.** Use ADA 22.2 N as the human drawer/latch force ceiling and the robot ≤ 3 N target as the actual design force.

### 2b. Feature catalogue

| # | Feature | Robot use | Documented geometry | Which Part 1 grippers fit [D] | Human use |
|---|---|---|---|---|---|
| F1 | **KLT / Euro-container grip-holes** in the end walls | Hook (finger into hole) or human hand | "two or more often four rectangular (about **12 × 4 cm**) rounded grip-holes near the middle of the lips" [I] https://en.wikipedia.org/wiki/Euro_container | Any finger ≤ 22 mm thick fits a 40 mm tall hole. Rotary jaws (SO-101, Koch) can hook one jaw in | One-hand recess ≈ MIL 50 × 110 × 90 → 120 × 40 is a bare-hand grip-hole, a bit short in X [D] |
| F2 | **KLT grooves / collar for automatic handling** | Parallel gripper clamps inward on the collar (top rim) or the side grooves | "Grooves on the front and sides for automatic handling", "special grooves on the long sides … gripping and clamping machinery". **No dimensions given** [V] https://ssi-schaefer.com/en-de/products/storage/containers/euro-container-klt. OnRobot KLT finger set: fingers "fit into the collar of most box variants", adjustable locks [V] https://learn.onrobot.com/en/dictionary/get/api/22. VDA 4500 drawings (normative dims) paywalled → **gap** https://www.vda.de/en/news/publications/publication/vda-4500---small-load-carrier--slc--system--klt- | Concept transfers: a **rim/collar the jaws close onto**. Fits any parallel gripper whose span covers the collar thickness | Rim also works as a lift lip |
| F3 | **Rim top-grip (AutoStore-type bin)** | Grid robot lifts the bin from above by its top rim; bins sit with tight clearance | Bin outside 649 × 449 mm, heights 220/330/425, **30 kg** max. **3 mm clearance** to grid, bin tolerance ±2 mm [I] (Kardex/AutoStore FAQ via search: https://www.autostoresystem.com/faq/bins , https://www.kardex.com/en-au/cubic-bin-storage). Gripper geometry not public → gap | Top-lift by pinching two opposite walls or a central rib. Fits only bins ≤ gripper span (≤ 85 mm for most of Part 1) | Same rim as a hand lip |
| F4 | **Gridfinity bin** (stacking lip, label tab, base chamfer) | Top-lift pinch on a 1-unit bin. Lead-in chamfer re-seats it | Grid **42 mm**, bin top **41.5 mm** (0.5 mm gap), base height 7 mm, base profile 0.8@45° + 1.8 vertical + 2.15@45°. Stacking lip 0.7@45° + 1.8 vertical + 1.9@45° (≈ 2.6 × 4.4 mm). Label tab depth 15.85 mm at 36° [V] https://github.com/kennetek/gridfinity-rebuilt-openscad/blob/main/src/core/standard.scad (MIT, LIC-FILE) | 1 × N bin is 41.5 mm across: fits OM-X (≤75), SSG-48 (≤48, only 6.5 mm spare), Robonine (84), SO-ARM-102 (85), MSG. 2-unit (83.5 mm) needs Robonine/SO-102 at the limit or MSG. Rotary jaws can hook the stacking lip [D] | Pinch the walls or lift the label tab |
| F5 | **Drawer pull: bar / D-handle** | Hook-pull (finger behind the bar) or pinch the bar | MIL two-finger bar: 32 clearance / 65 wide / 75. One-hand bar 48/111/75 [V Fig. 42] | 32 mm clearance accepts every finger ≥ 15 to 22 mm thick with margin. Pinch: a bar Ø ≥ 6 mm (MIL ≤ 6.8 kg) is too thin for OM-X (20 mm min) unless the bar section is ≥ 20 mm [D] | Two-finger bar is enough for < 6.8 kg items |
| F6 | **Recessed finger slot / pocket** (flush front) | Hook: finger tip drops into the recess and pulls | Two-finger recess 32 × 65 × 50 deep. Finger-tip recess Ø19 × 13 [V Fig. 42] | Robot finger 15 to 22 mm thick fits a 32 mm tall slot. A **13 mm fingertip recess is too shallow for a reliable robot hook** [D]. Rotary jaws hook well. A parallel gripper needs one finger in and a wrist pitch to pull [D] | Good. Flush, no snag on shelf |
| F7 | **T-knob / mushroom knob** (top-lift or drawer) | Pinch the stem under the cap (form-closed in Z), or hook under the cap | MIL T-bar 38/100/75 (hand version, large) [V]. Knob-specific robot dims: **none found** (gap) | [D] Stem 20 to 30 mm Ø fits OM-X (≥20) and all parallel grippers. Cap overhang ≥ 5 mm makes the lift form-closed | Fingertip pinch fine for < 6.8 kg |
| F8 | **Bail / fold-down top handle** (top-lift tray) | Hook the bail from above, or pinch the bail bar | MIL nonfixed handles need a stop holding them perpendicular, one-hand deployable [V §5.9.11.5.3]. Bar D ≥ 6 mm (< 6.8 kg) [V] | Hook: any. Pinch: bar section ≥ 20 mm for OM-X [D]. A folding bail is a robot risk: the robot must find and raise it [D] | Good one-hand carry (MIL Table XVII C) |
| F9 | **Grip ridges / notches for parallel jaws** | Pinch on two parallel flats with V-notches that self-centre the jaws | MIL: grooved/knurled non-slip surface where a surface is a handhold [V §5.9.11.5.4]. Robot-specific notch dims: **none found** (gap) | [D] Flats 25 to 45 mm apart suit OM-X, SSG-48, Robonine, SO-102 together | Ridges improve the human grip too |
| F10 | **Fiducial marker face** | Camera locates the container pose before grasping/inserting | AprilTag: recommended family **tagStandard41h12**. Size is measured between the black/white border corners, not the outer edge [V] https://github.com/AprilRobotics/apriltag (BSD-2-Clause, LIC-FILE). ArUco in OpenCV contrib (Apache-2.0, GH-API). Robonine SO-ARM101 kits ship an **ArUco cube** + wrist camera [V] SO-ARM100 README | Independent of gripper. Size per camera distance: no cited rule found (gap) | Doubles as a printed label area |
| F11 | **Chamfered lead-in / clearance** for re-insertion | Passive alignment when the robot pushes the container back | Gridfinity base: 45° chamfers, 0.5 mm nominal gap (42 vs 41.5) [V]. AutoStore: 3 mm clearance, ±2 mm bin tolerance [I] | [D] Small arms have about 0.2 to 0.5 mm repeatability (OM-X < 0.2 [V], Robonine gripper 0.5 [V], PAROL6 0.1 [V]), but PLA arms deflect: SO-101 7.5 mm at 300 g full extension [V SO-ARM-102 README]. **Lead-ins must catch ≥ 5 to 8 mm** of misalignment for SO-101-class arms | Easier human re-insertion too |

---

## Part 3: Recommendation (design suggestions, all [D] unless tagged)

Design basis from the facts above: robot fingers are about **15 to 22 mm** thick, parallel spans run **20 to 48 mm** (the common window across OM-X, SSG-48, Robonine, SO-102, MSG is roughly **20 to 48 mm**; MSG's minimum is not stated), payloads are **150 g to 1 kg**, and a small arm's horizontal pull is **a few newtons**.

| Option | Mode | Suggested geometry | Fits | Human | Cited anchor |
|---|---|---|---|---|---|
| **R1 Front hook lip / finger slot** (default for SIDE-DRAWER) | Hook-pull | Slot **32 mm tall × 65 mm wide × ≥ 25 mm deep** behind a lip ≥ 4 mm thick (PLA) with ≥ 3 mm edge radius (MIL D ≥ 6 mm, i.e. r ≥ 3). Inner face vertical or 5 to 10° undercut so a hook cannot slip | All Part 1 grippers (finger ≤ 22 mm). Rotary jaws best | = MIL two-finger recess (32 × 65 × 50) [V]. Bare-hand OK | MIL-STD-1472F Fig. 42 |
| **R2 Pinch block / rib pair** (default for TOP-LIFT trays and Gridfinity-size parts) | Parallel pinch, top-down | Central upright rib or block, **30 mm across the flats** (window 20 to 48), **≥ 25 mm tall**, ≥ 40 mm long. Flats carry 1 to 2 mm deep 90° **V-notches** to centre the jaws, plus a **cap overhang ≥ 5 mm** (mushroom/T) so the lift is form-closed and does not depend on friction. Rib above the CG (MIL §5.9.11.5.2) | OM-X (≥ 20), SSG-48 (≤ 48), Robonine 84, SO-102 85, MSG (if min ≤ 30; not stated). Rotary jaws can pinch it too | Doubles as a fingertip pinch knob (< 6.8 kg, D ≥ 6 mm) | MIL Fig. 42 edge curvature. Gridfinity 41.5 mm unit fits the same window |
| **R3 Fixed top bail / bar handle** (bulky top-tray only) | Hook from above or pinch | Fixed (not folding) bar, **section ≥ 20 × 20 mm**, **32 mm clearance** under the bar, ≥ 65 mm grip length. Above the CG, ≥ 50 mm clear of obstructions | Hook: all. Pinch: all parallel grippers | MIL two-finger / one-hand bar | MIL §5.9.11.5.2–.5.3, Fig. 42 |
| **R4 Fiducial face + lead-ins** (on every container) | Locate + re-insert | One flat face area for an AprilTag tagStandard41h12 (or ArUco) beside the R1/R2 feature. Tag size to be set by camera tests (no cited rule). **45° lead-in chamfers catching ≥ 5 to 8 mm** on drawer runners and shelf/cubby mouths. Drawer running force **≤ 3 N** (robot), well under ADA 22.2 N | All | Label area. Easy re-insertion | AprilTag README. Gridfinity 45° base. SO-101 deflection 7.5 mm |

Mass rules to put in the kit model ([D] from §1d): mark a part **robot-heavy** when its container + contents exceed **150 g** (T0) or **300 g** (T1). Robot-heavy parts go **TOP-LIFT only, with R2**. SIDE-DRAWERs hold parts ≤ 150 g so that micro arms can pull them. Human limits (≥ 3 kg ISO threshold, 16.8 kg MIL lift) do not bind at kit sizes.

### Gaps

1. **VDA 4500 KLT** groove/collar/handle drawings are paywalled, so normative KLT gripping dims are missing. Only "≈ 12 × 4 cm grip-holes" [I] and undimensioned vendor text.
2. **AR4 licence** not verified at source (site blocks fetch). **Arctos** licence comes only from Hackster (NC/ND). Both are listed as not open.
3. **OpenManipulator-X hardware CAD licence** not read (only the Apache-2.0 software repo). Its open status for hardware is provisional.
4. **SO-101 stock jaw**: no official opening (mm), grip force or payload from the maker repo. The payload conflict is 150 g (Robonine) vs 500 g (third parties).
5. **Finger widths/depths** for most grippers are not stated. The values above are STL bounding boxes [D] and not measured contact faces. Moveo, Koch and Thor reach/payload are not stated in the READMEs (the Moveo user manual PDF was not read).
6. **No arm documents horizontal pull force.** The SO-101 ≈ 8 N stall figure is a rough lever estimate [D]. A bench test is needed (fish scale on a drawer).
7. NIOSH primary PDF could not be fetched (CDC returned empty); its values are from search summaries [I]. **No cited one-hand lifting limit** was found: RNLE is two-hand only and the ISO 11228-1 one-hand provisions are not in the free sample. MIL gives one-hand *carry* (19 kg, top-handle toolbox) and one-hand *pull* strength.
8. No cited robot-specific dimensions for T-knobs, V-notches, or AprilTag size vs camera distance. Those R2/R4 numbers are design suggestions to validate on a printed test coupon.
9. PLA/PLA friction μ for the pinch-pull estimate is assumed, not cited.
