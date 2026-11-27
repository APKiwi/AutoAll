# Auto All contributor instructions

Read [README.md](README.md) for the source layout, deployment boundary, and regression commands.
`CLAUDE.md` imports this file so every harness receives the same Workshop rules.

Keep root instructions within 16 KiB combined. Check edits with
`sh scripts/check-agent-instructions.sh --tree` and put detailed reference material in linked docs.

## Steam Workshop change notes

When drafting change notes for this mod:

- Match the established style at https://steamcommunity.com/sharedfiles/filedetails/changelog/3777237134.
- Return a paste-ready plain-text block with matching `ENGLISH` and `PORTUGUES (BR)` sections.
- Use `NEW` and `FIXES`, with `NOVIDADES` and `CORRECOES`, only when those sections are needed.
- Keep the notes short and terse. Cover player-visible behavior only, with one compact paragraph per change.
- Include defaults or important exceptions when they affect how the feature behaves.
- Credit the reporter by Steam display name when known.
- Keep the Brazilian Portuguese text ASCII-only to match the existing Workshop entries.
- Do not add an introduction, summary, testing details, implementation details, or filler unless the user asks.
- Never commit the notes. They go straight to the Workshop change log, which is the only copy. `PATCHNOTES-*.md` is gitignored.

## Code comments

Comments are rare. Comment only logic that departs from standard practice or rests on a niche
product, platform or API reason, and give that reason in one or two lines, with an upstream bug or
vendor link when one exists. A doc comment (XMLDoc, JSDoc, docstring) is one summary line, never a
paragraph, remarks or parameter blocks. No narration, section banners, Arrange, Act and Assert
markers, commented-out code, TODOs or history such as ticket numbers. Comments a tool reads, such as
version trailers, pragmas and generated markers, are exempt. A suppression carries its one-line
reason. A change brings comments on the lines it edits up to this bar or removes them, and leaves
the rest alone.

## Programs, docs and scratch

- Docs describe the system as it is today. Update them in the same commit as the behaviour they describe,
  with each reason or gotcha next to the behaviour it explains. Delete superseded text, git history is the
  archive. Never name a doc by date.
- Long-running program state lives in the owner's program store. Read it with gauge:program_get,
  using the old tracker basename as its id when resuming. Follow docs/programs/README.md. Never commit
  program state under docs/programs/.
- Specs, plans, subagent ledgers and brainstorm output under `docs/superpowers/` and `.superpowers/` are
  local scratch. They are never committed, and no tracked file names a file inside them, whatever a skill
  says. `scripts/check-scratch.sh` enforces this.
- A branch is not done until the docs describe its behaviour and every ruling, reason or gotcha from its
  plan that still applies is in a doc or in the program's decisions in force.
- A merge that reports a modify/delete conflict on a scratch file: copy the file aside, `git rm --cached`
  it, then put the copy back.
