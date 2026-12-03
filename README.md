# Industrial IoT Gateway with Custom Power Management

A 4-layer PCB design for an industrial IoT gateway: it reads RS485 (Modbus RTU) devices with an ESP32-S3 and is meant to publish the data over WiFi/MQTT. Designed and routed in KiCad, with fabrication files (Gerbers and drill) exported.

> **Status: design only.** The schematic is complete and the board is routed with 0 unrouted nets, but the board has **not been fabricated, assembled or tested**, and no firmware is included yet.

![3D view](images/3d-view.png)

---

## Overview

Older industrial machines expose RS485 Modbus, while cloud dashboards speak WiFi and MQTT. This board sits between them: an ESP32-S3 talks to the RS485 bus through a 3.3 V transceiver, and runs from a 12 V supply through a custom buck + LDO power chain.

Use cases: factory machine monitoring, agricultural sensor networks, building automation, energy metering.

## System block diagram (hand sketch)

![System sketch](images/system-sketch.png)

## Schematic

[Full schematic (PDF)](schematic/Industrial-IoT-Gateway-schematic.pdf)

![Schematic](images/schematic.png)

## Hardware

| Block | Part | Notes |
|---|---|---|
| MCU | ESP32-S3-WROOM-1 | Dual-core, WiFi + BLE, antenna at board edge with keep-out |
| Buck converter | TPS54336A | 12 V to 5 V, 340 kHz, 15 µH inductor, 2 x 47 µF output |
| LDO | TLV1117-33 | 5 V to 3.3 V |
| RS485 | MAX3485 | 3.3 V half-duplex, DE/RE tied together, 120 Ω termination jumper |
| USB-UART | CH340C + USB-C | Programming/serial; no auto-reset, use BOOT + RESET |
| RTC | DS3231M | I2C, CR2032 backup |
| Flash | W25Q64JV | SPI, local data logging |
| Protection | SMBJ15A TVS, 500 mA polyfuse | On the 12 V input |

## Design decisions

**Why a buck converter instead of an LDO for 12 V to 5 V?**
At 0.4 A, a linear regulator drops (12 - 5) x 0.4 = 2.8 W as heat. The buck converter dissipates well under 0.3 W, so no heatsink is needed for 24/7 operation.

**Buck design numbers**
- Output: 0.8 V x (1 + 100k / 19.1k) = 4.99 V
- Inductor ripple: 5 x (1 - 5/12) / (15 µH x 340 kHz) = 0.57 A peak-to-peak
- Enable divider (220k / 43.2k) starts the converter at about 7.3 V

**Why RS485?** Existing machines already speak RS485, and it works reliably over long cable runs in noisy environments.

**Why 4 layers?** Layer 2 is a solid GND plane and layer 3 is a 3.3 V plane. This contains buck switching noise and gives every signal a solid return path, which matters next to the WiFi antenna.

**Why MAX3485?** It runs at 3.3 V, so it connects directly to ESP32-S3 GPIO. (The MAX3485E variant adds +/-15 kV ESD protection.)

## PCB specifications

| Parameter | Value |
|---|---|
| Layers | 4 (F.Cu / GND / PWR / B.Cu), 1.6 mm |
| Board size | 100 mm x 75 mm |
| Track width | 0.25 mm signals, 0.5 mm power |
| Min clearance | 0.2 mm |
| Vias | 96 (0.6 / 0.3 mm), 54 of them GND stitching |
| USB D+/D- | Differential pair, matched to within 0.2 mm |
| Antenna | Keep-out on all layers (no tracks, vias or copper) |

### DRC result

0 errors and 0 unconnected items. The 9 warnings are all cosmetic silkscreen items (silkscreen touching the board edge or solder mask on J1/J2, and a few reference labels overlapping on SW1/SW2, U5/FB1 and L1/R4). They do not affect copper or fabrication.

![DRC result](images/drc-result.png)

![Top copper](images/top-copper.png)
![PCB editor](images/pcb-editor.png)

## Repository structure

```
.
├── Industrial IoT Gateway with Custom Power Management.kicad_pro
├── Industrial IoT Gateway with Custom Power Management.kicad_sch
├── Industrial IoT Gateway with Custom Power Management.kicad_pcb
├── schematic/   Schematic PDF
├── gerbers/     Gerber + drill files (exported Dec 2026)
├── images/      Schematic, 3D view, copper view, DRC result, system sketch
└── *.pdf        Datasheets
```

## Project status

- [x] Datasheets studied (TPS54336A family, MAX3485 family, ESP32-S3)
- [x] Power chain designed and calculated
- [x] Schematic complete
- [x] PCB placed and routed (0 unrouted)
- [x] Gerbers and drill files exported
- [x] DRC run: 0 errors, 0 unconnected items, 9 silkscreen-only warnings (see below)
- [ ] ERC re-run on the final schematic
- [ ] Layout tuning (shorter buck feedback/compensation routes, input capacitors closer to the buck IC)
- [ ] BOM with LCSC part numbers
- [ ] Fabrication, bring-up and firmware (not yet planned)

## Known limitations / possible improvements

- No DTR/RTS auto-reset; enter the bootloader manually with BOOT + RESET.
- No RS485 bias resistors or surge/ESD diodes on A/B; add them for long or noisy buses.
- The 500 mA polyfuse is lower than the buck's 3 A capability; size it for the real load.
- Some part symbols/values need tidying (MAX3485 vs MAX3485E, W25Q64 vs W25Q32 symbol).
- USB-C is data-only; the board is powered from the DC jack.

## Tools

- KiCad (schematic and PCB layout)

## Author

Nithin A U, B.E. Electrical and Electronics Engineering, R N S Institute of Technology  
LinkedIn: https://www.linkedin.com/in/nithin-a-u-912199385/  
Email: aunithin2108@gmail.com
