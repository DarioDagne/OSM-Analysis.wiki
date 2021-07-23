
Das folgende UML-Diagramm soll dazu dienen, einen Überblick über den Ablauf unseres Prozesses zur Filterung und Gewinnung der zu analysierende Daten zu bieten:  

![Diagramm  für Datengewinnung und Filterung ](http://www.plantuml.com/plantuml/png/fLHDZzCm4BtdLup49H7a3wmux4VLlQo4j2q22Q6Lrvuk5eudU6ow4VI_upWG72AQ2ERGfCwyD-DvpxvaBvmFZIca4SomeQCr95G1CRxrlobUmfwssc0Pd84BOE-qVO9NS8XhLZGuhbNnJN1d9Um5VuP4S2hIOoZmXfkDy6A7mibFVrIf0GqsQFs-Qn7EnDX11dtWH7cF78pdCz1R94aAOs9Bbd72yKZFi2Oku9g2LR65QthE2GxaZiAfdpNSN-7RQLvEyIMWwo8jmBeHP28DKutSLyeXSobKUlvEhaRqLz8ACkWj-XljkrwRj_TtK5OBTNDbRvAoToHK3v-9-j2x9A9GD4jxsewP4sKfE8bhL7dVc6YmNMBO3QYHw0KCAsNr7qIdpChzl6QRJQSXYqK1CsnBx7ixhC1gwtFZIWhMk-uVgxR12A_9hgcQ0O-YssZsmafS0YeAZmQdThiovftekAmMi37fmyTYxhVe5OyErLo6tDT3Lby8Ij-rlswgfsfnCgb9Rb7gWvQHeApEDvctEBtceAxpYtN-TN9snZ_m-djTZxlhNzBAPD-NQ5Lep0y0)


## **Datengewinnung** 
Die OSM-Database verfügt über eine größere Menge  an Daten und unser Ziel  ist nicht alle Daten zu analysieren sondern  nur eine teil davon, denn ist hier klar, dass wir irgendwie die Daten filtern müssen, bevor wir dieser herunterladen. Für die Erste Filterung werden wir die Nominatim nutzen, also gibt uns die Möglichkeit  die Name der Stadt oder Postleitzahl  als Suchbegriff  einzugeben und als Ergebnis  liefert uns  Daten wie Latitude/Longitude, Alternative Name, Box(Begrenzung des gesuchtes Elements )  etc. Wobei hier Die Box uns interessiert, denn wir brauchen dieser im Overpass  API für die Download.

## **Datenfilterung** 
Nach der Download der Daten  werden wir auch nicht alles auf einmal ausgeben, sondern nur bestimmte Infomationen, die für uns an der stelle interessieren. Für diese Filterung werden wir OsmSharp benutzen.

## **Beispiel** 
 Für die Suche und Herunterladen der Daten findet man im Branch Tests.Hier möchte ich die geladenen Daten(Freiberg) nuten, um die Erste 5 knoten zu extraiehen:

` await using var fileStream = File.OpenRead(path);  `

`XmlOsmStreamSource source = new XmlOsmStreamSource(fileStream);`

`var anfangsknoten =(from os in source`

                    where os.Type == OsmSharp.OsmGeoType.Node  

                    select os).Take(5);

`var anfang = anfangsknoten.ToComplete();`                            
         
 `Node[] knoten = new Node[anfang.Count()];`

`for(int i = 0; i<anfang.Count();i++)`

`{
       knoten[i] = (Node)anfang.ElementAt(i);
 }`
   
   
