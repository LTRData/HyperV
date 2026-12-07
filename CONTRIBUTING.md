# Contributing to HyperV

Please read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and, for AI-assisted work, [AGENTS.md](AGENTS.md).

## Reports and changes

Provide a reproducible scenario with the exact CLI command or public API call, expected and actual behavior, provider error/exception and relevant Windows, Hyper-V, .NET and VM generation details. Distinguish local versus remote management and client versus host paths. Remove credentials, private host details and unrelated VM data from logs. Use synthetic inputs where possible.

Keep changes focused. Explain whether a change affects CLI behavior, public library compatibility, provider interaction or generated bindings. Preserve existing framework targets and conditional code. A newer framework build or a newer Hyper-V host does not establish compatibility with the rest of the matrix.

Use the current code style and nullable annotations. Follow .editorconfig, preserve existing XML documentation and add useful documentation to new public APIs (including parameters, returned codes, exceptions, cancellation semantics and ownership where relevant). Avoid new compiler warnings, gratuitous formatting and broad changes to generated files. Do not weaken existing diagnostics or tests merely to make validation pass.

## Management semantics

Use existing WMI helper and task layers rather than duplicating provider interaction in the CLI. Keep target scope, object identity, resource relationships and provider return/job semantics intact. Check for immediate provider errors as well as asynchronous failures. Match synchronous and task-based paths where both exist, and preserve progress/cancellation behavior; do not describe cancellation as rollback. Review WQL escaping, resource identifiers and path interpretation when changing lookups.

Treat CLI argument defaults and exit codes, public signatures, WMI numeric constants and resource subtype strings as compatibility-sensitive. If intentionally changing any of them, explain the effect, adjust relevant help/documentation and identify affected consumers.

When modifying a generated wrapper, identify the underlying WMI class/member and why the handwritten management layer is insufficient. Avoid unrelated regeneration and do not enable excluded Management/Unused sources without review.

## Validation and pull requests

Follow [BUILD.md](BUILD.md). Provide focused regression coverage where practical, and include exact build/test commands and results. Do not claim runtime or host coverage from a compilation alone. For provider tests describe the disposable environment, host permissions, VM generation/state and how resulting host state was verified. Never perform destructive testing on production hosts or attach real host disks as a routine test.

Document user-visible changes in the relevant root documents. Distinguish facts verified by code or runtime evidence from assumptions about provider versions. AI-assisted reports and changes are welcome when reviewed for correctness; do not submit speculative findings without concrete source or runtime evidence.

Do not change licensing, publishing configuration, package versions or compatibility policy as incidental cleanup. Keep unrelated fixes in separate pull requests.
