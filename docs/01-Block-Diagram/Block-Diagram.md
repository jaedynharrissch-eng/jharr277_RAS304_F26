---
title: Individual Block Diagram
tags:
  - Cliff Detection
  - RAS304
---

## Overview

The Cliff Detection Subsystem is designed to detect elevated
surfaces and potential cliff hazards using two TCRT5000
reflective infrared sensors and a PIC18F57Q43 Curiosity Nano
microcontroller.

The subsystem measures reflected infrared light, processes
analog voltage readings, and provides visual feedback
through debugging LEDs.

## Power Source

- 3S Li-ion battery (9–12.6 V) or 9 V bench adapter
- J1 barrel jack
- Input fuse protection
- LM2940CT-5.0 voltage regulator
- Regulated 5 V power supply
- USB connection for programming and debugging
- Common ground connection

## Microcontroller

**Microchip PIC18F57Q43 Curiosity Nano**

| Pin | Function |
|---|---|
| RA0 | Left TCRT5000 analog input |
| RA1 | Right TCRT5000 analog input |
| RA5 | Yellow debugging LED |
| RA6 | Red debugging LED |
| RA7 | Debugging pushbutton |
| VTG | External target power |
| GND | Common ground |

## Sensors

The subsystem uses two TCRT5000 reflective infrared sensors.
Each sensor contains an infrared LED and a phototransistor.

The infrared LEDs receive power through 220 Ω
current-limiting resistors.

The phototransistors produce analog voltage signals based
on the amount of reflected infrared light detected.

The microcontroller reads these signals through RA0 and RA1
using its 12-bit analog-to-digital converter (ADC).

## Block Diagram

```mermaid
flowchart TD
    A["External Power Supply"] --> B["J1 Barrel Jack"]
    B --> C["Fuse Protection"]
    C --> D["LM2940CT-5.0 Regulator"]
    D --> E["Regulated 5 V Supply"]

    E --> F["Left TCRT5000"]
    E --> G["Right TCRT5000"]
    E --> H["PIC18F57Q43 Curiosity Nano"]

    F -->|RA0 Analog Input| H
    G -->|RA1 Analog Input| H

    H -->|RA5| I["Yellow Debug LED"]
    H -->|RA6| J["Red Debug LED"]

    K["Debug Pushbutton"] -->|RA7| H

    H --> L["USB Serial Monitoring"]
    H -.-> M["USART1 - Not Tested"]

    style H fill:#172554,stroke:#5271ff,color:#ffffff
    style I fill:#423608,stroke:#eab308,color:#ffffff
    style J fill:#450a0a,stroke:#ef4444,color:#ffffff
    style M stroke-dasharray:5 5
```

## Functional Description

Power enters the subsystem through the J1 barrel jack,
passes through fuse protection, and is regulated to 5 V.

The two TCRT5000 sensors emit infrared light and detect
reflections from the surface underneath the robot.

The PIC18F57Q43 reads the analog voltage signals through
RA0 and RA1. The 12-bit ADC converts these signals into
digital values ranging from 0 to 4095.

The software compares the sensor readings against calibrated
voltage thresholds to determine safe and unsafe conditions.

The yellow and red LEDs provide visual feedback during
individual subsystem testing.

USB serial monitoring through PuTTY displays ADC values,
calculated voltages, and sensor detection status.

## Communication Interface

USART1 was intended for external communication.
However, USART1 communication was not tested during
individual subsystem validation.

## Physical Implementation

![Individual Cliff Detection Prototype](Screenshot2026-12-14221557.png)

The physical prototype consists of the fabricated Cliff
Detection PCB, PIC18F57Q43 Curiosity Nano, external
TCRT5000 sensors, resistors, debugging LEDs, and jumper wires.

The sensors were connected using a breadboard to allow
hardware troubleshooting, voltage measurements, and
individual sensor calibration.

## Individual Testing

Individual subsystem testing focused on:

- Analog voltage measurements
- ADC functionality
- Infrared sensor response
- Safe and unsafe detection thresholds
- LED debugging outputs
- USB serial monitoring through PuTTY

USART1 communication was not validated.
