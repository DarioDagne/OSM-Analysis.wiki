## Stufenplan

Die in der [Einführung](https://github.com/DarioDagne/OSM-Analysis/wiki/Einf%C3%BChrung) gelisteten Zielstellungen sind im Rahmen der verfügbaren Zeit nicht vollständig umsetzbar. Daher soll der nachfolgende Plan eine Übersicht über die Prioritätenreihenfolge der Aufgaben geben:

**Stufe 1 (Minimalziel):**
* Extrahieren von Straßen aus gegebenen OSM-Daten
* Berechnung der Länge eines Straßennetzes

**Stufe 2 (optional):**
* Unterteilung der Straßen nach Befahrbarkeit
* Auslesen der OSM-Daten mittels OsmApiClient (kein lokaler Download notwendig)
* Abgrenzung von Städten mittels Border --> Vergleich mehrerer Städte (nach Einwohnerzahl)

**Stufe 3 (Zusatzfeatures, werden nur bei übrig gebliebener Zeit umgesetzt):**
* GUI (Windows-Forms-Anwendung) zum Plotten des Straßennetzes und zur Darstellung der Daten

**Stufe 4 (weiterführende Ideen, welche momentan nicht umgesetzt werden):**
* Berechnung der Fläche einer Stadt (klare Abgrenzung notwendig)
* Berechnung anderer _ways_ (Stromnetze, Flüsse etc. )

## Aufgabenteilung

| Dario D.                                                                  | Dario J.                       |
|---------------------------------------------------------------------------|--------------------------------|
| Mathematische Umsetzung (Berechnung der Straßennetzlänge aus Knotenliste) | Datenfilterung, Datengewinnung |
|                                                                           |                                |