# Screw threads and screw-driven gantries: survey (arc proposal `mst`)

Research pass, 2026-12-10. This is a survey only. No code, rows or other files were changed.

Labels: **[D]** data from a cited measurement or paper. **[V]** value stated by a cited handbook, standard, project
page or vendor. **[I]** my inference or derivation. Every basis item is in table B. Anything that fails the source
licence rule is in table X.

## 0. Summary

- **The OSE "general machine" is the Multimachine.** OSE's own wiki pages do not document a working thread-cutting
  machine. The Multimachine's threading device (a "thread follower") comes from a 2011 PDF credited to Pat Delany,
  not "Pat McCormick". That PDF is **not openly licensed** (X1).
- **A public-domain basis for lathe thread cutting exists.** F. D. Jones, *Turning and Boring* (1914) covers change
  gears, including the 127-tooth gear for metric threads on an inch lead screw (B7).
- **Open thread-making designs are scarce.** None found for thread rolling or whirling. The electronic leadscrew is
  open (Clough42 MIT, NanoELS MIT). For geometry, BOSL2 (BSD-2), threads-scad (CC0) and FreeCAD Fasteners (LGPL-2.1,
  already vendored) generate trapezoidal, Acme and ball-screw shapes.
- **Thread geometry has a US-government basis.** NBS Handbook H28 and FED-STD-H28 sections (B17-B21) cover Unified,
  metric M and Acme profiles. ISO and ASME texts were not read; they are paywalled.
- **Gantry screw physics can be built from open or derivable sources.** Covered: Euler-Bernoulli beam and Euler
  column theory, Lundberg-Palmgren life (NASA TP), and power-screw torque and efficiency (Wikipedia, CC BY-SA).
  **Gaps:** PV limits for polymer nuts, preload magnitudes, ball-screw load ratings, and lead accuracy grades.
- **Expired patents verified (Google Patents status):** the two 1898 ball-screw patents, a ball-nut return tube, the
  Kerk spring split anti-backlash nut, three thread-whirling patents and two thread-rolling-die patents (table Q5).
- **Ball screws (Q7):** the basic recirculating ball screw is prior art from 1898 (US 601,451; US 610,044).
  Verified expired patents cover every return path (tube, insert, through-screw, deflector, end cap) and preload
  method except oversize balls. No open design makes a metal ball nut. ISO 3408 data has no public route; it enters
  only as our own measurements or part-scoped certificates.
- **Recommendation:** make threads and power screws their own module, `mech_screw`. Fasteners and the gantry axis
  would reference it.

## B. Basis register (all checked 2026-12-10)

| # | Item | Basis type | Citation |
|---|---|---|---|
| B1 | OSE Open Source Lathe page | CC BY-SA 4.0 (footer read) | https://wiki.opensourceecology.org/wiki/Lathe (last edited 2025-11-24) |
| B2 | OSE Universal Rotor | CC BY-SA 4.0 (footer); infobox also lists GPLv3 | https://wiki.opensourceecology.org/wiki/Universal_Rotor (2021-04-05) |
| B3 | OSE Universal Axis | CC BY-SA 4.0 (footer) | https://wiki.opensourceecology.org/wiki/Universal_Axis (2026-05-04) |
| B4 | OSE CNC Multimachine Specification | CC BY-SA 4.0 (footer) | https://wiki.opensourceecology.org/wiki/CNC_Multimachine_Specification (2012-02-20) |
| B5 | OSE Making Bolts | CC BY-SA 4.0 (footer) | https://wiki.opensourceecology.org/wiki/Making_Bolts (2018-03-13) |
| B6 | OSE Multimachine & Flex Fab | CC BY-SA 4.0 (footer) | https://wiki.opensourceecology.org/wiki/Multimachine_&_Flex_Fab (2011-09-20) |
| B7 | F. D. Jones, *Turning and Boring*, Industrial Press, ©1914 | Public domain in the USA (Gutenberg statement) | https://www.gutenberg.org/ebooks/34030 (text: /cache/epub/34030/pg34030.txt) |
| B8 | Clough42 electronic leadscrew (firmware) | MIT (LICENSE read, ©2019 James Clough) | https://github.com/clough42/electronic-leadscrew |
| B9 | NanoELS electronic lead screw | MIT (LICENSE read) | https://github.com/kachurovskiy/nanoels |
| B10 | PrintNC CNC | CC BY 4.0 (LICENSE.md + README read) | https://github.com/threedesigns/printNC |
| B11 | Voron 2 / Voron Trident / Voron Cascade | GPL-3.0 (V2: API licence field; Trident: LICENSE file read; Cascade: LICENSE read in CNC_REFERENCE_BUILDS.md) | https://github.com/VoronDesign/Voron-2, …/Voron-Trident, …/Voron-Cascade |
| B12 | Milo v1.5 | GPL-3.0 (LICENSE read earlier, CNC_REFERENCE_BUILDS.md) | https://github.com/MillenniumMachines/Milo-v1.5 |
| B13 | BOSL2 `threading.scad` | BSD-2-Clause (LICENSE read) | https://github.com/BelfrySCAD/BOSL2 |
| B14 | threads-scad | CC0 1.0 (LICENSE.txt + file header read) | https://github.com/rcolyer/threads-scad |
| B15 | FreeCAD Fasteners WB (incl. `din103def.csv`, `FSmakeTrapezoidRod.py`) | LGPL-2.1 (LICENSE read; vendored at fddd07a in mech) | https://github.com/shaise/FreeCAD_FastenersWB |
| B16 | Franz and Pearce, open-source grinding machine for compression screws | GPL-3.0 (OSF API licence field) | https://osf.io/ev6ta |
| B17 | FED-STD-H28B (24 Apr 2019) | US government work; "DISTRIBUTION STATEMENT A. Approved for public release" (read) | https://everyspec.com/FED-STD/FED-STD-H28B_56183/ |
| B18 | FED-STD-H28/21B Metric Screw-Threads (28 Nov 1984) | US government work (GSA) | https://everyspec.com/FED-STD/FED-STD-H28_21B_40274/ |
| B19 | FED-STD-H28/12A Acme Threads (20 Sep 1989) | US government work; PDF is an image scan, text not extracted | https://everyspec.com/FED-STD/FED-STD-H28_12A_57148/ |
| B20 | NBS Handbook H28 (1969) Part I | US government work (NBS) | https://nvlpubs.nist.gov/nistpubs/Legacy/hb/nbshandbook28-1969p1.pdf |
| B21 | NBS Handbook H28 (1944), section X Acme | US government work (NBS) | https://nvlpubs.nist.gov/nistpubs/Legacy/hb/nbshandbook28-1944.pdf |
| B22 | Zaretsky, *Rolling Bearing Life Prediction, Theory, and Application*, NASA/TP-2013-215305/REV1 | US government work | https://ntrs.nasa.gov/api/citations/20160013905/downloads/20160013905.pdf |
| B23 | Wikipedia "Leadscrew" | CC BY-SA 4.0. Formulas only; primary: Shigley 7th ed. (2003) pp. 402-403; Bhandari (2007) pp. 207-213; Childs (2018) p. 803 | https://en.wikipedia.org/wiki/Leadscrew |
| B24 | Wikipedia "Ball screw" | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Ball_screw |
| B25 | Wikipedia "Euler-Bernoulli beam theory" (oldid 1385426116); "Euler's critical load" | CC BY-SA 4.0. Primary: Young (1962) in Flügge *Handbook of Engineering Mechanics* pp. 8-9; Euler (1744) *Methodus inveniendi* (public domain, not opened) | https://en.wikipedia.org/wiki/Euler%E2%80%93Bernoulli_beam_theory , https://en.wikipedia.org/wiki/Euler%27s_critical_load |
| B26 | Wikipedia "Trapezoidal thread form" | CC BY-SA 4.0. Primary: Bhandari (2007) pp. 204-205; Machinery's Handbook (1996) p. 1703 | https://en.wikipedia.org/wiki/Trapezoidal_thread_form |
| B27-B35 | Patents in Q5 | Expired; Google Patents status read per patent | URLs in Q5 |
| B36-B45 | Ball-screw patents in Q7 | Expired; Google Patents status read per patent | URLs in Q7 |
| B46 | OSE "Open Source Ball Screw" page | CC BY-SA 4.0 (footer). Concept only: lathe-turned screw rod plus a ball "rider". No files, no recirculation, BOM empty. Last edited 2019-12-16. | https://wiki.opensourceecology.org/wiki/Open_Source_Ball_Screw |

