# Developer Guide

Technical guide for building, testing and extending the mods in this repository. Players should start with the [README](README.md); contribution rules and the PR checklist are in [CONTRIBUTING.md](CONTRIBUTING.md); AI coding agents start at [AGENTS.md](AGENTS.md).

> **Single source of truth for the mod inventory** (status, versions, verification dates) is [`AGENTS.md`](AGENTS.md) §2. This guide deliberately does not duplicate it. The skill index lives in [`Skills/README.md`](Skills/README.md).

## Contents

- [Getting Started](#getting-started)
- [Requirements](#requirements)
- [Build](#build)
- [Test](#test)
- [Formatting and Repository Checks](#formatting-and-repository-checks)
- [Game References](#game-references)
- [Mod Development](#mod-development)
- [Runtime Debugging](#runtime-debugging)
- [Release Workflow](#release-workflow)
- [Further Reading](#further-reading)

## Getting Started

```pwsh
# 1. Clone with the pinned S1API / S1MAPI submodules
git clone --recurse-submodules https://github.com/domi7602/Schedule1-mod-only.git
cd Schedule1-mod-only

# 2. Generate the machine-local build props (asks for the game path if it is not the Steam default)
pwsh Tools/setup-workspace.ps1

# 3. Optional: enable the git hooks — pre-commit Quick gates (format, SLN determinism,
#    version sync, doc paths, skills) and pre-push Auto (Full with game refs, otherwise Pure)
git config core.hooksPath .githooks

# 4. Build everything (deploys to the game directory, see "Build")
dotnet build Source/Mods/S1Mods.sln -c Release
```

The repository lives **outside** the game directory. Build and deploy resolve the game path from `$env:SCHEDULE1_PATH`, falling back to `C:\Program Files (x86)\Steam\steamapps\common\Schedule I`. Set the variable **before** running `dotnet build`; MSBuild evaluates it once at startup.

Working from more than one machine? See [`docs/working-across-devices.md`](docs/working-across-devices.md) for what syncs through git, what is intentionally machine-local, and the fresh-clone checklist.

## Requirements

| Requirement | Version | Notes |
|---|---|---|
| Platform | Windows 10/11 or Linux | The build references DLLs from the installed game. Windows is the supported release/packaging path; on Linux the deploy targets use the POSIX Python ports (`Tools/deploy_mod.py`). See [Linux (Arch/CachyOS)](#linux-archcachyos). |
| .NET SDK | 8.0.x (8.0.426 globally installed on the maintainer machine) | Mods target `net6.0`, but `LangVersion` 12 needs the C# 12 compiler that ships with SDK 8 — a 6.0 SDK cannot build the solution. Root [`global.json`](global.json) selects the latest installed stable 8.0 feature band and patch, so a newer major SDK on a hosted runner cannot take precedence. CI installs the 8.0.x SDK plus the 6.0.x runtime. |
| PowerShell | 7+ (`pwsh`) | All `Tools/*.ps1` scripts (`#Requires -Version 7` where applicable). Windows execution policy can block script execution (the effective policy depends on machine/user/host scope), so invoke them explicitly as `pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/<script>.ps1` from any shell. |
| Schedule I | v0.4.7f12 (current runtime; older verifications on v0.4.6f13 / v0.4.7f6 / v0.4.7f9 / v0.4.7f11) | Provides `MelonLoader\Il2CppAssemblies\*.dll` and `MelonLoader\net6\*.dll` referenced by `Directory.Build.props`. |
| MelonLoader | 0.7.3 | Must be installed into the game directory. |
| S1API | 3.2.2 stable (submodule `ThirdParty/S1API` source target `6b6d7ba` = tag `v3.2.2`; pin committed) | Referenced from `<GameDir>\Mods\S1API.Il2Cpp.MelonLoader.dll` (fallback `UserLibs\S1API.dll`). Installed 2026-11-02. The 2026-11-02 note recorded the pin as uncommitted; that is historical. Bounded startup/load on 2026-11-05 is in [compatibility](docs/compatibility.md), not a new gameplay acceptance. [Upgrade checks and limits](docs/s1api-upgrade-3.2.2.md). |
| S1MAPI | 2.0.1 | Referenced from `<GameDir>\UserLibs\S1MAPI_Il2Cpp.dll` when present; needed by `AutoPackagingStation` and `TaxiDriver`. |

Without the game assemblies the solution does **not** compile. CI on GitHub-hosted runners therefore only runs restore, formatting, the game-independent test projects, solution determinism and the documentation checks (see [CI](#formatting-and-repository-checks)).

On the current maintainer machine, SDK 8.0.426 and runtimes 6.0.36 / 8.0.32 live in
`C:\Program Files\dotnet` (2026-10-24). Call `dotnet` directly. Do not set `DOTNET_ROOT` to
`%USERPROFILE%\.dotnet`: that directory contains tools, not a runtime, and the override makes
testhost fail to find `hostfxr.dll`. Only use a user-local SDK fallback on a machine where
`dotnet --list-sdks` is empty and a complete SDK/runtime is actually installed there.

### Linux (Arch/CachyOS)

The build and deploy targets also run on Linux: when the host is not Windows, `Source/Mods/Directory.Build.targets` uses the POSIX Python ports (`Tools/deploy_mod.py`, `Tools/deploy_thirdparty.py`) instead of the PowerShell scripts. On Arch-based systems (e.g. CachyOS with KDE Plasma 6 on Wayland):

- **.NET SDK 8:** `dotnet-sdk-8.0` from `extra`. Root [`global.json`](global.json) pins `8.0.100` with `rollForward: latestFeature`, so the current 10.x `dotnet-sdk` is not accepted.
- **PowerShell 7:** `powershell-bin` from the AUR (not in the official repositories); only the `Tools/*.ps1` helpers need it.
- **Python 3:** `python` from `extra` (used by the POSIX deploy ports).
- **Steam/Proton:** `steam` from `multilib`.
- **Tests:** the `net6.0` testhost needs the .NET 6 runtime (`dotnet-runtime-6.0` from the AUR) or `DOTNET_ROLL_FORWARD=Major` (see [Test](#test)).

Set the game path before building, because `Directory.Build.props` otherwise falls back to the Windows Steam default:

```bash
export SCHEDULE1_PATH="$HOME/.steam/steam/steamapps/common/Schedule I"
dotnet build Source/Mods/S1Mods.sln -c Release
```

## Build

```pwsh
# Whole solution (Release) — also deploys into the game directory
dotnet build Source/Mods/S1Mods.sln -c Release
pwsh Tools/build-all.ps1                       # preflight + build/deploy; SDK fallback
pwsh Tools/build-all.ps1 -NoDeploy             # compile only, no installation changes

# Single mod
dotnet build Source/Mods/NotesApp/src/NotesApp.csproj -c Release

# Compile only, never touch the game directory (CI, drift checks)
dotnet build Source/Mods/S1Mods.sln -c Release -p:S1NoDeploy=true
```

### What a build deploys

`Source/Mods/Directory.Build.targets` invokes the hash-verified `Tools/deploy-mod.ps1` after successful builds unless deployment is disabled. Changed targets are backed up; identical files need no rewrite. Receipts and bounded rollback details: `Tools/README.md`.

| Destination | Files |
|---|---|
| `<GameDir>\Mods\` | `<Mod>.dll`, `Shared.dll`, `*.png` icons, `*.bundle` asset bundles |
| `<GameDir>\Mods\<Mod>\` | `*.glb` models (MelonLoader only scans DLLs in `Mods\`, data lives in a sub-folder) |
| `<GameDir>\UserData\<Mod>\` | `mod.json`, `<Mod>.pdb` |

`mod.json` and `.pdb` files never go into `Mods\` — MelonLoader would try to load them. `UserData\` is mod/loader state, not game saves: the build deploys `mod.json`/PDB there, and mods add their own configuration and slot-scoped persistence sidecars at runtime (for example `UserData\HitmanPhone\bounties_slot_1.json` plus its `.bak`; MelonLoader preferences such as `MelonPreferences.cfg` also live at the `UserData\` root). The game's **native** save files are not there but in `%USERPROFILE%\AppData\LocalLow\TVGS\Schedule I\Saves` (Windows-user-local, never in git). The `Shared` project additionally triggers `Tools/deploy-thirdparty.ps1`, which copies whitelisted third-party DLLs (policy: `ThirdParty/.deployallow`).

### Solution file

`Source/Mods/S1Mods.sln` is generated by `Tools/gen-sln.ps1` with deterministic project GUIDs. Re-run it after adding or removing a project and commit the result; CI fails if the committed SLN differs from the generated one.

## Test

`Source/Tests/` holds the test projects: mostly xUnit suites, plus one dependency-free console host (`LightControl.Tests`, an `Exe` whose `Program.cs` runs its own checks — plain `dotnet test` does not run it). `gen-sln.ps1` picks up every `*.csproj` there. Suites that need no game assemblies run in CI; the rest need the installed game.

Tests retain `net6.0` to compile and execute linked mod code against the framework used by
MelonLoader. .NET 6 is out of support. The LightControl console host has a project-local,
`net6.0`-only `CheckEolTargetFramework=false` exception for
[NETSDK1138](https://learn.microsoft.com/en-us/dotnet/core/tools/sdk-errors/netsdk1138);
the SDK does not enable this EOL check by default for the xUnit library projects.
This exception changes no target framework or runtime and suppresses no compiler or package
warnings. Reassess it with a mod-runtime migration; use `-p:CheckEolTargetFramework=true`
to restore the diagnostic explicitly.

On a Linux/macOS host without the .NET 6 runtime, `dotnet test` aborts because the `net6.0`
testhost cannot start. Either install the 6.0 runtime (CI does) or let the host roll forward:
`DOTNET_ROLL_FORWARD=Major dotnet test Source/Tests/<Name>.Tests/<Name>.Tests.csproj -c Release -p:S1NoDeploy=true`.
Roll-forward runs the testhost on .NET 8; it changes no project target and is not a substitute
for the Windows CI matrix.

The table lists the shared and game-free suites:

| Project | Scope | Needs game assemblies |
|---|---|---|
| `AutoPackagingStation.Tests` | `PackagingMath` (pure math, linked source file) | no |
| `CalculatorApp.Tests` | `CalculatorEngine` / `CalculatorState` (decimal math, overflow, history) | no |
| `Shared.Tests` | `SafeStorage`, `SaveSlots`, `PatchGuard`, `ModLogger`, `SafeInvoker`, `TypeResolver` | yes (references MelonLoader / Unity DLLs from the installed game) |

```pwsh
# Everything, including the console host (requires the game for Shared.Tests)
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/test-all.ps1 -Selection all

# Game-free suites and console host (also used in CI)
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/test-all.ps1 -Selection pure

# Inspect the complete discovered project list without running tests
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/test-all.ps1 -ListOnly

# A targeted test build must also disable deployment
dotnet test Source/Tests/AutoPackagingStation.Tests/AutoPackagingStation.Tests.csproj -c Release -p:S1NoDeploy=true
```

Mod folders may contain a `tests/` directory for isolated notes or fixtures; real test projects belong in `Source/Tests/` so `gen-sln.ps1` picks them up.

## Formatting and Repository Checks

Use the shared verification entry point for a consistent, no-deploy run:

```pwsh
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/verify.ps1 -Mode Quick
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/verify.ps1 -Mode Pure
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/verify.ps1 -Mode Full
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/verify.ps1 -Mode Auto
```

`Quick` runs repository guards; `Pure` adds game-free tests and tool regression suites; `Full` includes a
compile-only Release build, all test projects and tool suites, requiring the installed game references.
`Auto` chooses the applicable test/build mode from the available references. Keep the game
closed before a build. See [Tools/README.md](Tools/README.md) for exact checks and exit behavior.

For docs, tests, ignore rules, CI or third-party changes, also verify an isolated checkout:

```pwsh
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/verify-clean-checkout.ps1 -Mode Pure
```

This checks the working-tree snapshot without relying on local ignored outputs. The snapshot
and submodule rules are documented in [Tools/README.md](Tools/README.md); neither verification
command deploys or commits changes. The underlying gates remain directly callable:

```pwsh
dotnet format Source/Mods/S1Mods.sln --verify-no-changes   # .editorconfig: LF, 4 spaces, final newline
pwsh -NoProfile -ExecutionPolicy Bypass -File Tools/gen-sln.ps1 -Check  # read-only determinism check
pwsh Tools/check-version-sync.ps1                          # code <-> mod.json <-> README.md <-> AGENTS.md
pwsh Tools/check-doc-paths.ps1                             # every repo path referenced in Markdown must exist
```

Line endings are forced to LF via `.gitattributes`; `dotnet format` fails on CRLF files.

## Game References

`GameReferences/` holds locally generated C# decompiles of the game assemblies for research (finding hook points, verifying signatures after a game update). The output is git-ignored and is **never** a build input.

```pwsh
pwsh Tools/bootstrap-game-references.ps1   # installs ilspycmd into .cache/tools/ and decompiles <GameDir>\MelonLoader\Il2CppAssemblies
```

See [`GameReferences/README.md`](GameReferences/README.md). Curated notes on game systems live in `Skills/schedule1-game-systems/references/`.

## Mod Development

### Create a new mod

```pwsh
pwsh Tools/new-mod.ps1 -Name "MyMod" -Author "Dominik" -Version "0.1.0"
pwsh Tools/gen-sln.ps1
dotnet build Source/Mods/MyMod/src/MyMod.csproj -c Release
```

`new-mod.ps1` scaffolds the standard layout:

```text
Source/Mods/MyMod/
  src/MyMod.csproj      identity only — compiler settings and game references come from Directory.Build.props
  src/Mod.cs            [assembly: MelonInfo(...)] + MelonMod entry point
  docs/mod.json         metadata deployed to UserData\MyMod\
  docs/README.md        player-facing documentation (copied into the release ZIP)
  docs/CHANGELOG.md     version history (bump-version.ps1 prepends headers here)
  assets/               icons (*.png), bundles, GLB models — deployed automatically
```

The scaffold does not create a placeholder `tests/` folder. Add executable tests under
`Source/Tests/<Mod>.Tests/` and regenerate the solution; existing mod-local test notes and
fixtures remain valid. Use the shared test runner to include both xUnit and console suites.

### Rules that every mod follows

- A mod references `S1Mods.Shared`, S1API, optionally S1MAPI and the game assemblies — **never another mod**. Reusable code goes into `Source/Mods/Shared/`.
- Persistence is slot-aware: `SafeStorage.SaveAtomic` + `SaveSlots.GetActiveSlotNumber()` → `<name>_slot_{n}.json` with `.bak` backup.
- Harmony patches go through `PatchGuard.TryPatch` so signature drift after a game update logs a warning instead of crashing.
- Multiplayer-relevant mutations check `NetworkGuard.IsHostOrSingleplayer()`.
- Every `[RegisterTypeInIl2Cpp]` MonoBehaviour declares `public X(IntPtr ptr) : base(ptr) { }`; UI listeners use `S1API.Utils.EventHelper` / `ButtonUtils` instead of `new UnityAction(...)`; no `foreach`/LINQ over `Il2CppSystem.Collections.Generic.List<T>`.
- Phone apps size everything through `S1Mods.Shared.UITheme` (`Sp`/`Dp`) and never destroy UI in `OnPhoneClosed()`.

The reasoning behind these rules, with examples from the existing mods, is collected in [`docs/pitfalls.md`](docs/pitfalls.md); the dependency rules are in [`docs/architecture.md`](docs/architecture.md); the mod-directory conventions (naming, versioning, assets) are in [`Source/Mods/README.md`](Source/Mods/README.md).

### Version bumps

```pwsh
pwsh Tools/bump-version.ps1 -Mod MyMod -Version 0.2.0          # add -DryRun to preview
pwsh Tools/check-version-sync.ps1
```

The code is the single source of truth; the script synchronises `MelonInfo`, the mod's `mod.json` and `CHANGELOG.md`, `AGENTS.md` and `README.md`.

## Runtime Debugging

- **Log:** `<GameDir>\MelonLoader\Latest.log`. Mods log with a `[<ModName>]` prefix via `S1Mods.Shared.ModLogger`.
  ```pwsh
  # PowerShell 7
  Get-Content "$env:SCHEDULE1_PATH\MelonLoader\Latest.log" -Tail 200 | Select-String 'ERROR|Exception|\[NotesApp\]'
  ```
  ```bash
  # bash (Git Bash) — MSYS-style /c/ path to the default Steam install
  tail -n 200 "/c/Program Files (x86)/Steam/steamapps/common/Schedule I/MelonLoader/Latest.log" | grep -E 'ERROR|Exception|\[NotesApp\]'
  ```
- **Symbols:** builds produce portable PDBs that are deployed to `UserData\<Mod>\`, so stack traces in the log carry file and line information.
- **Debug vs. Release:** some diagnostics (for example HitmanPhone test commands) are compiled only in `Debug`. A `-c Release` build overwrites the deployed Debug DLL unless `-p:S1NoDeploy=true` is passed.
- **Console commands:** several mods register S1API console commands (`pot`, `biz`, `stack`, `skate`, `pshop`, `taxi`); the MelonLoader console itself is output-only.
- **Live introspection:** the vendored S1MCP server (`ThirdParty/S1MCPServer-master/`, TCP `:8765`) exposes game state to tooling; see the `schedule1-mcp` skill.
- **Static pre-flight:** `s1interop analyze <csproj>` (external tool, optional) reports IL2CPP interop issues such as missing `IntPtr` constructors. It is advisory and always exits 0 — read the output. Details and known false positives: [CONTRIBUTING.md](CONTRIBUTING.md#il2cpp-obligations).
- **Diagnostic runbook:** [`Skills/schedule1-troubleshooting/SKILL.md`](Skills/schedule1-troubleshooting/SKILL.md) (decision tree, log decoder, save-load timing).

## Release Workflow

Releases are packaged per mod with `Tools/package-release.ps1` on a machine with the game installed and published manually on GitHub. The full procedure — version bump, gates, ZIP layout, tagging — is in [`docs/release-process.md`](docs/release-process.md).

## Further Reading

- [`docs/README.md`](docs/README.md) — documentation index
- [`docs/architecture.md`](docs/architecture.md) — dependency direction and runtime boundaries
- [`docs/pitfalls.md`](docs/pitfalls.md) — IL2CPP gotchas and verified solutions
- [`docs/compatibility.md`](docs/compatibility.md) — verification matrix per mod
- [`docs/working-across-devices.md`](docs/working-across-devices.md) — multi-machine workflow and fresh-clone checklist
- [`Tools/README.md`](Tools/README.md) — script reference
- [`ThirdParty/README.md`](ThirdParty/README.md) — pinned dependencies and deploy policy
- [`Skills/README.md`](Skills/README.md) — skill index (load `schedule1-modding` first)
