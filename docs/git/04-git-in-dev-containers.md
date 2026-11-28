# Use Git inside a dev container

**Goal:** run Git commands inside a dev container with the same identity, SSH keys, and signing as on the host.

## How it works

When VS Code starts a dev container, it:

- Copies your host `~/.gitconfig` into the container.
- Forwards your host SSH agent into the container. The private key never enters the container; the container asks the
  host agent to use it.

You do not copy keys into the container.

## Steps

1. On the host, make sure the SSH agent is running and has your key:

   ```bash
   ssh-add -l
   ```

   If it prints `The agent has no identities`, run `ssh-add ~/.ssh/id_ed25519`.

2. Start the agent automatically. Add to `~/.bashrc` on Linux or in WSL:

   ```bash
   if [ -z "$SSH_AUTH_SOCK" ]; then
     eval "$(ssh-agent -s)" > /dev/null
     ssh-add ~/.ssh/id_ed25519 2> /dev/null
   fi
   ```

3. Open the repository in its dev container.

> TODO(verify): which agent VS Code forwards on Windows when the folder is opened from WSL (the WSL agent or the
> Windows OpenSSH Authentication Agent service). Confirm and document the exact setup.

## Verify

In a VS Code terminal inside the container:

```bash
ssh-add -l                 # lists your key
ssh -T git@github.com      # prints "Hi <username>!"
git config user.email      # prints your email
```

## Common mistakes

- **Generating a new SSH key inside the container.** It is lost on rebuild. Use the forwarded agent.
- **Agent not running on the host when VS Code started.** Start the agent, then run **Dev Containers: Rebuild
  Container** or reopen the window.

Reference: <https://code.visualstudio.com/remote/advancedcontainers/sharing-git-credentials>

## Next

[Branching](05-branching.md)
