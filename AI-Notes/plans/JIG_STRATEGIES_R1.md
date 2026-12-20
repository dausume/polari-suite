# Jig strategies and their physics, R1 (2026-11-30)

Status: **research and plan only.** No code was changed, nothing was run in Polari, no proof below has been executed.
Everything marked "expected" is a paper judgement from the rows, the R3/R4 findings and the code as read today.

Answers Dustin, 2026-11-30: "There are many different kinds of jigs and jig strategies, try to look them up and account
for what those strategies are and accounting for their physics", plus his follow-up the same day on the primary beam
jig: registered on one or both ends or sides of the beam, placed straight on from the side (not slid along the slot),
with features that stop it seating unless every nut of the step is correctly slotted, and clamped temporarily once
aligned, a non-screw clamp preferred, temporary screws only with an explicit later step that removes them.

Read with: `modules/mech/custom/assembly_jigs.py` (bench comb, through-hole pin, and the `REGISTRY` /
`select_fastening` added 2026-11-30), `custom/assembly_proof.py`, `evaluations/ASSEMBLY_STEP_PROOF_R1.md` §8-§9,
`plans/PHYSICS_ENGINE_GAPS.md` (G1-G9), `plans/CONTACT_AND_FASTENING_PLAN.md` (cft-1..10).

Source rule used throughout: a relation or fact is cited to a source in §8 (fetched this session, licence recorded), or
to a standard textbook by reference only, or it is marked **derived here** (statics from Coulomb friction, to be
hand-checked in a selftest) or **gap**. No friction coefficient, force or tolerance value is introduced here. The only
numbers used are the knobs already stated in `assembly_jigs.py` and values quoted from a source in §8.

---

## 1. Summary

**The strategies that matter for this shelf.**

