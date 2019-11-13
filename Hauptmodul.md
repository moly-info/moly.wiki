_Im Folgenden wird der genaue Aufbau des Hauptmoduls beschrieben und erklärt:_

Das Hauptmodul enthält die _main()_ Funktion und ist somit das Modul das alle Module benötigt und verbindet. Zu Spielbeginn organisert das Modul das komplette Spiel und fungiert im Prinzip als "Spielleiter".

***

***
### int fetch_data(void)
| Vorraussetzung     | Beschreibung      |
| ------------ |-------------|
|streetdata.txt|In dieser Datei sind alle Daten der einzelnen Spielfelder einzutragen.|

Die Funktion öffnet die Datei streetdata.txt die folgendermaßen aufgebaut ist:
Jede Zeile steht für ein Feld. Alle einzelnen Daten zu dieser Straße stehen in der festgelegten Reihenfolge (Name, Farbe, Preis, Miete mit Häusern, Anzahl der Häuser) hintereinander und sind mit der Zeichenfolge ,; getrennt.
Die Funktion zählt, wie viele Felder vorhanden sind, reserviert den Speicherplatz für einen Array der Datenstruktur field und schreibt alle Daten in diesen Array. Als Owner wird immer 0 (entspricht niemandem) eingetragen. 