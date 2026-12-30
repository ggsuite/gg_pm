# keep_changelog_details: Die Details einer Commit-Nachricht behalten

## Ziel

Die Details einer Commit-Nachricht bleiben bis zum Release in der
CHANGELOG.md. So nennt das Changelog einer Version die Änderungen hinter jeder
Zusammenfassung, und niemand muss es von Hand reparieren.

## Anforderungen

Bug-Ticket:
[Die Details einer Commit-Nachricht gehen verloren](../bugs/2026-12-30-details-of-a-commit-message-get-lost.md)

## Betroffene Repos

- `gg_changelog`: `Add` protokolliert jede Zeile einer Nachricht als eigenen
  Listeneintrag
- `gg_one_commit`: `gg do commit` committet nichts, wenn alle Zeilen der
  Nachricht schon protokolliert sind

## Schritte

1. Den Verlust mit Tests nachstellen: Details überstehen ein zweites `Add`,
   ein `Release` und ein zweites `gg do commit`
2. Jede nicht leere Zeile als Eintrag protokollieren; Aufzählungszeichen nicht
   verdoppeln
3. Zeilen überspringen, die unter `## Unreleased` schon stehen
4. `gg do commit` die Antwort von `Add` auswerten lassen

## Getroffene Entscheidungen

- Korrigiert wird in `Add`, wo der Text geschrieben wird: `Release` und jeder
  andere Befehl, der die Datei über cider schreibt, braucht keine Änderung
- `Add` vergleicht ganze Einträge, nicht Teile des Textes: Ein Detail, das in
  einem anderen Eintrag vorkommt, darf nicht verloren gehen
- Einfacher Text, den ältere Versionen unter einer Liste hinterlassen haben,
  wird nicht repariert
- `gg` selbst braucht kein Release: Es übernimmt die neuen Versionen mit dem
  nächsten `dart pub global activate gg`

## Offene Fragen

Keine.
