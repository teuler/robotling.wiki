## Bauteile  

- [Grundausstattung](#Minimum), d.h. alle minimal benötigten Teile
- [Optionale bzw. alternative Komponenten](#Optionen1)
- [Komponenten für "find light"-Verhalten](#Optionen2)
- [Komponenten für "look at blob"-Verhalten](#Optionen3)

Bauteil<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="60" height="4"/> |Beschreibung<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="450" height="4"/> |Quelle<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="70" height="4"/>
|:---|:---|:---
*Teile aus dem 3D-Drucker*  |
1x Halter  | für die AMG88XX Wärmebildkamera | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_b_AMG88xx_holder.stl)
| | | 
*Elektronikteile* | |
1x AMG88XX | Wärmebildkamera| [Adafruit](https://www.adafruit.com/product/3538)



### **<a name="Minimum">Grundausstattung</a>**
Bauteil<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="50" height="4"/> |Beschreibung<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="150" height="4"/> |Quelle<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="40" height="4"/>
|:---|:---|:---
1x HexBug spider |  | [HexBug](https://www.hexbug.com/hexbug-spider.html)
| | | 
*Teile aus dem 3D-Drucker* | |
1x Adapter |  der "Hals" zwischen Basis und Spinne| [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_a_neck.stl)
1x Basis  | für die Montage von Akku, Platine und Servo | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_a_head.stl)
1x Sensorarm  | für den Infrarot-Distanzsensor | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_1_sensor_arm.stl)
3x Scheiben | für die Befestigung des Akkus | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_1_disc.stl)
| | | 
*Platine und Elektronikteile* | |
1x "robotling"-Platine  | | [Platine](https://github.com/teuler/robotling/tree/master/board)
1x HUZZAH32 | ESP32-basiertes "feather"-Modul von Adafruit | [Eckstein](https://eckstein-shop.de/Adafruit-Wireless-HUZZAH32-ESP32-WROOM32-Feather-Board-Arduino-IDE)
1x U1V10F5 | 5V Step-Up-Spannungsregler-Modul | [Pololu](https://www.pololu.com/product/2564)
1x LiPo-Akku | JST-PH-Connector, 3.7V, z.B. 1200m Ah, <br> zur Wahl des Akkus siehe Information [hier](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/power-management) | [Eckstein](https://eckstein-shop.de/LiPo-Akku-Lithium-Ion-Polymer-Batterie-37V-1200mAh-JST-PH-Connector)
1x Sharp Infrarot-Distanzsensor | z.B. Sharp GP2Y0A41SK0F, 4-30 cm Bereich, mit passendem Kabel | [Eckstein](https://eckstein-shop.de/Sharp-GP2Y0A41SK0F-Analog-Distance-Sensor-4-30cm)
1x Flora LSM303 | "accelerometer/magnetometer"-Modul | [Eckstein](https://eckstein-shop.de/Adafruit-FLORA-Accelerometer-Compass-Sensor-LSM303-v10)
1x Micro-Modellbauservo | Analog, low-voltage, ca. 19 x 8 x 23 mm | [Conrad](https://www.conrad.de/de/reely-micro-servo-s-0403-analog-servo-getriebe-material-kunststoff-stecksystem-jr-1365554.html)
1x RGB-LED | WS2812 Breakout oder NeoPixel | [Watterott](https://www.watterott.com/de/WS2812-Breakout)
1x DRV8835 | Pololu DRV8835 Dual-Motortreiber-Modul | [Eckstein](https://eckstein-shop.de/Pololu-DRV8835-Dual-Motortreiber-Carrier)
1x MCP3208 | 12-bit A/D Converter mit SPI, 8-Kanal / DIL-16 | [Reichelt](https://www.reichelt.de/12-bit-a-d-converter-mit-spi-8-kanal-dil-16-mcp-3208-ci-p-p90079.html)
1x SN72AHCT125N | Quad Level-Shifter (3V to 5V) | [Amazon](https://www.amazon.de/gp/product/B016MTW0YG/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1)
1x LED | 3 mm | 
1x Schiebeschalter | | [Amazon](https://www.amazon.de/gp/product/B00NAY3O9M/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1)
1x Platinenstecker/Buchse | 4-adrig, für Anschluss der Motoren an die Platine | |  
| - | verschiedene Buchsen- und Steckerleisten, Kondensatoren und Widerstände, siehe [BOM](https://github.com/teuler/robotling/tree/master/board) | 
| | | 
| *Befertigungsmaterial* | |
2x Schrauben | selbstschneidend, zur Befestigung des Servos |
4x Abstandshalter | ~10 mm, M3, Nylon, mit Innengewinde, zur Montage der Platine |
10x Schrauben | ~7 mm, M3, Nylon, zur Montage der Platine und des IR-Sensors |
3x Schrauben | ~10 mm, M3, Nylon, zur Verbindung von "Hals" und Platte |
5x Muttern | M3 |
1x Gummiband | |

### **<a name="Optionen1">Optionale bzw. alternative Komponente</a>**
> Hinweis: _Ab der Boardversion v1.2._ 

Bauteil<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="50" height="4"/> |Beschreibung<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="150" height="4"/> |Quelle<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="40" height="4"/>
|:---|:---|:---
1x CMPS12 | Neigungskompensierter Kompass <br> (als Ersatz für das Flora LSM303-Modul) | [EXP Tech](https://www.exp-tech.de/sensoren/beschleunigung/8641/cmps12-tilt-compensated-compass)
| | | 
1x U1V11F5 | 5V Step-Up-Spannungsregler mit Shutdown-Pin (als Ersatz für den U1V10F5) | [Pololu](https://www.pololu.com/product/2562)
| | | 
3x Sharp Infrarot-Distanzsensor | GP2Y0AF15X , 1-15 cm Bereich, mit passendem Kabel, für den [alternativen Sensorhalter mit 3 IR-Sensoren](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_b_arm_3IR.stl) <br/> (als Ersatz für den GP2Y0A41SK0F) | [digikey](https://www.digikey.de/product-detail/de/sharp-socle-technology/GP2Y0AF15X/1855-1054-ND/9741635)
| | | 
| **Optional für "current sensing"** | 
1x MAX4377T | 2-Kanal-Stromsensor-IC (SOIC-8-N) | [Conrad](https://www.conrad.de/de/maxim-integrated-linear-ic-operationsverstaerker-max4377tasa-stromsensor-soic-8-n-1121225.html)
2x 0.5 Ω | Hochlast-Widerstand | [Conrad](https://www.conrad.de/de/bourns-pwr220t-20-r500f-hochlast-widerstand-05-radial-bedrahtet-to-220-20-w-1-1-st-1055838.html)
*Teile aus dem 3D-Drucker* | |
1x Halter  | für die Photodioden, inkl. Abschirmung | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_b_photodiode_shield.stl)


### <a name="#Optionen2"></a> Komponenten für ["find light"-Verhalten](https://github.com/teuler/robotling/wiki/Verhalten#FindLight)

Bauteil<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="50" height="4"/> |Beschreibung<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="150" height="4"/> |Quelle<br><img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="40" height="4"/>
|:---|:---|:---
*Teile aus dem 3D-Drucker* | |
1x Halter  | für die Photodioden, inkl. Abschirmung | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_b_photodiode_shield.stl)
| | | 
*Elektronikteile* | |
2x SFH 203 | Photodiode | [Reichelt](https://www.reichelt.de/fotodiode-80-a-400-1100nm-sfh-203-p60568.html?&trstct=pos_0)
2x 1MΩ | Widerstand | 

### <a name="#Optionen3"></a> Komponenten für ["look at blob"-Verhalten](https://github.com/teuler/robotling/wiki/Verhalten#SeekBlob)

Bauteil<img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="40"/> | Beschreibung<img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="40"/> | Quelle<img src="https://github.com/teuler/robotling/blob/master/pictures/blank.png" width="10"/>
|:---|:---|:---
*Teile aus dem 3D-Drucker*  |
1x Halter  | für die AMG88XX Wärmebildkamera | [3D-Druck](https://github.com/teuler/robotling/blob/master/printed_parts/hexbug_adapter_2_b_AMG88xx_holder.stl)
| | | 
*Elektronikteile* | |
1x AMG88XX | Wärmebildkamera| [Adafruit](https://www.adafruit.com/product/3538)

Weiter zu [Zusammenbau - HexBug-Spinne zerlegen](https://github.com/teuler/robotling/wiki/Zusammenbau-(3))    
