### Erstellung der UI-Dialoge

Die UI Dialoge werden nicht händisch codiert, sondern automatisiert und graphisch mit einem Archicad Projekt (für jedes Modul) erzeugt.

In den speziell konfigurierten Projekten gibt es für jede Art von Ein- und Ausgabeelement ein GDL-Objekt, in dem alle notwendigen Parameter eingestellt werden. Der Quellcode selbst wird in den Objekten automatisch erstellt und als Parameter des Objektes gespeichert. Der gesamte Quellcode wird am Ende durch eine interaktive Liste erzeugt, die dann noch nachkorrigiert werden muss.

Die einzelnen Elemente haben eine händisch zu pflegende Ordnungszahl, die die Reihenfolge im finalen Quellcode bestimmt.

### Nutzung

Die einzelnen Elemente haben eine händisch zu pflegende Ordnungszahl, die die Reihenfolge im finalen Quellcode bestimmt.

Hat das Modul mehrere Dialoge, liegen diese auf unterschiedlichen Geschossen. 1 Pixel entspricht im Projekt 1m. Das Entwurfsraster ist entsprechend eingestellt.

Für diese UI-Projektdateien ist eine spezielle Bibliothek nötig, die in die PLN einzubinden ist. Die Projektdateien sind mit Archicad 20 erzeugt. 

### Vorteil

Die Erzeugung der Dialoge erfolgt graphisch. Es kann einfach zwischen der Darstellung in macOS und unter Windows umgeschaltet werden.
