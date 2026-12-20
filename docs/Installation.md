# Installation

## 1. Richtige Datei wählen
Für das erste Flashen brauchst du die Datei `gps-ntp-1.4-<board>-komplett.bin` aus dem Ordner
`firmware`. Welche Kennung (`<board>`) zu welchem Board gehört, steht in der [Übersicht](../README.md).
S3 und ESP32 brauchen mindestens 4 MB Flash.

## 2. Flashen (im Browser, ohne Installation)
1. Board mit einem USB-Datenkabel an den PC anschließen (bei PoE vorher das LAN-Kabel abziehen).
2. In Chrome oder Edge <https://espressif.github.io/esptool-js/> öffnen.
3. Baudrate 921600, **Connect** klicken, Anschluss wählen. Die Seite zeigt den Chip an, beim P4 auch die Revision.
4. **Flash Address** `0x0` eintragen und die `komplett`-Datei wählen.
5. Flash Mode, Size und Frequency auf **keep** lassen, **Program** klicken.
6. Reset drücken oder kurz vom Strom trennen.

**Keine Verbindung?** BOOT halten, RESET (EN) kurz drücken, BOOT loslassen. Sonst Baudrate 115200
oder ein anderes Kabel probieren. Manche NodeMCU brauchen den Treiber für CP210x oder CH340.

Kommandozeile als Alternative: `pip install esptool`, dann `esptool write-flash 0x0 DATEI-komplett.bin`

### WT32-ETH01 (ohne USB-Anschluss)
USB-Seriell-Adapter mit 3,3-V-Pegel anschließen: TX an RX0, RX an TX0, GND an GND, 5V an 5V.
**IO0 mit GND verbinden**, dann Strom anlegen. Nach dem Flashen die Brücke entfernen und neu starten.

## 3. Erster Start
* **Mit LAN:** Kabel einstecken, IP-Adresse im Router nachsehen, `https://IP` öffnen.
* **Nur WLAN:** mit `NTP-Server-XXXX` verbinden (Kennwort `ntpserver123`), `https://192.168.4.1`
  öffnen, unter Einstellungen das eigene WLAN eintragen und speichern.
* Die Browser-Warnung zum selbstsignierten Zertifikat einmal bestätigen.
* Unter Einstellungen ein **Web-Kennwort** setzen.

Boards mit LAN öffnen den Einrichtungs-AP nur, wenn kein WLAN eingetragen ist und kein LAN-Kabel steckt.

## 4. Zeitserver am PC eintragen (Windows)
Eingabeaufforderung als Administrator, `192.168.x.x` durch die IP des Geräts ersetzen:

    net start w32time
    w32tm /config /manualpeerlist:"192.168.x.x,0x8" /syncfromflags:manual /update
    w32tm /resync

NTP überträgt UTC, die Ortszeit berechnet der PC selbst. Dem Gerät im Router eine feste IP geben.

## 5. Spätere Updates
Unter **Einstellungen, Firmware-Update** die `…-update.bin` für dasselbe Board hochladen.
Dafür muss ein Web-Kennwort gesetzt sein. Einstellungen bleiben erhalten. Danach mindestens
eine Minute nicht vom Strom trennen.

## Empfänger-Einstellungen
Unter **Einstellungen, GPS-Chip (u-blox)**, dafür muss die Leitung GPS RXD angeschlossen sein.
Vorgabe ist jeweils „nicht ändern“.

* **Dynamikmodell:** Am festen Standort passt „stationär“ oder „portabel“. „Airborne“ ist für große
  Höhen (Ballon, Flug); der NEO-M8 ist bis 50 000 m spezifiziert. Am Boden wird die Lösung damit ungenauer.
* **Antennenspannung aus:** wirkt nur, wenn das Modul die Antennenspeisung über den Steuerausgang des
  Empfängers schaltet. Viele Module speisen fest. Mit aktiver Antenne gibt es ohne Spannung keinen Empfang.

Ob der Empfänger die Werte übernommen hat, zeigt der Reiter **GPS-Chip**.

## Update-Prüfung über GitHub (optional)
Ab Werk ist unter **Einstellungen, Updates** das Repository `DM2HEY/GPS-NTP-Server` eingetragen (Feld leeren = keine Prüfung).
Das Gerät fragt alle 6 Stunden nach der neuesten Version. Gibt es eine neuere, erscheint neben dem Titel
ein Symbol ⬆, und unter **Einstellungen, Update über GitHub** lässt sie sich mit einem Klick installieren
(nur mit gesetztem Web-Kennwort). Die Prüfung braucht eine Internetverbindung und die GPS-Uhrzeit.

Für den Betreiber des Repositorys: Ein **Release** anlegen, dessen Tag der Versionsnummer entspricht
(`1.5` oder `v1.5`), und alle `-update.bin`-Dateien als Anhänge hochladen, unverändert benannt
(`gps-ntp-1.5-p4-update.bin` usw.). Das Gerät lädt die Datei, die zu seinem Board gehört.

## Kennwort löschen oder vergessen
* Angemeldet: **Einstellungen, Web-Zugang**: aktuelles Kennwort eingeben und **Kennwort löschen** klicken.
* Ein neues Kennwort muss zur Sicherheit zweimal eingegeben werden.
* Vergessen: in esptool-js **Erase Flash**, dann neu flashen (alle Einstellungen gehen verloren).
