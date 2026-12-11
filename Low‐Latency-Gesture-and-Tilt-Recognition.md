# Low-Latency Gesture and Tilt Recognition

## Introduction

Low-latency gesture and tilt recognition is a core capability of modern wearable and assistive electronics. For interactive interfaces such as smartwatches, virtual reality (VR) controllers, and assistive wearables, motion commands must feel instantaneous to the user. VR systems are commonly designed for a motion-to-response delay of about 20 milliseconds (ms) or less [1], so this article adopts 20 ms as its latency budget. Here, latency means the time from the moment the wrist actually crosses the tilt threshold to the moment the Arduino hands the command to its Bluetooth serial port.

Processing motion data directly on an embedded microcontroller (edge processing) is more efficient than sending raw data to a cloud server. A trip to the cloud and back adds network delay that grows with distance (about 175 ms between Canberra and Berkeley in one study [2]), uses more radio power, and fails entirely when the connection drops. Deciding locally is calculated to take around 18 ms (Table 4), and only a one-byte command has to be transmitted.

This article provides a guide to building a low-latency tilt recognition pipeline using the STMicroelectronics LSM6DSL Inertial Measurement Unit (IMU), an Arduino Uno microcontroller, and an HC-05 Bluetooth module. Readers will learn how to configure sensor registers, filter noisy inertial data, design a gesture-driven Finite State Machine (FSM), and add up the end-to-end latency (Basic Arduino programming is assumed).

## Background & Hardware Architecture

Advances in Micro-Electro-Mechanical Systems (MEMS), microscopic mechanical structures etched onto silicon, have produced compact, highly integrated sensors that fit inside battery-powered wearables [3]. The hardware architecture for a wireless gesture node consists of three distinct layers (Figure 1):

- **Sensor layer-** The LSM6DSL [3] combines a 3-axis accelerometer, which measures acceleration in g (1g ≈ 9.81 m/s²), with a 3-axis gyroscope, which measures rotation rate in degrees per second (dps). It talks to the microcontroller over the Inter-Integrated Circuit (I²C) bus, a two-wire serial bus with a clock line (SCL) and a data line (SDA).
- **Microcontroller Unit (MCU) layer-** An Arduino Uno (ATmega328P, 16 MHz) polls the sensor, meaning it asks for data at fixed intervals instead of waiting to be told. It then filters the samples and runs the gesture logic.
- **Wireless layer-** An HC-05 Bluetooth module carries commands to a laptop or phone over a UART (universal asynchronous receiver-transmitter), a simple serial link whose speed is set in baud (bits per second). Because the Arduino classifies gestures itself, it sends short commands, not raw data.

Figure 2 and Table 1 give the wiring. The HC-05 receive pin expects 3.3V, but an Arduino pin outputs 5V, so a voltage divider (1kΩ in series, then 2kΩ to ground) lowers the signal to 5V × 2/3 ≈ 3.3V. Many LSM6DSL breakout boards already include I²C pull-up resistors; check yours before adding any.

<img width="1590" height="471" alt="0bd76471-e56c-4e35-b183-4b7f8f33103f" src="https://github.com/user-attachments/assets/cd2b08d9-e32d-4573-a5f1-5891b3d80a60" />

*Figure 1: Block diagram-The IMU sends samples to the Arduino over I²C; the Arduino filters them, classifies the gesture and sends a one-byte command through the HC-05 to the host.*

<img width="1280" height="440" alt="39889acb-d978-416e-b364-f1ef5a73e49a" src="https://github.com/user-attachments/assets/b888b21d-83fd-4661-9168-ad271b707a82" />

*Figure 2: Wiring diagram for the Arduino Uno, LSM6DSL breakout and HC-05, including the voltage divider on the HC-05 receive line.*

*Table 1: Pin connections.*

| Module pin | Arduino Uno pin | Function |
|---|---|---|
| IMU VCC / GND | 3.3 V / GND | Sensor power and common ground |
| IMU SDA / SCL | A4 / A5 | I²C data and clock |
| HC-05 VCC / GND | 5 V / GND | Bluetooth module power |
| HC-05 TX | D2 | Data into the Arduino (SoftwareSerial receive) |
| HC-05 RX | D3, through the divider | Data out of the Arduino (SoftwareSerial transmit) |

## Core Mechanics & On-Device Filtering

Raw MEMS sensing data is vulnerable to two distinct kinds of interference:

- **Digital bus corruption:** Electrical interference or a loose wire on the I²C lines (SDA and SCL) can damage bits during a transfer, producing one wild sample or freezing the bus.
- **Physical measurement noise:** Even when every transfer is clean, small vibrations and involuntary hand tremor add high-frequency jitter to the readings.

