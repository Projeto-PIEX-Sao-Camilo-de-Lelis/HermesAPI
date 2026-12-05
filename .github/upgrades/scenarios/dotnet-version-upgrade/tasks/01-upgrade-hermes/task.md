## Objective

Upgrade the Hermes ASP.NET Core project from .NET 8 to .NET 11 in one atomic task, including its Docker images and required package/API compatibility work.

## Scope

- `Hermes/Hermes.csproj`
- `Hermes/Dockerfile`
- Code locations reported by the generated assessment

## Research Findings

- The solution has one SDK-style ASP.NET Core project targeting `net8.0`; .NET SDK `11.0.100` is installed.
- The project has 4 binary-incompatible API findings in `Core/Services/AuthService.cs` and 19 source-incompatible JWT bearer API findings in `Configs/Authentication/AuthConfiguration.cs`.
- The assessment reports 47 behavioral API notices (primarily response-type metadata, plus URI, JSON, HTTP content, and memory-stream APIs). These are advisory by default and must be reviewed without changing behavior speculatively.
- Package actions from the assessment:
  - Update `Microsoft.AspNetCore.Authentication.JwtBearer` to `11.0.0`.
  - Update `Newtonsoft.Json` to `13.0.4`.
  - Update deprecated `Microsoft.IdentityModel.Tokens` and `System.IdentityModel.Tokens.Jwt` to `8.25.0`.
  - Remove `Microsoft.AspNetCore.Mvc.Abstractions` because the framework provides it.
  - Remove `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` because no supported version was identified; retain the Dockerfile-based container workflow.
  - Remove the explicit `Microsoft.Extensions.Configuration.Json` and `System.Text.Json` package references because .NET 11 provides them through the shared framework (NU1510).
  - Leave other packages unchanged unless restore/build evidence requires an adjustment.
- The user explicitly requested replacing the existing uncommitted `SixLabors.ImageSharp` change with SkiaSharp.
- An `AWSSDK.Core` `4.0.3.3` reference appeared in the project worktree after initial inspection; it was not part of the planned upgrade edits and has been left untouched.
- The Dockerfile currently uses .NET 8 ASP.NET and SDK images; update both to .NET 11.
- Keep all unrelated worktree changes untouched. Do not commit.

## Steps

1. Retarget the project, update/remove the assessed package references, and update the Dockerfile image tags.
2. Restore and build the full solution; fix required compile errors, including any remaining JWT API incompatibilities.
3. Review behavioral API notices against the affected code, run the available test suite, and record any runtime checks that cannot be performed.

## Behavioral API review

- `ProducesResponseTypeAttribute` notices are response metadata on controller endpoints; the controller declarations preserve their existing response types and status codes.
- URI, `JsonDocument`, `HttpContent`, and `MemoryStream` notices are in image URL parsing/upload and visitor geolocation code. Source review found no evidence of a security, authorization, data-integrity, or external-contract change that warrants speculative edits.
- The project compiles on .NET 11 after dependency updates; this settles API compatibility at compile time but does not verify runtime behavior against Cloudinary, Redis/Valkey, or the geolocation service.
- Reference reviewed: [Microsoft .NET breaking changes](https://learn.microsoft.com/en-us/dotnet/core/compatibility/breaking-changes). No test project exists in the solution, so runtime behavior remains unverified.

## Validation

- `dotnet build Hermes/Hermes.sln`: passed with 0 errors; existing nullability warnings remain.
- `dotnet test Hermes/Hermes.sln`: exited successfully; no tests were discovered or run because the solution has no test project.
- `dotnet list Hermes/Hermes.csproj package --vulnerable`: no vulnerable packages reported by the configured source.
- Docker Debug build with .NET 11 images: passed.
- Docker Release build initially failed because ImageSharp 3.2.0 requires a license; after the user requested replacing ImageSharp with SkiaSharp, the Release build passed without a license key.
- SkiaSharp 4.148.0 native decode/resize/JPEG encode smoke test on Linux: passed (2400x1200 input to 1200x600 JPEG output).
