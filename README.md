# dev-workflow

Practical guides for the core developer workflow: setting up a development environment, using Git and GitHub, and
managing dependencies. The guides are written for contributors with limited experience and apply to any codebase.

## Assumptions

- **Platforms:** Linux and Windows. Windows requires WSL 2.
- **Development environment:** most work happens inside a dev container, opened with VS Code.
- **Git host:** GitHub, with SSH for authentication and commit signing.

Each page states its goal, then gives steps with exact commands, how to verify each step, and common mistakes.

## Sections

Read the sections in order. Each later section assumes a working dev container.

| Section | Covers |
| --- | --- |
| [Environment setup](docs/environment/README.md) | WSL 2, Docker, VS Code, dev containers, troubleshooting |
| [Git](docs/git/README.md) | Setup, SSH authentication, branching, committing, signing, pushing, pull requests, recovery |
| [Dependency management](docs/dependencies/README.md) | Python (`venv` + `pip`), R (`renv`), .NET (NuGet), private sources, updates |

## Repository layout

| Path | Contents |
| --- | --- |
| `docs/` | The guides, one folder per section |
| `.claude/skills/` | Claude Code skills for interviewing authors and writing workflow docs |
| `CONTRIBUTING.md` | Commit message convention |

## Contributing

Follow the commit convention in [CONTRIBUTING.md](CONTRIBUTING.md). To plan a new guide with Claude Code, use the
`doc-interview` skill.
