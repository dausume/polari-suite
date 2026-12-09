# Candidates for generic math definitions (2026-11-28)

Goal: turn the downloaded models into Polari math families. Each family is a
`polari.family-math-definition.v1` under `mech/custom/families/`, following the same pattern as
`source_features.py` and `extrusions.py`:
- a parameter schema with one or a few drivers;
- `build()` emits `MathShapeDefinition` primitive and CSG rows (box, cylinder, polygon prism,
  annular_sector, arc_faced_bar);
- `shape_equations` gives the matrix-equation field rows.

The sizing rule from driver to dimensions is written as equations. The proof checks each
rebuilt size against the converted FreeCAD reference at that size.

Measured with `~/mech-app/tools/shape_probe.py` (FreeCAD). It reports volume, bbox, cross-section
areas at 9 stations per axis, and cylinder centres. Raw output:
`/tmp/claude-1000/-home-dausume/9e088d6e-22b0-466c-ae7c-2cb03890c497/scratchpad/probe.json`.

## A. Same design at several sizes: the formula can be proven now

| family | sizes on hand | law found | proof |
|---|---|---|---|
| **Extrusion drilling jig** (Printables 32532, CC-BY) | 2020×44; 2040×44, ×82, ×95 | width = profile width + 2×4; height 24 is fixed; 4.2 mm holes (M5 tap drill) at slot centres, 10 mm from the profile edge, on a 20 mm module; length = last hole + 14. **V = 346.09·L + 2938.6 − 130.2·n_holes** (2040) | fit on 44 and 82, predicts 95 to **0.000 %** |
| **Spool disc** (spool_v1) | Ø54, 60, 84, all 5 mm thick | **mid-plane section area = 0.7844·D² − 747.2 mm²**: a disc that scales, minus a fixed hub cut-out for the driver | fit on 54 and 84, predicts 60 to **0.00 %** (volume −0.38 %, from the edge chamfer term) |
| **Rod hinge** (hingerod20 / hingerod30) | 2020 (50 long), 3030 (52 long) | the section scales with the profile, P²; length and the 9.5 mm rod bore are set by the rod, not the profile; fastener M5/M6 → M6 | V ratio 2.327 vs P²·L prediction 2.34 (**0.6 %**). Only two points, so the third size is still to be checked |
| **Corner bracket** (corner20 / corner30) | 2020, 3030 (both STEP: see the converter fix below) | body offsets fixed + fastener interface from the screw table; section E | knobs classified; volume rebuild still owed |

## B. Same interface, different body: fix the interface, parameterize the body

| family | models | fixed (proven identical) | parameters |
|---|---|---|---|
| **608 wheel** | skatewheel Ø86.6×23.8, walkerWheel Ø165×35.4 (152 nominal) | 608 seat Ø22×7 each side, Ø20 through — identical in both | D, width, web fill (solid vs spoked); caster deskWheel Ø82.55 (Ø40 bore) as a third, twin-wheel type |
| **Bearing hub** | hub_0 (608), hubM6 (606) | 55 mm footprint, 4 holes on 39 mm | the bearing table sets the seat (22×7 / 17×6) and the thickness (12 / 10). The note says hubM6 also changed chamfers, nut pockets and the label, so it is not a pure scale |
| **Printed ball race** | openSpin (12 × 4.5 mm balls, races 24.7/31.3), turntable (8 × 10 mm balls, plates Ø90–92) | — | ball d, pitch Dp, count N ≤ π·Dp/(k·d); ball centres still need measuring to get Dp |

## C. Variant parameter, not size (one size on hand, so no size proof)

- foot30 / foot30b: horizontal vs vertical mount, the same M8 foot (bore 8.4/8.5, M6 counterbore 6.5/12).
- hinge30 / hingeEnd30: side vs end mount.
- hingeRod / hingeRod_90: angle 0 / 90°, same 60×20×20.

## D. Table-driven, one model: the proof is the standard, not a second model

- NEMA 23 plate and bracket: pilot 38.1 → 39 bore, 47.14 bolt square, M5. NEMA 17 and 34 come from the
  standard table; to prove them, check against motor rows we already have.
