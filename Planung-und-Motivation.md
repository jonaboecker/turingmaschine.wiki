# Planung und Motivation

## Vorwort
Dieses Projekt hat das Ziel, eine funktionierende Turing-Maschine zu bauen, die grundlegende Demonstrationsprogramme wie Inkrementieren, Sortieren oder Kopieren ausführen kann. Langfristig ist die Entwicklung einer programmierbaren und universell einsetzbaren Turing-Maschine angedacht, doch zunächst liegt der Fokus auf einer praxisnahen und realisierbaren Lösung.  

Ein zentraler Bestandteil der Planung ist die Analyse verschiedener Bauansätze – von LEGO über Holz bis hin zu anderen Materialien. Anschließend wird ein Konzept ausgewählt, das sich innerhalb des verfügbaren Zeit- und Budgetrahmens umsetzen lässt.  

Das Projekt wird im Wintersemester 2024/25 von einer Studentengruppe im Rahmen eines Teamprojekts unter der Leitung von Professor Staehle durchgeführt und soll als Lehrmittel für den Unterricht dienen.  

## Ursprünglicher Plan  

Der ursprüngliche Plan bestand aus zwei getrennten Einheiten zur Steuerung der Turing-Maschine:

### Ein Roboter, gesteuert von einem Raspberry Pi

**Aufgaben:**
- Steuerung von zwei Motoren
- Display-Ansteuerung
- Farbsensor-Auswertung

### Ein Arduino zur Steuerung des LED-Bands

**Aufgabe:**
- Steuerung eines LED-Bands
- Nutzung eines Kupferbands zur **Widerstandsmessung**, um zu bestimmen, auf welcher LED sich der Roboter befindet

### Zusammenbau auf einer Platte
- Alle Komponenten werden auf einer gemeinsamen Platte montiert, um eine **stabile und kompakte Bauweise** zu gewährleisten.
- Mit einer Kabelverbindung wird der Roboter mit Strom versorgt.

### Stromversorgung per Netzteil
- **Hauptverbraucher:** **LED-Band (24V)** mit dem größten Leistungsbedarf
- **Stepper:** Wird über einen **geeigneten Spannungswandler** mit den jeweiligen Spannungen versorgt.

## Abweichungen
- Statt Widerstandsmessung wurde eine Tastmatrix implementiert, da diese sicherer ist und der Widerstand des Kupferbandes zu niedrig war.
- Die Ansteuerung der Steppermotoren erfolgt über ein Arduino statt über den Raspberry Pi, da die Raspberry Pi Pins 5V nicht vertragen, während das Bauteil jedoch 5V liefert.
