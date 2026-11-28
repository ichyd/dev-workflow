# Authenticate to GitHub with SSH

**Goal:** clone and push to GitHub with an SSH key instead of a password.

## Steps

1. Generate a key. Press Enter to accept the default path, and set a passphrase:

   ```bash
   ssh-keygen -t ed25519 -C "you@example.com"
   ```

   This creates `~/.ssh/id_ed25519` (private, never share) and `~/.ssh/id_ed25519.pub` (public).

2. Start the SSH agent and add the key so you enter the passphrase once per session:

   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. Copy the public key:

   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

4. On GitHub, go to **Settings > SSH and GPG keys > New SSH key**. Set **Key type** to **Authentication Key**, paste the
   key, and save.

## Verify

```bash
ssh -T git@github.com
```

The output is `Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.`

## Clone with SSH

Use the SSH URL, which starts with `git@github.com:`:

```bash
git clone git@github.com:<owner>/<repo>.git
```

To switch an existing clone from HTTPS to SSH:

```bash
git remote set-url origin git@github.com:<owner>/<repo>.git
```

## Common mistakes

- **`Permission denied (publickey)`.** The key is not loaded in the agent (`ssh-add -l` lists none), or the public key
  is not on GitHub.
- **Sharing or committing the private key.** Only the `.pub` file goes to GitHub. If the private key leaks, delete it
  from GitHub and generate a new one.
- **Cloning with an HTTPS URL.** Git then asks for a username and password, which GitHub rejects.

## Next

[Use Git inside a dev container](04-git-in-dev-containers.md)