- DIN TS35 bracket, end and flat mount: rail 35×7.5 fixed; TS15 would come from the table.
- 76 mm caster bracket: stem 11 → 11.3 bore. Other peg sizes (10, 11, 12 mm stems) come from the caster table.

## Not candidates

Interlock type1/type2, caster vs 64 mm roller bracket, tee joint, handle and pivot beam are different
designs, or come in only one size with no driving standard. SCUTTLE is an assembly.

## Suggested order

Jig, then spool disc (both proven: the build plus native comparison closes them), then the 608 wheel
(the wheel ladder for the shelves), then rod hinge and corner (profile-driven; each needs the
3030/2020 frame), then hub and the table-driven ones.

---

## Converter fix (2026-11-28)

Sixteen models ship `name.STEP` and `name.STL` with the same stem. The STL conversion was
overwriting the STEP-derived FCStd, which is why corner20, the rod hinges, hinge30, tee joint,
handle, hubM6 and others looked "STL-only".

`grabcad_fetch.convert` now writes the mesh copy as `name-stl.FCStd` when a STEP twin exists. All 13
affected models were reconverted, then `feature_scan.json`, `INDEX.md` and `PAIRINGS.md` were rebuilt.
Those models now carry measured hole sizes (for example, corner20 M6 clearance 6.4).

## D. Spool disc: Bezier matrix equations, chamfer correction proven

Scripts are in `~/mech-app/tools/proofs/`:
- `spool_disc_model.py`: knobs and the keyed-bore curve.
- `spool_disc_field.py`: implicit inside-field and volume.
- `spool_bezier.py`: matrix-equation rows run through `matrices.matrix_equation_executor`, with a parity
  check against plain Python.

**One size driver.** R is the outer radius. Every other dimension is a knob that is the same in all
three discs, or is derived from a knob:

| knob | value | what it sets |
|---|---|---|
| T | 5 | thickness |
| t | 3 | **one wall rule used four ways**: hub wall (recess starts at r_b + t), rim wall (recess ends at R − t), floor (recess depth T − t), and the wall under every wire groove (rib radius ρ_g + t) |
| r_b | 16.35 | drive bore radius (fixed by the driver, not by D) |
| r_k, half-angle, ρ_f | 13.35, 20°, 1.5 | 3 drive keys. Each flank is **two tangent radius-1.5 arcs with no straight part**: key height r_b − r_k = 2ρ_f, fillet centres at (r_b + r_k)/2, and the radial flank ray is tangent to both |
| ρ_g, n_g | 1.0, 6 | half-round wire groove whose axis lies on the top face; runs from r_b to R |
| c_o, c_bb, c_bt | 0.6, 0.6, 0.8 | 45° chamfers: rim both faces, bore bottom, bore top |
| recess | 45° flanks | the flanks are measured from the **local** ceiling, so under each rib the recess narrows too. This is what the first model missed |

**Curves as matrices.** Each curve is P(s) = [s³ s² s 1]·M_B·(G·K), with K = [R, T, t, r_b, c_o, c_bb, c_bt, 1].
- Straight edges (chamfers, recess flanks) are cubics with collinear control points.
- Arcs (key fillets, groove, rib) are rational quadratics with weight w = cos(Δ/2), which are exact circles:
  - key fillets: 84.2° arc (w 0.742) and 95.8° arc (w 0.670);
  - groove and rib: 90° arcs (w 0.7071).
- G is a constant matrix, so it shows which control points move with which knob. Changing R moves the
  rim chamfers and the recess's outer flank only. **No curve in this family changes shape with size; the
  curves only change position.**

**Fit against the meshes:**
- plain profile: max deviation 0.028 / 0.036 / 0.045 mm (D = 54 / 60 / 84);
- key fillets: 0.006 mm at all three sizes;
- groove width 1.732 vs 1.731 measured;
- rib widths within 0.06 mm.

