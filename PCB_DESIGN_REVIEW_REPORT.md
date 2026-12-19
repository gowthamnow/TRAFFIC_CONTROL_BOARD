# PCB Design Review Report — `THROUGH_HOLE_SLAVE`

> **Read-Only Audit.** No schematic, PCB, symbol, footprint, zone, netclass, or BOM files were modified. Local report only (not committed or pushed).

---

## 1. Document Control

| Field | Value |
|:---|:---|
| **Project / Board** | Traffic Control Slave Board (`THROUGH_HOLE_SLAVE_091626`) |
| **Repo / Branch / Commit** | `TRAFFIC_CONTROL_BOARD` · `main` · **`71102ad`** |
| **Working Tree** | Clean except unstaged UI file `THROUGH_HOLE_SLAVE_091626/THROUGH_HOLE_SLAVE.kicad_prl` |
| **KiCad Version** | `10.0.3` (CLI & Python `pcbnew` verified) |
| **PCB Dimensions** | `172.33 × 87.59 mm` · 2 copper layers · `1.600 mm` nominal thickness in `.kicad_pcb` (`1.575 mm` PCB Power buildup confirmed via user screenshot) |
| **Counts** | `175` footprints · `1,343` track/arc segments · `623` vias (`~484` GND) · `11` copper zones · `0` fiducials · `4` mount holes (`H1–H4`) |
| **Review Date** | `2026-12-20` |
| **Review Scope** | Native `.kicad_pro`, `.kicad_pcb`, `.kicad_dru`, `.kicad_sch` (ERC), both BOM CSVs, PCB Power stackup image, datasheets (`THVD1552`, `SA15CA`, `LM2574`, `ABL-16.000MHZ-B2`, `mikroBUS`) |

---

## 2. Executive Summary

- **Overall Gate:** **`NOT READY`**
- **Finding Counts:** **6 Critical** · **8 Major** · **3 Minor** · **2 Informational**
- **Top 5 Blockers:**
  1. **`PWR-001` (Critical):** `C5–C7` (`100 µF` buck output caps) use `C_0805_2012Metric` footprints while BOM calls out `ESH107M100AH4AA` (radial electrolytic). Cannot assemble; MLCC ESR risks `LM2574` instability.
  2. **`MCU-001` (Critical):** `XTAL1` (`16 MHz`) and `XTAL2` (`32.768 kHz`) load caps are **swapped/cross-routed** (`13–14 mm` away), and `C19`/`C21` (`47 pF`) are oversized for `ABL-16.000MHZ-B2` (`C_L = 18 pF` → needs `27–30 pF`).
  3. **`EMC-001` (Critical):** `LM2574` 52 kHz SW node `Net-(U1-OUT)` is poured as **`90.0 mm²` on both `F.Cu` and `B.Cu` with 38 vias**, cutting the `B.Cu` GND plane and radiating EMI.
  4. **`BUS-001` (Critical):** `MIKROBUS1` Pin 7 (`3.3 V`) is **NC / unconnected** (no `3.3 V` regulator on board), and all 12 I/O pins run directly at **`5 V` logic** with no level shifting — incompatible with 3.3 V Click boards.
  5. **`PRO-001` / `PWR-002` (Critical):** Series-stacked bidirectional `SA15CA` TVS pairs clamp at **`~±48.8 V`** (> `THVD1552` `±18 V` abs max); `D1` (`SMA6J26CA`, `42.1 V`) exceeds standard `LM2574` `40 V` max rec. with **no input fuse**.

---

## 3. Scope, Evidence & Limitations

