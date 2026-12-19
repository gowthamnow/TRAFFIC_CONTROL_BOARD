# Hardware Simulation Report — `THROUGH_HOLE_SLAVE`

**Board:** Traffic Control Slave Board (`THROUGH_HOLE_SLAVE_091626`)  
**Manufacturer Stackup:** PCB Power (India) — 2-layer FR-4, `Core-1.50 (0.018/0.018)`, Total thickness **`1.575 mm`** (`h = 1.50 mm`, base Cu `18 µm`, finished plated Cu `≈ 35–37.5 µm`, `ε_r ≈ 4.3`, range `4.2–4.6`)  
**Method:** Pure-NumPy analytical & numerical physics simulations run against the actual KiCad 10 PCB geometry (no vendor IBIS or nonlinear GDT/TBU SPICE models).  
**Related Tracker:** [`PCB_DESIGN_REVIEW_CHECKLIST.md`](PCB_DESIGN_REVIEW_CHECKLIST.md)

---

## Executive Summary

| Domain | Headline Finding | Status / Action |
|:---|:---|:---|
| **RS-485 Impedance** | `w = 0.30 mm, s = 0.20 mm` hits **`127.5 Ω` bare / `~123.7 Ω` w/mask @ 18 µm** and **`125.6 Ω` bare / `~121.8 Ω` w/mask @ 35 µm** (Kirschning–Jansen 1984). | **Applied on `main`** (`635f40f`) |
| **RS-485 Length Match** | Worst skew (`12.46 mm` on `TRANS_RX_P/N`) = **`68.5 ps`** (`0.0008%` of bit at 115.2 kbps; `0.34%` at 50 Mbps). | **Not required** |
| **RS-485 Termination** | `R9`/`R10` (`120 Ω`) sit behind `22 Ω + 10 Ω + TBU (~10 Ω)` → **`R_term_eff ≈ 204 Ω`**, causing **`41.2%` signal loss** (`Γ = +0.259`). | **Open (`M-01`)** — move to cable side |
| **IEC 61000-4-5 Surge** | Widening `Net-(CR*/F*)` from `0.20 mm` → **`0.80 mm`** raised 4 kV/12 Ω single-pulse `I²t` margin from **`1.8×` → `29.4×`**. | **Traces fixed**; upgrade `0805` `R5–R8` (`C-04`) & series `SA15CA` (`C-05`) |
| **`LM2574-5.0YN` Buck** | `D = 0.224`, `ΔI_L = 248.6 mA p-p`, `64.1 mV` ripple w/ `3×100 µF` electrolytic. **`D1` (`42.1 V`) > `40 V` max rec.** | **Open (`C-01`, `C-03`, `C-06`)** |
| **`B.Cu` GND Return** | `19.4%` of `B.Cu` 2 mm cells cut. DC GND drop is tiny (**`2.31 mV`** @ 2.5 A), but `100 A` GDT surge causes **`~3.0 V` bounce**. | **Open (`C-04`, `M-04`)** |

---

## 1. RS-485 Coupled Microstrip Impedance (Kirschning–Jansen 1984)

> Earlier simple formula `2·Z₀·(1 − 0.48·e^(−0.96·s/h))` overestimates `Z_diff` when `s/h` is small (`0.20 / 1.50 = 0.133`). All values below use the accurate **Kirschning–Jansen (1984)** coupled microstrip equations.

### Stackup: `h = 1.50 mm`, `t = 0.018 mm` (18 µm base), `ε_r = 4.3`

