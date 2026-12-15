---
title: Firmware and Coding
tags:
  - Cliff Detection
  - Embedded Systems
  - Firmware
---

## Overview

The firmware for the Cliff Detection Subsystem was developed
using MPLAB X IDE, the XC8 compiler, and MPLAB Code Configurator
(MCC) for the PIC18F57Q43 Curiosity Nano.

The program continuously monitors two TCRT5000 reflective
infrared sensors to determine whether the surface beneath
the robot is safe or unsafe.

The firmware uses analog-to-digital conversion, voltage
calibration, sensor averaging, hysteresis, LED indicators,
and USART1 serial communication for debugging.

## Pin Configuration

| Pin | Function | Configuration |
|---|---|---|
| RA0 | Left phototransistor | Analog Input |
| RA1 | Right phototransistor | Analog Input |
| RA3 | Unused | Input |
| RA4 | Unused | Input |
| RA5 | Yellow warning LED | Digital Output |
| RA6 | Red warning LED | Digital Output |
| RA7 | Unused | Input |

The infrared emitters are powered externally rather than
through the microcontroller GPIO pins.

## ADC Configuration

- ADC resolution: 12-bit
- ADC range: 0–4095
- Reference voltage: 5 V
- Samples per reading: 4
- Sensor channels: RA0 and RA1

The ADC readings are averaged to reduce fluctuations and
converted into millivolts for comparison against the
calibrated voltage thresholds.

## Sensor Calibration

| Sensor | Unsafe Threshold | Safe Threshold |
|---|---|---|
| Left Sensor (RA0) | Below 1.530 V | At or above 1.550 V |
| Right Sensor (RA1) | Below 2.000 V | At or above 2.020 V |

A 20 mV hysteresis range is implemented for each sensor
to reduce rapid switching between safe and unsafe states.

## LED Indicators

- Yellow LED ON: Left sensor detects an unsafe surface.
- Yellow LED OFF: Left sensor detects a safe surface.
- Red LED ON: Right sensor detects an unsafe surface.
- Red LED OFF: Right sensor detects a safe surface.

Both LEDs are activated for 500 milliseconds during
system initialization.

## USART1 Communication

USART1 is configured to transmit diagnostic information
to a serial terminal using PuTTY.

The diagnostic output includes:

- Raw ADC readings
- Calculated sensor voltage
- Safe or unsafe status
- LED status

Communication with the master controller was not verified.

## Firmware Operation

1. Initialize the microcontroller and MCC peripherals.
2. Configure analog inputs and digital outputs.
3. Perform the startup LED test.
4. Read both reflective infrared sensors.
5. Average four ADC samples from each sensor.
6. Convert ADC values into millivolts.
7. Compare voltages against calibrated thresholds.
8. Update the corresponding warning LEDs.
9. Transmit diagnostic information through USART1.
10. Repeat the detection loop continuously.

## Source Code

The following C code represents the individual Cliff
Detection Subsystem firmware.