This article focuses on measurement noise, which is handled through register settings and digital filtering, and it prevents bus freezes with a hardware timeout.

### 1. Non-Blocking Polling & Register Configuration

Standard beginner Arduino sketches often rely on blocking delays such as `delay(50)`, which freeze the processor for 50 ms. This already exceeds the 20 ms budget and lets fast motion peaks pass unseen. Instead, `loop()` runs continuously and reads the sensor only when its status register (STATUS_REG, 0x1E) reports a new sample [3]. Before anything else, confirm communication by reading WHO_AM_I (0x0F), which should return 0x6A.

**Register settings:** Writing 0x60 to CTRL1_XL (0x10) and CTRL2_G (0x11) selects a 416 Hz output data rate (ODR), a ±2 g accelerometer range and a ±250 dps gyroscope range [3].

- *Why 416 Hz?* One sample every 1/416 Hz ≈ 2.4 ms captures a 100 ms wrist roll in about 40 samples. Faster rates add I²C traffic with little benefit for hand motion.
- *Why ±2 g?* Each count of the 16-bit output (one LSB, the smallest step) equals 0.061 mg, which resolves tilt to about 0.004° near 30°. The trade-off is saturation: a hard flick can exceed 2 g and clip at the maximum reading of 32,767. Clipped samples still read past our threshold, so tilt detection survives, but the values stop tracking the true acceleration. For vigorous motion, ±4 g (0.122 mg/LSB) gives more leniency at the cost of resolution.

**Bus speed:** Reading the 12-byte block of gyroscope and accelerometer data takes about 1.4 ms at the default 100 kHz I²C clock and about 0.35 ms at 400 kHz, so the firmware raises the clock with `Wire.setClock(400000)`.

### 2. I²C Bus Timeout Protection

In I²C setups, an electrical glitch can leave the sensor holding the SDA line low, which locks up a blocking read. Enabling the hardware timeout with `Wire.setWireTimeout(3000, true)` aborts any transfer that takes longer than 3 ms, and resets the bus. The Arduino documentation warns that a timeout prevents lock-ups but does not fix the cause, and nearby data may be corrupted [4].

### 3. Low-Pass Filtering, Dead Zones, and Hysteresis

To suppress high-frequency hand tremor before any threshold is evaluated, the MCU applies a low-pass filter.

**Exponential moving average (EMA):** A low-pass filter passes slow changes, such as a deliberate tilt, and attenuates fast jitter, such as tremor. The EMA needs one multiply-add per sample and one stored value [5]:

$$x_f[n] = \alpha \cdot x_{raw}[n] + (1 - \alpha) \cdot x_f[n-1]$$

With α = 0.25 at 416 Hz, the −3dB cutoff is about 19 Hz, and the filter delays a slow signal by (1 − α)/α = 3 samples ≈ 7.2 ms. A smaller α smooths more but reacts more slowly, so α sets the trade-off between smoothness and latency.

**Tilt angle:** When the wrist is basically still, gravity is the only acceleration, so the X-axis reading is A_x = 1 g × sin θ and θ = arcsin(A_x / 1 g) [6]. A 30° tilt gives sin 30° = 0.50 g, which is about 8,200 LSB at ±2 g. During fast motion the gravity-only assumption fails, so the state machine also checks the gyroscope.

**Dead zone and hysteresis:** A dead zone is a band around the resting reading in which changes are ignored. Size it from data: log 10 s of a resting wrist, find the largest deviation of the filtered signal, and set the band at 2-3 times that value. We start at ±0.25 g (about ±14.5°), and tune from there. Hysteresis uses two thresholds: the gesture fires at −0.50 g (30°) but releases only when the signal returns above −0.35 g (about 20°). Without it, a wrist held at the boundary flickers between 0.49 g and 0.51 g and triggers repeatedly.

## Gesture-Driven Finite State Machines (FSM) & End-to-End Walkthrough

### 1. FSM States and Transitions

A finite state machine (FSM) is a model that is in exactly one state at a time and changes state only when defined conditions are met. It turns a stream of filtered samples into discrete commands using only a few bytes of memory.

