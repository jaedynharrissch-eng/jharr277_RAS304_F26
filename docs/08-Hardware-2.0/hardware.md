---
title: Hardware 2.0
tags:
  - Cliff Detection
  - Hardware Revision
  - PCB Design
---

# Hardware 2.0

## Overview

The second revision of the Cliff Detection Subsystem
will focus on improving hardware reliability, simplifying
the circuit, reducing unnecessary components, and
improving sensor performance.

The proposed modifications are based on challenges
encountered during the assembly and debugging of the
original PCB.

## 1. Removal of Sensor Capacitors

The original design included two capacitors associated
with the TCRT5000 reflective infrared sensor circuits.

For Hardware 2.0, I would remove these two capacitors
from the sensor circuits and evaluate the sensor response
without additional hardware filtering.

The firmware already implements ADC sample averaging
and voltage hysteresis to reduce fluctuations in sensor
readings.

### Expected Improvements

- Faster sensor response
- Reduced component count
- Simplified PCB routing
- Reduced manufacturing cost
- Easier troubleshooting

## 2. Future Hardware Improvements

Additional hardware modifications will be documented
as the original design is evaluated.

## 3. Verification Plan

The revised hardware will require testing to verify
sensor response time, voltage stability, detection
distance, and overall reliability.

## Conclusion

Hardware 2.0 represents a proposed improvement to
the original Cliff Detection Subsystem. The revised
design has not yet been manufactured or verified.