1. **Seat-check beam saddle (primary, Dustin's form).** One printed part per beam face and fastening step. It
   registers on an end face or side face of the beam, goes on straight along the face normal, and carries fingers or
   pegs that enter the slot only if every nut of the step is at its station. It is then clamped without screws. It is
   three things at once: a positioning jig (form closure of each nut along the slot), a go/no-go gauge (it does not
   seat on a wrongly placed nut) and a control-type poka-yoke (the screws cannot be driven until it seats).
2. **Pin-plate saddle (the saddle for covered nuts).** R4 found that on this shelf the mating part covers the slot
   opening exactly over the nuts, so plain fingers cannot reach the stems at fastening time. The form that keeps
   Dustin's requirements is a saddle that sits over the mating part and holds pull-out pegs in its own holes: each peg
   passes the mating bore into the T-nut stem hole. The saddle will not seat unless every peg finds its nut; each peg
   is pulled and replaced by its screw through the same saddle hole. This is the existing through-hole pin, given a
   beam datum and a seat check. It is a template (plate) jig with slip pins.
3. **Loose through-hole pins** (built, R4): the fallback when no saddle can register or clamp. They hold each nut on
   its screw axis relative to the mating part, but they have no beam datum, no seat check and no clamp.
4. **Bench comb** (built, R3): the loading-stage positioner. It stays, as the first seat check after the nuts are
   slid in.
5. **Product-side alternatives that remove the need for a jig**: nuts that hold their own station (spring-ball,
   spring-leaf, set-screw types) and determinate assembly (the parts locate each other). These are design changes, not
   jigs; they are recorded so the selector can name them when it declares "no single-step jig feasible".

**The physics we cannot compute today** (proposed gap ids in §5):

- Whether a go/no-go feature really detects each fault state. Geometry can do it (B-rep, existing sweep and
  interference ops), but the fault states are not enumerated and a **missing** nut is not detectable by a blocking
  feature at all (G10).
- Locating error as a tolerance stack over datum, clearances, print variation and thermal growth. Only a two-term pin
  stack exists; there is no print-tolerance row for PLA parts and no thermal expansion value for PLA (G11, G12).
- Off-axis jamming and wedging when the saddle is seated or lifted. This is existing G2, now with a second customer;
  the saddle's shallow, wide fingers sit in the wedging-prone regime (§3.6).
- Every force: the push of the driver before the thread starts, the sideways force a screw tip puts on a nut through
  the stem-hole lead-in, the clamp force needed, the clamp force supplied by a printed clip. All need friction values
  (PLA on PLA, PLA on steel: not held) and a hand push limit (not held) (G13, G14, G15, G16).
- The torque the nut hands to the slot while its screw is tightened: blocked with the rest of fastening on G6 data.
- Stiffness, contact stress, creep and wear of a printed jig: closed forms exist in Polari for the first two, but they
  are not wired to jig bodies, and creep and wear need data that is not held (G17, G18, existing G7).
- Whether the nut drops to the slot floor and out of the jig's reach under the driver's push before the thread
  catches. This is a pure geometry check that nobody runs yet (G19).

---

## 2. Taxonomy of jig and fixture strategies

"Jig" and "fixture" follow the usual distinction: a fixture holds and locates the work; a jig also guides the tool
[S1, S2]. For us the "tool" is the screw and its driver, so a part that locates the nut and guides the screw onto it
is a jig in the strict sense.

### 2.1 Locating principles

| principle | what it is | where it applies to us | source |
|---|---|---|---|
| Restrict the degrees of freedom | A free rigid body has six; locators remove them by direction of contact, not by force magnitude, so locators alone usually cannot secure the work. Positive stops are preferred over friction where there is vibration. | The T-nut in its slot already has five removed by the slot (it is wider than the opening both ways); only translation along the slot is left. Every jig here exists to remove that one. | S1 |
| 3-2-1 (six-point) location | Three points on the primary datum plane, two on the secondary, one on the tertiary remove all six freedoms of a rigid part. | The saddle on a beam: beam face = primary (3), slot opening or a side face = secondary (2), one end face or one side stop = tertiary (1). | S3 (CC BY review states it and its effect); textbook: Hoffman, *Jig and Fixture Design*; Henriksen, *Jig and Fixture Design Manual* (by reference) |
| N-2-1 for compliant parts | More than three supports on the primary plane when the part itself bends. | A long printed saddle is compliant; a beam-length saddle needs it held down at more than three places, which also over-constrains it (see next row). | S3 (credits Cai et al.) |
| Exact (kinematic) constraint | As many points of constraint as freedoms to remove. Under-constrained parts move; over-constrained parts may deform, for example under thermal expansion. Kelvin (3-2-1 over tetrahedron, vee, flat) and Maxwell (three vees) couplings are the classic six-contact forms. | A saddle with one finger pair per nut plus stops on both beam ends is over-constrained along the slot. It only seats if beam and jig lengths agree within the clearances (§3.5). Register on ONE end, or make the second stop compliant. | S4; textbook: Blanding, *Exact Constraint*; Slocum, *Precision Machine Design* (by reference) |
| Datum reference frame | A datum is a theoretically exact plane, line or axis taken from a physical datum feature; position tolerances are stated against it. | The jig's datum must be the same feature the screw positions are dimensioned from in the rows (member start end face, slot centre plane). | S5; textbook: ASME Y14.5 / ISO 5459 (by reference) |
| Round pin + relieved (diamond) pin | Two holes locate a plate: a full round pin fixes two translations, a relieved pin fixes only rotation about the first, so hole-pitch error and thermal growth between the two do not bind. Two round pins over-constrain. | Pin-plate saddle with several pegs: one peg (or the end stop) is the along-slot datum; all other pegs need along-slot clearance equal to the pitch error budget, or the saddle binds. Across the slot the slot itself locates. | **Concept only for the web; no acceptable-licence page found** (vendor pages read: Carr Lane, Misumi, no stated open licence). Textbook by reference: Hoffman; Henriksen. |
| V-block / vee locator | A 90-degree vee centres round work on two line contacts. | Not needed (no round members). A vee finger tip would centre a round stem; our stems are flat-ended. | S6 |
| Nest (cavity) locator | A pocket shaped to the part outline. | The finger gap around each nut stem is a nest along the slot. | Textbook by reference (Hoffman) |
| Edge and end stops | A fixed surface the part or jig is pushed against. | The saddle's end lip (R3 comb has one) or a side lip. | S1 ("positive stop") |
| Determinate assembly | Parts locate on each other through their own features, so no assembly jig is needed. | The alternative to a jig: a locating key between plate and nut, or a nut that holds its own station. | S7 |

### 2.2 Clamping strategies

Rule from practice: locators take the working load, clamps only keep the work on the locators; the clamp must not be
in the load path of the operation [S1].

| clamp | how it holds | suited to a printed jig on a slotted PLA beam? | source |
|---|---|---|---|
| Hand-held | Operator force | Yes; it is what R3/R4 assume. Not a proof: there is no hand force limit row. | - |
| Integral snap arm (cantilever hook over the beam's far edge or into a side slot's lip) | Elastic deflection, then form closure by the hook's return face | **Best fit.** One-piece print, goes on along the face normal, releases by flexing the arm. Needs a free side slot or free beam edges at the saddle's position. | S8 (snap-fit types); formulas: Bayer snap-fit guide, already the stated basis of `contact_forces.snap_fit_cantilever` |
| U-clip by interference (saddle legs pinch the beam sides) | Friction from elastic leg force | Good where both side faces are free. Holding is friction only, and sustained strain in PLA relaxes (creep), so it is a short-use clamp. | Beam formula S9; creep: gap G7 |
| Elastic band, strap or O-ring around beam and saddle | Band tension | Works at any free cross-section, needs wrap-around access. Tension of a band is an unsourced input. | Concept only; no source fetched |
| Wedge / tapered key in a side slot | Normal force multiplied by 1/tan(angle); stays put when the angle is below the friction angle | Possible (a printed key in the neighbouring slot). Self-locking depends on a friction value we do not hold. | S10 |
| Cam lever (eccentric) | Rising cam face, self-locking by friction | Printable, but more parts and wear on PLA. | Concept: listed in S11 only as a photo caption; self-locking condition by textbook reference (Hoffman); no open source fetched |
| Toggle (over-centre linkage) | Linkage past dead centre | Over-built for this job. | S11 (listed, no description) |
| Screw clamp (C-clamp, thumb screw, temporary screw into a spare nut) | Screw preload | Allowed by Dustin only with an explicit later step that unfastens and removes the jig. Needs a spare threaded station, or a clamp screw bearing on the opposite face. | S11; torque-preload S12, S13 |
| Spring (spring clamp, spring plunger, ball detent) | Spring force | A printed leaf spring is the snap arm again; steel spring clamps are bought parts. | S11 (listed) |
| Magnetic | Flux through a ferrous part | The beam is PLA, but the captive nuts are steel: a magnet in a finger or peg could draw the nut up against the slot lips. That holds the NUT against the driver's push, which no other strategy does. Force is an unsourced input. | S14 (principle only, no force relation) |
| Vacuum | Pressure difference times sealed area | Not feasible: a slotted face cannot seal. | S15 |
| First screw as clamp | The first driven screw holds the saddle or the mating part | Free: after one screw, the mating part is itself located. Order matters (drive the datum-side screw first). | - |
| Soft jaws | Vise jaws cut or printed to the part shape | A bench-vise fixture for the pre-load sub-assembly; not for the standing frame. | S16 |

### 2.3 Jig families

| family | what it does | use for us | source |
|---|---|---|---|
| Drill / template / plate jig with bushings | Guides the tool to repeated positions; a jig plate carries hardened bushings | **Pin-plate saddle**: the saddle hole guides the peg, then the screw and driver. No bushing needed at screw-driving loads; wear in §3.9. | S2 |
| Assembly / positioning jig | Holds parts in relative position while they are joined | The saddle and the bench comb. | S1 (welding fixtures: hold sub-components, leave tool access) |
| Spacing blocks, setup blocks, gauge combs | Set a distance from a datum by contact | The bench comb (teeth between stems). | Textbook by reference |
| Alignment pins and dowels | A pin through two aligned holes locates them on one axis | The through-hole pin. | S17 (dowel pins exist; precision use not described there); textbook by reference |
| Go/no-go gauge | Pass/fail check against limits without measuring; a part must pass one test and fail the other | The seat check of the saddle (§3.4). | S18 |
| Soft jaws | See above | Bench holding of a member while nuts are loaded. | S16 |
| Welding / gluing fixtures | Hold parts in final relation, with access for the joining tool | Same pattern as a saddle with driver windows. | S1 |
| Nut / insert holding and pre-loading tools | Hold a loose nut where a screw will find it | All of this document. Open written sources on such tools were not found; the form is built from the principles above. | **No acceptable source found** |
| T-slot aids on the product side | Nuts with a spring ball, spring leaf or set screw hold their station in the slot; roll-in and drop-in nuts enter through the opening; hammer-head nuts turn into place when tightened | A product change that removes the jig. Our sloped T-nut is slide-in only (R3). | **Concept only**: vendor catalogue pages read (McMaster-Carr, FramingTech, 80/20 listing), none with an open licence; Wikipedia's T-slot nut page [S19] does not describe these types. |
| Poka-yoke features | Mistake-proofing: contact type (shape/size check), fixed-value type (count), motion-step type (sequence); warning versus control | Seat check = contact type, control. Counting the nuts into a tray = fixed-value. The step order in the script = motion-step. | S20 |
| Snapping fixtures | A semi-rigid part with fingers that flex over the workpiece and hold it; synthesised automatically for 3D printing | Prior art for auto-generating a printed snap-on saddle. | **Concept only**: arXiv 1909.05953 read, arXiv non-exclusive licence (not open for reuse) |

### 2.4 3D-printed jig practice

| topic | what practice says | status |
|---|---|---|
| Clearances | Desktop FDM in PLA can reach ISO 286 grades IT9 to IT14 and can produce a designed clearance fit, after calibration of the slicer's hole compensation; elephant's foot on the first layers and the layer seam put parts out of size locally [S21]. | Sourced as stated. The printer there is not ours; our own PLA size variation is **not held** (G11). |
| Hole versus shaft | Holes print undersize relative to shafts without compensation (the study needed a separate hole expansion setting) [S21]. | Sourced qualitatively. Our PIN clearance 0.15 and JIG clearance 0.3 are knobs. |
| Print orientation | Orientation and supports change accuracy [S21]; bonding between roads depends on thermal control [S22]. Put locating faces in the XY plane of the print, fingers loaded in bending along the layers, not across them. | First sentence sourced; the design advice is common practice, **no acceptable source** (vendor guides read: Formlabs, Stratasys, engineering.com, no open licence). |
| Stiffness | A printed jig is far less stiff than a metal one; check deflection under the working load. | Closed forms S9; the E value for printed PLA is held in the core (2.3 GPa printed-XY, cited there). |
| Wear | Locating faces wear with every fit and removal. | Archard relation S23; wear coefficient for PLA **not held** (G18). |
| Creep | PLA relaxes under sustained strain, so an interference or snap clamp left on loses force. | Existing G7. Mitigation by process: the jig is on for one step only. |
| Lead-ins | Chamfers on every entering feature widen the capture range and reduce jamming (the chamfer and the remote-centre-compliance idea come from the peg-in-hole literature). | S24, S25; chamfer capture relation **derived here** (§3.4). |

### 2.5 How a strategy is chosen

| criterion | question | what decides it |
|---|---|---|
| Accessibility | Can the jig reach the nut, and can the driver reach the screw with the jig on? | Swept-path and interference checks on the real solids (exists). |
| Loading / unloading | Does it go on and come off along one straight direction with the screws in? | Sweep along the face normal, before and after the screws (exists). |
| Repeatability | Is the location exactly constrained, and what is the error? | DOF count (exists for joints, not for tools) and tolerance stack (gap). |
| Error-proofing | Does a wrong state stop the step? | Fault-state seat check (gap G10). |
| Single-step or multi-step | Can it be fitted, used and removed inside the one fastening step? | Removal path with all screws in; nothing trapped (exists as geometry). |
| Number of distinct designs | One design per identical member (hash) | Exists (R3: 19 designs for 67 combs). |
| When no jig is feasible | No reachable nut feature at fastening time, or no free datum, or the jig is trapped after fastening, or the locating error exceeds what the screw can absorb | Selector verdict (§6.4), with the product-side alternatives named. |

---

## 3. The physics of each strategy: what must be computed

### 3.1 Degrees of freedom removed (constraint view)

- A velocity of a rigid body is a twist, a force system is a wrench; a wrench that does no virtual work on a twist is a
  constraint force for it (reciprocity) [S26]. Each frictionless point contact supplies one unilateral wrench along
  its normal.
- Count for a mechanism: M = 6(N - 1 - j) + sum of f_i [S27]. The count fails for over-constrained arrangements that
  rely on special geometry [S27], which is exactly the multi-finger saddle, so the count alone is not a proof.
- **To prove:** for each nut, with jig, slot and mating part present, no small displacement of the nut exists that
  breaks no contact. The existing proof does this for one direction pair (0.5 mm each way along the slot,
  `_held_by`). The complete statement is a rank test on the contact normals (unilateral: first-order form closure).

### 3.2 Form closure and force closure

- Form closure: the contacts alone, without friction, resist every disturbance. Force closure: friction and a clamp
  force are needed. Definitions by textbook reference (Reuleaux 1875; Mason, *Mechanics of Robotic Manipulation*;
  Murray, Li and Sastry, *A Mathematical Introduction to Robotic Manipulation*; Asada and By 1985 for fixtures). The
  web copies read (arXiv 1607.06620, CMU and EPFL lecture and survey PDFs, US patents) carry no open licence; the
  patents are public documents but were only seen as search snippets, so nothing is taken from them.
- For each strategy, state per direction which one it is:

| object | along slot | across slot / rotation | out of slot (up) | into slot (down, the driver's push) |
|---|---|---|---|---|
| nut, saddle fingers | form (fingers on both stem ends) | form (slot) | form (slot lips) | **nothing** until the slot floor |
| nut, peg in stem hole | form (peg in hole, within clearance) | form (slot; peg too) | form (slot lips) | **nothing** (peg stops 0.3 mm short of the captive nut, knob) |
| nut, friction only | force (friction, unknown) | form (slot) | form | nothing |
| saddle on beam, snap arms | form at the end stop one way; the other way friction or a second stop | form (fingers in the opening) | form (hook return face) up to the hook's release force | form (beam face) |
| saddle on beam, U-clip or band | friction | form | friction or band tension | form |

### 3.3 Disturbing loads, and the clamp force needed

The loads on a nut and on the jig during the step are:

1. **Thread torque on the nut.** With T = K F d and
   K = (d_m / 2d) (tan psi + mu sec alpha) / (1 - mu tan psi sec alpha) + 0.625 mu_c [S12, S13 in the same form],
   the first term is the thread's share and the second the under-head share. The nut receives the thread share:
   T_nut = F (d_m / 2) (tan psi + mu sec alpha) / (1 - mu tan psi sec alpha). `fastening.torque_from_preload`
   already carries the three-term form. If a locking feature is ever used, its running torque acts on the nut from
   the first turn and generates no preload [S13].
   - The slot reacts it, not the jig, as a couple on the T-nut body: F_wall = T_nut / a, with a the distance between
     the two contact points on the slot walls (**derived here**, statics). The T-nut first turns through its
     clearance in the slot. **To prove:** that turn moves the stem ends less than the finger clearance, so the fingers
     stay unloaded; otherwise the fingers take part of the couple and the jig needs the clamp to react it.
   - Contact stress of the nut body on the printed slot wall: line or flat contact, Hertz for a curved edge [S28],
     mean pressure otherwise (cft-5).
2. **Axial push of the driver before the thread starts**, F_a. No sourced value: no hand push limit row exists
   (ASSEMBLY_STEP_PROOF_R1 §5). It pushes the nut toward the slot floor. No jig form here resists it except a magnet.
   **To prove (geometry):** with the nut on the slot floor, the screw still reaches the thread and the stem is still
   between the fingers / on the peg (G19).
3. **Sideways force from the screw tip on the stem-hole lead-in** when the nut is off-axis by e. For a lead-in face at
   angle beta to the screw axis and friction mu between tip and face, a tip pushed with F_a gives a sideways force
   F_lat = F_a (cos beta - mu sin beta) / (sin beta + mu cos beta) (**derived here** from Coulomb equilibrium on an
   inclined face; to be hand-checked in a selftest; zero or negative means the tip sticks). This is the load the
   fingers or the peg must take along the slot, and what would push a friction-held nut along it.
4. **Weight and handling.** Nut weight along a vertical post slot (m g, mass from the B-rep); the saddle's own weight
   in the worst orientation (plates under rails mean a saddle hanging under the beam); knocks: no value (gap).
5. **Lift-off from chamfered fingers.** A chamfered finger loaded sideways by F_lat is pushed out of the slot by
   wedge action that depends on the chamfer angle and the friction angle phi = arctan mu [friction angle: S29;
   wedge: S10]; the exact expression is not written here (to derive and hand-check with G15). Keep the working flank of the finger square below the chamfer so this is zero.

**Clamp requirement.** For each direction the saddle is not form-closed on the beam:
- friction clamp: N_clamp >= S (sum of disturbing forces in that direction) / mu  (Coulomb, F <= mu N [S29]), with a
  stated factor S;
- snap hook: release force of the hook >= S times the lift load, with the release force from the same form as the
  mating force with the return angle in place of the lead-in angle, W = P (mu + tan alpha) / (1 - mu tan alpha),
  P = 3 E I y / L^3 (Bayer guide, the basis already in `contact_forces.snap_fit_cantilever`; a return angle with
  1 - mu tan alpha <= 0 is self-locking, which is what a clamp wants and means release is by flexing the arm, not
  by pulling);
- wedge: holds when its angle is below the friction angle [S10];
- temporary screw: preload from torque by Eq. 24 of S13, P = T / (K D), with the stated preload scatter (25 percent
  lubricated, 35 percent as-received, S13), and crushing under the head of the printed jig by
  `fastening.check_head_bearing`.

All of these need mu for PLA on PLA and PLA on steel. Wikipedia's table has no PLA row [S29]; the tribology papers
found were PLA against steel or of unconfirmed licence. Not held in `material_view.interaction`: **gap** (existing
"friction PLA on PLA" row in ASSEMBLY_STEP_PROOF_R1 §5; no new id).

### 3.4 Go/no-go seating and poka-yoke: the detection threshold

A go/no-go gauge gives pass/fail, not a size, and a good part must pass one test and fail the other [S18]. A blocking
seat check is the "go" half only. Its threshold follows from the clearances (**derived here**; geometry only):

Let, along the slot: c_f = finger-to-stem (or peg-to-stem-hole radial) clearance per side; c_d = play of the saddle
on its datum (end stop gap, or the across play that rotates the saddle); w_c = lead-in chamfer width on finger or
peg; e = the nut's station error from the datum; h = finger or peg engagement depth.

| nut error | what happens | result |
|---|---|---|
| \|e\| <= c_f + c_d | The saddle seats without touching the nut. | **Accepted.** This is also the locating accuracy the jig guarantees: worst case c_f + c_d plus the size variation of jig and beam between datum and nut (§3.5). |
| c_f + c_d < \|e\| <= c_f + c_d + w_c | The chamfer lands on the stem edge. The saddle seats only if it cams the nut to station: the nut must slide (push along the slot exceeds the nut's friction in the slot) and the chamfer must not stick (flank angle to the insertion axis below 90 degrees minus the friction angle). | **Corrected**, if those two hold; otherwise it stands proud like the next row. |
| \|e\| > c_f + c_d + w_c | The finger or peg lands on top of the stem or nut body. The saddle stands proud by up to h at that nut and tilts by about h / s, s the distance to the far support. | **Rejected**, provided the proud state is unmistakable: the clamp must not be able to close at stand-off h (design rule: clamp engagement range < h minus the saddle's elastic give under clamp force, §3.7). |
| nut missing | Nothing blocks. | **Not detected** by any blocking feature. Needs a different poka-yoke: a sight window over each station, a count (fixed-value type [S20]), or a peg whose seating depends on the nut being there (a peg that bottoms on the captive nut's face and stands proud by a marked amount when the nut is absent: a depth go/no-go). |
| nut in the wrong slot, turned end for end, or upside down | Depends on the nut's symmetry. | **To enumerate** per nut recipe: each fault pose is placed, the saddle is swept to its seat, and the common volume decides. |

So the two numbers the engine must state per saddle are: the **accept band** A = c_f + c_d (+ variation), and the
**screw's capture band** B = the off-axis error the screw can absorb when it enters the nut = radial freedom of the
screw in the mating hole plus the thread lead-in. The check is A <= B (the existing `locating_error` verdict compares
a two-term pin stack against (hole - d) / 2 only). The thread's own lead-in capture is not held: **gap** (in G11).

The seat check is a control poka-yoke only if the screw cannot be driven while the saddle is proud. For the pin-plate
that is true by construction (the pegs occupy the screw holes). For the finger saddle it is a procedural rule unless
the driver window is closed off by the stand-off, which is not guaranteed: say so in the step.

### 3.5 Tolerance stack-up and locating error

- Fit limits: maximum clearance = largest hole - smallest shaft; minimum = smallest hole - largest shaft; negative
  means interference [S30]. Location fits in metal practice are of the H7/h6 kind [S30]; printed PLA is in IT9-IT14
  [S21], so printed locating clearances must be several times larger than machined ones.
- Stack-up: worst case puts every contributor at its limit; statistical methods (root-sum-square, Monte Carlo) estimate
  likelihood [S31]. The explicit forms (sum of |t_i|; sqrt of sum of t_i^2) are textbook, by reference.
- Contributors for a nut at distance x from the saddle's datum: datum play c_d; finger or peg clearance c_f; size
  error of the saddle over x; size error of the beam over x (station positions are generated from the beam's own
  datum); thermal mismatch.
- Thermal: delta L / L = alpha delta T [S32]. Jig and beam are both PLA, so the mismatch is zero to first order when
  they are at one temperature; steel pegs or a steel datum would differ (steel 11-13 x 10^-6 /K [S32]; PLA not in
  the table: **gap** G12).
- **Consequence for "beam-length or registered on one side".** Size error grows with x. A beam-length saddle
  registered on one end has its worst error at the far nut; registered on both ends it is over-constrained and seats
  only if |L_jig - L_beam| is within the end clearances. The members are already split to fit the Prusa CORE One bed,
  so a beam-length saddle is also a split or multi-piece print. The exact-constraint answer [S4] is: one fixed end
  stop and nothing, or a compliant stop, at the other end; or short saddles each registered on the nearer end or on a
  side. The relieved-pin idea applied to the pin-plate: one peg tight along the slot, the others relieved along it.

### 3.6 Jamming and wedging on seating and removal

Peg-in-hole results, as restated in an open source [S24, citing Whitney 1982]:

- **Jamming**: the peg cannot advance because the applied forces and moments are in the wrong proportion (the
  resultant falls inside the friction cone at a contact). It is cured by changing the applied force. The jamming
  diagram (limits on F_x / F_z and M / (r F_z) in terms of mu and the insertion depth) is Whitney's; its exact
  inequalities were **not fetched from an open source** and must be transcribed from Whitney, *Mechanical Assemblies*
  (2004) ch. 10, or the 1982 ASME paper, when G2's closed form is built.
- **Wedging**: the peg is stuck by geometry in two-point contact with both contact forces inside each other's
  friction cones. Necessary conditions: insertion depth l <= mu d, and tilt theta >= c / mu, with clearance ratio
  c = (D - d) / D [S24]. It is not cured by pushing harder; it deforms the parts.
- A 2-D analysis can miss jams that the 3-D contact shows [S24].
- A compliant support with its centre of compliance near the hole mouth, and chamfers, are the standard remedies
  [S25].

Applied to our forms (arithmetic on the stated knobs only):

- Saddle finger: depth 1.8 mm, width 8.0 - 2 x 0.3 = 7.4 mm, so l / d = 0.24. Wedging is geometrically possible
  whenever mu >= 0.24, for a tilt above c / mu with c = 0.6 / 8.0 = 0.075. A printed-PLA friction value is not held,
  so the verdict is "cannot be excluded". The whole multi-finger saddle is worse: l stays 1.8 mm while d becomes the
  span between the end fingers (the drawer effect, G2).
- Peg in the stem hole: engagement is several millimetres on a 5.2 mm shank, so l / d is near or above 1 and the
  wedging condition is much harder to meet; it tightens again when several pegs are fixed in one plate.
- Removal with the screws in: the same conditions, with the screw heads added as possible contacts if the saddle holes
  are not clear of the head diameter.
- **To prove:** tilt available to the saddle during seating (from its clearances) stays below c / mu, or l > mu d.
  Until mu is held: a named gap, existing G2.

### 3.7 Stiffness of a printed jig under load

- Finger as a cantilever: tip deflection delta = F L^3 / (3 E I), slope F L^2 / (2 E I); spine between supports:
  delta = F L^3 / (48 E I) at the centre [S9]. Short stubby fingers (depth below width) are shear-dominated; the
  beam form then under-states deflection (Timoshenko correction, textbook by reference).
- **To prove:** finger deflection under F_lat is small against the accept band A; saddle give under clamp force is
  small against the stand-off h (or the seat check is defeated by squeezing the saddle down).
- E for printed PLA depends on build orientation; the core holds printed-XY only (ASSEMBLY_STEP_PROOF_R1 §5).

### 3.8 Locator contact stress

- Sphere on flat and parallel cylinders: Hertz, with 1/E* = (1 - nu1^2)/E1 + (1 - nu2^2)/E2; sphere: a = sqrt(R d),
  F = (4/3) E* R^(1/2) d^(3/2), p0 = 3F / (2 pi a^2); cylinders: p0 = sqrt(E* F / (pi L R)) [S28; same forms as
  Johnson, already the basis of `contact_forces.hertz_point` / `hertz_line`].
- Flat finger flank on flat stem end: mean pressure F / A against the material's compressive limit (cft-5). PLA
  compressive strength in the printed condition is not held (G6 data).

### 3.9 Wear over repeated use

- Archard: Q = K W L / H, wear volume from load W, sliding distance L, hardness H of the softer surface, K
  dimensionless and found by experiment [S23]. Per fit-and-remove cycle L is about twice the engagement depth, W the
  contact force during entry.
- **To prove:** clearance growth after n cycles (wear depth = Q / contact area) keeps A <= B. K and H for printed PLA
  are not held: **gap** G18. With 19 comb designs reused across 67 placements and 4 pin designs across 236, the cycle
  count per tool is known from the script.

### 3.10 Strategy by strategy

| strategy | DOF it removes | closure | governing loads | locating error | insertion risk | what cannot be computed today |
|---|---|---|---|---|---|---|
| Seat-check finger saddle | nut: along slot | form on the nut; saddle on beam form + clamp | F_lat on fingers; clamp per §3.3 | c_f + c_d + size variation over x | wedging-prone (l/d = 0.24) | fault detection, stack, clamp force, wedging |
| Pin-plate saddle | nut: along and across slot | form (peg in stem hole), saddle form + clamp; the mating part is located too | F_lat on peg (bending of a 5.2 mm printed peg); clamp | peg/plate-hole play + peg/stem-hole play + datum play + variation | multi-peg binding unless relieved | the same, plus peg bending and plate-hole wear |
| Loose through-hole pin | nut relative to the mating part only | form on the nut; pin held by gravity and its collar | F_lat; pin lift when the face points down | 2 x 0.15 mm radial (computed in `select_fastening`) against (hole - d)/2 | low | no beam datum, so the mating part's own position is unproven; pin retention on downward faces |
| Bench comb | nut: along slot, at loading | form; comb hand-held | none (no screw yet) | 0.3 mm + end-lip play | wedging-prone like the saddle | hold force; nuts ride on friction after it is withdrawn |
| Friction only | none | force | all of §3.3 | unbounded | - | everything |
| Magnet in finger or peg | nut: into-slot direction (holds it up) | force | F_a | - | - | magnet force (no relation fetched) |
| Self-holding nut (spring ball / leaf) | nut: along slot by spring friction | force | spring force x mu against F_lat and weight | set by hand placement | - | spring force, mu; a product change |

---

## 4. Mapping onto Polari

"Covers" means the function or analysis exists today. "Wired" means the assembly-step proof calls it for jig bodies.

| physics item | existing analysis | covers | wired for jigs | gap |
|---|---|---|---|---|
| Final-pose interference of jig with everything present | `assembly_worker` `pairs` (B-rep `common()`) | yes | yes (R3, R4) | - |
| Fit and removal paths, driver access with the jig on | `assembly_worker` `sweep` (exact swept volume) | yes | fit/remove yes; driver access with the saddle on: no saddle built | part of building the saddle |
| Nut held along the slot | `assembly_proof._held_by` (0.5 mm sweep each way) | one direction pair | yes | full first-order form-closure test: **G20** |
| Mobility count | `dof_solver` (Gruebler/Kutzbach over joints) | joints only; "does not count fasteners as bodies" (R3) | no | tools and nuts as bodies: **G20** |
| Go/no-go fault detection | `sweep` + `pairs` could do it | geometry only | no | fault-state enumeration and seat-check proof: **G10** |
| Fit classes, clearance holes, thread engagement | `fit_checks.clearance_hole`, `thread_engagement`, `available_engagement` | yes for screws | no for pegs/fingers | printed-fit rows and stack: **G11** |
| Locating error stack | `assembly_jigs.select_fastening` `locating_error` (2 x pin clearance against (hole - d)/2) | two terms, worst case | pins only | datum play, size variation, thermal, RSS, thread capture: **G11**, **G12** |
| Push to seat or slide the jig | `contact_forces.sliding_insertion`, `motion_engine` ghost drive (`mech-run-step-slide` is used for jig-fit / jig-remove) | yes (F = mu N; inertia) | inertia only; friction not-evaluated (no PLA-PLA mu) | friction data (existing §5 row); hand limit (existing row) |
| Off-axis jamming / wedging of saddle and pegs | none | - | - | **G2** (existing); add the wedging pre-check l <= mu d, theta >= c/mu to its closed form |
| Multi-contact rest pose of a proud saddle | none | - | - | **G1** (existing) |
| Thread torque on the nut, preload, turns | `fastening.torque_from_preload`, `tightening_run`, `mech-joint-fastening` | yes | not-evaluated on every joint (G6 data) | **G6** (existing); expose the thread share T_nut as an output: **G13** |
| Nut reaction on the slot wall | `mech-assembly-reactions` does not treat the nut; contact pressure planned as cft-5 | no | no | **G13** |
| Driver axial push before thread start | none; no hand push limit row | - | - | **G14** (value); **G19** (the drop-to-floor geometry check) |
| Screw-tip sideways force on a lead-in | none | - | - | **G15** |
| Clamp force required and supplied | `contact_forces.snap_fit_cantilever` (P, strain, mating force), `sliding_insertion`, `fastening.preload_from_torque`, `check_head_bearing`, `check_slip` | the supplied side, as pure functions | no | requirement roll-up and release-force use: **G16** |
| Jig stiffness (finger, spine) | `beam_mechanics` and the scikit-fem path (`mech-beam-fem-cross-check`) for beams; `snap_fit_cantilever` has the cantilever form | closed forms exist | no | wire to jig bodies: **G17** |
| Locator contact stress | `contact_forces.hertz_point`, `hertz_line`; mean pressure cft-5 | yes | no | **G17**; PLA strengths in condition: G6 data |
| Flex of a long saddle, snap-in of a clip with contact | `mech-panel-load-check` is panels only | no | no | **G5** (existing) |
| Wear of locating faces | none | - | - | **G18** |
| Creep of a clip or interference clamp | none | - | - | **G7** (existing) |
| Friction values | `material_view.interaction(a, b, 'friction')` | the mechanism exists | PLA-PLA self value not held; PLA-steel not checked | existing §5 row (data) |
| Static stability with the jig on | support-polygon check in `assembly_proof` | yes | jig mass is in the bodies | - |
| Carrying a member with nuts on friction between comb-off and pins-in | none | - | - | **G8**, and friction data |
| Magnetic holding of a steel nut | none | - | - | **G21** (low priority) |

---

## 5. Proposed new gaps (to add to PHYSICS_ENGINE_GAPS.md when ruled)

Ids continue that file's G-series (G1-G9 exist). None is built. None needs a new engine; where one would help it is the
engine already named for G1/G2. All are to be wrapped as AnalysisDefinition rows over existing pure functions, not as
custom APIs.

| id | missing physics / proof | kind | size | prio for the shelf |
|---|---|---|---|---|
| **G10** | Go/no-go seat-check proof: enumerate fault states per nut (shifted beyond the accept band, missing, wrong slot, reversed, inverted), place each, sweep the jig to its seat, require interference for every fault except those named undetectable; report the accept band. | native, geometry (existing worker ops) | S-M | **high** |
| **G11** | Locating-error stack for a located body: datum play, feature clearances, size variation of printed parts over the distance to the datum, thread lead-in capture; worst case and RSS. Needs a print-tolerance row for the PLA process (basis: a measured or cited IT grade). | native closed form + data | S + data | **high** |
| **G12** | Thermal mismatch term; PLA linear expansion coefficient not held. | data | S | low (jig and beam are both PLA) |
| **G13** | Thread-share torque on the nut and its reaction on the slot walls (couple over the nut's bearing length, wall pressure), and whether the nut's turn within its clearance loads the jig. | native closed form on `fastening` outputs + cft-5 | S | medium (blocked on G6 data) |
| **G14** | Driver axial push at thread start; hand push and grip limits. | data (public-domain ergonomic source to fetch; none fetched) | S | **high** (already a named gap on 143 steps) |
| **G15** | Sideways force of a screw tip or chamfered finger on a lead-in under axial push (inclined-plane statics with friction), and the sticking condition. | native closed form | S | medium |
| **G16** | Clamp requirement roll-up per jig (sum the disturbing loads per unconstrained direction, apply a stated factor) and clamp supply (snap-hook release force, friction clip, wedge self-lock, temporary screw preload). | native, over existing functions | S | **high** (needed to grade the primary jig) |
| **G17** | Jig stiffness and contact stress wired to jig bodies: finger deflection against the accept band; saddle give against the seat-check stand-off. | native, over existing functions | S | medium |
| **G18** | Wear of printed locating faces over n uses (Archard); K and H for printed PLA. | closed form + data | S + data | low |
| **G19** | Nut drop under the driver's push: with the nut on the slot floor, does the screw reach the thread, and is the stem still held by finger or peg? | native, geometry | S | **high** |
| **G20** | First-order form-closure test for a held body from its B-rep contact normals (rank / positive-span test on unilateral contact wrenches), with nuts and tools counted as bodies. | native | M | medium (the 0.5 mm sweep stands in for it) |
| **G21** | Holding force of a magnet on a captive steel nut through a PLA wall. | data or bought-part datasheet | S | low |

**G14 built 2026-12-20 (isle-core).** Source: MIL-STD-1472H (15 Sep 2020, Distribution A), Figure 23 "Arm, hand, and
thumb-finger strength (5th percentile male data)", p. 104, with 5.1.4.3.3 ("shall be corrected, where applicable, for
females. Two thirds of each value shown is considered to be a reasonable adjustment"). Ruling (Dustin): "Anyone can
assemble is the ideal assumption." So each limit is the weakest value of its column over every shoulder angle and both
hands, times two-thirds: push 98 -> 65.3 N, down 58 -> 38.7 N, up 40 -> 26.7 N, as cited `ManufacturingLimit` rows on
the hand-assembly capability. The insertion check picks the limit by the path's direction against gravity (45 degree
bands). The lifting limit is still a named gap. G19 was already built as `assembly_proof.nut_drop_check` (2026-11-30).
An automated capability takes the same keys, so the checks and jigs carry over unchanged.

Existing gaps this work leans on: G1 (rest pose of a proud saddle), G2 (jamming/wedging), G5 (flexible saddle or
clip in contact), G6 (fastening data), G7 (creep of clamps), G8 (carrying a member with unheld nuts), and the two data
rows of ASSEMBLY_STEP_PROOF_R1 §5 (PLA self-friction, hand limits).

---

## 6. Recommended strategy selector

### 6.1 Inputs per fastening step

From rows and the B-rep model, nothing new: the member (variant, length, split), its slot face and outward normal;
the nut set (variant, stations, slide-in / drop-in / roll-in, stem and stem-hole dimensions); the mating part and its
footprint on the face; which stem ends are open to the outside (the finger probe already in `select_fastening`); holes
on each screw axis (mating bore, washer hole, seam gap); which beam end faces and side faces are free at this step
(not covered by a cube, bracket or neighbour); whether the side slots at the saddle's position are free (for clamp
hooks); gravity direction relative to the face; the driver's approach direction and head diameter.

### 6.2 The registry

Order = the order tried. S1 is Dustin's primary jig; it has two nut-engaging variants because the shelf's nuts are
mostly covered at fastening time. The existing `REGISTRY` ids are kept where they exist.

**S1a `beam-saddle` (finger variant) - primary**

| field | content |
|---|---|
| applicability | every nut of the set has both stem ends open to the outside at fastening time (existing finger probe); at least one free datum (an end face within reach, or a free side face with a positive along-slot stop such as a neighbouring part's face); the saddle footprint beside the mating part is free; a clamp site exists (S-clamp list below) |
| generator inputs | member frame; nut stations and stem length; slot opening and lip; mating footprint to cut out; driver windows (head diameter + margin); datum choice; clamp choice; knobs `clearance_mm`, `tooth_depth_mm`, chamfer width |
| datums | primary: the slot face (3); secondary: the slot opening walls through the fingers (2); tertiary: ONE end face or side stop (1). A second end stop only as a compliant feature |
| proof checklist | 1 seat path along the face normal clear; 2 no interference seated; 3 each nut held both ways along the slot; 4 **seat check (G10)**: every enumerated fault state blocks seating, accept band stated; 5 accept band A <= screw capture band B (G11); 6 driver sweep clear with the saddle on; 7 nut-drop check (G19); 8 clamp closes only when seated, and supplies the required force (G16); 9 lift-off path clear with all screws in, nothing trapped; 10 wedging margin on seat and lift (G2) |
| physics inputs and credibility | clearances: knob (provisional); print size variation: not held (invalid until G11 data); mu PLA-PLA: not held (invalid); E printed PLA: held, cited, provisional without build orientation; hand limits: not held (invalid) |

**S1b `beam-saddle-pinplate` (peg variant) - primary when the nuts are covered**

| field | content |
|---|---|
| applicability | every screw of the set passes a hole on its axis (existing pin test); a free datum on the beam as in S1a; the saddle can bridge over the mating part to the beam face or side faces; a clamp site exists |
| generator inputs | as S1a, plus the pin design from `pin_bodies` (shank from the smallest hole), saddle hole diameter = pin collar seat and > screw head diameter so the saddle lifts off over the driven heads; one peg station tight along the slot, the others relieved along it |
| datums | the beam (face, slot or side, one end) for the saddle; the saddle's holes for the pegs; so each nut AND the mating part are located to the beam, not only to each other |
| proof checklist | S1a items 1, 2, 5-10, and: 3' each not-yet-fastened nut held by its peg, the driven one by its screw shank (existing R4 check); 4' seat check: with any nut off station the peg lands on the stem and the saddle or that peg stands proud (G10), missing-nut depth step if designed; 11 pull each peg and drive its screw through the saddle hole: sweep clear; 12 peg bending under F_lat (G15, G17); 13 the first driven screw is the one nearest the datum |
| physics inputs | as S1a, plus the two radial plays per peg (knobs) |

**Clamp options for S1, tried in this order** (each a small sub-registry entry with its own applicability probe):

| clamp | applicability probe | must prove | supply relation |
|---|---|---|---|
| snap arms into a free side slot or over free beam edges | side slot lip or far edge free at the saddle position (box probe, as for fingers) | arm strain below the allowable (not held for PLA: gap); release force >= required lift load; the arm cannot latch while the saddle is proud | `snap_fit_cantilever` |
| U-clip friction on both side faces | both side faces free | N >= S F / mu; leg strain; relaxation ignored only because the hold is one step (state it) | cantilever leg force [S9], Coulomb [S29] |
| wedge key in a free neighbouring slot | a free slot | angle below the friction angle | S10 |
| elastic band / strap | a free loop path around the section | band tension is a stated input with its source | none sourced |
| first screw as clamp | always, after the seat check passed by hand-hold | the hand-held interval is stated as such | - |
| temporary screw into a spare nut station | a spare station; Dustin's condition | an explicit unfasten-and-remove step follows in the same op group; printed-jig head bearing | `preload_from_torque`, `check_head_bearing` |
| hand-held | always | nothing: named gap (hand limits) | - |

**S2 `through-hole-pin` (existing, built)** - fallback when no beam datum or no clamp site exists, or the saddle cannot
bridge the mating part. Applicability, generator, datums and proof as in the code. Add to its checklist: G19 nut drop;
pin retention when the face points down (today "gravity plus clearance"); and the statement that it has no seat check
against the beam.

**S3 `first-screw-then-free`** - for a set whose mating part is already located by other features (a key, a
neighbouring part): drive the datum-side screw by S2, after which the mating part's own holes locate the remaining
nuts through the screws. Proof: the mating part is form-closed in the face plane before the first screw (existing
`joins` / replay data). Not a new jig; a degenerate S2 with one pin.

**S4 `bench-comb` (existing, load stage)** - unchanged, always tried at the loading step when the member is alone on
the bench. Add the seat check (G10) and the wedging note. It hands over to S1/S2 at fastening.

**S5 product-side forms (reported, never auto-applied)**: self-holding nut (spring ball, spring leaf, set screw);
drop-in or roll-in nut so the nut is placed after the mating part through a slot window; a locating key on the mating
part (determinate assembly [S7]). The selector names these in a "no jig" verdict as design options for a ruling.

**S6 `friction` (existing)** - last resort; nothing proven; named gap.

### 6.3 By nut type and slot state

| situation | candidates in order |
|---|---|
| slide-in nut, member alone on the bench, an end open | S4 at loading; then at fastening S1a, S1b, S2, S3, S6 |
| slide-in nut, slot ends closed at fastening (the normal case here) | S1a (if stems open), S1b, S2, S3, S6. Never an in-slot spacer: it would be trapped (R4) |
| drop-in / quarter-turn nut (not present today) | placed through the opening after the mating part or just before; S1a fingers are natural because the nut goes in at the station; add a "turned" check to the fault list; the drop-then-turn step pair is not built (R3) |
| roll-in nut with spring ball or leaf (not present today) | S5 holds along the slot by itself; S1a only as a seat check; proof needs the spring force (not held) |
| one nut only | S2 is enough; S1 only if a seat check against the beam is wanted |
| many nuts along one face under one long part (tiles) | S1b in segments, each registered on the nearer free datum; check the stack at the far peg (G11) |
| face pointing down | clamp becomes mandatory (the saddle's weight); loose pins need retention |

### 6.4 When to declare "no single-step jig feasible"

Declare it, with the reason and the S5 options, when any of these holds for every S1/S2/S3 variant:

1. no nut feature is reachable at fastening time (stem ends covered and no hole on the screw axis);
2. no free datum on the beam within reach, and the mating part is not itself located to the beam;
3. the jig cannot leave along a straight path once the screws are in (trapped), or the driver cannot reach a screw
   with the jig on and no order of pulling pegs fixes it;
4. the accept band exceeds the screw's capture band at the stated clearances (A > B), so the jig seats on nuts the
   screw cannot enter;
5. a required clamp does not exist at that position and the face points down;
6. the nut-drop check fails (the nut leaves the jig's reach under the driver's push) and no magnet or self-holding nut
   is ruled in.

A feasible-geometry verdict whose forces are not computable is not "no jig": it is the strategy, graded provisional,
with the gap ids on the step, as K-1 already rules for fastening checks.

### 6.5 On paper: the shelf's joint types

Basis: R4's finding that "the mating part covers the slot opening exactly over the nuts", R4's pin counts, and the
`select_fastening` probe design. **Not run.** The probe results (`saddle_probe_blocked`) from an r5 run should replace
these expectations.

| joint type (R4 pins) | nut access at fastening | expected strategy | why, and what to check first |
|---|---|---|---|
| Joint plates on beams (124) | stems under the plate; a bore on each screw axis | **S1b pin-plate saddle**, registered on the side faces of the beam and one stop; fallback S2 | Plates sit near member ends where the end face is taken by the cube, so the datum is more likely a side face plus the cube face as the along-slot stop. Many plates are UNDER rails and joists: the saddle hangs, so a clamp is mandatory; snap arms into the side slots if they are free there. Shared mid-joist plates span two members: the saddle must register on one and leave the other relieved. |
| Bracket legs (64) | stems under the leg; a bore per screw | **S2**, with S1b only if the bracket's upright leaves room to bridge | The bracket's other leg stands up from the face and blocks a bridging saddle on that side; a one-sided saddle may still reach. Once the bracket's first leg is screwed to one member, the bracket is the locator for the second member's nuts: **S3** for the second leg. |
| Seam clamps through washers (24) | a washer over a seam gap; the stem may be partly visible through the seam | **S1a** if the probe finds both stem ends open through the seam, else **S1b** with pegs through the washers | The only type where fingers might reach. The washer is loose until screwed, so a pin-plate that also nests the washers locates three things at once. |
| Tiles (24) | stems under the tile; a bore per screw; long runs | **S1b in segments**, or **S3** | A tile captured on its edges is already located in the face plane: drive the datum-corner screw on a pin, then the tile's holes locate the rest. A saddle adds only the seat check. Check the stack at the far hole (G11) before choosing. |
| Pre-load of every member (37 loading steps) | member alone, slot face and one end free | **S4 bench comb** + seat check | As built. |

Across all four types the interval between the bench comb coming off and the fastening jig going on is still
friction-only (R4). The primary jig does not close it; only a self-holding nut (S5) or installing the member with a
transport form of the comb would, and the comb's lip and spine block that (R3).

---

## 7. What to build first (plan, not done)

1. G10 and G19 as geometry checks on the existing worker ops, for the pins and comb already built: they need no data.
2. The S1b generator (pin-plate) with one clamp (snap arms), behind the existing registry, reusing `pin_bodies`.
3. G16 and G11 as pure-function analyses over existing `contact_forces` / `fastening` functions, graded by the
   coverage words; they will read invalid until the friction and tolerance rows exist.
4. Data rulings needed from Dustin or the materials agent: PLA self-friction and PLA-steel friction; a print
   tolerance row for the PLA process; hand push limit source.

---

## 8. Sources

Fetched this session. "Licence" is as read on the page or document. Wikipedia pages whose footer was cut off by the
fetch length are marked; the other Wikipedia pages all showed CC BY-SA 4.0 in the footer.

| id | URL fetched | title | licence as read | what was taken |
|---|---|---|---|---|
| S1 | https://en.wikipedia.org/wiki/Fixture_(tool) | Fixture (tool) | CC BY-SA 4.0 | locators restrict freedoms by direction not magnitude; positive stops; clamps not in the load path; jig versus fixture; welding fixtures |
| S2 | https://en.wikipedia.org/wiki/Jig_(tool) | Jig (tool) | CC BY-SA 4.0 | drill jig, jig plate, bushings |
| S3 | https://cjme.springeropen.com/counter/pdf/10.1186/s10033-024-01004-w.pdf | Liu et al., Development of Fixture Layout Optimization for Thin-Walled Parts: A Review, Chin. J. Mech. Eng. 37:17 (2024) | CC BY 4.0 (stated on page 1) | 3-2-1 restricts all six freedoms of a rigid part; N-2-1 for compliant parts (Cai et al.) |
| S4 | https://en.wikipedia.org/wiki/Kinematic_coupling | Kinematic coupling | CC BY-SA 4.0 | exact constraint; over-constraint deforms; Kelvin and Maxwell forms |
| S5 | https://en.wikipedia.org/wiki/Geometric_dimensioning_and_tolerancing | Geometric dimensioning and tolerancing | CC BY-SA 4.0 | datum, datum feature, position tolerance |
| S6 | https://en.wikipedia.org/wiki/V-block | V-block | CC BY-SA 4.0 | vee block form and use |
| S7 | https://en.wikipedia.org/wiki/Determinate_assembly | Determinate assembly | CC BY-SA 4.0 | parts locate each other through built-in features instead of a jig |
| S8 | https://en.wikipedia.org/wiki/Snap-fit | Snap-fit | CC BY-SA 4.0 | cantilever, annular, torsional types |
| S9 | https://en.wikipedia.org/wiki/Deflection_(engineering) | Deflection (engineering) | CC BY-SA 4.0 | cantilever F L^3/3EI, slope F L^2/2EI; centre load F L^3/48EI |
| S10 | https://en.wikipedia.org/wiki/Wedge | Wedge | CC BY-SA 4.0 | MA = 1/tan(alpha); a wedge binds when its angle is below the arctangent of the friction coefficient |
| S11 | https://en.wikipedia.org/wiki/Clamp_(tool) | Clamp (tool) | CC BY-SA 4.0 | names of clamp types only (toggle, C-clamp, spring, magnetic, cam in a caption) |
| S12 | https://ntrs.nasa.gov/api/citations/19900009424/downloads/19900009424.pdf (record: https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19900009424.pdf) | Barrett, Fastener Design Manual, NASA RP-1228 (1990) | "Work of the US Gov. Public Use Permitted"; Unclassified-Unlimited | T = K F d and the K formula with thread and under-head friction; K = 0.2 "should not be used blindly"; running torque of a locking device |
| S13 | https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/2021-08-06-nasa-std-5020b_final.pdf | NASA-STD-5020B, Requirements for Threaded Fastening Systems in Spaceflight Hardware (2021) | "Approved for public release - distribution is unlimited" | definition of prevailing/running torque; running torque generates no preload; Eq. 24 P = T/(K D); preload variation 25 / 35 percent |
| S14 | https://en.wikipedia.org/wiki/Magnetic_switchable_device | Switchable magnet | CC BY-SA 4.0 | air-gap principle only |
| S15 | https://en.wikipedia.org/wiki/Vacuum_table | Vacuum table | CC BY-SA 4.0 | holding by pressure difference; needs sealing |
| S16 | https://en.wikipedia.org/wiki/Vise | Vise | CC BY-SA 4.0 | soft jaws |
| S17 | https://en.wikipedia.org/wiki/Dowel | Dowel | CC BY-SA 4.0 | dowel pins exist; relief for trapped air |
| S18 | https://en.wikipedia.org/wiki/Go/no-go_gauge | Go/no-go gauge | CC BY-SA 4.0 | pass/fail definition; plug and snap gauges |
| S19 | https://en.wikipedia.org/wiki/T-slot_nut | T-slot nut | CC BY-SA 4.0 | only that it slides in a T-slot; nut types NOT described |
| S20 | https://en.wikipedia.org/wiki/Poka-yoke | Poka-yoke | CC BY-SA 4.0 | contact / fixed-value / motion-step; warning versus control |
| S21 | https://mdpi-res.com/d_attachment/processes/processes-11-02810/article_deploy/processes-11-02810.pdf | Grgic et al., Accuracy of FDM PLA Polymer 3D Printing Technology Based on Tolerance Fields, Processes 11, 2810 (2023) | CC BY 4.0 (stated on page 1) | IT9-IT14 for FDM (their citation [3]); clearance fits achieved after calibration; hole expansion setting; elephant's foot and seam; orientation and supports matter |
| S22 | https://en.wikipedia.org/wiki/Fused_filament_fabrication | Fused filament fabrication | CC BY-SA 4.0 | road bonding depends on thermal control; warping |
| S23 | https://en.wikipedia.org/wiki/Archard_equation | Archard equation | CC BY-SA 4.0 | Q = K W L / H; K empirical |
| S24 | https://pmc.ncbi.nlm.nih.gov/articles/PMC10465190/ | Lan, Castellani, Pham, Wang, On the correctness of using two-dimensional representations in the analysis of cylindrical peg-hole insertion and withdrawal, R. Soc. Open Sci. 10:221021 (2023) | CC BY 4.0 (stated) | jamming and wedging definitions; wedging l <= mu d, theta >= c/mu, c = (D - d)/D, attributed to Whitney 1982; 2-D can miss jams |
| S25 | https://en.wikipedia.org/wiki/Remote_center_compliance | Remote center compliance | CC BY-SA 4.0 | lateral force from misalignment; centre of compliance at the hole mouth |
| S26 | https://en.wikipedia.org/wiki/Screw_theory | Screw theory | CC BY-SA 4.0 | twist, wrench, reciprocity (zero virtual work) |
| S27 | https://en.wikipedia.org/wiki/Chebychev%E2%80%93Gr%C3%BCbler%E2%80%93Kutzbach_criterion | Chebychev-Gruebler-Kutzbach criterion | CC BY-SA 4.0 | M = 6(N - 1 - j) + sum f_i; over-constrained exceptions |
| S28 | https://en.wikipedia.org/wiki/Contact_mechanics | Contact mechanics | footer not reached by the fetch (page longer than the read limit); Wikipedia text licence is CC BY-SA 4.0 | Hertz sphere and cylinder forms (same as Johnson, already Polari's basis) |
| S29 | https://en.wikipedia.org/wiki/Friction | Friction | footer not reached by the fetch; as S28 | F <= mu N; tan(theta) = mu_s; table has no PLA row |
| S30 | https://en.wikipedia.org/wiki/Engineering_fit | Engineering fit | CC BY-SA 4.0 | fit classes; max/min clearance rule; H7/h6 location fit |
| S31 | https://en.wikipedia.org/wiki/Tolerance_analysis | Tolerance analysis | CC BY-SA 4.0 | worst case and statistical stack-up (no formulas on the page) |
| S32 | https://en.wikipedia.org/wiki/Thermal_expansion | Thermal expansion | CC BY-SA 4.0 | delta L / L = alpha delta T; steel 11-13 x 10^-6 /K (row uncited there); no PLA row |
| - | https://en.wikipedia.org/wiki/Bolted_joint | Bolted joint | CC BY-SA 4.0 | cross-read of the K formula (the page's rendering was garbled; S12 is the cited source) |
| - | https://en.wikipedia.org/wiki/Locknut | Locknut | CC BY-SA 4.0 | prevailing torque nut types (background) |

Read for concept only, **not used as a source** (no open licence or wrong licence): arXiv 1909.05953 "Optimized
Synthesis of Snapping Fixtures" and arXiv 1607.06620 "Multi-Fingered Robotic Grasping: A Primer" (both arXiv
non-exclusive licence); search-result snippets from Carr Lane, Misumi, McMaster-Carr, FramingTech, Formlabs,
Stratasys, engineering.com and USPTO patent PDFs (not opened). No CAD or design file was downloaded.

Textbooks cited by reference only (nothing copied): Hoffman, *Jig and Fixture Design*; Henriksen, *Jig and Fixture
Design Manual*; Blanding, *Exact Constraint: Machine Design Using Kinematic Principles*; Slocum, *Precision Machine
Design*; Whitney, "Quasi-static assembly of compliantly supported rigid parts", ASME J. Dyn. Syst. Meas. Control 104
(1982) and *Mechanical Assemblies* (2004); Mason, *Mechanics of Robotic Manipulation*; Murray, Li, Sastry, *A
Mathematical Introduction to Robotic Manipulation*; Johnson, *Contact Mechanics*; Shigley's *Mechanical Engineering
Design*; Bayer, *Snap-Fit Joints for Plastics* (the last three are already Polari's stated bases).

## 9. Not verified

- No Polari run was made. §6.5 is expectation; the saddle generators do not exist.
- Whitney's jamming-diagram inequalities, the round/diamond pin rule, the cam self-locking condition, form/force
  closure definitions and the worst-case / RSS formulas are by textbook reference; no open-licence statement of them
  was fetched.
- T-slot nut types (spring ball, leaf, roll-in, drop-in, hammer-head) rest on vendor catalogue snippets only.
- The relations marked "derived here" (§3.3 items 1 and 3, §3.4 thresholds) are my statics and geometry, not sourced;
  each needs a hand-computed selftest before use.
- The K formula in S12 was read from OCR text with broken symbols and cross-read against the Wikipedia Bolted joint
  page, whose own rendering was also garbled; `fastening.py` already carries its own cited form, which governs.
- Web pages were read through a summarising fetch; the wedging relations in S24 were reported by it with one
  inconsistent symbol elsewhere on that page (tan mu against arctan mu for the cone angle). The two wedging conditions
  agree with Whitney as generally cited, but the paper should be opened once by hand before they are coded.
- Three pages could not be fetched: Goli et al. 2024 (Birmingham, HTTP 403), the MDPI HTML page (403; its PDF was read
  instead), Wikipedia "Grasp (robotics)" (404).
- No value for PLA friction, PLA thermal expansion, PLA wear coefficient, magnet force, band tension, hand push force
  or thread lead-in capture was found in an acceptable source. All are gaps.
