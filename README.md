<div align="center">

# 🚦 Traffic Light Control Slave Board

**2-Layer Industrial Traffic Signal Controller PCB — Hardware Design (`KiCad`)**

[![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Layers](https://img.shields.io/badge/PCB-2--Layer%20FR--4%20(1.6mm)-2E8555)](#board-specifications--design-rules)
[![Dimensions](https://img.shields.io/badge/Dimensions-172.23%20×%2087.49%20mm-0284C7)](#board-specifications--design-rules)
[![DRC](https://img.shields.io/badge/DRC-0%20Errors%20%7C%200%20Unconnected-16A34A)](#design-verification--kicad-setup)
[![Power](https://img.shields.io/badge/Power-24V%20DC%20→%205V%20Buck-D97706)](#subsystems--key-components)
[![Comms](https://img.shields.io/badge/Bus-Full--Duplex%20RS--485%20(Surge%20Guarded)-0891B2)](#subsystems--key-components)

<br/>

<img src="docs/images/pcb_iso_hero.png" alt="Traffic Light Control Slave Board Isometric 3D Render" width="92%"/>

<p><em>Raytraced 3D isometric view of the assembled Traffic Light Control Slave PCB featuring dual pole output terminals, 24V-to-5V buck power stage, surge-protected RS-485 bus, and mikroBUS™ wireless expansion.</em></p>

</div>

---

## 📋 Overview

The **Traffic Light Control Slave Board** is a field-deployable 2-layer controller PCB designed to drive and monitor dual multi-aspect traffic signal poles (`Pole 1` & `Pole 2`) over a ruggedized industrial **RS-485** link, with optional **WI-SUN / mikroBUS™** wireless connectivity.

### Key Highlights
- **Dual Traffic Signal Pole Outputs:** Two independent **8-channel Darlington sink drivers (`ULQ2803A`)** feeding 10-pin screw terminal blocks (`J12`, `J19`) with dedicated **Red / Amber / Green 1 / Green 2** control and RC-filtered resistor-divider **Readback (`RB`)** monitoring.
- **Industrial Surge-Protected RS-485 Bus:** Full-duplex **`THVD1552DGSR`** transceiver guarded by multi-stage transient protection: **Gas Discharge Tubes (`2036-15-BLF`)**, **Bourns `TBU-CA065-200-WH` current limiters**, **`SA15CA` TVS diodes**, and series fault resistors.
- **24 V DC Industrial Input Stage:** Protected barrel-jack (`PJ-102AH`) and header input with **`SMA6J26CA` TVS** + **`11DQ05` Schottky diode** feeding an **`LM2574-5.0YN`** switching buck regulator (`SRR1280-331K` inductor) with **1.0 mm widened `+5V` power traces**.
- **Expandable MCU & RF Architecture:** Centered around **`R7F100GJN3CFA#BA0`** (`52-QFP`) with dual timing crystals (`16 MHz` + `32.768 kHz`), configuration DIP switches (`A6D-4100` & `A6D-2100`), **`MIKROBUS1`** host socket, **`TOOL0`** programming, and **`RS232_DEBUG`** headers.

---

## 🗺️ Hardware Architecture & Layout Map

<div align="center">
  <img src="docs/images/pcb_architecture_callouts.png" alt="Traffic Control Slave PCB Subsystems Map" width="96%"/>
</div>

### System Block Diagram

```mermaid
flowchart LR
    PWR["24V DC Input<br/>PJ-102AH / J2"] --> PROT_PWR["Input Protection<br/>SMA6J26CA TVS + 11DQ05"]
    PROT_PWR --> BUCK["5V Buck Regulator<br/>LM2574-5.0YN + SRR1280-331K"]
    BUCK -->|"+5V (1.0 mm rail)"| MCU["MCU Core<br/>R7F100GJN3CFA#BA0 (52-QFP)<br/>16 MHz + 32.768 kHz"]

    MCU -->|"Pole 1 Control"| DRV1["ULQ2803A (U3)"] --> P1["Pole 1 Terminal (J12)<br/>R / A / G1 / G2 + Readback"]
    MCU -->|"Pole 2 Control"| DRV2["ULQ2803A (U5)"] --> P2["Pole 2 Terminal (J19)<br/>R / A / G1 / G2 + Readback"]
    P1 -.->|"RB Sense"| MCU
    P2 -.->|"RB Sense"| MCU

    MCU <-->|"UART TX/RX + DE"| RS485["THVD1552DGSR (U2)<br/>Full-Duplex RS-485"]
    RS485 <--> SURGE["Surge Protection Stage<br/>GDT 2036-15 + TBU-CA065 + SA15CA TVS"]
    SURGE <--> BUS["RS-485 Field Terminals<br/>J6 & J7"]

    MCU <-->|"SPI / I2C / UART / GPIO"| MB["mikroBUS™ Host (MIKROBUS1)<br/>WI-SUN / RF Expansion"]
    CFG["DIP Config (SW1, SW3)<br/>Reset (SW2) & Status LEDs"] --> MCU
    DBG["Debug & Aux I/O<br/>TOOL0 / RS232_DEBUG (J13–J17, U4)"] <--> MCU
```

---

## 📐 Board Specifications & Design Rules

| Parameter | Specification |
|---|---|
| **PCB Type & Stackup** | 2-Layer FR-4 (`F.Cu` + `B.Cu`), **1.6 mm** thickness |
| **Board Outline** | **172.23 × 87.49 mm** with rounded corners & 4 corner mounting holes |
| **Copper Pour & Grounding** | Solid `GND` pours on both `F.Cu` & `B.Cu` with **350 vias** (including targeted `0.60 / 0.30 mm` `GND` return & shielding stitching) |
| **Footprints & Routing** | **174 footprints** (`125` SMD, `36` THT) · **1,145 track segments** |
| **DRC Status** | **0 Errors · 0 Warnings · 0 Unconnected items** (verified via `kicad-cli pcb drc --severity-all`) |

### Netclass Geometry Rules (`THROUGH_HOLE_SLAVE.kicad_pro`)

| Netclass | Trace Width | Clearance | Purpose |
|---|---:|---:|---|
| **`Default`** | `0.20 mm` | `0.15 mm` | General digital GPIO, readback, and MCU signals |
| **`RS485_DIFF`** | `0.25 mm` | `0.18 mm` | Full-duplex `THVD1552DGSR` differential TX/RX pairs |
| **`POWER_HV`** | `0.80 mm` | `0.20 mm` | `+24V` DC input & high-voltage field side traces |
| **`POWER_5V`** | `1.00 mm` | `0.15 mm` | Main `+5V` / `+5V_SWITCHED` power distribution (necked only at fine pads) |

---

## 🔍 3D Assembly Views (Top & Bottom)

<table>
  <tr>
    <th align="center" width="50%">Top Side Assembly (<code>F.Cu</code> / <code>F.SilkS</code>)</th>
    <th align="center" width="50%">Bottom Side Pour &amp; Silkscreen (<code>B.Cu</code> / <code>B.SilkS</code>)</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/pcb_top_3d.png" alt="Top 3D PCB Render" width="100%"/>
      <br/><sub>Features power buck converter, dual ULQ2803A pole drivers, MCU, DIP switches, mikroBUS™, RS-485 surge bay, and Top Traffic Signal emblem.</sub>
    </td>
    <td align="center">
      <img src="docs/images/pcb_bottom_3d.png" alt="Bottom 3D PCB Render" width="100%"/>
      <br/><sub>Continuous ground return plane with stitched shielding vias and custom mirrored <em>TRAFFIC CONTROL / SLAVE MODULE</em> bottom badge.</sub>
    </td>
  </tr>
</table>

---

## 🧬 Copper Layers & Silkscreen Plots (2-Layer X-Ray)

<details open>
<summary><strong>Click to expand / collapse scalable vector copper &amp; silkscreen plots (F.Cu &amp; B.Cu)</strong></summary>

<br/>

<table>
  <tr>
    <th align="center" width="50%">Front Copper + Silkscreen (<code>F.Cu</code>, <code>F.SilkS</code>, <code>Edge.Cuts</code>)</th>
    <th align="center" width="50%">Back Copper + Silkscreen (<code>B.Cu</code>, <code>B.SilkS</code>, <code>Edge.Cuts</code>, mirrored view)</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/pcb_front_copper.svg" alt="Front Copper Layer SVG" width="100%"/></td>
    <td align="center"><img src="docs/images/pcb_back_copper.svg" alt="Back Copper Layer SVG" width="100%"/></td>
  </tr>
</table>

</details>

---

## 🧩 Subsystems & Key Components

| Subsystem | Schematic Sheet | Key Parts &amp; Functions |
|---|---|---|
| **Power Supply** | [`Power.kicad_sch`](THROUGH_HOLE_SLAVE_091626/Power.kicad_sch) | `J1` (`PJ-102AH` DC jack), `D1` (`SMA6J26CA` TVS), `CR1` (`11DQ05` Schottky), `U1` (`LM2574-5.0YN` 5V buck), `L1` (`SRR1280-331K`), `C1–C9` bulk/decoupling |
| **MCU Core** | [`MCU.kicad_sch`](THROUGH_HOLE_SLAVE_091626/MCU.kicad_sch) | `IC2` (`R7F100GJN3CFA#BA0`, 52-QFP), `XTAL1` (`ABL-16.000MHZ-B2`), `XTAL2` (`AB26T-32.768KHZ-6`), `SW3` (`A6D-2100`), status LEDs (`D2–D4`) |
| **Traffic Pole Drivers** | [`POLE_IF.kicad_sch`](THROUGH_HOLE_SLAVE_091626/POLE_IF.kicad_sch) / [`POLE_IF_2.kicad_sch`](THROUGH_HOLE_SLAVE_091626/POLE_IF_2.kicad_sch) | Dual `ULQ2803A` (`U3`, `U5`), 10-pos screw terminals `J12` &amp; `J19` (`1935242`), lamp aspect drive + divider readback networks (`R29–R64`) |
| **RS-485 Interface** | [`RS485_IF.kicad_sch`](THROUGH_HOLE_SLAVE_091626/RS485_IF.kicad_sch) | `U2` (`THVD1552DGSR`), `GDT1/GDT2` (`2036-15-BLF`), `F1–F4` (`TBU-CA065-200-WH`), `CR7–CR15` (`SA15CA` TVS), `R49–R52` surge resistors, `J6/J7` (`1935190`) |
| **Wireless Expansion** | [`MIKROBUS.kicad_sch`](THROUGH_HOLE_SLAVE_091626/MIKROBUS.kicad_sch) / [`WI-SUN.kicad_sch`](THROUGH_HOLE_SLAVE_091626/WI-SUN.kicad_sch) / [`VISON.kicad_sch`](THROUGH_HOLE_SLAVE_091626/VISON.kicad_sch) | `MIKROBUS1` standard socket (`SPI`, `I2C`, `UART`, `PWM`, `INT`, `RST`, `AN`, `3.3V/5V`) for WI-SUN / wireless plug-in modules |
| **Peripherals &amp; Debug** | [`OTHER_PER_IF.kicad_sch`](THROUGH_HOLE_SLAVE_091626/OTHER_PER_IF.kicad_sch) | `SW1` (`A6D-4100` 4-pos DIP), `SW2` (`TL1105BF250Q` reset), `U4` (`SN74LVC1G126DCKR` buffer), `J13–J17` (`TOOL0`, `RS232_DEBUG`, auxiliary GPIO) |

---

## 🛠️ Design Verification & KiCad Setup

### Opening the Project
1. Clone this repository so both `THROUGH_HOLE_SLAVE_091626/` and `FOOTPRINT_091626/` sit side-by-side:
   ```bash
   git clone https://github.com/gowthamnow/TRAFFIC_CONTROL_BOARD.git
   ```
2. Open [`THROUGH_HOLE_SLAVE_091626/THROUGH_HOLE_SLAVE.kicad_pro`](THROUGH_HOLE_SLAVE_091626/THROUGH_HOLE_SLAVE.kicad_pro) in **KiCad 10**.
3. Custom project footprints resolve automatically via [`fp-lib-table`](THROUGH_HOLE_SLAVE_091626/fp-lib-table) (`${KIPRJMOD}/../FOOTPRINT_091626/FOOTPRINT` and `${KIPRJMOD}/deva_lib.pretty`).

### Re-running DRC via CLI
```powershell
kicad-cli pcb drc --refill-zones --severity-all --format json -o drc.json `
  THROUGH_HOLE_SLAVE_091626/THROUGH_HOLE_SLAVE.kicad_pcb
```
> **Latest verified check:** `0` DRC errors, `0` warnings, `0` unconnected nets.

---

## 📁 Repository Structure

```text
TRAFFIC_CONTROL_BOARD/
├── README.md                          # Project overview, specs, & visual build documentation
├── docs/images/                       # High-res 3D renders, subsystem blueprint, & layer SVGs
│   ├── pcb_iso_hero.png
│   ├── pcb_architecture_callouts.png
│   ├── pcb_top_3d.png
│   ├── pcb_bottom_3d.png
│   ├── pcb_front_copper.svg
│   └── pcb_back_copper.svg
├── FOOTPRINT_091626/FOOTPRINT/        # Custom .kicad_mod footprints (connectors, GDT, TBU, IC, etc.)
├── THROUGH_HOLE_SLAVE_091626/         # Main KiCad 10 schematic & PCB project
│   ├── THROUGH_HOLE_SLAVE.kicad_pro   # Project & netclass settings
│   ├── THROUGH_HOLE_SLAVE.kicad_sch   # Root hierarchical schematic + 9 sub-sheets
│   ├── THROUGH_HOLE_SLAVE.kicad_pcb   # Routed 2-layer PCB layout
│   ├── fp-lib-table                   # Relative project footprint library mapping
│   └── sym-lib-table / deva_lib.*     # Project symbols & local footprints
├── THROUGH_HOLE_SLAVE.pdf             # Exported schematic documentation
├── THROUGH_HOLE_SLAVE.csv             # Bill of Materials (BOM)
└── THROUGH_HOLE_SLAVE_091626.net      # Generated KiCad netlist
```
