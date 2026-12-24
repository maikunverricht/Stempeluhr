# Stempeluhr

Arbeitszeiten stempeln, Aufträgen zuordnen, auswerten und Stundenzettel einreichen.

Live: <https://maikunverricht.github.io/Stempeluhr/>, eingebettet im [Kontor](https://github.com/maikunverricht/Kontor).

## Aufbau

- Eine einzige `index.html` mit CSS und JavaScript darin. Kein Build, kein Paketmanager, kein Server.
- Fremde Bibliotheken (Excel, PDF) liegen in `vendor/`, Schriften sind eingebettet. Die CSP im Kopf lässt keine fremden Server zu; nichts von einem CDN nachladen.
- Daten bleiben im Browser des Geräts oder in einer Datei, die der Nutzer selbst verknüpft.
- Der Block `WERKBANK-BUS` hält die Werkzeuge im selben Browser auf gleichem Stand. Er steht gleichlautend in Auftragsbuch, Stempeluhr, Kontor und `Kontor/personal/`; Änderungen überall nachziehen.
- Nur `index.html` bearbeiten. `Stempeluhr.html` ist eine ältere Kopie und wird nicht gepflegt.

## Daten

- Eigene Bestände beginnen mit `stempeluhr_`, zum Beispiel `stempeluhr_entries_v2` für die Buchungen. `wb-stempeluhr-summe` ist die Kopie für andere Werkzeuge.
- „Einreichen“ schreibt nach `wb-stundenzettel-eingang`; die Seite `personal/` im Kontor holt den Stundenzettel dort ab.
- Stundensatz: Es gilt der Satz, der heute im Auftragsbuch steht, erst der des Auftrags, dann der des Auftraggebers. Der beim Buchen gespeicherte Satz zählt nur, wenn das Auftragsbuch keinen kennt.
- Stunden × Stundensatz muss immer den angezeigten Betrag ergeben. Siehe `satzVon`; das Rechnungsbuch rechnet genauso, Änderungen in beiden Repos machen.
- Neuer Speicherschlüssel oder neue Datenbank: in der Sicherung des Kontors eintragen (siehe `CLAUDE.md` im Kontor-Repo), sonst fehlen die Daten in „Alles sichern“.

## Aussehen

- Vor jeder Arbeit an der Oberfläche den Skill `werkbank-stil` lesen: im Kontor-Repo unter `.claude/skills/werkbank-stil/SKILL.md` ([online](https://github.com/maikunverricht/Kontor/blob/main/.claude/skills/werkbank-stil/SKILL.md)). Er ist die einzige Quelle für den gemeinsamen Stil, hier nichts davon wiederholen.
- Der CSS-Block „Werkbank-Leitstand · gemeinsamer Stil“ ist in allen Werkzeugen gleich. Eigenes gehört in den Teil „Anpassung für dieses Werkzeug“ darunter.

## Arbeitsweise

- Antworten, Oberflächentexte, Kommentare und Commits auf Deutsch.
- Vor jedem Merge Darstellung **und** Funktion im Browser testen: Rechner und iPhone-Breite, hell und dunkel. Das iPhone ist das wichtigste Handy. Wurde nur in Chromium getestet, das dazusagen, denn Safari verhält sich anders.
- `main` ist live: GitHub Pages liefert den Stand nach dem Merge aus, es dauert einige Minuten. Deshalb über Branch und Pull Request arbeiten.
- Das Repo ist öffentlich. Keine echten Kunden-, Personal- oder Lohndaten, Stundensätze, Schlüssel oder Zugänge einchecken, auch nicht als Beispiel.
- Bei größeren Wünschen zuerst die offenen Punkte klären, dann bauen.
