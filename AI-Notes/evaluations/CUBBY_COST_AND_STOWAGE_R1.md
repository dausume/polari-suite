# Cubby cost, stowage and floor load: R1 (2026-11-29, re-based on the 7.6 mm floor)

## Update, later on 2026-11-29 (Dustin: "go with your recommendations", and reusable supports)

Read this first. It changes some numbers further down; where it does, the old figure is marked "was".

- **Print hours are now given.** The device rate is read from a new limit group `rate` (key
  `deposition_rate_g_per_h`). A row with that key in another group still counts, after the `rate` rows. No device rate
  is seeded, so every figure uses Dustin's stated default of 8 g/h and is graded provisional. The option study and the
  hybrid ladder now carry printed hours the same way (for example the 7.6 mm three-way floor panel, 254 g: 31.75 h,
  shown as 1.32 days). The shelving rows store the hours and how they were found.
- **Print time over 24 h is shown in days** (Dustin: "If it is over 24 hours, convert the units to days"). A day here
  means 24 h of continuous printing, not a working day. The stored number is still in hours, so the sums and checks
  do not change. Whole cubbies at 8 g/h: three-way 2145 g = 268.1 h = **11.17 days**; bracket 2772 g = 346.5 h =
  **14.44 days**.
- **The bracket cubby's opening was understated.** Each bracket was treated as a solid 48.75 mm box. It is really an L
  of two 5 mm plates, and an item can pass inside the L. With the brackets modelled as their two legs, the bracket
  cubby's opening is **170 x 127.4 mm** (was 180 x 83.65), and the clear box is 170 x 200 x 127.4 = 4.33 L (was
  3.01 L). The 330 ml can now fits (6 upright). NEMA 17 motors: 24 (was 16). The three-way cubby is unchanged.
- **Putting the top brackets above the rails gains nothing.** The new parameter `top_brackets='above'` was built and
  checked: 0 invalid joints. But the posts end at the outer height, so the bracket's post leg above the rail needs the
  same 48.75 mm of post that it used below. The top rails must drop by that much, and the opening is 180 x 83.65,
  lower than the 127.4 mm with the brackets below. mech-assembly-dof also counts mobility 1 for it: the top panel then
  hangs on one screw per post end, and the counter reads each single screw as a pivot. **The default stays `below`**,
  which gives the same assembly as before.
- **Reusable floor supports now exist in the generators** (both the cubby and the shelf unit, one implementation):
  `support_material` (a sheet routes procure), `rib_count` / `rib_width_mm` / `rib_depth_mm` (ribs in the panel recipe,
  so they count in mass, cost and print size), `support_joists` / `support_joist_profile` (real members with plated
  joints), and `four_edge`. The defaults give the assemblies of before. The panel check reads each one back from the
  geometry:

| generated option | check on the generated design | option study predicted | why they differ |
|---|---|---|---|
| three-way, 3 ribs 4 x 10 | 69.08 kg | 69.08 kg | same |
| bracket, 3 ribs 4 x 10 | 66.67 kg | 66.67 kg | same |
| bracket, 1 joist (30-4-sloped) | 151.3 kg | 151.3 kg | same (the panel governs, so the solid-bar and profile joists agree) |
| bracket, 2 joists | not valid | | the joists' end plates hit the y-rail brackets (named invalid joints) |
| three-way, joists | refused | | a 30 mm joist does not fit the 11.2 mm under the floor |
| three-way, four-edge | 69.75 kg, **8 invalid joints** | 71.9 kg | the study took the x span as 170; the generated panel spans 180. The turned y-rails meet the cube keys with a covered face |
| bracket, four-edge | refused | 84.0 kg | needs corner notches round the posts; the panel recipe has no notch feature |
| three-way, aluminium 6061-T6 sheet floor | 844.9 kg | 844.9 kg | same; the floor line routes procure and is unpriced |

- **Scenarios** (shelving module, `shelving-design-for-scenario`), three-way cubby:

| scenario | result | materials (USD, as consumed) | printing at 8 g/h |
|---|---|---|---|
| 20 kg, all printed | met by the default 7.6 mm floor, 28.2 kg | 76.98 | 11.17 days |
| 60 kg, all printed | the floor fails, 3 ribs 4 x 10 meet it: 69.1 kg | 77.61 | 11.28 days |
| 150 kg, all printed | not met. Best found: 3 ribs 4 x 10.2, 70.9 kg. Four-edge is invalid and joists do not fit | 77.62 (best found) | 11.28 days |
| 150 kg, hybrid allowed | met by an aluminium 6061-T6 sheet floor, 844.9 kg | 69.35 + the sheet, unpriced | 9.85 days |


