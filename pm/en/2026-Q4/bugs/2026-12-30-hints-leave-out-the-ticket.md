# Hints leave out the ticket when gg runs outside its folder

- Found: 2026-12-30, `gg` 17.11.0
- Ticket: [name_ticket_in_hints](../tickets/2026-12-30-name_ticket_in_hints-name-the-ticket-in-hints.md)

## What happens

A command that runs in the workspace root and names its ticket with `-i`
answers with a hint that leaves the ticket out:

```text
> gg did review -i name_ticket_in_hints
✗ The current state was reviewed
Please run gg do review.
```

Copied as it is, `gg do review` fails in the workspace root: `Not inside a
ticket folder`.

## What should happen

Outside the ticket folder the hint names the ticket, so the command can be
copied and run right there:

```text
Please run gg do review -i name_ticket_in_hints.
```

Inside the ticket folder the hint stays as it is.

## Cause

The hints are fixed texts. `gg did review` in `gg_multi_commit` prints
`gg do review`, whatever folder it was started in; the hints that name
`gg do commit`, `gg do push`, `gg do publish`, `gg do localize` and
`gg do configure-publish` do the same.

`gg do publish` meets it most: it is meant to run in the workspace root with
`-i`, because Windows cannot move a ticket folder a terminal sits in.

## Workaround

Add `-i <ticket>` by hand, or change into the ticket folder first.
