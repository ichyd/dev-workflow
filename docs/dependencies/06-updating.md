# Update dependencies safely

**Goal:** update packages regularly without breaking the project.

## Why update

Old dependencies collect security vulnerabilities and get harder to update the longer you wait. Small, regular updates
are easier to review than one large update a year.

## Steps

1. Create a branch: `git switch -c chore/update-dependencies`.
2. List outdated packages:

   | Language | Command |
   | --- | --- |
   | Python | `python -m pip list --outdated` |
   | R | `renv::update()` (shows proposed updates, then asks to confirm) |
   | .NET | `dotnet list package --outdated` |

3. Update one package, or one group of related packages, at a time.
4. Read the changelog or release notes for each MAJOR update. Look for "breaking changes" or "migration".
5. Update the lockfile:

   | Language | Command |
   | --- | --- |
   | Python | `python -m pip install --upgrade <pkg>` then `python -m pip freeze > requirements.txt` |
   | R | `renv::update("<pkg>")` then `renv::snapshot()` |
   | .NET | `dotnet add package <pkg> --version <new>` (lockfile updates on restore) |

6. Run the tests and the application.
7. Commit with a message that names the packages and versions, e.g. `build: update requests to 2.32.3`.
8. Open a pull request. Note any MAJOR updates and what changed in the description.

## Security updates

Check for known vulnerabilities:

| Language | Command |
| --- | --- |
| Python | `python -m pip install pip-audit` then `pip-audit` |
| .NET | `dotnet list package --vulnerable --include-transitive` |

On GitHub, enable Dependabot alerts in **Settings > Code security** to get notified automatically.

## Common mistakes

- **Updating everything at once.** When something breaks, you cannot tell which package caused it.
- **Skipping the changelog for MAJOR versions.** Breaking changes surface later, in production.
- **Updating the declared version but not the lockfile.** CI keeps installing the old version.
