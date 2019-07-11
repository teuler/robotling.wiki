## Sensoren

Sensor| Beschreibung, Treiber und Verwendung
:--- | :--- 
| **Distanzensoren** |  
GP2Y0A41SK0F | Sharp Infrarot-Distanzsensor für den Bereich von 4 - 30 cm; zur Detektion von Hindernissen und Abgründen. <br> Treiber [`sharp_ir_ranging.py`](https://github.com/teuler/robotling/blob/master/code/sensors/sharp_ir_ranging.py); xxx 
| |  
| **Kompass-Module** |  
Flora LSM303 | Kompass mit Lagesensor (Beschleunigungssensor). <br> Treiber: [`lsm303.py`](https://github.com/teuler/robotling/blob/master/code/driver/lsm303.py); zum Einbinden `"lsm303"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
Flora LSM9DS0 | Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop). <br> Treiber: [`lsm9ds0.py`](https://github.com/teuler/robotling/blob/master/code/driver/lsm9ds0.py); zum Einbinden `"lsm9ds0"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
CMPS12 | Alternativer Kompass mit Lagesensor (Beschleunigungssensor/Gyroskop); liefert bereits neigungskompensierte Richtungsinformation. <br> Treiber: [`compass_cmps12.py`](https://github.com/teuler/robotling/blob/master/code/sensors/compass_cmps12.py); zum Einbinden, `"compass_cmps12"` zur Liste `MORE_DEVICES` in [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) hinzufügen.
| |  
