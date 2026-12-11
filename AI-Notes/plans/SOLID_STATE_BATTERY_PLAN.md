# SOLID-STATE BATTERIES: materials and processes for the tech tree (arc `ssb`)

Status: tech-tree nodes ADDED 2026-12-08 (all "Shell"), priority set by §6; nothing else built. Uncommitted.

Dustin 2026-12-08: "can you look through this and determine the materials and processes we need accounted for in the
tech tree to be able to develop solid state batteries as well". "This" was a pasted answer from another AI chat about
sodium beta-alumina: ion trapping, recovery methods, an Arrhenius hopping model, and a self-maintaining layered
battery. An AI answer is NOT a source here: it sets the direction, and every value and mechanism is to be cited before
any row carries it. Earlier inputs: his notebook (OPEN_ROUTES_LOCALIZABILITY_PLAN Appendix A, p7-p8).

## 1. The direction, from his words

- Notebook p7: sol-gel Li-ion solid-state for the LIGHTWEIGHT portable battery; Na-ion with geopolymer for the
  HEAVYWEIGHT one. Heavy candidate NZSP (sodium zirconium silicon phosphate, NASICON-type): make the ceramic or find
  sol-gel / geopolymer equivalents. Mid-weight: PEO polymer-ceramic composites (PEO + lithium salt + ceramic
  particles), warning: room temperature only. Capacitor-oriented microchip dies and cells for energy and battery
  management.
- Notebook p8: LiPON thin-film electrolyte, usually RF-sputtered: a reference material for the PVD process.
- 2026-12-08 (paste): sodium beta-alumina as a candidate electrolyte: rigid ceramic framework, mobile sodium
  population. A "microfabricated battery architecture with independently managed layers": each layer monitored for
  rising ionic resistance (EIS separates bulk, grain-boundary and interface resistance), isolated, put through a
  recovery cycle, retested, returned. Goal: reversible degradation corrected periodically, not accumulated.
- Standing rule from the wafer plan applies: hard processes are acceptable, RARE FEEDSTOCKS ARE NOT. So each
  electrolyte is graded by its feedstocks' abundance (lithium, zirconium: to check and cite).

## 2. What the tree must hold

Materials (new; to become core materials with cited sections before any value is used):

| material | role | feedstocks (chemistry: formula-level, cite before seeding) | abundance note |
|---|---|---|---|
| sodium beta-alumina (beta / beta'') | Na-ion solid electrolyte (heavyweight, the paste) | alumina + a sodium source (soda ash: a price row `soda-ash` exists) + a stabiliser (to cite) | Na, Al abundant; stabiliser to check |
| NZSP (NASICON) | Na-ion ceramic electrolyte (notebook p7) | Na, Zr, Si, P sources | zirconium: to check against the rare-feedstock rule |
| LiPON | thin-film Li electrolyte (notebook p8) | lithium phosphate target + nitrogen, by PVD | lithium: to check |
| PEO-ceramic composite | mid-weight polymer electrolyte (notebook p7) | PEO + lithium salt + ceramic particles | room temperature only (existing pending MaterialNote) |
| Na-ion anode / cathode | electrodes | OPEN: no candidate stated by Dustin yet; classes to survey and cite | - |
| current collector | aluminium foil (feedstock `aluminium@foil` exists) | - | abundant |
| seal / encapsulation | keep moisture and air out | existing `encapsulation` node | - |

Processes:

| process | machines (tool chain) | existing nodes it builds on |
|---|---|---|
| electrolyte powder synthesis (solid-state calcination or sol-gel) | furnace, mixing / milling | ceramics-composites, sol-gel |
| forming thin electrolyte layers (pressing / tape casting / deposition) | press, caster, or PVD | os-pvd (LiPON), wax masks |
| sintering with sodium-loss control | refractory furnace + thermocouple logger | refractory-furnace, thermocouple-logger |
| cell assembly: layer stack, collectors, sealing in a dry atmosphere | glovebox / dry box (gap), press | encapsulation |
| characterisation: EIS (bulk / grain boundary / interface), phase check (beta vs beta''), density | impedance analyser / potentiostat (NEW research tool), XRD (gap) | research-tools tree |
| per-layer management + recovery (anneal, field reversal, pulses, rest - all within stability limits, to cite) | layer switching electronics, capacitor microdriver chips (notebook p8) | drive-electronics, battery-semiconductors |
| ion-transport model: Arrhenius hopping, activation energy, trap depth (reversible vs chemical/structural) | simulation | materials tree, multiphysics |

