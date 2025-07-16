### Allgemeines
zur GDL-Programmierung bzw. Skriptbehandlung in Archicad:

Programme starten in der ersten Codezeile und enden entweder am Ende des Quelltextes oder beim Befehl END oder STOP o.ä.  
GDL-Objekte enthalten mehrere Programme, die je nach Kontext abgearbeitet werden. In GDL-Objekten gibt es zusätzlich ein Master-Skript, das IMMER vor dem eigentlichen Kontext-Skript abgearbeitet wird.

BILD

In einigen Fällen kann sich das noch erweitern. Z.B. wenn in einem 2D-Skript eine Projektion des 3D-Modells erzeugt werden soll. (mit dem `project2` Befehl):

BILD

Komplexere Objekte bestehen aus einem Haupt und ggf. mehreren Makroobjekten (bei der **bim_all_doors** "Module"), die von der Struktur her wie normale Objekte aussehen, aber aus einem Hauptobjekt heraus als Unterprogramme (mit dem Befehl `call`)aufgerufen werden. Auch da werden die Skripte nach Kontext abgearbeitet und immer voran das Master Skript.

BILD

Entscheidend ist dabei auch die Behandlung von Variablen und Objekt- und Makro-Parametern. Siehe hierzu auch [selfGDL/PARAMETERS](https://www.selfgdl.de/non-geo-scripte/parameter-script/parameters/#Beispiel%20Erl%C3%A4uterung). Das MUSS man in der Tiefe verstanden haben, sonst braucht man mit der **bim_all_doors** erst gar nicht anfangen. ;)

### Automatische Erkennung von Modulen

Makro-Objekte werden i.d.R. explizit aufgerufen. D.h. der Name steht explizit im `call`-Befehl. Er kann aber auch aus einer Text-Variablen kommen. Und hier ist bei der **bim_all_doors** ein Trick eingebaut. Damit, ohne das Hauptobjekt zu ändern, neue Module eingebunden werden können, ermittelt das Hauptobjekt die verfügbaren und passenden Module automatisch selbst und bietet sie in der Folge zur Auswahl an. Der Kniff besteht darin, dass zu jedem Modul in der Bibliothek ein identisch benanntes Bitmap liegt. Inhalt und Größe sind egal, nur der Name muss übereinstimmen. Natürlich nicht in der Extension. Dabei ist ein Teil des Namens (von Makro und Bitmap) vorgegeben, da er den Typ des Moduls (Türblatt, Zarge, Beschläge e.a.) definiert. Das Hauptobjekt sucht beim Start alle Namen aller geladenen Bitmaps nach diesem Muster durch und identifiziert so die verfügbaren Module.