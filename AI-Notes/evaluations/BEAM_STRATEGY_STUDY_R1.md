# Beam strategy study R1: making a printed shelf beam strong enough

2026-11-28. Dustin's request: "explore printing methods that can help remedy the bending weakness through alternate
supports being attached to the beam, maybe underneath it as an additional part. Try multiple strategies to explore
the different scenarios to see what is best and keep the different results."

Built in the framework worktree `~/mech-app/framework` (branch `econ/mech-app-20261126`, uncommitted), as the analysis
`mech-beam-strategy-study` (code: `modules/mech/custom/beam_strategy_study.py`, mechanics in `beam_mechanics.py`,
test `mech.mech_beam_strategy_selftest`, 66/66). Every result is kept as a row (see "How results are kept").

Part 1 is what the program computed. Part 2 is my engineering reading, kept separate.

---

## Part 1: computed facts

### The problem in one paragraph

The slotted lattice beam (a T-slot on every face) cannot be printed lying down: the slot lips would overhang more
than 45°. So it is printed standing on end. A printed part is a stack of layers, and the layers stick to each
other less well than the plastic holds together along a printed line. Standing on end, the beam's length runs
through the layers, so when a shelf load bends it, the underside is pulled and the pull tries to peel the layers
apart. That is the weak direction (`printed-Z`). Also, standing up, each piece can only be as long as the printer
is tall, so a shelf beam is several pieces joined end to end ("splices").

### The duties

| | shelf beam | long beam |
|---|---|---|
| span | **540 mm** clear between the corner cubes (600 mm unit − 2 × 30 mm cube; `furniture_frames`: L = width − 2P) | 1200 mm |
| supports | simply supported (rests on its two ends) | same |
| load | **10 kg per beam, spread evenly**. ASSUMPTION: the furniture plan only says "a stated load (e.g. 10–20 kg)" and the design load is open decision D-pfp-3. 98.07 N, 0.1816 N/mm | the same per metre: 217.9 N (22.2 kg) |
| deflection limit | span / 200 = 2.7 mm (a knob: a common rule, not cited) | 6.0 mm |
| profile | 30 × 30 lattice `30-4` (A = 400.5 mm², I = 36 235 mm⁴) | same |
| material | pla, and again petg | same |
| machines | `dustin` (now / after sign-offs / once built) and `starter-voron-0.2` | same |

Eight studies in all. Material values used (all from the core model, all **priors** today): pla E 2800 MPa
standing (printed-Z), 3325 lying (printed-XY); tensile strength 33 MPa standing, 51 MPa lying; petg E 1680 / 1995,
strength 29.2 / 45.1 MPa. **No printed material has a compressive strength or any creep data in the core.**

### The strategies

