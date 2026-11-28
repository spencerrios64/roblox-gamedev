---
name: router
description: >
  Routes any Roblox Studio request to the right skills: Luau scripting, remotes and server
  authority, DataStores, UI, characters, physics, simulator/tycoon economy, Studio editing, plus
  genre and design skills. Use at the start of any Roblox game task, or when unsure which
  roblox-gamedev skill fits.
---

# Roblox Router

Pick the smallest set of skills for the request, read them, then act. This router dispatches; it does not re-teach APIs.

## Task -> skills

| Request | Load |
|---|---|
| script doesn't run, nil on client, modules, services, `wait()`, typed Luau | `roblox-luau` |
| remotes, exploiters, server authority, hit validation, replication | `roblox-networking` + `roblox-luau` |
| save/load, DataStore errors, data loss, session locking | `roblox-datastores` (+ `save-systems` for design) |
| HUD, menus, scaling, mobile/console layout | `roblox-ui` + `game-ui-ux` |
| spawn, respawn, rigs, Humanoid, animations on characters | `roblox-characters` |
| raycasts, constraints, assemblies, network ownership, jitter | `roblox-physics` (+ `physics-tuning`) |
| simulator, tycoon, idle, currency, rebirth, pricing curves | `roblox-simulator-economy` + `roblox-networking` + `roblox-datastores` |
| edit/test a live place, Studio MCP, playtest, Rojo | `roblox-studio-workflow` |
| input, camera, game feel | `input-systems`, `camera-systems`, `game-feel` |
| NPC AI, pathfinding, behavior trees | `game-ai`, `ai-behavior-trees-utility-ai` |
| levels, procedural maps, dialogue, audio, assets | `level-design`, `procedural-gen`, `dialogue-systems`, `audio-design`, `create-game-assets` |
| lag, memory, draw calls, streaming | `performance-optimization` |
| genre design (obby/platformer, FPS, RPG, tower defense, roguelike, survival, card, puzzle, VN) | matching genre skill + the Roblox skills it needs |
| game jam, quick prototype, GDD | `game-jam`, `prototype-fast`, `game-docs` |

## Rules

- Roblox is server-authoritative: any gameplay, currency or save logic goes through `roblox-networking` first.
- Every skill here is Roblox-native Luau. Take APIs from the skill itself; `roblox-*` skills go deepest on their topic.
- Publishing is Studio's `File > Publish to Roblox`; see `roblox-studio-workflow` and `game-jam`.
- If Studio MCP tools (`execute_luau`, `multi_edit`, `start_stop_play`) are connected, prefer them to verify changes in a real place.
