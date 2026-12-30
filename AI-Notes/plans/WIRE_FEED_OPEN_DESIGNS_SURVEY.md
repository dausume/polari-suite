# Open designs to borrow from for the wire feed (survey 2026-12-29)

Dustin 2026-12-29: "check for designs that already exist from ose on wire spools and automated windings which we can
borrow from, and/or other open source designs"; "we are not only winding in spools but will also be winding about
jigs and/or assemblies themselves and interconnecting boards at different locations in assemblies, so something that
winds only in circles does not make sense here, that will be another specialized machine but we can and should
borrow cad files from those kinds of designs".

Survey by a web research agent (licences read from each repo's LICENSE file or licence field; NO design files
downloaded; licences must be re-read at download time). Arc mpl-7/8 (mech_pulleys wire feed).

## Open Source Ecology
Nothing to borrow: every page opened is a stub without CAD (Automated Electromagnetic Coil Winder = prose concept:
printed wire guide on a camera-slider traverse, passive spool holder, no tensioner; Toroidal Winding Machine = empty
CAD section; MIG Welder Wire Feeder = shopping list; Automatic Coil Winder = links). Wiki content CC BY-SA 4.0.

## Usable (commercial use + derivatives allowed), by sub-mechanism
| Design | Reusable for us | Formats | Licence | Where |
|---|---|---|---|---|
| bstrip | cutter, stripper (18-30 AWG) | STL, 3MF, Fusion | Apache-2.0 | github.com/jpieper/bstrip |
| awshick Arduino_WireCutter | feed, cutter (5:1), guide tube | F3D, STL | GPL-2.0 | github.com/awshick/Arduino_WireCutter |
| Voron Stealthburner | pinch feed | STEP, STL | GPL-3.0 | github.com/VoronDesign/Voron-Stealthburner |
| ERCF v2 | feed gearbox, encoder, in-head blade cutter, passive buffer | CAD folder | GPL-3.0 | github.com/Enraged-Rabbit-Community/ERCF_v2 |
| Enraged Rabbit v1 | feed, buffer | STEP, F3D, SCAD, STL | GPL-3.0 | github.com/EtteGit/EnragedRabbitProject |
| BoxTurtle | spool handling, feed lanes | STL, CAD folder | GPL-3.0 | github.com/ArmoredTurtle/BoxTurtle |
| picoEDM | capstan (belted friction) drive, torque-mode tensioner | CAD folder | CERN-OHL-P-2.0 | github.com/alextreseder/picoEDM |
| Pazzatronics Open-Winder | traverse, guide | STEP, STL, F3Z | CERN-OHL-S-2.0 (firmware MIT) | github.com/Pazzatronics/Open-Winder |
| Wire_Straightener | roller straightener before the guide | FreeCAD | MIT | github.com/offbyfour/Wire_Straightener |
| OpenActuator CoilWinder | slider traverse, guide stage | FreeCAD | MIT | github.com/OpenActuator/CoilWinder |
| Continuous Fiber Extruder | fibre drive gears, soft wheel | SLDPRT, STL | CC BY 4.0 | doi.org/10.5281/zenodo.4996271 |
| phorton1 CoilWindingMachine | traverse, frame | F3D, DXF | GPL-3.0+ | github.com/phorton1/Arduino-CoilWindingMachine |
| nicoverduin CoilWinder | traverse, guide | Inventor, STL | GPL-2.0 | github.com/nicoverduin/CoilWinder |
| tinyboat PickupWinderV2 | guide, bobbin mount | STL | GPL-3.0 | github.com/tinyboatproductions/PickupWinderV2 |
| Wind-o-Matic | toroid shuttle concept | SCAD | GPL-3.0 | github.com/FabulousFabrications/Wind-o-Matic |

## Not usable (do not fetch)
NC licences: ProjectsWithRed auto-wire-stripper-cutter, jpraus/wirebender, Hawkridge filament spool winder (the only
dancer-tension respooler with STEP), Annex TradRack, U1 filament cutter. No licence stated: Rack Robotics Wire Tool,
markol Coil_winder, Rhapso, DIWire-Bender, MattFrick PickupWinder, hoeken Coilwinder. Not verified: Pastamatic
level-wind, RepRapable Recyclebot spooler, Laureto/Pearce wire-embedding printer.

## Gaps (nobody has open-sourced these; ours to design)
1. An arm-mounted or point-to-point wire-laying head; a wire-wrap or harness-routing robot.
2. An in-line stripper followed by a cutter on a moving head (open strippers are bench machines).
3. A dancer arm with tension feedback under an open licence.
4. A wire path along articulated arm joints (ours: mech_pulleys mpr-feed-through).
5. A level-wind respooler with STEP under a usable licence; a conductor-laying head for boards.

## What to take first (recommendation)
bstrip (cutter + stripper mechanics, Apache-2.0) and ERCF v2 (feed gearbox + encoder + in-head cutter + buffer, GPL-3.0)
for the heads and the feed drive; picoEDM (capstan drive + torque-mode tensioner, CERN-OHL-P) for a feed that holds
tension without a dancer; Wire_Straightener (MIT) ahead of the guide. Download each into its own directory, read the
licence file, keep the source until parts regenerate from our own math definitions (keep-sources-until-math rule).
