<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Keep the details of a commit message

## Motivation

- `gg do commit` logs a first line and details. The details vanished from
  CHANGELOG.md with the next commit or the release, see the
  [bug](../bugs/2026-12-30-details-of-a-commit-message-get-lost.md)
- The loss was silent: the released changelog looked complete

## Strategy

- Write details in the only form that survives when cider writes the file
  again: as list entries
- Fix it where the text is written, so commit and release both profit

## Implementation

- `gg_changelog` logs each line of a message as an entry of its own, without
  doubling bullets or repeating lines that are listed already
- `gg_one_commit` commits nothing when all lines are logged already
- The [ticket plan](../tickets/2026-12-30-keep_changelog_details-keep-the-details-of-a-commit-message.md) names the decisions

## Open Points

- Details an older version left as plain text below a list still get lost;
  turn them into list entries by hand
