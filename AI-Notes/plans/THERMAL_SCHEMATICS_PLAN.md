# Thermal schematics and the Thermal Bench (arc tsc)

**Started:** 2026-12-12, econ-core, holiday branches (framework `econ/tsc1-20261212` from `dev-holiday`).

## The ask, in Dustin's words

> "we did also need a thermal systems schematics as well most likely for things like fans (BTUs) equalizing with external
> temp, purposeful thermal circuits, thermal sources and other ways of conducting, diffusing, and equalizing temperature.
> As well as setting definitions of required temperature ranges for functioning. Like for a example a battery needing to
> be within a specific range to actually charge, a mechanical part must stay under a particular temperature to prevent
> excess thermal expansion that causes failure, and other things I may not be accounting for.
>
> A Thermal Schematic and Thermal Bench is likely something we need in general"

## 1. What already exists (survey 2026-12-12, framework dev-holiday 9efc38e1 + suite plans)

| Where | What | Reuse |
|---|---|---|
| board `ThermalSystem` / `ThermalSolution` / `ThermalMitigation` / `BenchConditions` (BENCH_SOLUTION_SIM_PLAN §5, CATOM_CONFIG_PLAN) | Electrical Bench heat template: open air, allowed helpers (clip-on sink Rth K/W, fan airflow m3/h), ambient range | a `ThermalMitigation` becomes a thermal element (sink = resistance, fan = airflow); the class names are taken, so the new rows are `ThermalSchematic*` / `ThermalNode` / ... |
| pcb `PartThermalModel` | datasheet Foster pairs junction→reference, Tj max | Foster→Cauer ladder (`engines.thermal_cauer`) wires a part into a schematic; Tj max = a window |
| pcb `PartTemperatureBehaviour` (TEMPERATURE_PLAN tmp-1) | a part's rated operating range t_min / t_max | read as a window, never copied |
| `engines.thermal_rc`, `engines.thermal_cauer`, `engines.fem_plate_thermal`, `fem_plate_transient`, `winding_thermal`, `multiphysics_adapters._thermal_rc`, solenoid `thermal_network` | part-, board- and solenoid-specific thermal models | the general network engine is new; the specific ones stay and can feed it |
| `thermal_windows.ThermalProcessingProfile` | wax melt / smoke processing windows | a different thing (process window); not touched |
| material vocabulary | `thermalConductivity`, `specificHeat`, `thermalExpansion`, `maxServiceTemperature`, `glassTransition`, `heatDeflection`, `vicatSoftening` | node capacity, conduction, CTE and service windows read the core material; no emissivity yet (added with a source) |
| casting / pspp `max_service_temp_c` | per-row service limits | read where the node's part is one of those rows |
| mech_press | `hydraulic_side_temp` and `oil_thermal` read unknown / needs-check (no heat path model) | the first test case |
| mech_faults | rules over detectors, `fm-mech-overheat` | thermal faults are new rules over a `thermal-window` detector |

Nothing general exists: no schematic of heat paths that is not tied to one board, one solenoid or one press.

## 2. Shape

A **thermal schematic** is a lumped thermal network — the circuit-diagram equivalent for heat:

