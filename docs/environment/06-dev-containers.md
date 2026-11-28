# Use dev containers

**Goal:** open a repository inside a dev container and rebuild it after changes.

## What `devcontainer.json` does

A dev container is a Docker container that VS Code connects to. `.devcontainer/devcontainer.json` tells VS Code which
image to use, which tools and extensions to install, and which commands to run after creation.

Minimal example:

```jsonc
{
  "name": "python",
  "image": "mcr.microsoft.com/devcontainers/python:3.12",
  "postCreateCommand": "pip install -r requirements.txt",
  "customizations": {
    "vscode": {
      "extensions": ["ms-python.python"]
    }
  }
}
```

| Key | Purpose |
| --- | --- |
| `image` | Prebuilt image to start from |
| `build.dockerfile` | Use a `Dockerfile` instead of `image` |
| `features` | Add tools (e.g. Node, the GitHub CLI) without writing a `Dockerfile` |
| `postCreateCommand` | Command that runs once after the container is created |
| `forwardPorts` | Ports to forward to the host |
| `customizations.vscode.extensions` | VS Code extensions installed inside the container |

Reference: <https://containers.dev/implementors/json_reference/>

## Open a repository in a dev container

1. Clone the repository (inside WSL on Windows).
2. Open the folder in VS Code.
3. When VS Code shows **Reopen in Container**, select it. Or open the Command Palette (`Ctrl+Shift+P`) and run
   **Dev Containers: Reopen in Container**.
4. Wait for the build. The first build takes several minutes; later opens reuse the cached image.

## Verify

- The bottom-left corner shows `Dev Container: <name>`.
- A new terminal in VS Code runs inside the container. `cat /etc/os-release` shows the container's operating system.

## Rebuild after changes

After editing `devcontainer.json` or the `Dockerfile`, run **Dev Containers: Rebuild Container** from the Command
Palette. Use **Rebuild Without Cache** when a rebuild keeps old behavior.

## What persists

- The repository folder is mounted from the host. Changes to files in it persist.
- Anything else inside the container (e.g. packages installed by hand) is lost on rebuild. Add it to the configuration
  instead. See [Add tools and extensions](07-customize-dev-container.md).

## Next

[Add tools and extensions to a dev container](07-customize-dev-container.md)
