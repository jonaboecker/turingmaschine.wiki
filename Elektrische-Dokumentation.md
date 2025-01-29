# Benutzeranleitung: Elektronik für Turingmaschine

Diese Dokumentation beschreibt detailliert den Zusammenbau und Verkabelung der technischen und elektrischen Umsetzung der Turingmaschine. Zudem werden alle Konfigurationsschritte bezüglich der Hardware und das mögliche Austauschen defekter Bauteile besprochen.

---

## Schrittmotoren Treiber-Modul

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


| Voltage | Driver Pin | Pin Position |
|---------------|---------------|---------------|
| +12V | VMOT | 8 |
| Ground 12V | GROUND | 9 |
| +5V | VDD | 14 |
| Ground 5V | GROUND | 15 |

