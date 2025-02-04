# Overview

There are two main options for uploading sketches to ESP32-CAM board

1. **Using ESP32-CAM-MB adapter**. This adapter is usually bundled with ESP32-CAM board orders, so you will not need any additional equipment. However, this option is slower because every time you need to update the sketch for debugging your GeekShield profile, you detach the ESP32-CAM board from the GeekShield first, then attach it to ESP32-CAM-MB, upload the sketch from Arduino IDE, and finally reattach it back to the GeekShield. The only advantage of this option is that the upload process is very straightforward: you just need to select *Sketch->Upload* in Arduino IDE menu.

2. **(RECOMMENDED)** **Using USB-Serial adapter**. This option is more tricky than previous, and it will also require a USB-to-Serial adapter. This adapter can be connected directly to the GeekShield and the ESP32-CAM does not need to be detached from the GeekShield during uploads, so they will take less time. But the main advantage is the ability to use Serial Monitor in Arduino IDE while the GeekShield is powered on. **This greatly helps to debug the board.**

## Option 1. ESP32-CAM-MB adapter

[![IMG-9989.jpg](https://i.postimg.cc/0bWThSWq/IMG-9989.jpg)](https://postimg.cc/0bWThSWq)

Simply attach ESP32-CAM board to the ESP32-CAM-MB adapter and select *Sketch->Upload* in Arduino IDE

## Option 2. USB-Serial adapter

[![IMG-9992.jpg](https://i.postimg.cc/Y4C5xG4h/IMG-9992.jpg)](https://postimg.cc/Y4C5xG4h)

### Installing drivers

This step might not be required. If you plug the adapter to the USB port on your computer and see a new COM-port appear in *Tools->Port* menu in Arduino IDE, then the drivers are already installed. If the COM-port is not listed in Arduino IDE, or you experience other problems while uploading sketches, then the driver installation is required. Specific drivers depend on the type of the adapter you are using. Some common types include:
1. **CH340** based adapters: [driver download link](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them)
2. **CP210x** based adapters: [driver download link](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads) and [instructions](https://learn.sparkfun.com/tutorials/cp2102-usb-to-serial-converter-hook-up-guide/all#driver-installation)

### Connecting USB-Serial adapter to the GeekShield

The GeekShield has a 3-pin connector which is attached to the ESP32's UART0 interface. The USB-Serial adapter should be connected to these pins located under the ESP32-CAM board and marked as RT/TX/GND. Please note that while the USB-Serial adapter has the ability to power the ESP32 (either with 3.3V or 5V) during upload, **no power pins from the adapter should be connected to the GeekShield since it is powered by battery**

The pins between the adapter and the GeekShield should be connected as follows:
- Adapter TX -> GeekShield RX
- Adapter RX -> GeekShield TX
- Adapter GND -> GeekShield GND

### Board setup

Before uploading, check the board setup in *Tools* menu of Arduino IDE:
- **Board**: esp32_bluepad32->ESP32 Dev Module
- **Port**: the port number which your board is connected to
- **PSRAM**: disabled
- leave default values for other parameters

### The upload procedure

To upload the sketch, the ESP32 needs to start in bootloader mode. This is usually done by connecting its **GPIO0** pin to **GND**. To do this, the GeekShield board has a tiny clickable button located between the PF ports. 

1. Make sure the battery is connected to the GeekShield
2. **Power off the GeekShield** (click the Pololu pushbutton for powering on/off)
3. Press **Ctrl+U** or select select *Upload* from the *Sketch* menu in Arduino IDE
4. Wait while the sketch is being compiled and watch the output window in Arduino IDE 
5. When Arduino IDE is starting the upload, you will see **"Connecting...."** line in the output windows, at this moment you need to **quickly** press the buttons on the GeekShield:
- **Press and hold** the clickable button between the PF ports
- **Click and release** the Pololu pushbutton to **power on the GeekShield**
6. If you were quick enough to press the buttons, the ESP32 will start in bootloader mode and the Arduino IDE will begin flashing. **You can release the buttons now**
7. After you see **Hard resetting via RTS pin...** line in the output window, the upload is complete.
8. Restart the GeekShield by powering off an on with the Pololu pushbutton

![image](https://github.com/user-attachments/assets/e8deee0a-9ac2-4ed7-8d8d-932a908e888c)

![image](https://github.com/user-attachments/assets/6e300bc0-6d28-49db-9070-e6ccca46fed3)

![image](https://github.com/user-attachments/assets/f6d1bd84-82d8-46a3-a719-b4207fac6e7a)

### Serial Monitor

You can leave the USB-Serial adapter connected to the GeekShield. Switch to **Serial Monitor** in Arduino IDE to watch the output made by ESP32 while running your sketches.

