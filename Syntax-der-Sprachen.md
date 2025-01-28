# Benutzeranleitung: Syntax für Turingmaschinen

Diese Anleitung beschreibt, wie Sie Turingmaschinenprogramme für die TMzA erstellen können. Die Anwendung unterstützt zwei Syntax-Stile: **turingmachinesimulator.com-Syntax** und **turingmachine.io-Syntax**. Lesen Sie die jeweilige Beschreibung, um die richtige Syntax zu verwenden.

---

## turingmachinesimulator.com-Syntax

Die [turingmachinesimulator.com-Syntax](https://turingmachinesimulator.com/) ist wie folgt definiert:

### Struktur:

1. **Konfigurationsabschnitt** (am Anfang des Codes):
   ```
   name: [Name_der_Maschine]
   init: [Initialzustand]
   accept: [Akzeptierender_Zustand_1], [Akzeptierender_Zustand_2], ...
   ```

   - `name`: Der Name der Turingmaschine.
   - `init`: Der Initialzustand, in dem die Maschine startet.
   - `accept`: Eine Liste von akzeptierenden Zuständen. Gibt es keinen akzeptierenden Zustand darf die `accept`-Marke nicht verwendet werden

2. **Übergangsfunktionen (Delta-Funktionen):**
   ```
   [Aktueller_Zustand],[Gelesenes_Symbol]
   [Neuer_Zustand],[Geschriebenes_Symbol],[Richtung]
   ```
   
   - `Aktueller_Zustand`: Der Zustand, in dem sich die Maschine gerade befindet.
   - `Gelesenes_Symbol`: Das Symbol, das von der Maschine gelesen wird.
   - `Neuer_Zustand`: Der Zustand, in den die Maschine übergeht.
   - `Geschriebenes_Symbol`: Das Symbol, das auf das Band geschrieben wird.
   - `Richtung`: Die Richtung, in die der Schreib-/Lesekopf bewegt wird:
     - `>`: Rechts
     - `<`: Links
     - `-`: Keine Bewegung

### Beispiel:
```plaintext
name: Beispielmaschine
init: q0
accept: qAccept

q0,0
q1,_,>
q1,1
q2,_,<
q2,_
qAccept,_,-
```

## Symbolbeschränkungen

In dieser Syntax dürfen nur die folgenden Symbole verwendet werden
- `0`  (LED-Rot)
- `1`  (LED-Blau)
- `_`  (LED aus)

Alle anderen Symbole werden als Fehler interpretiert.

---

## turingmachine.io-Syntax

Die [turingmachine.io-Syntax](https://turingmachine.io/) bietet eine alternative Beschreibung der Turingmaschine und ist wie folgt aufgebaut:

### Struktur:

1. **Initiale Konfiguration**:
   ```
   start state: [Startzustand]
   accept states: [Akzeptierender_Zustand_1], [Akzeptierender_Zustand_2], ...
   table:
   ```
   - `start state`: Der Startzustand der Maschine.
   - `accept states`: Eine Liste von akzeptierenden Zuständen. Gibt es keinen akzeptierenden Zustand darf die `accept`-Marke nicht verwendet werden
   - `table`: Beginn der Zustandsübergangstabelle.

2. **Übergangstabelle:**
   ```
   [Zustand]:
     [Symbol]: [Anweisung]
   ```
   - `[Zustand]`: Der aktuelle Zustand.
   - `[Symbol]`: Das gelesene Symbol.
   - `[Anweisung]`: Die Anweisungen für die Maschine. Diese kann folgende Formate haben:
     - `{write: [Symbol], move: [Richtung], [Zielzustand]}`
     - Verkürzt:
       - `R`: Bewegung nach rechts (Richtung `>`).
       - `L`: Bewegung nach links (Richtung `<`).
       - `{write: [Symbol], L: [Zielzustand]}`: Schreiben eines Symbols und Bewegung nach links.

### Beispiel:
```plaintext
blank: ' '
start state: q0
table:
  q0:
    ' ': {write: 0, R: q1}
  q1:
    ' ': {write: 1, L: qAccept}
  qAccept:
```

## Symbolbeschränkungen

In dieser Syntax dürfen nur die folgenden Symbole verwendet werden
- `0`  (LED-Rot)
- `1`  (LED-Blau)
- ` `  (LED aus)

Alle anderen Symbole werden als Fehler interpretiert.

---

## Fehler und Warnungen

1. **Fehlende Initialkonfiguration:**
   - Der Name der Maschine, der Initialzustand oder akzeptierende Zustände fehlen.

2. **Ungültige Symbole:**
   - Symbole, die nicht in der Liste der erlaubten Symbole sind, werden abgelehnt.

3. **Fehlende Zustandsübergänge:**
   - Jeder Zustand und jedes Symbol muss in der Übergangstabelle definiert sein.

4. **Ungültige Bewegungsanweisung:**
   - Bewegungen müssen `>`, `<` oder `-` (turingmachinesimulator.com-Syntax) bzw. `R`, `L` (turingmachine.io-Syntax) sein.

---

## Hinweise zur Verwendung

- Stellen Sie sicher, dass alle Zustände in der Übergangstabelle definiert sind.
- Vermeiden Sie leere oder unvollständige Anweisungen.
- Testen Sie Ihre Maschine mit verschiedenen Eingaben, um sicherzustellen, dass sie wie erwartet funktioniert.

---

Mit dieser Anleitung sollten Sie in der Lage sein, Turingmaschinenprogramme für die TMzA zu schreiben. Viel Erfolg!

