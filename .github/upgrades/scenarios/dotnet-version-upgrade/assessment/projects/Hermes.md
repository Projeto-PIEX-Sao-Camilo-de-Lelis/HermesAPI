# Hermes.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net11.0
- **SDK-style**: True
- **Project Kind:** AspNetCore
- **Dependencies**: 0
- **Dependants**: 0
- **Number of Files**: 76
- **Number of Files with Incidents**: 13
- **Lines of Code**: 3602
- **Estimated LOC to modify**: 70+ (at least 1.9% of the project)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["Hermes.csproj"]
        MAIN["<b>📦&nbsp;Hermes.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/Hermes.md"
    end

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 4 | High - Require code changes |
| 🟡 Source Incompatible | 19 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 47 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 3860 |  |
| ***Total APIs Analyzed*** | ***3930*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| Microsoft.AspNetCore.Authentication.JwtBearer | 8.0.0 | 11.0.0 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.AspNetCore.Mvc.Abstractions | 2.3.0 | — | 🔴 Mandatory | NuGet package functionality is included with framework reference |
| Microsoft.Extensions.Configuration.Json | 8.0.0 | 11.0.0 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.IdentityModel.Tokens | 8.0.0 | — | 🔵 Optional | NuGet package is deprecated |
| Microsoft.VisualStudio.Azure.Containers.Tools.Targets | 1.21.2 | — | 🔴 Mandatory | NuGet package is incompatible |
| Newtonsoft.Json | 13.0.3 | 13.0.4 | 🟡 Potential | NuGet package upgrade is recommended |
| System.IdentityModel.Tokens.Jwt | 8.0.0 | — | 🔵 Optional | NuGet package is deprecated |
| System.Text.Json | 8.0.5 | 11.0.0 | 🟡 Potential | NuGet package upgrade is recommended |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

## Project Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |
| IdentityModel & Claims-based Security | 4 | 5.7% | Windows Identity Foundation (WIF), SAML, and claims-based authentication APIs that have been replaced by modern identity libraries. WIF was the original identity framework for .NET Framework. Migrate to Microsoft.IdentityModel.* packages (modern identity stack). |

