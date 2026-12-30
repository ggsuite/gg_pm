<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Das Ticket in Hinweisen außerhalb seines Ordners nennen

## Motivation

- gg beantwortet viele Befehle mit einem Hinweis wie
  `Please run gg do review.`
- In der Workspace-Wurzel scheitert dieser Befehl, weil er sein Ticket dort
  nicht kennt, siehe den [Bug](../bugs/2026-12-30-hints-leave-out-the-ticket.md)
- Am häufigsten trifft es `gg do publish`, das in der Workspace-Wurzel laufen
  soll

## Strategie

- Außerhalb des Ticketordners nennt ein Hinweis das Ticket:
  `Please run gg do review -i my_ticket.` Im Ticketordner ändert sich nichts
- Eine Funktion entscheidet für alle Hinweise; es zählt nur der aktuelle
  Ordner, nicht, ob der Nutzer `-i` getippt hat

## Umsetzung

- `gg_multi_core` hat die Funktion `ticketCommand` und nutzt sie in den
  eigenen Meldungen
- `gg_one_core` lässt einen Aufrufer die Befehle eines Hinweises für einen
  einzelnen Lauf ergänzen
- `gg_multi_commit` und `gg_multi_do_publish` nennen das Ticket in den
  Hinweisen ihrer Befehle
- Der [Ticketplan](../tickets/2026-12-30-name_ticket_in_hints-name-the-ticket-in-hints.md) nennt die Entscheidungen

## Offene Punkte

- Die Hinweise von `gg_one_do_publish` nennen das Ticket noch nicht
