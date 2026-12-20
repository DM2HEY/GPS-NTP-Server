# GPS-NTP Server

Ein eigener Zeitserver (NTP, Stratum 1) für das Heimnetz: ESP32 + GPS-Empfänger mit PPS-Ausgang,
mit Weboberfläche, externem Fühler und MQTT.

Version 1.4 · Entwickler: **DM2HEY** · KI-unterstützt entwickelt · Hobbyprojekt ohne Gewähr

## Funktionen
* NTP-Server, Zeit aus GPS und PPS-Impuls
* Weboberfläche über HTTPS: GPS-Status mit Satellitengrafik, Informationen zum GPS-Chip
* Position wahlweise als Dezimalgrad, Grad mit Dezimalminuten, Grad/Minuten/Sekunden oder für Karten kopierbar (alles WGS84)
* PPS- und NMEA-Zähler über die letzten 24 Stunden
* Dynamikmodell (auch Airborne für große Höhen) und Antennenspannung des u-blox-Empfängers einstellbar
* Alternativ ATGM336H: Satellitensysteme GPS, BeiDou, GLONASS einzeln oder kombiniert wählbar
* Letzte 100 NTP-Anfragen mit IP, Balkendiagramm der Anfragen je Stunde (24 h)
* Externer Fühler mit 24-h-Verlauf, automatisch erkannt: BME280, BMP280, SHT3x, SHT4x, AHT10, AHT20/21, HTU21/SHT21, DHT22
* Taupunkt als Diagramm, wenn der Fühler die Luftfeuchte misst
* Zustand des ESP32 mit Verlauf
* MQTT (auch mit TLS): Fühlerwerte (mit Taupunkt) und GPS-Synchronstatus
* Kennwortschutz; GPS- und Fühlerseite bleiben offen sichtbar
* Firmware-Update über das Netzwerk, wahlweise mit Prüfung auf neue Versionen bei GitHub (Symbol neben dem Titel)
* LAN, PoE oder WLAN, je nach Board

## Unterstützte Boards

| Board | Firmware | Netzwerk | Stand |
|---|---|---|---|
| Waveshare ESP32-P4-ETH (Chip v3.x) | `p4` | LAN, PoE | auf Hardware erprobt |
| ESP32-P4-ETH (Chip unter v3.0) | `p4-rev1` | LAN, PoE | **ungetestet** |
| Waveshare ESP32-S3-ETH / S3-POE-ETH | `s3` | LAN, WLAN | **ungetestet** |
| ESP32-S3 WROOM-1 / DevKit | `s3` | WLAN | **ungetestet** |
| ESP32 NodeMCU, ESP32 WROOM-32, WROOM-32U | `esp32` | WLAN | **ungetestet** |
| WT32-ETH01 | `wt32` | LAN, WLAN | **ungetestet** |

ESP32-C3, C6 und S2 werden nicht unterstützt.

## GPS-Empfänger
u-blox ab NEO-6 (NEO-6M, NEO-7M, NEO-M8N/M8T, NEO-M9N, NEO-M10) **mit herausgeführtem PPS-Ausgang**.
Erprobt ist der NEO-M8, die anderen sind **ungetestet**. Viele günstige NEO-6M-Platinen haben nur
VCC, GND, TXD und RXD; ohne PPS funktioniert der Zeitserver nicht.

Zusätzlich möglich: **ATGM336H** (Chip AT6558) mit PPS-Ausgang. Empfang mit GPS und BeiDou ist bestätigt, das
Umschalten der Systeme ist nur wenig getestet. Wählbar sind GPS, BeiDou und GLONASS einzeln oder kombiniert
(Galileo und QZSS nicht). Die Einstellungen
für den GPS-Chip und der Reiter GPS-Chip gelten nur für u-blox. Anschluss wie beim NEO-M8, 9600 Baud;
der Chip verträgt höchstens 3,6 V, die Versorgung hängt von der Platine ab.

## Loslegen
1. Board und Teile verkabeln: [docs/Verkabelung.md](docs/Verkabelung.md)
2. Firmware flashen und einrichten: [docs/Installation.md](docs/Installation.md)

Was die einzelnen Dateien sind, steht in [firmware/README.md](firmware/README.md).

## Sicherheit
* Ohne Web-Kennwort ist **alles offen**. Setze nach dem ersten Start ein Kennwort.
* Ändere bei WLAN-Boards das Standardkennwort des Einrichtungs-AP (`ntpserver123`).
* Nur für das Heimnetz gedacht. Keine Portweiterleitung ins Internet einrichten.

## Nutzung
Siehe [NUTZUNG.md](NUTZUNG.md). Der Quellcode ist nicht veröffentlicht.
Hinweise zu enthaltener Fremdsoftware: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