| Circuit | Heat | Element kinds (seeded `ThermalElementKind` rows) |
|---|---|---|
| node voltage | node temperature (°C) | `ThermalNode`: a part or a volume of air / oil / water; capacity J/K = mass × specific heat (from the material) or stated |
| ground / supply | boundary held at a temperature | node `boundary` = ambient (follows the environment) or fixed (a stated coolant temperature) |
| resistor | conduction, contact, convection, radiation | `conduction` λA/t (λ from the material), `contact` h_c A or R, `resistance` R K/W (a datasheet heat sink), `convection` hA with h stated or from a cited correlation (natural / forced, nonlinear in ΔT), `radiation` εσA(T_a² + T_b²)(T_a + T_b) |
| current source | heat put in | `heat-source` P W (losses, friction, a part's power), `heater` P_max W with a thermostat on a node (set point, hysteresis) |
| directed coupling | a fan / pump moving a fluid | `airflow` ρ c_p V̇ (W/K) from the upstream node into the downstream node; reported in W and BTU/h |
| capacitor | heat capacity | on the node |
| (later) | phase change, Peltier, heat pipe, coolant loop, Cauer ladder of a part | `ThermalElementKind` rows added as their data arrives |

**Temperature windows** (`ThermalWindow`) are the requirements: a subject (a node, or a part key every matching node
carries), a purpose (operate / charge / discharge / store / hold-fit / process), a band (minimum and / or maximum,
`given` says which), when it applies (always, or only in a stated state such as `charging`) and a basis:

- `datasheet` — a cited part figure (a cell's charge window, a fan's operating range, Tj max);
- `material` — derived from the node's core material (`maxServiceTemperature`, `glassTransition`, `heatDeflection`);
  a material holding none is a gap, never a pass;
- `cte-clearance` — derived: two parts of length L with a clearance c close it when
  L (α_in ΔT_in − α_out ΔT_out) ≥ c (ΔT from the assembly temperature). With both parts at one temperature this is a
  band, T_max = T_assembly + c / (L (α_in − α_out)); with separate nodes it is checked on the run;
- `standard` / `limit` — a cited rule (e.g. the press's 65 °C oil limit, a winding insulation class).

**Environments** (`ThermalEnvironment`): ambient min / max (and later a day cycle). A **run** (`ThermalRun`) solves the
schematic at each ambient extreme — steady (Newton on the nonlinear conductances, thermostat holding its set point
when its power suffices) and, when asked, transient (implicit Euler, thermostat switching) — and grades every window:
`occurs` (outside the band), `near` (inside but within the window's margin), `clear`, `unknown` (a value missing).

Engine: `materialsScience/engines/thermal_network.py` (pure functions, numpy only). Rows and analyses in a new module
`thermal_schematics`. Faults: mech_faults rules with detector `thermal-window` (over-temperature, under-temperature,
thermal jam / loosening).

## 3. Phases

- **tsc-1** — engine + rows + seeded element kinds + windows + environments; analyses `tsc-solve` (one schematic),
  `tsc-windows` (the windows that apply to a schematic, with their bands). Test cases:
  1. **the press** (`tsc-from-press`): heated platen (thermostat heater), insulation board, bolster / cylinder plate,
     cylinder oil, ambient; windows: oil ≤ 65 °C (press LIMITS), insulation board max; this turns the press's
     `hydraulic_side_temp` unknown into a number where the inputs exist;
  2. **a battery pack charging** in a box with a fan: cell charge window from datasheets; cold-ambient case;
  3. **a CTE fit**: a hot platen in cold guides / a steel shaft in an aluminium bore — the derived T_max.
- **tsc-2** — faults: `thermal-window` detector + rules in mech_faults; suggestions (heater on a thermostat for a cold
  charge, fan / sink for overheat, change a clearance or material for a jam) as suggest-only (D-mfd-4).
- **tsc-3** — the **Thermal Bench**: a configured page (`/display/thermal-bench`, no custom Angular) over the rows and
  analyses: schematics, nodes, elements, windows, environments, runs; buttons run the seeded solutions. The drawing of
  the schematic is a request to Codex (visualization); the page works from tables first.
- **tsc-4** — imports: board `ThermalMitigation` rows as elements, pcb `PartThermalModel` as a Cauer ladder,
  `PartTemperatureBehaviour` as windows; mech network losses (motor I²R, friction) as heat sources.
- **tsc-5** — transient scenarios: day cycle, duty cycles (press cycles per day, charge / discharge), warm-up time.

## 4. Rulings (proposed by econ-core 2026-12-12; adopted the same day under Dustin: "on other issues just go with your judgement")

- **D-tsc-1** — its own module `thermal_schematics` and engine, not a domain added to the mechanical network: the
  mechanical sim is an explicit RK4 for motion; thermal networks are stiff and nonlinear (radiation, natural
  convection, thermostats). Coupling is by reference (a heat source names the element whose loss it is).
- **D-tsc-2** — the Electrical Bench's thermal rows and the pcb part models are read, never copied or renamed.
- **D-tsc-3** — windows are rows with a basis; derived windows (material service limits, CTE clearances) are computed
  from material rows on each run, never typed; a missing value makes the window `unknown`.
- **D-tsc-4** — thermal faults are mech_faults rules (data) over one `thermal-window` detector; suggestions stay
  suggest-only.
- **D-tsc-5** — the Thermal Bench is a configured page; its drawing goes to Codex.

## 5. Progress

### 2026-12-12 — tsc-1, tsc-2 and tsc-3 built (framework `econ/tsc1-20261212`)

**Data:** sourced values are in `research_notes/thermal_schematics_data.md`. Every value there has its source and licence; anything not found is listed.

**Engine:** `materialsScience/engines/thermal_network.py`.
- Steady state: a Picard loop, with active sets for thermostats. Transient: implicit Euler.
- Fan and pump streams are directed links, reported in W and BTU/h. BTU/h uses NIST SP 811 B.8.
- Checked against closed forms: conductance, radiation, the three thermostat modes, RC warm-up, warm-up time, and fan energy balance.

**Module:** `thermal_schematics`.
- **Rows:** ThermalElementKind, ThermalEnvironment, ThermalSchematic, ThermalNode, ThermalElement, ThermalWindow, ThermalRun.
- **Air properties:** CoolProp 8.1.0 (MIT), −40..200 °C, with no extrapolation.
- **Convection:**
  - Churchill-Chu for vertical plates, and Jaffer 2023 for horizontal plates facing up and down. Both are CC BY.
  - A laminar flat-plate formula (CC BY). Above Re 1e5 it raises, because no turbulent form is held.
- **Emissivity:** NASA RP-1121, plus wood from Barreira 2021. Oxidised steel is not held.
- **Contact:** NASA TM-104554.

**Honesty rules:**
- An element with no value leaves every window of its case `unknown`. The partial grade is kept.
- A radiation element missing only its emissivity is solved at every corner of [0, 1]^n. This is sound because each node temperature is monotone in each conductance. A grade that agrees at every corner is firm.

**Windows (seeded):**
- Press oil ≤ 65 °C (Enerpac L4215; Eaton V-VLDI-MC011-E).
- Cells:
  - Samsung 25R: charge 0–50, discharge −20–75.
  - NCR18650B: charge 0–45, discharge −20–60, storage −20–50.
  - LG MJ1.
  - ANR26650: both sheet revisions are held.
- Delta 120 mm and 80 mm fans, SKF LGMT 2 grease.
- Winding classes A/B/F/H (DOE 2014, SF 1.15).
- NdFeB N–AH (Eclipse).
- CTE fits are derived from the core materials on each run.

**Test cases (environments are labelled knobs: workshop 5–35 °C, unheated garage −10–40 °C):**

1. **Press heat path (`tsc-from-press`):**
   - Water-cooled bolster: clear. The water takes 1610 W (5494 BTU/h) at 1×1 m (64 W at 200×200).
   - Uncooled bolster: over 65 °C **for any emissivity** (95–110 °C as a black body, 150–175 °C with no radiation). This assumes the bolster's lower face is its only way out.
   - Ventilated gap: the stated flow is past the held laminar range, so the solve stops with an error rather than extrapolating.
2. **Four 25R cells rapid-charging in a closed PLA box:**
   - At 40 °C ambient the cells reach 50.6–70 °C, over the 50 °C charge limit at every emissivity corner. The margin is only 0.6 K in the black-body corner.
   - The revision (Delta AUB0812H-E fan plus a 10 W pad heater on a 5 °C thermostat) holds the cells at 5–42 °C. Its charge window is clear. The fan reads near at its −10 °C rating.
   - Charge heat = I²·R_AC, a lower bound.
3. **Al 6061-T6 bushing in an S355 bore (30 mm, 0.015 mm clearance):**
   - The fit closes when both parts reach 72.1 °C.
   - With 3 W in at a 35 °C ambient it is near or clear depending on emissivity, so it reads `unknown`.

**Faults (tsc-2):**
- mech_faults detector `thermal-window`, with rules `thermal-above`, `thermal-below` and `thermal-fit`. Each grades its own end of the band, and the window's consequence wins over the rule's.
- New failure modes: `fm-mech-under-temperature`, `fm-mech-thermal-fit-closure`.
- `mfd-derive thermal=<schematic>`. The mfd-derive rows carry `_converge` so that existing DBs pick up the new input.

**Thermal Bench (tsc-3):** `/display/thermal-bench` is a configured page: schematics (Solve / Faults), runs, nodes, elements, windows, environments, element kinds.

**Open:**
- Drawing the schematic (a request for Codex).
- Transient runs need node capacities: cell cp and steel k/cp for S355 are not in the core.
- No cited oxidised-steel emissivity.
- Real site ambient ranges are needed.
- tsc-4 imports (board ThermalMitigation, pcb PartThermalModel → Cauer).
- Charge start below 0 °C before self-heating: steady state cannot show it; it needs tsc-5 transients.
