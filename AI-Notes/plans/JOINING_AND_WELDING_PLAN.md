# Joining and welding: choosing the connection that lasts (arc `join`), join-1 to join-3 built

Status: **plan, D-join-1..3 ruled 2026-12-17 (§8); join-1, join-2, join-3 and the recording half of join-3b built**. Opened 2026-12-17 by isle-core.

> "we may also want to build out a welding module for accounting for different kinds of welds and tools needed for
> welds. I think friction welds in particular are important. We should be able to evaluate based on GD&T conditions, as
> well as material conditions, what Weld or connection approach should be ideal. We should be focusing on longevity and
> reliability of products" (Dustin, 2026-12-17)

## 1. The question the module answers

Given two parts, their materials, the joint's geometry and tolerances, and the duty (load, cycles, environment, whether
it must come apart): which ways of joining are possible, which lasts longest, and what tools does it need?

Welds are one family among several: a welding-only module could never answer "bolt it instead". So the subject is
joining, with welding its first and largest family. It is **not a new module**: it sits under `composition` (§6.0).

## 2. What exists (reuse, do not rebuild)

| need | existing | gap |
|---|---|---|
| geometry and tolerances | `tolerancing` (arc gdt): sizes, datums, feature control, fits, stacks | no weld fit-up (gap, mismatch, angular peaking); a general tolerance cannot yet name an openmachines part |
| bolted joints | `CONTACT_AND_FASTENING_PLAN.md` (cft): preload, slip, separation, stripping | fatigue of the bolt |
| sheet seams, clinches, rivets | `material_origami` `OrigamiJointType` / `OrigamiJointCapability` | sheet only; capability rows are the right shape to copy |
| the joint itself | composition `InterfaceDefinition`: the designed boundary between two members of a sub-assembly (`CompositionNode`): degrees of freedom removed, separable or not, `retention_scheme`, failure modes, equations. mech `MechJoint` is a thin row over it (D-mxc-8) | retention schemes stop at fastener, press, adhesive, solder ...: no weld or braze. Nothing says why a scheme was chosen |
| several standards at once | `material_standards`: standard, edition, requirement, use context, evidence | materials only; the pattern to copy |
| exploring designs | `experiment_optimization`: campaign, parameters, candidates with gates and reasons | failed designs lose their numbers (§6.4) |
| how joints fail | `mech_faults`, composition `FailureModeDefinition` | no weld modes |
| fatigue | `motors/custom/motor_fatigue.py` (base material only) | no welded-detail classes |
| machines | openmachines: `ose:welder`, power and force specs; category `join` | no link from a process to what it needs |
| evidence on sheet merging | `METAL_FOLD_AND_MERGE_SURVEY.md` §B.3 onward (spot, laser, friction stir spot, forge) | survey only |

## 3. Sources read (free to read; stored in `~/mech-app/incoming/joining/`)

| source | gives |
|---|---|
| **IS 15728:2006** (identical with ISO 15620:2000), friction welding | the process, its parameters, machine requirements, weldable material pairs (Annex C), quality categories A / B / C (Annex D), tests (Annex E) |
| **IS 1024:1999**, welds under dynamic loading | detail classes A to G with allowable stress against cycles; design rules |
| **IS 9595:1996**, arc welding of C and C-Mn steels | procedure and preheat (downloaded, **not yet read in detail**) |
| **MSFC-SPEC-3679 Rev A** (NASA, 2018, approved for public release) | fit-up limits by process: mismatch, joint gap, peaking. Aerospace hardware, so strict |
| Malopheyev et al. 2020, *Materials* 13(19):4246, CC BY | friction stir fatigue, AA6061-T6 and an Al-Mg-Sc alloy |
| Maddox 2003 editorial, TWI (all rights reserved: cite only) | friction stir against MIG / TIG; kissing bonds |

**Not readable:** Eurocode 3 part 1-9 and Eurocode 9 part 1-3 (weld fatigue) refuse download at archive.org (403); the
IIW fatigue recommendations and ISO 13920:2023 (tolerances of welded constructions) are sold. Nothing is cited from them.

## 4. What the sources already settle

**The shape of the joint matters more than the strength of the steel.** IS 1024, allowable maximum tensile stress, load
cycling from zero to maximum, all steels alike:

