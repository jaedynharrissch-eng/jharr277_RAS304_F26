---
title: Updated Power Budget
tags:
  - Cliff Detection
  - Hardware 2.0
  - Power Budget
---

# Hardware 2.0 Power Budget

## Overview

The updated power budget reflects the proposed changes
to the individual Cliff Detection Subsystem.

Hardware 2.0 will remove the two TCRT5000 signal
filtering capacitors and increase the distance between
the reflective infrared sensors.

The infrared emitters will receive power directly from
the regulated 5 V supply through their current-limiting
resistors instead of using microcontroller GPIO pins.

The revised firmware uses two warning LEDs and does
not require a pushbutton.

## 1. Power Supply

- Input voltage: 9–12.6 V
- Voltage regulator: LM2940CT-5.0
- Regulated output voltage: 5 V
- Proposed fuse rating: 750 mA
- Microcontroller: PIC18F57Q43 Curiosity Nano

## 2. TCRT5000 IR Emitter Calculations

Each infrared emitter uses a 220-ohm current-limiting
resistor.

Assumed infrared LED forward voltage: 1.25 V

Current per emitter:

$$
I = \frac{V_{supply}-V_f}{R}
$$

$$
I = \frac{5-1.25}{220}
$$

$$
I = 17.05\text{ mA}
$$

Total current for two infrared emitters:

$$
I_{IR}=2(17.05)=34.10\text{ mA}
$$

Total supply power:

$$
P_{IR}=5(0.03410)=0.1705\text{ W}
$$

## 3. Phototransistor Circuit

Each phototransistor circuit uses a 10k-ohm load
resistor.

The maximum estimated current per circuit is:

$$
I=\frac{5}{10000}=0.5\text{ mA}
$$

Total maximum current:

$$
I_{photo}=2(0.5)=1.0\text{ mA}
$$

Total maximum power:

$$
P_{photo}=5(0.001)=0.005\text{ W}
$$

## 4. Warning LED Calculations

The yellow and red warning LEDs use 1k-ohm
current-limiting resistors.

Assuming a forward voltage of approximately 2 V:

$$
I_{LED}=\frac{5-2}{1000}
$$

$$
I_{LED}=3\text{ mA}
$$

Total current when both warning LEDs are active:

$$
I_{LED,total}=6\text{ mA}
$$

Total power:

$$
P_{LED}=5(0.006)=0.030\text{ W}
$$

## 5. Updated Power Budget Table

| Component | Quantity | Total Current | Total Power |
|---|---:|---:|---:|
| TCRT5000 IR Emitters | 2 | 34.10 mA | 170.50 mW |
| Phototransistor Circuits | 2 | 1.00 mA | 5.00 mW |
| Yellow Warning LED | 1 | 3.00 mA | 15.00 mW |
| Red Warning LED | 1 | 3.00 mA | 15.00 mW |
| Sensor Filtering Capacitors | 0 | 0 mA | 0 mW |
| Pushbutton (Unused) | - | 0 mA | 0 mW |
| PIC18F57Q43 Curiosity Nano | 1 | TBD | TBD |
| External Load Subtotal | | 41.10 mA | 205.50 mW |

## 6. Total External Load

$$
I_{external}=34.10+1.00+6.00
$$

$$
I_{external}=41.10\text{ mA}
$$

$$
P_{external}=VI
$$

$$
P_{external}=5(0.04110)
$$

$$
P_{external}=0.2055\text{ W}
$$

## 7. Power Budget Safety Margin

A 25% design margin is applied to the estimated
external current consumption.

$$
I_{margin}=41.10(1.25)
$$

$$
I_{margin}=51.375\text{ mA}
$$

$$
P_{margin}=5(0.051375)
$$

$$
P_{margin}=0.256875\text{ W}
$$

The microcontroller current must be included before
determining the complete system power requirement.

$$
I_{system}=I_{Nano}+41.10\text{ mA}
$$

## 8. Voltage Regulator Power Dissipation

The LM2940CT-5.0 is a linear voltage regulator.

Its approximate power dissipation is calculated using:

$$
P_{loss}=(V_{in}-V_{out})I_{system}
$$

At the maximum input voltage of 12.6 V, the regulator
dissipation from the external circuit alone is:

$$
P_{loss}=(12.6-5)(0.04110)
$$

$$
P_{loss}=0.31236\text{ W}
$$

Actual regulator dissipation will be higher when
microcontroller consumption and regulator ground
current are included.

## 9. Hardware Comparison

| Feature | Hardware 1.0 | Hardware 2.0 |
|---|---|---|
| Sensor Quantity | 2 | 2 |
| Sensor Filtering Capacitors | 2 | 0 |
| Active Warning LEDs | 3 | 2 |
| Pushbutton | Used in original budget | Unused |
| IR Emitter Power | GPIO Controlled | External 5 V |
| Sensor Placement | Close Together | Farther Apart |
| Estimated External Current | 45.04 mA | 41.10 mA |
| Estimated External Power | 225.20 mW | 205.50 mW |

## 10. Expected Improvements

- Reduced component count
- Reduced estimated power consumption
- Simplified PCB routing
- Wider cliff detection coverage
- Reduced microcontroller GPIO loading
- Potentially faster sensor response

Removing the sensor filtering capacitors will not
significantly reduce steady-state DC power consumption.
The estimated power reduction primarily results from
the reduced active LED and pushbutton loads.

## 11. Conclusion

The updated Hardware 2.0 design has an estimated
external current consumption of 41.10 mA and an
external power consumption of 0.2055 W.

With a 25% design margin, the external circuit
requires approximately 51.38 mA at 5 V.

These calculations are theoretical estimates.
Hardware 2.0 has not yet been manufactured or tested.

The actual current consumption must be measured
after assembly to verify the complete power budget.
