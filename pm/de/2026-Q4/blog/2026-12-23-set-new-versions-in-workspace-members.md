<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Neue Versionen in Workspace-Mitgliedern setzen

## Motivation

- Am 2026-12-23 brach ein Publish bei einem Repo mit `example/` ab: Die
  Wurzel verlangte die neue Major-Version einer Abhängigkeit, das Beispiel
  die alte
- Das von Hand zu reparieren kostet mitten im Release Zeit und kommt mit
  jeder Major-Version wieder, siehe den [Bug](../bugs/2026-12-23-publish-leaves-old-versions-in-workspace-members.md)

## Strategie

- Eine neue Version überall dort setzen, wo pub sie auflöst: im Repo und in
  allen Mitgliedern seines Pub-Workspace
- Dort korrigieren, wo die Version geschrieben wird: So profitiert jeder
  Befehl, der eine Version setzt, nicht nur der Publish

## Umsetzung

- `gg_localize_refs` setzt und liest Versionen in den Workspace-Mitgliedern,
  jeweils mit eigenem Operator und `tag_pattern`
- `gg_multi_do_publish` testet einen Publish mit Beispiel, samt Zurücksetzen
  nach einem Fehlschlag
- Der [Ticketplan](../tickets/2026-12-23-set_ref_version_in_workspace_members-set-new-versions-in-workspace-members.md) nennt die Entscheidungen

## Offene Punkte

- Mitglieder eines pnpm-Workspace sind nicht abgedeckt
