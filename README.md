# Max-Level-Jagd

Alle spielbaren Charaktere der Borderlands-Reihe und unser Weg, jeden davon auf das Maximallevel zu bringen. Jeder Spieler hat eine eigene Ansicht mit eigener Adresse, zum Beispiel `bl.nerdbau.de/?spieler=andre`. Die Rangliste vergleicht alle nach der Summe ihrer Level.

**Zur Seite: [bl.nerdbau.de](https://bl.nerdbau.de/)**

![Schriftzug Max-Level-Jagd über fünf Charakterkarten mit Fortschrittsbalken](vorschau.jpg)

Eine statische Seite aus HTML, CSS und JavaScript, ohne Framework und ohne Build-Schritt. Mit Suche, Gruppierung, Sortierung sowie Tag- und Nachtmodus.

## Level pflegen

Die Daten stehen in CSV-Dateien:

- `level/<spieler>.csv`: die Level eines Spielers. Bei 0 oder ohne Level erscheint die Karte als "offen".
- `spieler.csv`: alle Spieler. Der erste Eintrag ist die Startansicht.
- `charaktere.csv`: Charaktere mit Klasse und Bild, für alle gleich.
- `spiele.csv`: Spiele mit Erscheinungsjahr und Maximallevel.

Neuer Spieler: Zeile in `spieler.csv` ergänzen, eine vorhandene Datei in `level/` unter der neuen `id` kopieren und die Level anpassen.

## Lokal starten

Die Seite lädt die CSV-Dateien nach und braucht deshalb einen kleinen Webserver:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Danach [localhost:8000](http://localhost:8000) öffnen.

## Lizenz

Der Code steht unter der [MIT-Lizenz](LICENSE). Sie gilt nicht für Bilder, Symbole und Schriften in `avatars/`, `banner/`, `klassen/` und `fonts/` sowie `vorschau.jpg`. Dafür gelten die Angaben im nächsten Abschnitt.

## Bilder und Rechte

Inoffizielles, nicht-kommerzielles Fanprojekt, nicht mit Gearbox oder 2K verbunden. Borderlands und die Charakternamen gehören ihren Rechteinhabern.

- Charakterbilder: [Plates & Oatcakes](https://www.platesandoatcakes.com/borderlands)
- Klassensymbole: Lorc und Delapouite, [game-icons.net](https://game-icons.net), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), angepasst
- Banner am Tag: ["borderlands2-0002"](https://www.flickr.com/photos/117054957@N06/14347589082) von Jovial Joystick, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), bearbeitet
- Banner bei Nacht: ["Borderlands 2"](https://www.flickr.com/photos/k_putt/13918315158/) von K-putt, [CC BY-NC 2.0](https://creativecommons.org/licenses/by-nc/2.0/), bearbeitet
- Schriften: Bangers und Barlow Condensed, SIL Open Font License, Lizenztexte in `fonts/`
