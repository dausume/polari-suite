# Maker projects plan (arc prj): Project Management, viability and routes

**Request (Dustin, 2026-12-12):** "we should have the capability for individual people to manage their own schedules
correct? We have event management ... can we make it so someone is able to set a project they want to work towards
making and we have a 'Project Management' page that first assesses the viability of it and what they need to do to make
it viable? Like you can have multiple people on the project, and different people may have access to different
workspaces with different tools. If people do not have access to all the tools needed then they would need to either
make the tools they need from kits or to purchase equivalents. ... identify ... near-performance or similar products to
the ... open source options we've identified and simulated, so we can prompt people with multiple routes ...
(1) Recruit someone else with tool access (2) Buy a kit to put together an open source tool (3) Buy a pre-assembled open
source tool (4) Buy a commercial open source equivalent (can be flashed with open source firmware - preferred) (5) ... a
fully commercial non-flashable tool that has the open source as a sub-set of functionality."

## 1. Survey (what already existed)

- **Schedules:** core `CalendarEvent` (person_name, span, recurrence as an RFC-5545-style schedule), with
  `polariNoCode.recurrence.expand_schedule` to expand it.
  - `CalendarDefinition` holds calendars as editable layers; `EventDefinition` projects any class onto a calendar.
  - People already keep events there: household `PersonSchedule` is meal planning, and the nutrition calendar is the
    model followed here.
- **People and access:** AccessProfile (sign-offs) and ToolAccess (owned / shared / purchasable / self-manufacturable).
- **Places:** worksites wks-1..3 (machines, policies, memberships, availability, hours, cost).
- **Tool rows:** ManufacturingCapability / ManufacturingLimit, plus the voron capabilities (Voron 0.2, 2.4 250/300/350,
  SV08).
- **Sources:** supplychain `SupplySourceProfile` (is_open_source / is_commercial flags) and `PriceCitation`. They are not
  used yet; prj-2 links options to them.
- **Already present elsewhere:** cmod TaskPlan / HardwareMission (firmware tasks) and CProject (C code). None of them is
  a maker project.
- **Open references we model:**
  - Voron 0.2 and Voron 2.4 (voron);
  - Milo v1.5 and Voron Cascade (CNC_REFERENCE_BUILDS.md);
  - Fabulaser Mini / OLSK / Lasersaur (LASER_CUTTERS_SURVEY.md);
  - our binderless hot press (mech_press).

## 2. Shape (prj-1, built)

### Schedules

A person's own `CalendarEvent` rows with category **`maker-time`** (one-off spans or weekly recurrences) are their
working hours.

- worksite-access reads them over a planning week (`week_of`) and falls back to PersonAvailability.
- A new `maker-schedule` CalendarDefinition layers people's own events with project deadlines (EventDefinition
  `maker-project-deadline`).

### Module `maker_projects` (requires worksites)

**Rows:**
- MakerProject: lead, goal, target part-variant / routing / free, budget (stated or not), currency, deadline.
- MakerProjectMember: role, hours pledged.
- MakerProjectNeed:
  - kinds: tool (a reference capability, or a process with a smallest envelope), material, hours;
  - the envelope can carry any spec key, e.g. platen_x / pressure_MPa / max_temp_C for a press.
- ToolAcquisitionOption: cited. Route, product, maker, url, price (stated or not) + currency + date read, design and
  firmware licence, open_flashable, vendor specs, vs_reference.
- MakerProjectAssessment.

**Routes**, in Dustin's order, after what members already have:
1. member-access
2. get-certified (only sign-off / membership blocks)
3. recruit (someone off the project can, now)
4. kit-open
5. assembled-open
6. commercial-open-flashable
7. commercial-closed-superset

**Matching:**
- A machine meets a need when it is the reference itself, or has the same process and an envelope at least the
  reference's (or the stated envelope).
- Options are held to the same bar. An option for the reference design itself ("equal") inherits its envelope; a
  spec an option does not state makes it *unknown*, never a fit.

**Choosing:**
- People routes come first, in order, even when unknown.
- Then purchases: a known fit before an unknown one, then route order, then price in the project's currency.
- Prices are never converted between currencies. Totals are per currency, and the budget is compared only in the
  project's currency (unknown when anything is unpriced or foreign).

**Verdict:** viable-now / viable-after-steps / unknown / not-viable.

**Analyses (each with a solution):** maker-project-assess, -create, -add-member, -add-need, -options.

**Page:** `/display/projects` ("Project Management").
- Projects (select; Assess) and the start form.
- Assessment (verdict / steps / cost / gaps).
- Members and the add form.
- Needs and the add form.
- Tool options (searchable).

### Open tools and cited options

