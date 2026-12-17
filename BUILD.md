# Building and validating HyperV

## Requirements and targets

Use a .NET SDK with `net11.0` targeting support for the current source tree and its `HyperV.slnx` solution. Windows is required to exercise the WMI client; use Windows for reference build and runtime validation. For the .NET Framework target, make compatible reference assemblies available to the build. NuGet restore must be able to resolve System.Management and its dependencies, plus System.ValueTuple 4.5.0 for `net45`.

The single [hvcmd project](hvcmd/hvcmd.csproj) declares these targets:

| Target | Intended artifact |
| --- | --- |
| net45 | .NET Framework executable/API |
| net11.0, net10.0 | Modern .NET executable/API |
| netstandard2.0, netstandard2.1 | Library compatibility targets, not standalone CLI runtime targets |

The project chooses System.Management 5.* for targets not compatible with netstandard2.0 and a floating version (*) for compatible targets. Inspect resolved versions when diagnosing restore or platform issues. The project excludes Management/Unused from compilation, embedded resources and None items. Do not add these sources back to make a build succeed.

## Commands

From the repository root:

```sh
dotnet --info
dotnet restore hvcmd/hvcmd.csproj
dotnet build hvcmd/hvcmd.csproj -c Debug -f net10.0
dotnet build HyperV.slnx -c Debug
```

The single-target build gives a fast initial check; the solution build covers all declared targets. Restore may still resolve multiple targets. Record any target that could not be built rather than changing the project's compatibility matrix to work around missing reference assemblies.

Shared settings in [Directory.Build.props](Directory.Build.props) direct outputs to Debug/<framework>/ or Release/<framework>/ relative to the repository root, use the latest C# language version, generate XML documentation and disable analyzer execution during normal builds. Existing warning suppressions include 1591 and 0618. Do not expand suppressions to hide new warnings. Package ID is LTRData.HyperV; package metadata declares the MIT license using `PackageLicenseExpression` (see [LICENSE](LICENSE)). Release builds enable package generation with symbols in snupkg format. To exercise package creation locally without publishing:

```powershell
dotnet build hvcmd/hvcmd.csproj -c Release -p:LocalNuGetPath="$PWD\artifacts\nuget"
```

Inspect the generated package's target-specific contents and dependencies when changing project configuration or public APIs. Do not publish packages or change versions as part of routine validation.

## Runtime validation

There is no checked-in automated test project or build/test CI workflow at the reviewed revision. The [documentation-maintenance workflow](.github/workflows/docs-maintenance.md) audits documentation without running builds or tests. A successful build does not verify WMI access or management behavior.

Start with CLI help, which returns before connecting to WMI:

```powershell
dotnet .\Debug\net10.0\hvcmd.dll /?
$LASTEXITCODE
```

On an explicitly authorized Windows Hyper-V test host, start with read-only operations:

```powershell
dotnet .\Debug\net10.0\hvcmd.dll LIST
dotnet .\Debug\net10.0\hvcmd.dll QUERY "Disposable Test VM"
dotnet .\Debug\net10.0\hvcmd.dll LISTCTRL "Disposable Test VM"
dotnet .\Debug\net10.0\hvcmd.dll LISTSWITCHES
```

For remote validation use the documented host prefix and confirm the selected target. Record the Windows client/host versions, provider namespace, framework/runtime, permissions and whether the operation was local or remote. Validate unusual names, missing objects, access denial, argument defaults, provider codes and diagnostics where applicable. Use a disposable VM and disk images for any explicitly authorized mutation.

For management changes, cover relevant VM generations and states, controller addresses, device versus media resources, switch type and host resource paths. Verify immediate completion, asynchronous completion/failure, progress callbacks and cancellation behavior where reproducible. After interrupted or failed multi-step operations inspect actual host state; never assume rollback. Do not use production hosts, real host disks or existing user workloads for destructive testing.

Report the exact commands, target frameworks, warnings, results and untested configurations. Distinguish source inspection, compile validation, package inspection and live provider tests.