The cubby is 240 x 200 x 250 mm, printed in PLA. **The floor is now 7.6 mm by default** (Dustin: "yes do the 7.6mm
panel"). The new generator parameter `floor_thickness_mm` sets the bottom panel only. Top, back and sides keep
`panel_thickness_mm` = 4. `floor_thickness_mm=4` gives back the earlier assembly exactly, including the same name.
The 4 mm figures are kept below for comparison.

These figures come from running the analyses on the generator's output in the selftests (`mech.mech_bom_cost_selftest`,
`mech.mech_stowage_selftest`, `mech.mech_panel_load_selftest` and `mech.mech_cubby_selftest`, branch
`econ/mech-app-20261126`, not committed). Every dimension comes from the generated member positions, and every
material value comes from the core material model. The results can also be kept as rows by the new `shelving`
module (see SHELVING_MODULE_R1.md).

## 0. The 7.6 mm floor in the generator

- **Three-way:** the p30-s8-flat slot opening is 8 mm. With the capture play of 0.2 mm on each side, the panel can be
  8 - 2 x 0.2 = 7.6 mm, so 7.6 mm fits exactly and is used as asked. A thicker request is cut to 7.6 mm and named in
  `layout.floor`. The panel stays centred in the slot at z 11.2 to 18.8. The well under the 30 mm rail tops is
  now 11.2 mm deep (13 mm with the 4 mm floor).
- **Bracket:** the floor screws now pass through 7.6 mm. The generator's rule picks an ISO 7380-1 length L in
  [t + 7 (slot lip 2 + nut body 5), t + 9 (slot depth)] = [14.6, 16.6], which gives **M5x16**: 8.4 mm past the
  panel, inside the 7 to 9 mm the T-nut needs. The other 80 screws stay M5x12. mech-joint-fastening grades the
  floor joint exactly as it did at 4 mm: invalid, for the inputs it already lacked (friction, property class), and
  nothing new. A thickness with no held length comes out as an invalid joint, which the option study now names.
  For example, 9.6 mm needs [16.6, 18.6], and no held length fits that range.

## 1. Raw material cost (`mech-bom-cost`)

Only raw materials are counted. Energy, machine time, labour, shipping, tax and tooling are left out. Printed mass is
the solid part volume times the PLA density (1.24 g/cm3). That makes it an **upper bound** on the filament a real
print uses. The defaults are solid and no waste. The `infill_fraction` and `waste_fraction` knobs are stated, and
using them grades the result provisional.

Prices used (all observed 2026-11-29):

| item_ref | price | pack | source | estimate? |
|---|---|---|---|---|
| filament-pla | USD 29.99 | 1 kg spool | Prusament PLA Prusa Galaxy Black 1kg, https://www.prusa3d.com/product/prusament-pla-prusa-galaxy-black-1kg/ (list price. The page also showed a 21 % sale price of USD 23.99, which was not used) | no |
| iso7380-1-M8x12 | USD 263.65 | box of 500 (A4 stainless) | https://www.aspenfasteners.com/m8-1-25-x-12mm-iso-7380-1-metric-button-head-hex-socket-cap-screws-a4-stainless-steel/ | **yes**: the pack table was empty, so the price was mapped to the only box option by inference |
| iso7380-1-M5x12 | USD 254.45 | box of 1000 (A4 stainless) | https://www.aspenfasteners.com/m5-0-8-x-12mm-iso-7380-1-metric-button-head-hex-socket-cap-screws-a4-stainless-steel | **yes**, same reason |
| iso7380-1-M5x16 | not looked up | | the new floor screw | **missing** |
| iso4035-M5 | none found | | Fabory needs a login, and Zoro/RS refused the fetch (HTTP 403) | **missing** |

| | three-way, 7.6 mm floor | bracket, 7.6 mm floor | (4 mm floor: three-way / bracket) |
|---|---|---|---|
| printed PLA (solid) | 2144.9 g, 1729.8 cm3 | 2772.1 g, 2235.6 cm3 | 2024.4 g / 2611.8 g |
| printed feedstock (as consumed) | USD 64.33 | USD 83.14 | USD 60.71 / 78.33 |
| bought parts | 24 x M8x12 = USD 12.66 | 80 x M5x12 = USD 20.36; 4 x M5x16 and 84 x ISO 4035 M5 **unpriced** | USD 12.66 / 21.37 |
| **materials cost as consumed** | **USD 76.98** | **USD 103.49 + 2 unpriced lines** | USD 73.37 / 99.70 + nuts |
| purchase cost (whole spools and boxes) | USD 353.62 | USD 344.42 (unpriced lines not included) | same |
| grade | provisional (the screw price is an estimate) | invalid (lines unpriced) | |
| print time (separate account, at the stated 8 g/h default; was "not estimated") | 11.17 days (268.1 h) | 14.44 days (346.5 h) | |