- **Evidence types used:** (1) Datasheet/spec (`THVD1552`, `SA15CA`, `LM2574`, `ABL-16.000MHZ-B2`, `mikroBUS`), (2) Direct KiCad 10 native file inspection (`pcbnew` + `kicad-cli`), (3) Analytical/Kirschning–Jansen (1984) & Onderdonk `I²t` math, (4) Pure-NumPy 1D FDTD & 2D DC finite-difference scripts (`SIMULATION_REPORT.md`).
- **Limitations:** No vendor IBIS (`THVD1552`), no nonlinear GDT/TBU SPICE models, no 3D EM field solver, no physical bench/EMC measurements. `kicad-cli pcb drc` hung in KiCad `10.0.3` and was cancelled (must be run in KiCad 10 GUI). Full hierarchical `.kicad_sch` symbol-vs-datasheet visual pin audit is marked *Needs verification* for non-flagged sheets.

---

## 4. Architecture As Found

- **Power (`Power.kicad_sch`):** `24 V` DC input (`J1` `PJ-102AH`) → `D1` (`SMA6J26CA` TVS) → `D5` (series diode, value `"D"`) → `J2` jumper → `U1` (`LM2574-5.0YN`, 52 kHz buck) + `CR1` (`11DQ05`) + `L1` (`SRR1280-331K`, `330 µH`) + `C5–C7` (`100 µF`) → `+5V_SWITCHED` → `J3` jumper → `+5V`. **No `3.3 V` rail exists.**
- **MCU (`MCU.kicad_sch`):** Renesas `R7F100GJN3CFA#BA0` (`IC2`, 52-pin LFQFP, `VDD = +5V`), `XTAL1` (`16 MHz`), `XTAL2` (`32.768 kHz`), `SW2` reset, `SW1`/`SW3` DIP switches, `J10`/`J11`/`J13`/`J15`/`J20`/`J21` headers.
- **RS-485 (`RS485_IF.kicad_sch`):** Full-duplex `THVD1552DGSR.A` (`U2`, `+5V`) → `R49–R52` (`22 Ω` DIN0411) → `CR7/9–15` (`SA15CA`, 2 in series per line) → `R5–R8` (`10 Ω` `0805`) → `F1–F4` (`TBU-CA065-200-WH`) → `GDT1`/`GDT2` (`2036-15-BLF`) → `J6`/`J7` (`1935190`). Termination: `R9`/`R10` (`120 Ω`) via `J4`/`J5` on the **transceiver side**.
- **Pole Drivers (`POLE_IF`, `POLE_IF_2`):** Dual `ULQ2803A` (`U3`, `U5`), 2 paralleled channels per lamp (`RED`, `AMBER`, `GREEN1`, `GREEN2`) to `J12`/`J19` (`1935242`, `+24V` common), with `10 kΩ` pull-ups to `+24V` and `47 kΩ / 10 kΩ` readback dividers to `IC2`.
- **Debug / `VISON` (`OTHER_PER_IF`, `VISON`):** `J14` (`TSW-107-14-T-D`), `J17` (`SFH11-PBPC-D05-RA-BK`, nets named `RS232_DEBUG_*`), `U4` (`SN74LVC1G126DCKR`), `D2–D4` LEDs.
- **Expansion (`MIKROBUS`):** Standard 16-pin `MIKROBUS1` host socket (no Wi-SUN/XBee module fitted).

---

## 5. Critical Findings
*(See full table IDs `PWR-001`, `MCU-001`, `EMC-001`, `BUS-001`, `PRO-001`, `PWR-002` in consolidated table below.)*

## 6. Major Findings
*(See `PRO-002`, `RS4-001`, `SCH-001`, `SCH-002`, `PWR-003`, `EMC-002`, `PWR-004`, `DFM-001` below.)*

## 7. Minor Findings
*(See `MFG-001`, `MCU-002`, `RS4-002` below.)*

## 8. Informational Observations
*(See `DOC-001`, `INF-001` below.)*

### Consolidated Findings Table

