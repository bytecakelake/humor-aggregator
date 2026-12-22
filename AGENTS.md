# Agent guidance

## Project

.NET program that collects humor content, removes duplicates and publishes it by per-site rules. Start with [docs/architecture.md](docs/architecture.md).

Project documents are written in Korean.

## Build and test

Requires the .NET 10 SDK.

```bash
dotnet build HumorAggregator.slnx
dotnet test HumorAggregator.slnx
```

## Workflow

- Branch from the default branch (`<type>/<topic>`), keep it short-lived, one concern per pull request.
- Changes land through a pull request. Keep it a draft until review is finished; delete the branch after merge.
