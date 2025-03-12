# Verkabelung: Technischer Aufbau der Turingmaschine
## Netzteil
- Das Netzteil stellt die 5V- und Ground-Versorgung bereit und versorgt sämtliche Komponenten – vom Raspberry Pi bis hin zu weiteren Bauteilen – mit Strom.
- <span style="color:red;">Rot</span> = +5V, <span style="color:black;">Schwarz</span> = Ground
- Das Netzteil muss mit einem Kaltgerätestecker eingesteckt werden

[](https://github.com/jonaboecker/turingmaschine/blob/main/assets/Netzteil_%V_Ground.png)

## Rasberry
![](https://github.com/jonaboecker/turingmaschine/blob/main/raspberry/assets/raspberry-pi-gpio.jpg?raw=true)

## Stromversorgung Rasberry

| **Netzteil** | **Raspberry Pi Pin** |                                     
|------------------------|--------------------|
| **VCC**                | Pin 2 (5V)         |                             
| **VCC**                | Pin 4 (5V)         |                                    
| **GROUND**             | Pin 6 (GROUND)     |                   
| **GROUND**             | Pin 9 (GROUND)     | 


## Display 


## Roboter

Um die beiden Schrittmotoren und den Lichtsensor im Roboter anzusteuern, werden sie über eine Kabelkette mit Strom und Signalen versorgt.

[](https://github.com/jonaboecker/turingmaschine/blob/main/assets/roboter_VGA.png)

Damit die Komponenten richtig angeschlossen sind, müssen folgende Verbindungen hergestellt werden:

#### Lichtsensor
![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/VGA_Lichtsensor.png)
1. Reihenfolge egal S0 und S1 muss angeschlossen sein

#### Schrittmotoren


Damit sich der Roboter korrekt bewegt, muss der VGA-Stecker zusammengesteckt und die herausführenden Kabel richtig angeschlossen werden.

![](https://github.com/jonaboecker/turingmaschine/blob/main/assets/cabel_chain_output_cabel.png)

1. Rot (-5V) und Schwarz (Ground) direkt an das Netzteil anschließen.
2. Direkt mit dem Arduino verbinden (Pins A1 bis A5).
3. Mit dem ersten Treibermodul verbinden. (Kabelbinder gehört Kabelbinder Steppermotor)
4. Mit dem zweiten Treibermodul verbinden.

# Treibermodul

# Arduino für Roboter
Verkabelung:
- Motorstepper (D2 bis D7) 
- Armstepper (D8 bis D13)
- Lichtschranke (A0)
- Lichtsensor (A1 bis A5)

![Arduino für Stepper, Lichtsensor und Lichtschranke](https://github.com/jonaboecker/turingmaschine/wiki/Konfiguration-Arduino)

# Lichtschranke und Taster
