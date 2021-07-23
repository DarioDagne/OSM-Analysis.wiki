
Das folgende UML-Diagramm soll dazu dienen, einen Überblick über den Ablauf unseres Prozesses zur Filterung und Gewinnung der zu analysierende Daten zu bieten:  

![Diagramm  für Datengewinnung und Filterung ](http://www.plantuml.com/plantuml/png/fLHDRzGm4BtdLup49H7i7wWuz6ErlLH2wYu22Q5g6iyM2ySJF3RR2FhVSPnLS5YnYM0kIUnvRyRpNdmf7fqFZIbgWoAmveCrZAg063yAECPhsF566og3Ct01ufssJ_06zd7DOaFZMXNVK3fRmmxbAoI2bo8zXWBlf5cZnosXgx_yKMK5PAWXwtTTIt0cnWuow8CaodkIOBoSWTuIrwme9hPiXIOSZ_mCI-82hZbO5LkuvkUSOC_kW4uTQxY_mZVJl9pYMo3NHLg0PIF8H1gc6hclb2EH4bLw_awkHlHtrWeow2tv6-sxNfltztTGLZDrSsLlah9tZAg7duZwqBiaeWYRkJDjnio9iXnSJKjK-TYOQB1jOjWEg97e5GmhPVKVH2-PbVjvdHms_Grvp0cOOLiMtzjX0LPR3ncovc2zw_wnQXiCUirsITKCUC1khSMZhMaEg3Wy6fhQxSgO3zX9MSrWOzAdpyMftw9NF3bIfpBalXwo-a9G-gwbumIUgjd9f2QbfLhlTHq9okfyatcBqsiELglfnJhTVVipxkT_p_YHjiRpzIzfPNBoIx8gDEON)


## **Datengewinnung** 
Die OSM-Database verfügt über eine größere Menge  an Daten und unser Ziel  ist nicht alle Daten zu analysieren sondern  nur eine teil davon, denn ist hier klar, dass wir irgendwie die Daten filtern müssen, bevor wir dieser herunterladen. Für die Erste Filterung werden wir die Nominatim nutzen, also gibt uns die Möglichkeit  die name der Stadt oder Postleitzahl  als Suchbegriff  einzugeben und als Ergebnis  liefert uns  Daten wie Latitude/Longitude, Alternative Name, Box(Begrenzung des gesuchtes Elements )  etc. Wobei hier Die Box uns interessiert, denn wir brauchen dieser im Overpass  API für die Download.

## **Datenfilterung** 
Nach der Download der Daten  werden wir auch nicht alles auf einmal ausgeben, sonder nur bestimmte  Infomationen, die für uns an der stelle interessieren. Für diese Filterung werden wir der OsmSharp benutzen.

## **Beispiel** 
 Für die Suche und Herunterladen der Daten findet man im Branch Tests.Hier möchte ich die geladenen Daten(Freiberg) nuten, um die Erste 5 knoten zu extraiehen:


`  await using var fileStream = File.OpenRead(path);

            // create source stream.
   XmlOsmStreamSource source = new XmlOsmStreamSource(fileStream);
   var anfangknoten =(from os in source
                             where os.Type == OsmSharp.OsmGeoType.Node  
                             select os).Take(5);
   var anfang = anfangknoten.ToComplete();
           
    Node[] knoten = new Node[anfang.Count()];

    for(int i = 0; i<anfang.Count();i++)
    {
         knoten[i] = (Node)anfang.ElementAt(i);
     }
            
     
 `
