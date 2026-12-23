# set_ref_version_in_workspace_members: Neue Versionen in Workspace-Mitgliedern setzen

## Ziel

Ein Publish setzt die neue Version einer Abhängigkeit auch in den Mitgliedern
eines Pub-Workspace, etwa in `example/`, damit niemand ein Release von Hand
reparieren muss.

Es dient dem Ziel
[Ein Ticket in Minuten veröffentlichen](../goals/publish-a-ticket-in-minutes.md).

## Anforderungen

Bug-Ticket:
[Ein Publish lässt alte Versionen in Workspace-Mitgliedern stehen](../bugs/2026-12-23-publish-leaves-old-versions-in-workspace-members.md)

## Betroffene Repos

- `gg_localize_refs`: `set-ref-version` aktualisiert jedes Mitglied, das die
  Abhängigkeit deklariert, `get-ref-version` findet auch eine, die nur ein
  Mitglied deklariert
- `gg_multi_do_publish`: Test eines Publish mit einem Mitglied `example`

## Schritte

1. Die Mitglieder eines Pub-Workspace auflisten, samt Glob-Mustern und
   verschachtelten Listen
2. Die Version im Projekt und in den Mitgliedern setzen, jeweils mit eigenem
   Operator und `tag_pattern`; nichts schreiben, wenn ein Manifest scheitert
3. Eine Major-Erhöhung und das Zurücksetzen nach einem Fehlschlag testen

## Getroffene Entscheidungen

- Ein Mitglied mit `any`, `path:` oder `sdk:` bleibt, wie es ist: Es nennt
  keine Version
- Der Rollback braucht keine Änderung: Er setzt das ganze Repo mit Git zurück
- Abgedeckt sind nur Mitglieder eines Pub-Workspace, nicht die eines
  pnpm-Workspace

## Offene Fragen

Keine.
