# Kits and microfactories plan (arc kit)

**Direction (Dustin, 2026-12-12):** "Making the part kits before we make the full machine is also how we are
standardizing our microfactories, and is also an effective way to just be organized when making something in general.
Our first microfactory we intend to make is a kit-making microfactory which just assembles kits and 3d prints the
containers for organizing the parts for them to be sent to either a maker to put together by hand or another
microfactory made to ingest kits to convert them into sub-assemblies and/or full assemblies."

## 1. Survey (what exists)

- **Assemblies:** mech `MechAssembly` (the bound solution) over composition nodes.
  - `mech/custom/chassis/assembly_tree.py`: the assembly workflow tree (sub-assembly nodes, a step DAG, and
    *prepared* vs *installed* milestones). Kitting is the "prepared" half, made physical.
- **Bills of materials:** `mech/custom/bom_cost.py`, the bill of materials and cost of an assembly (bought parts,
  printed parts by material and infill).
- **Containers:** `mech/custom/families/gridfinity.py`, `gridfinity_part(kind='bin', nx, ny, u, dividers...)`.
  Generated Gridfinity bins and baseplates from cited MIT dimensions, so kit containers need no new geometry source.
  shelving already embeds Gridfinity.
- **Jigs:** jig_generation (nut jigs are optional tool steps by rule), so a kit can carry its jigs.
- **Places:** worksites (machines, policies, people, hours). A microfactory is a kind of worksite, not a new place
  class.
- **Projects:** maker_projects. Open tools are first class (D-prj-8). kit-open offers are someone's kit of an open
  tool; our own kits become offers too.
- **Elsewhere:** board `KitPart` is the Arduino starter-kit parts register (electronics sample data). It is a
  different thing and is left alone. openmachines seeds OSE open machine capabilities.
- **Not present:** a kit as a product, kit lines, a container layout per kit, a microfactory role, and the flow of
  kits between sites.

## 2. Shape (proposed)

A **kit** is the parts for one node of an assembly tree, organised in printed containers, ready to become that
sub-assembly. A full machine is a kit of sub-assembly kits, following the tree.

