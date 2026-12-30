<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Die Details einer Commit-Nachricht behalten

## Motivation

- `gg do commit` protokolliert eine erste Zeile und Details. Die Details
  verschwanden mit dem nächsten Commit oder dem Release aus der CHANGELOG.md,
  siehe den [Bug](../bugs/2026-12-30-details-of-a-commit-message-get-lost.md)
- Der Verlust blieb unbemerkt: Das veröffentlichte Changelog sah vollständig
  aus

## Strategie

- Details in der einzigen Form schreiben, die es übersteht, wenn cider die
  Datei neu schreibt: als Listeneinträge
- Dort korrigieren, wo der Text geschrieben wird: So profitieren Commit und
  Release

## Umsetzung

- `gg_changelog` protokolliert jede Zeile einer Nachricht als eigenen Eintrag,
  ohne Aufzählungszeichen zu verdoppeln oder schon vorhandene Zeilen zu
  wiederholen
- `gg_one_commit` committet nichts, wenn alle Zeilen schon protokolliert sind
- Der [Ticketplan](../tickets/2026-12-30-keep_changelog_details-keep-the-details-of-a-commit-message.md) nennt die Entscheidungen

## Offene Punkte

- Details, die eine ältere Version als einfachen Text unter einer Liste
  hinterlassen hat, gehen weiter verloren; von Hand in Listeneinträge
  umwandeln
