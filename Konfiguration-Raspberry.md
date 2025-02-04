# Benutzeranleitung: Raspberry Pi 5

Diese Dokumentation beschreibt die Konfiguration des Raspberry Pi 5. Alle Konfigurationsschritte bezüglich der Software und mögliche Schritte zum Debuggen werden ebenfalls bestmöglich beschrieben.

---

## Touch-Display

Zur Konfiguration des Displays und der Verifizierung der Touchfunktion sind folgende Schritte zu befolgen:

### Initiale Konfiguration

1. **config.txt**:
Zu finden unter: 
```/boot/firmware/``` 

Es gibt zwei Möglichkeiten, die Datei zu bearbeiten.
1. **Über PC**:
- Stecken Sie die SD_Karte in Ihren PC
- Öffnen Sie die ***bootfs***-Partition
- Navigieren Sie zu den Ordner ```/firmware```
- Öffnen Sie die Datei ```config.txt```
- Kopieren und ersetzen Sie den Inhalt folgender, auf dem Repository zur Verfügung gestellten Datei
***[config.txt](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/config%20files/config_working.txt)***
, in die geöffnete ```config.txt```


2. **Über Raspberry Pi**


[Q1](https://www.diyengineers.com/2022/04/21/a4988-how-to-use-with-arduino-or-nodemcu-esp8266/) 
[Q2](https://www.diyengineers.com/2022/04/21/a4988-how-to-use-with-arduino-or-nodemcu-esp8266/) 
[Q3](https://www.diyengineers.com/2022/04/21/a4988-how-to-use-with-arduino-or-nodemcu-esp8266/) 