## X. Excluded / unverified

| # | Item | Reason |
|---|---|---|
| X1 | *The Multimachine Open Source Concrete Lathe Project* PDF (2011), credits Pat Delany | Its only grant is: "Anyone is welcome to translate and sell this .pdf in the Developing World." No grant for derivatives, and limited by region. Not an open licence. Use as a pointer to ideas only. The thread-follower idea is also in public-domain lathe practice (B7). https://www.engineeringforchange.org/news/files/multimachine-concrete-lathe-ver-1-10.pdf |
| X2 | V1 Engineering LowRider / MPCNC design files | Not on GitHub (only firmware/docs repos; the docs repo is CC BY-SA 4.0). Design licence not read. CNC_REFERENCE_BUILDS.md already excludes them as non-commercial. |
| X3 | ISO 68-1, 261, 965; ISO 2901-2904; ISO 3408 (all parts); JIS B1192; ASME B1.1, B1.5, B1.13M | Copyrighted and paywalled. Not read. Cite only as the standard a row claims to follow. Values come from B17-B21, B15, B26. |
| X4 | Vendor critical-speed constants (Nook Industries, via B23) and Moritz (2014) metric constants | Vendor catalogue / copyrighted book. Reference only. Used only as a cross-check against the derived values in Q4. |
| X5 | Shigley, Bhandari, Childs textbooks | Copyrighted and not read. The formulas are facts, cited through B23 with the primary named. |
| X6 | NASA Space Mechanisms Handbook (TP-1999-206988) | No public PDF found. A NASA Glenn summary says it is distributed to qualified US-citizen requestors. Not usable. |
| X7 | NASA-CR-192227 (1993 EMA report) | Public domain, but the PDF text came out scrambled. Not relied on. It mentions screw thermal expansion and roller-screw models. Worth a re-read with OCR. |
| X8 | MIL-HDBK-5J (α, E for steels) | Not downloaded (70 MB). Use Polari MSM material rows for α, E, ρ instead. |
| X9 | Jake Read "simple-machine-kit" leadscrew axis (MIT CBA GitLab); Mebus/threadlib; Taig threading attachment | Licence not read. |
| X10 | New Mind, "The Obsessive Engineering of Precision Linear Motion" (YouTube) | The user's prompt. Not watched; URL not found by search. Topics taken: lead-screw dynamics, critical whipping speed. |
| X11 | Polymer-nut PV limits, ball-screw C ratings, preload percentages, lead-accuracy grades | Only vendor catalogues found or known. None is a basis. These are open gaps. |
| X12 | US 4,566,345 (Erikson, Kerk) | Found while searching, but it is a guide-rail tool carrier, not an anti-backlash nut. Not listed. |
| X14 | LoboCNC printed recirculating ball screw and nut (Printables 507713) and linear actuator (Printables 509590; MakerWorld 95077 / 95268) | A search snippet says CC BY-SA and 6 mm airsoft BBs as balls. Printables and MakerWorld return HTTP 403 to automated fetches, and the Printables API call was refused here. **Licence not read: read it by hand.** If confirmed CC BY-SA, it is the best open printed ball nut found. |
| X15 | "Threadless ball screw" (Instructables; Hackaday 2026-04-02) | A smooth rod with angled bearings, not a recirculating ball screw. Licence not read. Hackaday says it is not precise enough for CNC. |
| X16 | Oversize-ball (four-point) preload | No patent found or verified. Vendor pages (Thomson, THK) only. The method is named in B24 [V]. |
| X17 | ISO 3408-1..5 accuracy classes, preload classes, C ratings, ball-size series | Paywalled (X3). Vendor catalogues repeat them; they are not a basis. |
| X13 | USPTO status check for each Q5 patent (D-msj-1) | Not done. Google Patents states the status as an assumption. The filing dates make expiry certain under pre-1995 rules (see Q5). |

