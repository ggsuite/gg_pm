# set_ref_version_in_workspace_members: Set new versions in workspace members

## Goal

A publish sets the new version of a dependency in the members of a pub
workspace too, such as `example/`, so nobody has to repair a release by hand.

It serves the goal
[publish a ticket in minutes](../goals/publish-a-ticket-in-minutes.md).

## Requirements

Bug ticket: [A publish leaves old versions in workspace members](../bugs/2026-12-23-publish-leaves-old-versions-in-workspace-members.md)

## Affected repos

- `gg_localize_refs`: `set-ref-version` updates every member that declares the
  dependency, `get-ref-version` finds one that only a member declares
- `gg_multi_do_publish`: test of a publish with an `example` member

## Steps

1. List the members of a pub workspace, glob patterns and nested lists included
2. Set the version in the project and its members, each with its own operator
   and `tag_pattern`; write nothing when one of the manifests fails
3. Test a major bump and the restore after a failed publish

## Decisions taken

- A member with `any`, `path:` or `sdk:` stays as it is: it names no version
- The rollback needs no change: it resets the whole repo with git
- Only the members of a pub workspace are covered, not those of a pnpm one

## Open questions

None.
