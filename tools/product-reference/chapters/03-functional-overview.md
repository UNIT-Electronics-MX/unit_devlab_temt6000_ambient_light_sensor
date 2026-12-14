## **3 Functional Overview**

The UNIT ATOM TEMT6000 combines an ambient-light phototransistor with an
onboard controller. The module provides two ways to observe light level:
digital readings over I2C and direct access to the analog sensor signal at
`SIG`.

The TEMT6000 itself is an analog device. The onboard controller samples its
output, applies the selected averaging, and provides the latest raw reading
through DevLab Device Protocol (DDP) v1.0.

### **3.1 Functional Block Diagram** {.section-page}

![](../assets/block_diagram.png){width=6in}

**Figure 3.1 — Functional signal and control paths.** Ambient light changes the
TEMT6000 output. The signal is available at `SIG` and is also acquired by the
controller ADC for access over I2C.

### **3.2 Operating Modes**

| Mode | Connection | User-visible result |
|---|---|---|
| Digital I2C | `VCC`, `GND`, `SDA`, and `SCL` | Averaged 12-bit raw light reading through DDP |
| Direct analog | `VCC`, `GND`, and `SIG` | Light-dependent voltage for a host ADC or measurement instrument |

Both modes observe the same sensor path. An I2C read returns the latest
available sample; it does not trigger a new light measurement. The direct
analog output may be used independently for development, comparison, or
application-specific calibration.

### **3.3 Digital Light Measurement**

The onboard ADC produces an unsigned 12-bit value. A higher value represents a
higher sensor output under the actual supply, optical, and mechanical
conditions.

| Measurement property | Value |
|---|---:|
| ADC resolution | 12 bits |
| Raw output range | `0..4095` |
| Response format | Two bytes, `[LSB, MSB]` |
| Update interval | Approximately 20 ms |
| Selectable averaging | 1, 4, 8, 16, or 24 samples |

The averaging setting controls the balance between response speed and
stability:

| Samples | Approximate time for a completely new average | Typical use |
|---:|---:|---|
| 1 | 20 ms | Fast changes |
| 4 | 80 ms | Low-latency smoothing |
| 8 | 160 ms | General monitoring |
| 16 | 320 ms | Stable ambient-light monitoring |
| 24 | 480 ms | Maximum available smoothing |

For response-time checks, use a repeatable illumination step and record the
time until the reading settles. The averaging window controls how long old
samples remain in the result. A shorter host poll interval can observe the
intermediate samples, but it does not make the controller acquire them faster.

The result is a relative ADC reading, not a calibrated lux measurement.
Quantitative lux measurements require calibration in the final enclosure and
optical arrangement.

### **3.4 I2C Communication Model**

The I2C host always initiates communication. The 7-bit I2C address selects the
module, while the one-byte DDP selector identifies the requested function.
These are independent values.

![](../assets/ddp_operation.png){width=6in}

**Figure 3.2 — DDP command and response over I2C.** The host writes one DDP
selector, issues STOP, waits 2–5 ms, and then reads the documented number of
response bytes. The host acknowledges intermediate bytes and sends NACK after
the final byte.

| Communication property | Value |
|---|---|
| Factory 7-bit address | `0x20` |
| Configurable address range | `0x08..0x77` |
| I2C clock | 100 kHz to 400 kHz |
| Delay before response read | 2–5 ms; use 5 ms conservatively |
| Byte order for multi-byte values | Little endian |
| Supported response lengths | 1, 2, or 4 bytes, depending on the selected function |

The host uses the 7-bit address `0x20`. Values `0x40` and `0x41` are the
shifted write/read address bytes visible on the bus, not the 7-bit address used
by typical host APIs.

### **3.5 User-Accessible DDP Functions** {.section-page}

| User function | DDP selector | Result |
|---|---:|---|
| Identify the module | `0x00` | Device ID `0x0102` |
| Read protocol version | `0x04` | DDP version 1.0 |
| Read active I2C address | `0x20` | Current 7-bit address |
| Change I2C address | `0x21` | Stores and applies a new address in the valid range |
| Restore factory configuration | `0x23` | Restores default configuration; reset required |
| Read ambient-light data | `0x60` or `0x80` | Latest two-byte 12-bit raw sample |
| Set ADC averaging | `0x62` | Selects 1, 4, 8, 16, or 24 samples |
| Read ADC averaging | `0x63` | Returns the active averaging setting |
| Turn `BUILTIN` off/on | `0xA0` / `0xA1` | Drives the built-in indicator LOW/HIGH |
| Pulse `BUILTIN` | `0xA2` | Starts a non-blocking timed pulse |
| Set/read pulse time | `0xA3` / `0xA4` | Uses 1–40 units of 25 ms |

The I2C address, averaging selection, and pulse duration are retained after a
power cycle. Changing a stored value should be an occasional configuration
operation rather than part of the normal measurement loop.

### **3.6 Built-In Indicator**

The built-in status indicator is controlled through the DDP actuator
functions. The `RELAY` commands control the built-in indicator.

The pulse duration is configurable from 25 ms to 1000 ms in 25 ms steps. A
timed pulse runs without interrupting light measurements or I2C communication.

### **3.7 Physical Interface Notes** {.section-page}

The `SIG` contact provides direct access to the analog sensor path. A high-impedance input minimizes loading. The external ADC range must accommodate the maximum signal voltage in the application.