## Q1. Open Source Ecology machines that cut or make threads

| Item | What it is | Threads? | Maturity | Cost / scale | Licence |
|---|---|---|---|---|---|
| "Multimachine" wiki URL | Redirects to a general "CNC Machine" milling page | No | n/a | n/a | CC BY-SA 4.0 |
| Multimachine & Flex Fab (B6) | "General purpose metal fabrication tool including lathe, mill, and drill press", engine-block based | Not mentioned | 2011, "assembling and evaluating" | No total | CC BY-SA 4.0 |
| Open Source Lathe (B1) | 12" swing, concrete "Romig type" bed, hollow shaft in two bearing blocks, 20 hp hydraulic motor off LifeTrac | **No lead screw, no threading** | Design and build docs. No test data. Tailstock unresolved. | Total $963.73 [V] | CC BY-SA 4.0 |
| Universal Rotor (B2) | Standard hydraulic/electric rotor. "Lathe chuck + 2" Universal Axis + Universal Controller = CNC lathe". | No | Prototyping; dev table all 0% | n/a | CC BY-SA 4.0 (+GPLv3 in infobox) |
| Universal Axis (B3) | GT2 belt axis on rods, 8 mm / 1" / 2" sizes; "screws can be used for higher force" | No | 8 mm and 1" built (printers, torch tables); 2" planned | n/a | CC BY-SA 4.0 |
| CNC Multimachine Spec (B4) | Mill/lathe spec: "ball lead screw" drive, ½ thou with zero backlash, 1000 lb forces [V] | Not mentioned | Spec only (2012) | n/a | CC BY-SA 4.0 |
| Making Bolts (B5) | By hand: hex stock on a lathe plus tap and die; or threaded rod plug-welded into a nut | Tap and die only | Notes (2018) | n/a | CC BY-SA 4.0 |
| Multimachine concrete lathe PDF (X1) | Non-rotating all-thread "lead screw". A "thread follower" (sample rod in a chain-driven chuck at spindle speed, wooden clamp block) pulls the carriage. Change gears "could replace" it. | Yes, copy-threading | Built by the community, 2011 | "almost free" | **Not open (X1)** |

Findings:
- No OSE machine today has documented, open, working screw-cutting. The idea lives in the excluded PDF (X1).
- **Public-domain substitute (B7):** Jones (1914) describes the change-gear train from spindle to lead screw.
  Example: 7 TPI uses a 48-tooth stud gear and an 84-tooth lead-screw gear on one example lathe [V]. Metric leads on an
  inch lead screw use ratio = screw constant ÷ (25.4 / lead), so a 127-tooth gear is always in the train [V].
  These rules give the hand-lathe route rows in Q6.

## Q2. Other open thread-making and screw-driven designs

| Design | What it does for threads/screws | Screw used | Licence |
|---|---|---|---|
| Clough42 electronic leadscrew (B8) | Encoder on spindle; stepper drives the lathe lead screw. Replaces change gears for feeds and threads. | Lathe's own lead screw | MIT (firmware). Hardware files not checked. |
| NanoELS (B9) | Same function, standalone | Lathe's own | MIT |
| Franz & Pearce grinder (B16) | Lathe-based machine that grinds compression (extruder) screws, i.e. makes a screw-like part | n/a | GPL-3.0 |
| BOSL2 `threading.scad` (B13) | Generates threaded rod/nut, trapezoidal, Acme, buttress, square, NPT and `ball_screw_rod` geometry for printing | n/a | BSD-2 |
| threads-scad (B14) | Printable threads in OpenSCAD | n/a | CC0 |
| FreeCAD Fasteners WB (B15) | Screws, nuts, threaded rod, DIN 103 trapezoidal rod. `din103def.csv` lists diameter and pitches (e.g. Tr8 → 1.5; Tr10 → 2, 1.5) [V]. | n/a | LGPL-2.1 (vendored at fddd07a; DIN 103 was added upstream in a 2026 release, so check whether fddd07a has it) |
| Voron Cascade (B11) | CNC; uses a 1204 ball screw (manual and STL names: "1204_screw_clamp", "ballscrew_1204_maint_tool") [V] | Ball screw 12 mm / 4 mm lead [I from "1204" naming] | GPL-3.0 |
| Voron Trident / Voron 2 (B11) | 3D printers. Trident has three Z lead screws. Not read from files here (gap). | Not confirmed | GPL-3.0 |
| Milo v1.5 (B12) | Desktop CNC mill. Ships a printed "Anti Backlash Nut" STL for each of X, Y, Z. | Screw type not confirmed from files (gap) | GPL-3.0 |
| PrintNC (B10) | Steel-tube CNC router | Not stated in README (gap) | CC BY 4.0 |
| Thread rolling or thread whirling attachments | **None found** with an open licence | — | gap |

