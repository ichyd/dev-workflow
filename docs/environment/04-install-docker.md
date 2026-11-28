# Install Docker

**Goal:** install Docker so VS Code can build and run dev containers.

## Linux: Docker Engine

1. Install Docker Engine for your distribution by following the official guide:
   <https://docs.docker.com/engine/install/>
2. Allow your user to run Docker without `sudo`:

   ```bash
   sudo usermod -aG docker "$USER"
   ```

3. Log out and back in.

## Windows: choose one option

Both options use WSL 2. Complete [Set up WSL 2](02-wsl.md) first.

| | Option A: Docker Desktop | Option B: Docker Engine inside WSL |
| --- | --- | --- |
| Install effort | Installer with a GUI | Same steps as Linux, run inside WSL |
| License | Free for personal use, education, and small businesses. Larger organizations need a paid subscription. Check the current [Docker subscription terms](https://www.docker.com/pricing/). | Free (open source) |
| GUI | Yes | No |
| Starts automatically | Yes | Requires configuration (see below) |

Ask your team which option it uses before installing.

### Option A: Docker Desktop

1. Download and install Docker Desktop: <https://docs.docker.com/desktop/setup/install/windows-install/>
2. In **Settings > General**, enable **Use the WSL 2 based engine**.
3. In **Settings > Resources > WSL integration**, enable integration for your distribution (e.g. Ubuntu).

### Option B: Docker Engine inside WSL

1. Open your WSL distribution.
2. Follow the Linux steps above.
3. Enable `systemd` so Docker starts with WSL. Add to `/etc/wsl.conf`:

   ```ini
   [boot]
   systemd=true
   ```

4. In PowerShell, run `wsl --shutdown`, then reopen the distribution.

Do not install both options on the same machine. They conflict over the `docker` command and socket.

## Verify

In a Linux or WSL terminal:

```bash
docker run --rm hello-world
```

The output includes `Hello from Docker!`.

## Common mistakes

- **`permission denied` on `/var/run/docker.sock`.** Your user is not in the `docker` group, or you did not log out
  after adding it.
- **`docker: command not found` in WSL with Docker Desktop.** WSL integration is off for your distribution.
- **`Cannot connect to the Docker daemon`.** Docker is not running. Start Docker Desktop, or run
  `sudo systemctl start docker`.

## Next

[Set up VS Code](05-vscode-setup.md)