| Trace Width (`w`) | Edge Gap (`s`) | `Z₀` (SE) | Simple Approx *(ref)* | **KJ (1984) Bare** | **KJ (1984) w/ Soldermask (~−3%)** | Notes |
|---:|---:|---:|---:|---:|---:|:---|
| `0.25 mm` | `0.18 mm` | `133.4 Ω` | `152.6 Ω` | `130.0 Ω` | `126.1 Ω` | Original rule |
| `0.25 mm` | `0.20 mm` | `133.4 Ω` | `154.1 Ω` | `133.7 Ω` | `129.7 Ω` | Slightly high |
| **`0.30 mm`** | **`0.20 mm`** | **`127.2 Ω`** | `146.9 Ω` | **`127.5 Ω`** *(`125.6 Ω` @ 35 µm)* | **`123.7 Ω`** *(`121.8 Ω` @ 35 µm)* | **Applied on `main`** (matches `U2` `0.50 mm` pitch) |
| `0.35 mm` | `0.20 mm` | `121.9 Ω` | `140.8 Ω` | `122.4 Ω` | `118.7 Ω` | Closest to 120 Ω @ `s = 0.20 mm` |
| `0.50 mm` | `0.20 mm` | `109.5 Ω` | `126.5 Ω` | `111.3 Ω` | `108.0 Ω` | Replaced (too low) |
| `0.60 mm` | `0.35 mm` | `103.1 Ω` | `129.6 Ω` | `122.0 Ω` | `118.3 Ω` | Closest to 120 Ω @ `w = 0.60 mm` |
| `0.60 mm` | `0.20 mm` | `103.1 Ω` | `119.1 Ω` | `106.0 Ω` | `102.8 Ω` | Too low (~12–14% under) |

- **Coplanar GND note:** With `F.Cu` GND pour at `0.30 mm` clearance beside the pair, `Z_diff` shifts a few ohms lower, bringing **`0.30 / 0.20 mm`** right into **`~118–121 Ω`**.
- **Tolerance note:** Actual fabricated impedance varies `±10–15%` due to plating thickness, etch trapezoid, soldermask `ε_r`/thickness, and glass-weave effect. Formal TDR-tested coupons are **not** required for industrial RS-485.

### Skew & Length Matching (`ε_eff ≈ 2.72`, `v ≈ 182 mm/ns`, `5.5 ps/mm`)

| Pair | `+` Length | `−` Length | Skew (`mm`) | Skew (`ps`) | `%` of Bit @ `115.2 kbps` | `%` of Bit @ `1 Mbps` | `%` of Bit @ `50 Mbps` |
|:---|---:|---:|---:|---:|---:|---:|---:|
| `RS485_TRANS_RX` | `54.71 mm` | `42.26 mm` | `12.46 mm` | **`68.5 ps`** | `0.0008%` | `0.007%` | `0.34%` |
| `RS485_TRANS_TX` | `14.46 mm` | `16.71 mm` | `2.24 mm` | `12.3 ps` | `0.0001%` | `0.001%` | `0.06%` |
| `RS485_CON_RX` | `46.38 mm` | `49.65 mm` | `3.27 mm` | `18.0 ps` | `0.0002%` | `0.002%` | `0.09%` |
| `RS485_CON_TX` | `48.35 mm` | `48.41 mm` | `0.06 mm` | `0.3 ps` | `<0.0001%` | `<0.0001%` | `0.002%` |

**Conclusion:** Length matching is **not required** for RS-485.

---

## 2. RS-485 Signal Integrity & Termination (1D FDTD Telegrapher's Eq.)

**Model:** `10 cm` PCB transmission line + `20 m` `120 Ω` twisted-pair cable (`v = 0.66 c`), `THVD1552` differential swing `3.0 V`, `t_r = 2 ns` typ (vs `200 ns` slew-rate-limited reference), `dx = 1 cm`, `350 ns` simulation window.

