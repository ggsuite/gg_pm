# Die Details einer Commit-Nachricht gehen verloren

- Gefunden: 2026-12-30, `gg` 17.11.0, `gg_changelog` 2.2.5
- Ticket: [keep_changelog_details](../tickets/2026-12-30-keep_changelog_details-keep-the-details-of-a-commit-message.md)

## Was passiert

`gg do commit` schreibt die `details` von `nextCommitMessage` in die
CHANGELOG.md. Der nächste protokollierte Commit entfernt sie wieder, ebenso
das Release von `gg do publish`. Von jeder Nachricht bleibt nur die erste
Zeile.

## Was passieren soll

Die Details bleiben in der CHANGELOG.md, und das Release führt sie auf.

## Ursache

`Add` in `gg_changelog` übergibt die ganze Nachricht als einen Eintrag an
cider. Die Leerzeile nach der ersten Zeile beendet die Liste, die Details
stehen darum als einfacher Text darunter. Schreibt cider die Datei neu, behält
es von einem Abschnitt nur die Listeneinträge.

Beim Commit fällt das nicht auf: Dessen Diff zeigt die Details noch.

## Behelf

Die Details von Hand in Listeneinträge umwandeln und mit
`gg do commit --no-interactive --no-log` committen.
