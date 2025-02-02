# Bill of Materials

[![IMG-9981.jpg](https://i.postimg.cc/QtH8N81b/IMG-9981.jpg)](https://postimg.cc/5YWdnMPY)

1. The PCB (files for PCB production are located in [extras](https://github.com/pink0D/GeekShield/tree/main/extras) directory of the GeekShield repo)
2. ESP32-CAM board
3. ESP32-CAM-MB or any USB-Serial adapter for uploading Arduino code later
4. [Pololu Mini Pushbutton Power Switch](https://www.pololu.com/product/2808)
5. [Pololu DRV8835 Dual Motor Driver Carrier](https://www.pololu.com/product/2135)
6. 2S LiPo battery with high discharge rating
7. Battery connector
8. Power Functions extension cable
9. Superglue
10. 3x6 mm clickable button (tact switch)
11. Pin headers: 2x female 8-pin + 4x female 7-pin + 3x male 5-pin (black, yellow and red for servo pins) + 1x angled female 3-pin
12. Resistors: 1x 2.2kOhm + 1x 7.5kOhm *(see the remark below)*

The resistors are going to be used in the voltage divider so the ESP32 can measure the battery voltage. The absolute maximum voltage on any of ESP32's pins is 3.3V, but its ADC has maximum accuracy even in a more narrow range of values between 0.6V and 2.6V. So here are some guidelines for choosing R1 and R2 values:
- 5 kOhm < R1 + R2 < 10 kOhm (the less current flows through the voltage divider, the better, but total impendance over 10K results in poor ADC accuracy)
- (maximum fully charged battery voltage) * R1 / (R1+R2) **< 2.6V** (note that 2S battery is 8.4V when fully charged, which is higher than normal 7.4V)
-  (minimum discharged battery voltage) * R1 / (R1+R2) **> 1.8V** (this limitation can be ignored, however, if the ESP32 is powered on with a discharged battery, the value below 1.8 can be treated as logical LOW on GPIO0 and the ESP32 will start in bootloader mode, which does not have auto power off functionality so the battery might get permamently damaged)

Recommended values: R1 = 2.2kOhm and R2 = 7.5kOhm

It is also recommended to measure actual values of the resistors using a multimeter before soldering.

# Assembly procedure

### Step 1: Measure actual values of resistors
[![IMG-9934.jpg](https://i.postimg.cc/grJNxJHg/IMG-9934.jpg)](https://postimg.cc/grJNxJHg)

Write down the values measured with a multimeter so you can calculate the voltage divider factor to be used in sketch config later.

### Step 2: Solder pin headers and resistors

[![IMG-9935.jpg](https://i.postimg.cc/fVXHMrfZ/IMG-9935.jpg)](https://postimg.cc/fVXHMrfZ)

Pay attention that the GeekShield logo is located on the bottom side of the PCB

### Step 3: Fix the Power Function connectors

[![IMG-9936.jpg](https://i.postimg.cc/ZCW7MR9W/IMG-9936.jpg)](https://postimg.cc/ZCW7MR9W)
[![IMG-9938.jpg](https://i.postimg.cc/GTHQV7mW/IMG-9938.jpg)](https://postimg.cc/GTHQV7mW)
[![IMG-9939.jpg](https://i.postimg.cc/HcL48ZXr/IMG-9939.jpg)](https://postimg.cc/HcL48ZXr)
[![IMG-9940.jpg](https://i.postimg.cc/BLw5TTBM/IMG-9940.jpg)](https://postimg.cc/BLw5TTBM)

1. First, cut the PF extension cable so you get 2x PF connectors with short wires. The total length of the plug and the wire should be around 4cm
2. Then, strip the wires and tin them (0.5cm stripping length will be enough)
3. Glue the plastic connectors directly onto the PCB:
- put the glue on square stencils which show the places for PF connectors
- put 2x PF connectors in place
- fix them with binder clips so they don't move while the glue is drying
4. Wait some time until the glue gaines enough strength (around 10-15 minutes, depends on kind of used glue)
5. Solder the wires from PF connectors to the pads on the back side of the PCB
- it's easier to solder the inner wires (C1/C2) first, then the outer wires (GND,V+)
- if the stripped outer wires are too close to the inner ones, move them a little bit away with tweezers before soldering
- **make sure there are no short circuits between the wires**

### Step 4: Solder the tact switch

[![IMG-9941.jpg](https://i.postimg.cc/rK4G4t0N/IMG-9941.jpg)](https://postimg.cc/rK4G4t0N)

The button is placed between the PF connectors

### Step 5: Connect the battery

[![IMG-9942.jpg](https://i.postimg.cc/68Nrf5CJ/IMG-9942.jpg)](https://postimg.cc/68Nrf5CJ)
[![IMG-9943.jpg](https://i.postimg.cc/zHghT9BG/IMG-9943.jpg)](https://postimg.cc/zHghT9BG)

1. Solder the battery connector that fits the type of the battery you are going to use
2. If you place the battery directly near the shield, put some kind of adhesive protection on the PCB so the soldered pins don't damage the battery

### Step 6: Final components assembly

While the ESP32-CAM usually comes with pre-soldered pins, you still need to solder pins to the Pololu components (the power button and the motor driver).
When all the components are ready, connect them to the PCB. In order to ensure the correct orientation of components, there are some stencils on the PCB (button location for power switch and GND pin location for motor driver).

[![Geek-Shield](https://i.postimg.cc/064rZchM/Geek-Shield.jpg)](https://postimg.cc/064rZchM)

**Now the GeekShield is ready to download the sketch from Arduino IDE**