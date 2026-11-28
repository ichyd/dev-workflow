# Docker basics

**Goal:** understand the Docker concepts that dev containers use.

## Concepts

| Term | Meaning |
| --- | --- |
| Image | A read-only template with an operating system and tools. Built from a `Dockerfile` or pulled from a registry. |
| Container | A running instance of an image. Changes inside it are lost when it is removed, unless stored in a volume. |
| Registry | A server that stores images, e.g. Docker Hub (`docker.io`) or GitHub Container Registry (`ghcr.io`). |
| Volume | Storage that outlives a container. |
| Port mapping | Makes a port inside the container reachable from the host. |

## Run a container

```bash
docker run --rm -it ubuntu:24.04 bash
```

- `--rm` removes the container when it exits.
- `-it` gives you an interactive terminal.
- `ubuntu:24.04` is the image name and tag.

Type `exit` to leave.

## Build an image

Create a `Dockerfile`:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

Build and run it:

```bash
docker build -t my-app .
docker run --rm my-app
```

Each instruction creates a layer. Docker caches layers, so put steps that change rarely (installing dependencies) before
steps that change often (copying source code).

## Volumes and ports

```bash
docker run --rm -it -v "$PWD":/app -p 8000:8000 my-app bash
```

- `-v "$PWD":/app` mounts the current folder into the container at `/app`.
- `-p 8000:8000` maps host port 8000 to container port 8000.

## Useful commands

| Command | Purpose |
| --- | --- |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers, including stopped ones |
| `docker images` | List local images |
| `docker logs <container>` | Show a container's output |
| `docker system df` | Show disk usage |
| `docker system prune` | Remove stopped containers, unused networks, and dangling images |

## Next

[Install Docker](04-install-docker.md)
