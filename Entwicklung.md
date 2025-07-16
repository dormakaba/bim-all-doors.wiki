Die **bim all doors** ist ein für GDL-Objekte sehr komplexes Objekt mit zahlreichen Abhängigkeiten von Modulen und Parametern untereinander, die auch in Teilen eine bestimmte Reihenfolge der Bearbeitung erfordern, um Kurzschlüsse, Fehler in der Tür oder gar Endlosschleifen zu vermeiden.

Man sollte also schon ein gehöriges Maß an GDL-Programmiererfahrung und Archicad-Kenntnissen mitbringen, wenn man sich hier an den Code wagen möchte.

In der ursprünglichen Entwicklung wurden eine Reihe von Erweiterungen des Objektes schon vorgedacht, aber nur prinzipiell angelegt (z.B. die Mehrsprachigkeit) und in der finalen Version deaktiviert. So gibt es auch einige "versteckte" Funktionen, die nur für den Status "develop" verfügbar sind, aber auch nur debugging und Codeentwicklung unterstützen und funktional keine Auswirkung haben.

Gibt man z.B. auf der ersten Seite unter Hersteller _develop_ ein, erscheinen neben dem UI einige Eingabefelder, um direkten Zugriff auf Parametereinstellungen zu bekommen, die in diesem Kontext (UI-Einstellungs-Seite) relevant bzw. für die Entwicklung hilfreich sind. Das ist also kein EasterEgg und liefert zusätzliche Funktionen, sondern dient ausschließlich der Objekt-Entwicklung!

Man kann durch den Wegfall des Schreibschutzes die Objekte zwar auch in Archicad öffnen und bearbeiten, läuft dabei aber Gefahr sich bei den kommenden Änderungen in der Komplexität zu verlieren. Im folgenden wird die bisherige Entwicklungsstruktur der **bim all doors** beschrieben und auch nur in dieser hier bei github gepflegt. 

Entwicklungsstruktur:
* [[Coding im externen Editor]] (Sublime Text)
* Umwandlung **GSM** in **XML**, Zerlegung mit **GDL nucleus** und zurück
* UI Design/Entwicklung mit einem Archicad Projekt

Die speziellen dormakaba Module mit den dormakaba Produkten sind zwar als GSM-Objekte und XML-Dateien ebenfalls ohne Schreibschutz, aber die Logik und Parameter stammen ursprünglich aus komplexen Matrizen (in Excel), die per Makro den Quellcode und Parameterlisten der Module erzeugen. Diese sind aus NDA-Gründen nicht öffentlich zugänglich. Wenn sich jemand an diese Module wagen und Inhalte ergänzen möchte oder für andere Hersteller erzeugen möchte, möge sich bitte direkt mit dormakaba/Frank Beister in Verbindung setzen.

Abweichende "hemdsärmelige Entwicklungen" ohne die oben beschriebene Struktur können als Fork verfolgt werden, finden aber nicht direkt Eingang im Hauptentwicklungsstrang.