| ID | Severity | Status | Location / Ref / Net | Observation & Evidence | Risk / Impact | Recommended Action | Verification Required |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **PWR-001** | **Critical** | Open | `C5`, `C6`, `C7` (`/Power/+5V_SWITCHED`) | `100 µF` bulk caps use `C_0805_2012Metric` footprints; BOM specifies `ESH107M100AH4AA` (100 V radial electrolytic). | Unassemblable; `0805` MLCC ESR (~5 mΩ) risks `LM2574` loop instability + severe DC-bias loss. | Replace footprints with radial electrolytic matching `ESH107M100AH4AA` (`0.1–3 Ω` ESR). | Footprint check + bench load-step ripple |
| **MCU-001** | **Critical** | Open | `XTAL1`, `XTAL2`, `C19–C22` | `C19` (`47 pF`) on `XTAL1` (`y=78.2`) placed at `y=90.8` (`13.4 mm` away); `C22` (`4 pF`) on `XTAL2` (`y=90.5`) placed at `y=77.3` (`13.9 mm` away). `ABL-16.000MHZ-B2` has `C_L=18 pF`. | Excessive stray L/C, cross-coupling between 16 MHz & 32.768 kHz, frequency pull/startup failure. | Swap `C19`/`C22` placement (`<3 mm` from crystals); change `C19`/`C21` to `27–30 pF`. | Oscilloscope startup/freq check |
| **EMC-001** | **Critical** | Open | `Net-(U1-OUT)` (also `U1-VIN`, `+5V_SWITCHED`) | 52 kHz SW node poured **`90.0 mm²` on both `F.Cu` and `B.Cu`** with `38` vias (`U1-VIN`: `19` vias; `+5V_SWITCHED`: `33` vias). | Large capacitive EMI radiator + major void in `B.Cu` GND plane. | Confine `Net-(U1-OUT)` to minimal `F.Cu` polygon only; restore solid `B.Cu` GND beneath. | Zone refill + pre-compliance scan |
| **BUS-001** | **Critical** | Open | `MIKROBUS1` Pin 7 (`3.3V`) & I/O Pins 1–6, 11–16 | Pin 7 is `unconnected`; **no `3.3 V` regulator** exists on PCB. All 12 I/O pins + `R70/R71` (`4.7 kΩ`) + `R67` (`10 kΩ`) run at **`+5V`**. | 3.3 V Click boards will not power on or will be damaged by 5 V logic. | Add `3.3 V` rail & direction-appropriate level translators, **or** label socket strictly `5V-ONLY CUSTOM`. | Schematic review + rail/IO check |
| **PRO-001** | **Critical** | Open | `CR7+CR10`, `CR11+CR12`, `CR13+CR15`, `CR9+CR14` | Two **bidirectional `SA15CA`** (`V_C=24.4 V` each) stacked in series → **`~±48.8 V` clamp** vs `THVD1552` abs max **`±18 V`**. | Excessive transient voltage at `U2` bus pins during surge. | Replace each pair with low-clamp TVS (e.g., `SMBJ12CA`/`SM712`) coordinated with `R49–R52`. | Surge bench test + datasheet check |
| **PWR-002** | **Critical** | Open | `J1`, `D1` (`SMA6J26CA`), `D5`, `U1` (`LM2574-5.0YN`) | `D1` clamps at **`42.1 V`** > standard `LM2574` recommended max **`40.0 V`**. **No fuse/PTC** upstream of `D1`. `D5` value is generic `"D"`. | Overvoltage surge stresses `U1`; sustained fault shorts `J1` through `D1` with no cutoff. | Add input fuse/PTC ahead of `D1`; upgrade to `LM2574HV-5.0YN` (`60 V`) & specify `D5` MPN. | Datasheet rating + fault test |
| **PRO-002** | **Major** | Open | `R5–R8` (`10 Ω`, `0805`), `GDT1`/`GDT2` pin 3 | Surge traces already widened to `0.80 mm` (`32` segs), **but** `R5–R8` remain `0805` (`22.5 W` inst. @ 15 V vs `0.125 W` rated), and `GDT1/2` dump straight into logic `GND`. | `R5–R8` can open under surge; `100 A` surge causes `~3 V` MCU ground bounce. | Upgrade `R5–R8` to pulse-rated MELF/DIN0411; separate GDT earth/chassis return. | IEC 61000-4-5 surge test |
| **RS4-001** | **Major** | Open | `R9`, `R10`, `J4`, `J5` | `120 Ω` terminators sit behind `2×22 Ω + 2×10 Ω + TBU (~2×10 Ω)` → **`R_term_eff ≈ 204 Ω`** (`Γ=+0.259`, **41.2% loss**). | Reflections & excessive attenuation on long bus cables. | Move `120 Ω` termination + jumpers to cable side (ahead of protection resistors/TBU). | Scope eye/overshoot on cable |
| **SCH-001** | **Major** | Open | `J17` (`RS232_DEBUG_*`), `U4` (`SN74LVC1G126DCKR`) | Nets named `RS232_DEBUG_*` connect directly to `5 V` TTL logic (`IC2`/`U4`) — **no RS-232 transceiver** present. | Plugging true ±12 V RS-232 into `J17` destroys `IC2` and `U4`. | Rename silkscreen/nets to `UART_5V_DEBUG` or add an RS-232 transceiver (e.g. `MAX3232`). | Schematic + silkscreen check |
| **SCH-002** | **Major** | Needs verification | `U3`/`U5` readback dividers (`R37–40`/`R61–64`, `R33–36`/`R55–60`) | With `10 kΩ` pull-up to `+24V`, `47 kΩ` series, `10 kΩ` bottom: open-collector high = `24×10/67 = 3.58 V` (`3.13 V` at `21 V`). | Marginal vs `5 V` RL78/G23 `V_IH(min)` (`0.8×VDD = 4.0 V`) if not pulled up strongly by lamp. | Confirm actual pole load; adjust divider ratio (or add clamp + lower series R) for `≥4.2 V` @ `21 V`. | Bench voltage check w/ load |
| **PWR-003** | **Major** | Open | `U3`, `U5` (`ULQ2803A` pin 10 `COM`) | No local `+24V`-to-`GND` decoupling capacitor near either `ULQ2803A`. | Inductive/inrush pole switching transients couple onto `+24V` rail. | Add `100 nF` + `10–47 µF` (`≥50 V`) beside each `U3`/`U5` pin 10. | Scope `+24V` transient check |
| **EMC-002** | **Major** | Open | `B.Cu` `GND` plane (`195` crossings, `19.4%` cut) | Longest `B.Cu` splitters: `+5V` (`289.7 mm`), `+24V` (`172.0 mm`), pole RB (`50–65 mm`), `SPI_CLK` (`40.5 mm`), `RESETn` (`38.0 mm`). | Return-current detours, crosstalk & radiated emissions. | Move long `B.Cu` runs to `F.Cu` where feasible; add stitching vias flanking remaining crossings. | Post-edit DRC + EMI scan |
| **PWR-004** | **Major** | Open | `+5V` (`B.Cu` `(109.4,77.3)→(109.4,51.2)`) | `26.1 mm` segment is **`0.50 mm`** wide, violating `POWER_5V = 1.00 mm` netclass. | Unnecessary voltage drop/heating on shared `5 V` rail (`MIKROBUS1` + MCU + RS-485). | Widen segment to `1.00 mm`. | KiCad DRC |
| **DFM-001** | **Major** | Open | Board-wide / Root BOM CSV | **`0` SMT fiducials** for `0.50 mm`/`0.65 mm` pitch parts (`U2`, `IC2`); **two mismatched BOMs** (root KiCad 6 `42` lines vs project folder `48` lines). | Assembly misalignment risk; ordering wrong/stale BOM. | Add 3 global fiducials (`1 mm` pad / `2 mm` mask); delete stale root BOM or regenerate from KiCad 10. | DFM check w/ assembler |
| **MFG-001** | **Minor** | Open | `F.SilkS` (`TX+ TX- GND RX- RX+`) | Added label overlaps `SA15CA`/`F4`/`GDT2` silkscreen (user noted they will clear it manually). | Reduced readability at assembly/debug. | Reposition clean pin labels beside `J6`/`J7`. | KiCad 3D viewer inspection |
| **MCU-002** | **Minor** | Open | `SW2.5` (empty net), `H1–H4` (no 3D model) | `SW2` pin 5 is unassigned; 4 mounting holes lack 3D models. | Harmless electrically; tidy up for clean release. | Mark `SW2.5` NC/GND per datasheet; attach hole models if desired. | KiCad DRC |
| **RS4-002** | **Minor** | Needs verification | `RS485_TRANS_RX_P/N` (`12.46 mm` skew) | Skew = `68.5 ps` (`0.34%` at 50 Mbps, `0.0008%` at 115.2 kbps). | Negligible at RS-485 rates. | No action needed unless moving to >100 Mbps. | Verified analytically |
| **DOC-001** | **Informational** | Open | `README.md` | Claims `0` DRC errors prior to closing `PWR-001`, `PWR-004`, etc. | Misleading release status. | Update `README.md` after open items close. | Doc review |
| **INF-001** | **Informational** | Open | `SIMULATION_REPORT.md` & `PCB_DESIGN_REVIEW_CHECKLIST.md` | Prior review artifacts already committed at `71102ad`. | Keep synced with this report until closed. | Remove temporary trackers once gate passes. | Git hygiene |

