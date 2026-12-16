# WPFDevelopers project template

This .NET CLI template creates a minimal WPF window targeting .NET 10 by default, with .NET 11 also available through `--framework`. The generated project references the latest `0.x` version of `WPFDevelopers`, including prerelease versions.

The version range is limited to `0.x` because an unrestricted floating version currently resolves to an incompatible `10.0.0` package. Update the range when the project's package version moves to a new major version.

The template is included in the main `WPFDevelopers` NuGet package.

Install or update the template from NuGet, including the latest prerelease:

```powershell
dotnet new install WPFDevelopers --prerelease
dotnet new wpfdevelopers -n MyWpfApp
```

This command requires the .NET 11 SDK for the `--prerelease` option. Run it again to update an existing template installation to the latest package.

To target .NET 11, pass `--framework net11.0-windows`:

```powershell
dotnet new wpfdevelopers -n MyWpfApp --framework net11.0-windows
```

To uninstall the template, use the package it was installed from:

```powershell
dotnet new uninstall WPFDevelopers
```
