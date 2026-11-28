# roblox-gamedev

Agent Skills for building Roblox experiences in Roblox Studio: a router plus 34 skills covering
Luau, networking, DataStores, UI, characters, physics, economy design, Studio workflow, game
design disciplines and genres.

Derived from [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
(Apache-2.0). See `NOTICE`.

## Install (Claude Code)

```
claude plugin marketplace add spencerrios64/roblox-gamedev
claude plugin install roblox@roblox-gamedev
```

## Skills

### Router

| Skill | What it does and when it triggers |
|---|---|
| `router` | Routes any Roblox Studio request to the right skills: Luau scripting, remotes and server |

### Roblox platform

| Skill | What it does and when it triggers |
|---|---|
| `roblox-luau` | Roblox Luau scripting and code structure: services, Instances, Script vs LocalScript vs |
| `roblox-networking` | Roblox client-server networking and anti-exploit: RemoteEvent and RemoteFunction contracts, |
| `roblox-datastores` | Roblox DataStoreService persistence: load on join, save on leave and BindToClose, UpdateAsync vs |
| `roblox-ui` | Roblox UI with ScreenGui and PlayerGui: ResetOnSpawn, UDim2 scale and offset, UIListLayout flex, |
| `roblox-characters` | Roblox player characters: CharacterAdded lifecycle, Humanoid and HumanoidRootPart, R6, R15 and |
| `roblox-physics` | Roblox physics and spatial queries: assemblies, constraints, collision groups, Raycast and |
| `roblox-studio-workflow` | Safely edits an existing Roblox place or Rojo project: finds the source of truth and proves |
| `roblox-simulator-economy` | Roblox simulator, tycoon and idle-game economies in Luau: upgrade cost curves, income per |

### Design disciplines

| Skill | What it does and when it triggers |
|---|---|
| `game-feel` | Adds juice to a working Roblox mechanic: camera shake, hit-stop via animation speed, TweenService |
| `camera-systems` | Roblox camera control: Workspace.CurrentCamera, CameraType Custom vs Scriptable, CameraSubject, |
| `input-systems` | Roblox input: ContextActionService actions, UserInputService events, touch buttons, gamepad |
| `physics-tuning` | Tunes Roblox physics feel: Workspace.Gravity, Humanoid jump and walk numbers, CustomPhysicalProperties, |
| `performance-optimization` | Finds and fixes Roblox performance problems: MicroProfiler, Developer Console, StreamingEnabled, |
| `game-ui-ux` | Game UI and UX design for Roblox: HUD hierarchy, mobile thumb zones, safe areas and the top bar, |
| `audio-design` | Roblox audio: Sound instances, SoundGroups for mixing, 3D rolloff, SoundService reverb, preloading |
| `level-design` | Level and map design in Roblox Studio: scale in studs, jump and gap metrics, greyboxing with Parts, |
| `save-systems` | Designs what and when a Roblox game saves: data schema, versioning and migration, autosave cadence, |
| `game-ai` | NPC AI in Roblox: PathfindingService paths, Humanoid:MoveTo, perception with raycasts and view |
| `ai-behavior-trees-utility-ai` | Implements behavior trees and utility AI in Luau ModuleScripts for Roblox NPCs: Sequence, |
| `procedural-gen` | Procedural generation in Roblox: seeded Random, math.noise terrain and Terrain voxels, room-graph |
| `dialogue-systems` | NPC dialogue and quest conversations in Roblox: ProximityPrompt triggers, dialogue data as |
| `create-game-assets` | Gets art, models, audio and animations into a Roblox experience: Creator Store assets, importers, |

### Genres

| Skill | What it does and when it triggers |
|---|---|
| `platformer` | Platformers and obbies in Roblox: jump metrics, coyote time and jump buffering, checkpoints and |
| `fps-shooter` | First- and third-person shooters in Roblox: server-validated hitscan with Workspace:Raycast, |
| `rpg` | RPG systems in Roblox: stats, leveling curves, server-authoritative inventory and equipment, damage |
| `roguelike` | Roguelikes and run-based games in Roblox: seeded runs, room generation, per-run vs permanent |
| `tower-defense` | Tower defense in Roblox: waypoint paths, a single enemy mover loop, tower targeting with |
| `survival-crafting` | Survival and crafting games in Roblox: hunger and thirst ticks, harvestable resource nodes, |
| `card-game` | Card and board-style games in Roblox: deck and hand data, seeded shuffles, hidden information kept |
| `puzzle` | Puzzle games in Roblox: grid state in tables separate from visuals, deterministic move rules, undo |
| `visual-novel` | Visual novels and story games in Roblox: ScreenGui scene playback, background and sprite |

### Workflow

| Skill | What it does and when it triggers |
|---|---|
| `game-docs` | Writes lean design documents for a Roblox experience: pitch, core loop, session length, platforms, |
| `game-jam` | Ships a Roblox game in a short jam (24-72 hours): scope cutting, Team Create, early publishing, |
| `prototype-fast` | Quickly tests one Roblox game idea with greybox Parts and a few scripts: a one-hour loop, a tuning |

## Layout

- `router/`: picks the right skills for a Roblox request.
- `skills/roblox-*`: Luau, networking, datastores, ui, characters, physics, simulator economy, Studio workflow.
- `skills/*`: Roblox-native design skills (game feel, camera, input, level design, AI, genres, ...).

## Testing status

All 94 Luau code blocks compile, and each was executed in Roblox Studio (Play mode, real
server and client) with small asserts, including the DataStore blocks against the real service
using throwaway stores. The economy skill's own tests pass (13/0).

Not tested: more than one client, real teleports between places, `MarketplaceService`
purchases, `BindToClose` at a real server shutdown, real keyboard/touch/gamepad input, and
game-feel or balance tuning. Treat numbers such as budgets and rate limits as starting points
and re-check them against the Creator Hub.
