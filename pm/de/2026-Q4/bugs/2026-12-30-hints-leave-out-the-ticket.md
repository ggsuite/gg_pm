# Hinweise lassen das Ticket weg, wenn gg außerhalb seines Ordners läuft

- Gefunden: 2026-12-30, `gg` 17.11.0
- Ticket: [name_ticket_in_hints](../tickets/2026-12-30-name_ticket_in_hints-name-the-ticket-in-hints.md)

## Was passiert

Ein Befehl, der in der Workspace-Wurzel läuft und sein Ticket mit `-i` nennt,
antwortet mit einem Hinweis, in dem das Ticket fehlt:

```text
> gg did review -i name_ticket_in_hints
✗ The current state was reviewed
Please run gg do review.
```

So kopiert scheitert `gg do review` in der Workspace-Wurzel: `Not inside a
ticket folder`.

## Was passieren soll

Außerhalb des Ticketordners nennt der Hinweis das Ticket, sodass sich der
Befehl kopieren und direkt dort ausführen lässt:

```text
Please run gg do review -i name_ticket_in_hints.
```

Im Ticketordner bleibt der Hinweis, wie er ist.

## Ursache

Die Hinweise sind feste Texte. `gg did review` in `gg_multi_commit` gibt
`gg do review` aus, egal in welchem Ordner es gestartet wurde; die Hinweise auf
`gg do commit`, `gg do push`, `gg do publish`, `gg do localize` und
`gg do configure-publish` tun dasselbe.

Am häufigsten trifft es `gg do publish`: Es soll mit `-i` in der
Workspace-Wurzel laufen, weil Windows einen Ticketordner nicht verschieben
kann, in dem ein Terminal steht.

## Behelf

`-i <ticket>` von Hand ergänzen oder vorher in den Ticketordner wechseln.
