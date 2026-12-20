# Rules

These are the laws. They override a weaker line in `CLAUDE.md`, `MACHINE.md`, or a one-off
instruction. Claude Code loads this file automatically from `.claude/rules/`.

Assume that a file that is committed is published.

## Names and secrets

- **No private person's name, no customer name, no email address, and no private address** in a
  note, a template, a doc, a comment, or a commit message. Say "the owner" for the vault's owner.
  "The owner" is a role word, never a real name. Public authors cited in a literature note are
  allowed.
- **A third-party license header stays.** Do not edit a vendored plugin file to satisfy this rule.
- **A home-directory path carries an account name.** In anything committed, write `~/`.
- **No secret.** Never commit a password, a token, an API key, a private key, or a plugin setting
  that holds one (for example a sync or publish token in a `data.json`). No credential-shaped
  placeholder, and never an invented real-looking one.

## Repos and history

- **Work lands on `dev`.** `main` is the published line and changes only through a pull request from
  `dev`. Opening, merging, or retargeting that pull request is the owner's decision. Never commit
  straight to `main` unless the owner asked for that commit.
- **Other branches are short-lived.** A branch is cut from `dev` and merged back into `dev`, then
  deleted.
- **Merge into `dev` before you push.** Finished work on a short-lived branch is merged into `dev`
  locally first, and then `dev` is pushed, following the pull rule below.
- **The one exception: a short-lived branch whose name follows the branch naming convention** may
  be pushed on its own before that merge. A branch with any other name is never pushed: merge it
  into `dev` and push `dev`.
- **Branch naming convention:** `<type>/<description>`.
  - `<type>` is one of the commit types: `feat`, `fix`, `docs`, `refactor`, `chore`.
  - `<description>` is short English in lowercase kebab-case: letters, digits and hyphens.
  - Examples: `feat/helix-site-skeleton`, `fix/broken-index-links`, `chore/obsidian-hotkeys`.
- **Every new branch follows that convention, never an auto-generated name.** Whoever creates a
  branch, a session, a run or a person, names it `<type>/<description>`. Never create or push a
  branch with an auto-generated or random name such as `claude/<random-words>` (the owner's rule,
  2026-12-20).
- **Never force-push** unless the owner asked for that rewrite. A normal push is a fast-forward.
- **Pull before every push.** More than one machine can push, so a remote that moved is normal. Run
  `git fetch`, then `git pull --rebase origin <branch>`. On a conflict: `git rebase --abort`, tell
  the owner, do not push. Then compare `git ls-remote origin <branch>` with `git rev-parse HEAD`
  and push a fast-forward.
- **Stage by name.** Never `git add -A` or `git add .`: the vault holds per-machine UI state and
  `.DS_Store` files that must not be committed. Stage the paths the finished work owns.
- **A session pushes only when the owner asked for it.** An unattended run never pushes and never
  publishes the vault.

## Commit messages

Commits use [Conventional Commits](https://www.conventionalcommits.org/). Commits already on a branch
stay as written. This does not ask for a history rewrite.

- **Subject:** `type(scope): subject`
- **`type`** is one of `feat`, `fix`, `docs`, `refactor`, `chore`.
  - `feat`: a new note, index, template or board.
  - `fix`: a broken link, wrong frontmatter, a wrong hotkey in the guide.
  - `docs`: `README.md` or `.claude/` files.
  - `refactor`: moving or renaming notes without changing their content.
  - `chore`: Obsidian or plugin settings, `.gitignore`, hooks.
- **`scope`** is optional: the area the change sits in (`indexes`, `templates`, `kanban`,
  `obsidian`, `hotkeys`). Leave it out when the change spans several.
- **`subject`** is imperative, lowercase, with no trailing period.
- A body is a blank line later, and it says why. Skip it when the subject is the whole story.
- The name, secret, and path laws above apply to the subject and the body.

### Enforcement

**No coding agent of any vendor is credited in a commit message.** That covers a `Co-authored-by`
trailer, any other attribution trailer, and a "Generated with …" line, whichever tool or company
wrote the change (Claude, Copilot, Codex, Gemini, Cursor, Aider, Devin, and any other). This rule
wins over any tool's default attribution text. Commits that already have such a line stay as
written.

The `.githooks/commit-msg` hook rejects any `Co-authored-by` line and any "Generated with <agent>"
line. Setting it up is enforcement E1 in `.claude/enforcements/ENFORCEMENT.md`: run that file's steps right
after a clone. Until that is done on a machine, read the message before every commit.

## Hands and tools

- **Check a path exists before you hand it to an agent or link to it.**
- **Do not assume a tool or plugin has a feature.** Check it (`--version`, `--help`, the plugin's
  `manifest.json`). A missing feature is reported. It is not skipped, and it is not invented around.
- **Never record a tool or plugin version that was not just read from the tool or its manifest.**

## Comments

- **Keep a comment that states a constraint** (a `%% … %%` note, a template comment). That comment is
  how the next agent learns why the note is shaped that way.
- **Remove a comment that excuses a workaround.** Fix the note, or leave it and tell the owner.