| Scenario | `Z_PCB` | `R_term_eff` | `R_series_extra` | `Γ(PCB→cable)` | `Γ(term)` | `V_rx_peak` | `V_steady` (approx) | Signal Loss |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Before (`0.25 mm`, `t_r=2 ns`) | `146.4 Ω` | `204.0 Ω` | `84.0 Ω` | `-0.099` | **`+0.259`** | `1.976 V` | `1.943 V` | **`41.2%`** |
| Impedance match only (`t_r=2 ns`) | `122.0 Ω` | `204.0 Ω` | `84.0 Ω` | **`-0.008`** | `+0.259` | `1.965 V` | `1.943 V` | `41.2%` |
| **Impedance + cable-side `120 Ω` (`t_r=2 ns`)** | **`122.0 Ω`** | **`120.0 Ω`** | **`20.0 Ω`** | **`-0.008`** | **`0.000`** | **`2.133 V`** | **`2.156 V`** | **`14.3%`** |
| Slew-rate limited (`t_r=200 ns`, cable-side `120 Ω`) | `146.4 Ω` | `120.0 Ω` | `20.0 Ω` | `-0.099` | `0.000` | `2.055 V` | `2.156 V` | `14.3%` |

**Key takeaway:** Matching `Z_PCB` cut the PCB-to-cable reflection **12×**, but moving `R9`/`R10` (`120 Ω`) to the **cable side** (ahead of `R49–R52`, `R5–R8`, and `F1–F4` TBUs) eliminates the `+0.259` termination reflection and cuts attenuation from **`41.2%` → `14.3%`**.

---

## 3. IEC 61000-4-5 Surge (`8/20 µs`) & Onderdonk Trace `I²t` Fusing

**Model:** 1 oz (`35 µm`) external copper, `T_a = 25°C`, `T_melt = 1083°C`, single `8/20 µs` surge (`∫I²dt ≈ 2.0×10⁻⁵ · I_pk²`): `2 kV / 12 Ω = 166.7 A`, `4 kV / 12 Ω = 333.3 A`. DC current capacity from `IPC-2221` (`ΔT = 20°C`).

| Trace Width (`mm`) | `I_dc` (`ΔT=20°C`) | Fusing `I²t` (`A²s`) | `I_pk` Fuse (`8/20 µs`) | `2 kV / 12 Ω` Margin | `4 kV / 12 Ω` Margin | Role on Board |
|---:|---:|---:|---:|---:|---:|:---|
| `0.20` | `1.01 A` | `4.085` | `452 A` | `7.3×` | **`1.8×`** | Previous surge traces (replaced) |
| `0.25` | `1.19 A` | `6.382` | `565 A` | `11.5×` | `2.9×` | — |
| `0.50` | `1.96 A` | `25.529` | `1,130 A` | `45.9×` | `11.5×` | — |
| **`0.80`** | **`2.76 A`** | **`65.354`** | **`1,808 A`** | **`117.6×`** | **`29.4×`** | **New surge-path traces (`R5–R8`, `CR*`, `F*`: 32 segs; 1 @ `0.60 mm`)** |
| `1.00` | `3.24 A` | `102.115` | `2,260 A` | `183.7×` | `46.0×` | — |

**Component stress checks (still OPEN):**
- **`R5–R8` (`10 Ω`, `0805`):** Peak power at `15 V` across `10 Ω` = **`22.5 W`** instantaneous vs `0.125 W` rated (at `200 mA` TBU trip = `0.4 W` continuous). Upgrade to pulse-rated resistors (MELF / DIN0411).
- **Series `SA15CA` TVS pairs (`CR7+CR10`, `CR11+CR12`, `CR13+CR15`, `CR9+CR14`):** `SA15CA` is bidirectional (`V_RWM = 15 V`, `V_C = 24.4 V` @ 20.6 A). Stacking **two in series** gives `V_RWM = 30 V`, **`V_C ≈ ±48.8 V`**, exceeding `THVD1552`'s **`±18 V`** abs max pin rating by `+30.8 V` (vs `+6.4 V` for a single `SA15CA`).

*Note:* Why the `10 Ω` resistors (`R5–R8`) have **wider `0.80 mm` traces** while the RS-485 pair runs are `0.30 mm`: this is **intentional** — the `R5–R8 / F1–F4 / CR*` nodes carry high surge energy (need copper cross-section for `I²t`), whereas `RS485_TRANS_*` and `RS485_CON_*` are sized for `~120 Ω` differential impedance (and `0.30 mm` still provides `>16×` margin at `2 kV / 12 Ω`).

