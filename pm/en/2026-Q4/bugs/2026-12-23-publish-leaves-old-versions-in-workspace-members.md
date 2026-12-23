# A publish leaves old versions in workspace members

- Found: 2026-12-23, `gg` 17.11.0
- Ticket: [set_ref_version_in_workspace_members](../tickets/2026-12-23-set_ref_version_in_workspace_members-set-new-versions-in-workspace-members.md)

## What happens

`gg do publish` stops at a repo whose `pubspec.yaml` lists `example` under
`workspace:` as soon as a dependency of the ticket got a new major version:
pub reports `version solving failed`.

## What should happen

Every member of the pub workspace that declares the dependency gets the new
version too, and the publish goes on.

## Cause

`set-ref-version` in `gg_localize_refs` writes the new version into the root
`pubspec.yaml` only. The root then asks for `^4.0.0`, `example/pubspec.yaml`
still for `^3.0.1`, and pub resolves both together.

While the ticket is worked on nobody notices: `pubspec_overrides.yaml` points
at the local checkouts and bypasses the constraints.

## Workaround

Raise the constraint in the member by hand and run
`gg do publish --continue`.
