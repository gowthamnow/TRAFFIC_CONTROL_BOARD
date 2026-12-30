# THROUGH_HOLE_SLAVE — Version 2 (`METHOD - 2`) Design Review, Verification & Lessons Learned

**Project:** `SLAVE_MODULE_LARGE_PCB` (`THROUGH_HOLE_SLAVE`)  
**Revision:** `0V2` (`METHOD - 2` — 64-LQFP MCU + Dual 16-bit I²C IO Expanders)  
**Final Schematic PDF:** `THROUGH_HOLE_SLAVE_REV02_FINAL.pdf` (9 pages, A4)  
**Date:** 2026-12-30  

---

## 1. Mistakes Made Across Iterations & Lessons Learned (Checklist for Future Designs)

Every mistake encountered during the `0V1` → `0V2` iterations is documented below so it is **never repeated** on future revisions or new boards:

1. **Always check the original sheets BEFORE creating new circuitry.**
   - *Mistake:* Built a full 20-channel `READBACK_DIVIDERS` sheet (`39 kΩ / 10 kΩ`) before noticing that `POLE_IF.kicad_sch` (Page 5) and `POLE_IF_2.kicad_sch` (Page 6) **already** had `47 kΩ / 10 kΩ + 100 nF` dividers (`24 V × 10 / 57 = 4.21 V`) outputting `MCU_POLE_*_RB_1..2`.
   - *Rule:* Audit all existing child sheets first (`list_schematic_components` + `list_schematic_labels`) before adding new sheets or passive networks.

2. **Never break or redesign the Root Sheet (`THROUGH_HOLE_SLAVE.kicad_sch`) structure without explicit approval.**
   - *Mistake:* Initially replaced the original root sheet layout with a custom block diagram, and worked in a separate draft folder (`SLAVE_METHOD2_REV02`).
   - *Rule:* Always work inside the active project directory and preserve the original root sheet's visual layout, title block, and hierarchical sheet structure.

3. **Match exact KiCad label scope AND connector shape (`hierarchical_label` vs `global_label` vs `label`).**
   - *Mistake 1:* Used `global_label` (boxed ports) on `MCU_64PIN.kicad_sch` and `IO_EXPANDERS.kicad_sch` while `POLE_IF.kicad_sch` / `POLE_IF_2.kicad_sch` used `hierarchical_label` (pentagon connectors). In KiCad, `global_label` and `hierarchical_label` do **not** connect across sheets.
   - *Mistake 2:* After converting `(global_label ...)` to `(hierarchical_label ...)`, omitted `(shape input|output|bidirectional|passive)`, causing all pentagons to point the same way.
   - *Rule:* Match the existing project's label type (`hierarchical_label`) and explicitly set `(shape input|output|bidirectional|passive)` on every single label.

4. **Match existing net naming conventions verbatim.**
   - *Mistake:* Named readback nets `POLE_RED_RB_1` instead of `MCU_POLE_RED_RB_1`, disconnecting them from `POLE_IF` / `POLE_IF_2` (`MCU_POLE_*_RB_1..2`).
   - *Rule:* Always grep/list existing net names in connected sheets before naming new nets.

5. **Always use real KiCad `power:GND` and `power:+5V` symbols — never text/global labels for power.**
   - *Mistake:* Used `batch_connect` with `"GND"` and `"+5V"`, which placed boxed global labels instead of KiCad power symbols, and initially left `#PWR` references visible.
   - *Rule:* Always place `power:GND`, `power:+5V`, `power:+24V` symbols and set `(hide yes)` on `#PWR*` Reference properties.

6. **Verify readback tap points from system physics, not assumptions.**
   - *Mistake:* Initially wired readbacks from the MCU side instead of the `ULQ2803A` 24 V lamp output side.
   - *Rule:* Lamp fault/state readbacks must always sense the **output** of the driver (`ULQ2803A` / `POLE_*`) through the voltage divider, never the MCU input pin.

