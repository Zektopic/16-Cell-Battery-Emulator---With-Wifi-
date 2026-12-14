# 16-Cell Battery Emulator (Analog & Wi-Fi)

[![KiCad](https://img.shields.io/badge/KiCad-7.x-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Hardware](https://img.shields.io/badge/Hardware-Schematic%20%26%20PCB%20(WIP)-orange)](#current-project-status)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

KiCad hardware design files for a **16-cell series battery pack emulator** intended for Battery Management System (BMS) research, development, and bench testing. The repository contains two KiCad 7 hardware variants: a manually adjustable **Analog** design and an **ESP32 Wi-Fi** variant that adds I2C digital potentiometers (`AD5254`) for programmable cell-voltage control.

> **Work-in-progress notice:** Both schematics are populated, and footprints are imported into 2-layer PCBs, but **PCB routing, board outline (`Edge.Cuts`), final passive values, and ESP32 firmware are not yet complete**. See [Current Project Status](#current-project-status) before attempting fabrication.

---

## Table of Contents

- [Design Variants](#design-variants)
- [Hardware Architecture](#hardware-architecture)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
- [Repository File Inventory](#repository-file-inventory)
- [Current Project Status](#current-project-status)
- [Hardware & Electrical Safety](#hardware--electrical-safety)
- [Prerequisites & Opening the Projects](#prerequisites--opening-the-projects)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

---

## Design Variants

| Feature | Analog Variant (`BatteryEmulator/`) | Wi-Fi Variant (`BatteryEmulator - WIFI/`) |
| :--- | :--- | :--- |
| **KiCad Project** | `BatteryEmulator.kicad_pro` | `BatteryEmulatorwifi.kicad_pro` |
| **Schematic Symbols (non-power)** | 211 | 216 |
| **PCB Footprints** | 187 | 208 |
| **PCB Copper Layers / Thickness** | 2 layers (`F.Cu`, `B.Cu`), 1.6 mm | 2 layers (`F.Cu`, `B.Cu`), 1.6 mm |
| **PCB Nets** | 92 | 195 |
| **Cell Control** | Manual slide & rotary potentiometers | Manual potentiometers + 4× `AD5254` quad I2C digital potentiometers |
| **Wireless / MCU** | None | `ESP32-WROOM-32` (`U38`) over I2C (`SDA`/`SCL`) |
| **PCB Routing Status** | Unrouted (0 segments, 0 vias, no `Edge.Cuts`) | Unrouted (0 segments, 0 vias, no `Edge.Cuts`) |

---

## Hardware Architecture

Both variants implement a 16-cell isolated DC-DC stack architecture for emulating series-connected battery cells alongside BMS sense interfaces:

- **Isolated Cell Stages (16×):** Each cell channel uses isolated DC-DC converter modules (`ITX4805SA` and `TMR_1-0513`) paired with `AMS1117CD-5.0` 5.0 V linear regulators and potentiometer-based adjustment stages to establish isolated, stackable cell potentials.
- **Cell Tap & Pack Terminals:**
  - Cell balance / voltage sense taps: `CTREF` and `CT1` through `CT16` (routed to the 16-pin header `J3`).
  - Pack power & current-sense signals: `TERMP`, `TERMN`, `TERMN+`, `SENSE_P`, `SENSE_N`, and thermistor emulation line `TEMP_NTC` (routed to the 8-pin header `J4`).
- **Power Input & Protection:** Dual barrel jack inputs (`J1`, `J2`) with `12V` / `VPWR` rails, two fuses (`F1`, `F2`), a Schottky diode (`D_Schottky`), and an indicator `LED`.
- **Wi-Fi Digital Control (`BatteryEmulator - WIFI/` only):**
  - `ESP32-WROOM-32` (`U38`) communicates over I2C (`SDA`, `SCL`) with four `AD5254` quad 256-position digital potentiometers (`U34`–`U37`, powered via `VDD1`–`VDD4`), providing 16 digitally addressable channels.

---

## Bill of Materials (BOM)

Extracted directly from `BatteryEmulator.kicad_sch` and `BatteryEmulatorwifi.kicad_sch`:

| Component / Value | KiCad Symbol | Footprint | Analog Qty | Wi-Fi Qty | Notes |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `ESP32-WROOM-32` | `RF_Module:ESP32-WROOM-32` | `RF_Module:ESP32-WROOM-32` | — | 1 | `U38` (Wi-Fi/BLE MCU) |
| `AD5254` | `Potentiometer_Digital:AD5254` | `Package_SO:TSSOP-20_4.4x6.5mm_P0.65mm` | — | 4 | `U34`–`U37` (4× quad I2C digipot = 16 ch) |
| `ITX4805SA` | `Converter_DCDC:ITX4805SA` | `Converter_DCDC:Converter_DCDC_Murata_CRE1xxxxxxSC_THT` | 16 | 16 | `PS1`–`PS16` isolated DC-DC |
| `TMR_1-0513` | `Regulator_Switching:TMR_1-0513` | `Converter_DCDC:Converter_DCDC_TRACO_TMR-1-xxxx_Single_THT` | 16 | 16 | Isolated DC-DC converter |
| `AMS1117CD-5.0` | `Regulator_Linear:AMS1117CD-5.0` | `Package_TO_SOT_SMD:TO-252-3_TabPin2` | 17 | 17 | 5.0 V LDO regulator |
| `R_Potentiometer` | `Device:R_Potentiometer` | `PCM_Potentiometer_THT_AKL:Potentiometer_Bourns_PTA6043_Single_Slide` | 17 | 17 | Slide potentiometer |
| `R_Potentiometer_US` | `Device:R_Potentiometer_US` | `Potentiometer_THT:Potentiometer_Alps_RK09Y11_Single_Horizontal` | 17 | 17 | Horizontal rotary potentiometer |
| `C_0805` | `PCM_Capacitor_AKL:C_0805` | `Capacitor_SMD:C_0805_2012Metric` | 67 | 67 | Placeholder value — finalize capacitance & voltage rating |
| `R_0805` | `PCM_Resistor_AKL:R_0805` | `Resistor_SMD:R_0805_2012Metric` | 53 | 53 | Placeholder value — finalize resistance & power rating |
| `Fuse` | `Device:Fuse` | *(unassigned)* | 2 | 2 | `F1`, `F2` — assign footprint & current rating |
| `Barrel_Jack_MountingPin` | `Connector:Barrel_Jack_MountingPin` | *(unassigned)* | 1 | 1 | `J1` — assign footprint |
| `Barrel_Jack_Switch_MountingPin` | `Connector:Barrel_Jack_Switch_MountingPin` | *(unassigned)* | 1 | 1 | `J2` — assign footprint |
| `Conn_01x16` | `Connector_Generic:Conn_01x16` | *(unassigned)* | 1 | 1 | `J3` (16-pin cell tap header) — assign footprint |
| `Conn_01x08` | `Connector_Generic:Conn_01x08` | *(unassigned)* | 1 | 1 | `J4` (8-pin auxiliary header) — assign footprint |
| `D_Schottky` | `Device:D_Schottky` | *(unassigned)* | 1 | 1 | Assign part & footprint |
| `LED` | `Device:LED` | *(unassigned)* | 1 | 1 | Assign part & footprint |

---

## Repository File Inventory

```text
.
├── BatteryEmulator/                          # Analog 16-cell emulator (KiCad 7)
│   ├── BatteryEmulator.kicad_pro             # KiCad project file
│   ├── BatteryEmulator.kicad_sch             # Main schematic (A2, 211 components)
│   ├── BatteryEmulator.kicad_pcb             # 2-layer PCB (187 footprints, unrouted)
│   ├── BatteryEmulator.kicad_prl             # Local project settings
│   ├── fp-info-cache                         # KiCad footprint info cache
│   └── BatteryEmulator-backups/              # 13 historical KiCad auto-backup zips
├── BatteryEmulator - WIFI/                   # ESP32 Wi-Fi 16-cell emulator (KiCad 7)
│   ├── BatteryEmulatorwifi.kicad_pro         # KiCad project file
│   ├── BatteryEmulatorwifi.kicad_sch         # Main schematic (A2, 216 components)
│   ├── BatteryEmulatorwifi.kicad_pcb         # 2-layer PCB (208 footprints, unrouted)
│   ├── BatteryEmulatorwifi.kicad_prl         # Local project settings
│   ├── fp-info-cache                         # KiCad footprint info cache
│   └── BatteryEmulatorwifi-backups/          # 5 historical KiCad auto-backup zips
├── .gitattributes                            # Line-ending normalization
├── .gitignore                                # OS, editor, and KiCad transient ignores
├── LICENSE                                   # MIT License
├── README.md                                 # Project documentation
└── SECURITY.md                               # Vulnerability reporting & hygiene policy
```

---

## Current Project Status

Before ordering PCBs or assembling hardware, the following items must be completed and verified:

- [x] Analog schematic capture (`BatteryEmulator.kicad_sch`)
- [x] Wi-Fi variant schematic capture with `ESP32-WROOM-32` and `AD5254` (`BatteryEmulatorwifi.kicad_sch`)
- [ ] Assign final component values/ratings for all `R_0805` (53×) and `C_0805` (67×) passives
- [ ] Assign footprints for `F1`, `F2`, `J1`, `J2`, `J3`, `J4`, `D_Schottky`, and `LED`
- [ ] Verify I2C isolation / level-shifting strategy between `ESP32-WROOM-32` and stacked cell stages on the Wi-Fi variant
- [ ] Run Electrical Rules Check (ERC) with zero unresolved errors
- [ ] Define `Edge.Cuts` board outline, place components with appropriate creepage/clearance, route copper traces/vias/zones, and pass Design Rules Check (DRC)
- [ ] Export manufacturing outputs (Gerbers, drill files, CPL, finalized BOM)
- [ ] Develop and test ESP32 firmware for the Wi-Fi variant (no firmware source is currently in this repository)

---

## Hardware & Electrical Safety

> **WARNING — Hazardous DC Stack Voltage:** A 16-cell series battery emulator can generate **50 V–70+ V DC** across the full pack terminals (`TERMP` to `TERMN`, e.g. ~67.2 V DC at 4.2 V/cell). Voltages above 60 V DC pose a shock and arc hazard.

- **Isolation boundaries:** Maintain adequate creepage and clearance across the galvanic isolation barriers of the `ITX4805SA` and `TMR_1-0513` DC-DC converters during PCB layout, and verify that digital control lines (`SDA`/`SCL` on the Wi-Fi variant) do not inadvertently bridge isolated cell potentials.
- **Current limiting & fusing:** Always verify fuse ratings (`F1`, `F2`) and power up initially using a current-limited bench power supply before connecting a BMS under test.
- **Thermal & ESD precautions:** Check power dissipation across the `AMS1117CD-5.0` linear regulators and series pass elements under load, and follow ESD handling procedures for the `ESP32-WROOM-32` and `AD5254` ICs.
- **Research & bench use only:** This design is provided as-is for research and testing without safety certification.

---

## Prerequisites & Opening the Projects

1. Install **KiCad 7.0 or newer** (schematics use format `20230121`; PCBs use format `20221018`).
2. Install the **AKL (Awesome KiCad Library)** plugin via KiCad's **Plugin and Content Manager (PCM)** so the following symbol/footprint libraries resolve cleanly:
   - `PCM_Capacitor_AKL`
   - `PCM_Resistor_AKL`
   - `PCM_Potentiometer_THT_AKL`
3. Open either project in KiCad:
   - Analog: `BatteryEmulator/BatteryEmulator.kicad_pro`
   - Wi-Fi: `BatteryEmulator - WIFI/BatteryEmulatorwifi.kicad_pro`

---

## Security

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and repository hygiene guidelines. Do not open public issues for security vulnerabilities, and never commit Wi-Fi credentials, secrets, or KiCad `.lck` files.

---

## Contributing

Issues and pull requests are welcome. When contributing schematic or PCB updates:

1. Run **ERC** (schematic) and **DRC** (PCB) in KiCad and note the results in your pull request.
2. Keep changes focused and avoid committing KiCad lock files (`*.lck`), backup archives (`*-backups/`), or local cache files (`fp-info-cache`).

---

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for details.
