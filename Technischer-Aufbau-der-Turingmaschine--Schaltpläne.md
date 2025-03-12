# Verkabelung: Technischer Aufbau der Turingmaschine
## Netzteil
- Das Netzteil stellt die 5V- und Ground-Versorgung bereit und versorgt sämtliche Komponenten – vom Raspberry Pi bis hin zu weiteren Bauteilen – mit Strom.

Anmerkung 
- 🔴 +5V ist Rot
- ⚫ Ground ist Schwarz

- Das Netzteil muss mit einem Kaltgerätestecker eingesteckt werden

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Netzteil_5V_Ground.png)

## Rasberry
![](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/assets/raspberry-pi-gpio.jpg?raw=true)

### Stromversorgung Rasberry

| **Netzteil** | **Raspberry Pi Pin** |                                     
|------------------------|--------------------|
| **VCC**                | Pin 2 (5V)         |                             
| **VCC**                | Pin 4 (5V)         |                                    
| **GROUND**             | Pin 6 (GROUND)     |                   
| **GROUND**             | Pin 9 (GROUND)     | 

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Stromversorgung_Rasberry_und_Display.png)

⚫ Schwarzes Kabel
🔴 Rotes Kabel

1. 🔴 PIN 4 und ⚫ PIN 6
2. ⚫ PIN 9
3. 🔴 PIN 2
4. Stomversorgung Display

## Display 
![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Display_Anschluss.png)


## Roboter

Um die beiden Schrittmotoren und den Lichtsensor im Roboter anzusteuern, werden sie über eine Kabelkette mit Strom und Signalen versorgt.

[](https://github.com/jonaboecker/turingmaschine/blob/main/assets/roboter_VGA.png)

Damit die Komponenten richtig angeschlossen sind, müssen folgende Verbindungen hergestellt werden:

#### Lichtsensor
![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/VGA_Lichtsensor.png)
1. Reihenfolge egal S0 und S1 muss angeschlossen sein

#### Schrittmotoren
![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Steppermotoren_Anschluss.png)

1. 🔵 Steppermotor mit Kabelbinder
2. 🟢 Steppermotor Kabel ohne Kabelbinder

Damit sich der Roboter korrekt bewegt, muss der VGA-Stecker zusammengesteckt und die herausführenden Kabel richtig angeschlossen werden.

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/cabel_chain_output_cabel.png)

1. Rot (-5V) und Schwarz (Ground) direkt an das Netzteil anschließen.
2. Direkt mit dem Arduino verbinden (Pins A1 bis A5).
3. 🔵 Mit dem ersten Treibermodul verbinden. (Kabelbinder gehört Kabelbinder Steppermotor)
4. 🟢 Mit dem zweiten Treibermodul verbinden.

## Treibermodul

## Arduino für Roboter
#### Verkabelung
- Motorstepper (D2 bis D7) 
- Armstepper (D8 bis D13)
- Lichtschranke (A0)
- Lichtsensor (A1 bis A5)

Genaueres unter
[Konfiguration Arduino - Arduino für Stepper, Lichtsensor und Lichtschranke](Konfiguration-Arduino)

# Lichtschranke und Taster

## LED - Modul

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/RGB_LED_Voltage_supply_module.jpg?raw=true)

Nachschauen unter 
[Elektrische Dokumentation - LED-Modul](Elektrische-Dokumentation)

## Expander

### Arduino - LED-Modul und Tastermatrix
Genaueres unter
[Konfiguration Arduino - Arduino für Lichtschranke und Taster](Konfiguration-Arduino)
 
