---
status: idea
size: S
origin: session 2026-12-22
created: 2026-12-22
milestone: M6 Release and team
---

# Build with the .NET 11 SDK, the target framework stays net10.0

What: move the SDK pin of `global.json` from 10.0.402 to 11.0.x, which dependabot proposes in #194, and fix what
its newer analyzers report. The known finding is CA2026 (`JsonElement.Parse` instead of
`JsonDocument.Parse(...).RootElement`) at `tests/M365Aegis.Cli.Tests/WriteCommandTests.cs:194`; it stopped the build,
so more may follow. The projects keep targeting `net10.0` (D-002), so the runtime the users install does not change.
Why: #194 stays red until the code follows, and a major SDK bump needs its own look at the lock files, the release
script and the SDK named in CONTRIBUTING.md.
Done when: the pin is on 11.0.x with every CI job green, a release dry run passes, the published exes still need only
the .NET 10 runtime, the docs name the new SDK, and #194 is merged or closed.
