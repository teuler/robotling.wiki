## Was ist "robotling"?

"robotling" ist eine kleine Platine, die alles enthält, um kleine Roboter zu steuern. 

Es gibt bereits viele derartige Platinen - einfachere und kompliziertere - und daher sollte man meinen, dass es keinen Bedarf für weitere solcher Platinen gibt. Wenn man jedoch ein konkretes Projekt im Auge hat und möglichst wenige Kompromisse eingehen will, ist der Entwurf einer eigenen Platine ein spannender Weg. 

[<img align="right" src="https://github.com/teuler/robotling/blob/master/pictures/IMG_4559_sm.png" alt="Drawing" width="320"/>](https://github.com/teuler/robotling/blob/master/pictures/IMG_4559_sm.png)

Das Ergebnis ist das hier beschriebene "robotling"-Board, was sich durch folgende Eigenschaften auszeichnet:

* Einfache PCB-Platine, die ohne viel Löterfahrung zusammengebaut werden kann
* Viele Erweiterungsmöglichkeiten
* Flexibilität in der Mikroprozessorwahl durch Kompatibilität mit dem ["feather"](https://www.adafruit.com/feather)-Format von [Adafruit](https://www.adafruit.com/)
* [(Micro)Python](https://micropython.org/) als Programmiersprache
* Unterstützung für WiFi, bluetooh (z.B. für Anbindung ans Netz)
* Offene Software und Hardware

Als konkretes Bespiel wird hier gezeigt, wie "robotling" eine Spielzeugspinne von [HexBug](https://www.hexbug.com/) steuert, und dabei Hindernissen und Abgründen aus dem Weg geht.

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

## Verzeichnisstruktur

```
├───board                # Platine als .fzz Fritzing-Dateien, verschiedene Iterationen, Bestückungslisten
├───code                 # Quelldateien der Treiber etc. (.py)
│   ├───driver           #   - Treiber für ICs und Module auf der Platine 
│   ├───misc             #   - Hilfsfunktionen
│   ├───motors           #   - Motor-Klassen
│   └───sensors          #   - Sensor-Klassen 
├───code_demo            # Quelldateien der Demo und "vorkompilierte" (.mpy) Treiber
│   ├───driver           
│   ├───misc
│   ├───motors
│   └───sensors
├───pictures             # Bilder für Wiki
└───printed_parts        # Teile für den 3D-Drucker als .stl und .scad (OpenSCAD-Skript)
```
