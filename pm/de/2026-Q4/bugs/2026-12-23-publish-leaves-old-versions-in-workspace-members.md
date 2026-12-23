# Ein Publish lässt alte Versionen in Workspace-Mitgliedern stehen

- Gefunden: 2026-12-23, `gg` 17.11.0
- Ticket: [set_ref_version_in_workspace_members](../tickets/2026-12-23-set_ref_version_in_workspace_members-set-new-versions-in-workspace-members.md)

## Was passiert

`gg do publish` bricht bei einem Repo ab, dessen `pubspec.yaml` unter
`workspace:` den Eintrag `example` führt, sobald eine Abhängigkeit des Tickets
eine neue Major-Version bekommen hat: pub meldet `version solving failed`.

## Was passieren soll

Jedes Mitglied des Pub-Workspace, das die Abhängigkeit deklariert, bekommt die
neue Version ebenfalls, und der Publish läuft weiter.

## Ursache

`set-ref-version` in `gg_localize_refs` schreibt die neue Version nur in die
`pubspec.yaml` der Wurzel. Die Wurzel verlangt dann `^4.0.0`,
`example/pubspec.yaml` weiter `^3.0.1`, und pub löst beide gemeinsam auf.

Während der Arbeit am Ticket fällt das nicht auf: `pubspec_overrides.yaml`
zeigt auf die lokalen Checkouts und umgeht die Constraints.

## Behelf

Den Constraint im Mitglied von Hand anheben und `gg do publish --continue`
ausführen.
