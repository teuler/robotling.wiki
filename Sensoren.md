## Sensoren

Sensor| Beschreibung  | Verwendung
:--- | :--- | :---
| **Distanzensoren** | | 
GP2Y0A41SK0F | Sharp Infrarot-Distanzsensor für den Bereich von 4 - 30 cm; zur Detektion von Hindernissen und Abgründen | 
| | | 
| **Kompass-Module** | | 
Flora LSM303 | Kompass mit Lagesensor; wird derzeit nur zur Lageerkennung (Roboter aufrecht oder nicht) genutzt. | Treiber: [`compass_cmps12.py`](https://github.com/teuler/robotling/blob/master/code/driver/lsm303.py); zum Einbinden, `"lsm303"` zur Liste `MORE_DEVICES` in `hexbug_config.py` hinzufügen.
CMPS12 | Alternativer neigungskompensierter Kompass mit Lagesensor; wird derzeit nur zur Lageerkennung (Roboter aufrecht oder nicht) genutzt. | Treiber: [`compass_cmps12.py`](https://github.com/teuler/robotling/blob/master/code/sensors/compass_cmps12.py); zum Einbinden, `"compass_cmps12"` zur Liste `MORE_DEVICES` in `hexbug_config.py` hinzufügen.
| | | 
