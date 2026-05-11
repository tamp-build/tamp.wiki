# Tamp Wiki

> Pack the build down tight.

A small-core, plugin-driven build automation framework for .NET. Cross-platform. Honest about resources. Forkable.

This wiki is the developer-facing reference. The [main README](https://github.com/tamp-build/tamp#readme) carries the elevator pitch and the project's design philosophy; everything operational lives here.

## Start here

- **[Getting Started](Getting-Started)** — install the global tool, scaffold a `Build.cs`, run your first target. 5 minutes.
- **[Build Script Authoring](Build-Script-Authoring)** — the fluent target DSL, dependencies, conditionals, failure handlers.
- **[Parameter & Secret Injection](Parameter-And-Secret-Injection)** — `[Parameter]`, `[Secret]`, value-injection attributes (`[Solution]`, `[GitRepository]`, `[NuGetPackage]`).

## Modules

- **[Module Catalog](Module-Catalog)** — overview of the `Tamp.*` package family + version-pin convention.
  - **In the `tamp` repo**: [Tamp.NetCli.V8 / V9 / V10](Tamp-NetCli) — `dotnet` SDK CLI wrapper.
  - **Containers / build**: [Tamp.Docker.V27](Tamp-Docker) (incl. compose + buildx).
  - **JS toolchain**: [Tamp.Yarn.V4](Tamp-Yarn), [Tamp.Turbo.V2](Tamp-Turbo), [Tamp.Vite.V5](Tamp-Vite) (Vite + Vitest), [Tamp.GraphQLCodegen.V5](Tamp-GraphQLCodegen).
  - **Testing**: [Tamp.Playwright.V1](Tamp-Playwright) — sharded e2e.
  - **Security scanning**: [Tamp.TruffleHog.V3](Tamp-TruffleHog), [Tamp.CodeQL.V2](Tamp-CodeQL).

## Tooling primitives

- **[AbsolutePath, RootDirectory, TemporaryDirectory](Tooling-Primitives)** — first-class path type with `/` operator, glob, hash, copy/move; build-script statics.
- **[Verify](Tooling-Primitives#verify)** — runtime preconditions for build scripts.

## Execution and observability

- **[Logging & Verbosity](Logging-And-Verbosity)** — `LogLevel`, `--verbosity`, build summary table.
- **[Failure Handling](Failure-Handling)** — `FailureMode`, `OnFailureOf`, `AssuredAfterFailure`, `OnlyWhen` vs `Requires`.

## CI integration

- **[CI Host Integrations](CI-Host-Integrations)** — typed adapters and emit commands for **[GitHub Actions](CI-Host-GitHub-Actions)**, **[Azure DevOps](CI-Host-Azure-DevOps)**, **[TeamCity](CI-Host-TeamCity)**.

## Migration

- **[Migrating from NUKE](Migrating-From-NUKE)** — concept-by-concept mapping. Where Tamp matches NUKE's surface and where it deliberately diverges.
- **[Migrating from Cake](Migrating-From-Cake)** — Cake script + addins → Tamp `Build.cs` + modules.

## Reference

- **[FAQ](FAQ)**
- **[Glossary](Glossary)**
- **Architecture Decision Records** — every load-bearing design choice is recorded under [`docs/adr/`](https://github.com/tamp-build/tamp/tree/main/docs/adr) in the main repo. Read these before proposing a change to the corresponding area.

## Project meta

- **[Repository](https://github.com/tamp-build/tamp)** — source, issues, releases.
- **[Changelog](https://github.com/tamp-build/tamp/blob/main/CHANGELOG.md)** — release notes.
- **[Maintainers](https://github.com/tamp-build/tamp/blob/main/MAINTAINERS.md)** — who's authorised on this project.
- **[Code of Conduct](https://github.com/tamp-build/tamp/blob/main/CODE_OF_CONDUCT.md)**.
- **[Security policy](https://github.com/tamp-build/tamp/blob/main/SECURITY.md)** — vulnerability disclosure.
