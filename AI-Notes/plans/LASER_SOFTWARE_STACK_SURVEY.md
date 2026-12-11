# Laser cutter software and firmware stack survey (2026-12-10)

Survey only: no code written, nothing downloaded or installed. It asks which open software and firmware can drive
open laser cutters (CO2, diode, fibre/galvo), and how much of the existing printing suite can be reused.

Files read for the reuse question (not edited):
`~/mech-app/framework/modules/printing_suite/printing_suite_basis.py`, `custom/adapters.py`, `custom/pipeline.py`;
`CNC_REFERENCE_BUILDS.md` §9.

**Labels.** **[V]** = verified this session from the repo, its licence file or its source (GitHub API via `gh`, or the
page fetched). **[I]** = inferred, or taken from secondary sources or memory. Licences were read from the GitHub
licence API and, where it said NOASSERTION, from the licence file text. "Last push" is the GitHub `pushed_at` date as of
2026-12-10.

**Licence rule** (memory `source-licence-rule`): acceptable licences are MIT, BSD, Apache, the GPL family (GPL, LGPL,
AGPL), MPL, CC BY and CC BY-SA, and CERN-OHL. Licences that fail the rule, or that are missing, are marked **FLAG**.

---

## 0. What the printing suite does today, and where a laser fits

- `printing_suite_basis.py` declares the suite's apps as rows: `kirimoto` (role `slice`, an isle app in a container)
  and the printer as a hardware app in a KVM guest (Klipper + Moonraker + Mainsail). Its row types are SliceJob,
  GcodeArtifact and PrintJob, plus print profiles such as `pla-generic@voron-2.4-350` **[V]**.
- `custom/adapters.py` has two engine adapters. `slice_with_kirimoto(stl_bytes, profile, slicer_profile)` runs
  `docker run … node src/kiri/run/cli.js --device … --process … --output …`. `moonraker_upload(url, filename, gcode,
  start=True)` posts the G-code to Moonraker's upload API. The printer URL comes from the guest's HardwareAppState IP
  **[V]**.
- `custom/pipeline.py` runs the steps design → material → nesting → mold → slice → print → measure. When a dependency
  is missing, a step refuses and names it ("no Moonraker adapter on this instance") **[V]**.

**Where a laser plugs in [I].** Each piece has a laser equivalent:
- the `slice` step becomes a `cam_laser` step (Kiri:Moto in LASER mode, or another CAM engine);
- `moonraker_upload` becomes a per-host upload adapter (Moonraker if the laser runs Klipper; grblHAL HTTP/FTP plus
  `$F=` if it runs grblHAL; the CNCjs or UGS REST API if one of those is the host);
- PrintJob becomes a cut/engrave job row.

The GcodeArtifact row can be reused as it is, because every gantry option below emits G-code. Galvo machines are the
exception: they take a vendor binary job stream, not G-code (§3).

---

## 1. CAM / job preparation

