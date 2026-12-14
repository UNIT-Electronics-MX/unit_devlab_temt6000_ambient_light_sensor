## **5 Board Operation**

### **5.1 Light Measurement**

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x20` and Device ID `0x0102`. The host writes selector `0x80` and reads two bytes after a 5 ms processing interval. The low byte arrives first. The ADC updates approximately every 20 ms and returns values from 0 to 4095.

| Condition or data | Interpretation |
| --- | --- |
| Sensor shaded | Lower photocurrent reduces the voltage across R1. |
| Light level rises | SIG and the averaged ADC value increase. |
| High illumination | Saturation limits the change in output for further increases in light. |

### **5.2 Application Behavior**

A host reporting once per second can use the most recent valid sample. A separate threshold for each switching direction prevents small variations near the transition from toggling the output. Calibration relates the raw reading to illuminance at the installed window.
