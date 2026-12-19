# Analog Screech Detector & DAQ

![Top 3D PCB render of the 4-layer Analog Screech Detector & DAQ board](docs/images/pcb_top_3d.png)

4-layer mixed-signal rocket engine combustion instability ("screech", 4–20 kHz) detector with a zero-latency analog hardware kill-switch and dual data acquisition (MicroSD + wired UART).

## Quick Links

- **Design Documentation (CDR PDF):** [`docs/Analog_Screech_Detection_and_DAQ.pdf`](docs/Analog_Screech_Detection_and_DAQ.pdf)
- **Interactive HTML BOM:** [`docs/ibom.html`](docs/ibom.html) *(GitHub Pages: `https://chinmayadas2007.github.io/analog-screech-detector-daq/ibom.html`)*
- **KiCad Hardware Source:** [`hardware/`](hardware/)
- **JLCPCB Manufacturing Outputs:** [`production/`](production/)
- **Design Reports (DRC / Board Report):** [`docs/reports/`](docs/reports/)

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Target Band** | Tunable (4–20 kHz screech regime; bench-verified at 2 kHz) |
| **Form Factor & Stackup** | 100 × 100 mm, 4-Layer FR-4 (`F.Cu` / `In1.Cu` Solid GND / `In2.Cu` Split Power / `B.Cu`) |
| **Power Architecture** | 28V avionics bus → isolated +5V (`NSD10`), +3.3V digital LDO (`AMS1117-3.3`), bipolar ±12V analog (`IA0512S`), 2.0 mm galvanic isolation barrier |
| **Analog Front-End** | Anti-phase piezo differential input → `INA128` (`G ≈ 9.93x`) → `TL084` 2nd-order tunable MFB bandpass (vernier 5k/50k trimpots) → superdiode precision envelope detector → `LM311` comparator → `NE555D` hardware latch |
| **Digital DAQ Core** | `ESP32-WROOM-32UE`, `MCP3204` 12-bit SPI ADC (HSPI), MicroSD logging (VSPI), DE-9 wired UART telemetry, `PC817` optocoupled fault interrupt, `CH340C` USB-C auto-flash, 12-pin auxiliary GPIO header |
| **Layout Metrics** | 380 pads, 153 vias (0.8/0.4 mm power/kill, 0.6/0.3 mm signal), 101 nets, 45-degree routing, netclass-enforced clearances (0.2 mm–0.5 mm) |

## Repository Structure

```text
analog-screech-detector-daq/
├── hardware/
│   ├── acoustic_resonance_detector.kicad_pro   # KiCad project configuration
│   ├── acoustic_resonance_detector.kicad_pcb   # 4-layer PCB layout
│   ├── acoustic_resonance_detector.kicad_sch   # Top-level schematic
│   ├── analog.kicad_sch                        # Analog front-end & kill-switch latch
│   ├── power.kicad_sch                         # Isolated 28V/5V/±12V/3.3V power supply
│   ├── esp32.kicad_sch                         # ESP32-WROOM-32UE DAQ & interfaces
│   ├── adc.kicad_sch                           # Reserved ADC sub-sheet
│   └── fabrication-toolkit-options.json        # JLCPCB fabrication export config
├── production/
│   ├── acoustic_resonance_detector.zip         # JLCPCB 4-layer Gerber & drill archive
│   ├── bom.csv                                 # Assembly BOM (LCSC/JLCPCB)
│   ├── designators.csv                         # Component designator map
│   ├── netlist.ipc                             # IPC-D-356 netlist
│   └── positions.csv                           # Pick-and-place CPL file
├── docs/
│   ├── Analog_Screech_Detection_and_DAQ.pdf    # Full engineering & CDR documentation
│   ├── ibom.html                               # Interactive HTML BOM (GitHub Pages)
│   ├── images/
│   │   ├── pcb_top_3d.png                      # 3D top PCB render (README hero)
│   │   └── social_preview_1280x640.png         # GitHub social preview (1280x640)
│   └── reports/
│       ├── DRC.rpt                             # KiCad Design Rule Check report
│       └── report.txt                          # Board & fabrication report
├── .gitignore
├── LICENSE                                     # MIT License
└── README.md
```

## Verification & Current Status

- **Design Status:** Schematic and 4-layer PCB layout complete.
- **Analog Validation:** Fault chain verified in LTspice (~0.5 ms latch latency) and on breadboard with oscilloscope and function generator.
- **DFM / Manufacturing Check:** JLCPCB 4-layer Gerber and PCBA dry-run verified.
- **Fabrication:** Physical Rev 0 PCB fabrication pending.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Chinmaya Das.