| Tool | Licence | Last push / activity | Platforms | Headless / server use | Input | Output |
|---|---|---|---|---|---|---|
| **Kiri:Moto** (GridSpace/grid-apps) | MIT **[V]** (repo LICENSE; source files also carry a "Copyright … All Rights Reserved" header; the repo-level MIT grant governs **[I]**) | 2026-12-09 **[V]** | browser / Node | **Yes**: we already run `src/kiri/run/cli.js` in a container. The CLI takes its mode from `device.mode` (`engine.setMode(device.mode)`), so LASER mode should work from the CLI **[V source] / untested [I]**. The CLI loads one model via `engine.parse(buf)`; we feed it STL today | STL/OBJ/3MF/STEP; SVG, DXF, PNG and Gerber loaders exist in `src/load/` **[V]** | G-code, SVG, DXF **[V]** |
| **Rayforge** (barebaric/rayforge) | MIT **[V]** | 2026-12-10, very active **[V]** | Linux / macOS / Windows (GTK4) | GUI-first. `--exit --script` allows scripted runs **[V docs]**, but a full headless job export without GTK is not documented **[I]**. Its `raydriver` daemon (raygeo, MIT) is a network device host with token + TLS **[V]** | SVG, DXF, PDF, AI, EPS, HPGL, CDR, raster images, LightBurn `.lbrn2`, Ruida `.rd` **[V]** | G-code dialects GRBL, Smoothie, Marlin, LinuxCNC, Mach4, custom; direct drivers for GRBL (serial / telnet / network / Bluetooth), Marlin, Smoothie, Ruida, xTool, Epilog, OctoPrint, raydriver **[V]**. No Klipper/Moonraker driver found **[V tree]** |
| **LaserWeb4** | AGPL-3.0 **[V]** | 2026-12-08 **[V]** | browser + Node comm server | **Yes**: an official Docker image is documented (`docker run … -p 8000:8000`) **[V README]**. Raster and vector CAM; LW comm server is GPL-3.0, last push 2023-11 **[V]** | SVG, DXF, images | GRBL (good raster), Smoothie (raster "okayish", stutters), Marlin (raster "unknown") per its own table **[V]** |
| **VisiCut** + **LibLaserCut** | LGPL-3.0 (both) **[V]** | 2026-10-12 **[V]** | Java desktop | CLI flags `--execute --laserdevice --material --thickness --mapping` **[V source]**. It is a Swing app, so it probably needs Xvfb in a container **[I]** | SVG, DXF, EPS, PLF; Inkscape plugin | LibLaserCut drivers: Epilog, Lasersaur, LAOS, GRBL, Marlin, Smoothie, Ruida, K40 Nano, FullSpectrum, generic G-code **[V tree]** |
| **LaserGRBL** | GPL-3.0 **[V]** | 2025-05-29 **[V]** | **Windows only** **[V README]** | No | SVG (experimental), raster images | GRBL |
| **MeerK40t** | MIT **[V]** | 2026-09-25; 0.9 line active, 0.9.9000 released 2026-01 **[V README]** | Win / macOS / Linux / Pi | **Yes**: `-z/--no-gui`, `-Z`, `-c` console, `-b` batch file, `-e` command, `-a` auto-run, `-q` quit when the spooler is done **[V source]**. Network module has a telnet console on TCP 23, UDP and an HTTP web server **[V]** | SVG, DXF, images | Drivers: Lihuiyu M2/M3 Nano (K40), GRBL, **EZCAD2 / BJJCZ galvo (balormk)**, Ruida, Moshi, Newly **[V tree/README]** |
| **J Tech Inkscape Laser Tool** | MIT **[V]** | 2026-02 **[V]** | Inkscape extension (Python) | Wraps the `svg_to_gcode` library (PadLex/SvgToGcode, MIT, last push 2023-12) **[V]**, which can run headless in a container **[I]** | SVG paths only | GRBL-style G-code (vector only) |
| **FreeCAD CAM** | LGPL-2.1 **[V]** | active | desktop / `freecadcmd` | Yes, headless through `freecadcmd` (our install `~/opt/freecad` 1.1.4 has CAM post scripts) **[V local]** | FreeCAD geometry | 1.1.4 ships `jtech_post`, `grbl_post`, `smoothie_post`, `marlin_post`, `svg_post`, `dxf_post` **[V local]**. Main branch adds `generic_sheet_cutting_post.py` (2026, for plasma/laser/waterjet; M3 by Z, G0→G1 or spindle control) **[V]**. No raster engrave **[I]** |
| **OLSK OLOS V2** | **FLAG**: no public repo in the Open-Lab-Starter-Kit org (repos: OLSK-* hardware + OLSK-Electronics only) **[V]**. The Large Laser README calls it "in-house software" **[V]** | n/a | n/a | n/a | n/a | n/a |
| **LightBurn** | **FLAG: proprietary**, paid; reference only | — | — | — | — | GRBL / Ruida / galvo |
| **Lasersaur DriveboardApp** | **FLAG**: the repo has no licence file (GitHub: none, last push 2022-06) **[V]**; the project wiki says GPL-3 (see §9 of CNC_REFERENCE_BUILDS) | 2022 | — | web app (own) | SVG, DXF | Lasersaur protocol only |

### Kiri:Moto laser mode in detail [V, read from `src/kiri/mode/laser/init-work.js`]

- **What it does.** Kiri **slices a 3D model into Z layers and outputs the outlines** for each one. It supports:
  - stacked layer cutting (`ctOutStack`), for parts built from stacked sheets;
  - merged output (`ctOutMerged`);
  - grouping and marks (`ctOutGroup`, `ctOutMark`);
  - tiling and nesting spacing (`ctOutTileSpacing`, `ctOutLayer`);
  - clean and minimum-area filters, Shaper Origin SVG tags, and Z-colour.
- **Power and speed.** There is **one power and one speed per job** (`ctOutPower` %, `ctOutSpeed`). The device sets
  `laserMaxPower` (default 255), and power is written as `max_power * pct/100`.
- **Output.** The G-code is device-templated:
  - `gcodePre` / `gcodePost` blocks;
  - `gcodeLaserOn` with `{power}`, `{color}`, `{thick}`, `{z}` tokens, `gcodeLaserOff`, and a `gcodeSpace` flag;
  - each polygon is written as `G0` to its start, then laser-on, then `G1 … F<speed>` moves, then laser-off.

  The shipped generic profile uses `M106 S{power}` / `M107` (fan-style, Marlin/Klipper-friendly) **[V `dev/laser/Any.Generic.Laser.json`]**.
  Other shipped device profiles: Glowforge, Snapmaker A250T/A350T/Original, xTool D1/F1/F1 Ultra/M1/P2/P2S/S1 **[V]**.
  The same worker serves drag-knife, waterjet and wire-EDM modes.
