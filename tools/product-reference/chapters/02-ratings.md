## **2 Ratings**

The module operates from a nominal 3.3 V or 5 V supply. The bus and analog input must be compatible with the selected supply.

### **2.1 Recommended Operating Conditions** {.section-page}

| Symbol | Description | Min. | Typ. | Max. | Unit |
|---|---|---:|---:|---:|---|
| `VCC` | Module supply voltage | — | 3.3 or 5 | — | V |
| `VI2C` | I2C logic-high and pull-up voltage | — | `VCC` | — | V |
| `fSCL` | I2C clock frequency | 100 | — | 400 | kHz |

The pull-up voltage follows VCC. A 3.3 V host connected to a 5 V module may require bidirectional level translation. The supply current includes the controller, indicators, pull-ups and sensor load.

### **2.2 Digital Interface and Firmware Characteristics**

| Parameter | Value | Description |
|---|---:|---|
| I2C addressing | 7-bit slave | Valid configurable addresses are `0x08..0x77` |
| Factory I2C address | `0x20` (7-bit) | Pass `0x20` directly to the host I2C library; `0x40` is the 8-bit write address, not the device address |
| Device protocol | DDP v1.0 | Command transaction followed by an exact-length read transaction |
| Logical Device ID | `0x0102` | TEMT6000 identity; independent of the I2C address |
| Firmware / hardware | 1.0 / 1.0 | Current observable controller profile |
| Capability bitmap | `0x000001B9` | I2C configuration, analog input, sensor data, relay, watchdog, and persistent configuration |
| Raw digital sample | `0` to `4095` | 12-bit ADC code returned as an unsigned 16-bit little-endian value |
| ADC update interval | Approximately 20 ms | Background acquisition; an I2C read returns the latest published sample |
| Command processing delay | 2 to 5 ms | Use 5 ms conservatively before reading |
| Parameter write timeout | 250 ms | Parameter must arrive before expiry |

These values describe the currently documented digital behavior. Detailed DDP
commands and transaction sequences are provided in Chapter 3.

### **2.3 Onboard Interface Controller**

The onboard controller acquires the analog output of the TEMT6000 and provides
the processed sensor data through the module's I2C interface. The controller is
not exposed as a general-purpose microcontroller and is not intended for
user programming.

| Feature | Module implementation |
|---|---|
| Internal controller | 32-bit Arm Cortex-M0+ |
| Sensor acquisition | 12-bit ADC |
| User digital interface | I2C |
| I2C addressing | 7-bit addressing |
| Supported I2C clock | 100 kHz and 400 kHz |
| Direct sensor access | Analog `SIG` contact |
| Programming and debugging | Reserved for factory use |

### **2.4 TEMT6000 Maximum Ratings**

These component-level reference ratings describe a TEMT6000 profile. They are
not absolute maximum ratings for the complete module and do not establish
limits for the controller, indicators, pull-ups, connectors, or other board
components.

| Parameter | Symbol | Value | Unit |
|---|---:|---:|---|
| Collector-emitter voltage | `VCEO` | 6 | V |
| Emitter-collector voltage | `VECO` | 1.5 | V |
| Collector current | `IC` | 20 | mA |
| Power dissipation at 25 °C | `PV` | 100 | mW |
| Junction temperature | `Tj` | 100 | °C |
| Component operating temperature | `Tamb` | −40 to +100 | °C |

### **2.5 TEMT6000 Characteristics** {.section-page}

The following component-level reference characteristics apply at 25 °C unless
otherwise noted. They are not guaranteed complete-module performance values.

| Parameter | Test condition | Min. | Typ. | Max. | Unit |
|---|---|---:|---:|---:|---|
| Collector dark current | `VCE = 5 V`, `Ev = 0` | — | 3 | 50 | nA |
| Collector light current | `Ev = 20 lx`, CIE illuminant A, `VCE = 5 V` | 3.5 | 10 | 16 | µA |
| Collector light current | `Ev = 100 lx`, CIE illuminant A, `VCE = 5 V` | — | 50 | — | µA |
| Collector-emitter capacitance | `VCE = 0 V`, `f = 1 MHz`, dark | — | 16 | — | pF |
| Collector-emitter saturation voltage | `Ev = 20 lx`, `IPCE = 1.2 µA` | — | 0.1 | — | V |
| Angle of half sensitivity | — | — | ±60 | — | degrees |
| Peak sensitivity wavelength | — | — | 570 | — | nm |
| Spectral bandwidth at half sensitivity | — | 440 | — | 800 | nm |

### **2.6 Analog Signal Path**

The TEMT6000 analog signal is developed across a 10 kΩ resistor (`R1`) to
ground. The resulting `SIGNAL` net is connected to the controller ADC input and
the external `VCC`/`GND`/`SIG` contacts.

As a first-order estimate, `VSIGNAL ≈ IPCE × 10 kΩ` outside saturation. Applying the typical 100 lx photocurrent from the comparative TEMT6000 data gives an estimated signal of approximately 0.50 V. This calculation is an engineering estimate and must not be interpreted as a guaranteed or calibrated lux output.

### **2.7 Module-Level Characteristics**

The following characteristics are established for the current module
implementation and are described in the preceding sections.

| Characteristic | Current module specification |
|---|---|
| Nominal supply voltage | 3.3 V or 5 V |
| Digital interface | I2C, 7-bit slave |
| Factory I2C address | `0x20` |
| Configurable I2C address range | `0x08` to `0x77` |
| I2C clock frequency | 100 kHz to 400 kHz |
| Sensor acquisition | 12-bit ADC |
| Raw digital output | 0 to 4095 |
| ADC update interval | Approximately 20 ms |
| Command processing delay | 2 to 5 ms |
| Direct analog access | `SIG` contact connected to the TEMT6000 signal path |
| Sensor load resistor | 10 kΩ to GND |

Component ratings apply to individual devices. The nominal operating points above apply to the assembled board.

### **2.8 Electrical Precautions**

A current-limited supply and a common ground protect the module during initial operation. The controller supply must remain at or below 5.5 V. Host inputs must tolerate the actual voltage on SDA, SCL and SIG.

The I2C lines also carry factory programming signals. Programming and reset functions are reserved for manufacturing and service. Connector installation and solder-link changes require the power supply to be disconnected.
