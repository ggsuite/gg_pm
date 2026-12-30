# The details of a commit message get lost

- Found: 2026-12-30, `gg` 17.11.0, `gg_changelog` 2.2.5
- Ticket: [keep_changelog_details](../tickets/2026-12-30-keep_changelog_details-keep-the-details-of-a-commit-message.md)

## What happens

`gg do commit` writes the `details` of `nextCommitMessage` into CHANGELOG.md.
The next logged commit removes them again, and so does the release of
`gg do publish`. Only the first line of each message stays.

## What should happen

The details stay in CHANGELOG.md, and the release lists them.

## Cause

`Add` in `gg_changelog` hands the complete message to cider as one entry. The
blank line after the first line ends the list, so the details stand below it
as plain text. Whenever cider writes the file again it keeps only the list
entries of a section.

Nobody notices it at the commit: the diff of that commit still shows the
details.

## Workaround

Turn the details into list entries by hand and commit them with
`gg do commit --no-interactive --no-log`.
