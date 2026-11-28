# Recover from mistakes

**Goal:** undo common mistakes without losing work.

Run `git status` before and after each fix.

| Mistake | Fix | Notes |
| --- | --- | --- |
| Staged a file by accident | `git restore --staged <file>` | Keeps your edits. |
| Want to discard edits to a file | `git restore <file>` | Edits are lost permanently. |
| Wrong message on the last commit | `git commit --amend` | Only if not pushed. |
| Forgot a file in the last commit | `git add <file>` then `git commit --amend --no-edit` | Only if not pushed. |
| Undo the last commit, keep changes | `git reset --soft HEAD~1` | Changes stay staged. Only if not pushed. |
| Undo a pushed commit | `git revert <sha>` | Creates a new commit that reverses it. Safe on shared branches. |
| Committed on `main` instead of a branch | `git switch -c <new-branch>` then `git switch main` then `git reset --hard origin/main` | Moves the commits to the new branch. |
| Need to switch branches with unfinished work | `git stash` then later `git stash pop` | `git stash list` shows saved work. |
| Lost a commit after reset or rebase | `git reflog`, find the SHA, then `git switch -c recovered <sha>` | Reflog keeps about 90 days of history. |

## `git reflog`

`git reflog` lists every position `HEAD` has had, including commits no longer on any branch:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
e4f5g6h HEAD@{1}: commit: feat: add login form
```

Recover `e4f5g6h` with:

```bash
git switch -c recovered e4f5g6h
```

## Commands to use with care

- `git reset --hard` discards uncommitted changes permanently.
- `git push --force` overwrites remote history. Use `--force-with-lease`, and never on shared branches.
- `git clean -fd` deletes untracked files permanently. Run `git clean -nd` first to preview.

## When to ask for help

Stop and ask a teammate before force-pushing, rewriting history on a shared branch, or when a command's output is
unclear. Uncommitted work and unpushed commits cannot be recovered by anyone else.
