# GeekShield MK

GeekShield MK is an ESP32 extension board for controlling Mould King modules and GeekServo motors with a Bluetooth gamepad

Features

- Classic bluetooth gamepad support (Dualshock 4, DualSense, Xbox Wireless Controller and many others)
- Direct bluetooth connection (no iOS/Android apps needed)
- Advanced control for Mould King 4.0 and 6.0 power modules
- 6x GeekServo channels with proportional control
- Web application for easy configuration via WiFi, with no coding required
- Ready to use Arduino Library for advanced programming with Arduino IDE

![image](assets/mk/web14.jpg)

# The concept

Mould King 4.0 and 6.0 modules can be controlled either with their bundled controller or with the smartphone app via Bluetooth connection. The concept used here is to connect a bluetooth gamepad to an ESP32, which processes inputs and then acts as a controller for the Mould King module. GeekServos can be additionally controlled by PWM pins.

:warning: Disclaimer :warning:

- only MK-branded modules are supported - other clones use different protocols not yet implemented for Arduino.
- GeekServos are powered directly from MK module, so  each V-pin outputs 7.4V which is higher than the usual 5V for servos. While GeekServos are rated for a maximum of 6V by specification, this does not cause any issues or faults. However, use this setup at your own risk.
- GeekShield MK is a DIY-grade electronic device which did not pass any tests and does not have any kind of certifications. Use it at your own risk.

# Building the GeekShield MK

1. [Making the GeekShield MK](https://github.com/pink0D/GeekShield/wiki/Making-the-GeekShield-MK)
2. [Flashing prebuilt binaries without Arduino IDE](https://github.com/pink0D/M5Bluepad/wiki/Flashing-prebuilt-binaries-without-Arduino-IDE)

# Coding custom sketches

1. [Arduino IDE configuration](https://github.com/pink0D/GeekShield/wiki/Arduino-IDE-configuration)
2. Review the [examples](https://github.com/pink0D/GeekShield/blob/main/examples/GeekShieldMK/GeekShieldMK/GeekShieldMK.ino)
- [TestBluepad32](https://github.com/pink0D/GeekShield/blob/main/examples/GeekShieldMK/TestBluepad32/TestBluepad32.ino) helps understand how to connect a gamepad
- [Profiles](https://github.com/pink0D/GeekShield/tree/main/examples/Profiles) contain some common scenarios for using GeekShield
3. Make your own sketches