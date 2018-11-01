## Features

* Sockel für ein **Mikroprozessor-Board** der Adafruit "feather"](https://www.adafruit.com/feather)-Familie; derzeit getestet mit dem [HUZZAH32 feather](https://www.adafruit.com/product/3619)-Board, aber andere "feather"-Boards sollten mit leichten Anpassungen an der Software auch funktionieren.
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

* 1.0 - Prototyp.
* 1.1 - Änderungen:
  * NeoPixel-Anschluss an Pin #15
  * Pins für 5V und GND im digital I/O (DIO)-Anschluss vertauscht, folgt nun der Buchsenbelegung bei Standard-Servos.

* 1.2 - Änderungen:
  * Weiterer Sockel (J7) für das Neigungskompensierte Kompass-Modul 
    [CMPS12](https://robot-electronics.co.uk/cmps12-tilt-compensated-magnetic-compass.html).
  * Möglichkeit des "current-sensing" für die beiden Gleichstrommotoren über die A/D-Kanäle #6 und #7.
  * Anschlüsse wurden umsortiert um mehr Platz auf der Platine zu schaffen.

### Anschlüsse und Jumper

Anschluss | Beschreibung | MicroPython
--- | --- | ---
**J2** | Wählt aus, ob GPIO32/A7 (ESP32) am I2C-Anschluss oder am DIO-Anschluss (als Kanal #3) zur Verfügung steht |
**J3** | Sockel für ein [5V Step-Up-Spannungsregler](https://www.pololu.com/product/2562)-Modul, mit dem alle 5V-Funktionen des Boards versorgt werden. |
**J4** | Wenn gesetzt, ist GPIO16 (ESP32) mit dem Shutdown-Pin (`shdn`) des 5V Step-Up-Spannungsreglers (J3) verbunden und ermöglicht dem Mikroprozessor die 5V-Geräte auszuschalten. | `RBL_5V_ENAB` pin
**J7** | Sockel für das Neigungskompensierte Kompass-Modul [CMPS12](https://robot-electronics.co.uk/cmps12-tilt-compensated-magnetic-compass.html). |
**LSM303** | Connectors for accelerometer/magnetometer [LSM303](https://www.adafruit.com/product/1247) or other I2C/pin-compatible sensor boards from the [Adafruit FLORA series](https://www.adafruit.com/category/839).
**LiPo** | JST-type Connector for a LiPo, for connector polarity and recommended batteries, see instructions [here](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/power-management) |  |
**I2C** | General purpose I2C connector w/ 5V, digital I/O pin (see also J4), SDA, SCL, 3.3V and ground | `RBL_SCL`, `RBL_SDA` pins
**NP** | Connector for NeoPixel w/ WS2812 controller (5V, ground, data). **Note that version v1.0 of the board uses pin 33 for the data line, which is not compatible with the Micropython `NeoPixel` class. On v1.0 boards, connect the NeoPixel to DIO #3.** | `RBL_NEOPIX` pin
**Motors** | Connector for two DC motors (MA, MB) with up to 1.2A per channel | `RBL_A_ENAB`, `RBL_A_PHASE`, `RBL_B_ENAB`, `RBL_B_PHASE` pins
**Analog-In** | Connector with 8 A/D input channels, each with 5V and ground. **Note that if current sensing is used, channels 6,7 are not available.** | 
**DIO** | Connector with 4 digital I/O channels, each with 5V and ground | 