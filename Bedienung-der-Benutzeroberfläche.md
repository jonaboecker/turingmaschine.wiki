# Benutzeroberfläche - TMZA

## Navigation

Am unteren Bildschirmrand können Sie zwischen den Bereichen wechseln:
- Startseite
- Aktuelles Programm
- [Einstellungen](https://github.com/jonaboecker/turingmaschine/wiki/Einstellungen)
- Dokumentation
Dies Funktioniert auch bei laufendem Programm, dieses wird im Hintergrund weiterhin ausgeführt.

## Programme Hochladen

**Voraussetzungen**
- Die Programmdatei muss im .txt Format vorliegen
- Eine Programmiersprache muss ausgewählt sein

**Schritte zum Hochladen**
1. Klicken Sie auf "Datei auswählen"
2. Wählen Sie Ihre .txt Programmdatei aus
3. Wählen Sie die entsprechende Programmiersprache aus dem Dropdown-Menü "turingmachinesimulator.com"
4. Klicken Sie auf "Neues Programm hochladen"

Das System prüft automatisch Ihr Programm auf Fehler und zeigt gegebenenfalls Fehlermeldungen an.

## Programme Ausführen

**Programm starten**
1. Wählen Sie das gewünschte Programm aus dem Dropdown-Menü "Programm"
2. Wählen Sie die Programmiersprache aus dem Dropdown-Menü "Sprache"
3. Nutzen Sie die Steuerungsbuttons:
   - "Start": Führt das Programm aus
   - "Löschen": Entfernt das aktuelle Programm
   - "Herunterladen": Speichert das Programm lokal

## Tipps

- Stellen Sie sicher, dass Sie vor dem Hochladen die korrekte Programmiersprache gewählt haben
- Bei Fehlermeldungen überprüfen Sie die Syntax Ihres Programms entsprechend der gewählten Sprache

![image](https://github.com/user-attachments/assets/3b1d3cc9-5892-4495-8fec-20bd14d79a8e)

## Aktuelles Programm

**Programm-Status**
- Der aktuelle Zustand (Aktueller TM State) wird zusammen mit dem Programmnamen oben angezeigt
- Die Anzahl der ausgeführten Schritte (Ausgeführte Schritte) wird darunter eingeblendet
- Die Aktuelle Position des Roboters, basierend auf den LEDs (Aktuelle Position) wird als letztes angezeigt

**Steuerungselemente**
Der aktuelle Steuerungsstatus leuchtet Blau, bei gestopptem Programm sind alle Steuerungselemente grau.
- Play: Setzt die Ausführung aus dem Pausezustand fort
- Pause: Pausiert die Ausführung temporär
- Stop: Beendet die Ausführung vollständig
_Die Pause-/Stop Funktionalitäten können nur in bestimmten Zuständen der Turingmaschine ausgeführt werden. Es könnte daher einen Moment dauern, bis die Maschine wirklich pausiert/stoppt._

### Geschwindigkeitseinstellung

**Speed-Regler**
- Nutzen Sie den Schieberegler, um die Ausführungsgeschwindigkeit anzupassen
- Nach links: Langsamere Ausführung
- Nach rechts: Schnellere Ausführung

### Nothalt
Mit klick auf **Emergency Stop** wird die Maschine sofort gestoppt, allerdings gleichzeitig auch alle zugehörigen Daten der Programmausführung gelöscht.

### Tipps

- Nutzen Sie die Pause-Funktion, um die Ausführung Schritt für Schritt zu analysieren
- Passen Sie die Geschwindigkeit an, um die Programmausführung besser nachvollziehen zu können
- Im Fehlerfall werden die Fehlermeldungen in Rot dargestellt.

![image](https://github.com/user-attachments/assets/4b82da86-e2e3-48f4-b767-7888ee854e60)

