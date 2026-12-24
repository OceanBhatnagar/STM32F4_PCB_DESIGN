<div align="center">

# STM32F4 PCB Design

**Custom 4-Layer STM32F411CEU6 Development Board with Integrated MPU-6050 IMU, BMP280 Barometer, Micro-USB, and Tag-Connect SWD**

[![MCU](https://img.shields.io/badge/MCU-STM32F411CEU6-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)](#reference-hardware)
[![EDA](https://img.shields.io/badge/PCB_CAD-Altium_Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white)](SCHEMATIC.pdf)
[![IDE](https://img.shields.io/badge/Pinout-STM32CubeIDE-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)](STM32%20PINOUT%20DIAGRAM.png)
[![Layers](https://img.shields.io/badge/Stackup-4--Layer_PCB-2E7D32?style=for-the-badge)](ROUTING.png)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#overview) • [Hardware & Visuals](#hardware--visuals) • [Architecture](#architecture) • [Pinout & Interfaces](#pinout--interfaces) • [Bill of Materials](#bill-of-materials) • [Repository Structure](#repository-structure) • [Bring-Up & Usage](#bring-up--usage)

<br>

<img src="3D%20VIEW(FRONT).png" alt="STM32F4 PCB 3D Front View" width="760">

</div>

---

## Overview

This repository contains the schematic, Bill of Materials (BOM), PCB routing visuals, 3D renders, and STM32CubeIDE pinout documentation for a custom compact 4-layer **STM32F411CEU6** embedded sensor board designed in **Altium Designer** (schematic sheet `STM32BMPSCHEMATIC.SchDoc`, dated `10/19/2024`).

The board integrates a 6-axis motion tracking IMU (**MPU-6050**), a barometric pressure sensor (**BMP280**), **USB 2.0 OTG Full-Speed** connectivity, a space-saving **Tag-Connect TC2030** SWD+SWO debug footprint, and a 6-pin GPIO expansion header.

### At-a-Glance Specifications

| Parameter | Specification |
| :--- | :--- |
| **Microcontroller** | `STM32F411CEU6` — ARM Cortex-M4 + FPU, 512 KB Flash, 128 KB RAM, 48-Pin UFQFPN |
| **Clock Source** | `7M-24.000MAAE-T` — 24 MHz HSE crystal (±30 ppm, 12 pF) with 18 pF load capacitors (`C7`, `C8`) |
| **Motion Sensor (IMU)** | `MPU-6050` — 3-axis gyroscope + 3-axis accelerometer + DMP (`I2C1` + interrupt on `PB8`) |
| **Pressure Sensor** | `BMP280` — Absolute barometric pressure sensor (`I2C2`, I2C mode strapped via `CS` to `+3V3`) |
| **Power Architecture** | Micro-USB (`473460001`) → Ferrite Bead (`BLM15AG102SN1D`) → `AMS1117-3.3` (1 A, 3.3 V LDO) |
| **Debug & Programming** | `TC2030` 6-pin pogo-pin SWD header (`SWDIO`, `SWCLK`, `NRST`, `SWO`, `+3V3`, `GND`) |
| **Expansion & Indicators** | 6-pin 2.54 mm header (`22-27-2061`, `PA4`–`PA7`), Power LED (`GREEN_LED`), User LED (`HSMS-C190` on `PB13`) |
| **PCB Design Tools** | Altium Designer (4-layer layout & schematic) + STM32CubeIDE (MCU pinout configuration) |

---

## Hardware & Visuals

| Front 3D View | Back 3D View |
| :---: | :---: |
| <img src="3D%20VIEW(FRONT).png" alt="3D View Front" width="420"> | <img src="3D%20VIEW(BACK).png" alt="3D View Back" width="420"> |
| **PCB Copper Routing (Top & Bottom)** | **STM32CubeIDE Pinout (UFQFPN48)** |
| <img src="ROUTING.png" alt="PCB Routing" width="420"> | <img src="STM32%20PINOUT%20DIAGRAM.png" alt="STM32F411CEU6 Pinout Diagram" width="420"> |

> [!NOTE]
> The full single-sheet schematic is available in [`SCHEMATIC.pdf`](SCHEMATIC.pdf), and detailed electrical notes are documented in [`docs/HARDWARE.md`](#reference-hardware).

---

## Architecture

The power distribution tree and peripheral bus topology directly match `STM32BMPSCHEMATIC.SchDoc` in [`SCHEMATIC.pdf`](SCHEMATIC.pdf):

<p align="center">
  <img src="docs/images/architecture_roadmap.png" alt="System Architecture & Engineering Stack" width="100%" />
</p>


---

## Pinout & Interfaces

### Dedicated Buses & Signals

| Subsystem | STM32 Pin | Pin # | Schematic Net | CubeIDE Function | Hardware Notes |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **IMU (`MPU-6050`)** | `PB6` | `42` | `IMU_SCL` | `I2C1_SCL` | `10k` pull-up (`R_SCL2`) to `+3V3` |
| **IMU (`MPU-6050`)** | `PB7` | `43` | `IMU_SDA` | `I2C1_SDA` | `10k` pull-up (`R_SDA?`) to `+3V3` |
| **IMU (`MPU-6050`)** | `PB8` | `45` | `IMU_INTERRUPT` | `IMU_INT` | Connected to `MPU-6050` `INT` (pin 12); `AD0` tied to `GND` |
| **Barometer (`BMP280`)** | `PB10` | `21` | `BMP_SCL` | `I2C2_SCL` | `10k` pull-up (`R_SCL?`) to `+3V3` |
| **Barometer (`BMP280`)** | `PB9` | `46` | `BMP_SDA` | `I2C2_SDA` | `10k` pull-up (`R_SDA2`) to `+3V3`; `CS`=`+3V3`, `SDO`=`GND` |
| **USB OTG FS** | `PA11` | `32` | `USB_D_N` | `USB_OTG_FS_DM` | Routed to Micro-USB `D-` (pin 2) |
| **USB OTG FS** | `PA12` | `33` | `USB_D_P` | `USB_OTG_FS_DP` | Routed to Micro-USB `D+` (pin 3) |
| **SWD (`TC2030`)** | `PA13` | `34` | `SWDIO` | `SYS_JTMS-SWDIO` | `TC2030` pin 2 (`SWDIO/TMS`) |
| **SWD (`TC2030`)** | `PA14` | `37` | `SWCLK` | `SYS_JTCK-SWCLK` | `TC2030` pin 4 (`SWCLK/TCK`) |
| **SWD (`TC2030`)** | `PB3` | `39` | `SWO` | `SYS_JTDO-SWO` | `TC2030` pin 6 (`SWO/TDO`) |
| **SWD (`TC2030`)** | `NRST` | `7` | `MCU_NRST` | `NRST` | `TC2030` pin 3 (`10k` pull-up + `100n` cap) |
| **User LED** | `PB13` | `26` | — | `EXTERNAL_LED` | Drives `DS?` (`HSMS-C190`) via `10k` resistor (`R_LED?`) |
| **HSE Clock** | `PH0` / `PH1` | `5` / `6` | `OSC_IN` / `OSC_OUT` | `RCC_OSC_IN` / `OUT` | 24 MHz crystal (`Y?`) + `10k` (`R_OSC?`) + `18p` (`C7`, `C8`) |
| **Boot Mode** | `BOOT0` | `44` | `MCU_BOOT0` | `BOOT0` | Pulled to `GND` via `10k` (`R_BOOT?`) |
| **Core Cap** | `VCAP1` | `22` | `MCU_VCAP1` | `VCAP1` | `2.2 uF` (`C_VCAP`) to `GND` |

### 6-Pin Expansion Header (`J?` — Molex `22-27-2061`)

| Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 | Pin 6 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `+3V3` | `PA4` (Pin 14) | `PA5` (Pin 15) | `PA6` (Pin 16) | `PA7` (Pin 17) | `GND` |

---

## Bill of Materials

Summary of components from [`BILL OF MATERIAL.csv`](BILL%20OF%20MATERIAL.csv) (see [`docs/HARDWARE.md`](#reference-hardware) for full designator mapping):

| Component / MPN | Description | Designators | Qty |
| :--- | :--- | :--- | :---: |
| `STM32F411CEU6` | ARM Cortex-M4 MCU+FPU, 512 KB Flash, 128 KB RAM, 48-UFQFPN | `MCU` | 1 |
| `MPU-6050` | 3-Axis Gyroscope, Accelerometer & DMP, 24-QFN | `IMU` | 1 |
| `BMP280` | Absolute Barometric Pressure Sensor | `BMP` | 1 |
| `AMS1117-3.3` | 1 A, 3.3 V LDO Voltage Regulator | `U?` | 1 |
| `7M-24.000MAAE-T` | 24 MHz Crystal Oscillator (±30 ppm, 12 pF, 50 Ω) | `Y?` | 1 |
| `473460001` | Micro-USB 2.0 Type-B Right-Angle SMD Receptacle | `USB` | 1 |
| `22-27-2061` | 6-Position Vertical Pin Header, 2.54 mm | `J?` | 1 |
| `BLM15AG102SN1D` | Chip Ferrite Bead, 0402, 1000 Ω @ 100 MHz, 300 mA | `FB?` | 1 |
| `HSMS-C190` / `GREEN_LED` | Status Red SMD LED & Green 0603 Power LED | `DS?`, `D_GREEN?` | 2 |
| `10k 0603 ±1%` | Pull-up, pull-down, oscillator & LED resistors | `R_BOOT?`, `R_GREEN?`, `R_LED?`, `R_OSC?`, `R_SCL?`, `R_SCL2`, `R_SDA?`, `R_SDA2`, `R?` | 9 |
| `2.2uF 16V` | Core (`VCAP1`) and `+3V3` bulk ceramic capacitors | `C_VCAP`, `C6` | 2 |
| `100n / 0.1u / 10nF / 2.2nF / 18p` | Bypass, decoupling & crystal load capacitors | `C1`–`C5`, `C7`, `C8`, `C_G?`, `C_IMU1`–`C_IMU3`, `C-IMU4`, `C_NRST`, `C_USB1`–`C_USB3` | 16 |

---

## Repository Structure

```text
STM32F4_PCB_DESIGN/
├── docs/
│   └── HARDWARE.md               # Detailed power tree, full pin mapping, BOM & review notes
├── 3D VIEW(BACK).png             # Bottom-side 3D PCB render
├── 3D VIEW(FRONT).png            # Top-side 3D PCB render
├── BILL OF MATERIAL.csv          # Exported component BOM (13 line items, 37 parts total)
├── ROUTING.png                   # Top/bottom layer routing & copper pour preview
├── SCHEMATIC.pdf                 # Full Altium Designer schematic (STM32BMPSCHEMATIC.SchDoc)
├── STM32 PINOUT DIAGRAM.png      # STM32CubeIDE UFQFPN48 pinout configuration
├── .gitignore                    # Ignores for Altium previews, build artifacts & OS files
├── LICENSE                       # MIT License
└── README.md                     # Project overview and hardware documentation
```

---

## Bring-Up & Usage

1. **Inspect Schematic & Pre-Fab Checklist**:
   - Review [`SCHEMATIC.pdf`](SCHEMATIC.pdf) and the verification notes in [`docs/HARDWARE.md`](#reference-hardware) (in particular, confirm the `MPU-6050` pin 13 `VDD` net connection `+5` vs. `+3V3` and `R_GREEN?` resistor value before generating fabrication Gerbers).
2. **Create STM32CubeIDE Project**:
   - Target MCU: `STM32F411CEUx` (`UFQFPN48`).
   - Enable **RCC High Speed Clock (HSE)** as Crystal/Ceramic Resonator (`24 MHz` on `PH0`/`PH1`) and configure PLL for system/USB 48 MHz clock.
   - Enable **SYS Debug**: `Trace Asynchronous Sw` (`PA13` SWDIO, `PA14` SWCLK, `PB3` SWO).
   - Enable **I2C1** (`PB6` SCL, `PB7` SDA) for `MPU-6050` and external interrupt GPIO on `PB8` (`IMU_INT`).
   - Enable **I2C2** (`PB10` SCL, `PB9` SDA) for `BMP280`.
   - Enable **USB_OTG_FS** in `Device_Only` mode (`PA11` DM, `PA12` DP) and GPIO output on `PB13` (`EXTERNAL_LED`).
3. **Flash & Debug**:
   - Power the board via the Micro-USB port (`473460001`) and connect an ST-Link or J-Link using a **Tag-Connect TC2030-IDC** pogo-pin cable to the `SWD` footprint.

---

## Engineering Highlights & Roadmap

- **Compact 4-Layer Routing**: Keeps high-speed USB differential pairs (`PA11`/`PA12`) short and parallel from the Micro-USB connector to the MCU, with a stitched thermal/ground via grid beneath the UFQFPN48 exposed pad (`EP`).
- **Dual Independent I2C Buses**: Separates the `MPU-6050` (`I2C1`) and `BMP280` (`I2C2`) onto dedicated buses to avoid bus contention during high-rate IMU polling.
- **Zero-BOM Debug Footprint**: Uses the `TC2030` pogo-pin footprint instead of a bulky 2.54 mm SWD header while retaining full `NRST` and `SWO` trace support.

### Planned Enhancements
- [ ] Add native Altium Designer source files (`.PrjPcb`, `.SchDoc`, `.PcbDoc`) and STM32CubeIDE `.ioc` project file
- [ ] Add Gerber & drill fabrication outputs and pick-and-place CPL file
- [ ] Resolve `MPU-6050` `VDD` net label (`+5` → `+3V3`) and annotate `?` component designators in Rev 1.1
- [ ] Add starter HAL firmware for `MPU-6050` + `BMP280` telemetry over USB CDC

---

<div align="center">

Designed by **Ocean Bhatnagar** • Released under the [MIT License](LICENSE)

</div>


<a id="reference-hardware"></a>
<details>
<summary>Engineering reference — Hardware</summary>

# Hardware Reference — STM32F4 PCB Design

Detailed hardware documentation derived directly from [`SCHEMATIC.pdf`](SCHEMATIC.pdf), [`BILL OF MATERIAL.csv`](BILL%20OF%20MATERIAL.csv), [`STM32 PINOUT DIAGRAM.png`](STM32%20PINOUT%20DIAGRAM.png), and [`ROUTING.png`](ROUTING.png).

---

## 1. Power Tree & Regulation

Power enters the board through the Micro-USB 2.0 Type-B receptacle (`USB`, Molex `473460001`).


- USB USB VBUS (Pin 1) (Pin 1) → C_USB1 (10 nF to GND)
- USB VBUS (Pin 1) → FB? BLM15AG102SN1D (1000 Ohm @ 100 MHz, 300 mA)? BLM15AG102SN1D (1000 Ohm @ 100 MHz, 300 mA)
- FB? BLM15AG102SN1D (1000 Ohm @ 100 MHz, 300 mA) → +5V Rail (C_USB2 10 nF, C_USB3 100 nF)
- +5V Rail (C_USB2 10 nF, C_USB3 100 nF) → U? AMS1117-3.3 (1 A U? AMS1117-3.3 (1 A LDO Regulator) Regulator)
- U? AMS1117-3.3 (1 A LDO Regulator) → +3V3 Rail (C_G? 100 nF)
- +3V3 Rail (C_G? 100 nF) → MCU VDD / VBAT / VREF+ (C1-C5 100 nF, C6 2.2 uF) VDD / VBAT / VREF+ (C1-C5 100 nF, C6 2.2 uF)
- +3V3 Rail (C_G? 100 nF) → MPU-6050 MPU-6050 VLOGIC (Pin 8) (Pin 8)
- +3V3 Rail (C_G? 100 nF) → BMP280 VDD / VDDIO / CS (Pins 8, 6, 2)
- +3V3 Rail (C_G? 100 nF) → TC2030 TC2030 SWD VCC (Pin 1) VCC (Pin 1)
- +3V3 Rail (C_G? 100 nF) → J? 22-27-2061 Header (Pin 1)
- +3V3 Rail (C_G? 100 nF) → D_GREEN? + R_GREEN? (Power LED)



### Decoupling & Support Networks

| Rail / Net | Components | Values | Purpose |
| :--- | :--- | :--- | :--- |
| `VBUS` | `C_USB1` | `10nF` | High-frequency input bypass before ferrite bead |
| `+5V` | `FB?`, `C_USB2`, `C_USB3` | `BLM15AG102SN1D`, `10nF`, `100n` | USB power filtering and LDO input decoupling |
| `+3V3` (LDO out) | `C_G?` | `100n` | `AMS1117-3.3` output bypass |
| `+3V3` (MCU) | `C1`–`C5`, `C6` | `5x 100n`, `1x 2.2u` | Decoupling across `VBAT` (1), `VREF+` (9), `VDD` (24, 36, 48) |
| `MCU_VCAP1` | `C_VCAP` | `2.2u` | Internal voltage regulator core stabilization (`VCAP1`, pin 22) |
| `MCU_NRST` | `R?`, `C_NRST` | `10k` to `+3V3`, `100n` to `GND` | External reset pull-up and RC filter (`NRST`, pin 7) |
| `MCU_BOOT0` | `R_BOOT?` | `10k` to `GND` | Pull-down on `BOOT0` (pin 44) for normal Flash boot |
| `IMU_REGOUT` | `C_IMU1` | `0.1u` to `GND` | `MPU-6050` internal regulator output (`REGOUT`, pin 10) |
| `CPOUT` | `C_IMU3` | `2.2nF` to `GND` | `MPU-6050` charge pump capacitor (`CPOUT`, pin 20) |
| `VLOGIC` | `C_IMU2` | `10nF` to `GND` | `MPU-6050` logic supply bypass (`VLOGIC`, pin 8) |
| `+5` (IMU `VDD`) | `C-IMU4` | `0.1u` to `GND` | `MPU-6050` `VDD` bypass (`VDD`, pin 13) |

---

## 2. STM32F411CEU6 Pin Assignment

Package: **UFQFPN48** with exposed ground pad (`EP`, pin 49).

| Pin # | Pin Name | Schematic Net | CubeIDE Signal | Connected Peripheral / Function |
| :---: | :--- | :--- | :--- | :--- |
| `1` | `VBAT` | `+3V3` | — | Backup & main 3.3 V supply |
| `5` | `PH0-OSC_IN` | `OSC_IN` | `RCC_OSC_IN` | `7M-24.000MAAE-T` pin 1 (`C8` `18p` to `GND`) |
| `6` | `PH1-OSC_OUT` | `OSC_OUT` | `RCC_OSC_OUT` | `R_OSC?` (`10k`) -> `XTAL_IN` (`Y?` pin 3, `C7` `18p` to `GND`) |
| `7` | `NRST` | `MCU_NRST` | `NRST` | `TC2030` pin 3, `R?` (`10k` to `+3V3`), `C_NRST` (`100n` to `GND`) |
| `8` | `VSSA` | `GND` | — | Analog ground |
| `9` | `VREF+` | `+3V3` | — | Analog reference positive |
| `14` | `PA4` | — | `GPIO` | `J?` (`22-27-2061`) pin 2 |
| `15` | `PA5` | — | `GPIO` | `J?` (`22-27-2061`) pin 3 |
| `16` | `PA6` | — | `GPIO` | `J?` (`22-27-2061`) pin 4 |
| `17` | `PA7` | — | `GPIO` | `J?` (`22-27-2061`) pin 5 |
| `21` | `PB10` | `BMP_SCL` | `I2C2_SCL` | `BMP280` `SCK` (pin 4), `R_SCL?` (`10k` pull-up to `+3V3`) |
| `22` | `VCAP1` | `MCU_VCAP1` | — | `C_VCAP` (`2.2u` to `GND`) |
| `23, 35, 47, 49` | `VSS`, `EP` | `GND` | — | Digital ground & thermal pad with via array |
| `24, 36, 48` | `VDD` | `+3V3` | — | Digital 3.3 V supply |
| `26` | `PB13` | — | `EXTERNAL_LED` | `DS?` (`HSMS-C190` Red LED) -> `R_LED?` (`10k`) -> `GND` |
| `32` | `PA11` | `USB_D_N` | `USB_OTG_FS_DM` | Micro-USB `D-` (pin 2) |
| `33` | `PA12` | `USB_D_P` | `USB_OTG_FS_DP` | Micro-USB `D+` (pin 3) |
| `34` | `PA13` | `SWDIO` | `SYS_JTMS-SWDIO` | `TC2030` pin 2 (`SWDIO/TMS`) |
| `37` | `PA14` | `SWCLK` | `SYS_JTCK-SWCLK` | `TC2030` pin 4 (`SWCLK/TCK`) |
| `39` | `PB3` | `SWO` | `SYS_JTDO-SWO` | `TC2030` pin 6 (`SWO/TDO`) |
| `42` | `PB6` | `IMU_SCL` | `I2C1_SCL` | `MPU-6050` `SCL` (pin 23), `R_SCL2` (`10k` pull-up to `+3V3`) |
| `43` | `PB7` | `IMU_SDA` | `I2C1_SDA` | `MPU-6050` `SDA` (pin 24), `R_SDA?` (`10k` pull-up to `+3V3`) |
| `44` | `BOOT0` | `MCU_BOOT0` | `BOOT0` | `R_BOOT?` (`10k` to `GND`) |
| `45` | `PB8` | `IMU_INTERRUPT` | `IMU_INT` | `MPU-6050` `INT` (pin 12) |
| `46` | `PB9` | `BMP_SDA` | `I2C2_SDA` | `BMP280` `SDI` (pin 3), `R_SDA2` (`10k` pull-up to `+3V3`) |

---

## 3. Sensor & Interface Details

### MPU-6050 IMU (`I2C1`)
- **Bus**: `I2C1` on `PB6` (`SCL`) and `PB7` (`SDA`) with `10k` pull-ups (`R_SCL2`, `R_SDA?`) to `+3V3`.
- **Interrupt**: `INT` (pin 12) routed to `PB8` (`IMU_INT` / `IMU_INTERRUPT`).
- **Strapping**: `AD0` (pin 9), `FSYNC` (pin 11), and `CLKIN` (pin 1) tied to `GND`. `VLOGIC` (pin 8) tied to `+3V3`.
- **Auxiliary I2C (`AUX_DA`, `AUX_CL`)**: Left unconnected.

### BMP280 Barometer (`I2C2`)
- **Bus**: `I2C2` on `PB10` (`SCK`) and `PB9` (`SDI`) with `10k` pull-ups (`R_SCL?`, `R_SDA2`) to `+3V3`.
- **Strapping**: `CS` (pin 2), `VDDIO` (pin 6), and `VDD` (pin 8) tied to `+3V3` (enables I2C mode); `SDO` (pin 5) tied to `GND`.

### Tag-Connect SWD (`TC2030`)
Compact 6-pin pogo-pin footprint (`SWD`) requiring no populated header on the PCB:

| Pin | Signal | Net | MCU Pin |
| :---: | :--- | :--- | :--- |
| `1` | `VCC` | `+3V3` | Power reference |
| `2` | `SWDIO/TMS` | `SWDIO` | `PA13` (34) |
| `3` | `NRST` | `MCU_NRST` | `NRST` (7) |
| `4` | `SWCLK/TCK` | `SWCLK` | `PA14` (37) |
| `5` | `GND` | `GND` | Ground reference |
| `6` | `SWO/TDO` | `SWO` | `PB3` (39) |

### 6-Pin Expansion Header (`J?` — `22-27-2061`)
2.54 mm vertical header exposing power and four `PORTA` lines (`PA4`–`PA7`, supporting GPIO, ADC, or SPI1 alternate functions):

| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Net / Pin** | `+3V3` | `PA4` | `PA5` | `PA6` | `PA7` | `GND` |

---

## 4. Complete Bill of Materials

From [`BILL OF MATERIAL.csv`](BILL%20OF%20MATERIAL.csv):

| Part Number / Name | Description | Designators | Qty |
| :--- | :--- | :--- | :---: |
| `STM32F411CEU6` | ARM Cortex-M4 32-bit MCU+FPU, 512 KB Flash, 128 KB RAM, 36 I/Os, 48-Pin UFQFPN | `MCU` | 1 |
| `MPU-6050` | 3-Axis Gyroscope, Accelerometer & DMP, 2.375–3.46 V, 24-Pin QFN | `IMU` | 1 |
| `BMP280` | Absolute Barometric Pressure Sensor | `BMP` | 1 |
| `AMS1117-3.3` | 1 A, 3.3 V LDO Voltage Regulator | `U?` | 1 |
| `7M-24.000MAAE-T` | 24 MHz Crystal, 30 ppm, 12 pF, 50 Ω | `Y?` | 1 |
| `473460001` | Micro-USB 2.0 Type-B SMD Right-Angle Receptacle | `USB` | 1 |
| `22-27-2061` | 6-Position Vertical Header, 2.54 mm Pitch | `J?` | 1 |
| `BLM15AG102SN1D` | Chip Ferrite Bead, 0402, 1000 Ω @ 100 MHz, 300 mA | `FB?` | 1 |
| `HSMS-C190` | Red SMD LED, 52 mW, 20 mA | `DS?` | 1 |
| `GREEN_LED` | Green 0603 SMD LED | `D_GREEN?` | 1 |
| `Resistor 10k +/-1% 0603` | Chip Resistor, 10 kΩ, ±1%, 0603 (1608 Metric) | `R_BOOT?`, `R_GREEN?`, `R_LED?`, `R_OSC?`, `R_SCL?`, `R_SCL2`, `R_SDA?`, `R_SDA2`, `R?` | 9 |
| `2.2uf 16v 10%` | 2.2 µF 16 V Ceramic Capacitor | `C_VCAP`, `C6` | 2 |
| `100n, 18p, 0.1u, 10nF, 2.2nF` | Decoupling, Load & Bypass Ceramic Capacitors | `C_G?`, `C_IMU1`–`C_IMU3`, `C-IMU4`, `C_NRST`, `C_USB1`–`C_USB3`, `C1`–`C5`, `C7`, `C8` | 16 |

---

## 5. Schematic Verification Notes

Observations noted during documentation review of [`SCHEMATIC.pdf`](SCHEMATIC.pdf) vs. [`BILL OF MATERIAL.csv`](BILL%20OF%20MATERIAL.csv):

1. **IMU `VDD` Supply Net Name**: On [`SCHEMATIC.pdf`](SCHEMATIC.pdf), the LDO input rail after `FB?` is named `+5V`, whereas `MPU-6050` pin 13 (`VDD`) is labeled `+5`. In Altium Designer, `+5` and `+5V` are distinct net names unless explicitly bridged, and `MPU-6050` `VDD` is rated for 2.375–3.46 V (per BOM description). Before board fabrication/revision, verify that `IMU` pin 13 (`VDD`) is connected to `+3V3` rather than an unconnected `+5` net or 5 V rail.
2. **Power LED Resistor Value**: `R_GREEN?` is annotated `2.2k` in [`SCHEMATIC.pdf`](SCHEMATIC.pdf) but grouped with the nine `10k` 0603 resistors in [`BILL OF MATERIAL.csv`](BILL%20OF%20MATERIAL.csv).
3. **Un-annotated Designators**: Several components retain `?` suffixes (`U?`, `Y?`, `J?`, `FB?`, `DS?`, `D_GREEN?`, `R?`, `C_G?`, etc.) from schematic capture prior to final board-level re-annotation.


</details>