| key | what it is |
|---|---|
| S0 | bought aluminium extrusion, same size (6063-T6). The yardstick. Section = Polari's 30-4 layout, not the vendor drawing |
| S1 | today's default: standing print, pieces joined by splices |
| S1z | (added) S1 with no splice allowed in the middle fifth of the span, because the common machines put one exactly at mid-span |
| S2 | the new flat-printable slot (sibling slice landed: profile `30-2-flat`, system `p30-s8-flat`, lip underside 45°, slots on top and bottom only), printed lying flat |
| S3 | standing print + a steel M6 threaded rod through the core, tightened so the plastic is always squeezed |
| S4 | standing print + a separate 30 × 12 mm plain rail printed lying flat, screwed under the beam through its bottom slot (Dustin's suggestion) |
| S5a | standing print + a bought aluminium flat bar 30 × 6 mm underneath |
| S5b | standing print + a bought steel angle 30 × 30 × 3 mm underneath |
| S6a/b/c | a beam the old grammar can draw that might print flat: (a) solid, all sides smooth; (b) solid, one T-slot on the bottom; (c) normal lattice with smooth sides |

S4 and S5 are each kept twice: **full** = the two parts act as one deeper beam with no slip (upper bound),
**none** = they bend independently (lower bound). The real answer lies between, depending on the screws.

### Results: shelf beam, pla, `dustin`, "now" (Prusa CORE One at Nova Labs)

Deflection is the sag in the middle. "Knob joints" is the headline value (see the splice model below);
"rigid" assumes perfect joints. Limit 2.70 mm.

| strategy | pieces | sag, knob joints | sag, rigid | E·I (N·mm²) | worst stress use | known mass | parts (bought) | result |
|---|---|---|---|---|---|---|---|---|
| S0 aluminium | 1 bought | 0.08 mm | 0.08 | 2.50e9 | 1 % | 584 g | 1 (1) | passes |
| S1 standing, spliced | 2 × 270, **splice at mid-span (flagged)** | 2.25 | 1.98 | 1.01e8 | 8 % | 268 g + splice | 3 (0) | passes |
| S1z splice kept off mid-span | 3 × 180 | 2.29 | 1.98 | 1.01e8 | 8 % | 268 g + splices | 5 (0) | passes |
| S2 flat-printable slot, lying | 2 × 270 lying | 1.79 | 1.58 | 1.27e8 | 5 % | 310 g + splice | 3 (0) | passes |
| S3 tension rod | 2 × 270 | 2.25 | 1.98 | 1.01e8 | 26 % (rod) | 434 g + nuts | 9 (7) | passes; compression not checkable |
| S4 strongback, full | beam 2, rail 3 | 0.81 | 0.54 | 3.71e8 | 18 % | 509 g + screws | 26 (20) | passes |
| S4 strongback, none | beam 2, rail 3 | 1.95 | 1.74 | 1.16e8 | 18 % | 509 g + screws | 26 (20) | passes |
| S5a aluminium bar, full | 2 + bar | 0.47 | 0.43 | 4.72e8 | 17 % | 531 g + screws | 24 (21) | passes |
| S5a aluminium bar, none | 2 + bar | 1.56 | 1.45 | 1.39e8 | 17 % | 531 g + screws | 24 (21) | passes |
| S5b steel angle, full | 2 + angle | 0.06 | 0.06 | 3.62e9 | 3 % | 993 g + screws | 24 (21) | passes |
| S5b steel angle, none | 2 + angle | 0.07 | 0.07 | 3.02e9 | 3 % | 993 g + screws | 24 (21) | passes |
| S6a solid, smooth | – | – | – | – | – | – | – | **not makeable today** (see below) |
| S6b solid, slot on bottom | 2 × 270 lying | 1.32 | 1.16 | 1.73e8 | 4 % | 501 g + splice | 3 (0) | passes |
| S6c lattice, smooth sides | – | – | – | – | – | – | – | **fails print rules lying flat** (pocket ceilings bridge 23 mm) |

`starter-voron-0.2` (120 mm machine): the same strategies need more pieces (S1: 5 × 108 mm; S2: 4 lying); sags
grow a little from the extra joints (S1 2.52 mm, S4-full 0.95, S5a-full 0.52). Everything that passed still passes.

**petg, shelf beam**: petg is about 40 % less stiff. S1, S1z, S3 and S4-none **fail the 2.7 mm limit** (S1 3.30 mm
rigid, 3.74 knob); S2 fails only with knob joints (2.98); S4-full (1.35), S5a both bounds, S5b, S6b (2.19) and S0
pass. Stresses stay far below strength in every case.

### Results: long beam, 1200 mm, pla, `dustin`

Limit 6.0 mm. Pieces: now CORE One (5 standing / 4 lying), after sign-offs Prusa XL (4 / 3), once built SV08 (4 / 3).

| strategy | sag, knob | sag, rigid | result |
|---|---|---|---|
| S0 aluminium | 1.96 | 1.96 | passes |
| S1 | 54.3 | 48.3 | fails (8 × the limit) |
| S2 | 42.5 | 38.5 | fails |
| S3 | 54.3 | 48.3 | fails; **and the M6 rod is overstressed** (the needed squeeze is 5.4 kN) |
| S4 full / none | 17.8 / 47.0 | 13.2 / 42.3 | fails |
| S5a full / none | 11.4 / 37.9 | 10.4 / 35.4 | fails |
| S5b full / none | 1.37 / 1.63 | 1.35 / 1.62 | **passes** |
| S6b | 31.3 | 28.3 | fails |

The sag grows with the fourth power of the span: 1200 / 540 = 2.22, and 2.22⁴ = 24.4, so a beam that sags 2 mm at
540 mm sags about 48 mm at 1200 mm. On the Voron 0.2, S1z cannot be placed at all at 1200 mm (no split keeps
120 mm pieces out of a 240 mm middle zone) and is recorded as not makeable. In petg at 1200 on the Voron, the S4
strongback on its own would also be overstressed at the beam splice at 600 mm if that splice had no hardware.

### How each strategy works, in plain words

- **S0, bought aluminium.** One solid metal piece, no layers, no joints: 25 times stiffer than the printed beam.
  The yardstick. Limits: it is bought, and the section used here is Polari's drawing of a 30 × 30 profile, not
  the vendor's, so the number is approximate.
- **S1, standing, spliced.** Short pieces stacked end to end. It is strong enough for the shelf (8 % of the
  layer strength) and just stiff enough in pla (1.98–2.25 mm against 2.7). On the CORE One the beam is two
  270 mm pieces, so **the one splice sits exactly in the middle, where the bending is greatest**. The splice's
  hardware (core stud or splice plates) is not designed yet; it must carry the tension at the bottom face, about
  2.7 MPa here. A single core stud on the centreline can only hold the joint shut if it is tightened to at least
  ~1.1 kN (the same law as S3).
- **S1z, splices off mid-span.** Same as S1, one more piece (three of 180 mm), splices at 180 and 360 mm instead of
  270. Slightly more sag from the extra joint, but no joint at the worst place.
- **S2, flat-printable slot, lying flat.** The sibling's new slot (45° undersides on the lips, slots top and bottom
  only) lets the beam print lying down, so its length runs along the printed lines (strong, printed-XY) and pieces
  are limited by the bed diagonal (303 mm on the CORE One) rather than the height. 20–25 % stiffer than S1 and the
  stress is checked against 51 MPa instead of 33. Loses the side slots.
