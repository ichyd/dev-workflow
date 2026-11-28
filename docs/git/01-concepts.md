# Git concepts

**Goal:** understand the parts of Git that the rest of this section uses.

| Term | Meaning |
| --- | --- |
| Repository | A project folder plus its full history, stored in `.git/`. |
| Working tree | The files you see and edit. |
| Staging area (index) | The set of changes that the next commit will include. You add changes with `git add`. |
| Commit | A saved snapshot of the staged changes, with an author, a message, and a parent commit. Identified by a SHA, e.g. `8f320ce`. |
| Branch | A movable name that points to a commit. New commits on a branch move the name forward. |
| `HEAD` | The commit you have checked out, usually the tip of the current branch. |
| Remote | Another copy of the repository, usually on GitHub. The default name is `origin`. |
| Upstream | The remote branch that a local branch tracks, e.g. `origin/feature/login`. |

## How a change moves

```text
working tree --git add--> staging area --git commit--> local branch --git push--> remote branch
```

`git fetch` and `git pull` move changes the other way, from the remote to your local repository.

## Check where you are

```bash
git status
```

Run it often. It shows the current branch, staged changes, unstaged changes, and untracked files.

## Next

[First-time setup](02-first-time-setup.md)
