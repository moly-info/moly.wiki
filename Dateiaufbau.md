Um die Daten für das Spiel in den Heap laden zu können, müssen die Dateien einen genauen vordefinierten Aufbau haben.data
***
## data.txt
###### Diese Datei ist die Roh-Kartei. Diese wird für jedes neue Spiel geöffnet. Da hier alles zu den Anfangsbedinungen gespeichert ist. Nach jedem Element ist das Zeichen ,; damit beim Einlesen die Daten getrennt werden können.
Die erste Zeile ist für die Grund-Daten des Spiels zuständig.

| name_player | money_player | money_ki | position_player | position_ki | colour_player | colour_ki | turn |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| char[10] | int | int | int | int | int | char | char |
| _Player_ | _600000_ | _600000_ | _0_ | _0_ | _b_ | _r_ | _0_ |

Alle weiteren Zeilen stehen für Straßen.

| owner | name | colour | price | rent 0 | rent 1 | rent 2 | rent 3 | rent 4 | rent 5 | rent 6 | house | price_house 1 | price_house 2 | price_house 3 | price_house 4 |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| int | char[45] | char | int | int | int | int | int | int | int | int | int |  int | int | int | int | 
| _0_ | _Marienstrasse_ | _b_ | _200000_ | _100_ | _200_ | _250_ | _300_ | _350_ | _400_ | _500_ | _0_ | _100_ | _110_ | _120_ | _130_ |
| _0_ | _Aktionskarte_ |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 

***
## savegame1.txt
Diese Datei ist identisch zur data.txt datei, nur dass die Roh daten hier nicht die Startdaten sind sondern die aktuellen Spieldaten. Zudem ist in der ersten Zeile noch die Zeit gespeichert. Auch hier sind die Daten mit ,; getrennt.

| name_player | money_player | money_ki | position_player | position_ki | colour_player | colour_ki | turn | time |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| char[10] | int | int | int | int | int | char | char | char[24] |
| _Player_ | _600000_ | _600000_ | _0_ | _0_ | _b_ | _r_ | _0_ | _Fri Nov ..._ |

Alle weiteren Zeilen stehen für Straßen und enthalten die Daten des aktuellen Spielstandes.

| owner | name | colour | price | rent 0 | rent 1 | rent 2 | rent 3 | rent 4 | rent 5 | rent 6 | house |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| int | char[45] | char | int | int | int | int | int | int | int | int | int |
| _2_ | _Marienstrasse_ | _b_ | _200000_ | _100_ | _200_ | _250_ | _300_ | _350_ | _400_ | _500_ | _3_ | 

***
## actioncards.txt
In dieser Datei sind alle Daten der Aktionskarten gespeichert. Auch diese können beliebig erweitert werden. Auch hier sind die Werte mit ,; getrennt.

| Titel | Text | gegnerMinus| gegnerPlus | playerMinus | playerPlus |
| :--: | :--: | :--: | :--: | :--: | :--: |
| char[20] | char[200] | int | int | int | int |
| _Gewinn!_ | _Sie haben im Lotto 4000 Euro gewonnen._ | _0_ | _0_ | _0_ | _4000_ | 

Unter player ist immer der gemeint, der die Karte zieht und als gegner immer der andere. Somit ist hier nicht auf dem normalen Player und KI zu verweisen.
***

## rules.txt
Dies ist nur eine Beispieldatei die mit jedem beliebigen Text beschrieben werden kann.

_Beispiel:_
Monopoly: Die Spielregeln
Inzwischen gibt es zahlreiche Varianten des beliebten Brettspiels. Wir erklären die Spielregeln für das Basisspiel. Monopoly können Sie mit zwei bis acht Spielern spielen.

    Jeder Spieler erhält zu Spielbeginn eine Figur(x -> grün oder y -> rot) und 600.000€ Startkapital.
Alle Mitspieler starten in der ersten oberen Zeile des Tabellenförmigen Moly Spielfeldes.

Es wird mit einem Würfel gewürfelt. Der Spieler, der an der Reihe ist zieht soviel Zeilen weiter, wie die gewürfelte Augenzahl.
Landet ein Spieler mit einem Zug auf einem Straßennamen und die Straße gehört noch keinem anderen Mitspieler, kann er die Straße kaufen und erhält die Besitzrecht-Karte. Landen danach andere Spieler auf der Straße, müssen sie dem Besitzer Miete zahlen. Die Höhe der Miete ist auf der Besitzrecht-Karte festgelegt.
Besitzt ein Spieler alle Straßen einer Farbe, kann er darauf Häuser bauen - jedes mal, wenn er auf das Feld kommt, aber jedes mal nur ein Haus. Der Preis für einen Hausbau ist ebenfalls auf der Besitzrecht-Karte festgelegt. Hat der Besitzer auf einer Straße vier Häuser gebaut, kann er ein Hotel errichten. Mit jedem Haus oder Hotel erhöht sich die Miete, die ein anderer Spieler zahlen muss.
Landet ein Spieler auf einem Aktionsfeld wird ihm per Zufall eine Aktion zugewiesen und diese Wirkt sich auf sein Kontostand, aktuelle Position seines Spielsteins aus.
Ein Spieler scheidet aus dem Spiel aus, sobald er bankrott geht. Das ist der Fall, wenn er nicht mehr genug Geld hat, um beispielsweise Miete zahlen zu können.