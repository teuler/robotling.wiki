## Montage des Akkus  

Den Akku befestigt man mit einem Gummiband:

![](https://github.com/teuler/robotling/blob/master/pictures/IMG_4543_sm.png) 

## Platine

Da sich die verschiedenen Versionen der ["robotling"-Platine](https://github.com/teuler/robotling/wiki/Board) in wichtigen Punkten unterscheiden, muss hier auf die spezifischen Intruktionen für die jeweilige Platinenversion geachtet werden. 

**Wenn nicht anderes gekennzeichnet, zeigen die Bilder den Prototyp (v1.0) der Platine.**

### Bestückung der Platine

Bei der Bestückung ist generell Folgendes zu beachten:

* Der 4-polige Stecker für die Motoren sollte auf der Unterseite der Platine montiert werden; so lassen sich die Motoren leichter anschließen
* Man kann für die ICs auch Sockel auflöten; ich habe die ICs der Einfachheit halber direkt aufgelötet
* beim Flora-Modul auf Abstandhalter achten; besser wäre noch eine Lösung zum Stecken
* **Wichtig: Beim Akku-Stecker auf die richtige Polung achten - es gibt keinen Verpolungsschutz!!**  

  
![](https://github.com/teuler/robotling/blob/master/pictures/IMG_4544_sm.png) 

### Montage der Platine

Die bestückte "robotling"-Platine - noch ohne HUZZAH32-Modul und Step-Up-Spannungswandler - wird zunächst mit vier 10 mm-hohen Platinenabstandhaltern versehen, die mit M3-Schrauben (~5 mm lang, z.B. Nylon) von oben durch die vier Montagelöcher befestigt werden:

![](https://github.com/teuler/robotling/blob/master/pictures/IMG_4545_sm.png) 

Auf der Oberseite der Spinne montiert ist die Platine in der folgenden Abbildung gezeigt. Die Kabel vom Akku und vom Servo sind durch das Loch in der Platine gefädelt.

**Achtung: Der Abstand zwischen Platinenunterseite und dem Akku muss groß genug sein, damit etwaige spitze Drähte und Lötstelle die Akkuhülle nicht beschädigen!**  

![](https://github.com/teuler/robotling/blob/master/pictures/IMG_4546_sm.png) 

Das Kabel von den Motoren im Unterteil der Spinne, das aus dem Loch seitlich im Adapter geführt wurde, kann nun von unten an die Platine angeschlossen werden: 

![](https://github.com/teuler/robotling/blob/master/pictures/IMG_4547_sm.png) 

### Anschluss der Kabel

1) das Kabel des Infrarot-Distanzsensors an Position #0 der Anschlussleiste des A/D-Wandlers  

**Platine v1.0:**

1) das Kabel des Infrarot-Distanzsensors an Position #0 der Anschlussleiste des A/D-Wandlers  
2) das Akkukabel an die Akkubuchse auf der "robotling"-Platine (nicht an die Buchse auf dem HUZZAH32-Modul)
3) das Servo-Kabel an die Position #0 der DIO-Anschlussleiste.  
   **Achtung: beim Board v1.0 stimmt die Belegung NICHT mit der der Standard-Servobuchse überein - 5V und GND sind vertauscht. Der Stecker die einzelnen Buchsen müssen, falls möglch, vertauscht oder eine neue Buchse muss angelötet werden!**  
4) das Anschlusskabel vom NeoPixel an den NeoPixel-Anschluss (Board v1.1 oder höher) bzw. an Position #3 der DIO-Anschlussleiste (Board v1.0).

**Platine v1.2:**

1) das Kabel des Infrarot-Distanzsensors an Position #0 der Anschlussleiste des A/D-Wandlers  
2) das Akkukabel an die Akkubuchse auf der "robotling"-Platine (nicht an die Buchse auf dem HUZZAH32-Modul)
3) das Servo-Kabel an die Position #0 der DIO-Anschlussleiste.  
   **Achtung: beim Board v1.0 stimmt die Belegung NICHT mit der der Standard-Servobuchse überein - 5V und GND sind vertauscht. Der Stecker die einzelnen Buchsen müssen, falls möglch, vertauscht oder eine neue Buchse muss angelötet werden!**  
4) das Anschlusskabel vom NeoPixel an den NeoPixel-Anschluss (Board v1.1 oder höher) bzw. an Position #3 der DIO-Anschlussleiste (Board v1.0).


Am Schluss muss nur noch das HUZZAH32-Modul aufgesteckt werden.

![](https://github.com/teuler/robotling/blob/master/pictures/IMG_4550_sm.jpg) 

Weiter zu ["robotling"-Code hochladen und Demo starten](https://github.com/teuler/robotling/wiki/Demo)    
