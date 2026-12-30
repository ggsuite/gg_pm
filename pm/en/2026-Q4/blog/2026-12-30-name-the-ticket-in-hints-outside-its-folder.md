<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Name the ticket in hints outside its folder

## Motivation

- gg answers many commands with a hint such as `Please run gg do review.`
- In the workspace root that command fails, because it does not know its
  ticket there, see the [bug](../bugs/2026-12-30-hints-leave-out-the-ticket.md)
- It hits `gg do publish` most, which is meant to run in the workspace root

## Strategy

- Outside the ticket folder a hint names the ticket:
  `Please run gg do review -i my_ticket.` Inside of it nothing changes
- One function decides for all hints; only the current folder counts, not
  whether the user typed `-i`

## Implementation

- `gg_multi_core` has the function `ticketCommand` and uses it in its own
  messages
- `gg_one_core` lets a caller complete the commands of a suggestion for a
  single run
- `gg_multi_commit` and `gg_multi_do_publish` name the ticket in the hints of
  their commands
- The [ticket plan](../tickets/2026-12-30-name_ticket_in_hints-name-the-ticket-in-hints.md) names the decisions

## Open Points

- The hints of `gg_one_do_publish` do not name the ticket yet