- **S3, tension rod.** A steel rod through the hollow core, nuts at both ends, tightened so the whole beam is
  squeezed lengthwise. Bending would pull the underside; the squeeze cancels that pull, so the layers are never
  pulled apart. For the shelf: 1.1 kN squeeze, an M6 rod at 26 % of its strength while tightening, about
  4.6 N·m on the nut. It also clamps every splice shut, so the pieces need no other splice hardware. **It does not
  make the beam stiffer**: the rod sits on the beam's centreline, where it adds nothing to bending stiffness
  (bonded it would add ~6 %; free in its hole, nothing). The top face carries twice the squeeze (5.5 MPa), which
  cannot be checked because the core holds no compressive strength. Long term, plastic slowly gives way under a
  constant squeeze (creep): the rod would slacken, and there is no creep data to say how fast. At 1200 mm the
  squeeze needed (5.4 kN) overloads an M6 rod, and an M8 does not fit the 6.8 mm core hole.
- **S4, printed strongback underneath (Dustin's idea).** A plain 30 × 12 mm rail printed lying flat, so it is
  strong along its length, screwed under the beam. Fully joined, the pair is a 42 mm deep beam, 3.7 times
  stiffer; the neutral line drops to 4 mm above the beam's underside, so **the weak standing beam is barely in
  tension (0.2 MPa) and the strong rail takes the pull**. Even if the beam's mid-span splice had no hardware at
  all, the rail alone could carry the bending there at 18 % of its strength. The rail's own joints (pieces up to
  303 mm) are staggered: at least 60 mm from any beam splice and none in the middle fifth (rail joints at 180 and
  360 mm against the beam splice at 270). What it needs to work fully: each screw near the ends must carry about
  96 N sideways without the parts slipping (60 mm spacing). That cannot be checked: no catalogue T-nut fits the
  printed slot, and there is no friction value for plastic on plastic. If the parts slip freely the gain falls
  to almost nothing (S4-none: 1.16e8 vs 1.01e8).
