## "robotling"-Code hochladen und Demo starten  

Nachdem MicroPython auf dem HUZZAH32 installiert wurde, kann man die Demo-Software entweder mit `ampy` oder der `pymakr`-Erweiterung von Atom hochladen (siehe [Installation](https://github.com/teuler/robotling/wiki/Installation)). Im folgenden wird die `pymakr`-Option beschrieben. 

Dazu schließt man das HUZZAH32-Modul (mit dem ESP32) über ein USB-Kabel an den PC an; die gelbe LED auf dem HUZZAH32-Modul sollte je nach Ladezustand des Akkus aufleuchten. Dauerhaftes Leuchten bedeutet, dass der Akku geladen wird; flickert die LED, ist der Akku voll und die Ladung wird erhalten. In der `pymakr`-Erweiterung setzt man die richtige USB-Schnittstelle (den virtuellen COM-Port) und das Verzeichnis mit der Demo-Software (`...\source`). Nun drückt man den `upload`-Knopf; damit werden vorhandene Dateien im FLASH des ESP32 gelöscht und der Inhalt des gesetzten Verzeichnisses inklusive aller Unterordner in den FLASH geschrieben. Anschließend bootet der ESP32 und, wenn alles korrekt installiert und angeschlossen ist, sollten Bootmeldungen den erfolgreichen Start der Demo anzeigen:

```
robotling ...
and so on ...
... ready.
```
