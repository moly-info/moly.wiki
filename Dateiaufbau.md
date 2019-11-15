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

| owner | name | colour | price | rent 0 | rent 1 | rent 2 | rent 3 | rent 4 | rent 5 | rent 6 | house |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| int | char[45] | char | int | int | int | int | int | int | int | int | int |
| _0_ | _Marienstrasse_ | _b_ | _200000_ | _100_ | _200_ | _250_ | _300_ | _350_ | _400_ | _500_ | _0_ | 
| _0_ | _Aktionskarte_ |  |  |  |  |  |  |  |  |  |  | 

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