## 3. Nodes added (techtree_seed.py, all "Shell")

- electronics: `na-beta-alumina-electrolyte`, `nzsp-electrolyte`, `lipon-thin-film-electrolyte`,
  `peo-ceramic-electrolyte`, `sodium-ion-electrodes`, `solid-state-cell-assembly`, `battery-layer-management`
  (cross `battery-semiconductors` part-of; furnace / PVD / EIS cross refs).
- raw-supply-chain: `na-beta-alumina-supply`, `soda-ash-supply`, `lithium-supply` (scarcity flagged).
- materials-science: `solid-electrolytes` (ion hopping, activation energy, trapping; the model node).
- research-tools: `eis-impedance-analyzer` (open design to survey; none checked yet).

## 4. Open questions for Dustin

1. Which electrolyte goes first: beta-alumina (paste), NZSP (notebook) or the geopolymer / sol-gel equivalent?
2. Electrodes: no anode or cathode chosen. Survey abundant candidates (cite) before choosing.
3. RULED §7: zirconium not rare; lithium accepted as bought feedstock.
4. Recovery cycles: thermal and electrical limits must come from cited stability windows; none typed.

## 5. Next slices (not started)

ssb-1 core materials + cited sections for the chosen electrolyte; ssb-2 Arrhenius conductivity as EquationDefinition
rows (sigma*T = A exp(-Ea/kT) family, cited) and per-material activation energies; ssb-3 EIS research tool survey
(open potentiostats); ssb-4 routes per D-orl-17/20 (powder -> layer -> sintered electrolyte, with machines);
ssb-5 layer-management model (resistance trend -> recovery decision) as analysis rows.

## 6. Priority: standard, studied, real-world options first (Dustin 2026-12-08: "go with the more standard and studied options in real world use cases first")

Searched 2026-12-08 (sources below; values carried only as "reported", to re-cite on the row when seeded):

| priority | what | real-world standing | key facts (reported) |
|---|---|---|---|
| 1 | sodium beta''-alumina (BASE) electrolyte | the ceramic separator of sodium-sulfur and ZEBRA cells | solid-state reaction, Li2O- or MgO-stabilised; sintered ~1600 C (MgO ~1700 C); Na loss above ~1550 C, reduced by rapid heating, MgO crucibles, Na-rich atmosphere; research alternative: cold sintering < 400 C with NaOH transient solvent |
| 1 | sodium-sulfur cell | grid / stationary storage | molten Na + molten S, 300-350 C; cycling heat usually holds temperature; feedstocks abundant (Na, S, alumina) |
| 2 | sodium-metal-halide (ZEBRA) cell | established; commercial status disputed | ~250-350 C (NaAlCl4 solidifies < 157 C); ~190 C variants reduce cathode degradation; nickel |
| 2 | LiPON thin film | the studied thin-film microbattery electrolyte | RF magnetron sputtering most common, reactive N2 at ~0.1-10 Pa; ~6e-7 S/cm at room temperature; gated by os-pvd + vacuum pump; lithium |
| 2 | Na-ion electrodes (room temperature) | commercial Na-ion (liquid electrolyte) | hard-carbon anode; cathodes: layered oxides / polyanionic / Prussian blue analogues; CATL Naxtra 175 Wh/kg (Apr 2025, chemistry not confirmed) |
| later | NZSP, PEO-ceramic, sol-gel / geopolymer equivalents | research | - |

