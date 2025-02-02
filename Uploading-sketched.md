# Overview

There are two main options for uploading sketches to ESP32-CAM board

1. **Using ESP32-CAM-MB adapter**. This adapter is usually bundled with ESP32-CAM board orders, so you will not need any additional equipment. However, this option is slower because every time you need to update the sketch for debugging your GeekShield profile, you detach the ESP32-CAM board from the GeekShield first, then attach it to ESP32-CAM-MB, upload the sketch from Arduino IDE, and finally reattach it back to the GeekShield. An advantage of this option is that the upload process is very straightforward: you just need to select *Sketch->Upload* in Arduino IDE menu.

2. **(RECOMMENDED)** **Using USB-Serial adapter**. This option is more tricky than previous, and it will also require a USB-to-Serial adapter. This adapter can be connected directly to the GeekShield and the ESP32-CAM does not need to be detached from the GeekShield during uploads, so they will take less time. But the main advantage is the ability to use Serial Monitor in Arduino IDE while the GeekShield is powered on. **This greatly helps to debug the board.**

## Option 1. ESP32-CAM-MB adapter

[![IMG-9989.jpg](https://i.postimg.cc/0bWThSWq/IMG-9989.jpg)](https://postimg.cc/0bWThSWq)

Simply attach ESP32-CAM board to the ESP32-CAM-MB adapter and select *Sketch->Upload* in Arduino IDE

## Option 2. USB-Serial adapter

[![IMG-9992.jpg](https://i.postimg.cc/Y4C5xG4h/IMG-9992.jpg)](https://postimg.cc/Y4C5xG4h)

### Installing drivers

This step might not be required. If you plug the adapter to the USB port on your computer and see a new COM-port appear in *Tools->Port* menu in Arduino IDE, then the drivers are already installed. If the COM-port is not listed in Arduino IDE, or you experience other problems while uploading sketches, then th driver installation is required. Specific drivers depend on the type of the adapter you are using. Some common types include:
1. **CH340** based adapters: [driver download link](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them)
2. **CP210x** based adapters: [driver download link](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads) and [instructions](https://learn.sparkfun.com/tutorials/cp2102-usb-to-serial-converter-hook-up-guide/all#driver-installation)

### Connecting USB-Serial adapter to the GeekShield

The GeekShield has a 3-pin connector which is attached to the ESP32's UART0 interface. The USB-Serial adapter should be connected to these pins located under the ESP32-CAM board and marked as RT/TX/GND. Please note that while the USB-Serial adapter has the ability to power the ESP32 (either with 3.3V or 5V) during upload, **no power pins from the adapter should be connected to the GeekShield since it is powered by battery**

The pins between the adapter and the GeekShield should be connected as follows:
- Adapter TX -> GeekShield RX
- Adapter RX -> GeekShield TX
- Adapter GND -> GeekShield GND

### The upload procedure
