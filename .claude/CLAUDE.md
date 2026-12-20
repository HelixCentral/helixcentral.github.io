# Instructions — helixcentral.github.io

This repo is **helixcentral.github.io** (formerly helix-pages): the Helix promotion site in `docs/` (static HTML, meant for GitHub Pages at https://helixcentral.github.io/) plus an Obsidian "second brain" vault: Markdown notes, templates, index
notes and Obsidian configuration. There is no application code, no build and no test suite. The
root `README.md` explains how the vault is meant to be used. Read it before the first edit.

The laws are in `rules/RULES.md`, which Claude Code loads together with this file. Read it before the
first edit, commit, or push. Where this file and `RULES.md` disagree, `RULES.md` wins. Commit messages
follow the Conventional Commits section of `RULES.md`.

**Enforcement comes first.** @enforcements/ENFORCEMENT.md is loaded with this file. On a fresh
clone, and whenever that file gains a new enforcement, run its setup steps immediately, before any
other work. A rule says what is allowed or forbidden; an enforcement watches for it and penalises a
violation.

Report language, timezone and the decisions that belong to the owner are in `MACHINE.md`.

Notes, templates, docs, comments and commit messages are written in English. The chat report to the
owner is written in Vietnamese.

## Vault layout

- `secondBrain/` holds the notes:
  - `Indexes/` — index notes. An index replaces a tag: a note joins an index by listing it under the
    `Indexes:` frontmatter property, and the index shows its members with a Dataview table.
    `home.md` is the root index.
  - `Templates/` — Templater templates (`<% tp.* %>` syntax). A series of notes gets its own template.
  - No task board. This repo's tasks are cards on the board in the `helix-doc-private` repo (the
    owner's decision, 2026-12-20). Do not add a board here.
  - `Global Hotkeys.md` — the hotkey guide for the vault.
- Each topic gets its own folder; a series gets a template in `Templates/` (see `README.md`).
- `.obsidian/` (repo root) and `secondBrain/.obsidian/` are two separate Obsidian configs with
  different plugin sets. Which one is the canonical vault is an open question for the owner: do not
  merge, move or delete either of them without asking.

## Working on notes

- Keep the frontmatter shape the templates produce: `Creation_date`, `Modification_date`,
  `Indexes`. Every new note links to at least one index through `Indexes:`.
- Link with wikilinks (`[[note]]`). When you rename or move a note, update every link to it.
- Do not edit a plugin's `main.js`, `styles.css` or `manifest.json`: they are vendored third-party
  code. Plugin settings (`data.json`) and vault settings (`*.json` in `.obsidian/`) change only when
  the task asks for it.
- `workspace.json`, `workspaces.json` and `graph.json` are per-machine UI state. Do not commit them.
- When a hotkey changes in `hotkeys.json`, update `Global Hotkeys.md` in the same commit, and the
  other way round.

## Branches

- `main` is the published line. `dev` is the working line.
- Work lands on `dev`, either as a commit there or as a short-lived branch merged into it.
- Merge into `dev` locally before every push, then push `dev`. A short-lived branch is pushed on
  its own only if it is named `<type>/<description>` (see `RULES.md`).
- `dev` reaches `main` through a pull request. Opening, merging, or retargeting that pull request is
  the owner's decision.
- The exact rules are in `RULES.md`.

## Done means demonstrated

A task is finished when its result is **demonstrated**, not when the file exists.

- Before calling a change done, run the checks below and quote their output, not a summary of it.
  If one cannot run here, say which one and why.
- If something can only be confirmed inside the Obsidian app (a Dataview table renders, a hotkey
  works, a plugin loads), say so plainly: the owner has to open the vault to confirm it. Never
  present that as done.

Checks for a change to notes or config:

1. Every wikilink in a changed note resolves to an existing file in the vault.
2. Every changed note's frontmatter parses as YAML.
3. Every changed `.json` file parses (`python3 -m json.tool <file>`).
4. `git status` shows no `workspace.json`, `workspaces.json`, `graph.json` or `.DS_Store` staged.

## Delegation

- Give each subagent a **self-contained brief**: it cannot see the session. Name the files it owns
  and the files it must not touch, and tell it to **report a failure verbatim rather than work
  around it**.
- **Verify what a subagent hands over.** Re-run the checks yourself and read the files, not the
  agent's summary. An admitted gap costs nothing; a false claim costs the vault.

## Security and data rules

Names, secrets, who may commit, which comments stay, and the commit message format are in
`RULES.md`. Do not restate a weaker copy here.

- On a login page, a verification screen, a credential prompt, or a genuinely ambiguous requirement:
  **type nothing**, stop, and tell the owner. Never improvise around a security check and never guess
  a requirement.
- Publishing the vault (Obsidian Publish, a public repo, a website) is the owner's decision.

## End of a session

End with a short report to the owner: what is done (with the evidence), what is unfinished
(including uncommitted or unpushed work and anything only the Obsidian app can confirm), and what is
worth doing next and **why that rather than something else**. Suggestions are proposals for the
owner, never work started alone.
