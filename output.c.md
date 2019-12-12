In diesem Modul wird die gesamte Ausgabe geregelt die nicht mit einfachen printf("Blablabla") realisert werden können. Beispiele dafür wären das Spielfeld, das Logo, Straßenkarten, Aktionskarten usw..
Zudem wird eine Funktion bereitstellt die bei der Auswahl von Optionen in Zahlenform die korrekte Eingabe kontrolliert und evtl eine neue Eingabe fordert.
***

### int show_file(char filename[15])
Einfache .txt Datei in der Konsole Zeilfe für Zeile ausgeben.

_Aufrufparameter:_ **char filename[15]**
Beim Aufrufen muss lediglich der Pfad/Dateiname als String übergeben werden. Beispiel dafür wäre "logo.txt". Hier wird die Textdatei logo im Hauptverzeichnis der Anwendung ausgelesen und ausgegeben.

_Rückgabeparamter:_ **int**
Hier können Fehler ausgewertet werden.
return 0: Es liegt kein Fehler vor
return 1: Funktion wurde vorzeitig abgebrochen, weil die Datei nicht geöffnet werden konnte(Fehler wird auch auf Konsole ausgegeben)

_Zusatzinfo:_ Es werden maximal 500 Zeichen pro Zeile ausgelesen.

***
 
### int matchfield_update(int field_id, char text[200], int action_id)
Aktualisierung des Spielfelds auf den aktuellen Spielstand. Auf Wunsch wird rechts neben dem Spielfeld auch noch die aktuelle Straßeninformationskarte bzw. aktuelle Aktionskarte angezeigt.
> ACHTUNG: Die komplette Ausgabe wird erst geleert. Somit sind alle Ausgaben weg!

_Aufrufparamter:_ **int field_id** , **char text[200]** und **int action_id**
Man hat die Möglichkeit eine Karte rechts vom Spielfeld ausgeben zu können. Sollte eine normale Straße ausgegeben werden gibt man beim 1.Parameter die Feld-ID durch. In der Regel ist dies die aktuelle Position des Players. Da alles Straßen in einem Array gespeichert sind fängt es bei 0 an kann maximal den Wert der Variable number_streets -1 haben.
Auch bei einem Aktionsfeld wird die field_id übergeben, da die Funktion eingenständig erkennt, dass es ein Aktionsfeld ist. Zudem sollte im 2.Parameter der Text der Aktionskarte übergeben werden. Dieser kann maximal 200 Zeichen enthalten. Dafür ist in action_id die ausgeählte Aktionskarte auch zu übermitteln!

==> matchfield_update(Nummer des Feldes, "Bei Aktionskarten den Text ansonsten NULL");



***

## Interne Funktionen
Die folgenden Funktionen arbeiten nur innerhalb des Moduls und werden den anderen Modulen nicht zur Verfügung stehen.

#### void strassenwrite() und void actioncardwrite()
Reine Hilfsfunktionen um im Falle der Fehlersuche alle eingelesenen Daten auszugeben. Somit kann kontrolliert werden wie viele Elemente und welche richtig eingelesen wurden.


#### int print_char(int anzahl, char inhalt[])
Gibt einen beliebigen Text beliebig oft hintereinander aus. (Hilfreich beim erstellen von Tabellen) Dabei wird als 1. Parameter die Anzahl der auszuführenden Ausgaben festgelegt. Der 2. Parameter ist der Text, der wiederholt wird, der als String an die Funktion übergeben wird.

#### void absatz(void)
Diese Funktion generiert in der Ausgabe lediglich einen Absatz. Dabei soll der Programmcode übersichtlicher werden, da unschöne Befehle printf("\n); durch ein sehr aussagekräftiges absatz(); ersetzt wird.

#### void colourize (char colour)
Diese Funktion ermöglicht eine farbige Ausgabe, damit Farben der Straßen etc. farbig gestaltet werden können. Im Vorraus ausgesuchte Farbkombinationen werden über die Integer-Methode je nach Eingabe des char Zeichens eingestellt und können mit dem Zeichen 'x' wieder deaktiviert werden. Wird die Funktion beispielsweise mit Rot aufgerufen wird alles Rot ausgegeben, bis dies mit 'x' zurückgesetzt wird.

| char | Farbe             |
| :---:| :--------|
|'g'| grün|
|'y'| gelb|
|'b'| dunklblau|
|'h'| türkis|
|'i'| grau|
|'r'| rot|
|'o'| orange|
|'p'| pink|
|'x'| Farbe auf Standard zurücksetzen|


Bei den echten Spielkarten entspricht dunkelblau blau, hellblau türkis, und braun ist grau.

#### void card_whrite (int field_id, int zeile)
> locked: Diese Funktion wird aussschließlich von der Funktion matchfield_update() aufgerufen, da keine andere Funktion damit etwas anfangen kann.

Da die Karte rechts vom Spielfeld dargestellt werden soll ist die Schwierigkeit, dass die Konsole nur Zeilenweise ausgeben kann und keine Spalten erzeugen kann. Somit ruft die funktion matchfield_update() nach jeder Zeile diese Funktion auf und ermittelt ihr, in welcher Zeile sie gerade ist. Die Funktion ermittelt dann, ob eine Karte mit ausgegeben werden soll und ermittelt dann, welcher Inhalt ausgegeben werden muss.
Auch hier wird die farbige Ausgabe mitverwendet.
Zudem überprüft die Funktion ob es eine Straße ist, die ausgegeben werden soll, eine Aktionskarte oder ein Startfeld als besonders Feld.