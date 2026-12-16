# Contributing

## Pull requests

Every PR body follows `.github/pull_request_template.md`: **Summary**,
**Files changed** (an ASCII tree of every file in the PR, `+` added, `-`
deleted, `~` modified, `>` renamed, each with a `# what changed` comment),
**Evidence** (a real before and after, not "tests pass"), and **Merge
Danger**:
- **Door:** one-way or two-way.
- **Breaks by design:** what changes for users or other files even if the
  PR is right.
- **Blast radius:** what breaks if it's wrong.

Delete the template's `<!-- -->` prompts before opening.

Test results go on the PR as a comment. The first line is a visible
`**Tester verdict: PASS|CONCERN|FAIL**`. The acceptance-criteria table,
the commands run, and what was not tested go inside a `<details>` block.

Never write closes/fixes/resolves #N. Write "addresses #N"; closing an
issue is the owner's call.

The format is adapted from Matt Pocock's `pr` skill (MIT,
[mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr)).
Its Summary visuals credit Dex Horthy's `show-me` skill. "Breaks by
design" is our addition.

### Always a one-way door in this repo

This is a starting list. Extend it as code lands. Mark these
`**Door:** one-way` and expect them to be read slowly:

- **Changing the format or location of a user's own data** (their resume,
  job history, or application records). Those files live on the user's
  machine outside version control, so the user has no undo.
- **Anything that sends data off the user's machine.**
- **`.gitignore` or other rules that decide whether personal data can
  reach git history.** This repo is public.
- **Renaming or removing a command, file, or option that users have
  already been told about.**
- **Changing the license.**
