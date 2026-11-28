# Guava Ripeness Classifier

**Check a guava's ripeness and get ideas for what to make with it.**

This Arduino prototype is for people exploring how to sort guavas by ripeness. Place a guava near the gas sensor and press a button; the device labels it unripe, ripe, or overripe, then shows three dish ideas suited to that result. The reading is an estimate based on a sensor threshold, so the project is best treated as an experiment rather than a definitive food-quality test.

## What it does

- **Shows a result at a glance:** A green, yellow, or red LED indicates unripe, ripe, or overripe.
- **Suggests ways to use the fruit:** A 20×4 LCD displays the result and three randomly chosen dish ideas from the matching category.
- **Scans on demand:** A button starts each reading. The display returns to its ready screen after five minutes, and the Serial Monitor shows the raw reading and classification.

## Tech stack

![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)

| Technology | Role |
| --- | --- |
| Arduino Uno or Nano | Runs the sketch and reads the sensor and button. |
| Arduino C++ | Implements the scan, threshold rules, display, and indicators. |
| MQ3 gas sensor | Supplies the analog reading used to estimate ripeness. |
| 20×4 I2C LCD | Displays the result and dish ideas. |

## Build and run

1. Gather an Arduino Uno or Nano, MQ3 sensor, 20×4 I2C LCD, three LEDs (green, yellow, red), a button module, and wiring supplies. Follow the [v7 wiring guide](src/Wiring_Guide.md) for the pin connections.
2. Install the Arduino IDE and a compatible `LiquidCrystal_I2C` library. `Wire` is supplied by the Arduino platform.
3. Open [`src/guava_v7.ino`](src/guava_v7.ino) in the Arduino IDE, select your board and port, and upload it.
4. Allow the MQ3 sensor to warm up, place the guava near it, and press the button to scan. The LCD shows the result and dish ideas; the Serial Monitor can show the raw reading at 9600 baud.

The sketch expects the LCD at I2C address `0x27`. If yours uses a different address, update the constructor near the top of the sketch. See the [wiring guide](src/Wiring_Guide.md) for setup and troubleshooting details.

> **Safety and liability disclaimer:** These guides and sketches are provided for educational purposes. Building, wiring, and operating the system is at your own risk. You are responsible for checking the instructions, components, and local electrical requirements before use. The project author is not liable for injury, property damage, equipment damage, crop loss, or other losses arising from use of this project.

## How classification works

The current `guava_v7.ino` sketch reads the MQ3 sensor on analog pin `A0` once per scan and applies these raw-reading ranges:

| MQ3 reading | Result | LED |
| --- | --- | --- |
| 365 or lower | Unripe | Green |
| 366–449 | Ripe | Yellow |
| 450 or higher | Overripe | Red |

These fixed thresholds were chosen from the measurements in [Guava Ripeness Sensor Data](Data_Sheets.md). The recorded ranges overlap, so a threshold result is not a measured accuracy guarantee. Sensor warm-up, placement, and local conditions can affect readings; recalibrate the thresholds for your own hardware and fruit before relying on them.

Earlier sketches in [`src/`](src/) document experiments with pH and MQ135 sensors. The v7 build and wiring use the MQ3 sensor only.

## License

Released under the [MIT License](LICENSE).
