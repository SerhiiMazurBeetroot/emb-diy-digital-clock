# CAI-082-V4 – 4-Digit LED Digital Clock (STC15W408AS + DS1302)

![Project Status](https://img.shields.io/badge/status-assembled%20%26%20running-brightgreen)
![Category](https://img.shields.io/badge/category-embedded%20electronics-blue)
![MCU](https://img.shields.io/badge/MCU-STC15W408AS%20%288051%29-green)
![RTC](https://img.shields.io/badge/RTC-DS1302-lightgrey)

<p align="center">
  <img src="docs/images/display-running.jpg" alt="Assembled clock showing 7:01 on a blue 4-digit 7-segment display" width="600">
</p>

This is a DIY clock kit with a 4-digit blue 7-segment LED display, built around an
**STC15W408AS** (8051-compatible) microcontroller and a **DS1302** real-time clock
with coin-cell backup.

I use this repository to document assembling the **CAI-082-V4** kit, identifying its
components, studying its hardware, and testing and debugging it. It is part of my
embedded development learning journey.

> **Status:** The PCB is fully assembled, mounted in its acrylic case, and keeps time.
> I haven't documented the operating modes, the pin mapping, or the schematic yet.

---

## Contents

- [CAI-082-V4 – 4-Digit LED Digital Clock (STC15W408AS + DS1302)](#cai-082-v4--4-digit-led-digital-clock-stc15w408as--ds1302)
  - [Contents](#contents)
  - [Features](#features)
  - [Photos](#photos)
    - [Assembled and running](#assembled-and-running)
    - [Main PCB – component side](#main-pcb--component-side)
    - [Main PCB – display side](#main-pcb--display-side)
  - [Hardware](#hardware)
    - [PCB identification](#pcb-identification)
    - [Key ICs](#key-ics)
      - [STC15W408AS – microcontroller](#stc15w408as--microcontroller)
      - [DS1302 – real-time clock](#ds1302--real-time-clock)
    - [Bill of materials (by reference designator)](#bill-of-materials-by-reference-designator)
    - [Display board (back side)](#display-board-back-side)
    - [Programming header (P1)](#programming-header-p1)
  - [Hardware architecture](#hardware-architecture)
  - [Credits and disclaimer](#credits-and-disclaimer)
  - [License](#license)

---

## Features

| Feature | Hardware | Status |
| --- | --- | --- |
| Time display (HH:MM) | 4 × 7-segment LED, DS1302 RTC | ✅ Working |
| Timekeeping without main power | DS1302 + 3 V coin cell (BT1) | ✅ Working |
| Time setting | 2 push buttons (S1, S2) | ✅ Working |
| Alarm / beeps | Buzzer driven through a transistor | ✅ Working |

---

## Photos

### Assembled and running

| Display | Inside the case (powered) |
| :---: | :---: |
| ![Display running](docs/images/display-running.jpg) | ![Assembled board inside the acrylic case](docs/images/assembled-in-case-powered.jpg) |

### Main PCB – component side

![PCB component side](docs/images/pcb-front-1.jpg)

*Left to right: DC jack (JK1), coin cell (BT1), buzzer, transistors Q1/Q2, the
STC15W408AS MCU (28-pin DIP), DS1302 RTC (8-pin DIP) with crystal Y1, resistors R1–R8,
and buttons S1/S2. The P1 programming header and the LDR are on the bottom edge.*

### Main PCB – display side

![PCB display side](docs/images/pcb-back-1.jpg)

*The four 7-segment digits DS1–DS4 sit on the opposite side of the PCB from the
components.*

<details>
<summary>More photos</summary>

| | |
| :---: | :---: |
| ![](docs/images/pcb-front-2.jpg) | ![](docs/images/pcb-back-2.jpg) |
| Component side (alternate shot) | Display side (alternate shot) |
| ![](docs/images/pcb-front-white-1.jpg) | ![](docs/images/pcb-front-white-2.jpg) |
| In the case, white background | In the case, white background |

</details>

---

## Hardware

### PCB identification

| Item | Value |
| --- | --- |
| Board model (silkscreen) | `CAI-082-V4` |
| Second PCB marking (display side) | `K1960508S 3118-CAI` |
| Construction | Single board, through-hole parts. Components on one side, display on the other |
| Enclosure | Clear acrylic case |
| Power input | DC barrel jack JK1 (supplied with a USB-to-DC cable, so probably 5 V; check the polarity marking) |

### Key ICs

#### STC15W408AS – microcontroller

| Parameter | Value |
| --- | --- |
| Core | Enhanced 8051, 1T (one clock per instruction cycle) |
| Package | SKDIP-28 (`35I-SKDIP28` on the marking) |
| Flash | 8 KB |
| SRAM | 512 B |
| ADC | 10-bit, multi-channel. Probably reads the LDR (and thermistor, if fitted) |
| Clock | Internal RC oscillator. The board has no crystal for the MCU |
| Programming | Over UART with the STC-ISP tool, through header P1 |
| Supply | About 2.4–5.5 V |

> Check these values against the STC15W4xx datasheet before you use them in firmware.

#### DS1302 – real-time clock

| Parameter | Value |
| --- | --- |
| Package | DIP-8 |
| Interface | 3-wire serial: CE (RST), I/O, SCLK |
| Timekeeping | Seconds, minutes, hours, date, month, day, year, in BCD format |
| Extra | 31 bytes of battery-backed RAM, plus a trickle charger |
| Crystal | 32.768 kHz watch crystal (Y1) |
| Backup | VCC1 pin connected to the 3 V coin cell (BT1) |

DS1302 pinout:

```text
        +---\_/---+
 VCC2  1|         |8  VCC1  (backup battery)
   X1  2|  DS1302 |7  SCLK
   X2  3|         |6  I/O
  GND  4|         |5  CE / RST
        +---------+
```

> ⚠️ **Trickle charger:** BT1 is a standard *non-rechargeable* lithium coin cell.
> Leave the DS1302 trickle charger disabled. It is disabled by default after power-up.

### Bill of materials (by reference designator)

| Ref | Part | Marking / value | Probable role |
| --- | --- | --- | --- |
| — | STC15W408AS | `STC 15W408AS 35I-SKDIP28` | Main controller |
| — | DS1302 | `DS1302` | Real-time clock |
| Y1 | Crystal | 32.768 kHz | RTC time base |
| C1 | Ceramic capacitor | `104` (100 nF) | Supply decoupling |
| C4, C5 | Ceramic capacitors | `22` (22 pF) | Next to Y1 / DS1302 |
| Q1–Q4 | PNP transistors | S8550 | Digit drivers (high side) and/or buzzer driver |
| R1–R8 | Resistors | Check the colour bands | Probably segment current limiting (7 segments + DP) |
| R9–R15 | Resistors | Check the colour bands | Probably transistor base resistors and pull-ups |
| R16 | Resistor | Check the colour bands | Voltage divider with the LDR |
| LDR | Photoresistor | — | Ambient light sensing |
| Glass-bead part (bottom-left) | Orange-banded glass body | Check | NTC thermistor or diode. Needs checking |
| BZ | Buzzer | — | Alarm and key beeps |
| S1, S2 | Tactile switches | — | User buttons (side-mounted) |
| BT1 | Coin-cell holder | 3 V | RTC backup |
| JK1 | DC barrel jack | — | Power input |
| P1 | 4-pin header | VCC / RXD / TXD / GND | UART / ISP programming |
| DS1–DS4 | 7-segment LED digits | Blue | Display |

> I took the "Probable role" column from the PCB layout and photos. It needs
> confirming with a multimeter (continuity) or a traced schematic.

### Display board (back side)

- There are four single-digit 7-segment displays, **DS1–DS4**.
- **DS3 is mounted upside down.** Its decimal point ends up at the *top-left*, and
  together with DS2's decimal point it forms the **colon** between hours and minutes.
  You can see this in the running-display photo (`7.0 1.`). The firmware has to send
  DS3 a rotated segment pattern.
- With four PNP (S8550) transistors, the digits are probably **common-anode** and
  **multiplexed**: one digit is lit at a time, fast enough that all four look lit.
- The leading zero on the hours digit is blanked (`7:01`, not `07:01`).

### Programming header (P1)

```text
 P1:  [VCC] [RXD] [TXD] [GND]
```

You connect a USB-UART adapter to P1 (TX→RXD, RX→TXD, GND→GND) and flash the
STC15 with **STC-ISP** or [stcgal](https://github.com/grigorig/stcgal). The STC
bootloader only runs at **power-on**. That means the MCU has to be power-cycled
after the upload starts.

> ⚠️ Reading the original firmware back is not possible on STC parts. Flashing new
> code **permanently replaces** the factory firmware.

---

## Hardware architecture

```text
   DC jack (JK1) ──► VCC ─────────────────────────────┐
                                                      │
   Coin cell (BT1) ──► DS1302 VCC1                    │
                         │  3-wire (CE, I/O, SCLK)    │
                         ▼                            ▼
   Y1 32.768 kHz ──►  DS1302 ◄──────────────►  STC15W408AS
                                                 │  │  │  │
          ┌──────────────────────────────────────┘  │  │  └──── P1 (UART / ISP)
          │                 ┌───────────────────────┘  │
          ▼                 ▼                          ▼
   Segments a–g, DP    Digit select           ADC: LDR (+ thermistor?)
   via R1–R8           via Q1–Q4 (S8550)      Buttons: S1, S2
          │                 │                 Buzzer (via transistor)
          └──────► DS1–DS4 ◄┘
               (multiplexed)
```

*This is a functional diagram, not an electrical schematic. I'll fill in the exact
pin assignments once I trace the circuit.*

---

## Credits and disclaimer

This project is based on the commercially available **CAI-082-V4** DIY digital clock kit.
The original PCB design, the hardware, and the pre-installed firmware belong to their
respective authors. This repository documents my own assembly, exploration, and testing
of the kit. It is **not** an original hardware design.

## License

The documentation and photos in this repository are licensed under
[CC BY 4.0](LICENSE). The license does not cover the kit's hardware design or firmware.
