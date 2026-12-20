# Verkabelung

> **Warnung bei PoE:** Bei Speisung über LAN darf sehr oft kein USB-Anschluss und kein USB-Seriell-Adapter
> verbunden sein. Erst das LAN-Kabel abziehen, dann USB einstecken.

## Teile
* eines der unterstützten Boards (für PoE zusätzlich das passende PoE-Modul)
* GPS-Modul u-blox ab NEO-6 mit herausgeführtem PPS-Ausgang (erprobt: NEO-M8; viele NEO-6M-Platinen
  haben PPS nicht herausgeführt) und Antenne mit freier Sicht zum Himmel
* optional ein Fühler
* LAN-Kabel oder 2,4-GHz-WLAN

## Anschlüsse (Vorgaben, im Webinterface änderbar)

| Signal | P4-ETH | S3 / S3-ETH | ESP32 / NodeMCU | WT32-ETH01 |
|---|---|---|---|---|
| GPS TXD an | GPIO20 | GPIO17 | GPIO16 | GPIO5 (Aufdruck RXD) |
| GPS RXD an | GPIO21 | GPIO18 | GPIO17 | GPIO17 (Aufdruck TXD) |
| GPS PPS an | GPIO22 | GPIO16 | GPIO19 | GPIO35 |
| I2C SDA | GPIO7 | GPIO1 | GPIO21 | GPIO32 (Aufdruck CFG) |
| I2C SCL | GPIO8 | GPIO2 | GPIO22 | GPIO33 (Aufdruck 485_EN) |
| DHT22 Daten | GPIO4 | GPIO21 | GPIO4 | GPIO4 |

* GND von GPS und Fühler mit GND des Boards verbinden.
* GPS-Versorgung: 3V3 oder 5V, je nach Aufdruck des Moduls. Signale nur mit 3,3 V.
* Fühler an 3V3. Beim DHT22 zusätzlich 4,7 bis 10 kOhm zwischen Daten und 3V3.
* Nur einen Fühler anschließen. I2C-Leitung möglichst kürzer als 1 bis 2 m.
* ESP32-WROVER-Module belegen GPIO16/17 intern; dort andere Pins wählen.
