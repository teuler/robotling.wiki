## Features

* Sockel für eine **Mikroprozessor-Board** der Adafruit "feather"](https://www.adafruit.com/feather)-Familie; derzeit getestet mit dem [HUZZAH32 feather](https://www.adafruit.com/product/3619)-Board, aber andere "feather"-Boards sollten mit leichten Anpassungen an der Software auch funktionieren.
* 4x 5V-sichere **digitale I/O-Anschlüsse**, jeder mit 5V-Spannungsversorgung (z.B. für Hobby-Servos).
* 8x 5V-sichere 12-bit **analog A/D-Eingänge**.
* 1x Anschluss für einen [NeoPixel](https://www.adafruit.com/category/168).
* 1x **freier I2C-Anschluss** mit 1x digital I/O, 5V- und 3.3V-Spannungsversorgung
* 1x I2C-Sockel für ein [CMPS12](https://robot-electronics.co.uk/cmps12-tilt-compensated-magnetic-compass.html)-Modul mit einem Neigungskompensierten Kompass.
* 1x I2C-Sockel für ein Sensormodul der [FLORA-Reihe](https://www.adafruit.com/category/839).
* 2x Anschlüsse für **Gleichstrommotoren**, über ein Pololu [DRV8835](https://www.pololu.com/product/2135)-Modul mit  1.2A pro Kanal. Das Board kann optional für "current-sensing" ausgerüstet werden, so dass festgestellt werden kann, ob die Motoren z.B. bloockieren.
* WiFi und/oder Bluetooth je nach verwendeter "feather" und MicroPython-Distribution
* Unterstützt [**MicroPython**](https://micropython.org/)

## Board 
### Versionen

![](https://github.com/teuler/robotling/blob/master/pictures/board_1_2_sm.png)  

* 1.0 - First release.
* 1.1 - Changes:
  * NeoPixel connector at pin #15
  * In DIO connector, pins for 5V and GND exchanged to allow standard servo connectors to fit.

* 1.2 - Changes:
  * Additional connector (J7) for alternative tilt-compensated compass module 
    [CMPS12](https://robot-electronics.co.uk/cmps12-tilt-compensated-magnetic-compass.html).
  * Optional current-sensing for the two motor channels to detect stall and high load. Two of the A/D channels (6,7) 
    are used for this (selectable via jumper).
  * No wires below LSM303 connector.
  * Shuffled connectors around to make more room w/o having to resize the board, e.g. NeoPixel connector is now next to the digital I/O connector.

### Connections

Connector | Description | MicroPython
--- | --- | ---
**J2** | Redirect via jumper GPIO32/A7 (ESP32) either to general purpose I2C connector or to the DIO connector (channel 3) |
**J3** | Connector for a [5V Step-Up voltage regulator](https://www.pololu.com/product/2562) breakout board to supply all 5V onboard and connected devices from the battery. |
**J4** | When jumper is set, GPIO16 (ESP32) is connected to the shutdown (`shdn`) pin of the 5V Step-Up voltage regulator at **J3**, allowing the microprocessor to power-down the 5V board devices. | `RBL_5V_ENAB` pin
**J7** | Connector for tilt-compensated compass module [CMPS12](https://robot-electronics.co.uk/cmps12-tilt-compensated-magnetic-compass.html) |
**LSM303** | Connectors for accelerometer/magnetometer [LSM303](https://www.adafruit.com/product/1247) or other I2C/pin-compatible sensor boards from the [Adafruit FLORA series](https://www.adafruit.com/category/839).
**LiPo** | JST-type Connector for a LiPo, for connector polarity and recommended batteries, see instructions [here](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/power-management) |  |
**I2C** | General purpose I2C connector w/ 5V, digital I/O pin (see also J4), SDA, SCL, 3.3V and ground | `RBL_SCL`, `RBL_SDA` pins
**NP** | Connector for NeoPixel w/ WS2812 controller (5V, ground, data). **Note that version v1.0 of the board uses pin 33 for the data line, which is not compatible with the Micropython `NeoPixel` class. On v1.0 boards, connect the NeoPixel to DIO #3.** | `RBL_NEOPIX` pin
**Motors** | Connector for two DC motors (MA, MB) with up to 1.2A per channel | `RBL_A_ENAB`, `RBL_A_PHASE`, `RBL_B_ENAB`, `RBL_B_PHASE` pins
**Analog-In** | Connector with 8 A/D input channels, each with 5V and ground. **Note that if current sensing is used, channels 6,7 are not available.** | 
**DIO** | Connector with 4 digital I/O channels, each with 5V and ground | 