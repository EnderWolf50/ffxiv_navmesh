# vnavmesh Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/awgil/ffxiv_navmesh>, remote `upstream`, branch `master`. The maintained fork is <https://github.com/EnderWolf50/ffxiv_navmesh>, remote `origin`, branch `api13`.
- Base: `5f512e573381f6ba5f7d486a7da107161b372d6a`, tag `v1.1.2.1`, 2025-12-15 ("customization version bump"). Its project targets `net9.0-windows` and uses `DalamudPackager` 13.0.0.
- Transition: `0ee7f6689ecbed42f4750ae4cffec0e53798e5d0`, 2025-12-17 ("api 14"). Its first parent is the base. It changes `TargetFramework` to `net10.0-windows` and `DalamudPackager` to 14.0.0. No step back was needed: the base restores, builds and passes the Taiwan executable signature scan.
- Pinned submodule: `DotRecast` at `4b20f8844fe21e00e50960f12daa4244fbbf799a`, from <https://github.com/xanunderscore/DotRecast>. The dependency projects used by the plugin select `net8.0` when referenced by its `net9.0-windows` project.
- Reference only: <https://github.com/cycleapple/ffxiv_navmesh/tree/api13-tw>, remote `reference`, tip `93b4eac80313ffcae186c7e30ba5e992112495a9`. Its merge base with upstream is exactly the base above. No reference commit was used as a base or cherry-picked. No upstream Taiwan branch was present in the fetched refs.

## Changes

No dependency, version, navigation or IPC changes. The branch adds these maintenance documents and the interface localization:

