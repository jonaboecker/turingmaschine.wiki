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
| Voltage | Arduino | Beschreibung |
|---------------|------------------|--------------|
| +5V           | -                | Versorgungsspannung |
| Ground        | -                | Masse |
| S0            | A1  | Steuerung für Frequenz-Skalierung |
| S1            | A2  | Steuerung für Frequenz-Skalierung |
| S2            | A3   | Auswahl der Fotodioden (Rot, Grün, Blau) |
| S3            | A5  | Auswahl der Fotodioden (Rot, Grün, Blau) |
| OUT           | A4  | PWM-Ausgang (Frequenzsignal für Farbmessung) |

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


## Tastermatrix


Beispielschaltplan mit 4 Tastern:

![1](https://github.com/user-attachments/assets/eb968e1d-9e38-4029-9ca0-2e6dde380633)

Schaltbeispiel:

![2](https://github.com/user-attachments/assets/8d35a4c9-3d86-4c13-85a6-5115bddc9e99)
![3](https://github.com/user-attachments/assets/48531432-f194-4b90-a829-2b60dc172b09)

# I/O-Expander-Platine
![IMG-20250312-WA0007](https://github.com/user-attachments/assets/b0ac95f7-a2dc-4107-98c4-e6d6dde290b5)

Blau: B-Eingänge,
rot: A-Eingänge,
Grün: SDA,
Weiß: SCL,
rot(lang): Spannungsversorgung I/O-Expander
schwarz(lang): Masse I/O-Expander

![12](https://github.com/user-attachments/assets/e6871438-c234-45c8-a8b6-93e364199341)


Rot: Anschluss Taster Platine

# Taster platine
![20250309_154536](https://github.com/user-attachments/assets/cf609a08-d4b3-40cc-98cd-fccca7d91b86)

Blau: B-Eingänge,
Schwarz&weiß: taster Anschluss

![13](https://github.com/user-attachments/assets/97c3e276-003e-42db-9f89-9de24118693c)

Blau: B-Eingänge,
Gelb: A-Eingänge,
Rot: Tasteranschluss


# So sind die taster angeschlossen:

![Taster erklärung](https://github.com/user-attachments/assets/fda39311-a0e9-4df3-bebc-4e8068765e85)
