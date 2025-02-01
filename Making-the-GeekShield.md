# Bill of Materials

[![Geek-Shield-BOM.png](https://i.postimg.cc/GtSvSjvj/Geek-Shield-BOM.png)](https://postimg.cc/QK1BF14B)

1. The PCB (files for PCB production are located in [extras](https://github.com/pink0D/GeekShield/tree/main/extras) directory of the GeekShield repo)
2. ESP32-CAM board
3. ESP32-CAM-MB or any USB-Serial adapter for uploading Arduino code *(not shown in the picture)*
4. [Pololu Mini Pushbutton Power Switch](https://www.pololu.com/product/2808)
5. [Pololu DRV8835 Dual Motor Driver Carrier](https://www.pololu.com/product/2135)
6. 2S LiPo battery with high discharge rating
7. Battery connector *(not shown in the picture)*
8. Power Functions extension cable
9. 3x6 mm clickable button
10. Resistors: 1x 2.2kOhm + 1x 4.7kOhm *(see the remark below)*
11. Pin headers: 2x female 8-pin + 4x female 7-pin + 3x male 5-pin (black, yellow and red to distinguish servo pins) + 1x angled female 3-pin *(not shown in the picture)*

The resistors are going to be used in the voltage divider so the ESP32 can measure the battery voltage. The absoulte maximum voltage on any of ESP32's pins is 3.3V, but its ADC has maximum accuracy even in shorter range from 0.6 to 2.6V. So here are some guideline for choosing R1 and R2 values:
- 5 kOhm < R1 + R2 < 10 kOhm (not too much current should flow through the voltage divider, but total impendance over 10K results in very poor ADC accuracy)
- 0.6V < max(fully charged battery voltage) * R1 / (R1+R2) < 2.6 V (note that 2S battery is 8.4V when fully charged, which is higher than nominal 7.4V)

While R1 = 2.2kOhm and R2 = 4.7kOhm result is slightly higher voltage reading on the ESP32 pin, these values are also OK.