The 7.6 mm floor adds 180 x 150 x 3.6 mm of PLA to the three-way option, 120.5 g or USD 3.61. The bracket option
gains (180 x 200 - 4 holes) x 3.6 mm, 160.3 g or USD 4.81.

**Print time** is a separate account in hours and is never added to the money: time = filament mass / average
deposition rate. No device row, slicer seed or manufacturer page holds a rate. The Prusa high-flow nozzle page says
only "significantly boost ... volumetric flow", with no figure. So the time is a named gap. The lookup order is:

1. measured part time on the device (none recorded yet)
2. a `ManufacturingLimit` with key `deposition_rate_g_per_h` per material
3. a material average (none held)
4. the `rate_g_per_h_json` knob

`LIMIT_GROUPS` has no rate group, and adding one needs a ruling.

## 2. Interior (searched among the generated bodies)

| | three-way | bracket |
|---|---|---|
| entry opening | 180 x 190 mm | **180 x 83.65 mm**: the floor top is now at z 87.6, up to the top-ring brackets (48.75 mm below the top rails). It was 87.25 mm with the 4 mm floor |
| clear box, open to the front (packing uses it) | 180 x 183 x 190 = **6.26 L** (unchanged: the rail tops are the floor of this box) | 180 x 200 x 83.65 = **3.01 L** (3.14 L at 4 mm) |
| floor well | 180 x 140 x **11.2** = 0.28 L (13 mm / 0.33 L at 4 mm) | none (flat floor) |
| above the clear box | recess 180 x 140 x 13 = 0.33 L | 180 x 140 x 78.75 = 1.98 L behind the brackets |
| total empty volume | 6.87 L | 5.00 L |

In the bracket option the top-ring brackets set the usable opening height, now 83.65 mm. Moving them above the rails
would recover about 49 mm.

The shelf unit is not changed by this ruling. Its clear boxes are 540 x 300 x 302 mm and 540 x 300 x 345 mm.

## 3. Floor panel load (`mech-panel-load-check`), 7.6 mm floor

How each floor is held is read from the geometry and joints:

- **Three-way:** captured in the two x-rail slots with 5 mm engagement. Effective span L = 140 + 2 x min(3.8, 2.5)
  = 145 mm.
- **Bracket:** resting on the x-rail tops with a 30 mm bearing. L = 140 + 2 x min(3.8, 15) = 147.6 mm.

Both are one-way strips, simply supported. The section is I = 180 x 7.6^3 / 12 = 6584.6 mm^4. PLA is checked in its
printed-XY condition: E 2300 MPa, tensile strength f_t 39 MPa, compressive strength f_c 26.87 MPa. The safety factor
of 2 and the deflection limit of span/200 are uncited knobs.

| | three-way | bracket | (4 mm floor, both) |
|---|---|---|---|
| allowable uniform load (governs: deflection, L/200) | **28.2 kg** | **27.2 kg** | 4.17 kg |
| by strength alone (bending compression) | 131 kg | 129 kg | 36.5 kg |

The allowable goes up by (7.6/4)^3 x (144/L)^2: 6.77 times for three-way and 6.53 times for bracket. All the usual
gaps still apply:

- **Creep is not rated.** No creep data is held, so these are short-term figures only.
- The corner joints are not checked.
- The slot lip has not been checked as a cantilever.

The FEM cross-check was recorded as before: at the panel depth the FEM is within -0.9 % of beam theory. The engine
cannot model a strip on two line supports.

The shelf unit's tiles stay as they are. As information only, the same check on a shelf tile is recorded by the
shelving selftest.

## 4. Stowage (`mech-stowage-count`), 7.6 mm floor

The item sizes are test inputs. Counts are single-orientation grid packing, so they are lower bounds. "Safe" is the
count capped at the floor allowable.

| item | three-way: fit / mass / floor / safe | bracket: fit / mass / floor / safe | (4 mm floor) |
|---|---|---|---|
| NEMA 17, 42.3 x 42.3 x 72, 350 g | 32 / 11.2 kg / **pass** / **32** | 16 / 5.6 kg / **pass** / **16** | it failed at 4 mm: safe 11 / 11 |
| Arduino Uno, 68.6 x 53.4 x 15, 25 g | 72 / 1.8 kg / pass / 72 | 39 / 0.98 kg / pass / 39 | same |
| 330 ml can, upright, 350 g | 4 / 1.4 kg / pass / 4 | **0** (115 mm is taller than the 83.65 mm opening) | same |
| 1 kg spool, 200 x 200 x 67 | **0** | **0** | same |

At 32 motors (11.2 kg) the three-way floor sags 0.29 mm, plus 0.05 mm from the rails.

## 5. Floor panel options (`mech-panel-option-study`), re-based on 7.6 mm

Deflection governs nearly everything.

**Tier 1, all printed** (PLA; ABS comes within about 3 %):

