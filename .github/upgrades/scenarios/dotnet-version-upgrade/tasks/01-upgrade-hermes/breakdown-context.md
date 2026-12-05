# Breakdown Context

- Scope contains one SDK-style ASP.NET Core project and its Dockerfile.
- No project dependency tiers or test-project dependents exist; keep one atomic task.
- No existing `// STUB:` markers were found during the task's code-change research.
- The only unsupported package is a Visual Studio container tooling target; the repository has a standalone Dockerfile to retain.
- No additional subtask decomposition is required.
