---
size: S
origin: session 2026-12-22
created: 2026-12-22
started: 2026-12-22
plan: none
milestone: M6 Release and team
---

# Build with the .NET 11 SDK, the target framework stays net10.0

## Context

What: move the SDK pin of `global.json` from 10.0.402 to 11.0.x, which dependabot proposes in #194, and fix what
its newer analyzers report. The known finding is CA2026 (`JsonElement.Parse` instead of
`JsonDocument.Parse(...).RootElement`) at `tests/M365Aegis.Cli.Tests/WriteCommandTests.cs:194`; it stopped the build,
so more may follow. The projects keep targeting `net10.0` (D-002), so the runtime the users install does not change.
Why: #194 stays red until the code follows, and a major SDK bump needs its own look at the lock files, the release
script and the SDK named in CONTRIBUTING.md.
Done when: the pin is on 11.0.x with every CI job green, a release dry run passes, the published exes still need only
the .NET 10 runtime, the docs name the new SDK, and #194 is merged or closed.

## Docs that move

- `CONTRIBUTING.md`, "Build prerequisites": the .NET 11 SDK and its winget id, and that the .NET 10 runtime is still
  needed to run the tests and the exes.
- `docs/development.md`, "The .NET SDK and the packages": the SDK is newer than the target framework, and why.

## Not in this change

- The target framework: it stays `net10.0` and `net10.0-windows` (D-002, D-009).
- The runtime the users install, and the doctor's check of it (D-007).
- Package updates the SDK bump does not force.

## Steps

1. [ ] Install the .NET 11 SDK next to the 10 one and move the pin in `global.json`
2. [ ] Build, collect every new analyzer finding and fix it, CA2026 in `WriteCommandTests.cs` first
3. [ ] Check the lock files with `dotnet restore --locked-mode` and the CI jobs that install the SDK (the .NET 10
   runtime has to be there for the tests and the smoke runs)
4. [ ] Update the docs above
5. [ ] Run the checks of CONTRIBUTING.md and a release dry run; check the `runtimeconfig.json` of the published exes
6. [ ] Open the pull request, and close #194 as superseded once it is merged

## Log

- 2026-12-22 — promoted. #194 fails in the `dotnet` and `windows` jobs with one error, CA2026.

## Deviations from the plan

- none yet

## Verification

- not yet

## Closing checklist

- [ ] every follow-up is a `backlog/` file (`/tasks add`, approved by the owner) or deleted with a reason in the Log
- [ ] every doc under *Docs that move* changed in this change
- [ ] Verification written, dated
- [ ] `tasks_check` green, README index regenerated
- [ ] moved to `done/` with `closed: YYYY-MM-DD`
