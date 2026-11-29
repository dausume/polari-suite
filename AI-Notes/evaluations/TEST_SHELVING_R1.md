# Test shelving R1: the splices, the cubby and the 600 × 300 × 800 shelf unit

2026-11-29. This answers "building out the test shelving" (Dustin, 2026-11-28), using the rulings of that day:
10 kg per shelf beam; four-slot posts printed standing; two-slot flat-printable rails (`30-2-flat`) printed lying
flat; splices kept out of the middle fifth of a span; both corner options kept (three-way cube and brackets).

Code: `~/mech-app/framework/modules/mech/custom/` `beam_splice.py`, `furniture_units.py`, `manufacturing_report.py`,
`shelf_checks.py`, with additions to `beam_split.py`, `beam_strategy_study.py` and `parametric_assembly.py`.
Tests: `mech_splice_selftest` (29/29), `mech_cubby_selftest` (27/27), `mech_shelf_selftest` (30/30).
Nothing is committed. Everything printed is PLA. Material values come from the core material model. While this was
being built, another session replaced several PLA priors with cited values, which explains why some numbers here
differ from `BEAM_STRATEGY_STUDY_R1.md`. For example, standing (printed-Z) stiffness is now 2160 MPa instead of 2800.
The tests read the values live, so they stay true as the data changes.

## Update, later on 2026-11-29: one shared plate under the mid rail (Dustin: "yes")

- **What was wrong.** In the middle of each level, the two seam joists end on the mid rail from either side. Each
  end had its own 36 x 61 x 6 mm plate under the rail. The two plates overlapped by 16 mm, and both put their two
  rail screws (and T-nuts) in the same two places. The generator only looked for overlaps on the newer support
  joists, so these joints were written as valid.
- **The honest count before the fix.** With the overlap check now run on every joist, the old default shelf unit
  has **6 invalid joints** in both corner options: 2 seams x 3 levels, one per overlapping pair. Mobility is still 0.
- **The fix.** A new generator parameter is `mid_joist_plate`:
  - `'shared'` puts one 36 x 106 x 6 mm plate under the mid rail and both joists. It reuses the drilled-plate recipe
    and the same screw-into-slot rule, so the screws are the same catalogue M5 screws, T-nuts and nuts. It has the
    rail's two screws once, and two screws per joist at the same places as before.
  - `'separate'` gives back the old assembly, with the same names (`pa-shelf-unit@3517a9d8abbb` three-way,
    `@d43f2455cfe5` bracket) and the same mass. It now also writes the 6 overlap joints, named.
- **`'shared'` is the default**, because it gives 0 invalid joints and mobility 0 (mech-assembly-dof) in both
  options. The new default names are `pa-shelf-unit@6bcd474fcb10` (three-way) and `@a0462b56b33f` (bracket).
- **`support_joists=1` now gets the shared plate too.** It has 0 invalid joints, was 9. With `'separate'` it has
  15: the 9 from before plus the 6 seam ones.
- **What changed in the numbers** (both options, from the selftests):

| | before (separate) | now (shared) |
|---|---|---|
| joint plates | 34 three-way / 42 bracket | 28 / 36 (6 of them shared) |
| part instances incl. splice hardware | 1012 (396 printed, 616 bought) / 1284 (508, 776) | **970 (378, 592) / 1242 (490, 752)** |
| fastener instances | 792 / 960 | 756 / 924: 36 fewer, which is 12 screw positions, each a screw, a printed T-nut and a steel nut |
| assembly mass | 9938.46 g / 10186.06 g | 9906.84 g / 10154.44 g (31.62 g less) |
| invalid joints | 0 as written; 6 when honestly checked | 0 |
| print time at 8 g/h (shelving scenario, three-way) | 51.76 days | 51.60 days (1238.36 h) |
| materials cost, three-way (mech-bom-cost, USD as consumed) | 339.21 (printed 298.05) | 338.26 (printed 297.11). The 12 fewer screws and nuts sit on lines that are already unpriced, so the bought cost (41.15) is unchanged and the grade stays invalid. The whole-spool purchase is 818.00 either way |