| detail | 2 million cycles | 10 million cycles |
|---|---|---|
| Class A: full-penetration butt weld, ground flush, proved free of defects | 193.1 MPa | 177.0 MPa |
| Class F: for example a transverse load-carrying fillet weld | 77.2 MPa | 54.7 MPa |
| Class G: for example a longitudinal load-carrying fillet weld | 51.0 MPa | 32.8 MPa |

So moving a joint from class G to class A allows 3.8 times the stress at 2 million cycles and 5.4 times at 10 million.
IS 1024 5.4.1 says the allowable stress for a detail is the same for mild and high tensile steel: stronger steel
does not buy fatigue life in a weld.

**Geometry rules processes out.** MSFC-SPEC-3679, before welding:

| process | thickness | mismatch | gap |
|---|---|---|---|
| friction stir, conventional | 6.36 to 16.5 mm | 0.508 mm | 1 mm |
| friction stir, self-reacting | 5.0 to 8.3 mm | 1 mm | 0.76 mm |
| laser / electron beam | up to 6.25 mm | the lesser of 10 % of thickness and 0.25 mm | by thickness; at most 0.25 mm |
| arc, steel (after welding) | any | the lesser of 1.5 mm and 20 % of the thinner part | not stated |

Table XI prints aluminium's arc limit as "0.04 [10.16]"; 0.04 in is 1.016 mm, so the bracket is a misprint.

**Friction welding joins pairs arc welding struggles with.** IS 15728 Annex C marks aluminium to steel, copper to steel,
copper to aluminium, and cast iron to steel as weldable. 4.2 says weldability criteria for other processes are "not
always valid" for it, and more pairs can be joined than with most other processes. Annex C also says it gives **no
information on weld quality**, so it can rule a pair in for trial, never prove a joint.

**Friction welds have their own hidden flaw.** A stuck ("kissing") bond looks joined and is not. IS 15728 E.1.7:
ultrasonic testing "cannot detect" them. Maddox reports root flaws up to 0.35 mm deep were harmless in one aluminium
study. Reliability therefore rests on recording force, speed and length loss on every weld, plus destructive samples.

## 5. Friction welding: the two kinds that matter first

| | rotary (IS 15728) | friction stir |
|---|---|---|
| joins | an end of a round bar or tube to another part | plate and sheet edges, laps |
| how | one part spins against the other, then a forge push | a hard tool spins and travels along the seam |
| our uses (candidates, not checked) | cylinder rod to eye, shaft to yoke, pin to plate, aluminium to copper terminals | aluminium frames, tanks, cold plates |
| filler, gas, melting | none | none |
| needs | spindle, brake or flywheel, axial force, force and length recording | rigid mill, force control, backing anvil |
| machine path | a lathe-like machine; hydraulics we already have rows for | a milling machine: Waterloo runs one at 7.5 hp for 1 to 12 mm Al and Mg; one vendor asks for 8 kN on the Z axis |
| main limit | one side must be able to spin; leaves a flash collar | the exit hole; steel wears the tool (to be sourced) |

IS 15728 Annex B lists more (stud, linear, plug, surfacing, orbital); they get rows, not checks, at first.

## 6. Design

### 6.0 Where it sits (D-join-1)
Under `composition`, as a `joining` group beside `interface`, because the interface already is the joint:

    CompositionNode (sub-assembly) -> InterfaceDefinition (the joint) -> JoinRequirement / JoinEvaluation (why this way)
                                                 ^ MechJoint (kind, features, preload)

- `InterfaceDefinition` is unchanged. Joining rows name it by `interface_ref`.
- `RETENTION_SCHEMES` gains `weld`, `friction-weld` and `braze`, appended, as `crimp` and others were.
- A welded interface is `designed_separable = False`, which composition already treats as part-side.
- Materials, tolerances and equations stay data references, never imports, as composition requires.

### 6.1 Rows
- `JoinProcess`: one way to join (MIG, TIG, stick, spot, rotary friction, friction stir, braze, bolt, rivet, clinch,
  adhesive). Family, whether it melts the metal, comes apart, adds material, its sources.
- `JoinDetailClass`: one fatigue detail class and its stress-cycle table, cited.
- `JoinToolRequirement`: what a process needs (machine, force, power, gas, filler, jig, inspection), matched to
  openmachines rows, so it says whether an OSE machine can do it.
