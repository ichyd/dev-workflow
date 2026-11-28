# Add tools and extensions to a dev container

**Goal:** add a tool or VS Code extension so every team member gets it on the next rebuild.

## Rule

Never install tools by hand inside a running dev container and leave it there. The next rebuild removes them, and
teammates never get them. Change the configuration and rebuild.

## Option 1: dev container features

Features install common tools with one line. Browse them at <https://containers.dev/features>.

```jsonc
{
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/python:1": { "version": "3.12" },
    "ghcr.io/devcontainers/features/github-cli:1": {}
  }
}
```

## Option 2: a Dockerfile

Use a `Dockerfile` for system packages that no feature provides.

`.devcontainer/Dockerfile`:

```dockerfile
FROM mcr.microsoft.com/devcontainers/base:ubuntu
RUN apt-get update \
    && apt-get install -y --no-install-recommends libpq-dev \
    && rm -rf /var/lib/apt/lists/*
```

`.devcontainer/devcontainer.json`:

```jsonc
{
  "build": { "dockerfile": "Dockerfile" }
}
```

## Option 3: VS Code extensions

Add the extension ID to `customizations.vscode.extensions`. Find the ID on the extension's page in VS Code (gear icon >
**Copy Extension ID**).

```jsonc
{
  "customizations": {
    "vscode": {
      "extensions": ["ms-python.python", "editorconfig.editorconfig"]
    }
  }
}
```

## Steps

1. Edit `.devcontainer/devcontainer.json` (and the `Dockerfile` if used).
2. Run **Dev Containers: Rebuild Container**.
3. Verify the tool is available, e.g. `gh --version`.
4. Commit the configuration change so teammates get it.

## Next

[Troubleshooting](08-troubleshooting.md)