| three-way option | allowable | panel g | PLA cost | what it needs |
|---|---|---|---|---|
| 7.6 mm, as generated | 28.2 kg | 254 | USD 7.63 | nothing |
| 7.6 mm on four edges | **71.9 kg** | 254 | USD 7.63 | design change: slots on the y-rails' inner faces, which the cube keys block at some corners |
| 7.6 mm + 3 ribs 4 x 10 mm | 69.1 kg | 275 | USD 8.26 | design change: ribs (11.2 mm of room under the floor) |
| 10 mm with a stepped edge | 64.3 kg | 335 | USD 10.04 | design change: the edge rebated to 7.6 mm |
| 7.6 mm + 3 ribs 4 x 6 mm | 42.7 kg | 267 | USD 8.01 | design change |
| 7.6 mm + a 30 x 11.2 joist | 15.6 kg | 254 + joist | USD 9.88 | **worse**: only 11.2 mm of room, so the joist's deflection governs |
| 4 mm (before the ruling) | 4.17 kg | 134 | USD 4.02 | |

| bracket option | allowable | panel g | PLA cost | what it needs |
|---|---|---|---|---|
| 7.6 mm, as generated | 27.2 kg | 339 | USD 10.17 | M5x16 floor screws (already chosen) |
| 7.6 mm + a 30 x 30 joist at mid-span | **151 kg** | 339 + joist | USD 16.20 | design change: the joist fixed to the side rails (30 mm of room) |
| 13.6 mm | 144 kg | 607 | USD 18.21 | design change: no held ISO 7380-1 length fits [20.6, 22.6] |
| 11.6 mm | 91.8 kg | 518 | USD 15.53 | M5x20 |
| 7.6 mm on four edges | 84.0 kg | 339 | USD 10.17 | design change: the panel widened over the side rails, with notches round the posts |
| 7.6 mm + 3 ribs 4 x 10 mm | 66.7 kg | 360 | USD 10.80 | design change |

pa6-gf30 is listed but not ranked, because the core holds no modulus or strength for it.

**Tier 2, bought sheet at 7.6 mm** (no stock-size rows are held):

| sheet | three-way allowable (above the best printed, 71.9 kg) | bracket allowable (above 151 kg) |
|---|---|---|
| steel S235 | 986 kg, slot-lip bearing governs (+914 kg) | 2083 kg, bending (+1932 kg) |
| aluminium 6061-T6 / 6063 | 845 kg (+773 kg) | 815 kg (+664 kg) |
| birch plywood | 123 kg (+51 kg) | 118 kg (-33 kg) |
| acrylic, PMMA, HDPE | no material row held | |

Sheet cost is a named gap, because no sheet prices are held.

**Best all-printed option:**
- Three-way: four-edge support at 71.9 kg, or 3 ribs at 69.1 kg, which needs no new rail geometry.
- Bracket: a 30 x 30 printed joist at mid-span, at 151 kg.

Without any design change, both options stay at the 7.6 mm floor, 27 to 28 kg.

## 6. Hybrid ladder (`mech-panel-hybrid-ladder`), step 0 = the 7.6 mm floor

| step | change | allowable | governs next | printed mass | printed PLA cost | non-printed |
|---|---|---|---|---|---|---|
| 0 | as generated, 7.6 mm PLA | 28.2 / 27.2 kg | the floor panel (deflection) | 2145 / 2772 g | USD 64.33 / 83.14 | none |
| 1 | panel to a 7.6 mm metal sheet (S235 for three-way, stainless 304 for bracket) | 213 kg | **the printed support rails** (S2 lying, deflection) | 1891 / 2433 g | USD 56.70 / 72.96 | 1 sheet, 1611 / 2189 g |
| 2 | rails to S0, bought aluminium extrusion | 986 / 2284 kg | the sheet (three-way: slot-lip bearing; bracket: deflection); stop | 1684 / 2227 g | USD 50.51 / 66.77 | 3 parts, 2060 / 2638 g |

The cost of the non-printed parts is a gap, and so are printed hours. **No knee is named**, because there is no
cost axis without those prices.

The reading: the 7.6 mm printed floor already holds 27 to 28 kg. The first non-printed swap that helps is a metal
sheet, and after it the printed rails govern at 213 kg, far above a cubby's needs.

## 7. Gaps (named, not filled)

- No price for the ISO 4035 M5 nut or the M5x16 screw.
- The screw prices are bulk-box estimates.
- No sheet, extrusion, rod or bar prices.
- No deposition rate, so no print hours.
- No creep data, so there is no long-term floor rating.
- The corner joints are not chained into the load path.
- The slot lip has not been checked as a cantilever.
- The rail duties use the profile's smaller I, and S3 to S5 print the rail standing.
- Stowage counts are lower bounds. The floor load is treated as uniform.
- The panel option and ladder results are now kept as rows by the `shelving` module.
