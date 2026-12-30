# name_ticket_in_hints: Name the ticket in hints outside its folder

## Goal

Planned and implemented on 2026-12-30, not published yet.

Whoever runs gg outside the ticket folder can copy the command a hint names
and run it right there: the hint carries `-i <ticket>`. Inside the ticket
folder nothing changes.

It is for developers who work from the workspace root, above all when they
publish. As a bug ticket it serves no goal of the quarter.

## Requirements

Bug ticket: [Hints leave out the ticket when gg runs outside its folder](../bugs/2026-12-30-hints-leave-out-the-ticket.md)

## Affected repos

- `gg_multi_core`: a function that completes a command with `-i <ticket>`
  when the working directory lies outside the ticket; the hints of
  `ticket_localizer.dart` and `publish_planner.dart` use it
- `gg_one_core`: a caller of a did command can complete the commands of its
  suggestion for a single run; the message of an unfinished publish can, too
- `gg_multi_commit`: the hints of `did commit`, `did push`, `did review`,
  `do push` and `do review`
- `gg_multi_do_publish`: the hints of `do publish` and `do configure-publish`

## Hints to change

| Command named             | Printed by                                                                             |
| ------------------------- | -------------------------------------------------------------------------------------- |
| `gg do review`            | `did review`, `do review`                                                              |
| `gg do commit`            | `did commit`, `do push`, the check of localized refs                                   |
| `gg do push`              | `did push`, `do push`                                                                  |
| `gg do publish`           | `do publish`, also with `--continue` and `--restart`; `do review`, the publish planner |
| `gg do localize`          | `do publish`, the check of localized refs                                              |
| `gg do configure-publish` | `do publish`, the publish planner                                                      |

## Steps

1. Write the function in `gg_multi_core` and test it: in the ticket, in a
   repo of the ticket, in the workspace root, in another ticket, with a space
   in the path. The working directory can be passed in, so the tests do not
   depend on the folder they run in
2. Let `DidCommand` in `gg_one_core` take a function for a single run that
   completes the commands of its suggestion
3. Change the hints of `gg_multi_commit`, `did review` first
4. Change the hints of `gg_multi_do_publish`; the option comes last:
   `gg do publish --continue -i <ticket>`
5. Search the hints once more for commands that take `-i` and leave it out
6. Check in a real workspace: run each did command in the workspace root and
   in the ticket, copy the command of the hint and run it

## Decisions

- One rule decides: `-i` is added when the working directory lies outside the
  ticket. Whether the user typed `-i` does not matter
- `-i` gets the path from the working directory to the ticket, with forward
  slashes. In the workspace root that is just the ticket name; elsewhere the
  name alone would not be found
- The function reaches a did command as an entry of the `options` of `exec`,
  like the options of `do publish`. No signature changes
- `gg do localize` of the publish no longer says "in the ticket": the command
  itself says so now
- `gg do add transitive` stays as it is: `gg do add` has no `-i`
- `gg do maintain --continue` stays as it is: it names its ticket already

## Left out

- A publish of a ticket can also show hints of `gg_one_do_publish`, such as
  `gg do publish --continue` when origin already has the tag of the version.
  They do not know the ticket and still leave it out. The way is the same as
  for the did commands: hand the function over in the options