- **What did not change**, checked by running:
  - the tile loads: corner tile 13.53 kg, governing tile tile-0-10 12.99 kg, 77.94 kg per level;
  - the shelf-beam sags and the post checks;
  - the shelf space's Gridfinity layout (530 x 300, 12 x 7 cells, 47 height units).
  The tile check does not read the plates; they sit under the rails, not under the tiles. The shared plate covers
  the same plan area as the two old plates together, so the shelf interiors stay the same (inferred from the geometry
  and confirmed for space 0).

---

## 1. Joining beam pieces (splices)

A beam longer than the printer can make is printed in pieces. A *splice* joins two pieces end to end. Until now a
splice was a guess: "the joint bends like an extra 30 mm of beam". There are now two real joints, each a part with
stated geometry and its own stiffness and strength formulas.

**Core stud.** A short piece of M8 threaded rod (24 mm long) is screwed 12 mm into the tapped hole in the centre of
each piece, so the two pieces are pulled together.
- M8 is the thread the 30 mm profile's 6.8 mm core hole is tapped for. The tension rod in the beam study is a
  different case: it passes through the hole with clearance, so there the largest size is M6.
- The stud sits on the beam's centre line, where bending causes no stretch. So it does **not** make the beam stiffer.
- What it does is hold the joint shut. When a load bends the beam, the joint tries to open at the bottom. The top
  edges press together, and the stud, 15 mm below that edge, holds the bottom shut.
- Its joint stiffness comes from the steel stretching: k = E·A·z²/L. This is an **upper bound**. The give of the
  plastic thread around the stud is unknown and would make the joint softer.

**Splice plate.** A 27 × 76 × 6 mm plate (printed flat, or a bought metal strip) covers the joint on the bottom face.
It is held by two M5 screws on each side into T-nuts in the slot.
- The bending is carried as a pair of forces: the plate is pulled and the top edges of the pieces press together.
  The plate force is F = M/d, with d = 33 mm.
- Each screw takes half of F as a sideways (shear) load.
- **It only works on the flat-printable slot**, which has a matching printed sloped T-nut. No T-nut in the catalogue
  fits the standard printed slot, so a plate on a standard `30-4` beam is refused, and the reason is given.
- Stiffness: how far a screw slips under load (its "slip modulus") is not known for plastic parts. Only the no-slip
  upper bound is computed; the real joint will be softer.

**Where splices may go.**
- Not in the middle fifth of a span. A splice there is refused unless a reason is stated; an override is recorded.
- Parallel rails that carry the same shelf have their splices staggered 60 mm apart. When that cannot be done, it is
  dropped and the result says so. On the shelf it was dropped for the back rail at each level, so the back rail's
  splices sit 18 mm from the front rail's.
- Beam splitting (`mech-beam-split`) applies these rules when a splice type is given. Each splice joint row then
  records its type and parts, and the plates, screws and nuts are listed as members of the assembled beam.

**FEM comparison: not run.** The FEM engine can only model one rectangle (with at most one round hole) in one
material. A plated joint is two pieces with a cut between them plus a plate, joined only at the screws, so the engine
cannot represent it. To do this check, the engine would need a polygon shape and point ties or contact.

**Check by hand (in the test).**

| case | result |
|---|---|
| 540 mm flat rail, 10 kg | one plate at L/3 adds 0.104 mm of sag on top of 2.279 mm (stiffness 1.0 × 10⁷ N·mm/rad, no-slip bound) |
| same, core stud | stud 1.4 × 10⁸; the old guess was 2.9 × 10⁶ |

## 2. The cubby (240 × 200 × 250 mm)

This size makes every part fit the Prusa CORE One (250 × 220 × 270 mm), the machine Dustin can use today.

### Does the ruled construction assemble?

**No, not as stated, in either corner option.** I found the smallest change that fixes each one.