---

## 9. Detailed Schematic Review
- **Power (`Power.kicad_sch`):** `J1` → `D1` (`SMA6J26CA`, `42.1 V` clamp, no fuse) → `D5` (generic `"D"`) → `U1` (`LM2574-5.0YN`, `40 V` max rec.) → `C5–C7` (`0805` fp bug vs `ESH107M100AH4AA`). See `PWR-001`, `PWR-002`.
- **MCU (`MCU.kicad_sch`):** `IC2` (`R7F100GJN3CFA#BA0`, `VDD=+5V`, `REGC` cap present, `0` unconnected pins). `XTAL1`/`XTAL2` load caps swapped/oversized (`MCU-001`).
- **RS-485 (`RS485_IF.kicad_sch`):** `U2` (`THVD1552DGSR.A`), fail-safe integrated; `R49–R52` (`22 Ω` DIN0411), `R5–R8` (`10 Ω` `0805`!), series `SA15CA` (`±48.8 V` clamp!), `TBU-CA065-200-WH`, `GDT1/2` to logic `GND`. See `PRO-001`, `PRO-002`, `RS4-001`.
- **Outputs (`POLE_IF`, `POLE_IF_2`):** Dual `ULQ2803A` (`U3`/`U5`), 2 paralleled channels/lamp, `+24V` `COM` pin 10 lacks local cap (`PWR-003`), readback `3.58 V` open-collector high (`SCH-002`).
- **Debug/VISON (`OTHER_PER_IF`, `VISON`):** `J17` labeled `RS232_DEBUG_*` is `5 V` TTL UART (`SCH-001`); `U4` (`SN74LVC1G126DCKR`).

