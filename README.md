# KI Prompt

25.12.2026 um 9:40 Uhr:
Kannst du mir eine Webseite programmieren, die mich die Straßenbahnstationen in Berlin abgefragt. Dazu soll die Webseite alle Straßenbahnstationen aller Linien kennen und mich bezüglich einer Linie abfragen und dabei Verzweigungen berücksichtigen.

Dabei sollen mir alle Straßenbahnstationen einer Linie angezeigt werden, und meine Aufgabe ist es, diese in die richtige Reihenfolge zu bringen.




Bitte speichere die Straßenbahnstationen lokal. Wenn ich der Meinung bin, dass meine Reihenfolge stimmt, speichere meine Reihenfolge lokal und zeige die Unterschiede zu einer aktuellen Abfrage. Dabei möchte ich Stationen hinzufügen oder entfernen können.





nächster Versuch:
Kannst du mir eine Webseite programmieren, die mich die Straßenbahnstationen in Berlin abgefragt. Dazu soll die Webseite alle Straßenbahnstationen aller Linien kennen und mich bezüglich einer Linie abfragen und dabei Verzweigungen berücksichtigen.

Bitte entnimm die Straßenbahnlinien und -stationen von folgendem Dokument: https://www.vbb.de/fileadmin/user_upload/VBB/Dokumente/Liniennetze/berlin-strassenbahnlinien.pdf

Dabei sollen mir alle Straßenbahnstationen einer Linie angezeigt werden, und meine Aufgabe ist es, diese in die richtige Reihenfolge zu bringen.

Zur farblichen Hervorhebung verwende blau (korrekt) und orange (falsche Position).


Lege ein GitHub-Repository an und lade index.html ins Stammverzeichnis hoch.
Öffne im Repository Settings → Pages.
Wähle Deploy from a branch, dann main und /(root), und speichere.
GitHub zeigt dir anschließend die öffentliche Adresse an, meist https://<benutzername>.github.io/<repository>/.




Bewegen mit iPad
Gruppieren mit Vorgänger Nachfolger



Linienführung aktuell, außer das mit der Baustelle in Köpenick mit Stand 
https://berlin-straba.de/images/Bauplan/liniennetzplan_standard/1992-0000_bvg/BVG_2024-08-17_T-Standard.pdf


Bitte entnimm die Straßenbahnlinien und -stationen von folgendem Dokument: https://www.vbb.de/fileadmin/user_upload/VBB/Dokumente/Liniennetze/berlin-strassenbahnlinien.pdf







## Datenquelle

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