**Rows (module `maker_kits`, Dustin 2026-12-12: "Maker-Kits in themselves should be something we start implementing as
it's own module ... using the various shelving work we have already done"; requires mech and shelving):**
- **MakerKit:**
  - assembly_ref + tree node (the sub-assembly it becomes) and parent kit;
  - the target: a maker by hand, or an assembly microfactory;
  - status: planned / kitted / shipped / ingested / assembled.
- **MakerKitLine:** part ref, quantity, how it is got (bought / printed / made / from a child kit), its container slot.
  Derived from the assembly's bill of materials, never typed in.
- **The container is shelving's, not a new class:** a ShelvingDesign (a printed cubby / box) with its Gridfinity grid
  (ShelvingGridLayout) and bins (ShelvingBinPlacement), filled with the kit's sized lines by shelving-gridfinity-record,
  and costed by shelving-cost-record.
- **Kit documents (kit-1b):** the instructions and jigs packed with the kit (jig_generation rows, assembly steps of that
  tree node).

**Microfactories:**
- A microfactory is a `Worksite` with role `microfactory-kitting` or `microfactory-assembly`.
- It records its stations, which are worksite machines: printers for containers, picking, packing, assembly benches.
- What a kit-making microfactory does with a kit order:
  - buy or receive the bought lines;
  - print the printed parts and the containers;
  - pick and pack;
  - ship to a maker or to an assembly microfactory.
- Hours per kit come from print time plus picking time.
- An assembly microfactory ingests kits and returns sub-assemblies or the full assembly, walking the tree.

**Analyses:**
- kit-derive (assembly + node → kit, lines, containers, documents);
- kit-container-layout;
- kit-cost-and-hours (bill-of-materials cost + container print + labour hours);
- kit-flow (which microfactory or maker handles each kit in the tree);
- maker_projects links: a project's need can be met by ordering a kit from a kitting microfactory.

## 3. Rulings (proposed; adopted by judgement unless Dustin says otherwise)

- **D-kit-1:** Kits follow the assembly tree. One kit per sub-assembly node, and a machine is a kit of kits. No
  free-form parts lists.
- **D-kit-2:** Kit lines are derived from the bill of materials (bom_cost), never typed in. An unknown quantity stays
  unknown.
- **D-kit-3:** Containers are generated Gridfinity parts (mech gridfinity), sized per line. The container print is
  part of the kit's cost and hours.
- **D-kit-4:** A microfactory is a Worksite role (kitting / assembly), not a new place class. Its stations are its
  machines.
- **D-kit-5:** Kits carry their jigs and instructions (nut-jig rule).
- **D-kit-6:** First kits:
  - the shelf unit, whose sub-assemblies are already proven in the assembly video;
  - the Voron 0.2, the default starter machine, which is open and simulated. The kitting microfactory's own
    container printer is a Voron 0.2, so the first microfactory can kit its own tools.

- **D-kit-7 (Dustin, 2026-12-12):** "our kits need to be able to handled by both human and robotic hands, so they may
  need specialized lids or lips". Every container piece (box, baseplate, bin) names three features: a human grip, a
  robot grip, and a lid or lip. None is assumed: a missing one is a gap, and handling is complete only when all three
  are designed.
- **D-kit-8 (Dustin, 2026-12-12):** "each container needs labeled by it's initial 3d printing process and/or engraved
  if it was instead made using plywood". A printed piece carries its label in the same print (printed-in); a plywood
  or wood piece is laser-engraved; any other material is a gap. The label says the kit, what the piece holds, and the
  process and material.

- **D-kit-9 (Dustin, 2026-12-12):** "which we should be optimizing for would vary per part since some parts are
  heavier and should be lifted from above and be at the top of the kit, while others may be smaller and can be
  slotted into the sides as drawers". Each kit line gets an access mode:
  - **top-lift:** heavy or bulky parts in a top tray or compartment, lifted straight up with a top grip, nothing above
    them;
  - **side-drawer:** small parts in drawers slotted into the sides of the box, pulled out by a front lip;
  - **loose:** only when neither fits, and named as a gap.

  The thresholds are cited, never guessed:
  - the payload and gripper opening of the open-source arms in kit_robot_grip.md;
  - the drawer slide's rated load (mech drawer-slide family);
  - a cited human lifting limit.

  A drawer's total loaded mass must stay within every limit that applies to it.
- **D-kit-10 (proposed 2026-12-12; adopted by judgement unless Dustin says otherwise): plywood containers.** Dustin
  asked whether kits and cubbies should be plywood: origami, or joined with epoxy or sol-gel. Evidence:
  research_notes/kit_plywood_boxes.md.
  - **Shell:** kit boxes from 4-6 mm laser-cut plywood, cubbies at 9-12 mm.
  - **Joints:** glue-free tab-and-slot or through-tenon, locked with wedges or hardwood / bamboo pins (IBOIS
    integral-joint practice, Robeller 2015). Where a seal is needed, add casein-lime or soy-tannin glue on sanded,
    de-charred edges.
  - **No epoxy:** cured epoxy does not break down (fails the byproduct closure rule), and the "bio-epoxies" still use
    epichlorohydrin and synthetic hardeners.
  - **Sol-gel (TEOS) as an edge / lip sealer only:** no wood-to-wood sol-gel bond is demonstrated. Its byproduct is
    ethanol.
  - **Kerf bends (material_origami) only for corners bent once and fixed,** never for lids opened again and again: no
    hinge fatigue data exists.
  - **Grip lip:** the robot grip lip gets a replaceable insert, because edge wear under repeated pulls is unknown.
  - **PLA stays** for Gridfinity bins, inserts and clips.
  - **Labels:** plywood pieces are laser-engraved (D-kit-8).
  - **Caveat:** ordinary birch plywood is itself phenol-formaldehyde bonded. Plywood only meets the bio / binderless
    preference when the sheet is bio-glued or a binderless laminate (arc plw, plant_composites).
  - **Owed tests:** hinge fatigue, lip wear and edge crush, wedged-joint creep and humidity loosening, drop tests.

## 4. Phases

- **kit-1 (built and merged 1404c252, 2026-12-12):** module `maker_kits`, with MakerKit and MakerKitLine. maker-kit-derive takes an
  assembly through these steps:
  - lines from the bill of materials;
  - sizes from the variant's bbox, its L x W x H, the standard dims on the catalogue row (screws, nuts, washers,
    bearings, rods) or the recipe bbox (no size is a named gap);
  - a shelving box with a Gridfinity grid;
  - a loose-part fit check against the box's clear interior;
  - cost per currency and print hours.

  maker-kit-set-status moves a kit along its statuses. Page `/display/maker-kits` ("Maker Kits"). First case: the
  three-way cubby, with 10 lines and 49 pieces (3 lines binned, 7 loose, 2 too big for the generated box). Selftest
  14/14.