- `AGENTS.md`: identifies this branch and its IPC, behavior and build-version invariants.
- `docs/TW_API13_CHANGES.md`: records lineage, the reference audit and verification limits.
- Traditional Chinese (Taiwan) interface localization: added `vnavmesh/Loc.cs`, embedded `vnavmesh/Localization/zh-TW.json` (146 catalog entries) in `vnavmesh.csproj`, recorded the string audit in `docs/zh-TW-inventory.tsv`, and called `Loc.Init`/`Loc.Dispose` in `Plugin.cs`. Wrapped with `Loc.T`/`Loc.F` (Chinese only while Dalamud's `UiLanguage` is `tw`, English otherwise): the `/vnav` help message, the Config tab in `Config.cs`, the tab names in `MainWindow.cs`, the DTR status in `DTRProvider.cs`, the "Failed to find path" chat message in `AsyncMoveRequest.cs`, the navmesh build parameters and their help in `NavmeshSettings.cs` (inside its draw helpers), and the debug tabs' controls in `Debug/`. The debug tabs' data trees (struct fields and values) stay English. Hard-coded: `Punchline` and `Description` in `vnavmesh/vnavmesh.json`. No IPC, command token or navigation change.
- `vnavmesh/Config.cs`: `Load` returns, keeping the defaults, when `vnavmesh.json` does not exist yet, instead of letting `File.ReadAllText` throw and logging `Failed to load config` as an error on the first start in a new Dalamud profile. Upstream master still reads the file unguarded; reported upstream.

Reference audit (six non-merge commits; the additional merge commit introduces no separate change):

- Version/packaging metadata, two commits: `8d90451cb4ff88e55ad00636c480fa632fe6e08a` sets project `Version` to 1.1.2.1; `93b4eac80313ffcae186c7e30ba5e992112495a9` releases 1.1.2.5 and edits the changelog. Skipped; upstream CI supplies the tag version using `AssemblyVersion` without editing the project.
- Interface translation, one commit: `f7d7d8c` translates `Config.cs`, `MainWindow.cs`, project description and manifest text. Skipped.
- Navigation behavior changes, three commits, skipped pending evidence that a specific Taiwan failure requires them:
  - `fe561b779f374f86201591d9043eda7015111e57`: validates both custom-link endpoints and skips a link when a polygon is missing instead of throwing; restricts Sinus Ardorum links to festival phase 9 and increases their vertical polygon-search extent from 5 to 8. The later reference commit supersedes that extent workaround.
  - `540fef1bfc7e501530a76aed733e74f06b70c29f`: passes the scene to customizations, detects active Cosmoliner collision models, gates each pair by model presence, retains phase-9 gating for direct transfers, and restores the extent to 5. This changes route eligibility by reconstruction state and the customization method signature.
  - `b1665343a5441fd68a7bd13f6bb650bbc4fdec84`: recognizes two additional collision paths and enables the existing SS/tunnel pair when three outer models are present, replacing its phase-9 gate. The pair's coordinates already exist in upstream; this changes availability rather than adding an upstream-missing route.
- Required regional compatibility fixes demonstrated by this audit: zero. The reference changes no signature, game-struct offset, runtime language dispatch or sheet-selection code. These navigation changes are not established as necessary for the target's currently active scene by a build or executable scan; runtime checks below retain that uncertainty.

Additional base audit:

- `Service.cs` explicitly selects `Lumina.Data.Language.English`, but every sheet read through its helper is `TerritoryType`. An ad-hoc probe using the target Lumina assemblies and Taiwan game data found both `TerritoryType` and its `ZoneSharedGroup` dependency have only language `None`. Requests for English, Traditional Chinese and None each returned 1,234 territory rows. Territory 1237 returned the same `Bg` path, intended-use row 60 and one zone-shared-group row in all three cases. No sheet-language patch is needed.
- No `ClientLanguage` switch or localized game-dialog/chat matching was found in the base.
- `Movement/OverrideCamera.cs`, `Movement/OverrideMovement.cs`, `LayoutUtils.cs` and `SceneDefinition.cs` are unchanged between base and reference. Signature matches do not validate their offsets or native call ABI.

## Build and package

Build from the repository root using the Taiwan installation selected by `DALAMUD_HOME`:

```powershell
$lib = $env:DALAMUD_HOME.TrimEnd('\', '/') + '/'
dotnet restore vnavmesh/vnavmesh.csproj --locked-mode "-p:DalamudLibPath=$lib" --nologo
dotnet build vnavmesh/vnavmesh.csproj -c Release --no-restore "-p:DalamudLibPath=$lib" -p:AssemblyVersion=1.1.2.1 --nologo
```

The evaluated reference root was the explicitly supplied Taiwan installation, the framework was `net9.0-windows`, and lockfile restore was enabled. The primary project and four DotRecast dependency projects restored successfully. Release build succeeded with 16 warnings (obsolete `IClientState.LocalPlayer` uses, an unused variable and unreachable dependency code) and zero errors.

Last verified build: 2026-11-27, source commit `5f512e573381f6ba5f7d486a7da107161b372d6a`. Only documentation sat above that revision then; the localization commit changes production source and was built in Release on 2026-12-01 (16 warnings, the same as before; 0 errors), not packaged or deployed.

- Packaged `DalamudApiLevel`: 13.
- Packaged `AssemblyVersion`: 1.1.2.1, matching the upstream tag and its release workflow's `AssemblyVersion` property.
- Project `Version`: unchanged at `0.0.0.0`.
- Package: `vnavmesh/bin/Release/vnavmesh/latest.zip`.
- Package SHA-256: `e778ab1cddabb91c1aed1f3d96175e1f160315d4d6cd1c227ffa78881ca4a50c`.
- Reference tip's project `Version`: 1.1.2.5.
- No deployment or release was performed.

## Runtime verification

Confirmed in game: none.

Mechanical checks on 2026-11-27:

- Scanned every byte-pattern literal in the checkout, including its submodule, against the installed Taiwan `ffxiv_dx11.exe`: six declarations, six distinct patterns, all six with exactly one match, zero missing patterns.
- `LayoutUtils.cs:85`: the zone-shared-group requirement function resolves; its static initializer uses mandatory `ScanText`.
- `Movement/OverrideCamera.cs:43`: the mandatory camera hook resolves.
- `Movement/OverrideMovement.cs:58,62`: both mandatory walk/fly hook signatures resolve.
- `Movement/OverrideMovement.cs:67,68`: both mandatory movement-input checks resolve.
- Ad-hoc focused verification of language-neutral territory and zone-group data succeeded against the Taiwan game files. This is not an in-game load or a test suite.

Pending in-game checks:

- Localization: with Dalamud language `tw`, `/vnav` opens the window with Chinese tab names, the Config tab and Navmesh custom → Navmesh properties labels and help markers in Chinese, `/xlhelp` shows the Chinese `/vnav` help, and the DTR entry reads 「網格：就緒」; after switching Dalamud to English the same window, help and DTR entry are English again.
- Load/reload, scene extraction, navmesh build and cache reload across territories; verify zone-shared-group filtering through `LayoutUtils.cs`'s packed `ExdZoneSharedGroup` structure.
- Walking, flying, manual-input interruption and camera alignment. Confirm plugin-defined `CameraEx` offsets `0x140` through `0x15C` and `PlayerMoveControllerFlyInput` fields at `0x0` through `0x15` against live behavior.
- Sinus Ardorum at the actual reconstruction stage: rebuilding and loading a cached mesh must complete; existing Cosmoliner and SS/tunnel paths must follow available routes. Upstream custom-link insertion throws when either endpoint has no nearby polygon, and the reference changes this behavior. If the target scene exposes that failure, capture the failing endpoint and active scene before selecting the smallest repair. Do not silently adopt phase/model gates or broaden search tolerances.
  - 2026-11-30, at the player's current reconstruction stage: the mesh loaded without the custom-link exception, and a ground move-to near the base (`<-15.750, 1.690, 15.956>`) completed, with no vnavmesh error in `dalamud.log`. Cosmoliner and SS/tunnel routes have not been tried.
- Gridania, Phaenna and other custom-territory links, plus collision debug rendering and the packed file readers used by extraction.
- `vnavmesh.*` IPC consumers, including Lifestream, ChilledLeves and BOCCHI: ready status, path requests, movement and cancellation. No IPC source changed.

## Rebase policy

Keep `api13` based on the upstream revision above. Its immediate successor leaves API 13; do not fast-forward through that transition. Review subsequent fixes individually against the Taiwan assemblies and executable, preserve the IPC surface and upstream interface, and require a demonstrated regional failure before porting reference navigation behavior. Rebuild with the explicit target `DalamudLibPath`, retain the tag's assembly version unless separately authorized, and verify the packaged API level after each source change.
