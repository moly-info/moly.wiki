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

## rules.txt
Dies ist nur eine Beispieldatei die mit jedem beliebigen Text beschrieben werden kann.

_Beispiel:_
Monopoly: Die Spielregeln
Inzwischen gibt es zahlreiche Varianten des beliebten Brettspiels. Wir erklären die Spielregeln für das Basisspiel. Monopoly können Sie mit zwei bis acht Spielern spielen.

    Jeder Spieler erhält zu Spielbeginn eine Figur und 2×500 Euro, 4×100 Euro, 1×50 Euro, 1×20 Euro, 2×10 Euro, 1×5 Euro und 5×1 Euro. Jeder hat somit 1.500 Euro Startkapital. Ein Spieler muss sich bereit erklären, die Bank zu leiten.
    Die Ereignis- und die Gemeinschaftskarten werden verdeckt als Stapel auf dem dazugehörigen Feld auf dem Brett platziert.
    Alle Mitspieler starten auf dem Feld "Los". Gezogen wird im Uhrzeigersinn.
    Es wird mit zwei Würfeln gewürfelt. Der Spieler, der an der Reihe ist, darf so viele Felder ziehen, wie die Gesamtsumme der gewürfelten Augenzahl ergibt. Würfelt er einen Pasch, darf er anschließend noch einmal würfeln und ziehen. Würfelt ein Spieler dreimal hintereinander einen Pasch, muss er sich auf das Feld "Gefängnis" begeben.
    Landet ein Spieler mit einem Zug auf einem Straßennamen und die Straße gehört noch keinem anderen Mitspieler, kann er die Straße kaufen und erhält die Besitzrecht-Karte. Landen danach andere Spieler auf der Straße, müssen sie dem Besitzer Miete zahlen. Die Höhe der Miete ist auf der Besitzrecht-Karte festgelegt. Möchte oder kann er die Straße nicht kaufen, etwa weil seine Finanzen nicht ausreichen, wird die Straße versteigert und die anderen Spieler können darauf bieten.
    Besitzt ein Spieler alle Straßen einer Farbe, kann er darauf Häuser bauen - jedes mal, wenn er auf das Feld kommt, aber jedes mal nur ein Haus. Der Preis für einen Hausbau ist ebenfalls auf der Besitzrecht-Karte festgelegt. Hat der Besitzer auf einer Straße vier Häuser gebaut, kann er ein Hotel errichten. Mit jedem Haus oder Hotel erhöht sich die Miete, die ein anderer Spieler zahlen muss. Zudem kann ein Spieler auf seine Häuser Hypotheken aufnehmen, wenn er Geld braucht. Die Konditionen sind wieder auf der Besitzrecht-Karte festgelegt.
    Die Bahnhöfe, das Elektrizitäts- und das Wasserwerk können ebenfalls gekauft werden. Allerdings kann man hier keine Häuser bauen. Straßen können auch wieder an die Bank verkauft werden, allerdings nur, solange keine Häuser gebaut sind. Ist das der Fall, müssen erst die Häuser verkauft werden. Ein Verkauf ist wie ein Kauf nur möglich, wenn man auf dem entsprechenden Feld landet.
    Landet ein Spieler auf einem Ereignis- oder Gemeinschaftsfeld, muss er die oberste Karte des entsprechenden Stapels aufdecken und die Anweisung befolgen.
    Auf dem Spielfeld gibt es auch Felder mit besonderen Steuern oder Abgaben. Landet man auf solch einem Feld, ist der entsprechende Betrag an die Bank zu entrichten.
    Landet ein Spieler durch Würfeln auf dem Gefängnisfeld, passiert nichts. Er ist dann nur Besucher und darf in der nächsten Runde unbehelligt weiterziehen. Landet ein Spieler allerdings auf dem Feld "Gehen Sie in das Gefängnis", würfelt dreimal einen Pasch oder zieht eine entsprechende Karte, muss er sich auf das Gefängnisfeld begeben und sitzt dort erst einmal ein.
    Um aus dem Gefängnis frei zu kommen, muss der Spieler entweder die Karte "Du kommst aus dem Gefängnis frei" nutzen - sofern er über eine solche Karte verfügt - einen Pasch würfeln oder 50 Euro an die Bank zahlen.
    Passiert ein Spieler das Feld "Los", erhält er jedes mal 200 Euro. Er muss das Feld nicht treffen, es reicht, wenn es passiert wird.
    Ein Spieler scheidet aus dem Spiel aus, sobald er bankrott geht. Das ist der Fall, wenn er nicht mehr genug Geld hat, um beispielsweise Miete oder Steuern zahlen zu können.