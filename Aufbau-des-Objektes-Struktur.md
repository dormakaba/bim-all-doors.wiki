### Komponenten

* Master-GDL
* Model View Options - Einstellungsobjekt
* Hauptobjekt
* Makroobjekte (plus Bitmap)
* Leere Türöffnung
* Etikettenobjekt

### Grundstruktur

BILD

### Parameter

In GDL-Objekten sind nur 1024 Parameter zulässig. In der **bim_all_doors** sind deutlich mehr Parameter nötig. Daher sind einige Typen (Wie Stifte, Schraffuren e.a.) als Array-Parameter angelegt. Die Array-Indizes sind namentlich benannt, um die Lesbarkeit des Quellcodes zu verbessern. Diese Arrays und Vorschlaglisten für Parameter sind in Matrizen in Excel gepflegt und werden von dort per Makro direkt in den Quelltext exportiert.