What this changes (to put to Dustin): the real-world BASE cells are HOT (250-350 C) with MOLTEN electrodes, not
room-temperature all-solid layers. Following "standard first" means the first battery is a thermally managed
sodium-sulfur cell: the BASE tube or plate is the solid part, and heat, containment and seals are the engineering.
The microfabricated room-temperature layered battery stays the later target (LiPON thin film, or BASE with solid
electrodes: research). New gaps: sodium-metal supply (how sodium metal is made: to cite), sulfur supply, and the
stabiliser choice (MgO abundant but needs ~1700 C; Li2O gives the best reported beta'' fraction at 1600 C but is
lithium).

Sources:
- Sodium-sulfur battery: https://Www.wikipedia.org/wiki/Sodium-sulfur_battery
- ZEBRA battery: https://Www.wikipedia.org/wiki/ZEBRA_battery ; patent US 10964941 (operating range, NaAlCl4 157 C):
  https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10964941
- Molten Na batteries review (Frontiers 2024): https://www.frontiersin.org/articles/10.3389/fbael.2024.1369305/full
- Intermediate-temperature Na-metal-halide review: https://pmc.ncbi.nlm.nih.gov/articles/PMC8231633
- Cold sintering of beta''-alumina (J. Mater. Chem. A 2021): https://pubs.rsc.org/en/content/getauthorversionpdf/d1ta05933e
- Li2O vs MgO stabilised beta''-alumina (Korean study): https://koreascience.kr/article/JAKO201219064214012.page
- Na2O loss in sintering (J. Ceram. Soc. Japan): https://www.jstage.jst.go.jp/article/jcersj1988/98/1139/98_1139_630/_article/-char/en
- beta''-alumina patents: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4946664 ,
  https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4113928
- Na-ion review (Batteries 2026): https://www.mdpi.com/2313-0105/12/4/131 ; IRENA Na-ion brief 2025:
  https://www.irena.org/-/media/Files/IRENA/Agency/Publication/2025/Nov/IRENA_TEC_Sodium-ion_batteries_2025.pdf ;
  layered oxide / hard carbon review: https://pubs.rsc.org/en/content/articlepdf/2026/ta/d5ta07726e
- LiPON: https://pmc.ncbi.nlm.nih.gov/articles/PMC6747562 ; https://par.nsf.gov/servlets/purl/10283553 ;
  https://hal.archives-ouvertes.fr/hal-00548670

## 7. Rulings (Dustin 2026-12-08)

"zirconium is not rare correct? Lithium is but I think as a bought feedstock it is okay. I do not know of any light
weight non-rare options for ions. Sodium ion for grid scale batteries seemed fine though"

