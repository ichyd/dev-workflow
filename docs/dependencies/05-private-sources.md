# Private and mirrored package sources

**Goal:** install packages from an internal registry or mirror instead of, or in addition to, the public source.

Organizations use private sources to publish internal packages, cache public packages, or block unapproved ones. Your
team provides the URL and the credentials.

## Rules

- Never commit credentials. Pass them through environment variables or a user-level config file outside the repository.
- Commit the source URL in a project-level config file so everyone uses the same source.
- In a dev container, set credentials with environment variables or VS Code's dev container secrets, not in the image.

## Python (`pip`)

Project or user config `pip.conf` (Linux: `~/.config/pip/pip.conf`):

```ini
[global]
index-url = https://pypi.example.com/simple
```

To use a private source in addition to PyPI:

```ini
[global]
extra-index-url = https://pypi.example.com/simple
```

`extra-index-url` lets a public package with the same name as an internal one win ("dependency confusion"). Prefer a
single `index-url` that proxies PyPI when your registry supports it.

Credentials: use environment variables, e.g.

```bash
export PIP_INDEX_URL="https://${PYPI_USER}:${PYPI_TOKEN}@pypi.example.com/simple"
```

## R

Set the repository in the project `.Rprofile` (before the `renv` activation line):

```r
options(repos = c(INTERNAL = "https://cran.example.com", CRAN = "https://cloud.r-project.org"))
```

`renv` records repositories in `renv.lock`, so `renv::restore()` uses the same sources.

## .NET (NuGet)

Add the source to the repository's `nuget.config`, without credentials:

```xml
<packageSources>
  <clear />
  <add key="internal" value="https://nuget.example.com/v3/index.json" />
  <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
</packageSources>
```

Add credentials to your user-level config only:

```bash
dotnet nuget update source internal --username "$NUGET_USER" --password "$NUGET_TOKEN" --store-password-in-clear-text \
  --configfile ~/.nuget/NuGet/NuGet.Config
```

> TODO(verify): confirm the recommended credential approach for the team's registry (e.g. a credential provider or
> `NuGetPackageSourceCredentials_<name>` environment variable).

To control which source serves which package, use package source mapping:
<https://learn.microsoft.com/nuget/consume-packages/package-source-mapping>

## Verify

Install one internal package and confirm it resolves from the private source:

```bash
python -m pip download <internal-package> --no-deps -d /tmp/check -v | grep -i "example.com"
```

## Next

[Update dependencies safely](06-updating.md)
