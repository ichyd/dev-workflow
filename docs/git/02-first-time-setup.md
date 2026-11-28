# First-time setup

**Goal:** configure Git once per machine so commits carry your identity and files keep consistent line endings.

Run these commands on Linux, or inside WSL on Windows. Dev containers copy this configuration from the host
automatically.

## Prerequisites

- Git installed: `git --version` prints a version. If not, run `sudo apt install git` (Ubuntu/WSL).

## Steps

1. Set your name and email. Use the email address on your GitHub account, or your GitHub no-reply address from
   <https://github.com/settings/emails>.

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

2. Name the default branch `main`:

   ```bash
   git config --global init.defaultBranch main
   ```

3. Set line-ending handling. Code lives in the Linux file system (including WSL), so keep LF endings:

   ```bash
   git config --global core.autocrlf input
   ```

4. Use VS Code as the editor for commit messages:

   ```bash
   git config --global core.editor "code --wait"
   ```

5. Make `git pull` fail instead of creating surprise merge commits:

   ```bash
   git config --global pull.ff only
   ```

## Line endings in repositories

Add a `.gitattributes` file at the repository root so line endings do not depend on each person's settings:

```text
* text=auto eol=lf
*.ps1 text eol=crlf
*.png binary
```

## Verify

```bash
git config --global --list
```

The output contains `user.name`, `user.email`, `init.defaultbranch=main`, and `core.autocrlf=input`.

## Common mistakes

- **Running `git config` in Windows PowerShell instead of WSL.** Windows Git and WSL Git have separate configuration.
  Configure the one you use, which is WSL.
- **Using an email not linked to GitHub.** Commits do not link to your profile and signing verification fails.

## Next

[Authenticate to GitHub with SSH](03-ssh-authentication.md)