7. **Carry over ALL peripheral subcircuits when replacing a sheet (`SW1`, `SW3`, etc.).**
   - *Mistake:* Moved `MCU_POLE_COFIG1..4` and `MCU_DIP_SW1..2` from `MCU` to `U11` on `IO_EXPANDERS.kicad_sch`, but forgot to copy `SW1` (`A6D-4100`), `SW3` (`A6D-2100`), and their pull-up/RC debounce components onto `IO_EXPANDERS.kicad_sch`.
   - *Rule:* When retiring or replacing a sheet (`MCU.kicad_sch` → `MCU_64PIN.kicad_sch`), inventory every component on the old sheet and verify each one is either migrated or intentionally removed.

8. **Verify MCP tool schemas and component coordinates immediately after placement.**
   - *Mistake:* Passed `x`/`y` to `batch_add_components`, which placed all 25 components at `(0, 0)`, and moving them with `move_schematic_component` stretched diagonal wires across `(0, 0)`.
   - *Rule:* Always check `.json` schema files or immediately inspect pin locations / generated `.kicad_sch` lines after batch placement.

9. **Split wires at T-junctions when a pin lands mid-segment, and ALWAYS run `run_erc` + visually inspect the exported PDF.**
   - *Mistake 1:* Connected `#PWR079` (`GND` at `(182.88, 128.27)`) onto the middle of an unsplit wire `(182.88, 127) → (182.88, 129.54)`, leaving `U11` `A2/A1` unconnected until `run_erc` caught it.
   - *Mistake 2:* Rotated components (`Device:R` at `90°`, `Device:C` at `90°`) had Reference/Value text overlapping wires or neighboring text until visually inspected in the PDF.
   - *Rule:* Run `run_erc` after every schematic edit, fix all real pin/unconnected errors, and visually inspect every modified page in the exported PDF at high resolution before delivering.

10. **Clean up unused files/artifacts or use distinct versioned PDF filenames.**
    - *Mistake:* Re-used the same PDF filename while iterating, causing mobile/desktop viewers to display cached older pages.
    - *Rule:* Use clear, updated output filenames when delivering a major revision (`THROUGH_HOLE_SLAVE_REV02_FINAL.pdf`).

---

## 2. Architecture Comparison: Version 1 (No IO Expander) vs Version 2 (`METHOD - 2` with IO Expanders)

| Feature | Version 1 (`0V1` — `MCU.kicad_sch`) | Version 2 (`0V2` — `MCU_64PIN` + `IO_EXPANDERS`) |
| --- | --- | --- |
| **Microcontroller** | `R7F100GJN3CFA#BA0` (52-LQFP) | **`R7F100GLF2DFA#HA0` (64-LQFP, Renesas RL78/G23)** |
| **IO Expanders** | None | **2× `TCA9555PWR` (16-bit I²C): `U10` (`0x20`), `U11` (`0x21`)** |
| **I²C Buses** | Shared single I²C (`MIKROBUS`) | **Dedicated `IICA0` (`EXP_SCL`/`EXP_SDA` on pins 17–18) for IO Expanders + separate `IICA1` (`MIKROBUS_SCL`/`MIKROBUS_SDA` on pins 19–20)** |
| **Lamp Outputs (`ULQ2803A` IN)** | 8 channels (Poles 1 & 2: `MCU_POLE_*_1..2`) | **20 channels (Poles 1–5: `MCU_POLE_*_1..5`) directly from MCU** |
| **Lamp Readbacks (`RB`)** | Connected directly to MCU pins (8 channels, Poles 1–2) | **Removed from MCU; routed from `POLE_IF`/`POLE_IF_2` (`47k/10k + 100nF`, `4.21 V`) directly to `U10` (`P00..P17` for Poles 1–4) & `U11` (`P00..P03` for Pole 5)** |
| **DIP Switches (`SW1`, `SW3`)** | On `MCU.kicad_sch` → connected to MCU GPIOs | **On `IO_EXPANDERS.kicad_sch` (Page 9) → connected to `U11` (`P04..P07` = `MCU_POLE_COFIG1..4`, `P10..P11` = `MCU_DIP_SW1..2`)** |
| **Expander Interrupts** | N/A | **`EXP1_INTn` → MCU `P31/INTP4` (pin 21), `EXP2_INTn` → MCU `P137/INTP0` (pin 9)** |
| **Spare Headers & GPIOs** | `J20`, `J21` (`XG8T-0231` + `10 Ω` series R) | **`J20`, `J21` (`P42/P41`, `P140/P141` + `R25–R28` `10 Ω`) + 6 free MCU GPIOs (`P130`, `P04..P00`, pins 57–62 `NC`) + 6 free `U11` pins (`P12..P17`, pins 15–20 `NC`)** |
| **Clock (`XTAL1`/`XTAL2`) & LEDs (`D3`/`D4`)** | Present on `MCU.kicad_sch` | *Note:* `MCU_64PIN.kicad_sch` currently exposes `X1_IN`, `X1_OUT`, `XT1`, `XT2`, `MCU_GPIO_LED1`, `MCU_GPIO_LED2` as `hierarchical_label`s; if not placed on another sheet, `XTAL1`/`XTAL2` and `Q1`/`Q2`/`D3`/`D4` should be copied onto `MCU_64PIN.kicad_sch` before PCB layout. |

