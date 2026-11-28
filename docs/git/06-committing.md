# Committing

**Goal:** make small, focused commits with clear messages.

## Steps

1. Review what changed:

   ```bash
   git status
   git diff
   ```

2. Stage only the changes for this commit:

   ```bash
   git add path/to/file           # whole file
   git add -p path/to/file        # choose individual hunks
   ```

   VS Code's **Source Control** view can also stage files and individual lines.

3. Review what is staged:

   ```bash
   git diff --staged
   ```

4. Commit:

   ```bash
   git commit
   ```

   Git opens the editor for the message. Use `git commit -m "<message>"` for a one-line message.

## Write the message

Follow the repository's convention. This repository uses Conventional Commits; see
[CONTRIBUTING.md](../../CONTRIBUTING.md).

```text
fix(auth): reject tokens without an expiry claim

Tokens without `exp` were treated as non-expiring.
```

- Subject: imperative mood ("add", not "added"), no period, 80 characters or fewer (100 at most).
- Body: explain why. The diff already shows what. Wrap at 120 characters.

## Keep commits small

One commit = one logical change. A reviewer must be able to read it and understand it in a few minutes. Signs a commit is
too big:

- The message needs "and" to describe it.
- It mixes formatting changes with behavior changes.

## Amend the last commit

To fix the message or add a forgotten file to the most recent commit:

```bash
git add forgotten-file
git commit --amend
```

Amend only commits you have not pushed. Amending a pushed commit requires a force push. See [Pushing](08-pushing.md).

## Never commit

- Secrets: passwords, API tokens, private keys, `.env` files. Add them to `.gitignore`.
- Generated files: build output, virtual environments (`.venv/`), `node_modules/`.

If a secret is committed and pushed, treat it as leaked: revoke it first, then remove it from history.

## Next

[Sign commits with SSH](07-signing-commits.md)
