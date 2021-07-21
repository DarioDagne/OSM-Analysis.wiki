## Geographische Koordinaten

Die _OSM_-Daten basieren auf einem geografischen Koordinatensystem, welches Angaben über die _geographische Breite_ (Latitude) und die _geographische Länge_ (Longitude) beinhaltet.  
Die geografischen Koordinaten sind mathematisch gesehen Kugelkoordinaten, mit denen sich die Lage eines Punktes auf der Erdoberfläche beschreiben lässt [3]. Dabei wird die _geographische Breite_ vom Äquator aus nach Norden (0° am Äquator, 90° am Nordpol) bzw. nach Süden (0° am Äquator, 90° am Südpol) und die _geographische Länge_ vom willkürlich festgelegten _Nullmeridian_ (welcher durch die Londoner Sternwarte _Greenwich_ definiert wird) jeweils von 0° bis 180° nach Osten bzw. Westen. 
  
![Darstellung geographischer Koordinaten](https://www.kompf.de/gps/images/sphere1.png)  
**Abb. 1: Definition eines Punktes auf der Erdoberfläche durch geographische Länge und Breite [4]**

Zur genaueren Beschreibung werden die Längen- und Breitengrade zusätzlich in Minuten und Sekunden unterteilt. Demnach erhält man eine Koordinatendarstellung nach der Form **45°17'06.70''N 8° 0'55.33'' O**. Alternative Schreibweisen nutzen die intuitivere Dezimalschreibweise.
  
### Koordinatendarstellung in OSM

Von dem Sexagesimalformat abweichend werden die Koordinaten in der _OSM_-Datenbank als Dezimalgrade angegeben. Hierbei wurden zusätzlich Konventionen (siehe [5]) getroffen, welche die Angabe der Information über die Himmelsrichtung nichtig machen. Lediglich eine Unterscheidung in Breiten- bzw. Längengrade (_lat_ bzw. _lon_) ist zwingend erforderlich um eine Verwechslung auszuschließen. 
An einem Beispiel lässt sich zeigen, wie die Datenbank die Information über die geographischen Koordinaten eines Punktes (node) auf der Erdoberfläche speichert:

`<node id="25496583" lat="51.5173639" lon="-0.140043" version="1" changeset="203496" user="80n" uid="1238" visible="true" timestamp="2007-01-28T11:40:26Z">
    <tag k="highway" v="traffic_signals"/>
</node>`  

Hier wird zunächst eine eindeutige Knoten-ID vergeben, anschließend werden Die Längen- und Breitenangaben als Dezimalzahl abgespeichert. Die nachfolgende Tabelle soll einen Überblick über die möglichen Werte liefern:

**Tabelle 1: Definition eines Knotens in OSM [5]**

| Name | Wert                                                                 | Beschreibung                                                                                                |
|------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| id   | 64-bit-Integer > 0                                                   | Eindeutige ID für jeden Knoten                                                                              |
| lat  | Dezimalzahl -90.0000000 <= lat <= 90.0000000 mit 7 Nachkommastellen  | Breitengrade in Dezimalschreibweise. Konventionell stehen positive Werte für Norden und negative für Süden. |
| lon  | Dezimalzahl -18.0000000 <= lon <= 180.0000000 mit 7 Nachkommastellen | Längengrade in Dezimalschreibweise Konvention: positive Koordinaten = Osten, negative Koordinaten  = Westen |
| tags | Zeichenketten                                                        | Set von Schlüssel-Werte-Paaren für zusätzliche Angaben                                                      |
 
## Berechnung von Entfernungen zweier Punkte in geographischen Koordinaten

Anders als bei der algebraischen Berechnung vom Abstand zweier Punkte in katesischen Koordinaten muss bei Verwendung von geographischen Koordinaten eine gewisse Idealisierung getroffen werden. Je nach gewünschter Genauigkeit und verfügbarer Rechenkapazität gibt es hierfür verschiedene Modelle. Wir beschränken uns hierbei zunächst auf Modelle, welche von einer kugelförmigen Erdoberfläche ausgehen. Diese Annahme ist für kurze Distanzen allemal hinreichend, ignoriert aber den Fakt, dass die Erde eigentlich ein Rotationsellipsoid ist.  

### Entfernungsmessung mittels Satz des Pythagoras

Für kurze Distanzen in Äquatornähe verlaufen die Längen- und Breitengrade nahezu senkrecht (siehe Abb. 2).

[[images/Bild_Entfernung_Pythagoras.png|Entfernungsmessung mittels Satz des Pythagoras]]