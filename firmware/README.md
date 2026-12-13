# Firmware-Dateien

Für jedes Board gibt es zwei Dateien:

| Endung | Wofür | Wie einspielen | Einstellungen |
|---|---|---|---|
| `-komplett.bin` | erstes Flashen; enthält Bootloader, Partitionstabelle und Programm | per USB an Adresse `0x0` | werden zurückgesetzt |
| `-update.bin` | späteres Update; enthält nur das Programm | im Webinterface hochladen | bleiben erhalten |

Die `update`-Datei nicht an Adresse `0x0` flashen.

| Datei | Board |
|---|---|
| `gps-ntp-1.3-p4-komplett.bin` | ESP32-P4-ETH, Chip v3.x |
| `gps-ntp-1.3-p4-update.bin` | ESP32-P4-ETH, Chip v3.x |
| `gps-ntp-1.3-p4-rev1-komplett.bin` | ESP32-P4-ETH, Chip unter v3.0 |
| `gps-ntp-1.3-p4-rev1-update.bin` | ESP32-P4-ETH, Chip unter v3.0 |
| `gps-ntp-1.3-s3-komplett.bin` | ESP32-S3 |
| `gps-ntp-1.3-s3-update.bin` | ESP32-S3 |
| `gps-ntp-1.3-esp32-komplett.bin` | ESP32 WROOM / NodeMCU |
| `gps-ntp-1.3-esp32-update.bin` | ESP32 WROOM / NodeMCU |
| `gps-ntp-1.3-wt32-komplett.bin` | WT32-ETH01 |
| `gps-ntp-1.3-wt32-update.bin` | WT32-ETH01 |

`SHA256SUMS.txt` enthält Prüfsummen, mit denen sich ein Download kontrollieren lässt
(Windows: `certutil -hashfile DATEI SHA256`).
