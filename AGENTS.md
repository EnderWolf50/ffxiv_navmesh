# vnavmesh Taiwan API 13 branch

`api13` keeps awgil/ffxiv_navmesh at its last Dalamud API 13 revision for the Taiwan client (game 7.3), plus the changes in `docs/TW_API13_CHANGES.md`. Read that record before changing this branch.

## Invariants

- Preserve the `vnavmesh.*` IPC endpoints and their argument and return types; other plugins use them for navigation and movement.
- Keep the upstream interface and navigation behavior. Treat the reference fork's custom-link changes separately from client compatibility fixes.
- The project deliberately leaves `Version` at `0.0.0.0`; reproduce upstream tag `v1.1.2.1` with the CI build property `AssemblyVersion=1.1.2.1`.
