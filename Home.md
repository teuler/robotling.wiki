## Was ist "robotling"?

"robotling" ist eine kleine Platine, die alles enthält, um kleine Roboter zu steuern. 

Es gibt bereits viele derartige Platinen - einfachere und kompliziertere - und daher sollte man meinen, dass es keinen Bedarf für weitere solcher Platinen gibt. Wenn man jedoch ein konkretes Projekt im Auge hat und möglichst wenige Kompromisse eingehen will, ist der Entwurf einer eigenen Platine ein spannender Weg. 

[<img align="right" src="https://github.com/teuler/robotling/blob/master/pictures/IMG_4857a_sm.png" alt="Drawing" width="320"/>](https://github.com/teuler/robotling/blob/master/pictures/IMG_4857a.png)

Das Ergebnis ist das hier beschriebene "robotling"-Board mit folgenden Eigenschaften:

* Einfache PCB-Platine, die ohne viel Löterfahrung zusammengebaut werden kann
* Viele Erweiterungsmöglichkeiten
* Flexibilität in der Mikroprozessorwahl durch Kompatibilität mit dem ["feather"](https://www.adafruit.com/feather)-Format von [Adafruit](https://www.adafruit.com/)
* [(Micro)Python](https://micropython.org/) als Programmiersprache
* Unterstützung für WiFi, bluetooth (z.B. für Anbindung ans Netz)
* Offene Software und Hardware

Als konkretes Bespiel wird hier gezeigt, wie "robotling" eine Spielzeugspinne von [HexBug](https://www.hexbug.com/) steuert, und dabei Hindernissen und Abgründen aus dem Weg geht (Videos [1](https://youtu.be/wil41YtIeN8), [2](https://youtu.be/cLstXW3RsBA), und [3](https://www.youtube.com/watch?v=XF0T9Dlb07M)). Die aktuelle Version benutzt eine Infrarot-Kamera und einer Wärmequelle zu folgen ([4](https://youtu.be/qpSQO51BuJs), [5](https://youtu.be/tlYXab0FZrY)).

## Publikationen

In der [Make:](https://www.heise.de/make/) Ausgabe 02/2019 und 3/2019 wurden MicroPython (["Einstieg in MicroPython"](https://www.heise.de/select/make/2019/2/1555934066448052)) und der Robotling (["Krabbeltier mit Python-Antrieb"](https://www.heise.de/select/make/2019/3/1561283431622408)) vorgestellt. Im Make: Sonderheft Robotik wird die MQTT-Kommunikation mit dem Roboter erläutert (["Krabbelroboter sendet Telemetrie"](https://www.heise.de/select/make/2019/7/1573927054956141)). 

[<img src="https://github.com/teuler/robotling/blob/master/pictures/Make_2_2019.png" alt="Drawing" width="232"/>](https://github.com/teuler/robotling/blob/master/pictures/Make_2_2019.png)
[<img src="https://github.com/teuler/robotling/blob/master/pictures/Make_3_2019.png" alt="Drawing" width="232"/>](https://github.com/teuler/robotling/blob/master/pictures/Make_3_2019.png)
[<img src="https://github.com/teuler/robotling/blob/master/pictures/Make_Sonderheft_Robotik-2019.png" alt="Drawing" width="232"/>](https://github.com/teuler/robotling/blob/master/pictures/Make_Sonderheft_Robotik-2019.png)

_Cover-Fotos: Heise-Verlag. Zuständige Redakteurin: Helga Hansen._

## Inhaltsverzeichnis

1. [Board](https://github.com/teuler/robotling/wiki/Board)  
2. [Installation](https://github.com/teuler/robotling/wiki/Installation) 
3. Zusammenbau  
3.1 [Übersicht](https://github.com/teuler/robotling/wiki/Zusammenbau-(1))  
3.2 [Bauteile](https://github.com/teuler/robotling/wiki/Zusammenbau-(2))    
3.3 [HexBug-Spinne zerlegen](https://github.com/teuler/robotling/wiki/Zusammenbau-(3))    
3.4 [Montage des Adapters und des Sensorarms](https://github.com/teuler/robotling/wiki/Zusammenbau-(4))    
3.5 [Montage von Akku und Platine](https://github.com/teuler/robotling/wiki/Zusammenbau-(5))    
4. ["robotling"-Code hochladen und Demo starten](https://github.com/teuler/robotling/wiki/Demo)   
5. ["Verhalten"](https://github.com/teuler/robotling/wiki/Verhalten)  
6. [Sensoren etc.](https://github.com/teuler/robotling/wiki/Sensoren-etc)  
7. [Erweiterungen und Modifikationen](https://github.com/teuler/robotling/wiki/Erweiterungen-und-Modifikationen)  
8. [Telemetrie über MQTT](https://github.com/teuler/robotling/wiki/Telemetrie-%C3%BCber-das-MQTT-Protokoll)   

## Repository-Struktur 

```
├───board                          Platine als .fzz (Fritzing), Bestückungsliste
│   ├───1_2_extended_Gerber        - Gerber-Dateien für die Platinenversion v1.2
│   ├───1_3_extended_Gerber        - Gerber-Dateien für die Platinenversion v1.3 
├───code  
│   ├───modules/blob               - C code für `blob`-Modul
│   ├───firmware_esp32             - Firmware inklusive `blob`-Modul
│   └───robotling                  Demo (.py)
│       ├───driver                 - Treiber für ICs und Module auf der Platine 
│       ├───misc                   - Hilfsfunktionen
│       ├───remote                 - MQTT-Telemetry 
│       ├───platform               - Klassen für Plattformunabhängigkeit
│       │   ├───huzzah32           - für Adafruit Feather HUZZAH32 mit ESP32
│       │   └───m4ex               - für Adafruit Feather M4 Express
│       │       └───circuitpython     
│       ├───motors                 - Motor-Klassen
│       └───sensors                - Sensor-Klassen 
├───pictures                       Bilder für Wiki
└───printed_parts                  zu druckende Teile, .stl, .scad (OpenSCAD-Skript)
```