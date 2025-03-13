# Technischer Aufbau der Turingmaschine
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

Um eine stabile Stromversorgung zu gewährleisten wird vom Rasberry vom Netzteil zwei mal mit 5V und Ground

⚫ Schwarzes Kabel
🔴 Rotes Kabel

1. 🔴 PIN 4 und ⚫ PIN 6
2. ⚫ PIN 9
3. 🔴 PIN 2
4. Stomversorgung Display

## Display 
Der Anschluss, der im vorherigen Bild (4.) gezeigt wird, wird mit dem Display verbunden. Das schwarzen Kabel (Ground)wird mit der 1 und das rote Kabel wird mit der 2 verbunden.

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Display_Anschluss.png)

Für die Bildübertragung wird ein DSI-Kabel mit den Rasberry und den Bildschrim verbunden.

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
Es gibt zwei Treiber-Module mit zwei passenden Kabeln dazu. Diese Kabel muss eine Seite an den Arduino die andere an das Treibermodul

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Treiber_Arduino_Kabel_beschriftet.png)

Die Stecker, die aus der Kabelkette kommen (3. und 4.), müssen mit den "Metallteilen" vom Treiber weg angesteckt werden.

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Treiber_cabel_chain.png)

An das Treibermodul muss die seiten angeschlossen werden welche einen leeren Steckplatz hat beim Kabel und das rotes Kabel soll nach außen.

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Treiber_Pin.png)

Das Rote und Schwarze Kabel das von Treibermodul weg geht wird mit den Netztteil verbunden.

## Lichtschranke
![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Lichtschranke.png)

Das Rote und Schwarze Kabel wird wieder mit den Netzteil verbunden und das blaue Kabel geht zum Arduino.

## Arduino für Roboter
#### Verkabelung
- Motorstepper (D2 bis D7) 
  - Hilfestellung: rotes Kabel auf D2
- Armstepper (D8 bis D13)
  - Hilfestellung: rotes Kabel auf D8
- Lichtschranke (A0)
- Lichtsensor(A1 bis A5)
  - Hilfestellung: weißes Kabel auf A1

Wichtig: Arduino muss noch mit den Ground des Netzteilsverbunden werden!!!

Genaueres unter
[Konfiguration Arduino - Arduino für Stepper, Lichtsensor und Lichtschranke](Konfiguration-Arduino)

## Arduino und Rapsberry (UART)

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/UART.png?raw=true)

Der Arduino und der Raspberry Pi werden über ein USB-zu-Serial (UART)-Kabel verbunden. Dieses Kabel ermöglicht die serielle Kommunikation zwischen beiden Geräten.

## LED-Band und Taster

### LED - Modul

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/RGB_LED_Voltage_supply_module.jpg?raw=true)

| Arduino | Lichtmodul |
|---------------|---------------|
| +5V | 1 |
| Ground 5V | 2 |
| Arduino GROUND | 3 |
| Arduino D4 | 4 |

### Tastermatrix

1. Schließt 5V an den PIN vom Netzteil
2. Verbinde die 2 außersten PINs miteinander um alle anderen Taster mit 5V zu versorgen

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Tastermatrix.png)

- Grün/Weiß: SDA/SCL mit den Arduino verbinden
- Schwarz: Ground Netzteil
- Rot: +5V Netzteil

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Tastermatrix_h.png)

#### Arduino - LED-Modul und Tastermatrix
Genaueres unter
[Konfiguration Arduino - Arduino für Lichtschranke und Taster](Konfiguration-Arduino)
 
