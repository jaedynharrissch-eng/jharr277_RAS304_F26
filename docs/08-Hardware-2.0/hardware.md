---
title: Hardware 2.0
tags:
  - Cliff Detection
  - Hardware Revision
  - PCB Design
---

# Hardware 2.0

## Overview

Hardware 2.0 represents the proposed second revision of my
individual Cliff Detection Subsystem. The purpose of this
revision is to improve sensor performance, simplify the
circuit, improve PCB component placement, and increase
the reliability of the subsystem.

These modifications are based on my experience designing,
assembling, programming, and troubleshooting the original
PCB.

## 1. Removal of TCRT5000 Capacitors

The original PCB design included two capacitors associated
with the TCRT5000 reflective infrared sensor circuits.

For Hardware 2.0, I would remove both sensor signal
filtering capacitors to simplify the circuit and improve
sensor response time.

The firmware already implements four-sample ADC averaging
and voltage hysteresis to help reduce fluctuations in
sensor readings.

### Expected Improvements

- Faster sensor response time
- Reduced component count
- Simplified PCB routing
- Reduced manufacturing cost
- Easier assembly and troubleshooting

The voltage regulator and power supply decoupling
capacitors will remain in the circuit.

## 2. Increased Distance Between TCRT5000 Sensors

In the original PCB design, the two TCRT5000 reflective
infrared sensors were positioned relatively close to
each other.

For Hardware 2.0, I would increase the distance between
the two sensors by positioning them closer to opposite
ends of the PCB.

Increasing the distance between the sensors would provide
a wider detection area and allow each sensor to monitor
its respective side of the robot more independently.

### Expected Improvements

- Increased cliff detection coverage
- Improved left and right edge detection
- Reduced potential infrared interference
- Improved independent sensor readings
- Better detection of angled surfaces and edges

The final sensor spacing will depend on the dimensions
of the robot, PCB mounting location, and wheel placement.

## 3. Hardware Comparison

| Feature | Hardware 1.0 | Hardware 2.0 |
|---|---|---|
| Microcontroller | PIC18F57Q43 | PIC18F57Q43 |
| TCRT5000 Sensors | 2 | 2 |
| Sensor Filtering Capacitors | 2 | 0 |
| Sensor Placement | Close together | Farther apart |
| Detection Coverage | Narrower | Wider expected coverage |
| Sensor Filtering | Hardware and software | Software |
| IR Emitter Power | External | External |
| ADC Resolution | 12-bit | 12-bit |
| ADC Averaging | 4 samples | 4 samples |
| Voltage Hysteresis | 20 mV | 20 mV |
| Communication | USART1 | USART1 |

## 4. Proposed Block Diagram

```mermaid
flowchart TD
    A[Power Supply] --> B[5V Voltage Regulator]
    B --> C[PIC18F57Q43 Curiosity Nano]
    B --> D[Left TCRT5000 IR Emitter]
    B --> E[Right TCRT5000 IR Emitter]

    F[Left TCRT5000 Phototransistor] -->|Analog Signal| C
    G[Right TCRT5000 Phototransistor] -->|Analog Signal| C

    C -->|RA5| H[Yellow Warning LED]
    C -->|RA6| I[Red Warning LED]
    C -->|USART1| J[Serial Communication]
```

## 5. Verification Plan

The revised PCB will require additional testing to
determine whether the proposed modifications improve
the overall performance of the subsystem.

The following characteristics will be evaluated:

- Sensor response time without filtering capacitors
- ADC voltage stability
- Infrared interference between sensors
- Maximum reliable detection distance
- Left and right cliff detection coverage
- Detection performance on different surface materials
- Detection performance at angled edges
- USART1 communication
- Overall hardware reliability

The sensor voltage thresholds may require recalibration
after the hardware modifications.

## 6. Conclusion

Hardware 2.0 focuses on simplifying the original circuit
and improving the physical placement of the TCRT5000
reflective infrared sensors.

Removing the two sensor filtering capacitors and
increasing the distance between the sensors are expected
to improve the response and detection coverage of the
Cliff Detection Subsystem.

The proposed Hardware 2.0 design has not yet been
manufactured or tested. Additional testing will be
required to verify the expected improvements.
