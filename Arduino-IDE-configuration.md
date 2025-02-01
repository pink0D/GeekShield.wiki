# Install boards

Add [ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) and [Bluepad32](https://bluepad32.readthedocs.io/en/latest/plat_arduino/) boards in Arduino IDE:

1. Start **Arduino IDE**
2. Open *File->Preferences...*
3. Append the following URLs (separeted by commas ,) to **Additional board manager URLs**
- https://espressif.github.io/arduino-esp32/package_esp32_index.json
- https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
4. Save changes by clicking *OK*

![image](https://github.com/user-attachments/assets/f733ccb5-c694-4a9e-8e65-bcb85983ce52)

Next, install ESP32 and Bluepad32 boards using the Board Manager:

1. Navigate to the Board Manager in the left sidebar
2. Type *"ESP32"* in the search box
3. Install **esp32** *by Espressif*
4. Install **esp32_bluepad32** *by Ricardo Quesada*

![image](https://github.com/user-attachments/assets/50bafbd4-81b5-4a69-9eb4-e609e0fc6d66)

# Install libraries

The [ESP32Servo](https://github.com/madhephaestus/ESP32Servo) library can be installed using Library Manager:

1. Navigate to Library Manager in the left sidebar
2. Type *ESP32Servo* in the search box
3. Install **ESP32Servo** library

![image](https://github.com/user-attachments/assets/aa6dc308-e1a6-4532-9c4a-696cb389a7f1)

The **GeekShield** library needs to be copied to your workspace manually:

1. 


# Test sketch compilation