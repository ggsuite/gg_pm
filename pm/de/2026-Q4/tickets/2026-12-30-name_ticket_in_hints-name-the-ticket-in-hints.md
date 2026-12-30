# name_ticket_in_hints: Das Ticket in Hinweisen außerhalb seines Ordners nennen

## Ziel

Geplant und umgesetzt am 2026-12-30, noch nicht veröffentlicht.

Wer gg außerhalb des Ticketordners ausführt, kann den Befehl aus einem Hinweis
kopieren und direkt dort ausführen: Der Hinweis enthält `-i <ticket>`. Im
Ticketordner ändert sich nichts.

Es ist für Entwickler, die aus der Workspace-Wurzel arbeiten, vor allem beim
Veröffentlichen. Als Bug-Ticket dient es keinem Ziel des Quartals.

## Anforderungen

Bug-Ticket: [Hinweise lassen das Ticket weg, wenn gg außerhalb seines Ordners läuft](../bugs/2026-12-30-hints-leave-out-the-ticket.md)

## Betroffene Repos

- `gg_multi_core`: eine Funktion, die einen Befehl um `-i <ticket>` ergänzt,
  wenn das Arbeitsverzeichnis außerhalb des Tickets liegt; die Hinweise in
  `ticket_localizer.dart` und `publish_planner.dart` nutzen sie
- `gg_one_core`: Wer einen did-Befehl aufruft, kann die Befehle in dessen
  Hinweis für einen einzelnen Lauf ergänzen; für die Meldung eines
  unfertigen Publish geht das auch
- `gg_multi_commit`: die Hinweise von `did commit`, `did push`, `did review`,
  `do push` und `do review`
- `gg_multi_do_publish`: die Hinweise von `do publish` und
  `do configure-publish`

## Zu ändernde Hinweise

| Genannter Befehl          | Ausgegeben von                                                                       |
| ------------------------- | ------------------------------------------------------------------------------------ |
| `gg do review`            | `did review`, `do review`                                                            |
| `gg do commit`            | `did commit`, `do push`, Prüfung der lokalen Refs                                    |
| `gg do push`              | `did push`, `do push`                                                                |
| `gg do publish`           | `do publish`, auch mit `--continue` und `--restart`; `do review`, der Publish-Planer |
| `gg do localize`          | `do publish`, Prüfung der lokalen Refs                                               |
| `gg do configure-publish` | `do publish`, der Publish-Planer                                                     |

## Schritte

1. Die Funktion in `gg_multi_core` schreiben und testen: im Ticket, in einem
   Repo des Tickets, in der Workspace-Wurzel, in einem anderen Ticket, mit
   Leerzeichen im Pfad. Das Arbeitsverzeichnis lässt sich übergeben, damit die
   Tests nicht von dem Ordner abhängen, in dem sie laufen
2. `DidCommand` in `gg_one_core` für einen einzelnen Lauf eine Funktion
   annehmen lassen, die die Befehle in seinem Hinweis ergänzt
3. Die Hinweise in `gg_multi_commit` ändern, `did review` zuerst
4. Die Hinweise in `gg_multi_do_publish` ändern; die Option steht am Ende:
   `gg do publish --continue -i <ticket>`
5. Die Hinweise noch einmal nach Befehlen durchsuchen, die `-i` annehmen und
   es weglassen
6. In einem echten Workspace prüfen: jeden did-Befehl in der Workspace-Wurzel
   und im Ticket ausführen, den Befehl aus dem Hinweis kopieren und ausführen

## Entscheidungen

- Eine Regel entscheidet: `-i` kommt dazu, wenn das Arbeitsverzeichnis
  außerhalb des Tickets liegt. Ob der Nutzer `-i` getippt hat, ist egal
- `-i` bekommt den Pfad vom Arbeitsverzeichnis zum Ticket, mit
  Schrägstrichen. In der Workspace-Wurzel ist das genau der Ticketname;
  anderswo würde der Name allein nicht gefunden
- Die Funktion erreicht einen did-Befehl als Eintrag in den `options` von
  `exec`, wie die Optionen von `do publish`. Keine Signatur ändert sich
- `gg do localize` beim Veröffentlichen sagt nicht mehr „in the ticket“: Das
  sagt jetzt der Befehl selbst
- `gg do add transitive` bleibt, wie es ist: `gg do add` kennt kein `-i`
- `gg do maintain --continue` bleibt, wie es ist: Es nennt sein Ticket schon

## Weggelassen

- Beim Veröffentlichen eines Tickets können auch Hinweise von
  `gg_one_do_publish` erscheinen, etwa `gg do publish --continue`, wenn origin
  den Tag der Version schon hat. Sie kennen das Ticket nicht und lassen es
  weiter weg. Der Weg ist derselbe wie bei den did-Befehlen: die Funktion in
  den Optionen übergeben
