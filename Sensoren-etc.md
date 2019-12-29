- [AMG88XX](#AMG88XX) - Wärmebildkamera mit 8x8 Pixeln Auflösung
- [GP2Y0A41SK0F](#GP2Y0A41SK0F) - Sharp Infrarot-Distanzsensor (4 - 30 cm)
- [GP2Y0AF15X](#GP2Y0AF15X) - Sharp Infrarot-Distanzsensor (1 - 15 cm)
- [VL6180X](#VL6180X) - "time-of-flight" Distanzsensor
- [Flora LSM303](#LSM303) - Kompass mit Lagesensor (Beschleunigungssensor)
- [Flora LSM9DS0](#LSM9DS0) - Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop)
- [CMPS12](#CMPS12) - Neigungskompensierter Kompass (Beschleunigungssensor/Gyroskop)
- [DotStar FeatherWing](#DotStar) - Anzeige mit 6x12 RGB-LEDs

## Sensoren 

### Kameras

[<img align="right" src="https://cdn-learn.adafruit.com/assets/assets/000/043/014/medium640/temperature_AMG8833.jpg?1498492692" alt="Drawing" width="128"/>](https://cdn-learn.adafruit.com/assets/assets/000/043/014/medium640/temperature_AMG8833.jpg?1498492692)
<a name="AMG88XX"></a> **AMG88XX** - ["GRID-Eye IR 8x8 thermal camera"](https://learn.adafruit.com/adafruit-amg8833-8x8-thermal-camera-sensor?view=all), eine kleine Wärmebildkamera mit 8x8 Pixeln, die als Breakout-Board von Adafruit erhältlich ist.
- Zum Einbinden `"amg88xx"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) hinzufügen und z.B. mittels der Klasse `Camera` in [`camera_thermal.py`](https://github.com/teuler/robotling/blob/master/code/robotling/sensors/camera_thermal.py) verwenden. Achtung: Die diese Klasse (aber nicht der AMG88XX-Treiber) benötigt das externe Modul [`blob`](https://github.com/teuler/robotling/tree/master/code/modules/blob) zur "Objekterkennung" in der MicroPython-Firmware.
- Treiber: [`amg88xx.py`](https://github.com/teuler/robotling/blob/master/code/robotling/driver/amg88xx.py)

### Distanzsensoren

[<img align="right" src="https://cdn-shop.adafruit.com/145x109/164-00.jpg" alt="Drawing" width="128"/>](https://cdn-shop.adafruit.com/145x109/164-00.jpg)
<a name="GP2Y0A41SK0F"></a> **GP2Y0A41SK0F** - Sharp Infrarot-Distanzsensor für den Bereich von 4 - 30 cm; zur Detektion von Hindernissen und Abgründen. 

[<img align="right" src="https://raw.githubusercontent.com/sharpsensoruser/sharp-sensor-demos/master/images/sharp_gp2y0af15x_img.png" alt="Drawing" width="128"/>](https://raw.githubusercontent.com/sharpsensoruser/sharp-sensor-demos/master/images/sharp_gp2y0af15x_img.png)
<a name="GP2Y0AF15X"></a> **GP2Y0AF15X** - kompakterer Sharp Infrarot-Distanzsensor für den Bereich von 1 - 15 cm; zur Detektion von Hindernissen und Abgründen. 

- Ein Sharp-Distanzsensor wird automatisch eingebunden, falls kein anderer Entfernungssensor angemeldet wurde. Den Typ des Sensors - momentan entweder `0` für GP2Y0A41SK0F oder `1` für GP2Y0AF15X - wird in 
[`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) unter `IR_SCAN_SENSOR` festgelegt. Hier muss auch die Nummer des AI-Pins, an den der Sensor angeschlossen ist, unter `AI_CH_IR_RANGING` definiert werden.
- Treiber: [`sharp_ir_ranging.py`](https://github.com/teuler/robotling/blob/master/code/robotling/sensors/sharp_ir_ranging.py)


[<img align="right" src="https://cdn-shop.adafruit.com/970x728/3316-00.jpg" alt="Drawing" width="128"/>](https://cdn-shop.adafruit.com/970x728/3316-00.jpg)
<a name="VL6180X"></a> **VL6180X** - Präziser ["time-of-flight"](https://learn.adafruit.com/adafruit-vl6180x-time-of-flight-micro-lidar-distance-sensor-breakout) Distanzsensor für den Bereich von 0.5 - 20 cm. Der Raumwinkel, in dem gemessen wird, ist kleiner als z.B. der eines Infrarot-Distanzsensors. Daher muss man die Strategie, mit der Hindernisse bzw. Abgründe vor dem Roboter detektiert werden, wahrscheinlich anpassen (z.B. mehr Messpunkte). 

- Zum Einbinden `"vl6180x"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) hinzufügen.
- Treiber: [`vl6180x.py`](https://github.com/teuler/robotling/blob/master/code/robotling/sensors/adafruit_tof_ranging.py)

### Kompass-Module
  
[<img align="right" src="https://cdn-shop.adafruit.com/970x728/1247-00.jpg" alt="Drawing" width="128"/>](https://cdn-shop.adafruit.com/970x728/1247-00.jpg)
<a name="LSM303"></a> **Flora LSM303** - Kompass mit Lagesensor (Beschleunigungssensor). 

- Zum Einbinden `"lsm303"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) hinzufügen.
- Treiber: [`lsm303.py`](https://github.com/teuler/robotling/blob/master/code/robotling/driver/lsm303.py)

[<img align="right" src="https://cdn-shop.adafruit.com/970x728/2020-02.jpg" alt="Drawing" width="128"/>](https://cdn-shop.adafruit.com/970x728/2020-02.jpg)
<a name="LSM9DS0"></a> **Flora LSM9DS0** - Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop). 

- Zum Einbinden `"lsm9ds0"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) hinzufügen.
- Treiber: [`lsm9ds0.py`](https://github.com/teuler/robotling/blob/master/code/robotling/driver/lsm9ds0.py)

[<img align="right" src="https://dfimg.dfrobot.com//data/SEN0183/SEN0183.JPG?imageView2/1/w/564/h/376" alt="Drawing" width="128"/>](https://dfimg.dfrobot.com//data/SEN0183/SEN0183.JPG?imageView2/1/w/564/h/376)
<a name="CMPS12"></a> **CMPS12** - Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop), der bereits neigungskompensierte Richtungsinformation liefert.

- Zum Einbinden, `"compass_cmps12"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) hinzufügen.
- Treiber: [`compass_cmps12.py`](https://github.com/teuler/robotling/blob/master/code/robotling/sensors/compass_cmps12.py)

## Anzeigen

[<img align="right" src="https://cdn-shop.adafruit.com/970x728/3449-00.jpg" alt="Drawing" width="128"/>](https://cdn-shop.adafruit.com/970x728/3449-00.jpg)
<a name="DotStar"></a> **DotStar FeatherWing** - Anzeige mit 6x12 RGB-LEDs vom Typ "DotStars" zum Aufstecken auf das HUZZAH32-Modul. **Achtung:** Das Modul muss modifiziert werden, damit es bei der aktuellen Pin-Belegung angesteuert werden kann. Siehe dazu [Erweiterungen](https://github.com/teuler/robotling/wiki/Erweiterungen-und-Modifikationen).

- Zum Einbinden `"dotstar_feather"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/robotling/hexbug_config.py) hinzufügen. 
- Treiber: [`dotstar.py`](https://github.com/teuler/robotling/blob/master/code/robotling/driver/dotstar.py)

Weiter zu [Erweiterungen und Modifikationen](https://github.com/teuler/robotling/wiki/Erweiterungen-und-Modifikationen)  