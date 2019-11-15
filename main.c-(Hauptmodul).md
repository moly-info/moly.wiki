_Im Folgenden wird der genaue Aufbau des Hauptmoduls beschrieben und erklärt:_

Das Hauptmodul enthält die _main()_ Funktion und ist somit das Modul das alle Module benötigt und verbindet. Zu Spielbeginn organisert das Modul das komplette Spiel und fungiert im Prinzip als "Spielleiter".

***
## Interne Variablen
#### int turn
In dieser Variable wird gespeichert, wer gerade am Zug ist. Dies erleichtert die koordination während dem Spiels. Zudem ist die Variable nötig, um den Spielstand zu speichern und einen alten Spielstand wieder laden zu können.

***
## Interne Funktionen

#### int fetch_data(void)
| Vorraussetzung     | Beschreibung      |
| ------------ |-------------|
|streetdata.txt|In dieser Datei sind alle Daten der einzelnen Spielfelder einzutragen.|

Die Funktion öffnet die Datei streetdata.txt die folgendermaßen aufgebaut ist:
Jede Zeile steht für ein Feld. Alle einzelnen Daten zu dieser Straße stehen in der festgelegten Reihenfolge (Name, Farbe, Preis, Miete mit Häusern, Anzahl der Häuser) hintereinander und sind mit der Zeichenfolge ,; getrennt.
Die Funktion zählt, wie viele Felder vorhanden sind, reserviert den Speicherplatz für einen Array der Datenstruktur field und schreibt alle Daten in diesen Array. Als Owner wird immer 0 (entspricht niemandem) eingetragen.
Rückgabewert ist 0 wenn alles fehlerfrei durchgelaufen ist (ansonsten return 1).

### int welcome(void)
Diese Funktion leitet das Spiel ein. Fragt nach dem Namen, informiert über den Kontostand etc. Zudem hat der Spieler die Mölichkeit das Regelwerk zu öffnen.
Rückgabewert ist 0 wenn alles fehlerfrei durchgelaufen ist (ansonsten return 1).

### int schreibe_data(void)
Diese Funktion ist eine reine Hilfsfunktion um das korrekte Einlesen der Straßendaten kontrollieren zu können.
Dabei werden einfach die wichtigsten Daten der Straßen nacheinander in der Konsole ausgegeben.
Rückgabewert ist 0 wenn alles fehlerfrei durchgelaufen ist (ansonsten return 1).

### void end(void)
Diese Funktion wird aufgerufen, wenn das Spiel beendet ist/wird. Sie gibt den Speicherplatz im Heap frei und verabschiedet sich vom Spieler.
Rückgabewert ist 0 wenn alles fehlerfrei durchgelaufen ist (ansonsten return 1).