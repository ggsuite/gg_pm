# keep_changelog_details: Keep the details of a commit message

## Goal

The details of a commit message stay in CHANGELOG.md up to the release, so the
changelog of a version names the changes behind each summary and nobody has to
repair it by hand.

## Requirements

Bug ticket: [The details of a commit message get lost](../bugs/2026-12-30-details-of-a-commit-message-get-lost.md)

## Affected repos

- `gg_changelog`: `Add` logs each line of a message as a list entry of its own
- `gg_one_commit`: `gg do commit` commits nothing when all lines of the
  message are logged already

## Steps

1. Reproduce the loss with tests: details survive a second `Add`, a `Release`
   and a second `gg do commit`
2. Log each non-empty line as an entry; do not double bullets
3. Skip the lines that are listed below `## Unreleased` already
4. Let `gg do commit` use the answer of `Add`

## Decisions taken

- The fix is in `Add`, where the text is written: `Release` and every other
  command that writes the file through cider need no change
- `Add` compares whole entries, not parts of the text: a detail that is a part
  of another entry must not get lost
- Plain text that older versions left below a list is not repaired
- `gg` itself needs no release: it takes the new versions with the next
  `dart pub global activate gg`

## Open questions

None.
