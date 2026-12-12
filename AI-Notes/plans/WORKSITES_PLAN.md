# Worksites plan (arc wks)

**Request (Dustin, 2026-12-12):** "I think we should be able to just manually set those normal temps per worksite. A worksite/workshop defining object may be something we need as well, including:
- what machines you have;
- what policies there may be that restrict things further. For example, requiring people with certifications or sign-off certs to do certain work, and restrictions on the material people are allowed to use beyond just the foundational longevity limit, like how libraries and makerspaces often only allow people to 3D print using PLA."

## 1. Survey (what already existed)

- **mech access** (AccessProfile, ToolAccess):
  - `AccessProfile.held_signoffs_json` lists the sign-offs a person holds.
  - `ToolAccess` holds `signoff_required` and `prerequisite_signoffs_json` per profile x capability.
  - `ToolAccess.venue_ref` was already a bare venue name.
- **mech manufacturing:** ManufacturingCapability and ManufacturingLimit. The limits' group `material` lists the materials a machine can print.
- **shopprofiles:**
  - The Nova Labs fleet (8 capabilities).
  - Three sign-offs, cited.
  - `SIGNOFF_CLASSES` (normal-fdm / multi-filament-fdm / uv-resin).
- **zones SiteDefinition:** a 3-D site capture (name, display name, notes). It has no conditions, machines or policies.
- **thermal_schematics ThermalEnvironment:** generic climates (workshop, unheated garage, electrical bench). These are not places.

Nothing held a place's conditions, its own machine list, or its material and certification policies.

## 2. Shape (wks-1, built)

Module `worksites` (requires mech). Rows:
- **Worksite:** kind, venue_ref (= ToolAccess.venue_ref), zone_site_ref (optional zones capture). No address.
- **WorksiteCondition:** one number per row, editable on the page:
  - quantities: ambient-min-C, ambient-max-C, humidity-max-pct, noise-limit-dBA, mains-V, mains-Hz, circuit-limit-A;
  - `stated` false = unknown to every check.
- **WorksiteMachine:**
  - machine_ref names a capability.
  - machine_class is the class a policy names.
  - readiness follows mech READINESS.
- **WorksiteCertification:** its name is the exact sign-off id held in AccessProfile. It carries covered classes and prerequisites.
- **WorksitePolicy:**
  - kinds: certification-required, material-allowlist, material-blocklist, material-any, supervision-required, ppe-required;
  - applies_to by machine class / machine / process / work;
  - basis: cited / stated / example.

Analyses (each with a one-node solution):
- **worksite-check** (read-only) gives a verdict: blocked > unknown > allowed-with-conditions > allowed. Its rules:
  - the machine is at the site and ready;
  - each policy that applies (certification chains with prerequisites, material lists);
  - the profile's ToolAccess sign-off;
  - the machine's own material list.
- **worksite-summary** (read-only) lists what is not stated.
- **worksite-set-condition** is the page's edit box.

**Thermal link:** a ThermalSchematic's environment may name a Worksite. It is solved only at the site's stated ambient ends; an unstated end is reported as a gap.

**Page:** `/display/worksites`. It shows worksites (select one), then conditions (editable), machines, certifications, and policies.

**Seeds:**
- **worksite:nova-labs**, built from the shopprofiles fleet and sign-offs (named, not re-typed).
- **worksite:home-workshop-dustin:** SV08 and Voron 0.2, both in parts.
- **worksite:example-library-makerspace:** a template that allows PLA only for FDM classes (basis example).
- No condition is stated by any seed.

## 3. Phases

- wks-1: built (above).
- **wks-2 (built 2026-12-12):** `worksite-part-feasibility`. Mech's profile feasibility gained an optional
  `site_policy` callable; mech still imports nothing from worksites.
  - The site is found by the ToolAccess venue, else by the single worksite that records the machine. A machine
    recorded at several sites gives a gap.
  - A material rule that blocks excludes the machine ("site policy: ...").
  - A missing site certification joins `needs`, and `now` moves to `after-sign-offs`. A certification already on the
    ToolAccess row is not named twice.
  - An unknown rule (e.g. no material policy) leaves the candidate in place, undetermined, with a `site:` gap.
  - Supervision / PPE are carried as `site_conditions`.
- **wks-3 (built 2026-12-12; Dustin: "assign ownership and/or membership and types of workspaces, and cost to retain
  access ... access hours limit how much a person could possibly choose to work ... define individual people and their
  availability and certifications ... whether a workspace or tool is personal or privately owned and be able to
  determine policies based on that"):**
  - **Ownership** on Worksite and WorksiteMachine. A private site needs standing; another person's personal machine
    needs its owner's permission. Policies can match on ownership, and `membership-required` names the roles that
    satisfy it.
  - **WorksiteMembershipTier:** fee per period (unstated = unknown), access hours, hours cap.
  - **WorksiteMembership:** a person's role and tier at a site.
  - **PersonAvailability:** weekly windows and a weekly maximum, set by hand.
  - **People are AccessProfiles.** Household's PersonSchedule / PersonSkill were surveyed. They are meal-planning busy
    blocks and kitchen skills, and are not imported (household is not a dependency); reading them is a later step.
  - **Analyses:**
    - worksite-access (hours a week = availability x tier hours x site hours, capped; cost);
    - worksite-work-plan (weeks and cost for a job of N hours);
    - worksite-routing-check (a making / assembly routing, step by step);
    - worksite-set-availability.
  - The part-feasibility hook now also turns "membership at <site>" and "<owner>'s permission" into unlock steps.
  - **Nova Labs, cited 2026-12-12:**
    - "Get 24/7 access with Key Membership" (nova-labs.org);
    - "Move up to Key or Business IC Membership for 24/7 access" and "only members can come back to use the tools"
      (novalabs.wildapricot.org).
    - Fees are NOT recorded: the pricing page is a Notion page that renders only in a browser. Other levels' hours
      are not stated.
- wks-4: material policies follow material families (e.g. "PLA and PLA blends"), via the arc mfr family tree.
- wks-5: hazard classes (fume, dust, resin, hot work), so policies can name hazards rather than materials; connect to the byproduct-closure rule.
- wks-6: certification expiry and renewal dates.

## 4. Rulings (D-wks; adopted 2026-12-12 under Dustin: "on other issues just go with your judgement")

- **D-wks-1:** Conditions start unstated. A check never assumes a typical room.
- **D-wks-2:** A site with no material policy makes a material question *unknown*, not allowed.
- **D-wks-3:** ThermalEnvironment stays for generic climates. Worksites are places, and either can be a schematic's environment.
- **D-wks-4:** Nova Labs' material policy is not recorded until it is read from a Nova Labs page or stated by a member.
- **D-wks-5:** A worksite holds no private address. A public venue may carry its already-cited public note: Nova Labs reuses the shopprofiles venue note.

## 5. Progress

- **2026-12-12 wks-1:**
  - worksites selftest 20/20.
  - thermal 32/32, shopprofiles 32/32, mech access 41/41.
  - Module-system tests at baseline.
  - Used-DB boot, then merged to dev-holiday.