- **What it does not do.** No raster or greyscale engraving, no fill hatching, no per-layer or per-colour power and
  speed, no M4 dynamic mode, no overscan **[V: none of this appears in the laser worker]**.

  It can still emit `M3/M4 S…` by setting `gcodeLaserOn: ["M4 S{power}"]`, which is GRBL-correct **[I]**.
- **Verdict.** Kiri is good for cutting profiles of parts we already model in 3D (our sweet spot: stacked-sheet
  parts, jigs, panels), and it reuses the container and CLI unchanged. It is **not enough** for engraving. Engraving
  needs a second CAM engine: Rayforge, LaserWeb4 or MeerK40t, or our own raster→G-code generator.

---

## 2. Firmware

| Firmware | Licence | Last push | Laser mode | M3 / M4 | Inline power with moves | Raster performance |
|---|---|---|---|---|---|---|
| **GRBL 1.1** (gnea/grbl) | GPL-3.0 **[V]** | 2024-06 (frozen, AVR) **[V]** | `$32=1` **[V wiki]** | M3 = constant power. M4 = dynamic, scaled to current speed / programmed feed, and off when stopped. G0 always disables the laser **[V wiki]** | Yes: S changes between consecutive G1 moves without stopping the planner **[V]** | Good for its class, but limited by an 8-bit AVR and serial **[I]** |
| **grblHAL** (grblHAL/core) | GPL-3.0 **[V]** | 2026-12-08 **[V]** | GRBL-compatible `$32`. `DEFAULT_DISABLE_LASER_DURING_HOLD On`. Up to several spindles/lasers (`PWM_SPINDLE1_…`) **[V config.h]** | Same semantics as GRBL **[I: grblHAL keeps GRBL 1.1 compatibility]** | Yes | **Best open option for gantries** **[I]**. 32-bit MCUs (Teensy 4.1 iMXRT1062, STM32, RP2040, ESP32). Laser plugins (GPL-3, last push 2026-11) **[V Plugins_laser]**: **LightBurn clusters** decoding (compressed raster S values), **PPI** mode (M126/M127/M128, "under development"), **CO2 overdrive** for dithered raster (M129), and a **laser coolant monitor** (`$378` flow-ok timeout alarm) |
| **FluidNC** (bdring) | GPL-3.0 **[V]** | 2026-12-10 **[V]** | YAML config, `Laser` spindle class = PWM spindle with M4 rate compensation (`isRateAdjusted`), `pwm_hz` 1–100 kHz **[V source]** | M4 dynamic supported **[V]** | Yes | ESP32. WebUI / telnet / websocket over Wi-Fi **[I, wiki timed out]** |
| **Marlin 2.1** | GPL-3.0 **[V]** | 2026-12-10 **[V]** | `LASER_FEATURE` **[V Configuration_adv.h]** | `M3 I` = continuous inline power (stored in planner blocks, applied in the stepper ISR). `M4 I` = dynamic, power from feedrate (`F>>8`). `LASER_POWER_SYNC`, `LASER_POWER_TRAP` (ramps power along the trapezoid) **[V]** | Yes, with `I` / inline (`G1 … S`) **[V]** | Usable. LaserWeb rates Marlin raster "unknown" **[V]**; on 32-bit boards it is OK **[I]**. Safety extras: `LASER_SAFETY_TIMEOUT_MS`, `AIR_ASSIST` (M8/M9), `LASER_COOLANT_FLOW_METER` + `FLOWMETER_SAFETY`, `LASER_SYNCHRONOUS_M106_M107` **[V]** |
| **Smoothieware v1** | GPL-3.0 **[V]** | 2026-10 **[V]** | `laser_module_*` keys; G0 = off, G1/2/3 = on with `S0..1`, `M221` scales **[V smoothieware.org/laser]** | Power proportional to actual speed (`laser_module_proportional_power`) **[V mention]** | Yes (S on G1) | Weak over USB: LaserWeb reports stuttering and suggests grbl-LPC instead **[V]** |
| **Klipper** | GPL-3.0 **[V]** | 2026-12-09 **[V]** | **No native laser mode.** `[pwm_tool]` (added 2023-10 **[V commit date]**) with `shutdown_value` and `maximum_mcu_duration`; M3/M4/M5 are **user macros** that call `SET_PIN` **[V `config/sample-pwm-tool.cfg`]** | **M4 is identical to M3** in the sample macros. No speed-scaled power: Kevin O'Connor (Nov 2025) says "changing PWM speed during acceleration and deceleration isn't currently supported" **[V forum]** | **No `G1 … S` inline power** **[I: G1 ignores S]**. Power changes are separate `SET_PIN` commands queued between moves **[V]** | Limited. One user reached ~30 mm/s at 5 px/mm **[V forum 2025-11]**. Another saw stutter at 200 mm/s, cured by collapsing `G1/G0/G1` sequences into single G1s, then ran ~400 mm/s (2026-03) **[V forum]**. Each power change is a host→MCU command, so throughput is bounded by the host and the command queue **[I]** |
| **Kalico** (ex-Danger-Klipper) | GPL-3.0 **[V]** | 2026-12-04 **[V]** | Same `pwm_tool` docs as Klipper **[V docs.kalico.gg]**; a forum user reports the same M4 update problem **[I, secondary]** | as Klipper | as Klipper | as Klipper |
| **klipper-laser** (rolyautomation) | **FLAG**: no LICENSE file in the repo **[V]**. As a Klipper fork it inherits GPL-3 **[I]** | 2025-08 **[V]** | Klipper fork: "rapid PWM switching", optimised raster scanning (claims 4000 mm/s at 0.05 mm line spacing on a Pi 4B), **XY2-100 galvo via RP2040 PIO**, door control, dual laser **[V README]** | not stated | not stated | claimed fast; 8 stars, one vendor, unproven **[I]** |
| **g2core** (synthetos) | **FLAG** until read: GitHub says NOASSERTION. Known to be GPL-2/3 + exception **[I]** | 2026-12 | Raster Streaming Protocol page exists **[search hit]** | — | — | — |

