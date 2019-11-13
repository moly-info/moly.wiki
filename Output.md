***In diesem Modul wird die gesamte Ausgabe geregelt die nicht mit einfachen printf("Blablabla") realisert werden können. Beispiele dafür wären das Spielfeld, das Logo, Straßenkarten, Aktionskarten usw..
***
## int matchfield_update (void)
Die Funktion kann von jedem aufgerufen werden und aktualisiert das Spielfeld in der Konsolenausausgabe.
*Achtung:* Die gesamte Ausgabe wird komplett gelöscht. Somit muss erst geupdatet werden, bevor weitere Kommunikation mit dem Spieler stattfindet.
Der Rückgabeparameter gibt stets 0 zurück wenn alles funktioniert.
Sollte bei der Ausgabe ein Fehler auftreten wird 1 zurückgegeben. Das Ergebnis muss allerdings nicht unbedingt ausgewertet werden.

## int output_field(struct field *ptr)
Diese Funktion gibt eine Straßenkarte aus.Als Aufrufparamter ist ein Pointer auf ein struct notwendig mit der ein Pointer auf die auszugebende Straße übergeben wird.
Die vorhandene Ausgabe wird dabei nicht gelöscht. Vor der Karte und nach der Karte werden lediglich 2 Leerzeilen eingefügt.
Der Rückgabeparameter gibt stets 0 zurück wenn alles funktioniert.
Sollte bei der Ausgabe ein Fehler auftreten wird 1 zurückgegeben. Das Ergebnis muss allerdings nicht unbedingt ausgewertet werden.

***

## Interne Funktionen
Die folgenden Funktionen arbeiten nur innerhalb des Moduls und werden den anderen Modulen nicht zur Verfügung stehen.