# Build Script Authoring

A Tamp build is a regular .NET console project. There's no DSL, no manifest format, no `tamp.json` — just C# with a fluent target API. This page is the reference for that API.

## Anatomy

```csharp
using Tamp;
using Tamp.NetCli.V10;

class Build : TampBuild
{
    public static int Main(string[] args) => Execute<Build>(args);

    [Parameter] Configuration Configuration = IsLocalBuild ? Configuration.Debug : Configuration.Release;

    AbsolutePath Artifacts => RootDirectory / "artifacts";

    Target Restore => _ => _
        .Executes(() => DotNet.Restore());

    Target Compile => _ => _
        .DependsOn(nameof(Restore))
        .Executes(() => DotNet.Build(s => s.SetConfiguration(Configuration)));

    Target Pack => _ => _
        .TopLevel()
        .DependsOn(nameof(Compile))
        .Executes(() => DotNet.Pack(s => s.SetOutput(Artifacts)));

    Target Default => _ => _.DependsOn(nameof(Pack));
}
```

Five rules:

1. The class derives from `TampBuild`.
2. `Main` calls `Execute<T>(args)` — the framework's reflective entry.
3. Targets are `Target`-typed properties whose value is a `_ => _.X().Y().Z()` lambda.
4. `[Parameter]` properties get auto-bound from CLI args, environment variables, or their declared default.
5. Computed paths and helpers are normal C# members.

That's the whole programming model. Everything below is the surface you can configure on each target.

## The fluent surface

Each method returns `ITargetDefinition` for chaining.

### Lifecycle / metadata

| Method | Purpose |
|---|---|
| `Phase(Phase)` | Group target by lifecycle: `Restore` / `Build` / `Test` / `Pack` / `Publish` / `Deploy` / `Custom`. |
| `Description(string)` | Shown in `--list` output. |
| `Tag(params string[])` | Free-form labels for grouping in summaries. |
| `TopLevel()` | Mark as a primary entry point — visible in `--list` and IDE runner menus. Hidden internal targets stay invokable by name; the marker is signal, not gating. |

### Dependencies (four flavours)

| Method | Semantics |
|---|---|
| `DependsOn(...names)` | Hard prerequisite: pulls the named targets into the plan and orders before this one. |
| `After(...names)` | Order-only: if both targets happen to be in the plan, the named ones come first. Does not pull them in. |
| `Before(...names)` | Mirror of `After`. |
| `Triggers(...names)` | Outgoing fan-out: if this target runs, also pull in the named targets. |
| `TriggeredBy(...names)` | Incoming fan-out. Equivalent to declaring `Triggers(this)` on each named target. |

`nameof(OtherTarget)` is the recommended idiom for referring to other targets — type-safe and refactor-safe.

Cycles across `DependsOn ∪ After ∪ Before ∪ TriggeredBy` are detected at construction time and fail-fast with a path trace. `OnFailureOf` is intentionally excluded from cycle detection — it's a runtime conditional, not a planning edge.

### Conditional execution

| Method | Behaviour on false |
|---|---|
| `OnlyWhen(Func<bool>)` | Skip silently. The `[CallerArgumentExpression]` capture surfaces the predicate text in dry-run output and skip messages. |
| `Requires(Func<bool>)` | Hard fail: aborts the build with the predicate text in the failure message. |

Use `OnlyWhen` for "this target is irrelevant in this context" (e.g., `Push` only on `main`); use `Requires` for "this target can't run without X" (e.g., `Deploy` requires credentials set).

### Failure handling

| Method | Purpose |
|---|---|
| `FailureMode(Mode)` | Default `Fatal` (abort build). `Continue` (this target's failure shouldn't stop the build). `Retry` (retry per `Backoff`). |
| `Retry(count, Backoff, ...exitCodes)` | Retry policy. Backoff factories: `Backoff.Linear`, `Backoff.Exponential`, `Backoff.Constant`, `Backoff.Custom`. |
| `OnFailureOf(...names)` | Catch handler. This target runs **only when** one of the named targets fails. Distinct from `FailureMode.Continue` and from `AssuredAfterFailure`. See [Failure Handling](Failure-Handling) for the full decision matrix. |
| `AssuredAfterFailure()` | Cleanup pattern. This target runs whether the build succeeded or failed, as long as it's in the plan. Failing assured cleanups don't reverse the original failure. |

### Capability preflight