- Zirconium: not rare. Crust ~165 ppm vs copper ~60, lithium ~20, sodium ~23,600 (CRC-based table,
  https://Www.Wikipedia.org/wiki/Crustal_abundance ; LibreTexts gives Na 28,300, Cu 100). NZSP is not blocked by the
  rare-feedstock rule; it stays after the standard options because it is research-stage.
- Lithium: rare but ACCEPTED as a bought commercial feedstock (origin `commercial-feedstock`, D-orl-17) for the
  lightweight batteries (LiPON thin film, Li-ion).
- Sodium: the grid-scale / heavyweight ion (BASE, sodium-sulfur first).
- Lightweight non-rare ions: none in real-world use known to either of us. Candidates in the research literature
  (potassium; multivalent magnesium, calcium, aluminium) are recorded here only as "watch", not tree nodes.
- Still open: Q1 (is the hot sodium-sulfur cell the right first build?) and the stabiliser (MgO vs Li2O).

## 8. ZEBRA vs LiPON (Dustin 2026-12-08: "would ZEBRA be comparable to LiPON in performance?")

Not the same kind of thing: ZEBRA is a whole large cell (hot, molten electrodes, BASE separator); LiPON is the
electrolyte of thin-film microbatteries (room temperature, micron layers). Reported figures (re-cite on rows):

| | ZEBRA (Na-NiCl2) | LiPON thin-film Li cell |
|---|---|---|
| operating temperature | 270-350 C (190 C research variant) | room temperature |
| specific energy | ~90-140 Wh/kg practical cell (theoretical 788 Wh/kg) | ~350 Wh/kg, ~800 Wh/L for the FILM STACK (substrate + package excluded) |
| how much energy | kWh-scale modules | ~1 mWh/cm2 ceiling on planar substrates (Sandia): 1 Wh needs ~1000 cm2 of film |
| cycle life | 5000 nameplate cycles over 7 years lab; 15-year calendar life; 20-year design (3500-4500 cycles) | thousands of cycles; one LiPON cell ~90 % after 10,000 (single compiled-table entry, unverified); Wikipedia ~1200 |
| electrolyte trick | hot BASE conducts well | poor conductor (~6e-7 S/cm) made usable by being ~1 um thin |
| use | grid / vehicle bulk storage | on-chip, sensors, memory backup |

Consequence for the plan: a thin-film LiPON stack is a microfabrication technology (fits the "independently managed
layers" idea) but not a portable-pack capacity technology at planar areas; a lightweight portable pack needs thick
or 3D-structured layers, or conventional Li-ion (bought). ZEBRA / Na-S stay the grid-scale route.

Sources: https://pmc.ncbi.nlm.nih.gov/articles/4753253 ; https://Www.wikipedia.org/wiki/ZEBRA_battery ;
https://publica.fraunhofer.de/handle/publica/469817 ; https://www.sandia.gov/app/uploads/sites/163/2022/04/PR18_4_Guosheng-Li_OE_peer-review.pdf ;
https://pmc.ncbi.nlm.nih.gov/articles/PMC8231633 ; https://www.pnnl.gov/news-media/low-temperature-battery-design-shows-promise-grid-energy-storage ;
https://www.frontiersin.org/api/v4/articles/625123/file/Table_1.docx/625123_supplementary-materials_tables_1_docx/2 ;
https://researchgate.net/profile/LM_Goncalves/publication/222406644_Integrated_Solid-State_Film_Lithium_Battery/links/0fcfd5092fdb304414000000.pdf ;
https://www.osti.gov/servlets/purl/1360797 ; https://wikipedia.com/wiki/Thin-film_battery

## 9. Two goals; lithium from recycling (Dustin 2026-12-08)

"We also want grid scale batteries, but thin film solid state batteries are a seperate and likely necessary goal.
If we cna do recycling only lithium that may be acceptable for now."

- GOAL A `grid-scale-sodium-battery`: BASE + sodium-sulfur first, ZEBRA second (abundant feedstocks).
- GOAL B `thin-film-solid-state-battery`: LiPON thin-film microbattery, room temperature, the managed-layer power
  source. Cathode to choose with citations (LiCoO2 classic but cobalt scarce; LiMn2O4 / LNMO seen with LiPON).
- Lithium: the accepted origin is RECYCLED only, for now (`lithium-recycling-supply`, orl origin `recycled`); this
  supersedes "bought is OK" from §7. The recovery route and its machines are a new feedstock route to cite.

## 10. Lithium alternatives for the thin film (Dustin 2026-12-08: "is there an alternative to lithium like gallium?")

- Gallium: not a battery ion carrier. Roughly as scarce as lithium (~19 ppm crust, CRC table - re-cite), produced as
  a by-product of alumina (Bayer) and zinc refining. Its battery uses are side roles (liquid-metal anode alloys, a
  dopant in garnet Li electrolytes) - both still lithium cells. Not a route away from lithium.
- Closest real alternative for GOAL B: NaPON, a sodium analogue of LiPON (Univ. of Maryland, deposited by ALD):
  reported 1.0e-7 S/cm at 25 C (2.5e-6 at 80 C), Ea 0.53 eV, 0-6.0 V window vs Na/Na+, stable against evaporated
  sodium; first nanoscale all-solid-state Na cell (ALD V2O5 cathode + NaPON) > 100 cycles at room temperature (2023).
  ~6x lower conductivity than sputtered LiPON (~6e-7), offset by thinness. Research-stage, not commercial. Deposited by
  ALD, not sputtering (a new machine gap; sputtered NaPON: not found yet). Abundant sodium; vanadium cathode to check.
- Others (research): potassium (abundant, heavier), magnesium / calcium / aluminium (multivalent) - watch only.
- Proposal (not seeded until Dustin rules): a `napon-thin-film-electrolyte` node as the sodium successor of
  lipon-thin-film-electrolyte, plus an ALD machine node.

Sources: https://pubmed.ncbi.nlm.nih.gov/32315520/ ; https://ireap.umd.edu/node/1833 ; https://ireap.umd.edu/node/2301 ;
https://drum.lib.umd.edu/handle/1903/29131 ; https://isr.umd.edu/news/story/advance-made-towards-nextgeneration-rechargable-batteries

## 11. Ruling (Dustin 2026-12-08): "commercial feedstock is also fine, NaPON might be a good end goal if they are able to make it and prove it works at thin film scales"

- Lithium for GOAL B: commercial feedstock OR recycled (supersedes §9 "recycled only").
- NaPON: END GOAL for GOAL B, conditional - adopt once made and proven in a thin-film-scale cell. Seeded
  `napon-thin-film-electrolyte` (deps ald-reactor, lipon-thin-film-electrolyte; successor of the thin-film goal) and
  `ald-reactor` (dep vacuum-pump; open design to survey).

## 12. General rule (D-orl-22, Dustin 2026-12-08)
Rare materials (lithium, cobalt, gallium, ...): commercial + recycled feedstocks only; no open-from-raw route.
Lithium supply therefore = commercial or recycled, permanently, with NaPON as the abundant substitute end goal.

## 13. Thermal energy storage, paired with hot batteries (Dustin 2026-12-08)

"For hot running batteries, we also want to develop thermal energy storage solutions. So pairing hot batteries with
thermal energy storage as solutions may be a good idea. We should have hot thermal energy storage and cold thermal
energy storage as their own technologies we need as well. And then usign things like vacuum pumps, we will want to make
materials to split hot and cold streams to store energy as hot or cold or both dependening on the machine."

Seeded (electronics tree, Shell): `thermal-storage-hot`, `thermal-storage-cold`, `vacuum-insulation` (dep
vacuum-pump), `hot-cold-stream-splitting` (heat pumps / refrigerators / vortex tube), `carnot-battery` (hot + cold
store + splitter), `hot-battery-thermal-pairing` (Na-S + hot store + vacuum insulation; part of the grid goal);
supply `nitrate-salt-supply`.

Standard, studied options first: molten nitrate salt (concentrated solar practice) and rock / sand beds for hot;
ice / chilled water for cold; vapour-compression heat pumps for splitting. Reported: molten-salt Carnot batteries
store upwards of ~600 C at ~30 % power-to-power round trip, mostly pilot / demonstration (Danish Energy Agency).

Open: (1) which hot medium first (nitrate salt vs rock / sand); (2) the store temperature vs the Na-S 300-350 C window;
(3) working fluids for the heat pump (refrigerants: check licences/hazards; CO2 or air are abundant); (4) materials
for the splitter heat exchangers and seals.

Sources: Vecchi et al. 2022 https://research.birmingham.ac.uk/files/179865334/1_s2.0_S2352152X22017704_main.pdf ;
Novotny et al. 2022 https://www.mdpi.com/1996-1073/15/2/647 ; Dumont et al. 2020
https://orbi.uliege.be/bitstream/2268/251473/1/2020-Dumont_et_al_CarnotBatteryReview.pdf ; Danish Energy Agency
https://ens.dk/media/6447/download

## 14. Rulings (Dustin 2026-12-08): "rock and sand first and foremost, either co2 or air"
- Hot storage medium: packed rock / sand beds FIRST (new supply `rock-sand-supply`); nitrate salt later.
- Heat-pump / splitter working fluid: CO2 or air only; no synthetic refrigerants.
- Next to cite: rock/sand thermal properties and cycling (cracking) limits; packed-bed + air heat-pump practice.
