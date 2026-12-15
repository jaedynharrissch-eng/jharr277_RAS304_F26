---
title: PCB Design
tags:
  - Cliff Detection
  - PCB Design
  - Hardware
---

# PCB Design

## Cliff Detection Subsystem

The PCB was designed in KiCad for the individual Cliff
Detection Subsystem. It integrates the PIC18F57Q43
Curiosity Nano microcontroller, TCRT5000 reflective
infrared sensors, power circuitry, status LEDs,
and connectors.

## PCB Layout

![PCB Layout](team101_cad.png)

## Design Specifications

| Parameter | Specification |
|---|---|
| Board Dimensions | 80 mm × 90 mm |
| Copper Layers | 2 |
| Power Trace Width | 1.016 mm |
| Signal Trace Width | 0.2 mm |
| Board Material | FR4 |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Design Software | KiCad |

## Design Rules Check (DRC)

The PCB was checked using KiCad's Design Rules Checker
to identify electrical and physical design violations.

- Errors: 0
- Warnings: 0
- Unconnected Items: 0

![DRC Results](harris_jaedyn_DRC.png)

## Design for Manufacturing (DFM)

The Gerber and drill files were uploaded to JLCPCB's
DFM checker to evaluate manufacturing compatibility.

![DFM Results](harris_jaedyn_DFM.png)

## Manufacturing Files

The ZIP archive contains the Gerber and drill files
required for PCB fabrication.

[Download Gerber and Drill Files](Harris_Jaedyn_Team101_p3.zip)

## Physical PCB Assembly

The manufactured PCB was assembled with the components
required for the individual Cliff Detection Subsystem.

![Assembled Cliff Detection PCB](IMG_4974.jpeg)

*Figure: Hardware 1.0 physical PCB assembly.*

## Hardware Challenges

During assembly and troubleshooting, several areas
were identified for potential improvement.

- Sensor circuit complexity
- Distance between the two TCRT5000 sensors
- Sensor voltage stability
- Component placement
- External power connections for the infrared emitters

## Proposed Hardware Improvements

For the next hardware revision, I would remove the two
TCRT5000 signal filtering capacitors and increase the
distance between the infrared sensors to provide wider
cliff detection coverage.

Additional information is documented on the Hardware 2.0
page.

[Hardware 2.0](../08-Hardware-2.0/hardware.md)

## Verification Status

The PCB was manufactured and assembled. However,
complete subsystem validation and master controller
communication were not verified.

The proposed Hardware 2.0 improvements have not yet
been manufactured or tested.
