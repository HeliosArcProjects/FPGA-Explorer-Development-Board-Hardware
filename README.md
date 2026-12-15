# FPGA Explorer Development Board

**An Intel Cyclone 10 LP FPGA development board with Ethernet, USB, SDRAM, ADC, DAC, UART and an LCD display, all on one board.**

The FPGA Explorer is designed for students, hobbyists and engineers who want to learn FPGA design with real-world peripherals. You don't have to stop at blinking LEDs. You can build UARTs, USB devices, Ethernet stacks, SDRAM controllers, oscilloscopes and signal generators without buying a single add-on module.

This repository holds the hardware documentation for the board: datasheet, schematics, pin assignments and specifications. Example projects are published in separate repositories under this account.

![Board Revision](https://img.shields.io/badge/board%20revision-A1-blue)
![FPGA](https://img.shields.io/badge/FPGA-Cyclone%2010%20LP-0071C5)
![Tools](https://img.shields.io/badge/tools-Quartus%20Prime%20Lite-green)

---

## Contents

- [Board Overview](#board-overview)
- [Specifications](#specifications)
- [Block Diagram](#block-diagram)
- [Hardware Details](#hardware-details)
- [FPGA Pin Assignments](#fpga-pin-assignments)
- [Getting Started](#getting-started)
- [Project Ideas](#project-ideas)
- [Documentation](#documentation)
- [Learn with Our Udemy Courses](#learn-with-our-udemy-courses)
- [Buy the Board](#buy-the-board)

---

## Board Overview

| | |
|---|---|
| **Board name** | FPGA Explorer |
| **Revision** | A1 |
| **Drawing number** | E-200-1001 |
| **FPGA** | Intel (Altera) Cyclone 10 LP, 10CL010YE144C8G |
| **Power** | 5 V from USB |
| **Programming** | JTAG and Active Serial, USB-Blaster compatible programmer included |
| **Design tools** | Intel Quartus Prime Lite Edition (free) |
| **Languages** | VHDL, Verilog |
| **Designed in** | United Kingdom |

---

## Specifications

| Feature | Device | Details |
|---|---|---|
| **FPGA** | Intel Cyclone 10 LP 10CL010YE144C8G | ~10,000 logic elements, 144-pin EQFP, speed grade C8 |
| **SDRAM** | ISSI IS42S16400J-7TL | 64 Mbit (8 MB), 16-bit data bus, 4 banks |
| **Ethernet PHY** | Microchip LAN8742A | 10/100 Mbps, RMII interface, MDIO/MDC management |
| **Ethernet connector** | ARJM11C7-009-AB-EW2 | RJ45 with integrated magnetics and link/activity LEDs |
| **USB-UART bridge** | FTDI FT230XS | USB to serial, on its own USB-B connector |
| **USB 2.0 device port** | Direct to FPGA | Second USB-B connector wired to FPGA I/O, with a 1.5 kΩ D+ pull-up for Full-Speed (12 Mbit/s) |
| **ADC** | TI ADS7039 | 10-bit SAR ADC, SPI interface |
| **ADC input buffer** | Microchip MCP6486 | Op-amp buffered analogue input |
| **DAC** | Microchip MCP48FVB21 | 12-bit single-channel DAC, SPI interface |
| **Display** | LCD-S401M16KR | 4-digit numeric LCD, 4 common lines × 8 segment lines, driven directly by the FPGA |
| **Configuration flash** | Winbond W25Q16JV | 16 Mbit SPI flash, so the FPGA configures itself at power-up |
| **Clock** | 25 MHz oscillator | Main system clock |
| **User LEDs** | 2 × green | Active-high via 330 Ω |
| **User buttons** | 2 × push button | With pull-up resistors |
| **Test input** | 10 kΩ potentiometer | For instant ADC testing |
| **Regulators** | TI TLV1117LV | 3.3 V (I/O), 2.5 V (VCCA/PLL), 1.2 V (VCCINT) |
| **ESD protection** | ST USBLC6-4SC6 | On the Ethernet lines |

> ⚠️ **The analogue input accepts 0 V to 3.3 V only. Do not exceed this range.**

---

## Block Diagram

```
                     ┌───────────────────────────────┐
  USB-B ──► FT230X ──┤ UART_TXD / UART_RXD           │
                     │                               ├──► 4-digit LCD (COM[3:0], D[7:0])
  USB-B ─────────────┤ USBD_P / USBD_N               │
                     │                               ├──► SDRAM 8 MB (16-bit)
  RJ45 ──► LAN8742A ─┤ RMII + MDIO/MDC               │
                     │      Intel Cyclone 10 LP      │
  25 MHz OSC ────────┤ CLK                           │
                     │         10CL010YE144          ├──► SPI ──► ADC (ADS7039) ◄── Analogue in / Pot
  Buttons x2 ────────┤                               ├──► SPI ──► DAC (MCP48FVB21) ──► Analogue out
                     │                               ├──► LEDs x2
  JTAG / AS headers ─┤ Config ◄── W25Q16 flash       │
                     └───────────────────────────────┘

  5 V (USB) ──► 3.3 V ──► 2.5 V
                     └──► 1.2 V
```

The first page of the [datasheet](#documentation) has a full graphical block diagram.

---

## Hardware Details

### FPGA
The board uses the **Intel Cyclone 10 LP 10CL010YE144C8G**. It has around 10,000 logic elements, embedded memory blocks, 18×18 multipliers and PLLs. That is plenty for UART, SPI, Ethernet, USB and SDRAM controller designs, and for small soft-core processor systems. All I/O banks run at **3.3 V**.

### Clocking
- A **25 MHz oscillator** drives FPGA pin 89 (CLK6). Use the on-chip PLLs to generate any other frequencies you need.
- The Ethernet PHY's 50 MHz RMII reference clock (`ETH_CLK_50MHz`) connects to FPGA pin 39.

### Ethernet
The **LAN8742A** PHY connects to the FPGA over **RMII**: 2-bit TX/RX data, `TX_EN` and `CRS_DV`, clocked at 50 MHz. The **MDIO/MDC** management interface also goes to the FPGA, so you can read and configure the PHY registers. The RJ45 jack has integrated magnetics, and its link/activity LEDs are driven by the PHY.

### USB-UART
An **FTDI FT230X** converts USB to a 3.3 V UART. It appears on your PC as a standard virtual COM port, so you can talk to it from any terminal program. The FT230X is powered from the USB connector.

### USB 2.0 Device Port
The second USB-B connector goes **directly to the FPGA** (`USBD_P` / `USBD_N`). A 1.5 kΩ pull-up on D+ identifies the board as a **Full-Speed** device. You implement the USB device entirely in logic, such as a CDC virtual COM port.

### SDRAM
An **ISSI IS42S16400J** 64 Mbit SDRAM (8 MB, 16-bit wide) gives your designs a large buffer for ADC captures, frame data or soft-processor memory. The full address, bank, data, mask and control buses connect to the FPGA.

### ADC and DAC
The **ADS7039** ADC and the **MCP48FVB21** DAC share one SPI bus (`SPI_SCLK`) and have separate chip selects. An **MCP6486** op-amp buffers the ADC input, and an on-board **10 kΩ potentiometer** lets you test the ADC straight away.

### LCD
The **4-digit numeric LCD** is driven directly by FPGA I/O, using 4 common lines and 8 segment lines. Generating the multiplexed, AC-coupled LCD drive waveform is a great intermediate FPGA exercise.

### Configuration
- **JTAG header** (10-pin): programs the FPGA directly over SRAM, and supports **SignalTap** on-chip logic analyser debugging.
- **Active Serial header** (10-pin): programs the **W25Q16JV** configuration flash, so your design loads automatically at power-up.
- Both headers use the standard Intel 10-pin pinout and work with the included **USB-Blaster compatible programmer**.

### Power
The board runs from **5 V supplied over USB**. Three TLV1117LV LDOs generate:

| Rail | Use |
|---|---|
| 3.3 V | FPGA I/O banks, peripherals |
| 2.5 V | FPGA VCCA (analogue / PLL supply) |
| 1.2 V | FPGA VCCINT (core) |

---

## FPGA Pin Assignments

All I/O are 3.3 V. Use the **3.3-V LVTTL** (or 3.3-V LVCMOS) I/O standard in Quartus.

### Clock, LEDs and Buttons

| Signal | FPGA Pin | Notes |
|---|---|---|
| `CLK_25MHz` | 89 | 25 MHz oscillator |
| `LED1` | 70 | Green LED |
| `LED2` | 71 | Green LED |
| `SW1` | 68 | Push button |
| `SW2` | 69 | Push button |

### USB-UART (FT230X)

| Signal | FPGA Pin | Notes |
|---|---|---|
| `UART_TXD` | 3 | |
| `UART_RXD` | 7 | |

### USB 2.0 Device Port

| Signal | FPGA Pin |
|---|---|
| `USBD_N` | 1 |
| `USBD_P` | 2 |

### Ethernet (RMII)

| Signal | FPGA Pin |
|---|---|
| `ETH_CLK_50MHz` | 39 |
| `ETH_TX_EN` | 28 |
| `ETH_TX_D0` | 11 |
| `ETH_TX_D1` | 10 |
| `ETH_CRS_DV` | 33 |
| `ETH_RX_D0` | 34 |
| `ETH_RX_D1` | 38 |
| `MDC` | 31 |
| `MDIO` | 32 |

### SPI ADC / DAC

| Signal | FPGA Pin | Notes |
|---|---|---|
| `SPI_SCLK` | 143 | Shared clock |
| `SPI_SDI` | 142 | FPGA → DAC data |
| `SPI_SDO` | 141 | ADC → FPGA data |
| `ADC_CSn` | 138 | ADC chip select (active low) |
| `DAC_CSn` | 144 | DAC chip select (active low) |

### LCD

| Signal | FPGA Pin | | Signal | FPGA Pin |
|---|---|---|---|---|
| `LCD_COM0` | 46 | | `LCD_D0` | 52 |
| `LCD_COM1` | 49 | | `LCD_D1` | 53 |
| `LCD_COM2` | 50 | | `LCD_D2` | 54 |
| `LCD_COM3` | 51 | | `LCD_D3` | 55 |
| | | | `LCD_D4` | 58 |
| | | | `LCD_D5` | 65 |
| | | | `LCD_D6` | 66 |
| | | | `LCD_D7` | 67 |

### SDRAM

| Signal | FPGA Pin | | Signal | FPGA Pin |
|---|---|---|---|---|
| `SDRAM_A0` | 75 | | `SDRAM_DQ0` | 111 |
| `SDRAM_A1` | 74 | | `SDRAM_DQ1` | 106 |
| `SDRAM_A2` | 73 | | `SDRAM_DQ2` | 105 |
| `SDRAM_A3` | 72 | | `SDRAM_DQ3` | 103 |
| `SDRAM_A4` | 112 | | `SDRAM_DQ4` | 101 |
| `SDRAM_A5` | 113 | | `SDRAM_DQ5` | 100 |
| `SDRAM_A6` | 114 | | `SDRAM_DQ6` | 99 |
| `SDRAM_A7` | 115 | | `SDRAM_DQ7` | 98 |
| `SDRAM_A8` | 119 | | `SDRAM_DQ8` | 127 |
| `SDRAM_A9` | 120 | | `SDRAM_DQ9` | 128 |
| `SDRAM_A10` | 76 | | `SDRAM_DQ10` | 129 |
| `SDRAM_A11` | 121 | | `SDRAM_DQ11` | 132 |
| `SDRAM_BA0` | 80 | | `SDRAM_DQ12` | 133 |
| `SDRAM_BA1` | 77 | | `SDRAM_DQ13` | 135 |
| `SDRAM_CLK` | 125 | | `SDRAM_DQ14` | 136 |
| `SDRAM_CKE` | 124 | | `SDRAM_DQ15` | 137 |
| `SDRAM_nCS` | 83 | | `SDRAM_DQML` | 87 |
| `SDRAM_nRAS` | 84 | | `SDRAM_DQMH` | 126 |
| `SDRAM_nCAS` | 85 | | | |
| `SDRAM_nWE` | 86 | | | |

---

## Getting Started

1. **Install Quartus Prime Lite Edition** (free) from Intel, including **Cyclone 10 LP** device support.
2. **Install the USB-Blaster driver.** It is included with Quartus, in the `drivers` folder of your Quartus installation.
3. **Connect the board** to your PC with a USB cable. This powers the board.
4. **Connect the programmer** to the **JTAG** header.
5. **Create a new project** in Quartus targeting device **10CL010YE144C8G**.
6. **Assign pins** using the tables above, or import the pin assignment file from this repository.
7. **Compile and program** using the Quartus Programmer. Select `USB-Blaster` as the hardware, and `JTAG` mode with the `.sof` file.
8. **To make your design permanent**, convert the `.sof` to a `.jic` file for the EPCS/serial flash and program it through JTAG. Alternatively, program a `.pof` through the **Active Serial** header.

---

## Project Ideas

The FPGA Explorer was designed around projects. Here are some you can build:

| Project | Peripherals Used | Level |
|---|---|---|
| LED blinker, counters, button debouncing | LEDs, buttons | Beginner |
| State machines | LEDs, buttons | Beginner |
| LCD numeric display driver | LCD | Beginner–Intermediate |
| Stopwatch / frequency counter | Clock, buttons, LCD | Intermediate |
| UART transmitter and receiver | USB-UART | Intermediate |
| UART-to-USB PC communication | USB-UART | Intermediate |
| SPI master controller | ADC, DAC | Intermediate |
| Digital voltmeter | ADC, potentiometer, LCD | Intermediate |
| DAC signal generator (DDS) | DAC | Intermediate |
| SDRAM controller | SDRAM | Advanced |
| ADC oscilloscope | ADC, SDRAM, UART / USB / Ethernet | Advanced |
| USB 2.0 Full-Speed device (e.g. CDC virtual COM port) | USB port | Advanced |
| Ethernet stack: ARP, ICMP ping, UDP | Ethernet | Advanced |
| Network data logger | ADC, SDRAM, Ethernet | Advanced |
| Soft-core processor system | SDRAM, UART | Advanced |
| Digital signal processing (FIR filters, mixers) | ADC, DAC | Advanced |

Example projects will be published as separate repositories.

---

## Documentation

| Document | Link |
|---|---|
| **Datasheet & schematics (PDF)** | [Download](https://1drv.ms/b/c/8cf56879ebacf464/IQAdOyVUrtt8SJ19jk6y6giFAdXhQ9AgLF0l3qxU9bFjpMI?e=ny4DLe) |
| Cyclone 10 LP device documentation | [Intel website](https://www.intel.com/content/www/us/en/products/details/fpga/cyclone/10/lp.html) |
| Quartus Prime Lite Edition | [Intel download centre](https://www.intel.com/content/www/us/en/software-kit/current/quartus-prime-lite.html) |

---

## Learn with Our Udemy Courses

New to VHDL, or want to build the example projects from scratch? These step-by-step video courses use the FPGA Explorer board, so you can follow along line by line.

| Course | What You'll Learn |
|---|---|
| 🎓 [**Learn FPGA Design With VHDL (Intel/Altera)**](https://www.udemy.com/course/learn-fpga-design-with-vhdl/) | VHDL and FPGA design fundamentals with Intel Quartus. The best place to start if you're new to FPGAs. |
| 🎓 [**Build a USB CDC Device in VHDL – From Scratch on an FPGA**](https://www.udemy.com/course/usb-cdc-device-design-in-vhdl-from-first-principles/) | Design a USB Full-Speed CDC (virtual COM port) device entirely in VHDL, from first principles. |
| 🎓 [**Build an FPGA Oscilloscope with VHDL and C#**](https://www.udemy.com/course/build-an-fpga-oscilloscope-with-vhdl-and-c/) | Capture analogue signals with the onboard ADC in VHDL, and build a C# PC application to display the waveforms. |

---

## Buy the Board

The FPGA Explorer comes with a **USB-Blaster compatible programmer and cable**, so you have everything you need to start straight away.

- 🛒 **Lectronz:** [HeliosArc shop](https://lectronz.com/products/fpga-explorer-development-board-with-byte-blaster)
- 🛒 **eBay (UK):** [FPGA Explorer Development Board](https://www.ebay.co.uk/itm/206586134438)

---

## Licence

Copyright © 2026 HeliosArc.

This project is licensed under the [PolyForm Noncommercial License 1.0.0](https://github.com/HeliosArcProjects/FPGA-Explorer-Development-Board-Hardware/blob/main/PolyForm%20NonCommercial%201.0.0.txt).
You are free to use, study and modify this material for personal, educational and
non-commercial purposes.

**Commercial use requires a licence.** If you'd like to use this material in a commercial
product or project, please contact HeliosArc.

FPGA Explorer is designed in the United Kingdom.
