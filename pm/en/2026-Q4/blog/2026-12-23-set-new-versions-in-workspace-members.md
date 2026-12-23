<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Set new versions in workspace members

## Motivation

- On 2026-12-23 a publish stopped at a repo with an `example/`: the root
  asked for the new major version of a dependency, the example for the old
  one
- Repairing that by hand costs time in the middle of a release and returns
  with every major version, see the [bug](../bugs/2026-12-23-publish-leaves-old-versions-in-workspace-members.md)

## Strategy

- Set a new version wherever pub resolves it: in the repo and in all members
  of its pub workspace
- Fix it where the version is written, so every command that sets a version
  profits, not only the publish

## Implementation

- `gg_localize_refs` sets and reads versions in the workspace members, each
  with its own operator and `tag_pattern`
- `gg_multi_do_publish` tests a publish with an example, the restore after a
  failure included
- The [ticket plan](../tickets/2026-12-23-set_ref_version_in_workspace_members-set-new-versions-in-workspace-members.md) names the decisions

## Open Points

- Members of a pnpm workspace are not covered
