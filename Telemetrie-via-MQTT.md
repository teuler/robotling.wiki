### Telemetrie mit dem MQTT-Protokoll

MicroPython unterstützt das [MQTT-Protokoll](https://de.wikipedia.org/wiki/MQTT)
(Message Queuing Telemetry Transport), welches sich als offenes Nachrichtenprotokoll
für Machine-to-Machine-Kommunikation (M2M) hervorragend für die robuste
Übertragung von Telemetriedaten zwischen Geräten eignet. Dabei tauschen Clients
über einen "Broker" genannten Server Nachrichten aus, die in Themen (Topics)
organisiert sind. Clients können Nachrichten zu Topics veröffentlichen
("publish") und/oder ausgewählte Topics abonnieren.

MQTT bietet sich damit als Möglichkeit dafür an, Telemetriedaten über
WLAN zu versenden, so dass der aktuelle Zustand des Roboters (z.B. Sensordaten)
auf einem PC quasi in Echtzeit abgefragt und visualisiert werden kann. Mit dem
WLAN-fähigen ESP32, der auf dem HUZZAH32 verbaut ist, ist der WLAN-Zugang sehr
einfach zu implementieren.

[<img align="left" src="https://github.com/teuler/robotling/blob/master/pictures/warnung.png" alt="Drawing" width="32"/>](https://github.com/teuler/robotling/blob/master/pictures/warnung.png)
**WARNUNG: _Obwohl das MQTT-Protokoll auch verschlüsselte und gesicherte
Kommunikation unterstützt, werden in den folgenden Beispielen die Daten der
Einfachheit halber unverschlüsselt und ungesichert übertragen. Dessen sollte man
sich bewußt sein, wenn man nicht nicht innerhalb des privaten WLAN-Netzwerks
bleibt (d.h. mit lokalem MQTT-Broker), sondern öffentliche MQTT-Broker (wie
z.B. [test.mosquitto.org](https://test.mosquitto.org/) benutzt._**

Im Folgenden wird geschildert, wie man MQTT-Unterstützung auf dem PC installiert,
den Broker dort startet und testet, wie man vom Robotling aus Telemetriedaten
verschickt und anschließend auf dewm PC verarbeitet.

> *Hinweis*: Die folgenden Instruktionen wurden under Windows 10 mit einer aktuellen
>  [Anaconda-Distribution](https://www.anaconda.com/distribution/) von Python 3
> getestet (Anaconda 03.2019, 64bit, Python 3.7). Die Anweisungen sollten mit
> wenigen Änderungen auch unter Linux funktionieren. Hinweise für die
> Installation unter anderen Betriebssystemen finden sich auf den jeweiligen
> Webseiten der Pakete (siehe unten).

#### MQTT-Installation auf dem PC

1. [`paho-mqtt`](https://pypi.org/project/paho-mqtt/) ist die Python-Adaptation der
   [Eclipse Paho MQTT Python client]((http://www.eclipse.org/paho/)-Bibliothek und
   implementiert aktuell das [MQTT-Protokoll](https://de.wikipedia.org/wiki/MQTT)
   in der Version 3.1. Diese Bibliotek ermöglicht einen Client in Python zu
   erstellen, der sich mit einem beliebigen MQTT-Broker verbindet, um
   Nachrichten zu versenden und Nachrichten zu bestimmten abonnierten Topics
   zu empfangen.
   ```
   pip install paho-mqtt
   ```

3. [Mosquitto](https://mosquitto.org/) ist ein Open Source MQTT Broker, der von
   der Eclipse Foundation gepflegt wird. Die [Installation](https://mosquitto.org/download/)
   ist dort ebenfalls beschrieben.

#### Einen lokalen MQTT-Broker auf dem PC starten und testen

Die Installation testet man am einfachesten, indem man drei Powershells öffnet;
eine für den MQTT-Broker (=Server) und zwei für MQTT-Clients. In allen Powershells
muss man zunächst in das Installationsverzeichnis von Mosquitto wechseln, z.B.:
```
cd "C:\Program Files\mosquitto\"
```

1. In der ersten Powershell startet man den **Broker** mit:
   ```
   .\mosquitto.exe -v
   ```
   Die Option `-v` (verbose) sorgt dafür, dass der Broker über alle Ereignisse
   berichtet; das hilft ggf. beim Debuggen.

2. In der zweiten Powershell starten man einen **empfangenden Client**, der
   Nachrichten zu einem bestimmten topic abonniert:
   ```
   .\mosquitto_sub.exe -h 192.168.4.150 -t robotling/test
   ```
   Die Option `-h` gibt die IP-Adresse des Brokers an; in diesem Fall ist das die
   IP-Adresse des PCs, auf dem dieser Test ausgeführt wird (z.B. mit `ipconfig` zu
   ermitteln). `t` das zu abonnierende Topic (hier `robotling/test`). Der Client
   wartet nun auf Nachrichten, die den Broker zu diesem Topic erreichen.

3. Von der dritten Powershell aus erfolgt der **Nachrichtenversand**:
   ```
   .\mosquitto_pub.exe -h 192.168.4.150 -t robotling/test -m "123"
   ```
   Dieser Befehl versendet die Nachricht `123` zum Topic `robotling/test` an den
   MQTT-Broker unter der IP-Adresse `192.168.4.150`. Sobald der Befehl ausgeführt
   wird, erscheinen entsprechende Protokolleinträge in der Powershell des Brokers ...
   ```
   [...]
   1563573666: New connection from 192.168.4.150 on port 1883.
   1563573666: New client connected from 192.168.4.150 as mosq/IUMc414fsphFAkDQXy (p2, c1, k60).
   1563573666: No will message specified.
   1563573666: Sending CONNACK to mosq/IUMc414fsphFAkDQXy (0, 0)
   1563573666: Received SUBSCRIBE from mosq/IUMc414fsphFAkDQXy
   1563573666:     robotling/test (QoS 0)
   1563573666: mosq/IUMc414fsphFAkDQXy 0 robotling/test
   1563573666: Sending SUBACK to mosq/IUMc414fsphFAkDQXy
   ```
   und die Nachricht `123` in der des empfangenden Clients:
   ```
   PS C:\Program Files\mosquitto> .\mosquitto_sub.exe -h 192.168.4.150 -t robotling/test
   123
   ```

#### Robotling verschickt Statusnachrichten

> Hinweis: _Für die Versendung von Telemetrie muss der Robotling mit einem WLAN-fähigen
  Mikrocontrollermodul (z.B. ESP32) ausgestattet sein. Getestet wurde
  Folgendes nur mit einem HUZZAH32.

Damit der Robotling Telemetrie als MQTT-Nachrichten verschickt (veröffentlicht),
müssen folgenden Einstellungen gemacht werden:


1. In [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py)
   muss die Konstante `SEND_TELEMETRY` auf `1` gesetzt werden

   und
wird ein HUZZAH32-Modul (ESP32) verwendet, so verschickt der Robotling
MQTT-Nachrichten zu seinem Zustand.

TODO

#### Robotling-Nachrichten empfangen und anzeigen

TODO