The PCB provides three I2C connection positions carrying `GND`, `VCC`, `SDA`,
and `SCL`: one connector is populated by default and two horizontal positions
are provided for optional 4-pin, 1.00 mm-pitch JST/Qwiic-compatible
connectors. All three positions access the same I2C bus.

The I2C connection points share signals with the controller's factory
programming and debugging interface; there is no separate user-accessible SWD
connector. Programming, debug, and reset functions are reserved for
manufacturer programming and factory diagnostics, not user firmware
replacement.

Opening the signal link isolates the ADC input. SDA and SCL remain connected to the controller. Link changes require power removal.

### **3.8 Light Signal Integration**

The TEMT6000 output appears at `SIG` as an analog voltage and, with the I2C bridge closed, as the averaged 12-bit DDP sample. Both readings increase with illumination. Compare the two at stable light levels before evaluating step response.

#### **3.8.1 Correlating Direct and I2C Measurements**

| Test | Direct SIG observation | I2C observation |
| --- | --- | --- |
| Stable dark and bright conditions | A high-impedance input measures both steady levels. | The settled count rises as light increases. |
| Repeatable change in illumination | The voltage step marks the start of the response. | The averaging window determines the settling time. |
| Change in averaging setting | Verify the fixture and light are unchanged. | Compare settling and noise rather than one immediate sample. |
| Clamp or saturation check | Look for voltage near an endpoint. | Check whether counts stay near 0 or 4095 across different light levels. |
| Enclosure check | Window geometry affects the light reaching the sensor. | The final optical assembly determines the switching thresholds. |

The supply voltage, sensor orientation, averaging window and optical conditions define the measurement.

#### **3.8.2 I2C Bridge and the ADC Path**

The normally closed solder bridge connects the sensor output to the controller ADC input. Opening it affects only the ADC path; `SIG` remains connected to the TEMT6000.

| Configuration | Direct SIG | I2C implication |
| --- | --- | --- |
| Bridge closed (factory) | Available | The controller samples the sensor and DDP readings follow the light level. |
| Bridge open | Available | The DDP reading no longer follows the sensor, even if the module still acknowledges on the bus. |
| Using both readouts | Common ground and a high-impedance host input | Compare settled values before comparing transient timing. |

A changing SIG voltage alongside a fixed DDP value can indicate an open ADC link. Continuity testing requires power removal.

### **3.9 Host Application Behavior**

#### **3.9.1 Polling, Averaging, and Thresholds**

The controller updates its sample approximately every 20 ms, independently of host reads. The averaging window controls response time. The polling interval controls the reporting rate.

| Application need | Averaging | Host policy |
| --- | --- | --- |
| Fast detection of light changes | 1 or 4 samples | Short windows preserve rapid changes but pass more noise. |
| General monitoring | 8 or 16 samples | The host can report once per second as in Chapter 5. |
| Threshold switching, such as day/night | 16 or 24 samples | Use separate on and off thresholds and require the condition for several consecutive samples. |
| Artificial lighting | 16 samples | Noise under the installed lights determines the threshold margin. |

The switching thresholds depend on the measured counts in the final enclosure. Hysteresis separates the two switching levels.

#### **3.9.2 Handling Invalid Reads**

A DDP read reports whether a new sample was obtained. Only a successful transfer supplies a valid sample. A failed read must not be interpreted as darkness.

| Event | Application handling |
| --- | --- |
| Valid sample | The host updates the threshold state. |
| Invalid sample | The host logs the error and preserves the last valid value. |
| Read stream recovers | Wait for a complete averaging window before re-evaluating thresholds. |
| Repeated failures | After a limited number of retries, the host recovers the bus and verifies Device ID `0x0102`. |
| Valid sample at `0` or `4095` | An endpoint reading can indicate obstruction or saturation. |

The host records communication failures separately from light readings so that a failed transfer cannot appear as darkness.

### **3.10 Bench Verification**

#### **3.10.1 Light Response Acceptance Check**

The comparison uses the same stimulus for both paths with the I2C bridge closed.

| Step | Stimulus | Expected result |
| --- | --- | --- |
| 1 | The host reads the DDP identity. | Device ID `0x0102` is reported at `0x20`. |
| 2 | The sensor is shaded. | `SIG` voltage and raw count settle at their lowest values in the sequence. |
| 3 | The sensor receives steady room light. | Both readings rise and settle. |
| 4 | Illumination increases further. | Both readings rise further without remaining fixed at `4095`. |
| 5 | The averaging window increases from 1 to 16 samples under the conditions of step 3. | Settling takes longer and sample-to-sample noise decreases. |
| 6 | Power is restored after shutdown. | Address, averaging, and pulse time are retained. |

Separate checks of the supply, signal path and DDP identity help isolate a fault.

#### **3.10.2 Diagnostic Measurements**

Each measurement pairs the optical condition with the corresponding I2C result. Timestamps reveal the effects of filtering and polling.

| Record | What to include |
| --- | --- |
| Module and host | UE0098 schematic revision, host board, bus pins, and clock. |
| Electrical path | Supply level, common ground, bridge state, and `SIG` measurement. |
| DDP path | Configured address, observed Device ID, firmware version, raw value, and success status. |
| Measurement settings | Averaging, poll interval, and any host filtering or thresholds. |
| Optical conditions | Light source, distance, sensor orientation, and enclosure window. |

Chapter 5 describes the expected response during normal operation.