## 10. Detailed PCB Placement and Routing Review
- Functional blocks cleanly partitioned left-to-right: Power (`x < 115`) → Drivers/MCU (`115–190`) → RS-485/Surge (`190–246`).
- Critical placement issues: `C19`/`C22` swapped across `XTAL1`/`XTAL2` (`13–14 mm` away, `MCU-001`); `C5–C7` `0805` footprint mismatch (`PWR-001`).
- Power routing: `+5V` `B.Cu` segment `(109.4,77.3)→(109.4,51.2)` drops to `0.50 mm` (`PWR-004`).

## 11. Two-Layer Ground-Plane and Return-Current Review
- `B.Cu` GND zone (`12,622 mm²`) has **`195` `F.Cu`-over-`B.Cu` crossings** across `173` net pairs; **`19.4%`** of 2 mm cells intersected (`EMC-002`).
- Worst `B.Cu` splitters: `+5V` (`289.7 mm`), `+24V` (`172.0 mm`), pole RB (`50–65 mm`), `SPI_CLK` (`40.5 mm`), `RESETn` (`38.0 mm`), `RS485_CON_TX_N` (`32.6 mm`).
- **2D DC IR-drop (2.5 A):** peak `B.Cu`-only drop = **`2.31 mV`** (acceptable DC), but **`100 A` GDT surge** across `~30 mΩ` causes **`~3.0 V` bounce** across `IC2` (`PRO-002`).

