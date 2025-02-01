# Install boards

Add [ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) and [Bluepad32](https://bluepad32.readthedocs.io/en/latest/plat_arduino/) boards in Arduino IDE:

![image](https://github.com/user-attachments/assets/f733ccb5-c694-4a9e-8e65-bcb85983ce52)

1. Start **Arduino IDE**
2. Open *File->Preferences...*
3. Append the following URLS (separeted by commas ,) to **Additional board manager URLs**
- https://espressif.github.io/arduino-esp32/package_esp32_index.json
- https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
4. Save changes by clicking *OK*

![image](https://github.com/user-attachments/assets/50bafbd4-81b5-4a69-9eb4-e609e0fc6d66)

Install ESP32 and Bluepad32 boards using the Board Manager:

1. Navigare to the Board Manager in the left sidebar
2. Type *"ESP32"* in the search box
3. First, install **esp32** *by Espressif*
4. Next, install **esp32_bluepad32** *by Ricardo Quesada*

# Install libraries

# Test sketch compilation