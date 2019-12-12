_Im Folgenden wird der genaue Aufbau des Hauptmoduls beschrieben und erklärt:_

Das Hauptmodul enthält die _main()_ Funktion und ist somit das Modul das alle Module benötigt und verbindet. Zu Spielbeginn organisert das Modul das komplette Spiel und fungiert im Prinzip als "Spielleiter".

***
## Interne Variablen
#### int turn;
In dieser Variable wird gespeichert, wer gerade am Zug ist. Dies erleichtert die koordination während dem Spiels. Zudem ist die Variable nötig, um den Spielstand zu speichern und einen alten Spielstand wieder laden zu können.
#### int user = 1;
Hier wird festgelegt, dass der Computerbenutzer die SpielerID 1 hat. Würde man auf einen Multiplayermodus erweitern, könnte man users mit den IDs 3, 4, 5, ... erweitern
#### int ki = 2;
Hier wird nur festglegt, dass der die Person mit der ID 2 der Computer ist und somit eine KI-Eingabe notwendig ist.
#### int status;
Diese Variable sagt der while Schleife, ob ein weiterer Spielzug mit dem nächsten Spiler ausgeführt wird. Aktuell ist es nur notwendig beim überprüfen ob einer Pleite ist. Zudem kann hier im Pausenmenü eingetragen werden, dass das Spiel nach dem nächsten Zug beendet wird.


***
## Interne Funktionen

#### void welcome (void)
Diese Funktion ist die erste die im Spiel aufgerufen wird und fragt erst nach, ob ein neues Spiel erstellt werden soll oder ein bestehender Spielstand geladen werden soll. Zudem soll der Benutzer die Möglichkeit haben die Spielregeln anzuschauen.

#### void new_game(void)
Es wird ein neues Spiel gestartet. Die Ausgabe wird gelöscht und die GrundStraßendaten werden in den Heap geladen. Dann muss der Spieler einen Nicknamen eingeben unter dem er spielen möchte. (Dieser Name erscheint später auch bei der Auswahl des savegames.)

#### int load_game (void)
Um in der nächsten Funktion die Datein einlesen zu können wird zunächst der richtige Dateipfad erstellt. 
Die Funktion sucht zuerst nach verfügbaren Savegames. Maximal können 8 Spielstände gespeichert werden. Alle verfügbaren Savegames werden nummeriert in einer Tabelle visualisert. Der User muss nun die gewünschte Nummer eingegeben. Dann hat er die Wahl das Savegame zu löschen oder zu laden. Ist kein Savegame vorhanden, wird ein neues Savegame erstellt. Sollte ein Spiel geladen werden ruft diese Funktion die Funktion fetch_data auf, mit dem erstellten Pfad.

| Returnwert | Bedeutung |
| :--- | :---- |
|return 0| Pfad wurde fehlerfrei erstellt und die Daten werden geladen.|
|return 1| es gab kein Savegame und ein neus wurde erstellt|
|return 3| Es Gab einen Fehler bei der auswahl|

#### int save_game()
Um Spielstände speichern zu können müssen alle Daten in einer .txt Datei gespeichert werden. Dabei wird wie in der data.txt in der ersten Zeile die Grundspieldaten eingespeichert, die mit der Funktion fetch_data(void) ganz normal in den Heap wieder eingelesen werden können.


#### int fetch_data(char filename[])
Die Funktion öffnet eine Datei die unter dem Pfad/namen filename[] gespeichert ist. In ihr stehen alle Daten, die für das Spiel notwendig und werden in dieser Funktion in den Heap gespeichert um direkten Zugriff darauf zu haben. Dabei liest die Funktion die erste Zeile aus, in der Name, Kontostand, Farbe, Position etc. stehen. Im Anschluss werden alle anderen Zeilen hintereinander ausgelesen. (In jeder Zeile stehen die Daten zu einer Straße. Die genaue Datenstruktur wird unter dem Punkt "Datenfiles" genauer beschrieben. Gleichzeitg wird die Anzahl der vorhanden Straßen ermittelt und in der globalen Variable number_streets gespeichert.

| Returnwert | Bedeutung |
| :--- | :---- |
|return 0| Die Daten konnten Fehlerfrei eingelesen werden.|
|return 1| Es ist zu wenig Speicherplatz vorhanden, um alle Daten in den Heap zu speichern.|
|return 2| Die Datei konnte nicht geöffnet werden.(verwendeter Pfad wird in Konsole ausgegeben)|

#### int schreibe_data(void)
Diese Funktion ist eine reine Hilfsfunktion um das korrekte Einlesen der Straßendaten kontrollieren zu können.
Dabei werden einfach die wichtigsten Daten der Straßen nacheinander in der Konsole ausgegeben.
Rückgabewert ist 0 wenn alles fehlerfrei durchgelaufen ist (ansonsten return 1).

#### void end(void)
Diese Funktion wird aufgerufen, wenn das Spiel beendet ist/wird. Sie gibt den Speicherplatz im Heap frei und verabschiedet sich vom Spieler.
Rückgabewert ist 0 wenn alles fehlerfrei durchgelaufen ist (ansonsten return 1).

#### void free_heap(void)
Diese Funktion gibt den Speicherplatz des Heaps wieder frei.
Natürlich nur, wenn auch wirklich Speicherplatz verwendet worden ist.

#### break_menue(void)
Diese Funktion realisiert das  Pausenmenü, in dem man dann auswählen kann, ob man das Spiel speichern will, einen anderen Spielstand laden will, weiterspielen möchte oder das Spiel nach dem aktuellen Spielzug beenden möchten.

#### int clear_output(void)
Diese Funktion leert die Konsole um sie Übersichtlich zu halten.