**Open tools are first class (D-prj-8).** Every open-source tool design is a ManufacturingCapability with its own
limits, whether it is bought as a kit or fully built. A kit and a built unit of one design are the same tool, and an
offer records only where it differs from the design (e.g. the FYSETC 0.2 kit's 260 C hotend).

An offer is matched to a need exactly like a machine at a worksite:
- it is the named tool itself, or
- it has the same process and its limits are at least the need's.

The open tools:
- **Seeded by voron:** Voron 0.2, Voron 2.4 250 / 300 / 350, and the Sovol SV08 (GPL-3.0 design, so an open built
  tool).
- **Seeded by maker_projects (`_open_tools.py`):**
  - Milo V1.5 and Milo V2.0;
  - Voron Trident 350;
  - Fabulaser Mini and OLSK Small Laser;
  - the FAST lab sheet press, the Precious Plastic sheetpress and the Recreus 1x1 m press;
  - our binderless hot presses at 200 / 500 / 1000 mm (basis knob).

Limits are cited from the design's own documents, or derived (formula in the source, e.g. jack force / platen area).

**Offers and checklist rows** (all read 2026-12-12):
- **Open offers (kit-open, assembled-open): 18 rows**, each pointing at its open tool (tool_ref).
- **Commercial checklist rows (D-prj-6): 22.** Each holds the product, page, price, whether open firmware can be
  flashed, and meets_json (which open tools it meets the standard of: yes / unclear / no).
- Every offer reports whether its open tool is simulated yet (the capability's tool_ref names a simulation model).
  Only the Voron 0.2 and 2.4 350 are simulated today.
- The Piccola CNC is left out until its announced open licence files are published.

**Findings about the open routes:**
- **Printers:**
  - Voron 0.2 and 2.4 kits are plentiful (LDO, Formbot, FYSETC).
  - Built Vorons are rare: voronkits.com and Fitzprints for the 2.4; only CN / IN builders for the 0.2.
- **CNC:** Milo V1.5 kits are drying up. V2.0 (GPL-3.0, 348 x 210 x 120) is the successor and its own reference
  (D-prj-7). No Cascade kit exists.
- **Laser:** no openly licensed laser is sold as a kit or built; the only route is to contact InMachines.
- **Press:**
  - The open sheet presses (FAST lab, Precious Plastic) are well under 5 MPa, and nothing open reaches 5 MPa at 1 m.
    Our press is new.
  - The FAST lab open PID controller (GPL-3.0, CERN-OHL-S) can replace the controller of any press.

**Caveat:** many vendor sites refused automated reading, so several prices come from search snippets of the vendor's
own page. Re-read them before quoting.

## 3. Phases

- **prj-1 (built 2026-12-12):** the above.
- **prj-sim (Dustin 2026-12-12: "for open source tools we likely want to make them all fully simulated"):**
  - give every open tool a full simulation model (as the Voron digital twins are), set its capability tool_ref;
  - derive its limits from the simulation where the design does not state them (e.g. Trident Z height, press
    force).
- **prj-2:**
  - link options to supplychain SupplySourceProfile / PriceCitation;
  - check the commercial CNC rows against Milo V2.0 (now 'unclear');
  - add a self-source route (print the parts on a member's printer: ToolAccess self-manufacturable);
  - assembly-hours per route into the weeks estimate.
- **prj-3:**
  - derive needs from a part-variant target through worksite-part-feasibility per member;
  - material sourcing through supplychain.
- **prj-4:**
  - scheduling: put the chosen steps on the members' calendars (CalendarEvent proposals, never automatic);
  - overlap of several members' maker time at one site.

## 4. Rulings (D-prj; adopted 2026-12-12 under Dustin's "go with your judgement")

- **D-prj-1:** People are AccessProfiles; schedules are their own CalendarEvents (category maker-time). No second
  person row.
- **D-prj-2:** The route order is Dustin's. People routes come before purchases. Among purchases a known fit beats an
  unknown one, then route order.
- **D-prj-3:** Prices are never converted between currencies; totals are per currency.
- **D-prj-4:** An option is held to the same envelope bar as a machine. A spec the vendor does not state makes it
  unknown.
- **D-prj-5:** A design under an NC licence or Prusa OCL is not "open" for kit / assembled-open routes. It may still
  appear as a commercial route on the strength of its open firmware.
- **D-prj-6 (Dustin, 2026-12-12):** "we do not record details or simulations about non-open-source, all we want is a
  checklist of what open source options they can meet the same standards as. The commercial options are a way to fill
  gaps." A commercial product is one checklist row (meets_json). It carries no specs, comparison, notes or
  simulation, and it is offered only for a reference it is ticked "yes" (a fit) or "unclear" (unknown) against.
- **D-prj-7 (Dustin, 2026-12-12):** Milo V1.5 and V2.0 are different use cases, so both are reference tools.
  V1.5 is the smaller, cheaper mill (60 mm Z); V2.0 has more Y and Z travel. Needs name the one they want. The V2.0 kit
  also meets V1.5 needs, but not the other way round.
- **D-prj-8 (Dustin, 2026-12-12):** "kits and full sets of open source tools are both fully open source options that
  can be first class simulated, only commercial non open source options should be defined strictly in reference to
  open source equivalents." Each open design is its own tool, with its own limits and, in time, its own simulation.
  Open offers are never compared with a "reference". Only commercial rows are defined against open tools.

## 5. Progress

- **2026-12-12 prj-1:** maker_projects selftest 31/31 (with the D-prj-6 checklist); prj-1b (D-prj-7, D-prj-8): 35/35; worksites 45/45; module-system tests at baseline; used-DB boot,
  then merged.
