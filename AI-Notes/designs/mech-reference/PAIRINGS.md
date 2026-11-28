# What the models combine, how, and at which sizes

tools/pairings.py over the authors' assembly STEPs (counterparts they modelled), feature_scan.py bores/pegs, and notes. Evidence: **assembly** (counterpart is in the author's assembly) > **fit** (printed bore measured against that counterpart's peg) > **measured** (distinctive bore, no counterpart) > **notes**.

## 1. Grouped by what they mount on and what they carry

- **2020 extrusion** carrying **-**: corner20-1
- **2020 extrusion** carrying **fiberglass rod / dowel / rebar**: hingerod-1, hingerod20-1
- **2020 extrusion + 2040 extrusion** carrying **-**: drilling-jigs-2020-2040-32532
- **3030 extrusion** carrying **-**: corner30-1, foot30-1, foot30b-1, handle30-1, hinge30-1, interlock-7, pivotbeam-1, tee-joint-5
- **3030 extrusion** carrying **NEMA 23 stepper**: stepper-motor-bracket-for-3030-extrusion-scuttle-1, stepper-motor-plate-3030-extrusion-for-scuttle-1
- **3030 extrusion** carrying **bearing, bushing, spring, office-chair caster**: caster-lever-1
- **3030 extrusion** carrying **office-chair caster fork, office-chair caster wheel, office-chair caster**: caster-76mm-1
- **3030 extrusion + DIN rail TS35** carrying **-**: dinbracket-1, dinend-1, dinflat-1
- **3030 extrusion + DIN rail TS35** carrying **608 bearing, spring, office-chair caster**: scuttle-robot-v3-0-1
- **DIN rail TS35** carrying **breakout PCB**: skibracket-1
- **DIN rail TS35** carrying **multimeter, breadboard / multimeter / servo**: multi-grip-1
- **DIN rail TS35** carrying **tube / pipe**: tubeclamp-1
- **stand-alone / other base** carrying **-**: bearing_x-1, cap-43, clamp-526, discweight-1, scuttle-wrench-v2-1
- **stand-alone / other base** carrying **1 in pipe / tube, conduit (EMT), fiberglass rod / dowel / rebar, tube / pipe**: hingeround-1
- **stand-alone / other base** carrying **152 mm wheel, 608 bearing, plywood panel**: wheel-mod-152mm-1
- **stand-alone / other base** carrying **606 bearing, 608 bearing, steel electrical handy box**: hub_0-1, hub_m6-1
- **stand-alone / other base** carrying **6204 bearing**: spindle-75
- **stand-alone / other base** carrying **GT2 belt**: pulley_gt2-1
- **stand-alone / other base** carrying **bearing, steel ball**: openspin-1
- **stand-alone / other base** carrying **conduit (EMT)**: mandrel_v1-1
- **stand-alone / other base** carrying **conduit (EMT), tube / pipe**: spool_v1-1
- **stand-alone / other base** carrying **fiberglass rod / dowel / rebar**: dowelmount-1, hingerod30-1, web_v1-1
- **stand-alone / other base** carrying **inline-skate / skate wheel**: roller-bracket-64mm-1, skatewheel-1
- **stand-alone / other base** carrying **steel ball**: ball_link-1, turntable-28

## 2. How they join (method) and the measured fits

| model | method (notes) | fit measured in the author's assembly |
|---|---|---|
| ball_link-1 | loose balls between printed races | - |
| bearing_x-1 | loose balls between printed races | - |
| caster-76mm-1 | T-slot nut + screw, screw into tapped extrusion end | office-chair caster fork : peg 6 in bore 6.5 (clearance 0.50); office-chair caster fork : peg 11 in bore 11.3 (clearance 0.30); screw m6x12: peg 6 in bore 6.5 (clearance 0.50); screw m8x16: peg 8 in bore 8.6 (clearance 0.60) |
| caster-lever-1 | T-slot nut + screw, hinge / pivot pin | bushing : peg 12 in bore 12 (press / interference); bushing : peg 12 in bore 12.2 (clearance 0.20); screw m8: peg 13 in bore 14 (clearance 1.00); spring : peg 12 in bore 12 (press / interference) |
| clamp-526 | clamp | - |
| corner20-1 | screw into tapped extrusion end | - |
| corner30-1 | screw into tapped extrusion end | - |
| dinbracket-1 | T-slot nut + screw, clamp, heat-set insert, press-fit | screw m6x12: peg 6 in bore 6.5 (clearance 0.50) |
| drilling-jigs-2020-2040-32532 | screw into tapped extrusion end | - |
| hinge30-1 | T-slot nut + screw, hinge / pivot pin, screw into tapped extrusion end | - |
| hingerod-1 | hinge / pivot pin | - |
| hingerod20-1 | hinge / pivot pin | - |
| hingerod30-1 | heat-set insert, hinge / pivot pin | - |
| hingeround-1 | hinge / pivot pin | 1 in pipe / tube 1in: peg 29.4 in bore 30.2 (clearance 0.80) |
| hub_m6-1 | nut trap | - |
| interlock-7 | clamp | screw m6: peg 6 in bore 6.7 (clearance 0.70); screw m6: peg 12 in bore 13 (clearance 1.00) |
| mandrel_v1-1 | heat-set insert | - |
| multi-grip-1 | hinge / pivot pin | - |
| openspin-1 | loose balls between printed races | bearing : peg 24.7 in bore 25.7 (clearance 1.00) |
| pivotbeam-1 | hinge / pivot pin | - |
| scuttle-robot-v3-0-1 | T-slot nut + screw, heat-set insert | 608 bearing : peg 11.26 in bore 11 (press / interference); 608 bearing : peg 19.5 in bore 19.5 (press / interference); 608 bearing : peg 22 in bore 21.8 (press / interference); 608 bearing : peg 22 in bore 22 (press / interference) |
| skibracket-1 | heat-set insert | heat-set insert m2.5x3.4: peg 3.89 in bore 4 (clearance 0.11); heat-set insert m2.5x3.4: peg 3.99 in bore 4 (press / interference) |
| spindle-75 | press-fit | - |
| stepper-motor-bracket-for-3030-extrusion-scuttle-1 | T-slot nut + screw | NEMA 23 stepper : peg 6.35 in bore 6.4 (clearance 0.05); NEMA 23 stepper : peg 38.1 in bore 39 (clearance 0.90); screw m5x12: peg 5 in bore 5.5 (clearance 0.50); screw m6x16: peg 4.7 in bore 5.5 (clearance 0.80) |
| stepper-motor-plate-3030-extrusion-for-scuttle-1 | T-slot nut + screw, heat-set insert | NEMA 23 stepper : peg 6.35 in bore 6.5 (clearance 0.15); NEMA 23 stepper : peg 6.35 in bore 7 (clearance 0.65); NEMA 23 stepper : peg 38.1 in bore 39 (clearance 0.90); heat-set insert m5x6: peg 7.16 in bore 7 (press / interference) |
| tee-joint-5 | hinge / pivot pin | - |
| tubeclamp-1 | clamp | - |
| turntable-28 | loose balls between printed races | - |

## 3. Size pairings (which hardware size goes with which design)

| model | base | hardware sizes / measured bores |
|---|---|---|
| corner20-1 | 2020 extrusion | M6 clearance 6.4 |
| hingerod-1 | 2020 extrusion | M6 clearance 6.6; M5 clearance 5.5 |
| hingerod20-1 | 2020 extrusion | M6 clearance 6.6; M5 clearance 5.5 |
| drilling-jigs-2020-2040-32532 | 2020 extrusion + 2040 extrusion | - |
| caster-76mm-1 | 3030 extrusion | screw m6x12/m8x16; nut m6; M6 clearance 6.5; M8 clearance 8.6; caster stem socket (11 mm) 11.3 |
| caster-lever-1 | 3030 extrusion | screw m8; 3030 extrusion; M6 clearance 6.4 |
| corner30-1 | 3030 extrusion | M8 clearance 8.4 |
| foot30-1 | 3030 extrusion | M6 clearance 6.5; M8 clearance 8.5 |
| foot30b-1 | 3030 extrusion | M6 clearance 6.4; M8 clearance 8.4 |
| handle30-1 | 3030 extrusion | M6 clearance 6.4 |
| hinge30-1 | 3030 extrusion | M6 clearance 6.5; M8 clearance 8.5 |
| interlock-7 | 3030 extrusion | screw m6; nut m6; 3030 extrusion 150mm; M6 clearance 6.7 |
| pivotbeam-1 | 3030 extrusion | 3030 extrusion 150mm; M8 clearance 8.6 |
| stepper-motor-bracket-for-3030-extrusion-scuttle-1 | 3030 extrusion | screw m5x12/m6x16; 3030 extrusion 30mm; M5 clearance 5.5; M6 clearance 6.4 |
| stepper-motor-plate-3030-extrusion-for-scuttle-1 | 3030 extrusion | screw m5x12/m6x10; heat-set insert m5x6; 3030 extrusion 30mm; M6 clearance 6.5 |
| tee-joint-5 | 3030 extrusion | M6 clearance 6.6 |
| dinbracket-1 | 3030 extrusion + DIN rail TS35 | screw m6x12; 3030 extrusion 150mm; DIN rail TS35 200mm; M6 clearance 6.5 |
| dinend-1 | 3030 extrusion + DIN rail TS35 | M6 clearance 6.4 |
| dinflat-1 | 3030 extrusion + DIN rail TS35 | screw m6x12; 3030 extrusion 150mm; DIN rail TS35 |
| scuttle-robot-v3-0-1 | 3030 extrusion + DIN rail TS35 | screw m2.5/m2.5x10/m2.5x6/m2x6/m3x10/m5x20/m6x12/m8x100; nut m5/m6/m8; heat-set insert m2.5/m2.5x3.4; washer m6; 3030 extrusion; DIN rail TS35 305mm; M6 clearance 6.3/6.5/6.6; 608 bearing seat (22 mm) 21.8/22; caster stem socket (11 mm) 11; M5 clearance 5.4 |
| multi-grip-1 | DIN rail TS35 | M6 clearance 6.9 |
| skibracket-1 | DIN rail TS35 | heat-set insert m2.5x3.4; DIN rail TS35 |
| tubeclamp-1 | DIN rail TS35 | M5 clearance 5.6; M6 clearance 6.35 |
| ball_link-1 | stand-alone / other base | steel ball 3_8th; M6 clearance 6.6 |
| bearing_x-1 | stand-alone / other base | - |
| cap-43 | stand-alone / other base | - |
| clamp-526 | stand-alone / other base | M8 clearance 8.5 |
| discweight-1 | stand-alone / other base | - |
| dowelmount-1 | stand-alone / other base | 9.5 mm rod / 3/8 in pin 9.73 |
| hingerod30-1 | stand-alone / other base | 9.5 mm rod / 3/8 in pin 9.8; M6 clearance 6.5 |
| hingeround-1 | stand-alone / other base | 9.5 mm rod / 3/8 in pin 10; M5 clearance 5.5 |
| hub_0-1 | stand-alone / other base | M5 clearance 5.4 |
| hub_m6-1 | stand-alone / other base | M6 clearance 6.3 |
| mandrel_v1-1 | stand-alone / other base | - |
| openspin-1 | stand-alone / other base | steel ball 0.375in |
| pulley_gt2-1 | stand-alone / other base | M6 clearance 6.5 |
| roller-bracket-64mm-1 | stand-alone / other base | - |
| scuttle-wrench-v2-1 | stand-alone / other base | - |
| skatewheel-1 | stand-alone / other base | - |
| spindle-75 | stand-alone / other base | - |
| spool_v1-1 | stand-alone / other base | - |
| turntable-28 | stand-alone / other base | steel ball 10mm |
| web_v1-1 | stand-alone / other base | 9.5 mm rod / 3/8 in pin 9.7 |
| wheel-mod-152mm-1 | stand-alone / other base | screw m8x100; washer m8; 608 bearing seat (22 mm) 22 |

## 4. Same design at several sizes

- **corner bracket 2020 / 3030**: corner20-1, corner30-1
- **rod hinge 20 / 30 / straight / 90 deg**: hingerod-1, hingerod20-1, hingerod30-1
- **side hinge 3030 (hinge30 + hingeEnd30)**: hinge30-1
- **bearing hub 608 / 606**: hub_0-1, hub_m6-1
- **leveling foot horizontal / vertical 3030**: foot30-1, foot30b-1
- **wheel size ladder 64 / 76 / 80 / 152 mm**: roller-bracket-64mm-1, caster-76mm-1, skatewheel-1, wheel-mod-152mm-1
- **NEMA 23 on 3030: plate / bracket**: stepper-motor-plate-3030-extrusion-for-scuttle-1, stepper-motor-bracket-for-3030-extrusion-scuttle-1
- **DIN rail to 3030: bracket / end / flat (+ ski PCB bracket)**: dinbracket-1, dinend-1, dinflat-1, skibracket-1
- **printed ball bearings: openSpin / bearing_x / turntable / ball link**: openspin-1, bearing_x-1, turntable-28, ball_link-1
- **spool discs 54 / 60 / 84 mm**: spool_v1-1
- **extrusion drilling jigs 2020 / 2040 / 2040-70 / 2040-66-86**: drilling-jigs-2020-2040-32532
