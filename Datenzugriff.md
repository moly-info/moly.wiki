## Globale Variablen
Diese Variablen können wie normale Variablen behandelt werden. In den folgenden Beispielen wird immer mit der Zwischenspeichervariable zw gearbeitet die natürlich den gleichen Datentyp wie in der ersten Spalte sein muss.

| | read | write |
| :-- | :-- | :-- |
| int number_streets | `zw = number_streets;` | `number_streets = zw;` |
| int money_player | `zw = money_player;` | `money_player = zw;` |
| int money_ki | `zw = money_ki;` | `money_ki = zw;` |
| int position_player | `zw = position_player;` | `position_player = zw;` |
| int position_ki | `zw = position_ki;` | `position_ki = zw;` |
| int colour_player | `zw = colour_player;` | `colour_player = zw;` |
| int colour_ki | `zw = colour_ki;` | `colour_ki = zw;` |
| | | |
| char *name_player | `char zw[10]; strcpy(&zw[0], name_player);` |  |
| | `char *zw = name_player; ` |  |
***
## Feldkarte
Hier wird als Variable `i` ein Integer verwendet der bei 0 beginnt und die Felder durchnummerriert. (Damit wählt man die i-te Feldkarte aus dem Stapel. Die Miete und der Kaufpreis für ein Haus wird am Beispiel von 2 Häusern behandelt.

| | read | write |
| :-- | :-- | :-- |
| int owner | `zw = matchfield[i].owner` | `matchfield[i].owner = zw;` |
| char name | `char zw[45]; strcpy(&zw[0], &matchfield[i].name[0]);` | `char zw[45]; strcpy( &matchfield[i].name[0], &zw[0]);` |
| | Vergleich: | if (strcmp(matchfield[i].name, "BLABLA") == 0) |
| char colour | `zw = matchfield[i].colour` | `matchfield[i].colour= zw;` |
| int price | `zw = matchfield[i].price` | `matchfield[i].price = zw;` |
| int rent[2] | `zw = matchfield[i].rent[2]` | `matchfield[i].rent[2] = zw;` |
| int house | `zw = matchfield[i].house ` | `matchfield[i].house= zw;` |
| int price_house[2] | `zw = matchfield[i].price_house[1]` | `matchfield[i].price_house[1] = zw;` |