# flamingwaterfalls[README.md](https://github.com/user-attachments/files/30982129/README.md)
# Flaming Waterfalls

Apocalyptic mobile deck-building game. Unity 6, C#, targeting iOS/Android.

## Requirements

- Unity 6000.x (pin exact version once confirmed — see `ProjectSettings/ProjectVersion.txt` after first push). All contributors must use the same editor version; mismatches cause spurious `.meta`/scene diffs.
- Git LFS (`git lfs install`) — required before cloning, or binary assets pulled later won't resolve correctly.

## Project Structure (assemblies)

| Assembly | Depends on | Contains |
|---|---|---|
| `ApocGame.Runtime` | — | Cards, decks, inventory, loadout/weight, crafting, skills, PvP session, seasons/permadeath, persistence, loot/collection system (locations, PvE events, loot rolling) |
| `ApocGame.Map` | `ApocGame.Runtime` | OSM integration — map tiles, Overpass client, tile cache, map service |
| `ApocGame.LootUI` | `ApocGame.Runtime`, `ApocGame.Map` | Loot session UI — reveal/drop/event/result panels, session screen coordinator |
| `GameTests.EditMode` | all of the above | Edit-mode unit tests for pure C# logic |

Dependency direction is one-way (`Runtime → Map → LootUI`). Don't introduce a reference back down the chain — it breaks the layering the assemblies are enforcing.

## Status

- **Phase 1** — Core card/deck system: complete
- **Phase 2** — Loot & collection system: complete
- **Phase 3** — Map & OSM integration: complete
- **Phase 4** — Map UI: scripts complete; `MapMarker.prefab` and `MapScreen.unity` still need to be built and wired in the Editor
- **Phase 5** — Loot session UI: scripts complete; `LootSessionScreen` prefab hierarchy still needs to be built and wired in the Editor
- **Phase 6** — not yet planned. Candidates: PvE failure consequences, card cooldowns on map markers, card artwork, session history/stats, multiplayer loot interruption

## Conventions

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening a PR — branching model, testing expectations, and a note on why some MonoBehaviour wiring can't be done from a diff.

## Design docs

- Plans: `docs/superpowers/plans/YYYY-MM-DD-<feature>.md`
- Specs: `docs/superpowers/specs/YYYY-MM-DD-<feature>-design.md`