| Method | Effect |
|---|---|
| `RequiresNetwork()` | Fails fast if offline mode is set. |
| `RequiresDocker()` | Fails fast if Docker daemon is unreachable. |
| `RequiresAdmin()` | Fails fast if not elevated. |
| `RequiresTool(name, minVersion?)` | Fails fast if the tool isn't on PATH (or below the minimum version). |

> **Note:** Capability preflight is recorded on the spec but the v0 executor doesn't yet enforce it. Expected to land in v0.x.

### Resource consumption

| Method | Purpose |
|---|---|
| `Consumes(Resource, ConsumeMode)` | Declarative resource usage. `ConsumeMode.Shared` (parallel-safe) or `ConsumeMode.Exclusive` (serializes). |

Built-in resource kinds: `Resource.BuildCache.Dotnet`, `Resource.BuildCache.Yarn`, `Resource.BuildCache.Nuget`, `Resource.Filesystem(path)`, `Resource.Network.Internet`, `Resource.Network.Registry(host)`, `Resource.Process.Docker`. Modules can extend.

> **Note:** Resource scheduling is recorded but not yet honoured by the v0 sequential executor. The declarative surface is in place for the eventual scheduler.

### Scheduling hints

| Method | Purpose |
|---|---|
| `Timeout(TimeSpan)` | Hard wall-clock kill at expiry. |
| `ExpectedDuration(TimeSpan)` | Soft hint; powers "this is taking longer than usual" telemetry. |
| `MemoryBudget(int megabytes)` | Expected peak RSS. |
| `MemoryHardLimit(int megabytes)` | Optional ceiling enforced via cgroup if available. |
| `MaxParallelism(int)` | Copies of this target in one build invocation. |
| `MaxHostParallelism(int)` | Copies across the whole host. |

### Idempotency / caching

| Method | Purpose |
|---|---|
| `Idempotent()` | Same inputs → same result; safe to skip if cached. |
| `InputHash(Func<string>)` | Hash function over inputs (file globs, env vars, parameters). |
| `Produces(globPattern)` | Declarative outputs. |
| `RunMode(RunMode)` | `Always` (default), `WhenInputsChanged`, or `Manual`. |

### The work

Three overloads of `Executes`:

```csharp
.Executes(() => { /* arbitrary code */ })
.Executes(() => DotNet.Build(...))                  // single CommandPlan
.Executes(() => new[] { DotNet.Restore(), DotNet.Build(...) })   // sequence of plans
```

Multiple `Executes` calls accumulate; they run in declaration order.

## Default and Ci shortcuts

If invocation has no explicit target, the executor looks for one literally named `Default`, then `Ci`, in that order. A common shape:

```csharp
Target Ci => _ => _.TopLevel().DependsOn(nameof(Pack));
Target Default => _ => _.DependsOn(nameof(Compile));   // local-dev shortcut
```

> **Naming caveat:** `Ci` is a property name on user build classes. Tamp's static `TampBuild.CiHost` (the typed CI vendor adapter) deliberately uses a different name to avoid collision.

## Multi-target invocation

```bash
tamp Test Pack         # both run; deduped union of dependency closures
```

Targets share dependencies — e.g., if both `Test` and `Pack` depend on `Compile`, `Compile` runs once.

## Dry-run and plan modes

```bash
tamp Pack --dry-run    # print every CommandPlan that would run
tamp Pack --plan       # render the target dependency graph
tamp --list            # list top-level targets (or all if none marked)
tamp --list-tree       # list targets with their dependencies
tamp --list --all      # include internal targets too
```

## Flags reference

| Flag | Purpose |
|---|---|
| `--dry-run` | Print plans, execute nothing. |
| `--plan` | Render target DAG, exit. |
| `--list` | List top-level targets. |
| `--list-tree` | List + show dependencies. |
| `--all` | Used with `--list*` — include internal targets. |
| `--verbosity <q\|m\|n\|v\|d>` | quiet / minimal / normal / verbose / diagnostic. |
| `--quiet` | Shortcut for `--verbosity quiet`. |
| `--verbose` | Shortcut for `--verbosity verbose`. |
| `--diagnostic` | Shortcut for `--verbosity diagnostic`. |

Anything else in `--name value` form is treated as a `[Parameter]` binding.

## Where next

- [Parameter & Secret Injection](Parameter-And-Secret-Injection)
- [Failure Handling](Failure-Handling)
- [Module Catalog](Module-Catalog)
- [Tooling Primitives](Tooling-Primitives) — `AbsolutePath`, `RootDirectory`, `Verify`