**Gesture definition:** A *tilt-left* gesture is a counter-clockwise wrist roll past 30° (filtered A_x < −0.50 g) that is held briefly without violent shaking (ω_x < 200 dps in magnitude, where ω_x is the gyroscope's X-axis rate). The FSM has three states (Figure 3, Table 2). It uses *debounce*, which means requiring a condition to hold for several consecutive samples before acting, so a one-sample glitch cannot fire a command.

<img width="1280" height="480" alt="2cacd849-40d5-4da9-89c9-9418f00e2408" src="https://github.com/user-attachments/assets/9707c694-1175-406c-bafe-dd9e280f527a" />

*Figure 3: State diagram of the tilt-left FSM.*


*Table 2: State transitions for the debounced, hysteresis-protected tilt-left FSM.*

| State | Action | Exit condition |
|---|---|---|
| IDLE | Poll at 416 Hz; do nothing while the signal stays above −0.50 g | A_x,filt < −0.50 g → TILT_ACTIVE |
| TILT_ACTIVE | Count consecutive samples with A_x,filt < −0.50 g and \|ω_x\| < 200 dps | 3 in a row (7.2 ms) → TRIGGER; A_x,filt > −0.35 g or \|ω_x\| ≥ 200 dps → IDLE |
| TRIGGER | Send the one-byte command 'L' over Bluetooth | A_x,filt > −0.35 g (hysteresis release) → IDLE |

Because −0.50 g lies well outside the ±0.25 g dead zone, the dead zone matters mostly when the same filtered signal also drives a continuous output, such as cursor speed.

### 2. Sample-by-Sample Walkthrough (Wrist Tilt Left)

This example follows one gesture through the filter and the state machine. It is a computed example, not a measurement: the input is an idealized, noise-free wrist roll in which A_x ramps from −0.01 g to −0.56 g over 100 ms and then holds. Samples arrive every 2.404 ms (416 Hz), the EMA uses α = 0.25, and the thresholds are those in Table 2.

The raw ramp crosses −0.50 g at t = 89.1 ms. This is the true threshold crossing; the moment the latency clock starts. The EMA lags the input, thus the filtered value does not cross until sample 41 (98.6 ms, see Table 3). The FSM then enters TILT_ACTIVE, and the debounce counter must reach 3 consecutive samples before the command is issued.

*Table 3: Selected samples from the computed worked example (simulated, not measured).*

| Sample n | Time (ms) | Raw A_x (g) | Filtered A_x (g) | FSM state |
|---|---|---|---|---|
| 0 | 0.0 | −0.010 | −0.010 | IDLE |
| 30 | 72.1 | −0.407 | −0.367 | IDLE |
| 38 | 91.3 | −0.512 | −0.473 | IDLE (raw already past −0.50 g) |
| 40 | 96.2 | −0.539 | −0.499 | IDLE |
| 41 | 98.6 | −0.552 | −0.512 | TILT_ACTIVE (count = 1) |
| 42 | 101.0 | −0.560 | −0.524 | TILT_ACTIVE (count = 2) |
| 43 | 103.4 | −0.560 | −0.533 | TRIGGER, send 'L' |

The command decision is made at t = 103.4 ms, which is 14.3 ms after the true crossing. Adding about 1.4 ms for the I²C read, the compute step and the one-byte UART transmission puts the command on the wire roughly 16 ms after the crossing. Table 4 in the next section gives the budget for a worst-case alignment of the crossing within the sampling period. Figure 4 plots the same trace.

A faster gesture changes the picture. If A_x jumps instantly to −0.56 g instead of ramping, the filtered value needs 8 samples (19.2 ms) to cross −0.50 g, which is why the budget counts the EMA delay explicitly rather than treating the filter as free.

<img width="1280" height="689" alt="2a3dd9b6-fa6c-48e0-91b4-abe3e94b6c28" src="https://github.com/user-attachments/assets/efddddf9-7aa4-4957-abef-4c6d68179819" />

*Figure 4: Raw and EMA-filtered A_x for the simulated wrist-tilt ramp, with the −0.50 g trigger and −0.35 g release thresholds and the trigger point marked (simulated).*

## Latency Analysis

Table 4 adds up each stage for a worst-case alignment, where the threshold crossing happens just after a sample was taken. Bluetooth link latency after the UART is excluded, because it depends on the radio and the host, not on the recognition code.

*Table 4: Latency budget for the worst case (computed from the settings in this article).*

| Stage | Delay (ms) | Source of the delay |
|---|---|---|
| Sampling wait | 2.4 | One 416 Hz period before the next sample |
| EMA filter | 7.2 | (1 − α)/α = 3 samples of low-frequency group delay |
| Debounce | 7.2 | 3 consecutive samples above threshold |
| I²C burst read | 0.35 | 12 bytes at 400 kHz (1.4 ms at 100 kHz) |
| Compute | ~0.1 | Filter, threshold check and FSM update |
| UART transmit | 1.04 | 1 byte (10 bits) at 9600 baud |
| **Total** | **≈18.3** | Under the 20 ms target |

Two design choices keep the total under budget. First, the command is a single byte: sending the 9-byte string "CMD:LEFT\n" (8 characters plus a newline) would cost 9.4 ms at 9600 baud, half of the whole budget. Second, the loop never blocks: a `delay()` call of even 10 ms would add directly to the sampling wait and could consume half the target.

Compared with the roughly 175 ms cloud round trip in the Introduction [2], a local decision that needs no network is far faster, which is why on-device motion classification is used in embedded tools such as Edge Impulse [7] and SensiML [8].

The budget is a calculation, not a measurement. To verify it, set a spare GPIO pin high at the moment the filtered value first crosses the threshold, and low again when the byte is written to the UART. Then, measure the pulse with a logic analyzer or oscilloscope. A second pin driven by a signal generator or a mechanical tilt switch would mark the true crossing.

## Limitations, Applications and Outlook

**Limitations:** The tilt formula assumes that gravity is the only acceleration acting on the sensor. A fast arm swing adds its own acceleration, which is why the gyro check (|ω_x| < 200 dps) rejects shaking, but a slow, smooth swing can still be misread. Hand tremor near the thresholds can also cause false triggers or missed gestures, so the ±0.25 g dead zone and the hysteresis gap should be tuned per user. The design reads one axis only, so it distinguishes left and right tilts, but not more complex gestures. Finally, the numbers in this article are computed from the sensor settings and a simulated input; they have not yet been confirmed on hardware.

**Applications:** Low-latency tilt commands suit wearable controllers, hands-free interfaces and assistive devices, where a user needs an immediate response and cannot rely on a screen. Because the filter and state machine are only a few lines of integer-friendly arithmetic, they run on a small 8-bit microcontroller without significantly draining the battery, which matters for devices worn for long periods.

**Outlook:** Sensor fusion, which combines the accelerometer and gyroscope (ex. with a complementary filter), reduces drift and improves tilt estimates during motion. It complements the simple approach here rather than replacing it. Newer sensors also move the logic into the chip itself: the LSM6DSOX includes up to 16 programmable finite state machines and a machine learning core that can detect events such as absolute wrist tilt without waking the host processor [9]. The same thresholds, hysteresis and debounce logic described here would carry over to that hardware.

## Summary

A wrist-tilt command can be recognized in under 20 ms on a small microcontroller by reading the LSM6DSL at 416 Hz, smoothing with a light EMA filter, and applying a three-state machine with a dead zone, hysteresis and a three-sample debounce. The command is sent as a single byte to keep UART time near 1 ms. The calculated latency budget of about 18.3 ms shows where each millisecond goes, and a GPIO timing test can confirm it on hardware. Thresholds must be tuned per user, and the design works best as a simple building block that can later be combined with gyroscope data or moved into a sensor's built-in state machines.

## References

[1] Varjo Support, "Latency in virtual and mixed reality explained." [Online]. Available: https://support.varjo.com/hc/en-us/latency

[2] B. Varghese, N. Wang, S. Barbhuiya, P. Kilpatrick, and D. S. Nikolopoulos, "Challenges and opportunities in edge computing," arXiv:1609.01967, 2016.

[3] STMicroelectronics, "LSM6DSL: iNEMO inertial module: always-on 3D accelerometer and 3D gyroscope," Datasheet DocID028475, Rev. 6, May 2017. [Online]. Available: https://www.st.com/en/mems-and-sensors/lsm6dsl.html

[4] Arduino, "Wire.setWireTimeout()." [Online]. Available: https://docs.arduino.cc/language-reference/en/functions/communication/wire/setWireTimeout/

[5] R. G. Lyons, *Understanding Digital Signal Processing*, 3rd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2011.

[6] C. J. Fisher, "Using an accelerometer for inclination sensing," Analog Devices, Application Note AN-1057. [Online]. Available: https://www.analog.com/en/resources/app-notes/an-1057.html

[7] Edge Impulse, "Continuous motion recognition." [Online]. Available: https://docs.edgeimpulse.com/docs/tutorials/end-to-end-tutorials/time-series/continuous-motion-recognition

[8] SensiML, "SensiML Toolkit documentation." [Online]. Available: https://sensiml.com/documentation/

[9] STMicroelectronics, "LSM6DSOX: iNEMO inertial module with machine learning core and finite state machine," Datasheet DS12814, Rev. 3. [Online]. Available: https://www.st.com/en/mems-and-sensors/lsm6dsox.html
