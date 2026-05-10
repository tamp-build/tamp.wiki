# Module Catalog

Every first-party Tamp module currently shipping. The contract for each is the same: import the namespace, call a static method that returns a `CommandPlan`, hand it to the executor.

## What's published

| Package | Wraps | Reference |
|---|---|---|
| `Tamp.Core` | the framework itself | (you already have it) |
| `Tamp.Cli` | the global tool, bare-command flavor (`tamp`) | (you already have it) |
| `dotnet-tamp` | the global tool, dotnet-verb flavor (`dotnet tamp`) | (you already have it) |
| [`Tamp.NetCli.V8`](Tamp-NetCli) | .NET 8 SDK CLI (`dotnet build`, `test`, `pack`, `publish`, `restore`) | [reference](Tamp-NetCli) |
| [`Tamp.NetCli.V9`](Tamp-NetCli) | .NET 9 SDK CLI | [reference](Tamp-NetCli) |
| [`Tamp.NetCli.V10`](Tamp-NetCli) | .NET 10 SDK CLI | [reference](Tamp-NetCli) |
| [`Tamp.Docker.V27`](Tamp-Docker) | Docker 27.x CLI (`login`, `logout`, `build`, `tag`, `push`, `pull`) | [reference](Tamp-Docker) |

NuGet listing: <https://www.nuget.org/profiles/tamp>.

## Naming convention

```
Tamp.{ToolFamily}{.V{Major}}?
```

The `.V{Major}` suffix is present **only when** the wrapped tool's CLI surface breaks across majors. Recorded in [ADR 0002 — Package naming convention](https://github.com/tamp-build/tamp/blob/main/docs/adr/0002-package-naming-convention.md).

| Pattern | Example | Why |
|---|---|---|
| Pinned | `Tamp.NetCli.V10` | `dotnet` CLI breaks across majors; consumers on .NET 10 stay on V10 indefinitely |
| Pinned | `Tamp.Docker.V27` | Docker majors break wrapper code |
| Unpinned | `Tamp.Yarn` (planned) | Yarn CLI is stable across majors |
| Unpinned | `Tamp.Kubectl` (planned) | kubectl is deliberately backward-compatible |

Decision rule: **does the new tool major break wrapper code?** If yes → new package. If no → keep the existing package and branch on the tool's reported version inside the wrapper.

## Module shape (what you'll see in every wrapper)

```csharp
using Tamp.NetCli.V10;       // namespace = package name

// Single static class per module, named after the tool.
DotNet.Build(...)
DotNet.Pack(...)
Docker.Login(...)
Docker.Push(...)
```

Each verb takes an `Action<TSettings>` configurer and returns a `CommandPlan`:

```csharp
var plan = DotNet.Build(s => s
    .SetConfiguration(Configuration.Release)
    .SetNoRestore(true)
    .SetVerbosity(DotNetVerbosity.Minimal));
// plan.Executable == "dotnet"
// plan.Arguments == ["build", "--configuration", "Release", "--no-restore", "--verbosity", "minimal"]
```

Settings classes are mutable while the configurer runs, then frozen into the returned `CommandPlan`. The runner takes care of dispatch.

### When a wrapper takes a `Secret`

Wrappers handling sensitive values (passwords, tokens) accept the typed `Secret` parameter and emit the secret via stdin where the wrapped tool supports it:

```csharp
Docker.Login(s => s
    .SetServer("registry.example.com")
    .SetUsername("ci")
    .SetPassword(RegistryPassword));   // Secret type, not string
// produces:
//   docker login --username ci --password-stdin registry.example.com
//   stdin: <password value>
//
// the password value is never on the command line, never in the
// process table, and is automatically registered with the executor's
// redaction table.
```

## Building your own module

A first-party-shaped module is roughly:

1. New csproj `Tamp.<Family>{.V<N>}` referencing `Tamp.Core`.
2. Per-verb settings record (mutable, fluent setters).
3. Common base if the tool has shared knobs (verbosity, working directory).
4. Static class with one method per verb, returning `CommandPlan`.
5. Tests: argument shape, edge cases, secret handling.

`Tamp.Docker.V27` is the worked example for a from-scratch module; `Tamp.NetCli.V10` is the worked example with a shared base across multiple verbs.

Schema-driven codegen for wrappers is on the roadmap (deferred ADR 0013) and will eliminate hand-authoring most of this; for now it's small enough to write by hand.

## Where next

- [Tamp.NetCli](Tamp-NetCli) — full reference for the .NET SDK wrapper
- [Tamp.Docker](Tamp-Docker) — full reference for the Docker wrapper
- [Build Script Authoring](Build-Script-Authoring) — how to consume modules from a build script