- **kit-1c (built and merged 1404c252, 2026-12-12):** MakerKitContainerPart, one row per box / baseplate / bin, with:
  - made_by and material, from the piece's own route and material;
  - label method and label text (D-kit-8);
  - human grip, robot grip and lid or lip, all named as gaps (D-kit-7). The bins keep their Gridfinity stacking lip.

  Selftest 19/19.
- **kit-1d:** the handling geometry, as generated features on the bin, baseplate and box generators:
  - a lid (snap or slide; Gridfinity-compatible);
  - a human finger pull or handle;
  - robot grip faces / datum features, sized from a stated robot gripper (first a gripper row: an open-source
    parallel-jaw gripper, its stroke, finger width and payload, cited);
  - the label geometry (embossed / debossed text in the print; an engraving path for the laser).

  Open question: which robot hands first. Proposed: open parallel-jaw grippers, plus a fiducial on the label face for
  finding the piece.
- **kit-1e (built and merged b387c34c, 2026-12-12):** access per part (D-kit-9) and grip options (D-kit-7).
  - **KitHandler rows:** 8 open-source arms and the human hand, from research_notes/kit_robot_grip.md. Each holds the
    payload, jaw span, finger thickness and pull force with its basis (V / I / D); -1 = not stated. NC designs (AR4,
    Arctos, Yale OpenHand) are not handlers. OpenManipulator-X hardware is CC BY 4.0 per the ROBOTIS product page (seen by Dustin 2026-12-12; the page returned 503 to our fetch, so a verbatim re-check is owed).
  - **KitGripOption rows:** R1 front hook slot (drawer), R2 pinch block (top lift), R3 bail (bulky tray), R4 fiducial
    face + lead-ins. Each says, per handler, yes / no / unknown from finger size and jaw span.
  - **Access per line:**
    - the side-drawer limit is the lightest stated payload of an open arm: SO-101, 150 g (I; third parties say
      500 g);
    - a bin's loaded mass (bin + parts, from shelving) above the limit is top-lift, otherwise side-drawer;
    - loose (too big for any bin) is top-lift;
    - no mass or no size held gives unknown. In the three-way cubby the M8 screw has no mass held, so its access is
      unknown.
  - **Grip options per container piece:** box = bail; bin = pinch block; drawer baseplate = hook slot; top-tray
    baseplate = bail; every piece also gets a fiducial face. No grip geometry yet.
  - Also moved maker_projects' data files to custom/ and fixed both manifests (manifest test back to its 35/36
    baseline; the remaining failure is mech's).
  - **Still owed:**
    - generate the drawers and top tray (cubby drawer bays, drawer-slide rows);
    - drawer slide rating and pull force: no arm states a pull force; the robot target is 3 N (D), and needs a bench
      test with a scale;
    - grip, lid and label geometry (kit-1d);
    - plywood box generator (D-kit-10);
    - the gripper's own mass is not subtracted from arm payloads (an SO-101 carrying an SSG-48 has none left).
- **kit-1b:** documents (instructions, jigs) in the kit; a smaller default kit box sized from the lines; packing
  loose parts together with the grid.
- **kit-2:** microfactory roles on worksites (kitting / assembly), stations, kit throughput (kits per week from
  station hours), and kit flow between sites.
- **kit-3:** the assembly microfactory: ingest kits, sub-assembly then assembly, following the tree's prepared →
  installed milestones.
- **kit-4:** maker_projects. "Order a kit from <kitting microfactory>" becomes a route option for an open tool; a
  project plans the kits it needs.
- **kit-5:** the Voron 0.2 kit, which needs the Voron bill of materials as rows.
