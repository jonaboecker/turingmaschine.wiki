# Benutzeranleitung: Elektronik für Turingmaschine

Diese Dokumentation beschreibt detailliert den Zusammenbau und Verkabelung der technischen und elektrischen Umsetzung der Turingmaschine. Zudem werden alle Konfigurationsschritte bezüglich der Hardware und das mögliche Austauschen defekter Bauteile besprochen.

---

## Schrittmotoren Treiber-Modul

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Steppermotor_controlling_and_voltage_supply_module.jpg?raw=true)

### Kalibrierung

1. **Spannungs-Modul**

***Vor dem erstmaligen Bedienen, das Potentiometer mindestens 10-mal gegen den Uhrzeigersinn drehen!***

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Spannungswandler_bedienung.png?raw=true)

***Nach Anschluss der Eingangsspannung und des Multimeters, Potentiometer im Uhrzeigersinn drehen, bis der Betrag der Spannung circa 12V beträgt. Eingangslast darf 2A nicht übersteigen!***

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Spannungswandler_Kalibrierung.jpg?raw=true)

2. **Treiber-Modul**

***Für das Begrenzen des Stroms für den Schrittmotor kann folgende Faustregel hergezogen werden: (Schrittmotor Ampere per Phase in Ampere) / 2.5 Ohm***
'''2A / 2.5 Ohm = 0.8'''
***Anschließend mit einem Schraubenzieher "Current Limit Control" Regler verstellen, bis circa ein Wert von 0.8V angezeigt wird.*** 

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Treiber_Kalibrieren.jpg?raw=true)

### Pinbelegung und Ansteuerung:

1. **Schrittmotor**:

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/17HE19-2004S_Steppermotor_Pinout.png?raw=true)

2. **Treiber**

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/A4988_Driver_Pinout.png?raw=true)

3. **Mapping Schrittmotor Pins auf Treiber Pins**

| Stepper Motor Pin | Driver Pin |
|---------------|---------------|
| Pin 1 (A+) | 1A |
| Pin 2 (B+) | 2A |
| Pin 3 (A-) | 1B |
| Pin 4 (B-) | 2B |

4. **Stromversorgung**

#### Mit auf Treiber-Modul verbaut

| Voltage | Driver Pin |
|---------------|---------------|
| +12V | VMOT |
| Ground 12V | GROUND |
| +5V | VDD |
| Ground 5V | GROUND |

### Schaltplan
***unvollständig***

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Schaltplan_Steppermotor_Modul.png?raw=true)

### Driver and Stepper Motor Guide
[Guide](https://www.diyengineers.com/2022/04/21/a4988-how-to-use-with-arduino-or-nodemcu-esp8266/) 

---

## LED-Modul

### Pinbelegung und Ansteuerung:

| Voltage & Arduino | Driver Pin |
|---------------|---------------|
| +5V | 1 |
| Ground 5V | 2 |
| Arduino GROUND | 3 |
| Arduino D4 | 4 |

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/RGB_LED_Voltage_supply_module.jpg?raw=true)

---

## TCS3200 Farbsensor
***Der Farbsensor verwendet Photodioden und Filter, um Licht in drei Farbkanälen (Rot, Grün, Blau) zu messen.***

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/TCS3200_Pinout.png?raw=true)

### Pinbelegung und Ansteuerung:
| Voltage & Arduino | Raspberry Pi Pin | Beschreibung |
|---------------|------------------|--------------|
| +5V           | -                | Versorgungsspannung |
| Ground        | -                | Masse |
| S0            | Pin 16 (GPIO23)  | Steuerung für Frequenz-Skalierung |
| S1            | Pin 18 (GPIO24)  | Steuerung für Frequenz-Skalierung |
| S2            | Pin 13 (GPIO27)  | Auswahl der Fotodioden (Rot, Grün, Blau) |
| S3            | Pin 15 (GPIO22)  | Auswahl der Fotodioden (Rot, Grün, Blau) |
| OUT           | Pin 11 (GPIO17)  | PWM-Ausgang (Frequenzsignal für Farbmessung) |

***Pins S2 und S3 steuern den Sensor auf einen der Farbkanäle:***
'''Rot: S2=LOW, S3=LOW'''
'''Blau: S2=LOW, S3=HIGH'''
'''Grün: S2=HIGH, S3=HIGH'''

***Die Pins **S0** und **S1** steuern die **Frequenzausgabe** des Sensors, wodurch die Empfindlichkeit der Ausgabe angepasst werden kann:***
'''*S0=HIGH, S1=HIGH**: **100% Output Frequency (maximale Empfindlichkeit)'''

## Lichtschranke

| Voltage | Arduino |
|---------------|---------------|
| +5V | - |
| Ground 5V | - |
| OUT | A0 |