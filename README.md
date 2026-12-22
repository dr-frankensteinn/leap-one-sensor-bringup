# LEAP-ONE sensor bring-up

Firmware, wiring notes and test reports for the science sensors of LEAP-ONE, a student team preparing for the European Rover Challenge (ERC).

I wrote this in August 2026 as a member of the team. I'm no longer on the team, so this repository records the state at that time.

**Hardware:** Teensy 4.1 | **Software:** Arduino IDE 2.x, C++ | **Interfaces:** I2C, 1-Wire, analog

## How I worked
Sensors were tested one at a time. Each folder has a short bench guide (`README.md`), and tested sensors also have a full report (`REPORT.md`) and firmware.

## Results
| # | Sensor | Measures | Status, August 2026 |
|---|---|---|---|
| [00](sensors/00_i2c_scan/) | I2C scanner | Finds connected devices | Tool |
| [01](sensors/01_scd41/) | Sensirion SCD41 | CO2, temperature, humidity | **Passed**: 188 samples, 0 failures |
| [02](sensors/02_bme688/) | Bosch BME688 | Temperature, pressure, humidity, gas | Firmware ready, 48 h burn-in not done |
| [03](sensors/03_sen0193_soil/) | DFRobot SEN0193 | Soil moisture | **Passed** and calibrated |
| [04](sensors/04_sen0244_tds/) | DFRobot SEN0244 | Dissolved solids | Partly tested, salt test open |
| [05](sensors/05_ds18b20/) | DFRobot SEN0511 | Soil temperature | Waiting for a resistor |
| [06](sensors/06_sen0165_orp/) | DFRobot SEN0165 | Redox potential | Waiting for parts |
| [07](sensors/07_sen0189_turbidity/) | DFRobot SEN0189 | Turbidity | Waiting for parts |
| [08](sensors/08_mq4/) | DFRobot SEN0129 | Methane | Waiting for parts |
| [09](sensors/09_mq137/) | Soldered 333113 | Ammonia | Datasheet missing |
| [10](sensors/10_ph/) | DFRobot pH probe | pH | Exact model unknown |

## What I learned
- **The datasheet was wrong for our cable.** The SCD41's data and clock wires were swapped compared with Sensirion's document, so the scanner found nothing until I swapped them.
- **Insertion depth can hide soil moisture.** A half-inserted probe reads about midway between air and soil, whatever the water content. It needs a fixed-depth mount.
- **Teensy 4.1 inputs only take 3.3 V.** Every 5 V analog sensor needs a voltage divider. A digital level shifter does not work for analog signals.
- **Check the I2C address first.** Two parts behaved differently from their documentation, so I run the scanner before trusting an address.

## Run a sensor
1. Install Arduino IDE 2.0.4 or later.
2. Add this board manager URL: `https://www.pjrc.com/teensy/package_teensy_index.json`
3. Install the Teensy boards and select **Teensy 4.1**.
4. Open the sketch in the sensor's `firmware` folder and follow the wiring in its `README.md`.

| Sensor | Library |
|---|---|
| SCD41 | `Sensirion I2C SCD4x` and `Sensirion Core` |
| BME688 | `BME680` by SV-Zanshin |
| Analog sensors | None |

Sketches print CSV at 115200 baud. Calibration values belong to one sensor, so recalibrate for yours.
