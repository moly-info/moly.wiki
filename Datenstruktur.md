## Header-Datei
Beinhaltet alle Prototypen 

## Hauptmodul
Ausführen des Programms und Hauptverlauf des Spiels:- Starten- Anlegen Benutzer- Hauptnavigation- Einlesen aller Daten in den Heap (aus Datei)- Stellt Funktionen zur Datenabfrage bereit (bzw. übergibt Speicherort)

## Spielmechanik
Stellt eine Hauptfunktion "Spielzug()" zur VerfügungDiese wird aufgerufen, wenn der Spieler am Zug ist. Alle Eingabeaufforderungen regelt das Modul für sich

## Spielfeld
Stellt die Hauptfunktion "screen_update()" bereit.Dann wird die Ausgabe auf alle aktuellen Daten geupdatete und schafft einen klaren Überblick über den aktuellen Stand des Spiels.

## Aktionssystem
Stellt die Hauptfunktion "action()" bereit.Diese Funktion wird aufgerufen, wenn der Spieler oder die KI auf ein Aktionsfeld kommt. Alles andere wird intern geregelt.

## KI
Stellt die Hauptfunktion "KI-Spielzug()" bereit und kann die Funktionen des Moduls Spielmechanik mitverwenden und simuliert den Computer-Gegner.



***

# Variablenstruktur

Alle Variablen sind im Heap und werden im Hauptmodul deklariert. An die einzelnen Modulen wird nur auf Nachfrage die Adresse (Zeiger) auf die jeweiligen Daten übergeben.

## Speichervariablen für Spielablauf
Datentyp     | Name        | Beschreibung |
| ------------ |:-------------:|:-----|
|char[]|name_player|einhaltet den Namen des Spielers|
|int|money_player|Kontostand des Spielers|
|int|money_ki|Kontostand der KI|
|int|position_playerP|osition des Spielers auf dem Spielfeld|
|int|position_ki|Position der KI auf dem Spielfeld|
|struct field*|matchfield|Array in dem jedes Element ein Feld auf dem Spielplan beschreibt|
|int[]|colour_player|Anzahl der Straßen in den einzelnen Farben des Spielers|
|int[]|colour_ki|Anzahl der Straßen in den einzelnen Farben der KI|
|int|number_streets|Anzahl der verschiedenen Felder|
|struct actioncard*|actioncards|Array in dem alle zur Verfügung stehenden Aktionskarten gespeichert werden|

## Datenstruktur field
| Datentyp     | Name        | Beschreibung |
| ------------ |:-------------:| :-----|
|int|owner|Wem gehört das Feld (0 = niemand, 1 = Spieler, 2 = KI)|
|Char[]|name|Straßennamen / Aktionsfeldname|
|char|colour|Farbkategorie (Davor im Katalog festgelegt)|
|int|price|Kaufpreis|
|int[6]|rent|Mietpreise mit verschiedenen Häuseranzahl|
|(int)|(mortgage)|(Hypothekenwert)|
|int|house|Anzahl der Häuser|
|int[4]|price_house|Kaufpreis des 1., 2., 3. und 4. Hauses|


## Datenstruktur actioncard
| Datentyp     | Name        | Beschreibung |
| ------------ |:-------------:| :-----|
|char[20]|title|Aussagekräftige Bezeichnung für die Aktionskarte|
|char[300]|text|Text der auf der Karte steht (wird mit ausgegeben)|
|int|gegner_minus|Betrag der dem gegnerischen Spieler abgezogen wird|
|int|gegner_plus|Betrag der dem gegnerischen Spieler gutgeschrieben wird|
|int|player_minus|Betrag der dem Spieler, der die Karte gezogen hat,  abgezogen wird|
|int|player_plus|Betrag der dem Spieler, der die Karte gezogen hat, gutgeschrieben wird|

Achtung: der Begriff player ist in diesem Zusammenhang nicht unbedingt der Computerbenutzer sondern kann auch die KI sein.