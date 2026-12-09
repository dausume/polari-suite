# Larger parts from smaller printed parts (agg) — sub-plan H of EMBEDDED_SYSTEMS_APP_PLAN, 2026-11-28

> **Review R1 (2026-11-28):** the design stands. Recommended change: an aggregate is a `CompositionNode` rather than a new row model (R-13); the FEM check is 2-D. Slices agg-0..2 are re-cut with tests. See `EMBEDDED_PLAN_SET_REVIEW_R1.md`. **Ruled 2026-11-28:** Dustin accepted every R1 recommendation; where this plan's slice list differs from §4 of the review file, the review file is in force.

Status: **PLAN.**

His words (2026-11-28): "we may need to account for how to make larger part approximations by aggregating the smaller
parts. Like making multiple snap-fit pieces on two slabs so they connect together to act like one slab for the bottom
of a shelf (may not be a good example, probably want something sturdier) or alternatively, making two beams have
centers where two-way screws can bind them both together, or other equivalent strategies."

## 1. The idea

An **aggregate part** is one logical part (a 1.2 m beam, a 600 × 300 shelf bottom) realised as N printable pieces plus
joints. It keeps one identity in the assembly, so loads, animation and the BOM treat it as one part. Its pieces and
joints are generated, checked and reported. Its effective stiffness and strength account for the joints, so it is an
*approximation* of the monolithic part, and the reduction is stated.

## 2. Joint strategies (each a mech family + a strength / stiffness model; licence-clean, our own math)

**Beams (end-to-end splices).** The beam model already has segments along the axis with transition rules, so a splice
is a transition:
- **Core stud splice (his "two-way screws"):** a double-ended threaded stud, or a threaded rod, through the core bores
  of both segments. Each lattice cell has a core with a tap-drill bore or screw port. Printed threads or heat-set
  inserts carry it, and slot keys or dowels resist torsion. The model includes thread pull-out per material, stud
  tension / bending, and bearing.
- **External splice plates:** two joining plates (fittings) bridging the joint on opposite faces, T-nuts in the slot
  runs. Stiffest and simplest.
- **Internal sleeve / coupler:** a printed or metal sleeve inside a hollow cell (hollow boundary cavity) or over the
  outside.
- **Scarf or dovetail splice:** longer contact; for glued or clamped joints.
- **Placement rule:** joints go at low-moment stations (from the beam's load case), never mid-span on a simply supported
  shelf beam unless the joint efficiency allows it.

**Panels / slabs (edge-to-edge).**
- **Panel on a beam grid (recommended for shelf bottoms — sturdier than the snap-fit slab):** panels are tiles carried
  by a frame of printed beams or ribs. Tile edges land on beams, so a joint carries little bending.
- **Tongue-and-groove / ship-lap edges + under-ribs:** interlocking edges for shear alignment; screws into a rib below.
- **Butterfly (bowtie) keys and dovetail keys:** inserted across the seam; good in-plane tension.
- **Snap-fit clips / puzzle joints:** quick, low stiffness; used for covers, back panels and organiser walls, not
  load-bearing shelves. The checks say so.
- **Bolted flanges:** a down-turned edge flange with bolts; strong, costs material.
- **Egg-crate ribs:** slotted ribs interlocking into a stiff grid under a thin skin.

**Corners and nodes.** Corner cubes (existing family), printed gussets and joining plates (fittings) join beams into
frames.

## 3. Engine

1. **Split.** Given a part, the route's ManufacturingCapability rows and an orientation policy, choose piece count and
   cut positions so each piece passes the feasibility analysis (F §1a), joints included. Beams cut at preferred stations; panels tile on the beam grid or with the edge strategy. Report waste
   and print time.
2. **Joint model per strategy** (data + formulas, derive-or-cite):
   - strength: governing failure (thread pull-out, stud bending, plate bearing, key shear, snap retention);
   - stiffness: joint rotational stiffness for beams; seam shear stiffness for panels;
   - effective E*I of the spliced beam: a series compliance model; checked against FEM on one case.
3. **Aggregate evaluation.**
   - Effective section properties along the part, used by the shelf load and deflection checks.
   - Joint safety factors.
   - Every piece's printability.
   - Assembly steps (insert studs, place plates).
4. **Analyses never use rigid merging.** Rigid merging (sub-plan J §2b) is for rendering only; splices and seams are
   always analysed as separate parts plus their joint.
5. **Coverage.** Joint physics also gates on material coverage: thread pull-out in printed material needs strength +
   process condition; snap-fit needs elongation / modulus.

## 4. Slices

- **agg-0** aggregate-part row model (logical part → pieces → joints), split engine for straight beams (segments)
  against ManufacturingCapability.
- **agg-1** beam splices: core stud (two-way screw) and splice plates, with joint models; effective E*I; placement
  rule; one FEM check.
- **agg-2** panels on a beam grid (shelf bottom), tile split, seam strategy tongue-and-groove + screws into ribs.
- **agg-3** keys (butterfly / dovetail) and snap-fit clips with their limits stated; organiser walls.
- **agg-4** egg-crate ribs and bolted flanges; manufacturing report integration.

## 5. Decisions for Dustin

- **D-agg-1** Default beam splice: core stud (two-way screw) vs external splice plates. Recommended: plates for frames,
  studs where faces must stay clear.
- **D-agg-2** Default shelf bottom: panels on a beam grid (recommended) over snap-fit slabs.
- **D-agg-3** Metal hardware allowed (studs, screws, heat-set inserts) or all-printed. Recommended: allow standard
  hardware (purchasable, library parts), and keep an all-printed alternative per joint where it exists.
