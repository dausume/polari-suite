# Noise on traces, from components and from chips (noise) — PLAN, 2026-11-13 (seed rows only; nothing simulated yet)

His words (2026-11-13, quoted):
- "Noise can apparently be caused by traces (fixed on breadboards) and the kind of noise varies per the kinds of components along the trace, and per the microchip as well and what is being used from it."
- "We should start trying to account for signal and drive based noise that gets applied to traces, as well as component originating noise. Make a list of the different kinds of noise and what kind of noise it can create, we should also record noise-recievers and susceptibility to different kinds of noise."
- "This way we can start making noise something we can simulate as well and start planning for that."

Owner: econ, in parallel with pol's HAL step 1 (file split agreed with pol 2026-11-13, §6).

## 1. The model: three tables and one question

Noise always has the same three parts:
- a **source**, also called the aggressor: a part, or a pin used a certain way, that makes a disturbance;
- a **coupling path**: how the disturbance reaches another conductor;
- a **receiver**, also called the victim: an input that misbehaves when the disturbance crosses its margin.

The question every simulation answers is: for this layout, running this firmware, does any receiver see more noise than its margin?

| table | one row is | key facts |
|---|---|---|
| `NoiseMechanism` | a coupling path (capacitive crosstalk, inductive crosstalk, common-impedance/ground bounce, supply ripple, reflection, radiated pickup, contact noise, intrinsic, quantisation) | the physics (formula), the layout facts it needs, the signal features it grows with |
| `NoiseSource` | a part kind or pin use (GPIO edge, PWM, clock, SPI, radio TX, switching regulator, motor, relay, button bounce, power-up glitch ...) | the mechanisms it drives, the frequency / edge / current character, *what it is driven by* (drive strength, PWM duty, firmware mode) |
| `NoiseReceiver` | an input kind or chip input feature (floating input, weak pull-up, edge interrupt, Schmitt, glitch filter, ADC, AREF, UART RX, I2C, crystal, reset, brown-out) | the mechanisms it is susceptible to, the margin facts (threshold, hysteresis, impedance, filter width), the failure it shows |

Every number carries a `basis`: a cited document + page, a module that derives it, or the word `unverified` (a textbook range,
to be replaced by a cite). The same rule as the chip ladder and the HAL rows: nothing guessed silently.

Chip-specific rows name the chip (`soc`): the C3's input glitch filter, its drive-strength steps and its power-up glitch pins are
chip facts, cited from the TRM. The kind-level rows (any floating input, any brushed motor) carry `soc: ''`.

## 2. Reuse (what exists, read from the code)
| need | exists | gap |
|---|---|---|
| the trace geometry | `electrodevice` ncg-5 / lay-0: `BreadboardDefinition`, `ComponentPlacement` (holes `r<N><a-j>`, rails), `BoardJumper`, `breadboard_netlist_seed` | no per-strip length / adjacency; no jumper length; no coupling capacitance per neighbour pair |
| what drives each pin | the HAL: roles + mechanisms per pin (`hal.custom`); board variants (which pin is PWM, UART, button); the C3 IO_MUX FUN_DRV field rows | drive strength / edge rate as a noise fact on the pin |
| waveform simulation | `electrodevice.custom.spice_run` (ngspice, local binary or the eda engines; named refusal without) | no coupling elements (C_m, M, shared L) emitted into the deck |
| event-level injection | the AVR twin scenario flags (`--rx-noise`, `--uart-ber`, `--flip-bit`, `--irq-at`; firmwarefaults sc-0..sc-2) | no "glitch pin X, width W, rate R" on an input pin; nothing ties an injected event to a predicted source |
| receiver facts | the HAL's chip facts (`soc_rules` RULES c), board pin rows | input thresholds / hysteresis / filters as rows |

## 3. Phases (one concern each; each ends in a selftest)
- **noise-0 (this change): the catalogue as cited rows.** `electrodevice.custom.noise_seed`: the three tables, kind-level rows
  `unverified` where only textbook ranges exist, ESP32-C3 rows cited from TRM v1.4 (filter p.162, FUN_DRV p.174, power-up glitches
  Table 5.12-2 p.175). `electrodevice.noise_selftest` checks the shape: known words, every row a basis, every source and
  receiver naming real mechanisms, every `soc` row cited (never `unverified`).
