# Benutzeranleitung: Raspberry Pi 5

Diese Dokumentation beschreibt die Konfiguration des Raspberry Pi 5. Alle Konfigurationsschritte bezüglich der Software und mögliche Schritte zum Debuggen werden ebenfalls bestmöglich beschrieben.

---

## Touch-Display

Zur Konfiguration des Displays und der Verifizierung der Touchfunktion sind folgende Schritte zu befolgen:

### Initiale Konfiguration [Q1](https://www.amazon.de/dp/B0CFDXZCHM?ref=cm_sw_r_cp_ud_dp_7J1ZR92T6FRQVCDK3Z2Q&ref_=cm_sw_r_cp_ud_dp_7J1ZR92T6FRQVCDK3Z2Q&social_share=cm_sw_r_cp_ud_dp_7J1ZR92T6FRQVCDK3Z2Q&_encoding=UTF8&psc=1&skipTwisterOG=1)

#### **config.txt**:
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
- Öffnen Sie das Terminal
- Führen Sie folgenden Befehl aus: ```sudo nano /boot/firmware/config.txt```
- Kopieren und ersetzen Sie den Inhalt folgender, auf dem Repository zur Verfügung gestellten Datei
***[config.txt](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/config%20files/config_working.txt)***
, in die geöffnete ```config.txt```

#### **cmdline.txt**:
Zu finden unter: 
```/boot/firmware/``` 

Es gibt zwei Möglichkeiten, die Datei zu bearbeiten.
1. **Über PC**:
- Stecken Sie die SD_Karte in Ihren PC
- Öffnen Sie die ***bootfs***-Partition
- Navigieren Sie zu den Ordner ```/firmware```
- Öffnen Sie die Datei ```cmdline.txt```
- Kopieren und ersetzen Sie den Inhalt folgender, auf dem Repository zur Verfügung gestellten Datei
***[cmdline.txt](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/config%20files/cmdline_working.txt)***
, in die geöffnete ```cmdline.txt```

2. **Über Raspberry Pi**
- Öffnen Sie das Terminal
- Führen Sie folgenden Befehl aus: ```sudo nano /boot/firmware/cmdline.txt```
- Kopieren und ersetzen Sie den Inhalt folgender, auf dem Repository zur Verfügung gestellten Datei
***[cmdline.txt](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/config%20files/cmdline_working.txt)***
, in die geöffnete ```cmdline.txt```

#### **Aktivieren des I²C-Bus**: [Q2](https://pi3g.com/enabling-and-checking-i2c-on-the-raspberry-pi-using-the-command-line-for-your-own-scripts/) 
Auch hier gibt wieder mehrere Möglichkeiten, den I²C-Bus zu aktivieren.
Zunächst sollte jedoch getestet werden, ob dieser nicht bereits aktiviert ist.
***Hierzu sind folgenden Schritte nötig:***
- Öffnen Sie das Terminal
- Führen Sie folgenden Befehl aus: ```sudo raspi-config nonint get_i2c```
- Falls Sie eine ***0*** als Wert erhalten: I²C ist ***aktiv***
- Falls Sie eine ***1*** als Wert erhalten: I²C ist ***inaktiv***

***Wenn I²C inaktiv ist:***
- Öffnen Sie das Terminal
- Führen Sie folgenden Befehl aus: ```sudo raspi-config nonint do_i2c 0```
- Neustart

### Prüfen der aktiven I²C Verbindung [Q3](https://learn.adafruit.com/scanning-i2c-addresses/raspberry-pi) 
Um zu testen, ob durch den aktivierten I²C-Bus ein Touch-Display erkannt wird:
- Öffnen Sie das Terminal
- Führen Sie folgenden Befehl aus, um die nötigen Tools zur Prüfung zu installieren: ```sudo apt-get install i2c-tools```
- Führen Sie folgenden Befehl aus, um erkannte I²C-Devices abzugreifen: ```i2cdetect -y 1```
- Falls ein Gerät erkannt wurde:
![](https://cdn-learn.adafruit.com/assets/assets/000/104/693/original/sensors_Screenshot_from_2021-09-16_10-55-46.png?1631814965?raw=true)
- Falls kein Gerät verbunden ist:
![](https://cdn-learn.adafruit.com/assets/assets/000/104/695/original/sensors_Screenshot_from_2021-09-16_11-05-56.png?1631815818?raw=true)

### Weitere Quellen und Debug Möglichkeiten

***Debugging***
- [Raspberry konfigurieren](https://github.com/jonaboecker/turingmaschine/issues/11)

***Official Docs***
- [Offizielle Raspberry Pi Dokumentation](https://www.raspberrypi.com/documentation/accessories/display.html)


