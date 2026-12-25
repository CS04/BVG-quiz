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

Die Webseite fragt Berliner Straßenbahnlinien und Linienvarianten live über
[v6.vbb.transport.rest](https://v6.vbb.transport.rest/) ab. Für Berlin werden
die Linien des Betreibers `796` mit dem Produkt `tram` ausgewählt. Die
zugehörigen Stationsnamen einer gewählten Variante werden über `/stops/:id`
geladen. Ein API-Datenstand mit Linien, Varianten, Haltestellen-IDs und
Abfrageparametern ist in [tramlinien.json](./tramlinien.json) gespeichert.