**Answer to "which firmware handles fast raster and dynamic power correctly":**
- **grblHAL** is the best gantry option **[I, from the evidence above]**. It has real M4 dynamic power, inline S on G1,
  a planner that does not stop on S changes, 32-bit MCUs, LightBurn-cluster decoding for dense raster, and CO2-specific
  plugins. It is also what Fabulaser and OLSK run (§9).
- **FluidNC** and **Marlin** (with inline / `LASER_POWER_TRAP`) are second.
- **Smoothie** is adequate for vector work and weak for raster over USB.
- **Klipper** is fine for vector cutting with M3-style constant power and slow raster. It has no M4 dynamic power or
  inline power in mainline.

---

## 3. Galvo / fibre lasers

| Project | Licence | Last push | What it is |
|---|---|---|---|
| **balor** (gitlab.com/bryce15/balor) | GPL-3.0 (`LICENSE` + `gpl-3.0.txt` in the tree) **[V]** | 2022-11 **[V GitLab API]** | The original reverse-engineered CLI for **BJJCZ / EZCAD2 "LMC" USB boards**: `balor-svg`, `balor-raster`, `balor-ngc` (G-code to galvo), aligner, fiducials **[V tree]** |
| **galvoplotter** (meerk40t) | MIT **[V]** | 2023-10 **[V]** | `pip install galvoplotter`: a low-level Python controller, connection, spooler and job API for EZCAD2 LMC galvo boards; credits balor **[V README]**. The natural engine for a Polari adapter **[I]** |
| **MeerK40t `balormk`** driver | MIT **[V]** | 2026-09 **[V]** | Full galvo driver inside MeerK40t: `galvo_commands.py`, `usb_connection.py`, `mock_connection.py`, cylinder/rotary, live light job (red-dot framing) **[V tree]**. Runs headless via `-z` and the network console **[V]** |
| **OPAL** (opengalvo) | GPL-2.0 **[V]** | 2024-11 **[V]** | Teensy firmware that turns **G-code into XY2-100** for digital galvos (3D printer / engraver use) **[V README]**. PCB: leswright1977/OPAL_PCB, GPL-2.0 **[V]** |
| **OpenGalvo** (willherr72) | MIT **[V]** | 2026-12-07, 0 stars **[V]** | Tauri (Rust + Svelte) desktop app for **BSL/SeaThinking DBK2JP** boards (not JCZ). "Verified in simulation; hardware verification pending"; one machine verified. Has a watchdog that cuts the laser if the app dies **[V README]** |
| XY2-100 implementations | Tuet/XY2_100 MIT (2019); georgemihaila/xy2-100 GPL-3.0 (2025-09); georgemihaila/galvo-controller GPL-3.0 (2024-11); txpzyr/xy2_100 GPL-3.0 (2020) **[V]** | — | MCU-side XY2-100 senders (Teensy/STM32 class) **[I from names/descriptions]**. **FLAG**: galvoMC, NOBIC MiniGalvoControl and Saleae-XY2-100 have no licence and are excluded **[V]** |
| klipper-laser | see §2 (FLAG, no licence file) | 2025-08 | XY2-100 via RP2040 PIO combined with gantry motion **[V README]** |
| EZCAD2/3, LightBurn galvo | **FLAG: proprietary** | — | reference only |

Galvo jobs are **not G-code** on BJJCZ boards. The board takes a binary list of commands (jump, mark, laser
parameters, delays), which balor, galvoplotter and MeerK40t generate **[V/I]**. So a galvo stack would replace both
the GcodeArtifact payload (with a galvo job file, or SVG plus parameters) and the upload step (local USB, not HTTP).
The only G-code route to galvos is open hardware: OPAL or klipper-laser driving XY2-100. **[I]**

---

## 4. Host / UI: who can be called from a backend like Moonraker?