- **noise-1: rows become objects + a door.** `NoiseMechanism` / `NoiseSource` / `NoiseReceiver` treeObjects (one per file,
  objects/noise/), `GET /api/electrodevice/noise/{mechanisms,sources,receivers}`, a `/display/noise` page (three tabs).
- **noise-2: event-level injection (firmware robustness).** A twin flag `--glitch PIN:width_ns:rate_hz[:polarity]` beside
  `--rx-noise` (prf-board-engines `twin_forcing.c`), and a scenario that drives a button / INT0 input with bounce and spikes.
  Gate: the debounced build passes, the undebounced edge build counts extra presses — the receiver row's predicted failure, seen.
- **noise-3: estimate level (the noise budget; 3a couplings, 3b snapshots - feeds the noise view §3b).** From the layout rows: adjacent-strip and jumper parallel lengths -> C_m / M
  (per-unit values cited or `unverified`); from the firmware: which pins switch, how fast, how many at once; per victim
  ΔV_crosstalk ≈ C_m/(C_m+C_victim)·V_swing (edge-limited by the victim's pull), V_bounce = L_gnd·di/dt; compared with the
  receiver's margin -> a per-net table and a warning list ("INT0 runs 12 cm beside the PWM LED strip; weak pull-up; margin ...").
- **noise-4: waveform level.** The same coupling elements emitted into the ngspice deck spice_run already builds; transient runs
  of an aggressor edge into a victim input; the waveform crosses (or not) the receiver's threshold. Gate: noise-3's estimate and
  noise-4's waveform agree in kind on the bench sample.
- **noise-5: on hardware.** A cited bench measurement (logic analyser / sigrok, cmod already reads it) of one predicted case on the
  UNO or C3 breadboard. A prediction that hardware contradicts is a finding, recorded, never tuned away silently.

## 3a. Where a number comes from: three provenances, side by side (his words, 2026-11-13)
"we should be able to do 3 options, cited, self measured, and simulated from physics"

Every coefficient (a coupling's C_m / M / shared L / R, a receiver's margin, a source's edge rate or ripple) is a set of VALUES, each
with a `provenance`:
- **cited**: a document and page (datasheet, TRM, a published breadboard measurement). `basis` = the cite.
- **measured**: on his bench, with the instrument, setup and date, and the raw capture kept (sigrok / cmod already reads logic
  analysers). `basis` = the measurement row id.
- **simulated**: computed from physics out of the layout geometry. `basis` = the method and its inputs, so it is reproducible:
  - analytic closed forms, with no install: two parallel round wires C' = pi*eps / acosh(d / 2r); partial and mutual inductance of
    parallel segments; the breadboard strip as a flat conductor;
  - later, a field solver for real 3-D shapes. That is a new install, and his call.
- `unverified` stays only for a textbook range nobody has cited, measured or computed yet. It is never used in a computation.

Rules:
- All available values are kept; none overwrites another. A coupling may have a cited range, a simulated number and a measurement at once.
- Which one a computation uses is a VISIBLE choice per view (default: measured > simulated > cited, because the bench is the real board).
  The noise view and the click panel say which one was used.
- Disagreement is a finding, not an average. When provenances differ beyond a tolerance the row is flagged ("simulated 3.1 pF,
  measured 5.8 pF on his board: the model is missing something"), which is exactly how the physics model gets better.
- The same three apply to the worst-case numbers: "bound worst (simulated couplings)" against "bound worst (measured couplings)".

## 3b. The noise view (his words, 2026-11-13)
- "a view on the board where components and traces can 'radiate' their 'noise fields' so that it is observable where noise comes from and where it is hitting"
- "a dedicated noise view that can give snapshots at particular times in the simulation of how noise is being broadcast where"
- "aggregating it so that we can account for 'worst case internal noise' as a primary noise view ... the maximum noise our components and traces will
  experience from one another while running and be able to display that data per component we click into"

**What is drawn.** The view is a new layer over the board / breadboard drawing: the pin view (`board.pin_view`, d3), with the breadboard holes
and jumpers from lay-0. It draws each mechanism the way it actually travels, so the picture never suggests a path the physics does not have:
- **Near-field crosstalk** (capacitive, inductive): a field that falls off around each aggressor trace or part. Shaded bands show where it
  reaches a neighbour, and an edge (aggressor -> victim, thickness = coupled amplitude) is drawn for each pair above a floor.
- **Conducted** (ground bounce, supply ripple, kickback): along the NETS, never through the air. The shared ground or supply wire glows,
  and every receiver on that net is marked.
- **Radiated pickup**: a field only from the sources that really radiate (PWM, motors, the radio, switchers). Long or floating wires are
  drawn as antennas.
- **Direct** (button bounce, power-up glitches): a badge on the pin itself. There is no field.
- **Receivers** are outlined by **received / margin** (green < 0.5, amber 0.5-1, red >= 1: a predicted failure). Sources are filled by
  emitted level. One colour per mechanism, chosen by the dataviz rules.

**Snapshot mode** (time). A scrubber over one simulation run. Each frame shows what is emitting and what is being hit at time t:
- **Event level:** the aggressor activity comes from the twin's own timeline. The firmwarefaults VCD (`polari-vcd-window`,
  `ScenarioTraceCycle`) says which pins switch when.
- **Waveform level:** from the ngspice transient (noise-4).
- A frame is a stored row, so any moment can be shared and re-opened ("t = 12.300 ms: PWM edge on D6 hits INT0 at 0.7 of its margin").

**Worst-case mode** (the PRIMARY view, aggregated). Per receiver, per mechanism, two numbers, both shown, never merged:
- **observed worst:** the maximum over every snapshot of every run recorded for this layout + firmware, with the run and t it came from;
- **bound worst:** every aggressor's peak assumed to coincide (a conservative upper bound from the coupling coefficients alone, which needs
  no run). The bound says what COULD happen, the observed says what DID in the runs we have. A red bound with a green observed means
  "possible, not yet seen".

**Click a component or trace.** A panel lists:
- received noise by mechanism and by aggressor (top contributors first, each with its coupling basis);
- its margin, with that basis;
- observed against bound, with the time of the observed worst (a link opens that snapshot);
- what it EMITS as an aggressor, and to whom;
- the mitigations its receiver row lists (pull-up, filter, debounce: the C3's FILTER_EN).

**Rows** (one concern each; all derived and reproducible from the layout + firmware + run, never hand-entered):
- `NoiseCoupling`: aggressor element, victim element, mechanism, coefficient (C_m / M / shared L / R), the layout facts used, basis. Made
  by noise-3 from the layout.
- `NoiseSnapshot`: run, t, element, emitted and received per mechanism. Made by noise-3 over a twin timeline, or by noise-4 from ngspice.
- `NoiseWorstCase`: element, mechanism, observed peak (run, t), bound peak, margin, ratio. Aggregated over snapshots and couplings.
An element is a part placement, a trace segment (a breadboard strip or a jumper) or a pin. The view reads these rows through doors; it computes nothing itself.

**Phasing.** The bound worst-case view needs only couplings, so it comes first: noise-3a couplings, then view-1 (worst-case bound + click
panel). Then noise-3b snapshots over twin timelines, then view-2 (the scrubber + observed worst). Then noise-4 waveforms, which feed the
same snapshot rows.

## 4. Placement (the user's Electronics / Microchip split, 2026-11-13)
- Electronics (`electrodevice`, `board`): traces, breadboards, jumpers, parts on a net, the firmware's pin use, vendor chips'
  cited input/drive facts (the C3 rows here).
- Microchip: noise INSIDE a chip we design (pin input structures, ADC kickback, oscillator sensitivity of our own RISC-V
  silicon) — published to Electronics as chip-description facts, the same seam as registers.

## 5. Open questions (for him)
- Bench measurement (noise-5) needs a logic analyser / scope on the bench: which does he have?
- Per-unit breadboard coupling values: ANSWERED 2026-11-13 - all three (cited, self-measured, simulated from physics), kept side by side (§3a).
- For "measured": which instrument does he have (an LCR meter for C / L directly; a scope or logic analyser for coupled spikes)?

## 6. File split with pol (agreed 2026-11-13)
econ (new files only): `modules/electrodevice/custom/noise_*.py`, `modules/electrodevice/objects/noise/*`,
`modules/electrodevice/noise_selftest.py`, noise lines in `electrodevice/polari-app.json`; later `modules/firmwarefaults/custom/*`
and `polari-rf-node/prf-board-engines/twin_forcing.{c,h}` for noise-2. Read only: board variants / gen, twin session files, cmod graphs.
