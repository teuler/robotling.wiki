## Sensoren und andere "Geräte"

Modul | Beschreibung, Treiber und Verwendung
:--- | :--- 
| **Distanzensoren** |  
GP2Y0A41SK0F | Sharp Infrarot-Distanzsensor für den Bereich von 4 - 30 cm; zur Detektion von Hindernissen und Abgründen. <br> Treiber: [`sharp_ir_ranging.py`](https://github.com/teuler/robotling/blob/master/code/sensors/sharp_ir_ranging.py); wird automatisch eingebunden, falls kein anderer Entfernungssensor angemeldet wurde. Die Nummer des AI-Pins, an den der Sensor angeschlossen ist, muss in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) unter `AI_CH_IR_RANGING` definiert werden.
VL6180X | Präziser ["time-of-flight"](https://learn.adafruit.com/adafruit-vl6180x-time-of-flight-micro-lidar-distance-sensor-breakout) Distanzsensor für den Bereich von 0.5 - 20 cm. Der Raumwinkel, in dem gemessen wird, ist kleiner als z.B. der eines Infrarot-Distanzsensors. Daher muss man die Strategie, mit der Hindernisse/Abgründe vor dem Roboter detektiert werden, wahrscheinlich anpassen (z.B. mehr Messpunkte). <br> Treiber: [`vl6180x.py`](https://github.com/teuler/robotling/blob/master/code/sensors/adafruit_tof_ranging.py); zum Einbinden `"vl6180x"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
vl6180x

| |  
| **Kompass-Module** |  
Flora LSM303 | Kompass mit Lagesensor (Beschleunigungssensor). <br> Treiber: [`lsm303.py`](https://github.com/teuler/robotling/blob/master/code/driver/lsm303.py); zum Einbinden `"lsm303"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
Flora LSM9DS0 | Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop). <br> Treiber: [`lsm9ds0.py`](https://github.com/teuler/robotling/blob/master/code/driver/lsm9ds0.py); zum Einbinden `"lsm9ds0"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
CMPS12 | Alternativer Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop); liefert bereits neigungskompensierte Richtungsinformation. <br> Treiber: [`compass_cmps12.py`](https://github.com/teuler/robotling/blob/master/code/sensors/compass_cmps12.py); zum Einbinden, `"compass_cmps12"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
| |
| **Anzeigen** |  
dotstar FeatherWing | Anzeige mit 6x12 RGB-LEDs vom Typ "DotStars" zum Aufstecken auf das HUZZAH32-Modul. <br> Treiber: [`dotstar.py`](https://github.com/teuler/robotling/blob/master/code/driver/dotstar.py); zum Einbinden `"dotstar_feather"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen. <br> Das Modul muss modifiziert werden, damit es bei der aktuellen Pin-Belegung angesteuert werden kann. Siehe dazu [Erweiterungen](https://github.com/teuler/robotling/wiki/Erweiterungen-und-Modifikationen).

Weiter zu [Erweiterungen und Modifikationen](https://github.com/teuler/robotling/wiki/Erweiterungen-und-Modifikationen)  