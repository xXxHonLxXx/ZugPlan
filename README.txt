HONL · Zugplaner für GitHub Pages

Enthaltene Funktionen:
- Wochenplan für Mittags- und Abendzug, Montag bis Sonntag
- Allianzliste mit Auswahlfeldern; Namen bleiben lokal im Browser gespeichert
- PNG-Export mit HONL-Kopf, größerer Schrift und Tabellen in klaren Farben
- Ranglisten-Import für komplette Handy-Screenshots und bereits zugeschnittene Ranglisten

Nach dem Auslesen werden erkannte Namen automatisch auf Montag bis Samstag verteilt und in die Allianzliste aufgenommen. Die Reihenfolge der ersten 24 Spielerzeilen ist maßgeblich; doppelte Rangnummern durch Gleichstände verschieben die Zuordnung nicht.

Zuordnung:
- Spielerzeilen 1–6: Zug 1, Zugführer (Montag–Samstag)
- Spielerzeilen 7–12: Zug 2, Zugführer (Montag–Samstag)
- Spielerzeilen 13–18: Zug 1, VIP (Montag–Samstag)
- Spielerzeilen 19–24: Zug 2, VIP (Montag–Samstag)
- Sonntag bleibt unverändert.

Die Schreibweisen werden nach dem Import zur Kontrolle angezeigt. Nicht erkannte Zeilen werden übersprungen; die Namen danach bleiben ihrer Position zugeordnet. Falls bereits belegte Felder überschrieben würden, fragt die Seite vorher nach.

Der Screenshot wird lokal im Browser verarbeitet. Die Texterkennung wird bei der ersten Verwendung aus einem CDN geladen; dafür ist eine Internetverbindung erforderlich. Je nach Schärfe und Auflösung können einzelne Buchstaben falsch erkannt werden.

Zum Aktualisieren deiner Website: Entpacke die ZIP und lade index.html sowie die beiden Dateien im Ordner assets in den Stammordner (/) des Branches main hoch. Bestätige mit Commit changes. GitHub Pages veröffentlicht danach die neue Version.