## 12. RS-485 and Impedance Review (PCB Power `Core-1.50` / `1.575 mm`)
- Current commit `71102ad` uses **`w = 0.30 mm`, `s = 0.20 mm`** (`0.50 mm` pitch, `0` vias on all 4 pairs), `Net-(CR*/F*)` widened to **`0.80 mm` (`32` segs) / `0.60 mm` (`1` seg)**.
- **Kirschning–Jansen (1984)** (`h = 1.50 mm`, `ε_r = 4.3`): `127.5 Ω` bare / `~123.7 Ω` w/mask @ `18 µm`; **`125.6 Ω` bare / `~121.8 Ω` w/mask @ `35 µm` finished Cu** (*Needs manufacturer confirmation*).
- `TRANS_TX_P/N` fan out 15.8 mm apart (single-ended); `CON_TX_P/N` sit on opposite layers (`F.Cu`/`B.Cu`). Length matching is **not required** (`68.5 ps` max skew). Full table in [`SIMULATION_REPORT.md`](SIMULATION_REPORT.md).

## 13. `MIKROBUS1` 16-Pin Compliance and Voltage-Compatibility Table

**Footprint:** `deva_lib:mikroBUS - Large` @ `(192.08, 99.99)`, rot `180°`. **MCU rail:** `+5V`.

| Pin | Standard | Actual Net | Connected To | Domain | Dir | Passives | Compliant? / Action |
|---:|:---|:---|:---|:---:|:---:|:---|:---|
| 1 | `AN` | `/MCU/MIKROBUS_AN` | `IC2.40` | `5 V` | In | None | 5 V only — unsafe for 3.3 V Clicks (`BUS-001`) |
| 2 | `RST` | `/MCU/MIKROBUS_RST` | `IC2.22`, `C40.1` | `5 V` | Out | `C40` `100 nF` to GND | Check Click RST edge/cap loading; 5 V logic |
| 3 | `CS` | `/MCU/SPI_SEL` | `IC2.23`, `R67.2` | `5 V` | Out | `R67` `10 kΩ` → `+5V` | Needs level shift for 3.3 V SPI Click |
| 4 | `SCK` | `/MCU/SPI_CLK` | `IC2.26` | `5 V` | Out | None | Needs level shift for 3.3 V SPI Click |
| 5 | `MISO` | `/MCU/SPI_MISO` | `IC2.25` | `5 V` | In | None | Check `V_IH` if Click outputs 3.3 V |
| 6 | `MOSI` | `/MCU/SPI_MOSI` | `IC2.24` | `5 V` | Out | None | Needs level shift for 3.3 V SPI Click |
| 7 | **`+3.3V`** | **`unconnected`** | **None** | **N/A** | Pwr | None | **FAIL (`BUS-001`) — missing 3.3 V rail** |
| 8 | `GND` | `GND` | Ground plane | `0 V` | Pwr | — | OK |
| 9 | `GND` | `GND` | Ground plane | `0 V` | Pwr | — | OK |
| 10 | `+5V` | `+5V` | Buck `U1` (`0.5 A` shared) | `5 V` | Pwr | `C33` `100 nF` | Budget Click current vs `0.5 A` total max |
| 11 | `SDA` | `/MCU/MIKROBUS_SDA` | `IC2.17`, `R71.1` | `5 V` | Bidir | `R71` `4.7 kΩ` → `+5V` | Needs I²C shifter if 3.3 V Click |
| 12 | `SCL` | `/MCU/MIKROBUS_SCL` | `IC2.16`, `R70.1` | `5 V` | Bidir | `R70` `4.7 kΩ` → `+5V` | Needs I²C shifter if 3.3 V Click |
| 13 | `TX` | `Net-(MIKROBUS1-TX)` | `R68.1` → `/MCU/TXDx` (`IC2.34`) | `5 V` | Out | `22 Ω` series | Standard host mapping; **verify `IC2.34` mux** + 5 V level |
| 14 | `RX` | `Net-(MIKROBUS1-RX)` | `R69.1` → `/MCU/RXDx` (`IC2.33`) | `5 V` | In | `22 Ω` series | Standard host mapping; **verify `IC2.33` mux** + 5 V level |
| 15 | `INT` | `/MCU/SPI_ATTN` | `IC2.21` | `5 V` | In | None | Verify `V_IH` compatibility w/ 3.3 V Click |
| 16 | `PWM` | `/MCU/MIKROBUS_PWM` | `IC2.18` | `5 V` | Out | None | Verify timer mux & 5 V level |

