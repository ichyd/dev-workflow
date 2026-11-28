# Dependency concepts

**Goal:** understand the terms used in the language-specific pages.

| Term | Meaning |
| --- | --- |
| Package source (registry) | A server that hosts packages: PyPI (Python), CRAN and Bioconductor (R), NuGet (.NET). |
| Direct dependency | A package your project uses and declares. |
| Transitive dependency | A package that a direct dependency needs. You do not declare it, but it is installed. |
| Version constraint | A rule for acceptable versions, e.g. `>=2.0,<3.0`. |
| Lockfile | A generated file that records the exact version of every direct and transitive dependency. |
| Isolation | Installing packages per project, not globally, so projects do not conflict. |

## Semantic versioning

Most packages use `MAJOR.MINOR.PATCH`, e.g. `2.31.0`:

- **PATCH** — bug fixes; safe to update.
- **MINOR** — new features, backward compatible; usually safe.
- **MAJOR** — breaking changes; read the changelog before updating.

## Why lockfiles matter

A constraint like `>=2.0` installs a different version next month than today. A lockfile makes every install, on every
machine and in CI, use the same versions. Commit lockfiles to the repository.

| Language | Declared in | Locked in |
| --- | --- | --- |
| Python | `pyproject.toml` or `requirements.in` | `requirements.txt` (pinned with `==`) |
| R | `DESCRIPTION` (packages) or code (projects) | `renv.lock` |
| .NET | `*.csproj` (`PackageReference`) | `packages.lock.json` |

## Isolation and dev containers

The dev container isolates system tools. Each language still needs per-project isolation for packages:

- Python: a virtual environment (`.venv/`)
- R: an `renv` project library
- .NET: per-project restore (built in)

## Next

[Python](02-python.md)
