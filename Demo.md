## "robotling"-Code hochladen ...  

Nachdem MicroPython auf dem HUZZAH32 installiert wurde, kann man die Demo-Software entweder mit `ampy` oder der `pymakr`-Erweiterung von Atom hochladen (siehe [Installation](https://github.com/teuler/robotling/wiki/Installation)). Im folgenden wird die `pymakr`-Option beschrieben. 

Dazu schließt man das HUZZAH32-Modul (mit dem ESP32) über ein USB-Kabel an den PC an; die gelbe LED auf dem HUZZAH32-Modul sollte je nach Ladezustand des Akkus aufleuchten. Dauerhaftes Leuchten bedeutet, dass der Akku geladen wird; flickert die LED, ist der Akku voll und die Ladung wird erhalten. In der `pymakr`-Erweiterung setzt man die richtige USB-Schnittstelle (den virtuellen COM-Port) und das Verzeichnis mit der Demo-Software (`...\source`). 

Da die Demo sofort startet und der Roboter nicht mit dem Kabel losrennt, sollte man ihn vor dem Laden der Demo-Software auf die Seite legen. Der Demo-Code liest den Lagesensor ("accelerometer") aus und wenn der Roboter nicht aufrecht ist, werden alle Motoren abgeschaltet - er hört auf zu zappeln - und der NeoPixel pulsiert blau.

## ... und die Demo starten

Erst schaltet man das "robotling"-Board an (Schalter neben dem Akku-Anschluß), um die 5V-Versorgung zu aktivieren.  

Nun drückt man den `upload`-Knopf; damit werden vorhandene Dateien im FLASH des ESP32 gelöscht und der Inhalt des gesetzten Verzeichnisses inklusive aller Unterordner in den FLASH geschrieben. Anschließend bootet der ESP32 und MicroPython führt zunächst `boot.py` und dann `main.py` aus. Wenn alles korrekt installiert und angeschlossen ist, sollten Bootmeldungen den erfolgreichen Start der Demo anzeigen:

```
[...]
Robotling v1.00 running MicroPython 1.9.4 (esp32)
Initializing ...
[mcp3208] 8-channel A/D converter    : ok
[drv8835] 2-channel DC motor driver  : ok
NeoPixel ready.
[lsm303 ] magnetometer/accelerometer : ok
Compass (LSM303) is ready.
... done.
Servo is ready.
Sensor 'IR distance' on channel #0 is ready.
DC motor A is ready.
DC motor B is ready.
Entering loop ...
```

Der NeoPixel sollte nun anfangen blau zu pulsieren. Jetzt kann man das USB-Kabel abziehen.  

Sobald man den Roboter aufrecht stellt, beginnt er zu laufen. Der IR-Distanzsensor richtet sich schräg auf den Boden vor dem Roboter; so können halbwegs zuverlässig Hindernisse (gemessene Entfernung näher als der Boden, d.h. < ~10 cm) und "Klippen" (z.B. Tischkanten, > ~12 cm) detektiert werden. 

Solange nichts im Weg ist, läuft der Roboter mehr oder weniger gerade aus und der NeoPixel pulsiert grün. Der Sensor wird dabei etwas hin und her bewegt, um einen breiteren Bereich vor dem Roboter zu überwachen. Wird ein Hindernis erkannt, pulsiert die LED orange, der Roboter stoppt und dreht sich solange, bis ein freier Weg gefunden ist. Erkennt der Roboter eine Kante, so pulsiert der NeoPixel violet, der Roboter bewegt sich ein paar Schritte rückwärts und dreht sich dann, bis weder ein Hindernis noch eine Kante detektiert wird. Kippt der Roboter um mehr als ~25°, wird der NeoPixel blau und alle Motoren stoppen.

### Troubleshooting

- Erkennt der Roboter zu oft Hindernisse oder Klippen, wo keine sind, so muss man im Code die Schwellenwerte für die 
  Erkennung in `main.py` anpassen:
  ```
  DIST_OBST_CM     = const(7)    # Lower distances are considered obstacles
  DIST_CLIFF_CM    = const(13)   # Farer distances are considered cliffs
  ```
  Um die richtigen Werte zu finden, kann man eine Hilfsfuntion verwenden. Dazu muss der Roboter aber per USB-Kabel an
  den PC angeschlossen werden. Sobald man eine REPL-Verbindung zu MicroPython hat, unterbricht man die Ausführung der
  Demo (Ctr-C) und ruft die Hilfsroutine folgendermaßen auf:
  ``` 
  r.getDist(angle=-25, trials=100)
  ```
  `angle` gibt den Winkel für den Servomotor mit dem Distanzsensor an; `trials` die Anzahl der Messungen. Die Ergebnisse
  werden ständig ausgegeben, so dass man nun die Entfernung des Bodens vor dem Roboer ohne Hindernis oder Klippe 
  bestimmen kann.


