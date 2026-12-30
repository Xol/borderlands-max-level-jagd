# Max-Level-Jagd

Statische Übersichtsseite für alle spielbaren Charaktere der Borderlands-Reihe und ihren Fortschritt bis zum Maximallevel. Inoffizielles, nicht-kommerzielles Fanprojekt.

## Aufbau

- `index.html`: die komplette Seite aus HTML, CSS und Vanilla JS, ohne Build-Schritt.
- `charaktere.csv`: `spiel,name,klasse,avatar`. Gemeinsame Liste für alle Spieler.
- `spieler.csv`: `id,name`. Der erste Eintrag ist die Startansicht, die Auswahl sortiert selbst nach Alphabet.
- `level/<id>.csv`: `spiel,name,level`, eine Datei je Spieler. `spiel` und `name` müssen wie in `charaktere.csv` geschrieben sein. Fehlende Zeilen, leere Level und 0 zeigen die Karte als "offen" mit grauem Bild.
- `spiele.csv`: `id,titel,jahr,maxlevel`. Steigt ein Maximallevel, genügt die Änderung hier.
- `avatars/`: Charakterbilder als `spiel-name.webp`, 480 px breit.
- `klassen/`: ein SVG je Klasse, Dateiname in Kleinbuchstaben mit Bindestrichen (`eigene-klasse.svg`).
- `banner/`: Kopfbilder für Tag- und Nachtmodus.
- `favicon.svg`, `apple-touch-icon.png`: Symbol für Browser-Tab und Startbildschirm.
- `vorschau.jpg`: Bild für die Linkvorschau, 1200 × 630 px. Die Adresse der Seite steht dafür fest in den Meta-Angaben von `index.html`.
- `fonts/`: Bangers und Barlow Condensed, nur Latin-Zeichensatz.

Lokal starten, weil `fetch` einen Webserver braucht:

    python3 -m http.server 8000 --bind 127.0.0.1

## Regeln

- Werte aus den CSVs vor der Ausgabe mit `esc()` escapen. Der Parser akzeptiert Komma und Semikolon.
- Der Spieler steht in der Adresse (`?spieler=andre`). Neue Spieler brauchen eine Zeile in `spieler.csv` und eine Datei in `level/`, die `id` in Kleinbuchstaben.
- Rangliste (`?ansicht=rangliste`): Es zählt die Summe aller Level, bei Gleichstand die Zahl der Charaktere auf Maximallevel. Ist beides gleich, wird der Platz geteilt.
- Jeder Charakter hat je Spieler genau eine Karte. Bei mehreren Spielständen zählt das höchste Level.
- Bildquelle je Karte: Avatar aus der CSV, sonst Klassensymbol, sonst neutraler Schild.
- Farben als Variablen in `:root` und `:root[data-modus=nacht]` pflegen und jede Änderung an der Optik in beiden Modi prüfen.
- Alle Ressourcen liegen im Repo. Beim Aufruf der Seite gehen keine Anfragen an Dritte.
- Texte auf der Seite sind deutsch.

## Rechte und Nennungen

Die Nennungen im Footer gehören zur Nutzungserlaubnis und bleiben, solange das jeweilige Material verwendet wird.

- Code: MIT, siehe `LICENSE`. Das übrige Material in dieser Liste ist davon ausgenommen.
- `avatars/`: [Plates & Oatcakes](https://www.platesandoatcakes.com/borderlands), laut Webseite frei nutzbar.
- `klassen/`: Lorc und Delapouite, [game-icons.net](https://game-icons.net), CC BY 3.0, angepasst.
- `banner/tag.webp`: Jovial Joystick, CC BY 2.0, bearbeitet.
- `banner/nacht.webp`: K-putt, CC BY-NC 2.0, bearbeitet.
- `vorschau.jpg`: enthält Charakterbilder von Plates & Oatcakes, Angaben wie bei `avatars/`.
- `fonts/`: SIL Open Font License, Lizenztexte liegen bei.
- Spielmaterial: Laut [Richtlinie von 2K](https://support.2k.com/hc/articles/201335153) nur nicht-kommerziell und ohne Story-Spoiler. Werbung, Verkauf und bezahlte Mitgliedschaften scheiden damit aus.

Neues Bildmaterial braucht eine geklärte Nutzungserlaubnis. Offizielle Logos werden nicht verwendet.