**Three-way cube.** Each cube has a small key on every face that should slide into the beam's slot. The keys sit in
a rotating pattern, and that pattern means the key on a rail always points along the rail's side. A `30-2-flat` rail
has open slots only on top and bottom; its sides are closed. So at 8 of the 16 rail ends the key hits the closed
side and the rail cannot sit flat against the cube. The bottom and top panels have no slot to sit in either. That
gives 18 joints that do not work, all listed by name.
- Turning the rails a quarter turn fixes the first four corners, but not the other four: the cube is "handed", and
  those corners are mirror images of the first.
- **Fix:** turn the x-rails a quarter turn (their open slots then face sideways) **and** print the mirror image of the
  cube for four of the corners. Result: 0 failed joints, the frame cannot move (mobility 0), and 24 M8 screws.
- The mirror cube has not had its own CAD check. A mirror image keeps every distance, so it should pass.
- A cube with a new key layout would let the rails keep their slots up and down. That would be a new design; it is
  named but not built.

**Brackets.** Each bracket screws into both the rail and the post. On the standard four-slot post there is no T-nut
that fits, so 32 post screws and 12 panel screws do not work.
- **Fix:** posts in the same four-slot layout, but with the sloped slot edges of the flat-printable profile (new
  profile `30-4-sloped`). They are still printed standing, and they take the printed sloped T-nut.
- Brackets go under the rails, so the bottom rails sit 50 mm off the floor.
- Result: 0 failed joints, mobility 0, 84 screw points (each a screw, a printed T-nut and a steel M5 nut).

### Parts list, after the fixes

| | three-way cube | brackets |
|---|---|---|
| posts | 4 × 190 mm `30-4`, standing | 4 × 250 mm `30-4-sloped`, standing |
| rails | 4 × 180 + 4 × 140 mm `30-2-flat`, lying flat | same |
| corners | 4 cubes + 4 mirror cubes | 16 brackets |
| panels (4 mm) | bottom, top 180 × 150; back 190 × 190; sides 150 × 200. All held in slots, no screws | bottom 180 × 200, top 240 × 200, sides 200 × 200, back 240 × 200. All screwed |
| hardware | 24 M8×12 screws | 84 M5×12 screws, 84 printed T-nuts, 84 M5 thin nuts |
| printed mass | 2024 g | 2612 g |

Screw and nut weights are not in the catalogue; the report names them as missing.

### Which machine makes it

- **Dustin today (CORE One):** every printed part is one piece. Rails print flat; posts print standing.
- **After his sign-offs, or once his machines are built:** the same (the CORE One still comes out best).
- **`starter-voron-0.2` (120 mm cube):** rails and the cube-option posts are 2 pieces each; the bracket-option posts
  are 3. The Voron machine record has no material list, so every verdict is "undetermined". Panels bigger than the
  bed have no design for joining them, and the report says so.
- Lying-flat printing is checked with an assumed 45° overhang and 10 mm bridge, because no machine record states
  either. These are marked as assumptions.

## 3. The shelf unit (600 × 300 × 800 mm, three levels)

### Layout

- **Levels:** bottom, middle and top, giving two shelf spaces about 340 mm tall.
- **Middle level:** a three-way cube cannot sit partway up a post (a post continuing upward would need a fourth
  face). So the middle level hangs on brackets in both options, and the posts are `30-4-sloped` in both.
- **Shelf surface:** 6 tiles per level for the CORE One bed, each about 177 × 150 mm. Every tile edge sits on a beam:
  the front and back rails, a middle rail, two end joists, and two seam joists (short cross beams under the tile
  joints).
  - Tiles are screwed to the end joists. At the seams, one screw with a large washer clamps both tiles.
  - The joists are fixed to the rails with printed joint plates or brackets.
  - On the XL or SV08 there would be 2 tiles per level; on the Voron 0.2, 15.

### Pieces

| | pieces |
|---|---|
| posts | 3 standing pieces each (740 mm with cubes, 800 mm with brackets), joined by core studs |
| 540 mm shelf rails | 3 pieces, e.g. 180 / 180 / 180 or 162 / 198 / 180 |
| 480 mm middle rails | 2 pieces, 192 / 288 |