| Host | Licence | Last push | Firmware | Network / headless API a backend can call |
|---|---|---|---|---|
| **Moonraker** + Mainsail / Fluidd | GPL-3.0 (all three) **[V]** | 2026-12 **[V]** | **Klipper only**: "Web API Server for Klipper"; "Fluidd, the klipper UI" **[V repo descriptions]** | Yes: `POST /server/files/upload` with `print=true` is what we already use **[V our adapter]** |
| **grblHAL itself** (networking plugin) | GPL-3.0 **[V]** | 2026-12-04 **[V]** | grblHAL | **Yes, with no host PC.** The board runs Telnet (raw), WebSocket, FTP, HTTP and WebDAV (FTP/HTTP need the SD-card plugin and a card), plus mDNS and SSDP. On Teensy 4.1 with SD: littlefs, yes **[V Plugin_networking README]**. SD plugin commands include `$F` list, `$F=<file>` run, `$FR`, `$FD=` delete **[V Plugin_SD_card README]**. **Upload over HTTP/FTP, then send `$F=<file>` over telnet or websocket** is a Moonraker-like pattern **[I]**. Plugin_WebUI (ESP3D-style web UI on the board) also exists **[V repo]** |
| **CNCjs** | MIT **[V]** | 2026-12-08 **[V]** | Grbl (grblHAL via Grbl protocol **[I]**), Marlin, Smoothie, TinyG, g2core **[V README]** | Yes: Node server with REST (`api/gcode` POST upload; `api/commands`, `api/macros`, `api/state`, `api/watch` **[V source tree]**) and Socket.IO controller commands (`gcode:load`, `gcode:start` **[V wiki search]**). JWT auth. **Server-side connection is serial only** (`SerialConnection.js`, no TCP class) **[V tree]**, so it needs USB to the controller or a socat-style virtual serial port **[I]** |
| **UGS** (Universal Gcode Sender) | GPL-3.0 **[V]** | 2026-12-05 **[V]** | GRBL / grblHAL, FluidNC, Smoothie, TinyG, g2core **[I]** | Yes: **`ugs-cli --daemon`** "starts in daemon mode providing a web pendant UI" **[V OptionEnum]**. The pendant is a REST API with OpenAPI: `/files/uploadAndOpen`, `/files/send`, `pause`, `cancel`, plus machine, status and settings resources **[V source]**. `--driver` selects serial or TCP drivers **[V]**. Java |
| **bCNC** | GPL-2.0 **[V]** | 2026-12-10 **[V]** | GRBL | Built-in web pendant (`bCNC/Pendant.py`) **[V]**, but a Tk GUI app **[I]** |
| **OctoPrint** + **Better Grbl Support** | OctoPrint AGPL-3.0 **[V]**; plugin declares Apache-2.0 in `setup.py` but has **no LICENSE file** (minor FLAG) **[V]** | 2026-12 **[V]** | GRBL via the plugin ("fully supports Laser and CNC") **[V README]** | Yes: OctoPrint's REST upload + job API. Rayforge can also drive machines through OctoPrint **[V]** |
| **gSender** (Sienci) | GPL-3.0 **[V licence text]** | 2026-12-10 **[V]** | grbl / grblHAL **[V]** | Desktop (Electron). "Does not yet support headless Pi operation" **[V README]**. Has a remote mode for phones **[I]** |
| **ioSender** (terjeio, grblHAL's author) | BSD-3-Clause **[V]** | 2026-12-08 **[V]** | Grbl / grblHAL | **Windows only** **[V]**; no API |
| **LaserWeb4** / lw.comm-server | AGPL-3.0 / GPL-3.0 **[V]** | 2026-12 / 2023-11 | GRBL, Smoothie, Marlin, TinyG **[V]** | Docker; Socket.IO comm server **[I]** |
| **Rayforge raydriver** | MIT (raygeo) **[V]** | 2026-12-10 **[V]** | anything Rayforge drives | A daemon next to the machine with a token + TLS; jobs survive disconnects **[V docs]**. Its wire protocol is Rayforge-specific (no documented REST for third parties) **[I]** |
| **MeerK40t** | MIT **[V]** | 2026-09 | K40, GRBL, galvo, Ruida | Telnet console on TCP 23, HTTP web server, UDP **[V]**. The best headless host for **galvo** **[I]** |

**Conclusion.** For grblHAL boards with Ethernet (Teensy 4.1), **the board itself is the API**, with no host process
needed. For the friendliest REST equivalent of Moonraker, **UGS `--daemon`** is the closest documented one. CNCjs works
too, but needs serial. Mainsail and Fluidd are Klipper-only.

---

## 5. Safety in firmware and software

Firmware-level features found:
- **grblHAL:** safety-door input with `$61` options (ignore when idle, keep coolant), `$392` spindle/laser power-up
  delay after the door closes, `$393` coolant delay, and `DISABLE_LASER_DURING_HOLD` default On. Signals include
  `SAFETYDOOR`, `ESTOP` and `MOTOR_FAULT` **[V config.h]**. Laser-coolant plugin: alarm if coolant-OK is not asserted
  within `$378` s **[V]**.
- **GRBL:** G0 and probe moves never fire the laser, and G0 is the power-up mode. M4 turns the beam off when motion
  stops **[V wiki]**.
- **Marlin:** `LASER_SAFETY_TIMEOUT_MS` (off when there is no motion), `FLOWMETER_SAFETY` (minimum l/min),
  `AIR_ASSIST` M8/M9, `SPINDLE_LASER_ENA_PIN` active state **[V]**.
- **Klipper:** `pwm_tool` `shutdown_value` and `maximum_mcu_duration` (the host must re-ack within N s, about 5 s
  suggested). Docs warn that inverted diode lasers can run **full on during an MCU restart**, and say to disconnect the
  laser when it is not needed **[V]**.
- **Smoothie:** the docs wire the CO2 PSU "P" (protect) input **through the door switch and water-protection
  circuit**, so the beam is cut in hardware **[V smoothieware.org/laser]**.
- **OpenGalvo:** app watchdog plus explicit fire confirmation **[V]**. MeerK40t and galvoplotter: no interlock;
  the board's own I/O only **[I]**.

**Design rule [I].** Firmware interlocks are a second layer. The primary safety function has to be a **hardwired enable
chain** in series with the laser source enable: CO2 PSU P/WP pin, diode driver enable, or fibre source interlock pin.
The chain runs through:
- lid / door switches (redundant, ideally a coded safety switch);
- coolant flow (CO2) and air-assist pressure;
- exhaust running;
- E-stop;
- key switch.

Each link should also be reported to the controller as an input (grblHAL door / E-stop and ioports), so the software
can show which link is open. A software watchdog (Klipper `maximum_mcu_duration`, Marlin timeout, grblHAL hold-disable)
covers a hung host. Fume-extractor and air-assist "OK" signals should gate cycle start (grblHAL ioports or Marlin
flowmeter pattern) rather than just be switched by M8 or M7.

**Standards** (titles and status verified from ISO/IEC listings; clause content not read):
- **IEC 60825-1:2014** (Ed. 3): safety of laser products, classification and requirements. An enclosed Class 4
  source can be a **Class 1 product** when the enclosure and interlocks are correct **[V listing / I content]**.
- **IEC 60825-4**: laser guards **[V cited as related]**.
- **ISO 11553-1:2020** (EN ISO 11553-1:2020): safety of machinery, laser processing machines, general requirements.
  ISO/TC 172/SC 9 with IEC/TC 76; reviewed and confirmed 2025 **[V iso.org/standard/67658]**. ISO 11553-2 covers
  hand-held machines and **ISO 11553-3:2013** covers noise **[V]**.
- **ISO 12100** (risk assessment) **[V cited as related]**, and **ISO 13849-1** for the performance level of the
  interlock chain **[I]**.
- **US 21 CFR 1040.10 / 1040.11** (FDA/CDRH Federal Laser Product Performance Standard): applies to products in
  commerce since 1976-08-02, with guidance via ANSI Z136.1 **[V osha.gov]**. FDA **Laser Notice 56** (2019) lets
  manufacturers conform to IEC 60825-1 Ed. 3 instead of parts of 1040.10 **[I, not verified this session]**. Selling a
  laser cutter in the US requires a CDRH product report **[I]**.
- **Viewing windows must be rated for the wavelength [I].** PMMA or PC blocks CO2 10.6 µm; 445 nm diode and 1064 nm
  fibre need OD-rated filter material.

---

## 6. Recommended stacks

### (a) CO2 / diode gantry cutters

**Stack A, recommended: grblHAL direct, reuse the Kiri container and the pipeline pattern.**
- **CAM:**
  - **Kiri:Moto LASER mode** in the existing container, for vector cuts of modelled parts. Device JSON sets
    `mode: LASER`, `gcodeLaserOn: ["M4 S{power}"]`, `gcodeLaserOff: ["M5"]`, `laserMaxPower` = grblHAL `$30`.
  - Plus **one raster-capable engine** for engraving and per-layer power. **Rayforge** (MIT, most active, broadest
    formats and dialects) if its scripting can export headless. Otherwise **LaserWeb4** (AGPL-3, official Docker) or
    **MeerK40t** (MIT, true `--no-gui`).
  - FreeCAD CAM (`grbl_post` / `generic_sheet_cutting_post`) as a third route for parts already in FreeCAD.
- **Host / API:** **none.** The Polari adapter `grblhal_upload(url, filename, gcode, start)` uploads over the board's
  HTTP (or FTP) to SD and starts with `$F=<file>` over telnet or WebSocket. Status comes from `?` reports over
  WebSocket. Optional operator UI: grblHAL WebUI on the board, or gSender / ioSender on a desktop. If a REST layer is
  wanted later, **UGS `--daemon`** is the documented one.
- **Firmware:** **grblHAL** with `$32=1` and M4, the Plugins_laser coolant monitor (CO2), and LightBurn clusters /
  overdrive for raster.
- **Board:** **Teensy 4.1** (native Ethernet + SD) on **OLSK-Electronics** (CERN-OHL-W-2.0, last push 2026-01)
  **[V]**. This is the same as the Fabulaser Mini and OLSK lasers already pulled (§9), so their firmware config zip
  (`firmware/grblHAL_Teensy4.zip`, GPL-3.0-or-later per the REUSE dep5 **[V]**) is a ready starting point.
- **Trade-offs:**
  - (+) Correct M4 and inline power, fast raster, and safety door and E-stop in firmware.
  - (+) No host computer.
  - (+) Same G-code family as the bq Sunrise and CNC work.
  - (−) A second machine API beside Moonraker (a new upload adapter and a status poller).
  - (−) Kiri alone cannot engrave.
  - (−) Mainsail is not usable as the operator UI.

**Stack B, maximum reuse: Klipper + Moonraker + Mainsail on the laser too.**
- **CAM:** Kiri:Moto with the shipped `M106/M107`-style templates rewritten to `M3 S{power}` / `M5` macros.
- **Host:** Moonraker, so the **current `moonraker_upload` adapter and PrintJob flow work unchanged**. Mainsail is the
  operator UI. The KVM-guest hardware-app pattern carries over.
- **Firmware:** Klipper `[pwm_tool]` with `shutdown_value: 0` and `maximum_mcu_duration`; M3/M4/M5 macros.
- **Board:** any Klipper MCU (spare Voron-class board).
- **Trade-offs:**
  - (+) Zero new host code.
  - (−) No dynamic M4; corners over-burn unless lead-in/out or slow corners are used.
  - (−) No inline S, so raster is limited (reports range from ~30 mm/s at 5 px/mm up to ~400 mm/s with cleaned
    G-code).
  - (−) The laser can fire at MCU restart if the logic is inverted.
  - (−) Unproven forks (klipper-laser) would be needed for anything better.
- **Fit:** acceptable for a **diode vector cutter or a 3D printer with a laser head**. Not recommended for a CO2 cutter
  that should also engrave.

**Recommendation [I]:** use Stack A for the dedicated laser cutter (Fabulaser/OLSK-class). Keep Stack B as an option
for "laser head on the Voron/printer" use. In both cases model the machine as a hardware-app row, with the protocol
adapter selected by a row field (`host_api: moonraker | grblhal | ugs`). That keeps to the "engines wrapped as
rows/adapters, no custom APIs" rule.

### (b) Fibre galvo markers

**Stack C, recommended for commodity fibre markers (BJJCZ LMC board):**
- **CAM + driver:** **galvoplotter** (MIT) as a Python engine in a container, with USB passthrough to the board. It is
  called by a Polari adapter (`galvo_run(job, params)`), the same pattern as `slice_with_kirimoto`.
- **Alternative:** **MeerK40t `-z`** with the `balormk` driver, controlled over its telnet console / web server. It
  brings hatch fills, raster, rotary and red-dot framing for free.
- **Job format:** SVG plus mark parameters (power, speed, frequency, Q-pulse, hatch). No G-code. Store it as a
  galvo-job artifact row, not a GcodeArtifact.
- **Firmware / board:** the stock JCZ board firmware (closed; only the host protocol is reverse-engineered), plus the
  fibre source's own interlock input.
- **Trade-offs:**
  - (+) Works with cheap off-the-shelf markers today.
  - (+) MIT licensing.
  - (−) Closed board firmware.
  - (−) Reverse-engineered protocol; correction-table handling has to be checked.
  - (−) galvoplotter was last pushed in 2023. MeerK40t's driver is the maintained one.

**Stack D, fully open but immature:** XY2-100 galvos driven from a Teensy running **OPAL** (GPL-2.0, G-code →
XY2-100), or **klipper-laser**'s RP2040 PIO XY2-100 (licence FLAG).
- This keeps G-code, so Kiri and Moonraker (with klipper-laser) or a grblHAL-style upload (with OPAL) carry over.
- Laser-source timing (fibre MO/PRR/latch signals) is the open hardware piece to design.
- Treat it as R&D, not a production path **[I]**.

---

## 7. Open items

1. **Test Kiri CLI in LASER mode** in the existing `polari/kirimoto` image. Use a device JSON with `mode: "LASER"` and
   check that `--output` writes G-code and SVG. This decides whether `slice_with_kirimoto` can be reused as is.
2. **Check Rayforge headless export** (`--exit --script`) without a display. If it fails, pick LaserWeb4 (Docker) or
   MeerK40t (`-z`) as the raster engine.
3. **Check grblHAL Teensy 4.1 HTTP upload and `$F=` start** on the Fabulaser firmware zip config (networking + SD
   plugins enabled?).
4. Read the ISO 11553-1 interlock clauses and Laser Notice 56 before any interlock design is called compliant.
5. Resolved from §9: the OLSK Large Laser "LicenseRef-Magenta" covers **fonts in `Assembly_Manual/public/fonts/` only**.
   The `.reuse/dep5` also puts `Assembly_Manual/**`, `settings/**`, the README and the tool-changer firmware zip under
   **AGPL-3.0-or-later**, grblHAL firmware under GPL-3.0-or-later, CAD/BOM/schematic under CERN-OHL-W-2.0, and media
   under CC-BY-SA-4.0 **[V]**. All are acceptable.

## Sources (all accessed 2026-12-10)

- Kiri:Moto: https://github.com/GridSpace/grid-apps (`src/kiri/mode/laser/init-work.js`, `src/kiri/run/cli.js`, `src/kiri/dev/laser/*.json`)
- Rayforge: https://github.com/barebaric/rayforge (README, `website/docs/reference/cli.md`, `website/docs/machine/remote.md`); raygeo: https://github.com/barebaric/raygeo
- LaserWeb4: https://github.com/LaserWeb/LaserWeb4; lw.comm-server: https://github.com/LaserWeb/lw.comm-server
- VisiCut: https://github.com/t-oster/VisiCut (`VisicutApp.java`); LibLaserCut: https://github.com/t-oster/LibLaserCut
- LaserGRBL: https://github.com/arkypita/LaserGRBL
- MeerK40t: https://github.com/meerk40t/meerk40t (`main.py`, `meerk40t/network/README.md`, `meerk40t/balormk/`)
- J Tech: https://github.com/JTechPhotonics/J-Tech-Photonics-Laser-Tool; svg_to_gcode: https://github.com/PadLex/SvgToGcode
- FreeCAD CAM posts: https://github.com/FreeCAD/FreeCAD/tree/main/src/Mod/CAM/Path/Post/scripts; https://wiki.freecad.org/CAM_Post
- OLSK: https://github.com/Open-Lab-Starter-Kit/OLSK-Large-Laser (README, `.reuse/dep5`), https://github.com/Open-Lab-Starter-Kit/OLSK-Electronics
- GRBL laser mode: https://github.com/gnea/grbl/wiki/Grbl-v1.1-Laser-Mode
- grblHAL: https://github.com/grblHAL/core (`config.h`), https://github.com/grblHAL/Plugins_laser, https://github.com/grblHAL/Plugin_networking, https://github.com/grblHAL/Plugin_SD_card, https://github.com/grblHAL/Plugin_WebUI, https://github.com/grblHAL/iMXRT1062
- FluidNC: https://github.com/bdring/FluidNC (`FluidNC/src/Spindles/LaserSpindle.h`)
- Marlin: https://github.com/MarlinFirmware/Marlin (`Marlin/Configuration_adv.h`, bugfix-2.1.x)
- Smoothieware: https://smoothieware.org/laser
- Klipper: https://www.klipper3d.org/Using_PWM_Tools.html; https://github.com/Klipper3d/klipper/blob/master/config/sample-pwm-tool.cfg; forum https://klipper.discourse.group/t/pwm-scaled-to-toolhead-speed/25166 and https://klipper.discourse.group/t/poor-update-rate-for-pwm-tools/25718
- Kalico: https://github.com/KalicoCrew/kalico; https://docs.kalico.gg/Using_PWM_Tools.html
- klipper-laser: https://github.com/rolyautomation/klipper-laser
- balor: https://gitlab.com/bryce15/balor; galvoplotter: https://github.com/meerk40t/galvoplotter
- OPAL: https://github.com/opengalvo/OPAL; OpenGalvo: https://github.com/willherr72/opengalvo; XY2-100: https://github.com/Tuet/XY2_100, https://github.com/georgemihaila/xy2-100
- Moonraker / Mainsail / Fluidd: https://github.com/Arksine/moonraker, https://github.com/mainsail-crew/mainsail, https://github.com/fluidd-core/fluidd
- CNCjs: https://github.com/cncjs/cncjs (`src/server/api/`), https://github.com/cncjs/cncjs/wiki/Server-API, https://github.com/cncjs/cncjs/wiki/Controller-API
- UGS: https://github.com/winder/Universal-G-Code-Sender (`ugs-cli/.../OptionEnum.java`, `ugs-pendant/.../v1/resources/FilesResource.java`)
- bCNC: https://github.com/vlachoudis/bCNC; gSender: https://github.com/Sienci-Labs/gsender; ioSender: https://github.com/terjeio/ioSender
- OctoPrint: https://github.com/OctoPrint/OctoPrint; Better Grbl Support: https://github.com/synman/Octoprint-Bettergrblsupport
- Standards: https://www.iso.org/standard/67658.html (ISO 11553-1:2020); https://www.osha.gov/laser-hazards/standards (21 CFR 1040, IEC 60825-1 context)
