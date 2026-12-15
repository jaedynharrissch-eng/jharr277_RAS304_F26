---
title: Resources
tags:
  - Cliff Detection
  - References
  - Datasheets
---

# Resources

## Overview

This page contains the technical resources, component
datasheets, software, and engineering references used
during the development of my individual Cliff Detection
Subsystem for RAS304 Embedded Systems.

## 1. Microcontroller Resources

### PIC18F57Q43

The PIC18F57Q43 microcontroller is responsible for
processing analog sensor readings, controlling warning
LEDs, and transmitting diagnostic information.

- [PIC18F57Q43 Product Page](https://www.microchip.com/en-us/product/PIC18F57Q43)
- PIC18F57Q43 Datasheet — DS40002171
- PIC18F57Q43 Curiosity Nano User Guide — DS40002186

## 2. Sensor Resources

### TCRT5000 Reflective Infrared Sensor

The TCRT5000 uses an infrared emitter and phototransistor
to detect reflected infrared light from a surface.

- [TCRT5000 Datasheet](https://www.vishay.com/docs/83760/tcrt5000.pdf)

The datasheet provides information regarding:

- Forward voltage
- Forward current
- Phototransistor characteristics
- Detection distance
- Electrical specifications
- Component dimensions

## 3. Power Supply Resources

### LM2940CT-5.0 Voltage Regulator

The voltage regulator provides a regulated 5 V supply
to the Cliff Detection Subsystem.

- [LM2940 Datasheet](https://www.ti.com/lit/ds/symlink/lm2940-n.pdf)

The datasheet provides information regarding:

- Input voltage requirements
- Output voltage
- Capacitor requirements
- Maximum output current
- Thermal characteristics
- Power dissipation

## 4. Software and Development Tools

| Software | Purpose |
|---|---|
| MPLAB X IDE | Embedded firmware development |
| MPLAB XC8 | C compiler |
| MPLAB Code Configurator | Peripheral and GPIO configuration |
| KiCad | Schematic and PCB design |
| PuTTY | USART1 serial monitoring and debugging |
| GitHub | Project documentation and version control |
| MkDocs | Project website documentation |
| JLCPCB | PCB manufacturing and DFM verification |

### Software Links

- [MPLAB X IDE](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide)
- [MPLAB XC8 Compiler](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers)
- [KiCad](https://www.kicad.org/)
- [PuTTY](https://www.putty.org/)
- [GitHub](https://github.com/)
- [MkDocs](https://www.mkdocs.org/)
- [JLCPCB](https://jlcpcb.com/)

## 5. Course Resources

- [RAS304 Embedded Systems](https://ras-embedded-systems.pages.dev/304/)
- [PCB Design Assignment](https://ras-embedded-systems.pages.dev/304/individual-assignments/pcb-design/)

## 6. Engineering Concepts

The following engineering concepts were applied during
the development of the Cliff Detection Subsystem:

- Ohm's Law
- Electrical power calculations
- Voltage regulation
- Analog-to-digital conversion
- ADC sample averaging
- Voltage hysteresis
- Infrared reflection
- GPIO configuration
- USART communication
- PCB routing
- Design Rules Checking (DRC)
- Design for Manufacturing (DFM)

## 7. Project Repository

The individual project repository contains the design
documentation, schematic, PCB layout, manufacturing
files, firmware, and proposed hardware improvements.

- [GitHub Repository](https://github.com/jaedynharrissch-eng/jharr277_RAS304_F26)
- [Project Website](https://jaedynharrissch-eng.github.io/jharr277_RAS304_F26/)

## 8. Generative AI Disclosure

OpenAI ChatGPT was used as a supplemental resource
for technical explanations, firmware troubleshooting,
engineering calculations, and documentation formatting.

AI-generated suggestions require independent review
and hardware verification.

- [OpenAI ChatGPT](https://chatgpt.com/)