**Exact volume (Pappus over the Bezier control points).**
- V_axi(R) = 3π R² + π(T² − t² − 2c_o²) R − 1749.3.
- The −2π c_o² R term is the edge-chamfer correction the D²-only fit was missing.
- Keys, grooves and ribs add 13.17 R + 102.4.
- Total: **V(R) = 9.4248 R² + 61.17 R − 1646.9 mm³**.

| D | model | mesh | error |
|---|---|---|---|
| 54 | 6876.8 | 6866.2 | +0.15 % |
| 60 | 8665.0 | 8657.9 | +0.08 % |
| 84 | 17549.0 | 17513.4 | +0.20 % |

Every slice layer is within 0.4 %. What's left is two things that are not design geometry:
- an engraved rim label (0.35–0.5 mm strokes, 0.5 mm deep, around 80–100°);
- STL faceting on the 84 disc's rim (0.05 mm sag per facet).

These are kept as separate "marking" and "mesh" residuals. Nothing in the model is fitted to the meshes.

## E. Corner bracket 2020 / 3030: body vs fastener interface (from STEP)

Both STEPs have identical topology: 12 cylinders, 18 cones and the same set of fillet and chamfer
faces. So this is one design with knobs. Origin is the cube centre; P is the profile size.

The 3030 file includes the screw as its own solid: an M8×12 button head (Ø13 head, 4.5 tall). The
screw is a separate fastener part from the fastener table, placed on the seat plane along the hole axis.
The bracket carries only the **interface** features, which take their values from that screw.

| feature | 2020 | 3030 | law | knob it points to |
|---|---|---|---|---|
| outer faces | ±10 | ±15 | ±P/2 | profile P |
| key lip into the slot | 2.5 deep, ±3 | 2.5 deep, ±4 | depth fixed; width = slot − 0.2 (6.2 / 8.2 slots) | extrusion slot width |
| edge chamfers | 2.0 / 1.5 / 0.5 | 2.0 / 1.5 / 0.5 | **fixed**: x+z = P − 2 etc.; vertex x+y+z = 3P/2 − 2 | body knobs |
| face panel inset | 1.0 | 1.0 | fixed (planes at P/2 − 1) | body |
| fillets | r 4.0 (45°), lip r 1.5 | r 4.0, r 1.5 | fixed radius; centre at the face offset by r | body |
| engraved label | 0.5 deep | 0.5 deep | fixed (marking, kept separate) | marking |
| **clearance hole** | Ø6.4 | Ø8.4 | d + 0.4 (ISO 273 fine) | screw d |
| **counterbore** | Ø12.8 | Ø14.0 | head Ø + 1.0 (checked on 3030's Ø13 head; the 2020 head isn't modelled) | screw head Ø |
| **seat wall** (seat to face) | 2.4 | 3.0 | thread engagement = L − wall = 9.6 / 9.0 (both L = 12) | screw length, engagement rule |
| hole chamfers (2 holes, both ends) | 0.4 | 0.6 | per-size fastener configuration row, not scaled | screw config |
| counterbore mouth cone | 41.5°, r 7.04 | 45.6°, r 7.83 | **angle changes with size**, so it is defined by two points (Ø at two planes), not an angle | derived |
| **counterbore-meets-counterbore blend** | rolling-ball fillet ρ = 6.0, arc up to 51.4° | ρ = 6.0, arc up to 81.5° | **radius fixed; swept angle derived** from the counterbore radius and seat position | ρ_blend knob |

About the blend: the CAD stores it as a cubic-spine × rational-quadratic B-spline, and its weights
equal cos(Δ/2) exactly. So it is already the same Bezier form as the spool arcs.

Curves that change with size in this family:
- the blend's arc extent;
- the mouth-cone angle.

Both are consequences of the fastener-driven counterbore, not knobs of their own.

Why the volume ratio was 4.33 rather than P³ = 3.375: the chamfers, fillets, inset and label are
fixed sizes, and the fastener cavity grows slower than P (Ø12.8 → 14 while P goes 20 → 30). So the
solid fraction rises with P.

