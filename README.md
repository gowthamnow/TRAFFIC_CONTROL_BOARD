<div align="center">

# Traffic Light Control Slave Board (`THROUGH_HOLE_SLAVE`)

**Industrial 2-Layer Controller PCB — 24V DC Power Stage, Dual Pole Output Drivers, Surge-Protected Full-Duplex RS-485 & Wireless Expansion (`mikroBUS™` / `WI-SUN` / `VISON`)**

![KiCad](https://img.shields.io/badge/EDA-KiCad%2010-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Layers](https://img.shields.io/badge/Stackup-2--Layer%20FR--4%20(1.6mm)-2E7D32?style=for-the-badge)
![Dimensions](https://img.shields.io/badge/Board-172.23%20%C3%97%2087.49%20mm-0284C7?style=for-the-badge)
![DRC](https://img.shields.io/badge/DRC-0%20Errors%20%7C%200%20Warnings-16A34A?style=for-the-badge)

<br>

<img src="docs/images/pcb_iso_hero.png" alt="Traffic Light Control Slave Board Isometric 3D Render" width="92%">

</div>

---

## 3D Assembly & Routing Showcase

Watch the full board build in 3D — from bare FR-4 substrate and ENIG pads, through 5-wave top-down component placement (`174` footprints), outward copper trace routing & `GND` via stitching (`1,191` trace segments / `350` vias), 2-layer ground pour fill, and a `180°` underside flip reveal:

<div align="center">

![3D PCB Pick-and-Place and Routing Animation](docs/images/pcb_assembly_preview.gif)

**[Download / Watch Full HD `1920×1080` (`24 fps`, H.264) Video → `docs/media/pcb_assembly_1080p_hq.mp4`](docs/media/pcb_assembly_1080p_hq.mp4)**

</div>

---

## Annotated Hardware Subsystems

<div align="center">
  <img src="docs/images/pcb_architecture_callouts.png" alt="PCB Hardware Subsystems Callout Map" width="96%">
</div>

| # | Subsystem | Schematic Sheet | Key Parts & Function |
|:-:|:---|:---|:---|
| **1** | **Power Supply (`24V → 5V`)** | [`Power.kicad_sch`](THROUGH_HOLE_SLAVE_091626/Power.kicad_sch) | `PJ-102AH` (`J1`) / `XG8T-0231` (`J2`, `J3`) 24V DC input, `SMA6J26CA` (`D1`) TVS surge clamp, `11DQ05` (`CR1`) Schottky, `LM2574-5.0YN` (`U1`) 5V step-down buck converter with `SRR1280-331K` inductor, `ESH107M100AH4AA` bulk cap, `PWR_LED` (`D2`). |
| **2** | **Dual Pole Drivers & Readback** | [`POLE_IF.kicad_sch`](THROUGH_HOLE_SLAVE_091626/POLE_IF.kicad_sch)<br>[`POLE_IF_2.kicad_sch`](THROUGH_HOLE_SLAVE_091626/POLE_IF_2.kicad_sch) | Dual `ULQ2803A` (`U3`, `U5`) 8-channel Darlington sink drivers controlling Pole 1 (`J12`) & Pole 2 (`J19`) `1935242` screw terminals (`RED`, `AMBER`, `GREEN1`, `GREEN2`) with resistor-divider lamp readback feedback (`*_RB_1`, `*_RB_2`). |
| **3** | **RS-485 & Surge Protection** | [`RS485_IF.kicad_sch`](THROUGH_HOLE_SLAVE_091626/RS485_IF.kicad_sch) | `THVD1552DGSR.A` (`U2`) full-duplex transceiver protected by dual `2036-15-BLF` gas discharge tubes (`GDT1`, `GDT2`), four `TBU-CA065-200-WH` high-speed current limiters (`F1`–`F4`), eight `SA15CA` TVS diodes (`CR7`, `CR9`–`CR15`), power resistors (`R49`–`R52`), and `1935190` bus terminals (`J6`, `J7`). |
| **4** | **Config DIP, LEDs & `VISON` RF** | [`VISON.kicad_sch`](THROUGH_HOLE_SLAVE_091626/VISON.kicad_sch)<br>[`OTHER_PER_IF.kicad_sch`](THROUGH_HOLE_SLAVE_091626/OTHER_PER_IF.kicad_sch) | `A6D-4100` 4-pos address/mode DIP switch (`SW1`), status LEDs (`D2`, `D3`, `D4`), `TSW-107-14-T-D` (`J14`) & `SFH11-PBPC-D05-RA-BK` (`J17`) `VISON` module interface, `SN74LVC1G126DCKR` (`U4`), and UART/debug headers (`J13`, `J15`, `J16`). |
| **5** | **MCU Core & Clocks** | [`MCU.kicad_sch`](THROUGH_HOLE_SLAVE_091626/MCU.kicad_sch) | Renesas `R7F100GJN3CFA#BA0` (`IC2`, 52-pin `QFP65P1200X1200X170-52N`), `ABL-16.000MHZ-B2` 16 MHz main crystal (`XTAL1`), `AB26T-32.768KHZ-6` 32.768 kHz sub-clock (`XTAL2`), `TL1105BF250Q` reset button (`SW2`), `A6D-2100` 2-pos switch (`SW3`), programming/clock headers (`J10`, `J11`, `J20`, `J21`). |
| **6** | **`mikroBUS™` / `WI-SUN` Slot** | [`MIKROBUS.kicad_sch`](THROUGH_HOLE_SLAVE_091626/MIKROBUS.kicad_sch)<br>[`WI-SUN.kicad_sch`](THROUGH_HOLE_SLAVE_091626/WI-SUN.kicad_sch) | Standard `MIKROBUS1` host connector breaking out `SPI` (`MOSI`, `MISO`, `SCK`, `CS`), `I2C` (`SDA`, `SCL`), `UART` (`TX`, `RX`), `PWM`, `INT`, `RST`, `AN`, `3V3`, and `5V` rails for wireless (`WI-SUN`) or expansion boards. |

---

## Board Views (Top & Bottom 3D Renders)

Custom silkscreen Traffic Light Control Slave branding appears on both `F.SilkS` (three-aspect signal vector graphic next to the `RS-485` stage) and mirrored `B.SilkS` (chamfered badge emblem in the pad-free bottom `GND` pour bay).

<table>
  <tr>
    <th width="50%">Top Side (<code>F.Cu</code> / <code>F.SilkS</code>)</th>
    <th width="50%">Bottom Side (<code>B.Cu</code> / Mirrored <code>B.SilkS</code>)</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/pcb_top_3d.png" alt="Top 3D View"></td>
    <td align="center"><img src="docs/images/pcb_bottom_3d.png" alt="Bottom 3D View"></td>
  </tr>
</table>

---

## PCB Specifications & Design Rules

<table>
<tr>
<td width="52%" valign="top">

### Fabrication & Stackup
| Parameter | Specification |
|:---|:---|
| **Dimensions** | `172.23 × 87.49 mm` (rounded corners, 4× corner mounting holes) |
| **Layer Count** | `2` Copper Layers (`F.Cu` + `B.Cu`, `0.035 mm` / `1 oz` copper) |
| **Board Thickness** | `1.6 mm` total (`1.51 mm` FR-4 core, `εr = 4.5`) |
| **Total Footprints** | `174` (`125` SMD, `36` Through-Hole, fiducials/holes) |
| **Routing Metrics** | `1,191` trace/arc segments · `350` vias · Dual `GND` pours |
| **DRC Status** | **`0` Errors · `0` Warnings · `0` Unconnected Items** |

</td>
<td width="48%" valign="top">

### Netclass Geometry Rules
| Netclass | Trace Width | Clearance | Purpose |
|:---|:---:|:---:|:---|
| `Default` | `0.20 mm` | `0.15 mm` | General MCU GPIO & control signals |
| `POWER_5V` | `1.00 mm` | `0.15 mm` | `+5V` & `+5V_SWITCHED` logic/driver supply |
| `POWER_HV` | `0.80 mm` | `0.20 mm` | `+24V` primary DC input bus |
| `RS485_DIFF` | `0.25 mm` | `0.18 mm` | RS-485 differential transmit/receive pairs |

</td>
</tr>
</table>

---

## 2-Layer Copper & Silkscreen Layout (Vector Plots)

<table>
  <tr>
    <th width="50%">Front Copper + Silkscreen (<code>F.Cu</code> + <code>F.SilkS</code>)</th>
    <th width="50%">Back Copper + Silkscreen (<code>B.Cu</code> + <code>B.SilkS</code>)</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/pcb_front_copper.svg" alt="Front Copper and Silkscreen SVG"></td>
    <td align="center"><img src="docs/images/pcb_back_copper.svg" alt="Back Copper and Silkscreen SVG"></td>
  </tr>
</table>

---

## Repository Structure & Opening in KiCad

```text
TRAFFIC_CONTROL_BOARD/
├── README.md
├── docs/
│   ├── images/                         # 3D studio renders, callout map, SVG plots & preview GIF
│   └── media/
│       └── pcb_assembly_1080p_hq.mp4   # Full HD 1080p 24fps 3D pick-and-place & routing animation
├── FOOTPRINT_091626/
│   └── FOOTPRINT/                      # Custom KiCad footprint library (*.kicad_mod)
├── THROUGH_HOLE_SLAVE_091626/
│   ├── THROUGH_HOLE_SLAVE.kicad_pro    # KiCad 10 project settings & netclasses
│   ├── THROUGH_HOLE_SLAVE.kicad_pcb    # Final 2-layer routed PCB layout
│   ├── THROUGH_HOLE_SLAVE.kicad_sch    # Root hierarchical schematic + 9 sub-sheets
│   ├── fp-lib-table                    # Relative footprint paths (${KIPRJMOD}/../FOOTPRINT_091626/FOOTPRINT)
│   ├── sym-lib-table                   # Project symbol table (deva_lib.kicad_sym)
│   └── deva_lib.pretty/                # Project footprints (mikroBUS, QFP-52, etc.)
├── THROUGH_HOLE_SLAVE.pdf              # Schematic PDF export
├── THROUGH_HOLE_SLAVE.csv              # Bill of Materials (BOM)
└── THROUGH_HOLE_SLAVE_091626.net       # KiCad netlist
```

### Quick Start
1. Clone this repository keeping `THROUGH_HOLE_SLAVE_091626/` and `FOOTPRINT_091626/` side-by-side (`fp-lib-table` uses `${KIPRJMOD}/../FOOTPRINT_091626/FOOTPRINT` so no absolute path edits are needed).
2. Open `THROUGH_HOLE_SLAVE_091626/THROUGH_HOLE_SLAVE.kicad_pro` in **KiCad 10**.
3. Run **Inspect → Design Rules Checker** (with *Refill all zones before performing DRC* enabled) to confirm **0 Violations / 0 Unconnected items**.
