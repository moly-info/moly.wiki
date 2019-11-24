In diesem Modul wird alles zum Thema Aktionskarten geregelt.
***
## int fetch_actioncards (void)
Um mit den Aktionskarten genauso flexibel zu bleiben wie bei den Straßen werden auch diese aus einer .txt Datei eingelesen. Dabei besteht ein Datensatz aus Titel, Text (Beschreibung), player_plus (Wie viel Geld bekommt der, der die Karte bekommen hat.), player_minus (Wie viel wird demjenigen abgezogen), gegner_plus (Wie viel wird dem jeweils anderem gutgeschrieben), gegner_minus (Wie viel wird dem jeweils anderem abgezogen).

Alle Daten werden in einem Heap gespeichert und belegt somit nur den Speicherplatz, den er wirklich benötigt.

Sollte ein Fehler auftreten wird 0 zurückgegeben.

***
## int actioncards_play (int person)
Diese Aktion wird vom Modul Spielmechanik in der Funktion spielzug(int) verwendet und wird immer dann aufgerufen, wenn der Spieler auf einem Aktionsfeld gelandet ist. Die Funktion braucht als Aufrufparameter ledigltich die Spielerid. Somit hat die Funktion Zugriff auf das Geldkonto des Spielers der die Karte bekommen hat und weiß somit bei wem etwas abgezogen werden muss und wer Geld gutgeschrieben bekommt.
Welche Aktionskarte ausgespielt wird, wird in der Funktion zufällig aus dem verfügbaren Pool gemacht.