---

## 3. MCU (`R7F100GLF2DFA#HA0`) & IO Expander (`TCA9555PWR`) Pin & Direction Verification

- **Custom Symbol Verified:** `deva_lib_custom_mcu.kicad_sym` (`R7F100GLF2DFA_CLEAN:R7F100GLF2DFA#HA0`, footprint `R7F100GLF2DFA#HA0:QFP65P1400X1400X160-64N`) matches all 64 pins (`1..64`) of the official CAD file `R7F100GLF2DFA#HA0.kicad_sym`.
- **Power & Reset (IC2):**
  - `VDD` (15), `EVDD0` (16) → `+5V` + `C16` (`100 nF`) + `C17` (`10 µF`)
  - `VSS` (13), `EVSS0` (14) → `GND`
  - `REGC` (12) → `C14` (`470 nF`) to `GND`
  - `~RESET` (6) → `RESETn` (`input`), `P40/TOOL0` (5) → `TOOL0` (`bidirectional`)
- **Serial & Bus Interfaces (IC2):**
  - **IO Expanders (`IICA0`):** `P60/SCLA0` (17, `output`), `P61/SDAA0` (18, `bidirectional`), `P31/INTP4` (21, `input`), `P137/INTP0` (9, `input`)
  - **MIKROBUS (`IICA1` + `CSI01` + `UARTA0` + GPIO):** `P62/SCLA1` (19), `P63/SDAA1` (20), `P75/SCK01` (24), `P74/SI01` (25), `P73/SO01` (26), `P70/CS` (29), `P72/TXDA0` (27), `P71/RXDA0` (28), `P77/INTP11` (22), `P76/INTP10` (23), `P120/ANI19` (1), `P43/RST` (2)
  - **RS-485 (`UART0` + `DE`):** `P12/TXD0` (44, `output`), `P11/RXD0` (45, `input`), `P10/DE` (46, `output`)
  - **Debug (`UART2`):** `P13/TXD2` (43, `output`), `P14/RXD2` (42, `input`)
- **IO Expanders (`IO_EXPANDERS.kicad_sch`):**
  - **`U10` (`0x20`):** `A2=A1=A0=GND` (pins 3, 2, 21 wired to `GND`, ERC-verified), `P00..P07` = Pole 1–2 Readbacks, `P10..P17` = Pole 3–4 Readbacks (`input`), `VCC` (24) = `+5V` + `C101` (`100 nF`), `GND` (12) = `GND`, `INT` (1) = `EXP1_INTn` (`output` + `R103` `10 kΩ` pull-up).
  - **`U11` (`0x21`):** `A2=A1=GND` (pins 3, 2 wired to `GND`), `A0=+5V` (pin 21), `P00..P03` = Pole 5 Readbacks (`input`), `P04..P07` = `MCU_POLE_COFIG1..4` (`input` from `SW1`), `P10..P11` = `MCU_DIP_SW1..2` (`input` from `SW3`), `P12..P17` = `NC` (6× `no_connect`), `INT` (1) = `EXP2_INTn` (`output` + `R104` `10 kΩ` pull-up).
  - **I²C Pull-ups:** `R101`, `R102` (`4.7 kΩ` to `+5V` on `EXP_SCL`, `EXP_SDA`).