Resolved 2026-11-28 (sections: `corner_sections.png`). The fastener interface is a **per-size configuration**
row (M6 for 2020, M8 for 3030), not a scaled law: clearance, counterbore, seat wall, hole chamfer and the
access bevel are looked up, not derived from P. The bracket has two screw holes (one along X into the
+X extrusion end, one along Y into +Y), each chamfered at both ends with the same value.

The two plane groups that were "open":
- **x + y = -8 / -10: screw-access bevel.** A 45 degree cut on the back vertical edge (the -X/-Y edge,
  opposite the two mating faces). It opens the counterbores so the screws and driver can go in. It
  cuts each back face 12 / 20 mm from the edge. It goes in the per-size configuration row.
- **x - z = 6 / 10.5 (and its mirror): inner wall of the raised chevron pad.** The top and bottom faces
  are inset 1 mm except for a chevron-shaped pad and a small corner pad, which stand 1 mm proud with 45
  degree walls. This plane is the chevron's inner wall, at x = -3.5 / -4.0 at mid-height. The outer
  wall follows P. The inner wall is also a per-size value.

## E2. Corner cube family in code (2026-11-28)

Code is in `framework/modules/mech/custom/families/`:
- `corner_cube.py`: family `tslot-corner-cube`. Each configuration row emits MathShape CSG rows plus Matrix
  equation rows. The screw is a separate fastener feature, placed on the seat plane.
- `corner_cube_selftest.py`: Matrix/MathShapes parity, size rules and refusals.
- `corner_cube_native_selftest.py`: FreeCAD comparison with the STEPs.

Generated STEP files and the native report are in `incoming/corner-generated/`.

**Source rows** (measured from the STEPs):

| | 2020 | 3030 |
|---|---|---|
| screw | M6 | M8 |
| clearance | 6.4 | 8.4 |
| counterbore | 12.8 | 14.0 |
| seat wall | 2.4 | 3.0 |
| hole chamfer | 0.4 | 0.6 |
| mouth flare (Ø, depth) | 7.04, 0.73 | 7.83, 0.82 |
| bevel x+y | 8 | 10 |
| pad gap | 4.0 | 4.5 |
| pad diagonal | -2.65 | -2.36 |
| pad corner | 8.66 | 10.37 |
| groin blend radius | 3.75 (volume-matched effective) | 6.0 (rolling-ball fit, rms 0.02-0.04 mm) |

**Groin blend.** This is the rolling ball where the two counterbores meet. Its centre runs on the spine
(u, u, z) with u^2 + z^2 = (rc + rho)^2. Its contact curves lie exactly on the planes y = k x and x = k y,
with k = rc / (rc + rho). In the CSG it is a chain of spheres along that spine, inside that wedge. On the
3030 it removes 65.5 mm^3 against 62.9 in the reference.

**Native rebuild vs STEP:**
- 2020: +0.53 %
- 3030: +0.27 %

What's left is omitted on purpose and measured piece by piece:
- bevel-side blends: 14.6 / 35.2 mm^3;
- the engraved label: 2.4 / 7.0;
- chamfer-corner patches.

**Derived rows.** Vendor families are listed in `EXTRUSION_FASTENER_TABLES.md`. Slot width and end tap
are separate facts, not functions of the size:
- 1515 HFS3 (M3);
- 2020 HFS5 (M5);
- 4040 item-8 (M8), 4040 HFS8 (M12);
- 4545 HFS8 (M12);
- 5050 HFS6 (M8), 5050 HFS8 (M12).

The rules:
- body knobs are linear in P through the two sources;
- clearance is ISO 273 fine;
- counterbore is the ISO 7380 button-head dk max + 1.0;
- hole chamfer is 0.1 d - 0.2;
- screw length is the shortest standard length giving at least 1 d of engagement;
- the bevel is capped at 2 rc - 0.5. Past 2 rc it leaves a fin, which the 1515 hit.

Every derived row builds as one valid solid. There is no reference to compare them against: no
licence-clean cube corner exists in 3 or more sizes.

Findings to check against the hardware:
- The 3030 source counterbore, Ø14.0, has no clearance over an ISO M8 button head (dk max 14.0).
- Misumi taps 2020 ends M5, not M6.
