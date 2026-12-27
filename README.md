# Datenquelle

Für „Aktuelle Abfrage“ lädt die Webseite Berliner Straßenbahnlinien und Varianten über
[v6.vbb.transport.rest](https://v6.vbb.transport.rest/) ab. Für Berlin werden
die Linien des Betreibers `796` mit dem Produkt `tram` ausgewählt. Varianten
und Haltestellen werden erst nach Auswahl einer Linie abgefragt.

Unter „Datenquelle“ sind die in [projectlines.json](./projectlines.json)
gespeicherten Projektlinien vorausgewählt. „Aktuelle Abfrage“ steht als
Alternative am Ende der Liste. Gespeicherte Strecken enthalten nur Linienname,
Start- und Endhaltestelle sowie Stationsnamen. Um eine aktuelle Strecke
hinzuzufügen, verwende „Linie im Projekt speichern“. Browser mit File System
Access API öffnen einen Dateidialog zum Speichern der JSON-Datei. In anderen
Browsern wird die aktualisierte Datei heruntergeladen; ersetze damit anschließend
`projectlines.json` im Projekt. Eine statische Webseite kann Projektdateien nicht
ohne eine solche ausdrückliche Dateiauswahl überschreiben.

Wenn VBB für eine Linienvariante eine Stations-ID liefert, die der
Stations-Endpunkt nicht mehr kennt, zeigt das Quiz die betroffene ID und den
Ursprung des Fehlers an. Das ist ein inkonsistenter VBB-Datensatz und kein
ungültiges URL-Format.

Haltestellen lassen sich über die Pfeile einzeln oder bis an die nächste Gruppe
verschieben; Listenanfang und -ende zählen dabei als Gruppen. Ziehen am
Griffsymbol verschiebt eine ganze Gruppe zusammen. Gruppen sind mit einem
Rahmen markiert; beim Ziehen zeigt eine Linie die Einfügeposition an.
