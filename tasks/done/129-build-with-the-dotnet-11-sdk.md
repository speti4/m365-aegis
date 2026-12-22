---
size: S
origin: session 2026-12-22
created: 2026-12-22
started: 2026-12-22
closed: 2026-12-22
changelog: housekeeping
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

1. [x] Install the .NET 11 SDK next to the 10 one and move the pin in `global.json`
2. [x] Build, collect every new analyzer finding and fix it, CA2026 in `WriteCommandTests.cs` first
3. [x] Check the lock files with `dotnet restore --locked-mode` and the CI jobs that install the SDK (the .NET 10
   runtime has to be there for the tests and the smoke runs)
4. [x] Update the docs above
5. [x] Run the checks of CONTRIBUTING.md and a release dry run; check the `runtimeconfig.json` of the published exes
6. [x] Open the pull request, and close #194 as superseded once it is merged

## Log

- 2026-12-22 — promoted. #194 fails in the `dotnet` and `windows` jobs with one error, CA2026.
- 2026-12-22 — SDK 11.0.101 installed next to 10.0.405; the pin moved from 10.0.402 to 11.0.101, `rollForward` unchanged.
- 2026-12-22 — CA2026 at `WriteCommandTests.cs:194` was the only new finding: `JsonElement.Parse(line)` fixes it, and
  the full build has no other. The `using JsonDocument` call sites are not reported and stay.
- 2026-12-22 — `LangVersion` went from `latest` to `14.0`: with the new SDK `latest` would mean C# 15 on a `net10.0`
  target. `AnalysisLevel` stays `latest-recommended`, so new rules keep arriving with the SDK.
- 2026-12-22 — no workflow change: the CI runners already have the 10.0.16 runtime.
- 2026-12-22 — #198 merged with every CI job green, #194 closed as superseded. No follow-up.

## Deviations from the plan

- `docs/development.md` said `rollForward: latestFeature` holds the SDK's feature band. It takes the newest installed
  SDK of the same major and minor version (CI built with 10.0.405 on the 10.0.402 pin), so the sentence is corrected.

## Verification

- 2026-12-22, locally on Windows 11 with SDK 11.0.101:
  - `dotnet restore --locked-mode` passes and no `packages.lock.json` changed; `dotnet format --verify-no-changes` is
    clean; the full `dotnet build -c Release`, front end included, has 0 warnings and 0 errors.
  - `dotnet test` with coverage: 1658 passed, 0 failed, 0 skipped (Core 1228, Cli 430), on the first run. The gate
    holds: Core 6881/6881 lines and 3491/3491 branches, Cli 2159/2159 and 550/550.
  - Dependency checks: 0 vulnerable NuGet packages, nuget-license without a finding, 20 npm packages all on the
    allowlist, `npm audit --omit=dev` 0, zizmor no findings (offline mode). `check-fixtures.py` and
    `changelog.py --check` pass. Front end: lint, typecheck and `test:coverage` (100%) pass.
  - `Invoke-Pester -Path tests/release`: 10 passed, 2 skipped (they trust a certificate, which needs an elevated
    session; the `windows` job runs them). `release.ps1 -DryRun`, signed with a throwaway certificate: passes, 15 MB
    unpacked, 6.3 MB zip. No certificate was left in a certificate store.
  - The zip of the same script, unpacked: `m365-aegis.runtimeconfig.json` names `net10.0` and `Microsoft.NETCore.App`
    10.0.0, `m365-aegis-gui.runtimeconfig.json` the same and `Microsoft.WindowsDesktop.App` 10.0.0. `m365-aegis.exe
    doctor --offline` exits 0 and reports the 10.0.16 runtimes; `m365-aegis-gui.exe --smoke` exits 0, ready after 913 ms.
  - No sign-in and no contact with a tenant. The CI result is in the pull request.

## Closing checklist

- [x] every follow-up is a `backlog/` file (`/tasks add`, approved by the owner) or deleted with a reason in the Log
- [x] every doc under *Docs that move* changed in this change
- [x] Verification written, dated
- [x] `tasks_check` green, README index regenerated
- [x] moved to `done/` with `closed: 2026-12-22`
