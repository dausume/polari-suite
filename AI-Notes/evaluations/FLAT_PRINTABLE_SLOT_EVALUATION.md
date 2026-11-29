# Flat-printable T-slot: is it feasible in the real world?

2026-11-28. Prompted by Dustin's ruling: "you can extend the profile rules to allow flat printable slots if they are
feasible in the real world." Code: `framework/modules/mech/custom/flat_slot.py`, `families/extrusion_lattice.py`
(FLAT-PRINTABLE SLOT), test `mech_flat_slot_selftest`, FreeCAD record `custom/families/flat_slot_probe.py`.

## Question

The printed lattice beam has a T-slot on every face. Lying flat, the top slot's lips are flat ceilings held at one
end, and each side slot's upper lip has nothing under it. Can the slot be reshaped so the beam prints lying down
with no support, at the usual FDM overhang and bridge limits? Lying down puts the layers along the beam's length,
which is the stronger direction in bending, and lets a piece use the bed diagonal instead of the machine height.

## Evidence (sources read 2026-11-28)

| # | source | what it says | used for |
|---|---|---|---|
| 1 | Prusa Knowledge Base, "Modeling with 3D printing in mind", https://help.prusa3d.com/en/article/modeling-with-3d-printing-in-mind_164135/ | A printer can cleanly print overhangs "between 45 and 60 degrees", depending on "nozzle diameter and settings". Machines with 360-degree cooling reach 75 degrees. With a 0.25 mm nozzle the limit "might be less than 45 degrees". "3D printers can't print in mid-air, as each layer has to be laid on top of another one." Short bridges print unsupported; no length is given. | 45 deg as the conservative limit; it depends on the machine; mid-air starts fail |
| 2 | Snapmaker blog, "The Ultimate Guide to the 45-Degree Rule", https://www.snapmaker.com/blog/45-degree-rule-3d-printing/ | Most FDM printers manage about 45 degrees unsupported. Thinner layers help (0.1 mm against 0.2 mm). Strong cooling allows "60 degrees or more". "Every printer and filament behaves differently", so print a test. No bridge figures. | The limit depends on layer height and cooling, and needs a test |
| 3 | University of Melbourne, Next Lab FDM design guidelines, https://ms-kb.msd.unimelb.edu.au/next-lab/3d-printing/design-guidelines | Under 45 degrees needs nothing; 45 to 60 usually needs nothing; over 60 needs support. "Our Makerbots can create bridging gaps that span 20mm without supports, with gaps under 2mm having no perceivable sag." | Second view on the overhang rule; a machine-specific bridge figure |
| 4 | He, Zhu, Zhang, Yang, "Investigation on Bridging Defects in 3D-Printed Polylactic Acid Beams Using Fused Filament Fabrication", Polymers 18(2):261 (2026), https://pmc.ncbi.nlm.nih.gov/articles/PMC12845589 | "Empirical industry data [9,10] suggests a practical limit of 10 mm for the span length." ISO/ASTM 52910 sets "no explicit design limits for the maximum bridge span lengths in the polymer FFF process." | The 10 mm bridge limit used in the fixtures (a cited figure, not a standard) |
| 5 | Flashforge, "Why a 3D Printer Cannot Have Floating Layers", https://www.flashforge.com/blogs/news/why-a-3d-printer-cannot-have-floating-layers | Features "disconnected from the main body on a given layer (isolated islands)" are "impossible to print reliably without support from below". Gives the 45-degree rule measured from vertical. | Islands fail, whatever their size |
| 6 | Bambu Lab forum, "Help with mid-air overhang", https://forum.bambulab.com/t/help-with-mid-air-overhang/231438 (posts 2026-02-04 to 02-07) | A suspended inner cylinder printed "in mid-air and the filament fell down" about 0.4 mm onto the layer below, then built up enough to carry the next layers. The part needed a "pop" to free it. | A real mid-air start: it can recover over a short drop onto something, but only if there is something below it |
| 7 | OrcaSlicer wiki, overhang settings, https://www.orcaslicer.com/wiki/print%5Fsettings/quality/quality_settings_overhangs.html | "Wall loops that lie entirely in mid-air, with nothing under them on the layer below" are printed only "once something can hold them" (the option "Unsupported wall last"). | Slicers treat a loop with nothing under it as unsupported, not as a printable overhang |
| 8 | Hackaday, "Sacrificial Bridge Avoids 3D Printed Supports" (2017-10-17), https://hackaday.com/2017/10/17/sacrificial-bridge-avoids-3d-printed-supports | A thin solid layer printed across a hole gives the next layers a base; it is drilled out afterwards. | Known way to close a gap during printing and open it afterwards (not used here) |
| 9 | Search results only, pages not opened (403): MakerWorld model 985791, "20mm x 20mm Horizontal Print Extrusion V-Slot 180mm"; Printables 314146 (vase-mode 2020); Printables / Prusaprinters 12374 (8020 derivatives) | From the search summaries: the MakerWorld design splits the 2020 profile lengthwise into halves so each half prints flat ("much stronger ... layer lines are horizontal", a third of the print time); Prusaprinters 12374 says its profile can print "lying flat or standing". Neither summary shows how the slots are shaped. | People do print slotted profiles lying flat. The split design avoids side slots altogether. Unconfirmed: I could not read the pages |
| 10 | Teardrop and roof practice (search summaries: Superhive "Overhang Fixer", DigiKey Maker.io; pages not opened) | A horizontal hole's top is replaced by a 45 degree point ("teardrop") or a flat ceiling by a 45 degree roof. Standard practice, done in the CAD model. | The sloped lip underside is this same 45 degree roof applied to the undercut |