### Future Wi-SUN / Click-Board Integration Considerations *(not current-board defects)*
Recheck when a specific module is chosen: **`3.3 V` supply current peak** (RF TX bursts often exceed `0.2–0.5 A`), **I/O logic levels**, **UART/SPI protocol & driver**, **antenna keepout/RF clearance**, **enclosure/mechanical height**, and **regional RF certification**.

## 14. Power Integrity and Thermal Review
- `LM2574-5.0YN` (`24 V → 5 V`, `52 kHz`, `L=330 µH`): `D = 0.224`, `ΔI_L = 248.6 mA p-p`, `f_LC = 506 Hz`, `64.1 mV p-p` ripple w/ `3×100 µF` electrolytic (`ESR ≈ 0.25 Ω`). Total `+5V` rail max = **`0.5 A`** (`2.5 W`), shared by `IC2`, `U2`, `U4`, LEDs, `J14`, and `MIKROBUS1`.
- Thermal estimates for `U1`, `U3`, `U5` depend on actual lamp load current & enclosure ambient (*Needs physical test / load spec*).

## 15. EMI/EMC Risk Review
- Top risks (no compliance claimed without formal testing): **`Net-(U1-OUT)` `B.Cu` pour** (`EMC-001` — radiated/conducted emissions), **shared `GDT1/2` logic `GND`** (`PRO-002` — surge ground bounce), **`B.Cu` splits under `SPI_CLK`/`RESETn`** (`EMC-002` — ESD/EFT/radiated coupling), **long unshielded `J12`/`J19` pole wiring** (`PWR-003`).

## 16. Simulation and Calculation Report
| Check | Tool / Version | Result |
|:---|:---|:---|
| **RS-485 `Z_diff`, FDTD SI, Surge `I²t`, Buck, 2D GND IR** | Python `3.11.5` + NumPy ([`SIMULATION_REPORT.md`](SIMULATION_REPORT.md)) | **Completed** — see `SIMULATION_REPORT.md` for formulas, corners & tables |
| **IBIS / SPICE / 3D EM** | — | **Not performed — model/input unavailable** (`THVD1552` IBIS, `GDT`/`TBU` SPICE) |

## 17. ERC / DRC Report
- **ERC (KiCad `10.0.3` CLI):** **0 errors**, **50 warnings** (`46 lib_symbol_issues`, `4 lib_symbol_mismatch`).
- **DRC (KiCad `10.0.3` CLI):** **Not completed** — CLI hung >90 s (with & without `--refill-zones`). **Run `Inspect → DRC` (zone refill enabled) in KiCad 10 GUI.**

## 18. DFM / DFA / DFT Review
- `172.33 × 87.59 mm`, 2L FR-4, min track `0.20 mm` (PCB Power 1 oz min `0.15 mm`), min drill `0.30 mm`.
- **Gaps:** `0` SMT fiducials (`DFM-001`), dual mismatched BOM CSVs (`DFM-001`), overlapping `TX+ TX- GND RX- RX+` silkscreen (`MFG-001`), `H1–H4` missing 3D models (`MCU-002`).