No splice is in the middle fifth of its span. The rails use plates where their bottom face has a slot, and studs on
the turned rails at the cube levels.

### Totals

| | cube option | bracket option |
|---|---|---|
| parts | 1012 (396 printed, 616 bought); now 970 (378, 592) with the shared mid plate | 1284 (508 printed, 776 bought); now 1242 (490, 752) |
| known mass | 10.2 kg | 10.5 kg |
| failed joints | 0 | 0 |

Both frames are rigid (mobility 0).

### Machine

- **Dustin today:** every printed part can be made on the CORE One.
- **Voron 0.2:** a post would need 7 pieces. The beams were split for the CORE One, and the report says so.

### Strength under 10 kg per shelf beam (plus the beam's own weight and its share of the tiles)

**Sag at mid-span:**

| beam | splices | sag | limit (span/200) |
|---|---|---|---|
| 540 mm rails | plates | 2.50 mm | 2.70 mm |
| 540 mm rails, turned (cube levels) | studs | 2.07 mm | 2.70 mm |
| 480 mm middle rail | plates | 1.76 mm | 2.40 mm |

- All pass, but the plated 540 mm rail passes by only 0.2 mm, and that uses the no-slip upper bound for the plates.
  **If the plates slip, this rail may sag past the limit.**
- The bending stress is about 2.7 MPa, far below the strength. Compression is now checked too, because the core has
  cited PLA compressive strengths.

**Posts:** each carries about 245 N.
- Buckling load is 1490 N (cube option) or 1570 N (brackets). This assumes the frame can sway (nothing braces it
  sideways) and stands on the floor without being fixed (effective length factor 2.0).
- If the frame were braced, the buckling load would be four times higher.
- A post splice in compression is the two piece ends pressing on each other.

**Joint loads:**
- The frame's load paths are redundant (more supports than needed to stand), so the reactions analysis gives no
  numbers for it. That is what it should do.
- Instead, each rail is assumed to pass half its load to each end. This is an assumption, not a solved result.
- On the bracket, cube and tile screw joints the fastening checks come out **invalid**. Each names its missing input:
  thread friction and slip data for printed plastic, and no tightening tool stated.

**Long-term sag (creep): invalid for every printed member.** The core has no creep data. PLA is known to creep
slowly at room temperature, so a loaded shelf may sag more over weeks. This is the largest unknown.

## 4. What is provisional, and why

- **Every printed stiffness is from the material model.** Some values are now cited, but not for these exact prints.
- **Both splice stiffnesses are upper bounds.** The plastic thread and the screw slip are unknown.
- **Lying-flat printing uses assumed limits** (45° overhang, 10 mm bridge).
- **Not checked at all:**
  - screw bearing on printed plastic;
  - shear of the T-nut lips;
  - pull-out of a stud from a printed thread;
  - the contact zone where two piece ends press together.
- **The posts' load share and the K = 2.0 buckling factor are stated assumptions.**
- **New designs that have not been printed:** the mirror cube, the `30-4-sloped` posts, the joint plates, the seam
  clamps and the tile layout.

## 5. Physical tests that would firm this up, in order

1. **Slip test.** Two printed parts joined by one M5 screw in a sloped T-nut, pulled sideways while measuring how far
   they slip. This gives the plates' real stiffness and decides whether the 540 mm rail passes.
2. **Test print of the flat slot and the sloped T-nut on the CORE One.** Check the 45° overhangs, the 8 mm bridge,
   the nut fit, and the `30-4-sloped` post printed standing.
3. **Loaded-beam sag.** A spliced 540 mm rail on two supports with 10 kg. Measure the sag on day 1, then weekly for a
   month (creep).
4. **Stud pull-out.** Screw an M8 rod into a printed tapped bore and pull until it fails.
5. **A mirror-cube print**, checking that the keys go into the slots.