- `JoinRequirement`: one real joint: the two parts, geometry, tolerancing rows, duty, consequence category.
- `JoinCriterion`: one threshold from one standard, edition or design rule (value, unit, clause, quote, when it applies).
  A joint may be judged by many at once.
- `JoinEvaluation`: one run of the check below; never overwritten. See §6.4 for what it records.

### 6.2 The check
1. **Rule out.** Each process is `possible`, `ruled out` or `unknown` against material pair, thickness, shape, fit-up and
   access. Fit-up is worst case: the tolerance stack's largest gap and mismatch against the process limit.
2. **Life.** Fatigue life for the detail class against the stated duty; bolts through cft. Other ways to die (corrosion,
   crevice, galvanic pair, creep, loosening) are listed as failure modes with their conditions.
3. **Confidence.** Can the likely flaw be found by an inspection we can do? If not, process recording and samples are
   required, and the result says so.
4. **Rank** what is left: life margin first, then detectability, then repairability, then tools already owned, then cost.
   Cost never outranks life.
5. **Suggest** the change that helps most: "grind flush and prove it free of defects: class D to A", "move the weld out of the bend", "tighten this
   gap by 0.3 mm and friction stir becomes possible".

The ranking in step 4 uses the criteria the joint or machine names. Results are shown per standard and never blended into
one verdict: a joint may meet IS 1024 and fail the NASA fit-up limit, and both are true.

Missing data gives `unknown`, never a pass. A joint with no stated duty gets no life and no "ideal".

### 6.3 Boundaries
- `tolerancing` keeps tolerances (pol-core); joining only reads it. Weld fit-up names are proposed to pol-core.
- Base material properties stay in materials science (econ). Joining holds only joint data.
- mech stays Codex's. Fold seams stay in `material_origami`; joining refers to them.

### 6.4 A design that fails is a successful run (D-join-2)
> "failures should be recordable as successful runs although they are design failures because we need to be able to map
> failures into design parameter spaces for optimization and characterization equations" (Dustin, 2026-12-17)

Two separate facts, never one status:

| fact | values |
|---|---|
| **run** status: did the check or test finish? | `completed`, `refused` (input missing), `error` (the solver broke) |
| **design** verdict, one per criterion | `meets`, `fails`, `unknown` |

- **Every criterion gets a signed margin** ((limit - value) / limit for a maximum): +0.2 passes with 20 % to spare, -0.3 misses by 30 %.
  It runs smoothly through zero, so the failure boundary is a surface an equation can be fitted to.
- **No stopping at the first failure.** All criteria are computed as far as the physics allows, so one failed gate does
  not hide the others. What could not be computed is empty with a reason, never 0.
- **Each failure names its mode** (composition `FailureModeDefinition`), so the map shows which mode governs where.
- **Tests that end early or never break are kept as such:** "survived 2 million cycles, stopped" is a lower bound on
  life, not a failure at 2 million.
- `refused` and `error` runs are kept but never fitted.

**What blocks this today in `experiment_optimization`** (read in `custom/design_space.py`, 2026-12-17):
1. a candidate failing any gate becomes `rejected` and is never screened, so only pass / fail and a sentence survive;
2. a gate that answers "cannot tell" is also `rejected`: unknown and failed cannot be told apart by status;
3. `failed-solve` covers every refusal by the solver, whatever the cause;
4. a candidate with no score is stored with score 0.0, which a fit would read as a real result;
5. `feasible_designs` hands only passing designs on. Right for recommending a build, but nothing hands on the failures.

Proposed, additive, with the module's owner: `run_status` and `margins_json` on `ExperimentCandidate`, an optional
"keep solving past a failed gate" for adapters that can, and a `characterization_points` read returning every completed
run, passing or not. Existing statuses and campaigns stay as they are.

## 7. Slices

