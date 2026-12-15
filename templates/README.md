# WPFDevelopers project template

This .NET CLI template creates a minimal WPF window targeting .NET 10 by default, with .NET 11 also available through `--framework`. The generated project references the latest `0.x` version of `WPFDevelopers`, including prerelease versions.

The version range is limited to `0.x` because an unrestricted floating version currently resolves to an incompatible `10.0.0` package. Update the range when the project's package version moves to a new major version.

The template is included in the main `WPFDevelopers` NuGet package and is also available as a standalone `WPFDevelopers.Templates` package.

Install the template from the main package:

```powershell
dotnet new install WPFDevelopers
dotnet new wpfdevelopers -n MyWpfApp
```

To target .NET 11, pass `--framework net11.0-windows`:

```powershell
dotnet new wpfdevelopers -n MyWpfApp --framework net11.0-windows
```

Build and install the standalone template package locally:

```powershell
dotnet pack .\templates\WPFDevelopers.Templates\WPFDevelopers.Templates.csproj -o .\artifacts
dotnet new install .\artifacts\WPFDevelopers.Templates.0.1.0.nupkg
dotnet new wpfdevelopers -n MyWpfApp
```

To uninstall the template, use the package it was installed from:

```powershell
dotnet new uninstall WPFDevelopers
```

For the standalone package:

```powershell
dotnet new uninstall WPFDevelopers.Templates
```
