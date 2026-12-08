# Seeblick Murdoku

Handy-App zum Lösen der Murdoku-Fälle aus „Das Testament von Seeblick“ und „Schloss Frostenau“.

## Spielen
Auf dem iPhone in Safari öffnen und über „Teilen → Zum Home-Bildschirm“ als App ablegen. Nach dem ersten Öffnen funktioniert sie auch offline. Der Spielstand und das Tipp-Guthaben werden auf dem Gerät gespeichert.

## Fälle freischalten (Verwaltung)
Alles steht in der Datei `freigabe.json`. Auf GitHub die Datei öffnen, oben rechts auf den Stift klicken, Zahl ändern, unten „Commit changes“ drücken. Nach etwa einer Minute ist die Änderung online, beim nächsten Öffnen der App mit Internet kommt sie an.

- `band1` bis `band4`: wie viele Fälle des Bandes spielbar sind, immer die ersten N. `0` blendet den Band ganz aus. Band 1: 20 Fälle (Seeblick, Landhaus), Band 2: 35 (Seeblick, Grand Hotel), Band 3: 15 (Frostenau, Eingeschneit), Band 4: 13, der 13. ist das Finale (Frostenau, Rüstkammer). Beim Finale von Band 4 sollten auch alle 12 Fälle davor freigeschaltet sein.
- `tipps.start`: Startguthaben für neue Spieler.
- `tipps.proFall`: Tipps für jeden gelösten Fall; `tipps.ohneHilfe`: Extra, wenn ohne Hilfe gelöst; `tipps.meisterfall`: Extra für Meisterfälle.
- `kosten`: Preis jeder Hilfe in Tipps (Einstieg, Fehler zeigen, Person aufdecken, Lüge entlarven, Lösung zeigen).