---

## 4. `LM2574-5.0YN` Buck Converter Check (`24 V → 5 V`)

**Parameters:** `V_in = 24 V`, `V_out = 5.0 V`, `V_f = 0.5 V` (`11DQ05`), `f_sw = 52 kHz`, `L = 330 µH` (`SRR1280-331K`), `I_out(max) = 0.5 A`.

| Metric | Value | Assessment |
|:---|---:|:---|
| Duty Cycle (`D`) | `0.224` | Nominal |
| Inductor Ripple (`ΔI_L`) | `248.6 mA p-p` | Nominal |
| LC Filter Corner (`f_LC`) | `506 Hz` | Nominal |
| CCM Threshold | `124 mA` | DCM below 124 mA |
| Ripple (`3×100 µF` electrolytic, `ESR ≈ 0.25 Ω`) | **`64.1 mV p-p`** | **Stable** — matches `ESH107M100AH4AA` spec |
| Ripple (if `0805` MLCC wrongly fitted, `ESR ≈ 5 mΩ`) | `7.9 mV p-p` | **RISK:** ultra-low ESR instability + 50–70% DC-bias loss (`C-01`) |
| Input TVS Clamp (`D1`, `SMA6J26CA`) | **`42.1 V`** | **OVER** `LM2574` recommended max **`40.0 V`** by `+2.1 V` (`C-06`) |
| SW-Node `B.Cu` Pour (`Net-(U1-OUT)`) | `90.0 mm²` (`38` vias) | **EMI risk** & cuts `B.Cu` GND plane (`C-03`) |

---

## 5. 2D `B.Cu` Ground Return-Path & DC IR-Drop

**Model:** Finite-difference mesh (`87 × 44` cells, `2.0 mm` pitch) extracted directly from actual `B.Cu` non-GND tracks and zones (`R_sq = 0.491 mΩ/sq` for 1 oz Cu at `25°C`). Worst-case DC load = **`2.5 A`** total (`U3: 1.0 A`, `U5: 1.0 A`, `IC2: 0.2 A`, `U2: 0.1 A`, `GDT1: 0.2 A`), referenced to `J1` (`0 mV`).

- **`B.Cu` cells cut by non-GND traces/zones:** **`19.4%`**
- **`B.Cu`-only GND voltage offset vs `J1`:**
  | Ref | `U3` | `U5` | `U1` | `IC2` | `U2` | `GDT1` | `GDT2` | `J6` |
  |:---|---:|---:|---:|---:|---:|---:|---:|---:|
  | Offset (`mV`) | `2.19` | `2.31` | `1.44` | `2.09` | `1.80` | `1.74` | `1.67` | `1.68` |
- **Peak `B.Cu`-only DC drop:** **`2.31 mV`** (`F.Cu` pour + `~484` stitching vias further reduce DC drop).
- **AC / Surge Ground-Bounce Risk:** If a **`100 A` GDT surge** crosses `~30 mΩ` of shared logic `GND`, it produces **`~3.0 V` ground bounce** across `IC2` — this is why separating the `GDT1`/`GDT2` earth/chassis return from MCU `GND` (`C-04`) is important.

---

## 6. Model Assumptions & Limitations

- Calculations use **analytical equations, 1D FDTD, and a 2 mm 2D DC resistor mesh** in pure NumPy.
- No vendor **IBIS** model for `THVD1552`, no **SPICE** model for `GDT` spark-over or `TBU` trip delay, and no **3D full-wave EM** extraction were run.
- `C-01`–`C-06` and `M-01` should be validated on the first prototype bench bring-up (oscilloscope edge/overshoot check on RS-485 bus, buck ripple & thermal check under full load, and IEC surge/ESD compliance test if required for deployment).
