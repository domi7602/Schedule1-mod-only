<div align="center">

# Schedule I Mods

**A curated collection of phone, gameplay, QoL and utility mods for *Schedule I* (MelonLoader / IL2CPP).**

[![CI](https://github.com/domi7602/Schedule1-mod-only/actions/workflows/ci.yml/badge.svg)](https://github.com/domi7602/Schedule1-mod-only/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/domi7602/Schedule1-mod-only?include_prereleases&label=release)](https://github.com/domi7602/Schedule1-mod-only/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Schedule I](https://img.shields.io/badge/Schedule_I-0.4.7f12-blue)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3-red)
![S1API](https://img.shields.io/badge/S1API-3.2.2-orange)

[Mods](#mods) · [Installation](#installation) · [Download](#download) · [Screenshots](#screenshots) · [Documentation](#documentation) · [Contributing](#contributing)

</div>

## Overview

This repository hosts a set of independently installable mods for the game *Schedule I* by TVGS. All mods are written in C# for **MelonLoader 0.7.3** on the game's **IL2CPP** (default Steam) branch and build on the community **S1API** framework.

- **For players:** pick the mods you want, drop the DLLs into your game and play. Each mod ships on its own; there is no "all-in-one" package.
- **For modders:** every mod lives in its own project, shares a small common library (`S1Mods.Shared`) and is built from one solution with CI, unit tests, version-drift guards and documented IL2CPP conventions.

The mods are kept in a single repository so they can share the common library, build tooling, tests and documentation while remaining independent at runtime — no mod depends on another mod.

## Start here

| If you are... | Recommended reading |
| --- | --- |
| New to modding Schedule I | [Requirements and installation](#installation) |
| Looking for a specific mod | [Mod catalog](#mods) and [release downloads](#download) |
| Upgrading after a game update | [Compatibility](#compatibility) and the [verification matrix](docs/compatibility.md) |
| Troubleshooting a crash or missing phone app | [Troubleshooting guide](docs/troubleshooting.md) |
| Developing a mod | [Developer guide](DEVELOPERS.md) and [architecture](docs/architecture.md) |
| Working with a coding agent | [Agent rules](AGENTS.md) and [skills](Skills/README.md) |

For a first installation, back up your saves, check the requirements for the specific mod, install the correct IL2CPP dependencies, and try one mod at a time. A published ZIP, a successful source build, and an in-game compatibility check are different kinds of evidence.

## Compatibility

Current dependency status, checked against the committed pin on 2026-11-16: S1API **3.2.2** is versioned in this repository. A bounded TownHallTest startup/load and phone open/close were observed on 2026-11-05. That is not an individual-app or broad gameplay acceptance, and it does not move older per-mod checks onto 3.2.2. Source pin, installed DLL, automated tests and in-game observation stay separate; the table keeps each date.

| Component | Version | Notes |
|---|---|---|
| **Schedule I** | v0.4.6f13 (historical baseline) | September 2026 verification records belong to this older version. |
| **Schedule I** | v0.4.7f12 (current runtime; Steam build 25796331; checked 2026-10-08) | Unity 2022.3.62f2. Earlier live checks are historical; the TaxiDriver no-deploy Release build passed against these local references (0 warnings/errors), and the 2026-10-11 in-game round (TaxiDriver driver-safety update, PotScanner, BankApp, Weather, StorageScanner) ran on this runtime. See [`docs/compatibility.md`](docs/compatibility.md). |
| **MelonLoader** | 0.7.3 | IL2CPP build, `net6` runtime. |
| **S1API** | **3.2.2 stable** | Committed source pin `6b6d7ba` (`v3.2.2`). Official IL2CPP and loader installed 2026-11-02. Bounded TownHallTest startup/load and phone open/close observed 2026-11-05; not individual-app or broad gameplay acceptance. The 4,157 tests and 265 console checks belong to the 2026-11-02 upgrade run, not to the current working tree. [Upgrade record](docs/s1api-upgrade-3.2.2.md), [bounded live baseline](Source/Mods/TownHallInterior/docs/launch-preparation.md). Older per-mod gameplay evidence remains historical. |
| **S1MAPI** | 2.0.1 (source pin) | Required only by `AutoPackagingStation` and `TaxiDriver` (GLB model loading). |
| **.NET** | SDK **8.0+**, runtime **6.0** | Mods target `net6.0`; C# 12 requires SDK 8. Maintainer setup: global SDK 8.0.426 and runtime 6.0.36, without a user-local `DOTNET_ROOT` override. See [DEVELOPERS.md](DEVELOPERS.md). |

The per-mod verification matrix (which mod was verified on which game version, and when) lives in [`docs/compatibility.md`](docs/compatibility.md).

## Mods

Status legend: **Active** = feature-complete; gameplay evidence and any version-specific limits are stated per row · **Experimental** = active development · **Shelved** = not deployed (pulled from service). WorldLook's completion was owner-confirmed on 2026-10-25, and TownHallInterior's local completion and agreed storage repair on 2026-11-10. TaxiDriver's latest Guard has bounded live evidence with the remaining cases documented below.

| Mod | Category | Version | Status | Description |
|---|---|---|---|---|
| [**NotesApp**](Source/Mods/NotesApp/) | Phone | 1.0.3 | Active | In-game notepad with real-time search, pinning, quick in-game timestamps and keyboard shortcuts. Notes are saved atomically per save slot. |
| [**CalculatorApp**](Source/Mods/CalculatorApp/) | Phone | 0.2.3 | Active | Decimal-precision calculator with live cash/bank quick-insert chips, clipboard support and a searchable history. |
| [**PotScanner**](Source/Mods/PotScanner/) | Phone | 0.7.0 | Active | Monitors every grow pot across your properties: filter tabs (thirsty / ready / empty), quality ratings, Water-All and Auto-Water, plus `pot` console commands — in the shared BankApp-style palette. |
| [**BankApp**](Source/Mods/BankApp/) | Phone | 0.5.0 | Active | Mobile banking dashboard: deposit and withdraw cash via quick-amount chips, weekly ATM-limit progress and slot-isolated transaction history. |
| [**PocketShop**](Source/Mods/PocketShop/) | Phone | 0.3.9 | Active (verified 2026-10-24; prior v0.3.8 directory owner-confirmed 2026-10-20) | Shop from your phone. Follows each shop's vanilla payment type (cash vs. card), enforces level locks and offers a quantity picker and item detail view. |
| [**Weather**](Source/Mods/Weather/) | Phone | 0.4.0 | Active | Read-only weather dashboard: accent-bordered hero card with an intensity pill and ring gauge over nine live condition rows that tint themselves while active. |
| [**MessagesPlus**](Source/Mods/MessagesPlus/) | Phone / QoL | 0.4.6 | Active (owner-confirmed 2026-10-15) | Sticky search band under the vanilla title (live name search, category chips, unread counter) plus a "⋯" menu with Clear Read / Clear All and a **permanent whole-app dark mode**. |
| [**ProductAppQoL**](Source/Mods/ProductAppQoL/) | Phone / QoL | 0.1.1 | In-Game-Verify open (prior v0.1.0: Active) | Mouse/touch support for the Product app's asking-price −/+ buttons (tap = ±$1, hold = repeat with acceleration) — vanilla wires them gamepad-only via `InputValueRamp`. |
| [**HitmanPhone**](Source/Mods/HitmanPhone/) | Gameplay | 0.3.4 | SP load-gate/reload verified 2026-11-10; dead-drop objective verified 2026-11-11 (prior v0.3.2: Active / Verified, owner-confirmed 2026-10-25) | Singleplayer-only bounty workflow: phone offers, journal, assigned-drop cash receipts and checkpoint saves. The Hitman Tracker phone app was removed in 0.3.1. On 2026-11-10 (`TownHallTest` / `SaveGame_2`), v0.3.4 (`F5A96146…`) confirmed zero false `"Multiplayer is not supported"` warnings across startup, load and `Main -> Menu -> Main` reload, plus polaroid registration, checkpoint restore (`9247B88CF755`), storage hook and bounty call scheduling. On 2026-11-11 a scheduled offer, phone acceptance, native knockout, journal transition, and Polaroid with a 180-minute delivery window were verified. |
| [**CustomSkateboard**](Source/Mods/CustomSkateboard/) | Gameplay | 1.1.5 | Active | Adds the *Pro Cyber Skateboard* with tuned carving and jump physics, anti-gravel suspension and purchase through Jeff Gilmore. |
| [**BusinessIncome**](Source/Mods/BusinessIncome/) | Gameplay | 0.1.6 | Active | Daily passive income for owned businesses with host-authority guards, deterministic variance and a `biz` console dashboard. |
| [**AutoPackagingStation**](Source/Mods/AutoPackagingStation/) | Gameplay | 0.4.7 | Active (owner-confirmed 2026-10-15) | Placeable automated packaging line (conveyor belt, native `PackSingleInstance` packaging, auto-unpack, chance-based freshness bonus) with a 2×2 footprint, unlocked at Hustler I rank. Multiplayer and legacy migration remain unverified. |
| [**MoreSaveSlots**](Source/Mods/MoreSaveSlots/) | QoL | 1.0.12 | Active | Raises the save-slot count from 5 to 25 (configurable) with paginated menus and inline save renaming. |
| [**StackLimitMod**](Source/Mods/StackLimitMod/) | QoL | 0.1.7 | Active (owner-confirmed 2026-10-15) | Configurable stack limits (default 40, 1–9999) for agriculture items (soil, seeds, baggies, jars, fertiliser, harvested crops); weapons and ammo always keep their vanilla limits. |
| [**PoliceTestMode**](Source/Mods/PoliceTestMode/) | Developer | 0.1.0 | Default suppression/reload verified 2026-11-10; console toggle/occupancy verified 2026-11-11 | Standalone police-disable test mode; default ON, session controls, no global NPC/vehicle patches. On 2026-11-10 (`TownHallTest` / `SaveGame_2`, DLL `033DE3DF…`), `43/43` hooks, `17` leases (`officers=10, checkpoints=4`), `activeTargets=0/14`, `curfewRaw=False/False/False`, 7 blocked native hook counters and clean `Main -> Menu -> Main` lease restore (`pending=0`) were verified. On 2026-11-11 console OFF/ON and the exemption for an occupied police car were confirmed. Suppression resumed after exit. |
| [**TaxiDriver**](Source/Mods/TaxiDriver/) | Developer | 1.0.6 | Targeted singleplayer verification on v0.4.7f12 (prior v1.0.0 verified 2026-10-24) | The 2026-11-12 follow-up verified pickup braking and Bungalow arrivals from both controlled historical poses. Guard `7e5bc3e0…` completed the final-leg retreat, 12 m street selection and first-via direct choice, arriving at 2.8 m with 2 recovery episodes and regular RoadKeeper corrections. The normal control without the pose fixture also arrived at 2.8 m with 1 recovery and $49 paid. Natural episode 4 was not observed. [Guard 1.0.6 evidence](Source/Mods/TaxiDriver/docs/CHANGELOG.md) separates current work from earlier accepted routes, controlled fourth recovery and STOP checks. |
| [**Minimap**](Source/Mods/Minimap/) | QoL | 2.3.7 | 12-hour clock/reload verified 2026-11-10; dead-drop marker verified 2026-11-11 (prior v2.3.6: Active / Verified, owner-confirmed 2026-10-25) | Waypoint safety, opt-in diagnostics; the optional sewer-key search feature was cancelled by the owner (dormant, unwired code only). Minimap & Unified HUD: dealer/police/customer markers, heat ring, health bar, waypoints and a phone settings app with per-blip toggles, colours, shape/corner/rotation/opacity/border controls and rebindable zoom keys (no keyboard visibility toggle). Customer markers show NPC portrait images (instead of text names); the same line of updates also added purple potential highlights, a blue accepted-deal clock, green purchase checks, gray regional locks and a 0.1–12 zoom range. On 2026-11-10 (`TownHallTest` / `SaveGame_2`, DLL `208DAEE8…`), the v2.3.7 12-hour single-line header (`DAY 3 | Thu 12:42 AM`, `enableWordWrapping=False`) and `MinimapSettings` compact layout across reload were verified via screenshot and `Day_TMP` readback. On 2026-11-11 `Behind auto shop` was visible on the Minimap during the Polaroid delivery phase. |
| [**StorageScanner**](Source/Mods/StorageScanner/) | Phone | 0.2.0 | Active | Read-only overview of every storage container across your owned properties: per-item totals, property filter chips, live search and an explicit incomplete-data banner. |
| [**LightControl**](Source/Mods/LightControl/docs/README.md) | Lighting / Phone | 0.1.1 | Active / Verified, owner-confirmed 2026-10-24 (0.1.0); 0.1.1 is a log-only Rainbow-tick fix | Graphite HTML design port: owned 1201x655 reference canvas, large typography, outlined lamp glyphs, four-column table with sticky heading, labelled color controls and brightness meters. 5x2 Cancel/Apply palette with Rainbow tenth, seven immediate brightness steps and separate More/global-copy cards. Unique click bindings repair repeated Close handlers. **Installed 2026-10-22**, three targets and dev.18 backups hash-verified; 264 checks, forced Release 0/0, final independent delta review PASS. Native list/picker screenshots checked 2026-10-22; Arial fallback active because Segoe UI creation fails. Interaction/lifecycle acceptance and exact font parity are owner-accepted 2026-10-24 (not itemized). [Verification and deployment](Source/Mods/LightControl/docs/graphite-ui-verification.md). |
| [**PropertyLEDs**](Source/Mods/PropertyLEDs/docs/README.md) | Visual / Phone | 0.1.13 | Selector, motel lights and RV room owner-confirmed 2026-11-12 | Independently developed room/property RGB LEDs. On 2026-11-12 (slot 1, DLL `e6f726ba…`) Dominik saw the motel strips, the arrows stepped `motelroom` ↔ `rv`, and after `led reload` the RV strips sit perfectly inside (room `rv/main` in the user catalog). |
| [**WorldLook**](Source/Mods/WorldLook/docs/README.md) | Visual | 0.3.0-dev.5 | Active / Verified, owner-confirmed 2026-10-25 | Native sky, mild light and clear coastal water. Owner-confirmed finished in the last session; additional actions were not itemized. Shader reload repaired; four automated MCP reloads passed with renderer readbacks and screenshots. Quantitative performance was not measured. [Evidence](Source/Mods/WorldLook/docs/in-game-acceptance.md). |
| [**PhoneScrollFix**](Source/Mods/PhoneScrollFix/) | Phone / QoL | 2.0.0 | Active | Fixes the white hover plate on phone home-screen app icons: the vanilla non-maskable `Outline` highlight is turned into a slim clipped frame and the scroll viewport uses a stencil-free `RectMask2D`. Hover appearance verified in-game 2026-10-11. |
| [**TownHallInterior**](Source/Mods/TownHallInterior/) | Developer | 0.1.0 | Active / Verified, owner-confirmed 2026-11-10 | Locally finished Town Hall interior and business; the agreed cabinet and hall-storage repair was owner-accepted after Save/menu reload. [Storage acceptance and limits](Source/Mods/TownHallInterior/docs/item-loss-fix-2026-11-10.md). **Not distributable** — it embeds hash-pinned local native slices of the f12 scene, and packaging/publication remain blocked. The staged, never-wired door dialog is archived under `Source/Archive/TownHallInterior/DoorDialog/`; the mod itself stays active. [Interior history](Source/Mods/TownHallInterior/docs/enclosure-verification.md). |
| [**PreserveRV**](Source/Mods/PreserveRV/docs/README.md) | Gameplay | 0.1.0 | Intact RV and readable note owner-confirmed 2026-11-12 | Preserves the starter RV and the original cartel note. DLL `5CC97AEE…` loaded; Dominik read the note on a fresh Day-0 save. Reload and later quest steps unverified. |
| [**ConsoleHotkey**](Source/Mods/ConsoleHotkey/) | Developer | 0.1.0 | Verified 2026-11-20 (F1 open/close in gameplay) | Press F1 to open or close the vanilla developer console. Useful on Linux, where the German keyboard layout sends a dead key instead of the game's backtick action; no game state or commands are changed. |
| [**NorthIsland**](Source/Mods/NorthIsland/docs/README.md) | Gameplay | 0.1.0 | Phase 1 owner-confirmed 2026-11-16 (`EA91537C…`); Phase 2/3 implemented, in-game acceptance open | Continues the Northtown Overpass (`z = 136..276`) across the northern gap to North Island, expands PhysX broadphase bounds for vehicle collision off-map, clears blocking barriers/walls, and builds **Northshore Town**, the West Plateau Hideout Warehouse (buyable property with build grid) and an unreleased waterfront with pier and lighthouse. Night lights, pier walk and lighthouse sightlines are not yet owner-verified. |
| [**DowntownWarehouse**](Source/Mods/DowntownWarehouse/) | Gameplay | 0.1.0 | In-Game-Verify open | Purchasable singleplayer warehouse behind Handy Hank's Hardware: interior shell, working door, save point, build grid and placement persistence. Ray purchase menu and `E` door handling are not yet owner-verified in-game. |

Archived mods (source preserved under [`Source/Archive/`](Source/Archive/), not built or shipped): BackpackMod, DayCounter, HomelessMod, ProfitTracker, SnackVendor, TVBrowser, `_DiagPerfCounter`. Each mod folder contains its own documentation (`Source/Mods/<Mod>/docs/README.md`) and version history (`Source/Mods/<Mod>/docs/CHANGELOG.md`).

## Featured Mods

<table>
  <tr>
    <td align="center" width="25%">
      <img src="Source/Mods/NotesApp/assets/notiz_app_lowpoly_fancy.png" width="64" alt="NotesApp icon"><br>
      <b>NotesApp</b> · v1.0.3<br>
      <sub>Notepad on your phone with search, pins and in-game timestamps.</sub><br>
      <a href="Source/Mods/NotesApp/docs/README.md">Docs</a> · <a href="Source/Mods/NotesApp/docs/CHANGELOG.md">Changelog</a>
    </td>
    <td align="center" width="25%">
      <img src="Source/Mods/PotScanner/assets/PotScannerIcon.png" width="64" alt="PotScanner icon"><br>
      <b>PotScanner</b> · v0.7.0<br>
      <sub>All grow pots at a glance, Water-All and Auto-Water.</sub><br>
      <a href="Source/Mods/PotScanner/docs/README.md">Docs</a> · <a href="Source/Mods/PotScanner/docs/CHANGELOG.md">Changelog</a>
    </td>
    <td align="center" width="25%">
      <img src="Source/Mods/BankApp/assets/bank_icon.png" width="64" alt="BankApp icon"><br>
      <b>BankApp</b> · v0.5.0<br>
      <sub>Deposit and withdraw from anywhere, weekly limit tracking.</sub><br>
      <a href="Source/Mods/BankApp/docs/README.md">Docs</a> · <a href="Source/Mods/BankApp/docs/CHANGELOG.md">Changelog</a>
    </td>
    <td align="center" width="25%">
      <img src="Source/Mods/PocketShop/assets/pocketshop_icon.png" width="64" alt="PocketShop icon"><br>
      <b>PocketShop</b> · v0.3.9<br>
      <sub>Order from every shop through the phone, vanilla payment rules.</sub><br>
      <a href="Source/Mods/PocketShop/docs/README.md">Docs</a> · <a href="Source/Mods/PocketShop/docs/CHANGELOG.md">Changelog</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <b>AutoPackagingStation</b> · v0.4.7<br>
      <sub>Automated packaging line with conveyor and quality mixing.</sub><br>
      <a href="Source/Mods/AutoPackagingStation/docs/README.md">Docs</a> · <a href="Source/Mods/AutoPackagingStation/docs/CHANGELOG.md">Changelog</a>
    </td>
    <td align="center" width="25%">
      <b>HitmanPhone</b> · v0.3.4<br>
      <sub>Singleplayer-only bounty repair; owner-confirmed 2026-10-25. Offer-to-cash is logged; tracker app absent.</sub><br>
      <a href="Source/Mods/HitmanPhone/docs/README.md">Docs</a> · <a href="Source/Mods/HitmanPhone/docs/CHANGELOG.md">Changelog</a>
    </td>
    <td align="center" width="25%">
      <img src="Source/Mods/CustomSkateboard/assets/icon.png" width="64" alt="CustomSkateboard icon"><br>
      <b>CustomSkateboard</b> · v1.1.5<br>
      <sub>High-performance skateboard sold by Jeff Gilmore.</sub><br>
      <a href="Source/Mods/CustomSkateboard/docs/README.md">Docs</a> · <a href="Source/Mods/CustomSkateboard/docs/CHANGELOG.md">Changelog</a>
    </td>
    <td align="center" width="25%">
      <b>MoreSaveSlots</b> · v1.0.12<br>
      <sub>25 save slots with pagination and renaming.</sub><br>
      <a href="Source/Mods/MoreSaveSlots/docs/README.md">Docs</a> · <a href="Source/Mods/MoreSaveSlots/docs/CHANGELOG.md">Changelog</a>
    </td>
  </tr>
</table>

Pre-built packages, when published, are available on the [Releases page](https://github.com/domi7602/Schedule1-mod-only/releases).

## Screenshots

### Phone Apps

Screenshots for the phone apps (NotesApp, CalculatorApp, PotScanner, PocketShop, Weather) and the gameplay mods (AutoPackagingStation, CustomSkateboard, HitmanPhone, MoreSaveSlots) are still being collected. The folder layout and naming rules for adding them are documented in [`assets/README.md`](assets/README.md) — contributions are welcome.

## Installation

### Requirements

1. **Schedule I** (Steam, IL2CPP default branch) — see [Compatibility](#compatibility).
2. **[MelonLoader](https://melonwiki.xyz/#/?id=readme) 0.7.3** installed into the game directory.
3. **[S1API](https://github.com/ifBars/S1API)** 3.2.2 stable — provides `Mods\S1API.Il2Cpp.MelonLoader.dll` and `Plugins\S1APILoader.MelonLoader.dll`. Check each mod's framework requirements in the [compatibility matrix](docs/compatibility.md#verification-matrix). Use the [selected dependency](AGENTS.md#1-setup); 3.2.0 is incompatible with the current f12 NPC APIs. Mono DLL is not required on IL2CPP.
4. **S1MAPI** (`UserLibs\S1MAPI_Il2Cpp.dll`) — only if you install `AutoPackagingStation` or `TaxiDriver`.

### Install a mod

1. Download the ZIP for the mod you want (see [Download](#download)).
2. Open the ZIP. It mirrors the game folder layout:
   ```text
   <ModName>-vX.Y.Z.zip
   ├── Mods/
   │   ├── <ModName>.dll
   │   ├── Shared.dll            (common library included in mod packages)
   │   ├── <icon>.png            (when supplied)
   │   ├── <asset>.bundle        (when supplied as a separate file)
   │   └── <ModName>/
   │       └── <model>.glb       (when supplied)
   ├── UserData/<ModName>/
   │   ├── mod.json
   │   └── <ModName>.pdb
   ├── release-manifest.json     (source identity and payload hashes)
   ├── README.md
   └── CHANGELOG.md
   ```
3. Copy the contents of `Mods/` into `<GameDir>\Mods\`, preserving any asset subfolders.
4. Copy the `UserData/<ModName>/` folder into `<GameDir>\UserData\`.
5. Start the game through Steam. Mods create their configuration files under `UserData\<ModName>\` on first launch.

`<GameDir>` is normally `C:\Program Files (x86)\Steam\steamapps\common\Schedule I` on Windows. On Linux (Steam/Proton) it is `~/.steam/steam/steamapps/common/Schedule I`, or the matching path of the Steam library that contains the game.

### Updating or removing a mod

Before updating, back up game saves and the affected mod's configuration/data. Read the release notes for migration requirements. Keep the package's directory layout and avoid leaving multiple versions of the same mod DLL installed. When removing a mod, remove only files belonging exclusively to that mod; keep shared dependencies used by other installed mods. Save-affecting mods may need additional removal steps, so check their individual documentation first.

### Important

- Keep the package layout: mod DLLs, icons and separate bundles go in `Mods\`; GLB models go in `Mods\<ModName>\`. Metadata (`mod.json`) and debug symbols (`.pdb`) go in `UserData\<ModName>\`. Do not add reference-only assemblies to `Mods\`.
- Mods are independent: install only the ones you want. Nothing here requires another mod from this repository.
- `Shared.dll` is the common library (`S1Mods.Shared`) that every mod here uses. Keep exactly one copy in `Mods\` and do not delete it when removing a single mod.
- Phone apps add an icon to the in-game phone home screen; `MessagesPlus` and `MoreSaveSlots` patch existing screens and have no icon.
- Problems? See [`docs/troubleshooting.md`](docs/troubleshooting.md) (log location, common mistakes, how to report a bug).

## Download

Release ZIPs are published per mod on the **[Releases page](https://github.com/domi7602/Schedule1-mod-only/releases)**, named `<ModName>-vX.Y.Z.zip`. The game version each mod was verified against, and the frameworks it needs (MelonLoader, S1API and — where applicable — S1MAPI), are listed in [`docs/compatibility.md`](docs/compatibility.md).

If a mod you want has no published release yet, you can build it from source; see [DEVELOPERS.md](DEVELOPERS.md) and [`docs/release-process.md`](docs/release-process.md). Release packaging requires a Windows machine with Schedule I installed, so releases are produced manually rather than by GitHub-hosted CI.

## Project Structure

```text
Schedule1-mod-only/
├── Source/
│   ├── Mods/              Active mods, one folder each (src/, docs/, assets/)
│   │   ├── Shared/        S1Mods.Shared library used by all mods
│   │   ├── NotesApp/
│   │   ├── PotScanner/
│   │   └── ...
│   ├── Tests/             xUnit test projects
│   └── Archive/           Archived mods (not built)
├── Skills/                AI-agent skills (runbooks and reference material)
├── Tools/                 PowerShell build, release and repository-check scripts
├── GameReferences/        Locally generated game decompiles (ignored by git)
├── ThirdParty/            Pinned dependencies (S1API, S1MAPI submodules) and archives
├── docs/                  Architecture, compatibility, release process, troubleshooting
├── assets/                Screenshots and icon sources for this README
└── .github/               CI workflows, issue and PR templates
```

## Documentation

| Audience | Document |
|---|---|
| Players | this README · [`docs/troubleshooting.md`](docs/troubleshooting.md) · [`docs/compatibility.md`](docs/compatibility.md) · per-mod `docs/README.md` |
| Developers | [`DEVELOPERS.md`](DEVELOPERS.md) · [`CONTRIBUTING.md`](CONTRIBUTING.md) · [`docs/architecture.md`](docs/architecture.md) · [`docs/pitfalls.md`](docs/pitfalls.md) · [`docs/release-process.md`](docs/release-process.md) · [`Source/Mods/README.md`](Source/Mods/README.md) · [`Tools/README.md`](Tools/README.md) |
| AI coding agents | [`AGENTS.md`](AGENTS.md) · [`Skills/README.md`](Skills/README.md) |
| Licensing | [`LICENSE`](LICENSE) (MIT) · [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) |

## AI Agent Skills

The repository includes 23 skills under [`Skills/`](Skills/README.md) — structured runbooks and reference notes that AI coding agents (and humans) can load when working on a mod. They document the project's IL2CPP conventions, S1API/S1MAPI usage and game systems, and are kept in sync with the mods.

| Skill | Purpose |
|---|---|
| [`schedule1-modding`](Skills/schedule1-modding/SKILL.md) | Core mod development runbook (scaffold, build, deploy, architecture). Load first. |
| [`schedule1-phoneapp`](Skills/schedule1-phoneapp/SKILL.md) | Phone applications: responsive UI, input focus, lifecycle rules. |
| [`schedule1-persistence`](Skills/schedule1-persistence/SKILL.md) | Save/data persistence: SafeStorage, slot isolation, lifecycle timing. |
| [`schedule1-grid`](Skills/schedule1-grid/SKILL.md) | Grid-based building and placement systems. |
| [`schedule1-world-expansion`](Skills/schedule1-world-expansion/SKILL.md) | Staged world builds, custom properties, navigation, and residents. |
| [`schedule1-networked-world-state`](Skills/schedule1-networked-world-state/SKILL.md) | Authoritative multiplayer world edits and validated state recovery. |
| [`schedule1-economy`](Skills/schedule1-economy/SKILL.md) | Money, business revenue, shop payments, host authority. |
| [`schedule1-items`](Skills/schedule1-items/SKILL.md) | Item definitions, registry, stack limits, inventory slots. |
| [`schedule1-s1api`](Skills/schedule1-s1api/SKILL.md) | S1API framework reference. |
| [`schedule1-s1mapi`](Skills/schedule1-s1mapi/SKILL.md) | S1MAPI framework reference (meshes, GLTF, world tools). |
| [`schedule1-game-systems`](Skills/schedule1-game-systems/SKILL.md) | Curated notes on 64 game systems and their hook points. |
| [`schedule1-knowledge`](Skills/schedule1-knowledge/SKILL.md) | Research workflow across decompiles and framework sources. |
| [`schedule1-troubleshooting`](Skills/schedule1-troubleshooting/SKILL.md) | Log triage, crash patterns, IL2CPP pitfalls. |
| [`schedule1-mcp`](Skills/schedule1-mcp/SKILL.md) | Live game introspection via the S1MCP bridge. |
| [`schedule1-interiors`](Skills/schedule1-interiors/SKILL.md) | Interiors, doors, procedural rooms, in-world screens. |
| [`schedule1-3d-assets`](Skills/schedule1-3d-assets/SKILL.md) | Blender/3D asset pipeline and URP shader fixes. |
| [`schedule1-custom-npcs`](Skills/schedule1-custom-npcs/SKILL.md) | Custom NPCs, dialogue graphs, schedules. |
| [`schedule1-harmony-bootstrap`](Skills/schedule1-harmony-bootstrap/SKILL.md) | Harmony patch discovery and guarded patching. |
| [`schedule1-il2cpp-reflection`](Skills/schedule1-il2cpp-reflection/SKILL.md) | IL2CPP runtime reflection patterns. |
| [`schedule1-debounced-reload`](Skills/schedule1-debounced-reload/SKILL.md) | Debounced file watching and config hot reload. |
| [`schedule1-lifecycle-verify`](Skills/schedule1-lifecycle-verify/SKILL.md) | Verifying lifecycle event ordering against game assemblies. |
| [`schedule1-runtime-unity-cache`](Skills/schedule1-runtime-unity-cache/SKILL.md) | Leak-free caching of runtime Unity objects. |
| [`schedule1-mod-reversing`](Skills/schedule1-mod-reversing/SKILL.md) | Analysing third-party mod DLLs: decompile, hook inventory, compatibility. |

## Contributing

Bug reports and feature requests are welcome via the [issue templates](https://github.com/domi7602/Schedule1-mod-only/issues/new/choose). For code contributions read [`CONTRIBUTING.md`](CONTRIBUTING.md) (setup, quality gates, version bumps, PR checklist) and [`DEVELOPERS.md`](DEVELOPERS.md) (build, test, debugging). CI runs formatting, pure-logic tests, solution determinism, version-sync and documentation-path checks on every push.

## License

The code in this repository is licensed under the [MIT License](LICENSE). Third-party components (S1API, S1MAPI, MelonLoader and archived reference material) remain under their own licenses — see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md). This is an unofficial fan project and is not affiliated with TVGS.
