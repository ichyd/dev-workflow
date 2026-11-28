# Sign commits with SSH

**Goal:** sign every commit with your SSH key so GitHub shows it as **Verified**.

## Why sign

Anyone can set `user.name` and `user.email` to any value. A signature proves the commit came from someone who holds your
key. Repositories can require signed commits on protected branches.

## Prerequisites

- An SSH key loaded in your agent. See [Authenticate to GitHub with SSH](03-ssh-authentication.md).
- `user.email` matches a verified email on your GitHub account.

## Steps

1. Tell Git to sign with SSH:

   ```bash
   git config --global gpg.format ssh
   ```

2. Set the signing key to the public key's contents. Using the contents (prefix `key::`) instead of a file path means
   signing also works inside dev containers, where the key file does not exist:

   ```bash
   git config --global user.signingkey "key::$(cat ~/.ssh/id_ed25519.pub)"
   ```

3. Sign all commits and tags by default:

   ```bash
   git config --global commit.gpgsign true
   git config --global tag.gpgsign true
   ```

4. On GitHub, go to **Settings > SSH and GPG keys > New SSH key**. Set **Key type** to **Signing Key**, paste the same
   public key, and save. A key used for both authentication and signing must be added twice, once per type.

## Verify locally

Create an allowed-signers file so Git can check signatures:

```bash
echo "$(git config user.email) $(cat ~/.ssh/id_ed25519.pub)" > ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Then:

```bash
git commit --allow-empty -m "test: check signing"
git log --show-signature -1
```

The output contains `Good "git" signature for you@example.com`. Remove the test commit with `git reset --soft HEAD~1`.

## Verify on GitHub

Push a signed commit. On GitHub, the commit shows a **Verified** badge.

## Common mistakes

- **Badge shows Unverified.** The key was added only as an Authentication Key, or the commit email is not verified on
  GitHub.
- **`error: Couldn't load public key`.** `user.signingkey` points to a file path that does not exist in the dev
  container. Use the `key::` form.
- **`No private key found` inside the container.** The host agent is not forwarded. See
  [Use Git inside a dev container](04-git-in-dev-containers.md).

Reference: <https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification>

## Next

[Pushing](08-pushing.md)
