## **Description**

The UNIT ATOM TEMT6000 (MPN **UE0098**) converts visible light into a voltage across a 10 kΩ resistor. As illumination increases, the phototransistor supplies more current and the voltage at SIG rises until the circuit reaches saturation.

### **Applications**

- Display backlight control
- Daylight detection
- Logging of relative indoor light levels
- Optical window evaluation

### **DevLab Format Compatibility**

One populated connector and two optional horizontal positions share the same four-pin, 1 mm I2C bus. The direct contacts expose VCC, GND and SIG. A solder bridge connects the analog signal to the controller input.

### **Hardware Features**

- TEMT6000 visible-light phototransistor
- 12-bit acquisition and selectable digital averaging
- Nominal 3.3 V or 5 V supply
- I2C operation at 100 kHz or 400 kHz
- Power and firmware-controlled status indicators

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x20` and Device ID `0x0102`.
