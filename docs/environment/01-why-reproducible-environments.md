# Why reproducible environments

**Goal:** understand why this guide runs development work inside containers instead of directly on your machine.

## The problem

Every machine differs: operating system, installed tools, tool versions, environment variables. Code that works on one
machine fails on another, and the cause is hard to find. This is the "works on my machine" problem.

## The approach

A reproducible environment is defined in files that live in the repository:

- A `Dockerfile` or image name defines the operating system and tools.
- `.devcontainer/devcontainer.json` defines how VS Code builds and connects to that environment.
- Lockfiles (see [Dependency management](../dependencies/README.md)) pin the exact package versions.

Everyone who opens the repository gets the same environment. A new team member is productive after one build instead of
a day of manual setup.

## What runs where

| Location | What runs there |
| --- | --- |
| Host (Windows or Linux) | VS Code, Docker, SSH agent, WSL 2 (Windows only) |
| Dev container | Language runtimes, package managers, build tools, Git commands, tests |

## Next

[Set up WSL 2](02-wsl.md) on Windows, or skip to [Docker basics](03-docker-basics.md) on Linux.
