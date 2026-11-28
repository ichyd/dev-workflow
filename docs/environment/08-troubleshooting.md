# Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Builds and file operations are very slow on Windows | Repository is under `/mnt/c/...` | Clone into the WSL file system (`~/src`). See [WSL](02-wsl.md). |
| Every rebuild reinstalls everything | Docker layer cache invalidated early | In the `Dockerfile`, copy dependency files and install packages before copying source code. |
| `permission denied` on files created in the container | Container user differs from host user | Use the image's non-root user (`"remoteUser": "vscode"`) or set `"updateRemoteUserUID": true`. |
| `port is already allocated` | Another process uses the host port | Stop the other process, or change the host side of the port mapping. |
| `no space left on device` | Old images and containers fill the disk | Run `docker system df`, then `docker system prune`. Add `-a` to remove all unused images. |
| WSL uses too much memory | WSL 2 default limits are high | Create `%UserProfile%\.wslconfig` with `[wsl2]` and `memory=8GB`, then run `wsl --shutdown`. |
| Dev container fails to start | Error in `devcontainer.json` or the `Dockerfile` | Select **Show Log** in the VS Code notification and read the first error. Fix it and rebuild. |
| `Cannot connect to the Docker daemon` | Docker is not running | Start Docker Desktop, or run `sudo systemctl start docker`. |

## Getting help

When asking for help, include:

- Your platform (Linux, or Windows with Docker Desktop or Docker Engine in WSL)
- The command or action you ran
- The full error text from the dev container log
