# .NET dependencies

**Goal:** add NuGet packages to a .NET project and lock their versions.

## Package source

Packages come from NuGet: <https://www.nuget.org>

## Add a package

From the folder that contains the `.csproj` file:

```bash
dotnet add package Newtonsoft.Json
```

This adds a `PackageReference` to the project file:

```xml
<ItemGroup>
  <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
</ItemGroup>
```

Specify a version with `--version 13.0.3`.

## Restore packages

```bash
dotnet restore
```

`dotnet build`, `dotnet test`, and `dotnet run` restore automatically.

## Lock versions

Enable a lockfile in the `.csproj` (or in `Directory.Build.props` for all projects):

```xml
<PropertyGroup>
  <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
</PropertyGroup>
```

The next restore creates `packages.lock.json`. Commit it.

In CI, fail the build if the lockfile is out of date:

```bash
dotnet restore --locked-mode
```

## Manage versions centrally

For a solution with many projects, set versions once in `Directory.Packages.props` at the repository root:

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>
</Project>
```

Project files then omit `Version`: `<PackageReference Include="Newtonsoft.Json" />`.

## Configure package sources

`nuget.config` at the repository root lists the sources:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

`<clear />` removes sources inherited from machine-level configuration, so every machine uses the same list.

## Remove a package

```bash
dotnet remove package Newtonsoft.Json
```

## Verify

```bash
dotnet list package                 # direct dependencies
dotnet list package --include-transitive
dotnet list package --vulnerable    # known vulnerabilities
```

## Common mistakes

- **Editing `packages.lock.json` by hand.** Change the `.csproj` and restore instead.
- **Restore uses an unexpected source.** Add `<clear />` to `nuget.config`.

## Next

[Private and mirrored package sources](05-private-sources.md)