No source was found for: an extrusion slot with sloped lip undersides (a search for 45 degree T-nut shoulders found
nothing); thread strength or pull-out of a T-nut in printed plastic; how small a mid-air island can be and still print.
These stay as stated knobs or open questions.

## What the geometry shows

The new system value `slot_lip_underside_deg` (45) slopes the underside of each lip at 45 degrees from the face, so
the cavity under the lips becomes a hexagon. Results from the layer scan (`mech-lattice-print-rules`, 45 degrees,
10 mm bridge, 0.4 mm nozzle):

- **Slot on the top face:** each lip underside becomes a 45 degree roof. It prints (source 1 and practice 10). The
  3.0 mm cantilever on the 20 mm profile and the 4.25 mm one on the 30 mm profile are gone.
- **Slot on the bed face:** the cavity ceiling is the slot floor, a bridge as wide as the opening: 6 mm on the 20 mm
  profile, 8 mm on the 30 mm one (the scan reads 6.2 and 8.2, including its grid error). Both are under the 10 mm
  limit (source 4) and the 20 mm limit (source 3). The slope does not change this.
- **Slot on a side face: not feasible at any lip angle.** The lowest point of the upper lip has open air outside the
  face. Inside, it has the passage that runs from the opening up into the undercut. So the first layer of that lip has
  nothing under it and nothing beside it in that layer: it is an island (sources 1, 5, 7). The slope only makes it
  smaller. With a straight opening the scan still finds a 2.1 mm island. With the V lead-in the lip becomes a 90
  degree downward wedge, and the scan finds a 0.2 mm island at its tip. That tip runs the whole beam length with
  nothing to anchor it. Source 6 shows a mid-air start that recovered by dropping onto material 0.4 mm below. Here the
  nearest material below is the other lip, 6 to 8 mm away. A hooked lip on a vertical face cannot avoid this.
- **Bore and core tube:** the 4.2 and 6.8 mm tap-drill bores are short arched bridges (2.5 and 4.6 mm in the scan).
  They pass, so no teardrop was added.

**Conclusion:** a lattice profile prints lying flat without support only when its open slots are on the face that
lies on the bed and the face on top. The other two faces get covered channels. That two-opposite-slot layout passes
lying on S or N at 45 degrees and 10 mm, for both the 20 mm and the 30 mm systems. A four-slot profile still cannot
lie flat, because two of its slots are always side slots. The FreeCAD B-rep probe confirms:

- the two-slot sections extrude to one valid solid;
- the matching T-nut seats with 0.2 mm clearance and no overlap;
- the nut's shoulders bear on the lips over 104.5 mm² (30 mm profile) and 41.2 mm² (20 mm profile), within 0.5 % of
  the closed form;
- the bracket screw clears everything and engages the whole captive nut.

Seeded as new designs: systems `p20-s6-flat` and `p30-s8-flat`, presets `20x20-2-flat` and `30-2-flat`.

## What stays unproven until a physical print

1. **The 45 degree roofs.** Whether they print cleanly on Dustin's machines, material and layer height. Sources 1 and
   2 put the limit between 45 and 60+ degrees, depending on nozzle, cooling and layer height. A 0.25 mm nozzle may
   manage less than 45.
2. **The slot-floor bridge** (6 and 8 mm). The 10 mm limit is a cited industry figure (source 4), not a measurement on
   our machines. How much it sags affects how the T-nut seats.
3. **The T-nut,** a new design, has no cited strength data:
   - the lip, shoulder and pocket loads are carried in printed PLA, and the core holds no compressive or shear
     strength for PLA (already a named gap in the fastening analysis);
   - ISO 4035 thin nuts have lower proof loads than regular nuts;
   - the 20 mm slot only takes an M3 thin nut with 0.8 mm walls;
   - nothing yet holds the steel nut in its pocket before the screw goes in (press fit or a drop of glue: knob).
4. **Fit with real tolerances:** the 0.2 mm clearance, the slide-in from the beam end, and the elephant's foot on the
   bed-face slot.
5. **Side-face slots:** not proven printable. If they are needed, the options are support, a sacrificial skin across
   the opening (source 8 practice, cut out afterwards), printing standing, or splitting the profile (source 9). None
   is modelled.
