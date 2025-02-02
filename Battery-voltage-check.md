# Basic battery voltage measurement

Once you've assembled the GeekShield, it is recommened to check the actual factor of voltage divider used for battery voltage monitoring.

1. Open the **TestVoltage** example from *File->Examples->GeekShield->*
2. Upload the sketch to your board
3. Attach the multimeter leads to + and - pins of servo connectors, which directly expose the battery voltage. To make the measurement procedure more safe, do not connect the leads directly to the pins, instead, use jump wires.
4. Power on the GeekShield
5. Use the voltage reading by ESP32 and the value shown by multimeter to calculate the actual voltage divider factor.
6. Write down this factor and use it as **batteryAdcScale** configuration parameter in all sketches that you upload to the GeekShield

Example calculation:
- ESP32 reading = 2.004V
- measured battery voltage = 7.1V
- batteryAdcScale = 7.1 / 2.0004 = 3.54

[![IMG-9984.jpg](https://i.postimg.cc/HW8YfLpW/IMG-9984.jpg)](https://postimg.cc/dDvcCwkg)

# (Optional) Advanced calibration

The ESP32's ADC is factory calibrated, so **normally you do not need to do the procedure described below**, and battery discharge protection will still function on your GeekShield.

However in some cases additional processing of ADC values is required. Though this calibration method does not make the measurements much more accurate (especially when not using a certified multimeter), it can be used to estimate the ADC accuracy of your ESP32.

1. Use a breadboard to build a circuit as shown in schematic below
TODO: add wiring diagram
2. Connect your ESP32 to computer with USB-Serial adapter and upload **TestVoltage** example 
3. Use 1xAAA and 2xAAA battery holders with **NiMh** batteries as reference voltage sources and compare the values read by ESP32 and by multimeter
4. If you use **GPIO0** pin for reading voltage value (like the GeekSheild does), then the battery holder positive lead should be connected only after ESP32 startup. Otherwise 1.2V (1xAAA NiMH battery voltage) can be treated as logical LOW and the ESP32 will start in bootloader mode.

These values can be used as an alternative way to calibrate ESP32's ADC readings. To enable this, set the following configuration parameters in **GeekShieldConfig**:
- **adcAdditionalCalibration** = true
- **adcV1_true** = the voltage value shown by multimeter for 1xAAA battery
- **adcV1_reading** = the voltage read by ESP32 for 1xAAA battery
- **adcV2_true** =  the voltage value shown by multimeter for 2xAAA batteries
- **adcV2_reading** = the voltage read by ESP32 for 2xAAA batteries

**WARNING: Battery holders expose bare leads which are easily short cut**

[![IMG-9945.jpg](https://i.postimg.cc/ZWZNyshJ/IMG-9945.jpg)](https://postimg.cc/ZWZNyshJ) [![IMG-9946.jpg](https://i.postimg.cc/TLZL2C9M/IMG-9946.jpg)](https://postimg.cc/TLZL2C9M)


