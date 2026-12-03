# RVM Dual-Rail Power Supply

An adjustable dual-rail linear DC power supply built around the **LM317** (positive) and **LM337** (negative) voltage regulators. Designed in KiCad 10 for benchtop prototyping, op-amp circuits, and audio power amplifiers requiring clean, symmetric positive and negative supply rails.

![3D PCB Render](Plot/3D%20View.png)

---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Positive Regulator** | LM317 (`U1`, TO-220) |
| **Negative Regulator** | LM337 (`U2`, TO-220) |
| **AC Input** | Up to $24\text{–}0\text{–}24\text{ V}_{\text{RMS}}$ center-tapped transformer (`J1`) |
| **Adjustable Output Range** | $\pm 1.25\text{ V}$ to $\pm 30\text{ V}$ (set independently via external $5\text{ k}\Omega$ potentiometers) |
| **Bulk Filtering** | Dual $2200\ \mu\text{F}$ electrolytic capacitors (`C1`, `C2`) |
| **Output Decoupling** | $10\ \mu\text{F}$ ADJ bypass (`C3`, `C4`) + $100\text{ nF}$ high-frequency bypass (`C5`, `C6`) |
| **Status Indicators** | Panel-mount LED outputs (`+V_LED`, `-V_LED`) with $3.3\text{ k}\Omega$ ($0.5\text{ W}$) current-limiting resistors |
| **Output Terminals** | Dedicated 2-pin screw terminals for `+V` (`J5`), `COM` / `GND` (`J6`), and `-V` (`J7`) |

---

## Circuit Architecture

![Schematic](Plot/RVM_Power_Supply.svg)

1. **Full-Wave Bridge Rectification & Bulk Filtering**
   * Rectifies a center-tapped AC transformer input (`VIN 24~0~24`, `J1`) using four discrete `1N4007` rectifier diodes (`D1`–`D4`) referenced to the center-tap common ground (`COM`).
   * Smooths the unregulated positive and negative DC rails with dual $2200\ \mu\text{F}$ electrolytic bulk capacitors (`C1`, `C2`).
   * Includes onboard $3.3\text{ k}\Omega$ ($0.5\text{ W}$) dropper resistors (`R1`, `R2`) wired to 2-pin terminal blocks (`D5`, `D6`) for external front-panel power indicator LEDs (`+V_LED` and `-V_LED`).

2. **Independent Adjustable Regulation & Protection**
   * Uses `LM317` (`U1`) for the positive rail and `LM337` (`U2`) for the negative rail, each paired with a $120\ \Omega$ reference resistor (`R3`, `R4`) and an external $5\text{ k}\Omega$ potentiometer (`RV1`, `RV2`) for independent voltage adjustment.
   * Bypass capacitors (`C3`, `C4` at $10\ \mu\text{F}$) on the `ADJ` pins improve ripple rejection, while $100\ \mu\text{F}$ / $100\text{ nF}$ ceramic capacitors (`C5`, `C6`) stabilize transient load response.
   * Full `1N4007` protection diodes (`D7`–`D12`) guard both regulators against reverse-bias discharge from output and adjust-pin capacitors during power-down or output shorts.

---

## Bill of Materials (BOM)

| Designator | Qty | Value | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `C1, C2` | 2 | `2200 uF` | `CP_Radial_D16.0mm_P7.50mm` | Bulk electrolytic filter capacitor |
| `C3, C4` | 2 | `10 uF` | `CP_Radial_D5.0mm_P2.50mm` | Regulator ADJ ripple rejection capacitor |
| `C5, C6` | 2 | `100 nF` | `C_Disc_D5.0mm_W2.5mm_P5.00mm` | High-frequency output bypass capacitor |
| `D1–D4, D7–D12` | 10 | `1N4007` | `D_DO-41_SOD81_P10.16mm_Horizontal` | Bridge rectifier & regulator protection diodes |
| `D5, D6` | 2 | `LED` | `TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm` | 2-pin panel LED indicator headers (`+V_LED`, `-V_LED`) |
| `J1` | 1 | `VIN (24-0-24)` | `TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm` | 3-pin AC transformer input terminal block |
| `J5` | 1 | `+V` | `TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm` | 2-pin positive DC output terminal block |
| `J6` | 1 | `GND` | `TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm` | 2-pin common ground (`COM`) terminal block |
| `J7` | 1 | `-V` | `TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm` | 2-pin negative DC output terminal block |
| `R1, R2` | 2 | `3K3 0.5W` | `R_Axial_DIN0309_L9.0mm_D3.2mm_P15.24mm` | LED indicator current-limiting resistors |
| `R3, R4` | 2 | `120R` | `R_Axial_DIN0309_L9.0mm_D3.2mm_P15.24mm` | Regulator reference resistors |
| `RV1, RV2` | 2 | `5K` | `TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm` | 3-pin external voltage-adjust potentiometer headers |
| `U1` | 1 | `LM317` | `TO-220-3_Vertical` | Positive adjustable linear voltage regulator |
| `U2` | 1 | `LM337` | `TO-220-3_Vertical` | Negative adjustable linear voltage regulator |

