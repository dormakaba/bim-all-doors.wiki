Die UI Dialoge werden mit einem Archicad Projekt für jedes Modul erzeugt.

Dabei gibt es für jede Art von Eingabefeld ein GDL-Objekt, in dem alle notwendigen Parameter eingestellt werden. Der Quellcode selbst wird in den Objekten automatisch erstellt und als Parameter des Objektes gespeichert. Der gesamte Quellcode wird am Ende durch eine interaktive Liste erzeugt, die dann noch nachkorrigiert werden muss.

Die einzelnen Elemente haben eine händisch zu pflegende Ordnungszahl, die die Reihenfolge im finalen Quellcode bestimmt.

Hat das Modul mehrere Dialoge, liegen diese auf unterschiedlichen Geschossen. 1 Pixel entspricht im Projekt 1m. Das Entwurfsraster ist entsprechend eingestellt.

Für diese UI-Projektdateien ist eine spezielle Bibliothek nötig, die in die PLN einzubinden ist. Die Projektdateien sind mit Archicad 20 erzeugt. 