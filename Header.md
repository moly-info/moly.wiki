Die Header.h Datei dient zur Verknüpfung der einzelnen Module. Somit sind Datenstrukturen, Variablen und Funktionen in allen Modulen verfügbar.
Die Variablen werden zudem im Hauptmodul deklariert. Da alle anderen Funktionen im Hauptmodul aufgerufen werden, haben alle weiteren Module automatisch Zugriff darauf.

## struct-Definition
Deklaration aller struct-Strukturen die notwendig ist. Somit lassen sich viele Daten leichter verwalten. In diesem Fall wird ein `struct field` erstellt, wobei ein Element davon eine Straßenkarte ersetzt. Ein weiteres struct wäre das `struct actioncard`bei dem alle Informationen für eine Aktionskarte festgehalten werden.

## Variablen-Deklaration
Um in allem Modulen den gleichen Wert abrufen zu können muss vor jede Variablendeklaration das Wort `extern` vorrangeschrieben werden. Werte dürfen in der Header-Datei noch nicht zugewiesen werden.

## Prototypen
Die Funktionen, die von jedem Modul abgerufen werden müssen, müssen als Protoypen in der Header-Datei erwähnt werden. Somit ist der Prototyp in den Modulen nicht mehr notwendig