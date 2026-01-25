# Install boards

Add [ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) and [Bluepad32](https://bluepad32.readthedocs.io/en/latest/plat_arduino/) boards in Arduino IDE:

1. Start **Arduino IDE**
2. Open *File->Preferences...*
3. Append the following URLs (separated by commas ,) to **Additional board manager URLs**
- https://espressif.github.io/arduino-esp32/package_esp32_index.json
- https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
4. Check your workspace directory location - this will be needed for library installation later 
5. Save changes by clicking *OK*

![image](https://github.com/user-attachments/assets/5702069b-9d3d-437f-8aee-06ee26feb425)

Next, install ESP32 and Bluepad32 boards using the Board Manager:

1. Navigate to the Board Manager in the left sidebar
2. Type *"ESP32"* in the search box
3. Install **esp32** *by Espressif*
4. Install **esp32_bluepad32** *by Ricardo Quesada*

![image](https://github.com/user-attachments/assets/50bafbd4-81b5-4a69-9eb4-e609e0fc6d66)

# Install libraries

## ESP32Servo, Adafruit NeoPixel

The [ESP32Servo](https://github.com/madhephaestus/ESP32Servo) and [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) libraries can be installed using Library Manager:

1. Navigate to Library Manager in the left sidebar
2. Type *ESP32Servo* in the search box
3. Install **ESP32Servo** library
4. Repeat same steps for **Adafruit NeoPixel** library

![image](https://github.com/user-attachments/assets/aa6dc308-e1a6-4532-9c4a-696cb389a7f1)

## GeekShield and M5Bluepad

The **GeekShield** and **M5Bluepad** libraries  need to be copied to your workspace manually:

1. Go to your workspace location (you can review it in *File->Preferences...*) and find *libraries* directory
2. Unzip the latest release of [**GeekShield**](https://github.com/pink0D/GeekShield/releases) library to *workspace/libraries* directory
3. Unzip the latest release of [**M5Bluepad**](https://github.com/pink0D/M5Bluepad/releases) library to *workspace/libraries* directory
4. Restart the **Arduino IDE**

![image](https://github.com/user-attachments/assets/7529b17c-482f-48f5-a69e-fdced2d366eb)
![image](https://github.com/user-attachments/assets/23dd356f-4578-444c-92bb-1841dff5a7d1)

# Compile test sketch 

Once you've installed boards and libraries, you can compile a test sketch to check that your Arduino IDE setup is correct.

1. Open **TestBluepad32** example by navigating *File->Examples->GeekShield* (you might need to scroll down the examples menu since the list is usually very long)
2. Select **ESP32 Dev Module** from *Tools->Board->* **esp32_bluepad32**  menu
3. Press **Ctrl+R** or select *Verify/Compile* from *Sketch* menu

**A successful compilation means that now Arduino IDE is ready to upload the sketch to your board**

![image](https://github.com/user-attachments/assets/4e100c4b-59de-4348-8201-3af8bfcf5454)

![image](https://github.com/user-attachments/assets/875e1d91-6703-4795-bdb7-b97f27785158)

![image](https://github.com/user-attachments/assets/38fb8011-2643-4a6e-a25e-3db9fd97328b)

