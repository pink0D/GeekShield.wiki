# Bill of materials

1. PCB for GeekShield MK (files for pcb production: [PCB](https://github.com/pink0D/GeekShield/tree/main/extras/geekshield_mk/pcb), 1.5mm width, 1oz/0.035mm copper)
2. ESP32 DEVKIT V1 (30 pin)
3. 2x 15-pin headers
4. Angled connectors for servo (3x6 pin)
5. FDC-06 connector (DS1018-062BX)
6. Angled push button h=7mm KLS7-TS6606-7.0-180 (TC-0206) 
7. WS2812D D=5mm RGB-LED with DIN-GND-VCC-DOUT pinout
8. Power Functions cable

[![Alt text](assets/pcb/p1.jpg)](assets/pcb/pcb1.jpg)

# Assembly procedure

## Step 1. Prepare components

1. WS2812D pinout must match the PCB layout. DOUT is not used, so it can be cutted, while other contacts should be bended so the LED looks at the side of PCB
2. FDC connector need only 2 contacts to connect the Power Function wire, other contacts should be taken out
3. The Power Function cable should be cut so only the outer wires will go into the FDC connector

[![Alt text](assets/pcb/p2.jpg)](assets/pcb/pcb2.jpg)
[![Alt text](assets/pcb/p3.jpg)](assets/pcb/pcb3.jpg)
[![Alt text](assets/pcb/p4.jpg)](assets/pcb/pcb4.jpg)

## Step 2. Solder components

Pin references are located on the top side of the PCB, and the GeekShield title is on the bottom.

Recommended order for soldering:

1. ESP32 headers
2. Servo pins
3. FDC connector
4. Push button
5. LED

After soldering is done, remove extra length from LED and FDC pins.

[![Alt text](assets/pcb/p7.jpg)](assets/pcb/pcb7.jpg)

## Step 3. Connect the Power Functions cable

The Power Functions wire is clamped in the FDC connector. Before connecting the wires, make sure they match the correct polarity.

[![Alt text](assets/pcb/PFPort.png)](assets/pcb/PFPort.png)
[![Alt text](assets/pcb/p5.jpg)](assets/pcb/pcb5.jpg)
[![Alt text](assets/pcb/p6.jpg)](assets/pcb/pcb6.jpg)

# Mounting

The PCB has holes in the center so it can be fixed on axles and 1/2 bushes.

[![Alt text](assets/pcb/p9.jpg)](assets/pcb/pcb9.jpg)
[![Alt text](assets/pcb/p10.jpg)](assets/pcb/pcb10.jpg)

ESP32 is put on top the PCB according with the pin layout. The USB connector must be on the same side as the LED and the push button.

[![Alt text](assets/pcb/p11.jpg)](assets/pcb/pcb11.jpg)


# Casing

Additionaly, it's possible to make the casing for the controller. Files for 3D-printing: [STL](https://github.com/pink0D/GeekShield/tree/main/extras/geekshield_mk/stl).

The quality of casing greatly depends on the 3D-printer and its settings. Some tuning of provided 3D-models might be needed to achieve good compatibility with brick mounts.

The PCB is put inside the bottom part of the casing (which is not symmetric). Some superglue (Cyanoacrylate) is applied on the top part's edges which is then put onto the bottom part. Leave the casing under pressure for some time to get maximum adhesion.

Finally, add marks for the GVS-pins with a colored pen.

[![Alt text](assets/pcb/p12.jpg)](assets/pcb/pcb12.jpg)
[![Alt text](assets/pcb/p14.jpg)](assets/pcb/pcb14.jpg)
[![Alt text](assets/pcb/p8.jpg)](assets/pcb/pcb8.jpg)

