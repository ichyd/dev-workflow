# Set up VS Code

**Goal:** install VS Code and the extensions needed to work in WSL and dev containers.

## Steps

1. Install VS Code on the host (Windows or Linux): <https://code.visualstudio.com/download>
   - On Windows, install the Windows version, not a version inside WSL.
2. Install the **Dev Containers** extension (`ms-vscode-remote.remote-containers`).
3. Windows only: install the **WSL** extension (`ms-vscode-remote.remote-wsl`).

From a terminal, the same extensions install with:

```bash
code --install-extension ms-vscode-remote.remote-containers
code --install-extension ms-vscode-remote.remote-wsl   # Windows only
```

## Open a WSL folder (Windows)

1. Open your WSL distribution.
2. Go to the repository and open it:

   ```bash
   cd ~/src/my-repo
   code .
   ```

3. The bottom-left corner of VS Code shows `WSL: Ubuntu`.

## Verify

- **Extensions** view lists Dev Containers (and WSL on Windows) as installed.
- On Windows, `code .` from WSL opens a VS Code window connected to WSL.

## Next

[Use dev containers](06-dev-containers.md)
