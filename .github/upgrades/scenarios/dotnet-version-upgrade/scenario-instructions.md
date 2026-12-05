# .NET Version Upgrade

## Confirmed Parameters

- Target framework: `net11.0`
- Assessment scope: solution
- Solution: `/mnt/development/Projects/_Study/GitHub_4P/PIEX/API/HermesAPI/Hermes/Hermes.sln`
- Flow mode: automatic
- Working branch: remain on `main`
- Commit strategy: do not commit

## Execution Constraints

- Preserve unrelated existing worktree changes.
- Replace the existing uncommitted `SixLabors.ImageSharp` package change with SkiaSharp, as explicitly requested by the user.
- Leave the `AWSSDK.Core` package reference observed after the initial repository inspection untouched.
- Do not restore the pre-existing deletions under `.idea/`.
- Validate the upgraded solution with the available .NET SDK and tests.

## Upgrade Options

### Strategy
- Upgrade Strategy: All-at-Once

### Compatibility
- Unsupported Packages: Resolve Inline (1 incompatible package)
- Unsupported API Handling: Fix Inline

### Reliability
- Test Coverage: Skip

## Strategy
**Selected**: All-at-Once
**Rationale**: The solution contains one modern .NET project, so there are no dependency tiers to upgrade incrementally.

### Execution Constraints
- Upgrade the project and its dependencies together as one atomic pass.
- Validate the complete solution build and applicable existing tests after changes.
- Preserve unrelated and pre-existing uncommitted work; do not commit.
