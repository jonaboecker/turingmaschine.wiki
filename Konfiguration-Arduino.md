# Konfiguration Arduino
Die Konfiguration beschreibt die Verkabelung und Funktion der zwei Arduinos, um das Projekt nachvollziehbar zu machen und bei einem möglichen Defekt eine einfache Austauschbarkeit zu gewährleisten.

---
## Arduino für Lichtschranke und Taster
Der Arduino sorgt für die Ansteuerung der Tasterverkabelung über den Expander sowie des Lichtbandmoduls. Er ist direkt mit dem Netzteil verbunden und wird in der Netzteilbox angebracht.

### Verkabelung
| Arduino     | Bauteil        | Voltage | Beschreibung                         |
|-------------|----------------|---------|--------------------------------------|
| D4          | Lichtmodul     | [sieht Elektrische Doku](https://github.com/jonaboecker/turingmaschine/wiki/Elektrische-Dokumentation)      | Steuerung des Lichtbandes            |
| SCL         | Expander       | SCL     | Taktleitung für I2C-Kommunikation    |
| SCA         | Expander       | SCA     | Datenleitung für I2C-Kommunikation   |
| GROUND      | Expander       | GROUND  | Masseverbindung des Expanders        | 
| GROUND      | Netzteil | GROUND  | Gemeinsame Masse für Stromversorgung |
| +V5         | Netzteil | +V5     | Spannungsversorgung (5V)             |

### Code
Der I²C-Expander (MCP23017) empfängt Tastenbefehle und gibt sie an den Arduino weiter. Dieser schaltet daraufhin die LED-Farben der WS2812B-Leiste um.
📂 [io_band.ino auf GitHub](https://github.com/jonaboecker/turingmaschine/tree/main/arduino/io_band)
---
## Arduino für Stepper, Lichtsensor und Lichtschranke:
Dieser Arduino ist über eine serielle Schnittstelle verbunden und steuert die Sensorik des Roboters darüber. Er regelt die Lichtschranke, den Lichtsensor für die Farberkennung, die Stepper für die Fortbewegung sowie das Drücken der Taster. Der Code sendet eine Antwort zurück und übermittelt diese an das Hauptprogramm.

### Verkabelung 
| Arduino | Bauteil | Voltage | Beschreibung |
|-------------|----------|--------|--------------|
| A0          | Lichtschranke |OUT      | Ausgangssignal der Lichtschranke|
| A1          | Lichtsensor   |S0       | Steuerung für Frequenz-Skalierung |
| A2          | Lichtsensor   |S1       | Steuerung für Frequenz-Skalierung |
| A3          | Lichtsensor   |S3       | Auswahl der Fotodioden  |
| A4          | Lichtsensor   |S2       | Auswahl der Fotodioden  |
| A5          | Lichtsensor   |OUT      | Frequenzsignal für Farbmessung | 
| D2          | Treiber (1)      |STEP     | Schritt-Signal für Schrittmotor |
| D3          | Treiber (1)      |DIRECTION| Drehrichtung des Motors|
| D4          | Treiber (1)      |SLEEP    | Energiesparmodus des Treibers|
| D5          | Treiber (1)      |M3       | Mikrostepping-Einstellung  |
| D6          | Treiber (1)      |M2       | Mikrostepping-Einstellung |
| D7          | Treiber (1)      |M1       | Mikrostepping-Einstellung |
| D8          | Treiber (2)      |STEP     | Schritt-Signal für Schrittmotor |
| D9          | Treiber (2)      |DIRECTION| Drehrichtung des Motors|
| D10         | Treiber (2)      |SLEEP    | Energiesparmodus des Treibers|
| D11         | Treiber (2)      |M3       | Mikrostepping-Einstellung  |
| D12         | Treiber (2)      |M2       | Mikrostepping-Einstellung |
| D13         | Treiber (2)      |M1       | Mikrostepping-Einstellung |
| GROUND      | Netzteil   |GROUND   | Masseverbindung |

### Code
Der Arduino empfängt Befehle über die serielle Schnittstelle vom Raspberry Pi, die in der Datei [hardware_control.py](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/hardware_control.py) verarbeitet werden. Anschließend führt der Arduino die entsprechenden Aktionen aus und sendet eine Antwort zurück.

- Verfügbare Befehle:
    - MOVE – Bewegt den Schrittmotor in eine bestimmte Richtung mit festgelegten Parametern.
    - TOGGLE – Simuliert einen Tastendruck durch Bewegung des Arm-Motors.
    - LIGHT – Liest die Lichtschranke aus und gibt zurück, ob ein Objekt erkannt wurde.
    - COLOR – Misst die Farbe mit dem TCS3200-Sensor und bestimmt, ob das Objekt rot, blau oder farblos ist.
    - SETUP – Initialisiert die Motoren, Sensoren und versetzt die Hardware in den Betriebsmodus.
    - CLEANUP – Deaktiviert die Motoren und versetzt sie in den Ruhemodus.

📂 [sensorik_UART.ino auf GitHub](https://github.com/jonaboecker/turingmaschine/blob/main/arduino/steppermotor_example/sensorik_UART.ino)
---