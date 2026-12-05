# .NET 11 Upgrade Plan

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | All-at-Once | The solution contains one modern .NET project, so there are no dependency tiers to upgrade incrementally. |
| Unsupported Packages | Resolve Inline | The assessment found one incompatible package in the project. |
| Unsupported API Handling | Fix Inline | The assessment reports 4 binary-incompatible and 19 source-incompatible APIs. |
| Test Coverage | Skip | Generated baseline tests are opt-in; validate the existing build and test suite after the upgrade. |

### Selected Strategy
**All-At-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: One SDK-style project targeting net8.0 with a clear, single-project dependency structure.

## Projects

- **ASP.NET Core application**: `Hermes/Hermes.csproj`

### 01-upgrade-hermes: Upgrade Hermes to .NET 11

Upgrade `Hermes/Hermes.csproj` from `net8.0` to `net11.0`, update its direct dependencies, and align the container images in `Hermes/Dockerfile` with the new runtime and SDK. The assessment identifies one incompatible package (`Microsoft.VisualStudio.Azure.Containers.Tools.Targets`), four recommended package upgrades, two deprecated IdentityModel packages, and a framework-provided package that may be redundant.

Resolve the incompatible tooling package inline after checking the Docker workflow, and address the 4 binary-incompatible and 19 source-incompatible API findings in this project. Use the detailed assessment locations as the starting point; review the 47 behavioral notices as advisory rather than automatically changing code. Preserve unrelated worktree edits; the user later explicitly requested replacing the pre-existing ImageSharp change with SkiaSharp.

**Done when**: The project and Docker images target .NET 11; its package references are compatible and justified; the solution builds with zero errors; and all applicable existing tests pass. No commits are created.
