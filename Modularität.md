### Allgemeines
zur GDL-Programmierung bzw. Skriptbehandlung in Archicad:

Programme starten in der ersten Codezeile und enden entweder am Ende des Quelltextes oder beim Befehl END oder STOP o.ä.  
GDL-Objekte enthalten mehrere Programme, die je nach Kontext abgearbeitet werden. In GDL-Objekten gibt es zusätzlich ein Master-Skript, das IMMER vor dem eigentlichen Kontext-Skript abgearbeitet wird.

BILD

In einigen Fällen kann sich das noch erweitern. Z.B. wenn in einem 2D-Skript eine Projektion des 3D-Modells erzeugt werden soll. (mit dem `project2` Befehl):

BILD

Komplexere Objekte bestehen aus einem Haupt und ggf. mehreren Makroobjekten (bei der **bim_all_doors** "Module"), die von der Struktur her wie normale Objekte aussehen, aber aus einem Hauptobjekt heraus als Unterprogramme (mit dem Befehl `call`)aufgerufen werden. Auch da werden die Skripte nach Kontext abgearbeitet und immer voran das Master Skript.

BILD

### Automatische Erkennung von Modulen
