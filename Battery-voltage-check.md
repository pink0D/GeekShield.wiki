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