Existing Polari assets to build on, not duplicate:
- `mech/custom/threads/metric_basic.py` holds the M2/M3 60° basic-profile geometry.
- `catalog_import.py` holds the hand-entered `leadscrew-tr8` family.
- NopSCADlib `leadnuts.scad` provides LSN8x2, LSN8x8 and SFU1610.
- `mech_drivetrain.py` holds the equation rows `eq-mech-lead-angle-tangent`, `eq-mech-thread-flank-friction`,
  `eq-mech-leadscrew-efficiency` and `eq-mech-leadscrew-backdrive-margin`.

## Q3. Thread geometry standards and public sources

| Standard | Public text? | What we can cite openly |
|---|---|---|
| ISO 68-1 / 261 / 965 metric | No (X3) | FED-STD-H28/21B (B18) adopts ANSI B1.13M (M profile = ISO basic profile). It gives d₂ = d − 0.649519P [V]. |
| ASME B1.1 Unified | No | NBS H28 1969 Part I (B20): H = 0.866025p; basic depth 5H/8 = 0.54127p; d₂ = D − 0.64952p (= 0.75H) [V] |
| ASME B1.5 Acme | No | NBS H28 1944 §X (B21): included angle 29°; basic depth h = 0.5p; basic flat F = 0.3707p; basic pitch diameter = major − p/2 [V]. FED-STD-H28/12A (B19) is the current federal section; its scan was not OCR'd (gap). |
| ISO 2901-2904 trapezoidal (Tr) | No | 30° angle (B26) [V]. Crest clearance a_c: 0.15 mm (Tr8×1.5), 0.25 mm (Ø10-28), 0.5 mm (Ø32-300) (B26 table) [V]. Diameter/pitch series from DIN 103 table (B15) [V]. Basic depth 0.5P and d₂ = d − 0.5P are [I]: the Acme relations applied to 30°, **not verified**. |
| Multi-start leads (e.g. "Tr8x8") | No | Lead = starts × pitch [I]. Tr8x8 = P2, 4 starts. ISO 2903 designation not read. |
| ISO 3408 / JIS B1192 ball screws | No | No open profile or tolerance text. Geometry only: BOSL2 `ball_screw_rod` (B13), NopSCADlib SFU1610 tuple (vendored). Gap. |
| FED-STD-H28 overall | **Yes:** H28B (2019) is Distribution A (B17). It lists sections /1-/23 and names the ASME standards it relies on. | Index of sections. Many sections defer to ASME texts. |

Basic profile formulas (60° Unified/metric) [V from B20, B18]:
- H = (√3/2)·P = 0.866025P.
- External basic depth = 5H/8 = 0.54127P.
- d₂ = d − 0.649519P.
- d₁ (basic minor) = d − 1.082532P [I] (= d − 2·5H/8).
- This matches `metric_basic.py`.

Caution [I]: US-government works are public domain. Some FED-STD sections may still reprint ASME tables "by
permission", and those tables keep ASME copyright. Check each table for a notice before copying whole tables. Single
formulas and values are facts and are safe to use.

## Q4. Screw-drive physics for a gantry axis

Symbols: F axial load, l lead, d_m mean (pitch) diameter, d_r root diameter, λ lead angle, α thread half-angle,
μ thread friction, L unsupported length, n speed. E, ρ, α_T come from MSM material rows, not this note.

