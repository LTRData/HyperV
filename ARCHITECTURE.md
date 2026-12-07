# HyperV architecture

## Scope and artifacts

HyperV is a Windows management client for the Hyper-V WMI v2 provider (ROOT\\virtualization\\v2), not a hypervisor, virtual disk parser, or PowerShell wrapper. The same [hvcmd project](hvcmd/hvcmd.csproj) contains the CLI and the public API distributed as LTRData.HyperV. See [BUILD.md](BUILD.md) for framework targets and build details.

## Layers

| Location | Responsibility |
| --- | --- |
| [Cmd/Program.cs](hvcmd/Cmd/Program.cs) | CLI entry point, optional trace listener, host selection, command dispatch, progress display and exit-code translation. |
| [HyperVCommands.cs](hvcmd/HyperVCommands.cs) | Public argument-oriented CLI handlers, validation/defaults, console output and composition of library operations. |
| [HyperVTasks.cs](hvcmd/HyperVTasks.cs) | Public task-based VM, device, media, switch and image management operations; provider job completion. |
| [HyperVSupportRoutines.cs](hvcmd/HyperVSupportRoutines.cs) | Management scopes, VM/service/resource lookup, settings and templates, WMI queries, result-code messages and older job helpers. |
| [HyperVCommon.cs](hvcmd/HyperVCommon.cs), [VirtualMachineState.cs](hvcmd/VirtualMachineState.cs) | VM generations/states, resource identifiers, provider return/job states and common exceptions. |
| [HyperVExtensions.cs](hvcmd/HyperVExtensions.cs) | WMI object refresh and internal exception-message helpers. |
| [Management/ROOT/virtualization/v2](hvcmd/Management/ROOT/virtualization/v2) | Active early-bound WMI wrappers, exposing typed properties/methods, management paths and underlying management objects. |
| [Management/Unused](hvcmd/Management/Unused) | Additional wrapper sources and class lists excluded by the project; not an active API inventory. |

CLI flow: `Program.Main` → `CommandParser` → `HyperVCommands` → `HyperVTasks` / `HyperVSupportRoutines` → typed wrappers and `System.Management` → target provider. Library callers can use the management helpers, task methods and active typed wrappers directly, without invoking the CLI.

## Host and object identity

`GetManagementScope` constructs a scope for the chosen host and WMI v2 namespace. The CLI uses the local host when no host prefix is supplied; a remote prefix selects another host through WMI/DCOM. The caller's Windows identity and provider authorization apply. The CLI does not implement separate credential switches.

VM lookup by display name uses `ElementName`; `GetVM(scope, Guid)` looks up the WMI `Name` property. Display names are not guaranteed unique: some helpers select the first match. Preserve scope when traversing associations, obtaining templates and constructing jobs or related objects. Do not silently fall back to the local machine. WQL strings, management paths and ordinary filesystem paths have different escaping rules; inspect the specific query or path before changing it.

`GetVMSystemSettingsData` selects realized or planned virtual system settings and excludes snapshot/backup settings. Controller lookup uses resource subtype, VM instance identity and controller address. Device addressing, provider defaults, Generation 1 versus Generation 2 hardware and host capabilities must be treated separately.

## Resource operations

The library obtains resource/storage templates from the target provider and clones the management data for modification. `HyperVTasks` sets properties such as `Parent`, `AddressOnParent` and `HostResource`, serializes embedded instances as `TextFormat.CimDtd20` and submits settings to the appropriate WMI service (for example `AddResourceSettings` or `ModifyResourceSettings`).

A drive resource and inserted storage media are distinct objects: `AddDriveWithMedia` adds a drive resource, `InsertMedia` adds storage to an existing device, and `EjectMedia` removes a related storage resource. Physical disk attachments identify a host disk through the target provider; a host disk number is not a virtual device number. Image paths are interpreted by the host/provider after any client-side path processing.

`CreateVM` accepts generation, optional configuration version, memory and virtual CPU count. The CLI composes additional operations on a Generation 1 VM (NICs, IDE DVD and optional disk). Creating a VM, attaching media and configuring networking are not a single transaction. Switch creation and VM attachment are separate library operations; adding a NIC does not imply it is connected to a switch.

## Results, jobs and lifetime

WMI methods can complete synchronously, return an immediate result code, or start a provider job. `CompleteJob` returns the original code if it is not `ReturnCode.Started` (4096) or if no job path is supplied. Otherwise it refreshes a `ConcreteJob` and polls while its state is Starting or Running, using a progress callback or a 500 ms delay. It checks the final observed state and throws `JobFailedException` if that state is not Completed. This describes the current implementation, not a guarantee that every provider job state is handled or that every provider error is normalized.

The task API does not make synchronous WMI calls asynchronous. Cancellation applies to waiting/callback behavior; no provider-job cancellation or rollback is implied. Callers must inspect both returned codes and exceptions and re-query host state after a failed or interrupted mutation. Guest shutdown uses the shutdown integration component, not the same job path as a VM state-change request.

The generated wrappers expose underlying management objects and are disposable components. Respect ownership of returned wrappers, temporary settings and service instances; do not dispose objects before asynchronous operations or callbacks finish. The CLI translates result codes and exceptions into process exit codes and diagnostics; preserve its observable behavior separately from the library contract.

## Generated provider bindings and compatibility

The active wrappers include mgmtclassgen-style code (for example `ComputerSystem`) and may include local adaptations. Preserve class names, property mappings, numeric values and serialization semantics. Prefer changes to handwritten helpers where practical; do not treat regeneration against a single host as a compatibility upgrade. Changes to generated code should identify the exact WMI class/member, relevant provider documentation, affected framework targets and host versions tested.

See Microsoft's [Hyper-V WMI v2 reference](https://learn.microsoft.com/en-us/windows/win32/hyperv_v2/windows-virtualization-portal) for the underlying provider contracts. The existence of a wrapper does not establish that its class or operation is available on every host.
