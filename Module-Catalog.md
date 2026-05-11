# Module Catalog

Every first-party Tamp module currently shipping. The contract for each is the same: import the namespace, call a static method that returns a `CommandPlan`, hand it to the executor.

> **1.2.0 surface note** — every wrapper in the table below ships both fluent `s => s.Set*()` configurers and object-init `new() { ... }` overloads. See [Module shape](#module-shape-what-youll-see-in-every-wrapper) below for the comparison.

## What's published

| Package | Wraps | Reference |
|---|---|---|
| `Tamp.Core` | the framework itself | (you already have it) |
| `Tamp.Cli` | the global tool, bare-command flavor (`tamp`) | (you already have it) |
| `dotnet-tamp` | the global tool, dotnet-verb flavor (`dotnet tamp`) | (you already have it) |
| [`Tamp.NetCli.V8`](Tamp-NetCli) | .NET 8 SDK CLI (`dotnet build`, `test`, `pack`, `publish`, `restore`, `clean`, `format`) — 1.0.9+ adds solution-mode TRX auto-disambiguation | [reference](Tamp-NetCli) |
| [`Tamp.NetCli.V9`](Tamp-NetCli) | .NET 9 SDK CLI | [reference](Tamp-NetCli) |
| [`Tamp.NetCli.V10`](Tamp-NetCli) | .NET 10 SDK CLI | [reference](Tamp-NetCli) |
| `Tamp.DotNetCoverage.V18` | `dotnet-coverage` collector and merge | satellite-style in `tamp` core repo |
| [`Tamp.Docker.V27`](Tamp-Docker) | Docker 27.x CLI. **0.3.0 (breaking):** `Docker.Build` now routes to BuildKit (`docker buildx build`); pre-BuildKit builder available as `Docker.LegacyBuild`. Also `tag`, `push`, `pull`, full `compose` + `buildx` sub-facades. | [reference](Tamp-Docker) |
| `Tamp.SonarScanner.V10` / `Tamp.SonarScannerCli.V6` | SonarScanner for .NET 10 + the standalone CLI | [`tamp-sonar`](https://github.com/tamp-build/tamp-sonar) |
| `Tamp.EFCore.V8` / `V9` / `V10` | EF Core `dotnet ef` migrations per major | [`tamp-ef`](https://github.com/tamp-build/tamp-ef) |
| `Tamp.GitVersion.V6` | GitVersion 6 — SemVer from git history | [`tamp-gitversion`](https://github.com/tamp-build/tamp-gitversion) |
| `Tamp.ReportGenerator.V5` | ReportGenerator — coverage HTML/badge/markdown | [`tamp-reportgenerator`](https://github.com/tamp-build/tamp-reportgenerator) |
| `Tamp.GitHubCli.V2` | `gh` CLI (release, pr, issue, api, repo, auth) | [`tamp-gh`](https://github.com/tamp-build/tamp-gh) |
| [`Tamp.Yarn.V4`](Tamp-Yarn) | Yarn Berry 4 (install, run, workspaces, npm publish) | [reference](Tamp-Yarn) |
| [`Tamp.Turbo.V2`](Tamp-Turbo) | Turborepo 2 (`run`, `prune --docker`, `ls`, `info`, `daemon`) | [reference](Tamp-Turbo) |
| [`Tamp.Vite.V5`](Tamp-Vite) | Vite 5 (`dev`, `build`, `preview`, `optimize`) AND Vitest 1 (`run`, `watch`, `related`, `bench`, `typecheck`) | [reference](Tamp-Vite) |
| [`Tamp.GraphQLCodegen.V5`](Tamp-GraphQLCodegen) | `graphql-code-generator` 5 (`generate`, `init`, `--watch`, `--require`) | [reference](Tamp-GraphQLCodegen) |
| [`Tamp.Playwright.V1`](Tamp-Playwright) | Playwright 1 (test, install, codegen, show-report, merge-reports, sharding) | [reference](Tamp-Playwright) |
| [`Tamp.TruffleHog.V3`](Tamp-TruffleHog) | TruffleHog 3 (git, github, filesystem, docker; PAT typed as Secret) | [reference](Tamp-TruffleHog) |
| [`Tamp.CodeQL.V2`](Tamp-CodeQL) | CodeQL 2 (database, github upload-results, resolve, pack, query; PAT via stdin) | [reference](Tamp-CodeQL) |

NuGet listing: <https://www.nuget.org/profiles/tamp> · the **`Tamp.*`** prefix is reserved to the project so every package on the listing carries the verified-publisher checkmark.

## Naming convention

```
Tamp.{ToolFamily}{.V{Major}}?
```

The `.V{Major}` suffix is present **only when** the wrapped tool's CLI surface breaks across majors. Recorded in [ADR 0002 — Package naming convention](https://github.com/tamp-build/tamp/blob/main/docs/adr/0002-package-naming-convention.md).

| Pattern | Example | Why |
|---|---|---|
| Pinned | `Tamp.NetCli.V10` | `dotnet` CLI breaks across majors; consumers on .NET 10 stay on V10 indefinitely |
| Pinned | `Tamp.Docker.V27` | Docker majors break wrapper code |
| Pinned | `Tamp.Yarn.V4` | Berry 4 broke from classic Yarn; future Berry 5 would be a sibling package |
| Pinned | `Tamp.Vite.V5` | Vite 6 reworked the build pipeline → new major → sibling package |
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

Each verb takes an `Action<TSettings>` configurer **or** an already-populated settings instance, and returns a `CommandPlan` (1.2.0+ — object-init overloads fanned out across every first-party wrapper):

```csharp
// fluent — chains read top-to-bottom
var plan = DotNet.Build(s => s
    .SetConfiguration(Configuration.Release)
    .SetNoRestore(true)
    .SetVerbosity(DotNetVerbosity.Minimal));

// object-init — flatter, integrates with target-typed new()
var plan = DotNet.Build(new()
{
    Configuration = Configuration.Release,
    NoRestore = true,
    Verbosity = DotNetVerbosity.Minimal,
});

// either way:
// plan.Executable == "dotnet"
// plan.Arguments  == ["build", "--configuration", "Release", "--no-restore", "--verbosity", "minimal"]
```

Both styles produce byte-identical `CommandPlan`s. Settings classes are mutable while the configurer runs, then frozen into the returned `CommandPlan`. The runner takes care of dispatch.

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