- **S5a, aluminium flat bar underneath.** Same idea with a bought 30 × 6 mm aluminium bar: 4.7 times stiffer fully
  joined, the bar carries the tension, one piece bridges every splice. Same screw question as S4.
- **S5b, steel angle underneath.** A 30 × 30 × 3 mm steel angle, one leg against the beam, one hanging down. The
  angle alone is 29 times stiffer than the printed beam, so **the angle is really the beam** and the print is a
  slotted cover on top. It passes everywhere, even 1200 mm, even with no composite action at all, but it is
  heavy (about 990 g at 540 mm).
- **S6, other sections printed flat.** (c) The normal lattice with smooth sides fails: lying down its inner pockets
  have flat ceilings bridging 23 mm. (b) A solid section with one slot on the bottom prints lying on that slot
  (the slot floor is an 8 mm bridge) and is 70 % stiffer than S1, but it is twice the plastic (501 g) and keeps
  only one slot. (a) A fully solid smooth bar **cannot be judged by today's print rules**: the rule set reports
  "thickness: not evaluated" when a section has no thin features at all (an edge case in
  `lattice_print_rules.py`, the sibling's file; reported, not changed). It is recorded as not makeable today.

### What is provisional and why

- **Every printed result is provisional.** All printed-condition moduli and strengths for pla and petg are
  priors with basis `knob`; densities use the unconditioned value. Each result row lists them by name.
- **Not evaluated (named in each row's open checks):** compression on the top face (no compressive strength for
  any printed material); splice hardware (agg-1 not built); fastener slip and the partial-composite value
  between the two S4/S5 bounds (no T-nut row for the printed slot, no slip modulus, no pla-on-pla friction);
  tightening scatter for the S3 rod (no tool stated).
- **Long term (creep): invalid for every printed strategy.** The core holds no creep modulus or creep rupture
  strength for any material, so a shelf that holds its load for months cannot be judged. Printed PLA in particular
  is known to creep at room temperature; this is the largest unknown in the whole study. S3 adds a second creep
  question (loss of squeeze).
- **Knobs (stated, uncited):** 10 kg load; span/200 limit; joint flexible length 30 mm; 45° overhang and 10 mm
  bridge limits for printing flat (no machine row states either); rod M6 class 8.8; strongback 30 × 12; screws
  every 60 mm; stagger 60 mm; bar and angle sizes; aluminium 6063-T6 for S0.
- **Friction priors** (steel on steel 0.57) set the S3 torque; ±30 % is the usual spread.

### The splice model (slice agg-1's core, minimal)

- **Rigid** (upper bound): joints add nothing. Checked: a beam split by rigid splices gives exactly the one-piece
  answer.
- **Knob** (headline): a splice in a beam that carries the load alone is a hinge spring, θ = M / k with
  k = E·I / 30 mm, i.e. the joint bends like an extra 30 mm of beam. In a composite (S4/S5) a beam splice is the
  same law written as "the beam keeps half its stiffness over 30 mm"; a strongback butt joint (no splice plate)
  carries nothing over 30 mm. Deflection by the unit-load method (virtual work).
- **Pinned**: a hinge in a beam resting on two ends is a mechanism; reported as such, never a number.
- A splice strictly inside the middle fifth of the span is flagged. Forbidden zones go through
  `beam_split.split_positions`.

### FEM cross-check

`materialsScience/engines/fem_engine.solve_elasticity_2d` (2-D, plane stress), a solid 300 × 30 mm pla (printed-Z)
cantilever with 100 N at the tip, clamped end fixed in x and y. Beam theory: 142.86 mm bending only, 144.02 mm with
shear (Timoshenko, shear 0.8 % of it). FEM tip deflection: 136.0 mm (refine 20), 141.6 (40), 143.1 (80): −0.6 %
against Timoshenko at the finest mesh, converging from below because linear triangles are too stiff when coarse,
and the fully fixed end edge is a little stiffer than a beam-theory clamp. The shear part is under 1 % for these
proportions, which supports leaving shear out of the beam formulas. **The composite case was not run**: the engine
holds one material per domain, so a two-material section cannot be expressed; the composite is checked by hand
(transformed section) in the selftest.

### What would firm this up (measure or print)

1. **Creep tests** of printed pla and petg, both directions, at shelf-like stress (2–10 MPa) for weeks: the
   long-term line is invalid until this exists.
2. **Three-point bending** of printed 30-4 beams standing and `30-2-flat` lying, to replace the knob moduli and
   strengths (and say what breaks first).
3. **A compressive strength** for printed pla / petg (needed for S3 and every compression-side check).
4. **A T-nut that fits the printed slot** (row missing) and a **slip test** of one screw + T-nut joining two printed
   parts: gives the slip modulus K, which places S4/S5 between their bounds (EN 1995 Annex B γ-method is coded
   in `beam_mechanics.gamma_method` and waits for K).
5. **A splice test**: two pieces joined by the chosen splice, bent, to replace the 30 mm joint knob (agg-1).
6. The design shelf load (D-pfp-3).

### How results are kept

Two new row classes (no existing row fits: `MechDesignCheck` is keyed to Bench designs and free text,
`MechMotionRun` to motion cases, `FormulationCandidateResult` to scored formulations):
`MechBeamStudy` (`<study>@r<rev>`, the duty, all inputs, the comparison) and `MechBeamStrategyResult`
(`<study>@r<rev>:<strategy>[-full|-none]`, one per strategy result). The revision is a hash of every input
(parameters, knobs, every material value and machine limit read). Rerunning the same inputs changes nothing; a
changed input adds a new revision beside the old rows; nothing is deleted. `mech-beam-strategy-compare` reads the
kept rows of a study (latest revision by default) and lists them side by side with plain rankings per single
measure (lightest, stiffest, fewest parts, fewest bought parts, which fail a check). No score or winner.

---

## Part 2: engineering reading (my judgement, not computed)

- **For the 600 mm shelf in pla, the problem is smaller than it sounded.** At 10 kg per beam even the plain
  standing beam (S1) is strong enough (8 % of the layer strength) and just inside the sag limit. The real risks are
  (a) the splice sitting at mid-span on the CORE One and (b) creep over months, which nothing here can judge.
  In petg the plain beam is too floppy.
- **Best printed-only option: S2, the flat-printable slot.** It removes the root cause (the beam is printed along
  its length), gives fewer, longer pieces, and needs no extra parts. It is a modest stiffness gain (~20 %), and it
  gives up the side slots. If side slots are not needed on shelf beams, this is the cleanest answer.
- **Best answer to "remedy the bending weakness": S4, the flat-printed strongback.** If the screws hold (the full
  bound), it is 3–4 times stiffer, the weak standing beam is barely in tension, and the strong rail can even bridge
  a splice with no hardware. Everything is printable. Its weak point is the joint between the two parts: until a
  T-nut fits the printed slot and one slip test is done, it might behave nearer the lower bound, which gains
  almost nothing. That test is cheap and should be done first. Combined with S2 (a flat-printed slotted beam on a
  strongback) would be the natural next strategy to add.
- **S3 (tension rod) is clever but not the shelf answer.** It fixes the layer-peeling and the splices at once,
  but adds no stiffness (stiffness, not strength, is what limits these beams), puts more load on the top face,
  and depends on a squeeze that creep will slowly let go. It does not scale to 1200 mm with an M6 rod.
- **If a long shelf (≈1.2 m) is wanted, a printed beam alone will not do it.** Only the steel angle (S5b) or the
  bought extrusion (S0) meets the limit. The honest design there is "metal carries the load, print gives the
  slots and the look".
- **S5a (aluminium bar)** sits between S4 and S5b: a good middle ground if one bought bar is acceptable.
- I would not pursue S6 beyond S6b as a fallback, and S1z (keeping splices off mid-span) should become the
  default rule for any spliced beam whatever strategy is chosen.
