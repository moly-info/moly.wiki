In diesem Modul wird die gesamte Ausgabe geregelt die nicht mit einfachen printf("Blablabla") realisert werden können. Beispiele dafür wären das Spielfeld, das Logo, Straßenkarten, Aktionskarten usw..
Zudem wird eine Funktion bereitstellt die bei der Auswahl von Optionen in Zahlenform die korrekte Eingabe kontrolliert und evtl eine neue Eingabe fordert.
***

## int show_file(char filename[15])
###### Einfache .txt Datei in der Konsole Zeilfe für Zeile ausgeben.

_Aufrufparameter:_ **char filename[15]**
Beim Aufrufen muss lediglich der Pfad/Dateiname als String übergeben werden. Beispiel dafür wäre "logo.txt". Hier wird die Textdatei logo im Hauptverzeichnis der Anwendung ausgelesen und ausgegeben.

_Rückgabeparamter:_ **int**
Hier können Fehler ausgewertet werden.
return 0: Es liegt kein Fehler vor
return 1: Funktion wurde vorzeitig abgebrochen, weil die Datei nicht geöffnet werden konnte(Fehler wird auch auf Konsole ausgegeben)

>_Zusatzinfo:_ Es werden maximal 500 Zeichen pro Zeile ausgelesen.

***

## Interne Funktionen
Die folgenden Funktionen arbeiten nur innerhalb des Moduls und werden den anderen Modulen nicht zur Verfügung stehen.