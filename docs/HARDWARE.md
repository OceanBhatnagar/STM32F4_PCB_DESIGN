# Hardware Reference — STM32F4 PCB Design

Detailed hardware documentation derived directly from [`SCHEMATIC.pdf`](../SCHEMATIC.pdf), [`BILL OF MATERIAL.csv`](../BILL%20OF%20MATERIAL.csv), [`STM32 PINOUT DIAGRAM.png`](../STM32%20PINOUT%20DIAGRAM.png), and [`ROUTING.png`](../ROUTING.png).

---

## 1. Power Tree & Regulation

Power enters the board through the Micro-USB 2.0 Type-B receptacle (`USB`, Molex `473460001`).

```mermaid
flowchart LR
    VBUS["USB VBUS (Pin 1)"] --> CUSB1["C_USB1 (10 nF to GND)"]
    VBUS --> FB["FB? BLM15AG102SN1D (1000 Ohm @ 100 MHz, 300 mA)"]
    FB --> P5V["+5V Rail (C_USB2 10 nF, C_USB3 100 nF)"]
    P5V --> LDO["U? AMS1117-3.3 (1 A LDO Regulator)"]
    LDO --> P3V3["+3V3 Rail (C_G? 100 nF)"]
    P3V3 --> MCU["MCU VDD / VBAT / VREF+ (C1-C5 100 nF, C6 2.2 uF)"]
    P3V3 --> VLOGIC["MPU-6050 VLOGIC (Pin 8)"]
    P3V3 --> BMP["BMP280 VDD / VDDIO / CS (Pins 8, 6, 2)"]
    P3V3 --> SWD["TC2030 SWD VCC (Pin 1)"]
    P3V3 --> GPIO["J? 22-27-2061 Header (Pin 1)"]
    P3V3 --> PWRLED["D_GREEN? + R_GREEN? (Power LED)"]
```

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

From [`BILL OF MATERIAL.csv`](../BILL%20OF%20MATERIAL.csv):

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

Observations noted during documentation review of [`SCHEMATIC.pdf`](../SCHEMATIC.pdf) vs. [`BILL OF MATERIAL.csv`](../BILL%20OF%20MATERIAL.csv):

1. **IMU `VDD` Supply Net Name**: On [`SCHEMATIC.pdf`](../SCHEMATIC.pdf), the LDO input rail after `FB?` is named `+5V`, whereas `MPU-6050` pin 13 (`VDD`) is labeled `+5`. In Altium Designer, `+5` and `+5V` are distinct net names unless explicitly bridged, and `MPU-6050` `VDD` is rated for 2.375–3.46 V (per BOM description). Before board fabrication/revision, verify that `IMU` pin 13 (`VDD`) is connected to `+3V3` rather than an unconnected `+5` net or 5 V rail.
2. **Power LED Resistor Value**: `R_GREEN?` is annotated `2.2k` in [`SCHEMATIC.pdf`](../SCHEMATIC.pdf) but grouped with the nine `10k` 0603 resistors in [`BILL OF MATERIAL.csv`](../BILL%20OF%20MATERIAL.csv).
3. **Un-annotated Designators**: Several components retain `?` suffixes (`U?`, `Y?`, `J?`, `FB?`, `DS?`, `D_GREEN?`, `R?`, `C_G?`, etc.) from schematic capture prior to final board-level re-annotation.
