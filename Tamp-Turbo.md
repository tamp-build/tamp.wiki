# Tamp.Turbo

Wrapper for **Turborepo 2** — the monorepo task runner. HoldFast's frontend uses it for filtered builds and Dockerfile-staging via `turbo prune --docker`.

```csharp
using Tamp.Turbo.V2;
```

Full reference: <https://github.com/tamp-build/tamp-turbo>.

## Verbs

```csharp
Turbo.Run(tool, s => …)             // turbo run <tasks…>
Turbo.Prune(tool, s => …)           // turbo prune (with --docker for Dockerfile staging)
Turbo.Ls(tool, s => …)              // experimental in 2.x
Turbo.Info(tool, s => …)            // debug context dump
Turbo.Daemon(tool, s => …)          // status / start / stop / restart / logs / clean
Turbo.Login / Logout / Link / Unlink (tool, s => …)
Turbo.Raw(tool, …)                  // escape hatch
```

Common knobs (apply to every verb) live on `TurboSettingsBase`: `Cwd`, `NoColor`, `Color`, `Ui`, `Verbosity`, `Api`, `Team`, `Login`, `Token` (typed as `Secret` for remote cache auth), `SkipInfer`, `NoUpdateNotifier`.

## CI behaviour to know about

**`packageManager` field is required.** Turbo 2 refuses to load a workspace whose root `package.json` lacks a `"packageManager"` entry. If the wrapper's integration tests pass against your fixture but the wrapper's own integration tests fail, that's almost always the missing field. Not the wrapper's job to add it.

**`prune --docker` needs a real lockfile.** Without one Turbo errors with `Cannot prune without parsed lockfile`. The integration tests run `npm install --package-lock-only` in fixture setup to satisfy this; production builds will already have a lockfile.

**Remote cache token.** `Token` is typed as `Secret` and joins the redaction table. Anything that subsequently logs the token gets scrubbed.

## Quick example — HoldFast frontend `build:fast`

```csharp
[NuGetPackage("turbo", UseSystemPath = true)]
readonly Tool TurboTool = null!;

[Secret("Turbo remote cache token", EnvironmentVariable = "TURBO_TOKEN")]
readonly Secret? TurboToken = null!;

Target FrontendBuild => _ => _.Executes(() =>
    Turbo.Run(TurboTool, s => s
        .AddTask("build:fast")
        .AddFilter("@holdfast-io/frontend...")
        .SetConcurrency(4)
        .SetContinue()
        .SetToken(TurboToken)
        .SetWorkingDirectory(RootDirectory / "frontend")));

Target FrontendDockerStaging => _ => _.Executes(() =>
    Turbo.Prune(TurboTool, s => s
        .AddScope("@holdfast-io/frontend")
        .SetDocker()
        .SetOutDir("pruned")
        .SetWorkingDirectory(RootDirectory / "frontend")));
```

## See also

- [Module Catalog](Module-Catalog)
- [Tamp.Yarn](Tamp-Yarn) — pairs with Turbo for HoldFast's frontend
- Satellite repo: <https://github.com/tamp-build/tamp-turbo>
