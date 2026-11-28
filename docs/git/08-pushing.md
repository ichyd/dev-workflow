# Pushing

**Goal:** publish your branch to GitHub.

## First push of a branch

```bash
git push -u origin feat/user-login
```

`-u` sets the upstream, so later pushes are just:

```bash
git push
```

## Rejected push

```text
! [rejected]        feat/user-login -> feat/user-login (fetch first)
```

The remote branch has commits that you do not have, e.g. a teammate pushed or you edited on GitHub. Bring them in, then
push again:

```bash
git pull
git push
```

If `git pull` fails because the branches diverged (with `pull.ff only` set), choose one:

```bash
git pull --rebase    # replay your commits on top
git pull --no-ff     # create a merge commit
```

## Force pushing

A force push replaces the remote branch with your local one. Commits on the remote that you do not have are lost.

Rules:

- Never force-push `main` or any branch other people work on.
- On your own branch, force-push only after a rebase or amend, and use the safe form:

  ```bash
  git push --force-with-lease
  ```

  `--force-with-lease` refuses to push if the remote has commits you have not seen.

## Verify

```bash
git status
```

The output says `Your branch is up to date with 'origin/<branch>'`.

## Next

[Open a pull request](09-pull-requests.md)