| Topic | Relation | Basis |
|---|---|---|
| Lead angle | tan λ = l / (π d_m) | [I] (unwrapped-helix geometry, B23) |
| Torque ↔ force (any screw) | T = F·l / (2π η); back-drive force F = 2π η' T / l | [V] B24 |
| Raise / lower torque, square thread | T = (F d_m/2)·tan(φ ± λ), with tan φ = μ | [V] B23 (Shigley p. 402) |
| Same with thread angle | T_raise = (F d_m/2)(μ sec α + tan λ)/(1 − μ sec α tan λ) | [V] B23 (Shigley p. 403) |
| Lead-screw efficiency | η = (cos α − μ tan λ)/(cos α + μ cot λ). The Polari form tan λ / tan(λ + φ'), μ' = μ/cos α, is the usual approximation. | [V] B23 (Childs p. 803) |
| Back-driving | Self-locking when μ' > tan λ. Not absolute: vibration lowers effective friction, so a vertical axis needs a brake if holding matters. | [V] B23 |
| Collar / thrust friction | T_c = F μ_c d_c / 2. Negligible with a thrust bearing. | [V] B23 |
| Ball-screw efficiency | Same form with rolling μ. Typical ~90% vs 20-25% for an equal Acme screw [V] B24. Reverse efficiency η' = (1 − μ'/tan λ)/(1 + μ' tan λ) [I] (from lowering torque). | [V]/[I] |
| Critical (whirl) speed | ω₁ = (β₁L)²·√(EI/(μ_l L⁴)) with μ_l = ρA [V] B25. Solid root section: I/A = d_r²/16, so n₁ [rev/s] = (β₁L)²/(2π) · d_r/(4L²) · √(E/ρ) [I]. | B25 + [I] |
| End fixity → β₁L | pinned-pinned π [V] B25; fixed-free 1.8751 (= 0.596864π) [V] B25; fixed-pinned 3.9266 and fixed-fixed 4.7300 [I] (first roots of tan x = tanh x and cos x·cosh x = 1, not read from a source) | mixed |
| Cross-check | (β₁L)² ratios to pinned-pinned are 0.356 / 1 / 1.563 / 2.267 [I]. The vendor constants (X4) give 0.36 / 1 / 1.47 / 2.23. They agree except fixed-pinned (vendor about 6% lower). Run below a margin. B23 quotes "at most 80%" [V, vendor practice]. The margin should be a KNOB. | [I] |
| Column buckling (screw in compression) | P_cr = π²EI/(KL)², I = π d_r⁴/64. K = 1 pinned-pinned [V] B25. K = 2 fixed-free, 0.699 fixed-pinned, 0.5 fixed-fixed are theoretical [I]. Real fixity sits between ideal cases, so it needs a KNOB. | B25 + [I] |
| Nut wear (plain / polymer nut) | Bearing pressure p = F / (π d_m h_e N_e) (h_e engaged depth, N_e engaged turns) [I]. Sliding speed v = π d_m n / cos λ [I]. Check p·v ≤ PV_limit(material, temperature). **PV limits: gap (vendor only, X11).** | [I] |
| Ball-screw L10 life | L10 = (C/P)^p million revolutions. p = 3 for ball (point) contact (Lundberg-Palmgren, eq. 48) [V] B22. ISO 3408-5 applies the same form to ball screws [I] (X3 not read). Hours: L_h = L10·10⁶ / (60 n_rpm). P = mean equivalent load over the duty cycle. **C ratings: gap.** | B22 + [I] |
| Preload and backlash | Methods: oversize balls (poor control, no wear adjustment); double nut by relative rotation or axial offset [V] B24; spring-loaded split nut (US 4,131,031). Preload trades stiffness against efficiency and life (X7 says the same; not relied on). **No open magnitudes: gap.** Backlash as a geometric clearance row. | [V] |
| Thermal growth | ΔL = α_T · L · ΔT [I]. Lead error grows the same way. With fixed-fixed mounting, growth turns into axial force (pretension practice) [I]. | [I] |

The New Mind video (X10) covers lead-screw dynamics and whipping speed. Both rows above have open bases. The video
adds no values.

## Q5. Expired patents (Google Patents status read 2026-12-10; USPTO check pending, X13)

Rule [I]: US patents granted before 8 June 1995 ran 17 years from grant. If still in force on that date, they ran the
greater of 17 years from grant or 20 years from filing. No patent filed before 1990 can be in force in 2026. Patent
term adjustment does not apply before 2000.

| Patent | Title / topic | Filed | Granted | Google status / expiry | Use |
|---|---|---|---|---|---|
| US 601,451 (H. M. Stevenson) | Lifting-jack with ball-bearing thread and ball passageway: early ball screw | 1897-04-21 | 1898-03-29 | Expired, lifetime (1915) | Ball screw with return path |
| US 610,044 (D. Glenn) | Ball-bearing screw-jack: curved thrust flank past ball centre, enclosed ball return in nut | 1897-10-07 | 1898-08-30 | Expired, lifetime (1915) | Gothic/round flank plus internal return |
| US 3,143,896 (G. A. Edwards, GM) | Ball nut return guide: two-part interlocking return tube | 1962-03-20 | 1964-08-11 | Expired, lifetime (1981) | External tube recirculation |
| US 4,131,031 (K. W. and K. W. Erikson, Kerk) | Anti-backlash nut: axially split nut, spacer, helical spring pushing halves onto opposite flanks | 1977-07-19 | 1978-12-26 | Expired, lifetime (1997) | Printed/polymer anti-backlash nut |
| US 3,209,652 (K. Burgsmueller) | Thread whirling method: eccentric tool synchronised to a fast workpiece, combined with lathe work | 1961-03-30 | 1965-10-05 | Expired, lifetime (1982) | Whirling route |
| US 4,016,801 (J. D. Ditson, Ingersoll-Rand) | Whirling non-symmetric (reverse buttress) threads with a tilted tool axis | 1974-09-30 | 1977-04-12 | Expired, lifetime (1994) | Whirling route |
| US 4,278,374 (A. Wolosianski) | Lathe-mounted eccentric whirling ring with staged cutters (tapered and cylindrical screws); priority GB 19911/78 (1978-05-16) | 1979-05-07 | 1981-07-14 | Expired, lifetime (1999) | Whirling attachment for a lathe |
| US 3,327,569 (H. D. Prutton) | Thread rolling dies: cold-formed tool-steel strips on soft backing blocks | 1962-11-08 | 1967-06-27 | Expired, lifetime (1984) | Low-tool-steel rolling dies |
| US 4,862,718 (E. LaCroix, SPS) | Flat thread rolling die with full-form start, ramp, long dwell | 1988-07-14 | 1989-09-05 | Expired, lifetime (2008) | Flat-die rolling route |

Abandoned or revivable applications: none listed.

## Q7. Recirculating ball-screw gantries (scope added 2026-12-10)

### Q7a. Earliest ball screws: prior art over 100 years old

The basic recirculating ball screw is in the public domain. Two 1898 patents cover it, and B24 credits the invention
to Stevenson and Glenn independently. **Stevenson's filing (1897-04-21) is the earliest found.** No earlier patent
was searched for.

| Patent | What it discloses | Filed | Granted | Expiry (Google) | Link |
|---|---|---|---|---|---|
| US 601,451, H. M. Stevenson, "Lifting-jack" | Spiral-grooved bore and screw with bearing balls filling the grooves; side passage forms a continuous ball thread (recirculation) | 1897-04-21 | 1898-03-29 | 1915-03-29, Expired - Lifetime | https://patents.google.com/patent/US601451A/en |
| US 610,044, D. Glenn, "Ball-bearing screw-jack" | Thrust flank curved to the ball and running past the ball centre; **enclosed ball return passage in the nut** | 1897-10-07 | 1898-08-30 | 1915-08-30, Expired - Lifetime | https://patents.google.com/patent/US610044A/en |
| US 2,267,524, H. Hawkins (GM), "Steering gear" | Recirculating-ball steering nut. Balls split into several trains, **each with its own U-shaped external transfer tube**, to cut return friction. | 1939-08-12 | 1941-12-23 | 1958-12-23, Expired - Lifetime | https://patents.google.com/patent/US2267524A/en |

### Q7b. Later expired patents: return paths, preload, anti-backlash

All are past full term under the rule stated in Q5 [I]: none can be in force in 2026. The USPTO check (X13) is still
pending.

| Topic | Patent | Discloses | Filed (priority) | Granted | Expiry (Google) |
|---|---|---|---|---|---|
| Return: external tube | US 3,143,896, Edwards (GM) | Two-part interlocking return tube, no saddle or strap | 1962-03-20 | 1964-08-11 | 1981 |
| Return: internal, through the screw | US 2,975,649, Propst (Beaver Precision) | Return grooves cut **inside the screw**, with insert deflectors linking outer and inner grooves | 1959-05-18 | 1961-03-21 | 1978 |
| Return: internal insert / deflector (one turn) | US 3,580,098, Goad (Rotax) | Two-half insert seated in a nut recess. Scoops reach into the screw groove, joined by a crossover passage. | 1969-04-25 (GB 1968-04-29) | 1971-05-25 | 1988 |
| Return: axial deflector | US 4,841,796, Teramachi (THK) | Resin deflector with return grooves in an axial nut slot, held by seals or check rings | 1987-05-13 (JP 1986-05-19) | 1989-06-27 | 2007 |
| Return: end cap | US 5,492,036, Sato (NSK) | Moulded resin end caps wrapped in a metal reinforcing cap. Its background describes the end-cap layout: an axial return hole through the nut with end caps turning the balls. | 1993-11-23 (JP 1992-11-30) | 1996-02-20 | 2013 (20 yr from filing) |
| Preload: double nut | US 2,978,920, Sears and Morris (Beaver Precision) | Two ball nuts on one screw, one adjustable axially against the other, loading the balls in opposite directions | 1958-10-20 | 1961-04-11 | 1978 |
| Preload: offset lead in one nut | US 3,258,983, Valenti (Sargent Engineering) | Nut groove with a different lead in its middle section than at its ends | 1964-04-13 | 1966-07-05 | 1983 |
| Preload: offset by deforming the nut | US 3,722,312, Better and Hain (Bendix) | Rolling a peripheral groove permanently deforms the nut middle, shifting the two threaded halves axially | 1971-03-23 | 1973-03-27 | 1990 |
| Preload: resin-set double nut | US 4,643,041, Benton (GM / Thomson Saginaw) | Two nuts pushed apart by injected thermoset resin that cures into a ring holding the preload | 1985-12-20 | 1987-02-17 | 2005 |
| Anti-backlash, plain nut | US 4,131,031, Erikson (Kerk), in Q5 | Spring split nut | 1977-07-19 | 1978-12-26 | 1997 |
| Preload: oversize balls (four-point) | — | No patent verified (X16) | — | — | — |

The concepts above are free to use. Gaps:
- **Gothic-arch versus circular-arc groove profile:** no expired patent verified. Glenn's curved flank (US 610,044)
  is the earliest round-flank disclosure found.
- **Ball-screw grinding or rolling methods:** not searched.

### Q7c. Open designs that make their own ball screw or nut

| Design | What | Licence | Status |
|---|---|---|---|
| OSE Open Source Ball Screw (B46) | Lathe-turned screw rod with a ball "rider". No recirculation, no files. | CC BY-SA 4.0 | Concept page (2019) |
| LoboCNC printed ball screw and nut, plus actuator (X14) | Printed screw and nut halves, 6 mm airsoft BBs, recirculating | **Not read** (snippet says CC BY-SA) | Needs a hand licence check |
| BOSL2 `ball_screw_rod` (B13) | Parametric ball-screw shaft geometry for printing or reference. No nut module was seen in the module list. | BSD-2 | Library |
| Voron Cascade (B11) | Uses bought 1204 ball screws. Includes printed clamps and a ball-screw maintenance tool. | GPL-3.0 | Released design |
| NopSCADlib `leadnuts.scad` SFU1610 (vendored) | Ball-nut dimension tuple only | GPL-3.0-or-later | Already in mech |

No open design was found that makes a **metal** ball nut with a proper return path. That is the gap. The expired
patents in Q7b give enough disclosure to design one: internal insert (US 3,580,098) or external tube (US 3,143,896).

### Q7d. Ball-screw gantry checks (extra to Q4)

- Same whirl and buckling rows as Q4, using the ball-screw root diameter [I].
- Life: L10 = (C/P)³ million revolutions (B22) [V].
- Torque: T = F·l/(2π η) (B24) [V].
- Ball screws back-drive (B24 [V]). So a vertical axis needs a brake or a holding-torque check [I].
- Preload raises drag torque and stiffness and lowers life. No open magnitudes exist (gap).
- Speed limit from ball recirculation (a d·n limit): only vendor values exist. Gap; refuse rather than guess.

## Q6. Proposal: module `mech_screw`

**Recommendation.** Make screws their own module, separate from fasteners and from the gantry axis. Reasons:
- One thread-form and thread-size model serves three uses: fasteners (M3 cap screws), power screws (Tr8x8, SFU1204)
  and thread-making routes.
- Fasteners and `MechGantryDefinition` then reference thread rows instead of each holding their own.

Row classes (all `Mech*`, rows `mech-*`):

| Class | Holds | Reuses |
|---|---|---|
| `MechThreadForm` | Kind (iso-metric-60, unified-60, acme-29, stub-acme, trapezoidal-30, buttress, square, ball-gothic-arch, ball-circular-arc); flank angle; depth and flat factors; source row | Values from Q3 [V]; EquationDefinition rows for d₂ and d₁ |
| `MechThreadSize` | form_ref, d, P, starts, lead (derived), hand, designation; source table hash | FastenersWB `iso4762def.csv` and `din103def.csv`; existing `metric_basic.py` geometry |
| `MechScrewShaft` | thread_size_ref, material_ref (MSM), length, d_r, end machining, making process ref, lead-accuracy text (sourced or gap) | MSM rows; MaterialProcessDefinition |
| `MechScrewNut` | thread_size_ref, nut kind (plain metal, polymer, printed, spring split anti-backlash, ball nut with recirculation tube / deflector / end cap), preload method, engaged turns, friction ref, C rating (ball only, sourced) | Friction rows from CONTACT_AND_FASTENING_PLAN; NopSCADlib lead nuts |
| `MechScrewEndFixity` (vocabulary) | fixed-free, pinned-pinned, fixed-pinned, fixed-fixed; β₁L and K values with basis labels | Q4 |
| `MechScrewDriveCheck` | Analysis results for one gantry axis: whirl margin, buckling margin, η / η' / back-drive, motor torque, PV, L10 hours, thermal ΔL | EquationDefinition rows (move the four existing `eq-mech-lead*` rows here, with aliases per arc orm); `mech_drivetrain.py` calls them |
| Thread-making routes | MaterialProcessDefinition rows. Hand variants: tap, die, chase, thread-follower, change-gear single-point. Machine variants: ELS single-point, rolling (flat / cylindrical die), whirling, grinding, FDM-printed thread. | MaterialProcessDefinition; Jones (B7) and the Q5 patents as bases |
| Machine limits | ManufacturingCapability per tool (lathe with change-gear set, ELS lathe, tap set, die set, FDM printer). ManufacturingLimit rows: pitch range, max diameter, max length between centres, available TPI/pitch set, lead error. | Existing classes unchanged |

Ball-screw rows (Q7):

| Class / field | Holds | How data enters (public sources only) |
|---|---|---|
| `MechBallNut` (a `MechScrewNut` kind, or its own class) | thread_size_ref (ball-groove lead and nominal diameter), circuits / turns, ball_diameter, ball count, flange pattern, return_type_ref, preload_class_ref, accuracy_class_ref, C and C₀ ratings | Dimensions: vendored NopSCADlib SFU1610 tuple, our own CAD or measurement [D]. C/C₀: **empty until measured or a policy decision** (decision 9). |
| `MechBallReturnKind` (vocabulary) | external-tube, internal-insert (one turn), internal-through-screw, axial-deflector, end-cap | Each row cites its expired patent from Q7b as its basis |
| `MechBallPreloadKind` (vocabulary) | none (clearance), double-nut-spacer, double-nut-spring, offset-lead (single nut), deformed-nut offset, oversize-ball | Patents from Q7b. Oversize-ball cites B24 only. |
| `MechBallPreloadClass` | Preload magnitude as a share of C, drag torque | **Gap:** ISO 3408 / vendor only (X17). Rows stay `basis: undetermined` until our own drag-torque test [D]. |
| `MechScrewAccuracyClass` | Class name (e.g. ISO 3408 C/T classes), lead deviation per 300 mm, travel variation | Class names only, as labels for what a bought part claims. Numeric limits enter only from (a) measurement on our own screws [D], or (b) a bought part's own certificate kept as a [V] row scoped to that part. Never as a general table copied from ISO 3408-3. |
| `ball_diameter` series | Ball sizes | ISO 3408 not read. Ball sizes come per nut from its own measured or CAD row. |

`MechDriveKind` keeps `lead-screw` and `ball-screw`. Threaded rod is a nut and shaft choice, not a new drive kind.
Planetary roller screw is a possible later kind (no source yet).

## Open decisions for the user

1. **Module name and scope.** Choose `mech_screw` (proposed), `mech_threads`, or a subpackage inside `mech`. Should
   fastener thread data move into it, or stay put and be referenced?
2. **Unverified trapezoidal relations.** Accept depth 0.5P and d₂ = d − 0.5P as [I] until an open source confirms
   them? Or block trapezoidal checks until then?
3. **Fixity and margin knobs.** Approve the derived fixed-pinned and fixed-fixed β₁L and K values as [I]. Set the
   whirl and buckling margins as KNOBs (vendor practice is 80% of critical).
4. **PV and C ratings.** No open data exists. Options: (a) leave them blank and refuse the check, (b) allow
   vendor-catalogue rows labelled [V] outside the basis rule, or (c) run our own wear and life tests.
5. **Multimachine PDF (X1).** Ask the authors for an open licence? Or rely only on Jones (1914) for lathe threading?
6. **Make or buy threads.** For which thread-making routes should we build or design a jig or attachment? Candidates:
   change-gear set on an ELS lathe, a whirling ring based on the expired patents, a printed spring anti-backlash nut
   based on US 4,131,031.
7. **USPTO check.** Run the D-msj-1 USPTO check on the nine Q5 patents now, or when a design first relies on one?
8. **Missing screw types.** Read the screw types for Voron Trident, Milo and PrintNC from their BOM files, and OCR
   FED-STD-H28/12A for the current Acme tables.
9. **Ball-nut C ratings and accuracy limits.** Allow a bought nut's own datasheet or certificate as a part-scoped [V]
   row? Or require our own measurement before any life or accuracy check runs?
10. **Own ball nut.** Design a printed or machined ball nut from the expired return-path patents (insert or tube)?
    And should someone read the LoboCNC licence by hand (X14)?

---

## E. What the framework already has (codebase survey, 2026-12-10)

None of these files differ between `econ/mech-app-20261126` and `origin/dev`. No branch has critical speed, screw
buckling, ISO 3408 or ball-screw L10.

**Gantry rows** (`modules/mech/objects/mech_gantry/_shared.py`)
- Drive kinds: `mech-drive:lead-screw` and `mech-drive:ball-screw`.
- Gantries: `mech-gantry:z-tr8-rod8` and `mech-gantry:bridge-sfu1610-mgn15`.
- Drivetrains: `z-tr8-4118m` and `bridge-y-st5918`.
- Ball-screw family:
  - holds only SFU1610 (from NopSCADlib, GPL-3.0);
  - points at `at-leadscrew`, the sliding model, which is wrong for a ball screw.
- Knobs:
  - ball-screw efficiency 0.90;
  - lead-screw friction `MECH_LEADSCREW_FRICTION = 0.15`, unsourced and not wired to the material friction pairs.

**Equation rows** (`mech_physics_equations_seed.py`)
- `eq-mech-trapezoidal-mean-diameter` and `-root-diameter` (a_c is "as recalled").
- `eq-mech-lead-angle-tangent`, `eq-mech-thread-flank-friction`, `eq-mech-leadscrew-efficiency`,
  `-backdrive-margin`, `eq-mech-axial-stiffness-round-bar`.
- Archetype `at-leadscrew`. There is no `at-ball-screw`.

**Engines**
- `custom/mech_drivetrain.py` gives efficiency and back-drive. It states that screw whip is out of scope.
- `custom/mech_network.py` `_screw_k` gives screw stiffness EA/L.
- `custom/shelf_checks.py` has a generic Euler buckling check that could be reused.

**Catalogue**
- `leadscrew-tr8` comes in TR8x2, TR8x4 and TR8x8, 300 mm long, stainless only.
- The NopSCADlib lead-nut tuples (LSN8x2, LSN8x8, LNHT8x2) are vendored but not imported.
- There is no anti-backlash nut.

**Fastener threads**
- `custom/fastening.py` covers ISO 68-1 pitch diameter, stress area, torque–preload and thread strip.
- `custom/fastener_generator.py`.
- `custom/threads/` holds field emitters for M2/M3 only.
- The 5 mm minimum printed thread is ManufacturingLimit `process:fdm-print:tolerance:min_thread_d_mm@pla`.

**Other modules**
- motors `axis-leadscrew-lead` (M8 threaded rod).
- voron `Z_DRIVE`, with TR8x4 and TR8x8 rotation distances.

**Processes**
- `tap` and `drill` are bare route-step names.
- pspp has no machining or thread processes.

**Plans that name the gaps**
- MECH_GANTRY_PLAN.md:95-98.
- MECH_NETWORK_PLAN.md:175,179.
- MECH_KIT_PARTS_CATALOGUE.md:199-200.
- CONTACT_AND_FASTENING_PLAN.md:38,61.

## R. Rulings (Dustin, 2026-12-10)

- **D-msr-1 Module.** The new module is `mech_screw`. It holds thread forms, screws, nuts, ball nuts and
  screw-drive checks. Fastener thread math stays in mech and is referenced, not moved.
- **D-msr-2 Rating data.**
  - Polymer-nut PV limits and ball-screw C ratings / accuracy enter only as part-scoped [V] rows, taken from that
    exact bought part's datasheet or certificate.
  - With no row, the check gives `unknown`.
  - Our own wear and life tests replace those rows later.
- **D-msr-3 Trapezoidal relations.** Depth 0.5P and d₂ = d − 0.5P are used as [I], flagged as unverified until an
  open source confirms them.
- **D-msr-4 Our own tooling, all four routes:**
  - printed anti-backlash nut, after US 4,131,031;
  - our own ball nut, using the expired insert or tube return paths and bought balls;
  - electronic-leadscrew lathe threading (Clough42 / NanoELS, MIT), with Jones 1914 as the public-domain method
    reference;
  - thread-whirling ring, after the expired whirling patents.
  Every route gets a hand variant and a machine variant (D-plw-12), and its jigs come from `jig_generation`.
- Still open: decisions 3 (the margin knobs), 5, 7, 8 and 10b (the LoboCNC licence). Recommended defaults apply:
  - whirl and buckling margin 0.8 of critical, as a KNOB;
  - Jones 1914 only;
  - the USPTO check when a design first relies on a patent.

## S. Build status

### msr-1 built 2026-12-10

- **Location:** framework `modules/mech_screw`. Its README describes the module.
- **Seed rows:**

  | Rows | Count | What |
  |---|---|---|
  | `MechThreadForm` | 5 | Thread forms; the trapezoidal form is flagged unverified |
  | `MechThreadSize` | 14 | M2–M16 coarse, Tr8x2 / x4 / x8, SFU1610 |
  | `MechScrewShaft` | 2 | Shafts |
  | `MechScrewNut` | 5 | LSN8x2, LSN8x8 and SFU1610, plus two own designs not yet generated |
  | `MechScrewNutMechanism` | 12 | Return, preload and anti-backlash mechanisms; each cites its expired patent, from 1897 on |
  | `MechScrewEndFixity` | 4 | End fixities |
  | `eq-screw-*` | 8 | Equation rows |

- **Read-only analyses:**
  - `msr-axis-check`: whirl, buckling, efficiency and back-drive, nut PV, ball L10, thermal growth;
  - `msr-thread-geometry`;
  - `msr-basis-register`.
- **Selftest:** 31/31. The TR8x8 efficiency is 0.661, the same value mech's drivetrain selftest gives.
- **Data gaps the checks report as unknown:**
  - nut engaged turns;
  - every PV and C rating (D-msr-2);
  - SFU1610 shaft material and root diameter;
  - CTE in mech's registry;
  - the ball-groove profile factors.
