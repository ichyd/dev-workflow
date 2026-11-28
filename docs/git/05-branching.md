# Branching

**Goal:** do each piece of work on its own branch and keep it current with `main`.

## Why branch

`main` holds reviewed, working code. Work on a separate branch so unfinished changes do not affect anyone else, and so
each change can be reviewed on its own in a pull request.

## Naming

Use `<type>/<short-description>` in lowercase kebab-case. Types match the commit types in `CONTRIBUTING.md`:

```text
feat/user-login
fix/null-date-parsing
docs/setup-guide
```

Include an issue number when one exists: `fix/123-null-date-parsing`.

## Create a branch

Start from an up-to-date `main`:

```bash
git switch main
git pull
git switch -c feat/user-login
```

## Switch branches

```bash
git switch <branch>
```

Commit or stash your changes first. `git status` must show a clean working tree.

## Keep a branch current

When `main` moves ahead, bring its changes into your branch. Choose one method, and follow your team's convention.

| Method | Commands | Result |
| --- | --- | --- |
| Merge | `git fetch origin` then `git merge origin/main` | Adds a merge commit. Safe on shared branches. |
| Rebase | `git fetch origin` then `git rebase origin/main` | Replays your commits on top of `main`. Linear history. Requires a force push if the branch was already pushed. |

Rule: rebase only branches that nobody else has pulled. When unsure, merge.

## Resolve conflicts

1. Git lists the conflicted files and stops.
2. Open each file in VS Code. Choose **Accept Current**, **Accept Incoming**, or edit the result by hand.
3. Stage each resolved file: `git add <file>`.
4. Continue: `git merge --continue` or `git rebase --continue`.
5. To give up and return to the previous state: `git merge --abort` or `git rebase --abort`.

## Delete a branch after merge

```bash
git switch main
git pull
git branch -d feat/user-login
```

## Next

[Committing](06-committing.md)