| slice | builds | proof |
|---|---|---|
| join-1 | in composition: `JoinProcess`, `JoinCriterion`, `JoinToolRequirement`, `JoinSource`; arc, spot, rotary friction and friction stir rows; IS 15728 and NASA tables | each number printed in its quote; Annex C table against the page image |
| join-2 | `JoinEvaluation` with run status, verdicts and signed margins; the rule-out step, reading `tolerancing` | hand cases each side of every limit; no tolerance gives unknown; a failing design is a `completed` run with all its margins |
| join-3 | IS 1024 classes A to G, life and cumulative damage | table values returned exactly; a hand-summed two-level duty |
| join-3b | failures into parameter spaces: the `experiment_optimization` additions and a first campaign (fillet size, thickness, load) | the fitted zero-margin line matches the hand-worked limit; a refused run does not move it |
| join-4 | ranking, suggestions, failure modes | a joint where cost would change the answer, and does not |
| join-5 | first real joints: Quick Attach end plate to bent plate; a hydraulic cylinder rod to its eye | states what is missing (loads, weld drawings) rather than guess |
| join-6 | bolts (cft), sheet seams, brazing and adhesives as rivals | the same joint compared across families |
| join-7 | friction welder as a machine: force, speed and power sizing for a stated bar size | against published parameters |

**Built 2026-12-17** (framework cb24a200): six row classes under composition; 4 sources, 6 processes, 15 criteria, 10 tool
needs; analyses `join-evaluate` and `join-catalogue`. A process limit is simply a criterion, so the planned
`JoinProcessLimit` was dropped. Margins are measured against the limit, not the value: a zero gap would otherwise give an
infinite margin. In `experiment_optimization`: `run_status`, `design_verdict` and `margins_json` on candidates, an opt-in
to solve past a failed gate, and the analysis `exo-characterization`. Still open in join-3b: the motor adapters give no
gate margins and no `solvable`, so their rejected designs still only say which side of the limit they are on; the stored
row `score` stays 0.0 when there is none (kept for old readers; characterization gives None); no joint campaign yet.