## 19. Safety and Fault-State Review
- During MCU reset/boot, `ULQ2803A` inputs are high-Z → pole outputs OFF. Confirm whether fail-safe **flashing amber** interlock is enforced externally by the junction cabinet.
- Single-point failures: unfused `+24V` / `D1` short (`PWR-002`), GDT surge into MCU `GND` (`PRO-002`). *No functional-safety certification claimed.*

## 20. Manufacturer Questions and Required Confirmations (PCB Power)
1. Confirm finished plated outer copper thickness for `Core-1.50 (0.018/0.018)` (`35 µm` vs `38 µm`), FR-4 `ε_r`, and soldermask thickness/`ε_r`.
2. Confirm solder-mask dam clearance around `0.50 mm` pitch `U2` (`MSOP-10`) and `0.65 mm` pitch `IC2` (`QFP-52`).
3. Confirm panelization/tooling-strip fiducial requirements for SMT assembly.

## 21. Correction Tracker

| ID | Proposed Correction | Designer Decision | Impl. Status | Verification Evidence | Closed By/Date |
|:---|:---|:---|:---|:---|:---|
| `PWR-001` | Fix `C5–C7` footprints to `ESH107M100AH4AA` radial electrolytic | Pending designer review | Open | — | — |
| `MCU-001` | Swap `C19`/`C22` beside crystals; set `C19`/`C21` = `27–30 pF` | Pending designer review | Open | — | — |
| `EMC-001` | Remove `B.Cu` pour on `Net-(U1-OUT)` / minimize `F.Cu` SW node | Pending designer review | Open | — | — |
| `BUS-001` | Add `3.3 V` rail + level shifters **or** mark `MIKROBUS1` 5 V-only | Pending designer review | Open | — | — |
| `PRO-001` | Replace series `SA15CA` pairs with low-clamp TVS | Pending designer review | Open | — | — |
| `PWR-002` | Add `+24V` fuse/PTC + `LM2574HV-5.0YN` + exact `D5` MPN | Pending designer review | Open | — | — |
| `PRO-002` | Upgrade `R5–R8` to pulse-rated; isolate GDT surge return | Pending designer review | Open | — | — |
| `RS4-001` | Move `R9`/`R10` (`120 Ω`) + jumpers to cable side | Pending designer review | Open | — | — |
| `SCH-001` | Relabel `J17` to `UART_5V_DEBUG` or add RS-232 transceiver | Pending designer review | Open | — | — |
| `SCH-002` | Verify/adjust pole readback divider for `≥4.0 V` `V_IH` | Pending designer review | Open | — | — |
| `PWR-003` | Add `+24V` decoupling on `U3`/`U5` pin 10 | Pending designer review | Open | — | — |
| `EMC-002` | Reduce long `B.Cu` power/clock cuts & stitch crossings | Pending designer review | Open | — | — |
| `PWR-004` | Widen `+5V` `B.Cu` segment (`0.50 → 1.00 mm`) | Pending designer review | Open | — | — |
| `DFM-001` | Add 3 SMT fiducials; remove stale root BOM CSV | Pending designer review | Open | — | — |
| `MFG-001` | Clean overlapping `TX+ TX- GND RX- RX+` silkscreen | Pending designer review | Open | — | — |

## 22. Validation and Test Plan
1. Run **KiCad 10 GUI DRC** (refill zones) and clear all errors/warnings.
2. **Prototype bring-up:** `+24V` current-limited power-on, `+5V` ripple under `0–0.5 A` step load, `U3`/`U5` thermal soak at max lamp load, `XTAL1`/`XTAL2` startup & frequency, pole readback voltage @ `21 V / 24 V / 28 V`, RS-485 bus eye/overshoot over representative cable.
3. **Robustness:** ESD (`IEC 61000-4-2`), EFT (`-4-4`), surge (`-4-5`) pre-compliance tests before field deployment.

## 23. Final Manufacturing-Readiness Gate

**Decision: `NOT READY`** — 6 Critical and 8 Major issues remain open, and full KiCad 10 GUI DRC with zone refill must be executed and archived before generating fabrication Gerbers.
