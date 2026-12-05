---
icon: lucide/compass
---

# LIS3DH Inclinometer

An Adafruit LIS3DH accelerometer mounted to the enclosure floor lets
OpenFlight measure the rig's tilt and compensate the IWR6843's launch-angle
output when the unit is placed on uneven ground.

## At a glance

| Spec | Value |
|------|-------|
| Module | [Adafruit LIS3DH breakout (2809)](https://www.adafruit.com/product/2809), ~$5 |
| Connection | I2C on the Pi — via a Qwiic/STEMMA-QT-to-Dupont cable pushed onto the Pi GPIO header (no soldering), 2 × M2.5 inserts per shell bay |
| Provides | Enclosure pitch/roll for tilt compensation of the angle radar |

## In the build

- **Optional.** Without it, radar tilt must be re-measured every time the rig
  is placed on new ground.
- Sits in one of the shell's three floor bays; mount it level with the
  enclosure floor and connect it through its STEMMA QT socket.
- Axis direction, calibration, and the flags it feeds are documented in the
  archived [LIS3DH inclinometer setup](../legacy/build/inclinometer.md).