**join-3 built 2026-12-17** (framework bd519456): `JoinDetailClass` holds IS 1024's seven classes
with their tables and the 16 weld details of 5.4, plus the throat rule of 5.5. A joint states its details
(`weld_details_json`), its duty (stresses and counts, with a source) and its own required life. Analysis
`join-life-options` lists every way to make the joint, longest life first, with what each demands.
- **Misprints in IS 1024**, found because 1/f runs straight against the stress ratio: class C tension, full reversal, 1e8
  cycles, 85.5 (used: 58.5, as the same line's compression column prints); class F compression, ratio 0.5, 1e7 cycles,
  382.2 (used: 328.2, digits swapped, the safe side); class C compression, ratio -0.7, 1e5 cycles, 150.2 (kept: safe side).
  The life sum in 5.3.2 is printed "> 1" and read as "not greater than 1".
- **Choices made:** 1/f interpolated between ratios; log-log between cycles. The 5.3.1 waiver below the 10 million cycle
  stress is not used: the table is applied anyway. A stress above the first column gives only an upper bound on life, so
  it can prove a failure but never a pass.
- **Not covered:** friction welds and aluminium (the standard does not cover them), the strength of the parts themselves,
  the 80 % cuts for field and overhead welds, Table 8 (smallest fillet by plate thickness). Friction weld life in steel
  needs a source or our own coupon tests before friction can be ranked against arc on life.

**join-4 built 2026-12-18** (framework ef60eb7f; scratch boot clean): analysis `join-rank` and row `JoinProcessFact`.
- **Order, fixed:** life, flaw detection, repair, tools an OSE machine provides, cost. A later step only orders what
  the earlier ones left level, so cost cannot outrank life. Within a step: known good, unknown, known bad. Each place
  names the step that decided it. Rank 1 is recommended only when its life is known to meet the stated need.
- **What is ranked:** each process with each weld detail that fits the joint (stick with a flush-ground class A butt
  weld is one option, stick as-welded class E another). A longer life leads also among the unknown and the failing.
- **Facts used, each quoted:** an arc butt weld can be proved free of defects without destroying it (IS 1024 5.4 a); a
  bad arc weld is cut out, rewelded and reinspected (IS 9595 32.2); repair welding is permitted inside the first weld
  zone (MSFC-SPEC-3679, Repair Welding); ultrasonics cannot find a friction weld's kissing bond (IS 15728 E.1.7).
- **Unknown, because no source here says:** flaw detection in fillet welds and in friction stir welds; repair of a
  rotary friction weld. A fact with no quote is not used.
- **Ruled out:** a process that fails a fit-up or material limit of the governing sources (all sources when the joint
  names none) is not ranked; the result says by how much the gap or step must come down.
- **Cost:** none is stored. A caller may pass costs; one without a unit and a source is not used, and two units are
  not compared. Proof: the worst-life option made the cheapest does not move.
- **Tools:** only MIG names an OSE machine (the Welder, in its research phase). Stick and TIG have no machine row yet,
  so they are unknown, not "not provided".
- **Not done from the plan's step 5:** "move the weld out of the bend" kind of suggestions need the joint's geometry in
  the model; only detail-class and fit-up suggestions are made.

**join-5 built 2026-12-18** (framework dc65b2ab; scratch boot clean): `openmachines_joints.py` seeds two real joints as
`JoinRequirement` rows; `join-rank` now returns `missing`, what a joint has not stated and what each gap stops.
- **Quick Attach female side, end plate to bent plate:** both 9.525 mm, from the CAD. The file holds them only as one
  fused solid; no weld is drawn and nothing says how they are joined.
- **CEB press cylinder, rod to piston, not rod to eye:** the *CEB Cylinder* page says the cylinder has "no rod end", and
  "The Rod is welded to the Piston in my version". Rod 63.5 mm. How the rod meets the piston is not stated; the CAD file
  (Universal Cylinder Builder ADW.FCStd) has not been read.
- **Result for both:** nothing recommended. Missing: material, fit-up, weld detail, duty, required life, governing
  standards, consequence of failure; for the rod also the joint form.
- **A load that is stated but not used:** the press force (2300 psi on 19.6 in^2, 200.5 kN). Whether the rod weld or a
  shoulder carries it is not stated, so it is not entered as the weld's duty.
- **Found on the way:** nothing yet rules a process out by shape. A rotary friction weld is still listed for two flat
  plates. The plan's rule-out step names shape and access; they need a cited limit per process.
- **To decide (Dustin):** the material, the required life of each machine, and which standards govern.

**Follow-up (from pol-core, 2026-12-17; not built):** a campaign can pull real results only from `plant_composites`, because
`baybe_bridge.py` names that one source in code. Weld coupon, motor and print tests need the source to be named as data.
Any such source must carry run status and "did not break" results as in §6.4.

Open data gaps: no free weld-fatigue table for **aluminium**; friction weld fatigue classes in **steel** are thinly
published; welds in OSE's CAD are mostly not drawn; OSE states few loads or cycle counts.

## 8. Decisions (Dustin, 2026-12-17)
- **D-join-1 scope and home:** not a new module. "perhaps look at making it something subordinate to the assembly
  modules or under something already there we are using for combining parts into sub-assemblies". Looked: the fit is
  `composition` (§6.0).
- **D-join-2 reliability target:** yes, each machine states its own life; several standards and thresholds side by side;
  design failures recorded as successful runs (§6.4).
- **D-join-3 order:** yes, rotary friction and steel arc welds first, then friction stir.

## join-6: declared inputs for the Quick Attach joint (2026-12-18)

Dustin, 2026-12-18, on the three inputs asked of him (steel, required life, governing standard): "just go with your
recommendations or find solutions if they are not listed". OSE's wiki was searched again: it names no steel grade for
the Quick Attach, no design life, no weld standard and no load on it. So four inputs are DECLARED on the joint row
(framework `8c9f1c82`), each marked as a design decision with its basis, not as a fact from OSE:

| Input | Declared | Basis |
|---|---|---|
| material | steel, unalloyed | OSE's LifeTrac 6 steel order: "Flat plate is mild steel, 1/2\" thick" |
| governing standards | IS 9595:1996 and IS 1024:1999 | the general fabrication pair recommended on 2026-12-17; the NASA specification stays beside them, not governing |
| required life | 1e8 cycles | the longest life IS 1024 tabulates; OSE: "The machine is overbuilt with a focus on lifetime design and ease of repair." To be replaced by a stated machine life |
| consequence | A | IS 15728 Annex D: "Where failure of welded components is dangerous for the product and the environment." |

`join-rank` now lists three things missing for this joint, not seven: fit-up, weld detail, duty. None has a source.
The wiki does say "No structural engineering analysis has been performed on the LifeTrac III or IV", and that OSE is
"moving to the Bobcat Standard Quick Attach plate", which "Conforms to SAE-J2513" (a mounting standard, sold, not read).
